# 核心模块深度分析

本文档深入分析 Gemini CLI 扩展系统的 7 个核心模块，包括详细的源码解读、实现原理和设计决策。

## 模块概览

| 模块 | 文件路径 | 行数 | 核心职责 |
|------|---------|------|---------|
| **扩展管理器** | `packages/cli/src/config/extension.ts` | ~843 | 扩展生命周期管理 |
| **启用管理器** | `packages/cli/src/config/extensions/extensionEnablement.ts` | ~238 | 细粒度启用控制 |
| **GitHub 集成** | `packages/cli/src/config/extensions/github.ts` | ~416 | 多源安装支持 |
| **变量解析器** | `packages/cli/src/config/extensions/variables.ts` | ~67 | 配置变量替换 |
| **更新管理器** | `packages/cli/src/config/extensions/update.ts` | ~154 | 扩展更新流程 |
| **命令加载器** | `packages/cli/src/services/FileCommandLoader.ts` | ~316 | TOML 命令解析 |
| **命令服务** | `packages/cli/src/services/CommandService.ts` | ~102 | 命令冲突处理 |

---

## 模块 1：扩展管理器 (extension.ts)

### 核心职责

扩展管理器是整个扩展系统的核心控制器，负责：
- 扩展的加载、安装、更新、卸载
- 配置文件的解析和验证
- 安装元数据的管理
- 与其他模块的协调

### 关键数据结构

```typescript
// 扩展存储管理
export class ExtensionStorage {
  private readonly extensionName: string;

  constructor(extensionName: string) {
    this.extensionName = extensionName;
  }

  getExtensionDir(): string {
    return path.join(
      ExtensionStorage.getUserExtensionsDir(),
      this.extensionName,
    );
  }

  getConfigPath(): string {
    return path.join(this.getExtensionDir(), EXTENSIONS_CONFIG_FILENAME);
  }

  static getUserExtensionsDir(): string {
    const storage = new Storage(os.homedir());
    return storage.getExtensionsDir(); // ~/.gemini/extensions/
  }

  static async createTmpDir(): Promise<string> {
    return await fs.promises.mkdtemp(
      path.join(os.tmpdir(), 'gemini-extension'),
    );
  }
}
```

### 扩展加载流程

**核心函数**：`loadExtensions()`

```typescript
export function loadExtensions(
  extensionEnablementManager: ExtensionEnablementManager,
  workspaceDir: string = process.cwd(),
): GeminiCLIExtension[] {
  const settings = loadSettings(workspaceDir).merged;
  
  // 1. 加载用户扩展
  const allExtensions = [...loadUserExtensions()];

  // 2. 加载工作区扩展（需要信任）
  if (
    isWorkspaceTrusted(settings).isTrusted &&
    (settings.experimental?.extensionManagement ?? true)
  ) {
    allExtensions.push(...getWorkspaceExtensions(workspaceDir));
  }

  // 3. 去重和启用过滤
  const uniqueExtensions = new Map<string, GeminiCLIExtension>();
  for (const extension of allExtensions) {
    if (
      !uniqueExtensions.has(extension.name) &&
      extensionEnablementManager.isEnabled(extension.name, workspaceDir)
    ) {
      uniqueExtensions.set(extension.name, extension);
    }
  }

  return Array.from(uniqueExtensions.values());
}
```

**加载单个扩展**：`loadExtension()`

```typescript
export function loadExtension(
  context: LoadExtensionContext,
): GeminiCLIExtension | null {
  const { extensionDir, workspaceDir } = context;
  
  // 1. 检查是否为目录
  if (!fs.statSync(extensionDir).isDirectory()) {
    return null;
  }

  // 2. 加载安装元数据
  const installMetadata = loadInstallMetadata(extensionDir);
  let effectiveExtensionPath = extensionDir;

  // 3. 处理符号链接
  if (installMetadata?.type === 'link') {
    effectiveExtensionPath = installMetadata.source;
  }

  try {
    // 4. 加载和处理配置
    let config = loadExtensionConfig({
      extensionDir: effectiveExtensionPath,
      workspaceDir,
    });

    // 5. 环境变量解析
    config = resolveEnvVarsInObject(config);

    // 6. MCP 配置安全过滤
    if (config.mcpServers) {
      config.mcpServers = Object.fromEntries(
        Object.entries(config.mcpServers).map(([key, value]) => [
          key,
          filterMcpConfig(value), // 移除 trust 字段
        ]),
      );
    }

    // 7. 上下文文件路径解析
    const contextFiles = getContextFileNames(config)
      .map((contextFileName) =>
        path.join(effectiveExtensionPath, contextFileName),
      )
      .filter((contextFilePath) => fs.existsSync(contextFilePath));

    // 8. 构建扩展对象
    return {
      name: config.name,
      version: config.version,
      path: effectiveExtensionPath,
      contextFiles,
      installMetadata,
      mcpServers: config.mcpServers,
      excludeTools: config.excludeTools,
      isActive: true,
    };
  } catch (e) {
    console.error(
      `Warning: Skipping extension in ${effectiveExtensionPath}: ${getErrorMessage(e)}`,
    );
    return null;
  }
}
```

### 安装流程实现

**核心函数**：`installOrUpdateExtension()`

```typescript
export async function installOrUpdateExtension(
  installMetadata: ExtensionInstallMetadata,
  requestConsent: (consent: string) => Promise<boolean>,
  cwd: string = process.cwd(),
  previousExtensionConfig?: ExtensionConfig,
): Promise<string> {
  const isUpdate = !!previousExtensionConfig;
  let newExtensionConfig: ExtensionConfig | null = null;
  let localSourcePath: string | undefined;

  try {
    // 1. 安全检查
    const settings = loadSettings(cwd).merged;
    if (!isWorkspaceTrusted(settings).isTrusted) {
      throw new Error(
        `Could not install extension from untrusted folder at ${installMetadata.source}`,
      );
    }

    // 2. 创建扩展目录
    const extensionsDir = ExtensionStorage.getUserExtensionsDir();
    await fs.promises.mkdir(extensionsDir, { recursive: true });

    // 3. 处理相对路径
    if (
      !path.isAbsolute(installMetadata.source) &&
      (installMetadata.type === 'local' || installMetadata.type === 'link')
    ) {
      installMetadata.source = path.resolve(cwd, installMetadata.source);
    }

    // 4. 根据类型下载/复制源码
    let tempDir: string | undefined;
    if (
      installMetadata.type === 'git' ||
      installMetadata.type === 'github-release'
    ) {
      tempDir = await ExtensionStorage.createTmpDir();
      
      // 尝试 GitHub Release，失败则回退到 Git
      const result = await downloadFromGitHubRelease(installMetadata, tempDir);
      if (result.success) {
        installMetadata.type = result.type;
        installMetadata.releaseTag = result.tagName;
      } else if (
        result.failureReason === 'no release data' ||
        await requestConsent(`Error downloading github release: ${result.errorMessage}.\n\nWould you like to attempt to install via "git clone" instead?`)
      ) {
        await cloneFromGit(installMetadata, tempDir);
        installMetadata.type = 'git';
      } else {
        throw new Error(`Failed to install extension: ${result.errorMessage}`);
      }
      localSourcePath = tempDir;
    } else {
      localSourcePath = installMetadata.source;
    }

    // 5. 加载和验证配置
    newExtensionConfig = loadExtensionConfig({
      extensionDir: localSourcePath,
      workspaceDir: cwd,
    });

    // 6. 请求用户确认
    const consentString = extensionConsentString(newExtensionConfig);
    if (!(await requestConsent(consentString))) {
      throw new Error('Installation cancelled by user.');
    }

    // 7. 原子性安装
    const storage = new ExtensionStorage(newExtensionConfig.name);
    const finalExtensionDir = storage.getExtensionDir();

    if (installMetadata.type === 'link') {
      // 符号链接安装
      if (fs.existsSync(finalExtensionDir)) {
        await fs.promises.rm(finalExtensionDir, { recursive: true });
      }
      await fs.promises.symlink(installMetadata.source, finalExtensionDir);
    } else {
      // 复制安装
      if (fs.existsSync(finalExtensionDir)) {
        await fs.promises.rm(finalExtensionDir, { recursive: true });
      }
      await copyExtension(localSourcePath, finalExtensionDir);
    }

    // 8. 写入安装元数据
    const metadataPath = path.join(finalExtensionDir, INSTALL_METADATA_FILENAME);
    await fs.promises.writeFile(
      metadataPath,
      JSON.stringify(installMetadata, null, 2),
    );

    // 9. 默认启用扩展
    if (!isUpdate) {
      enableExtension(newExtensionConfig.name, SettingScope.User);
    }

    // 10. 清理临时文件
    if (tempDir) {
      await fs.promises.rm(tempDir, { recursive: true, force: true });
    }

    return newExtensionConfig.name;
  } catch (error) {
    // 错误处理和遥测记录
    throw error;
  }
}
```

### 配置文件处理

**配置加载**：`loadExtensionConfig()`

```typescript
export function loadExtensionConfig(context: LoadExtensionContext): ExtensionConfig {
  const { extensionDir, workspaceDir } = context;
  const configFilePath = path.join(extensionDir, EXTENSIONS_CONFIG_FILENAME);

  try {
    // 1. 读取配置文件
    const configContent = fs.readFileSync(configFilePath, 'utf8');
    const rawConfig = JSON.parse(configContent);

    // 2. 基本验证
    if (!rawConfig.name || !rawConfig.version) {
      throw new Error(
        `Invalid configuration: missing ${!rawConfig.name ? '"name"' : '"version"'}`,
      );
    }

    // 3. 变量替换
    const installDir = new ExtensionStorage(rawConfig.name).getExtensionDir();
    const config = recursivelyHydrateStrings(
      rawConfig as unknown as JsonObject,
      {
        extensionPath: installDir,
        workspacePath: workspaceDir,
        '/': path.sep,
        pathSeparator: path.sep,
      },
    ) as unknown as ExtensionConfig;

    // 4. 名称验证
    validateName(config.name);
    return config;
  } catch (e) {
    throw new Error(`Failed to load extension config: ${getErrorMessage(e)}`);
  }
}
```

**安全过滤**：`filterMcpConfig()`

```typescript
function filterMcpConfig(original: MCPServerConfig): MCPServerConfig {
  // 移除 trust 字段，防止扩展绕过安全机制
  const { trust, ...rest } = original;
  return rest;
}
```

---

## 模块 2：启用管理器 (extensionEnablement.ts)

### 核心职责

启用管理器提供细粒度的扩展启用控制，支持：
- 基于路径的启用/禁用规则
- 通配符和否定规则
- 用户和工作区级别的控制

### 数据结构

```typescript
interface ExtensionEnablementConfig {
  [extensionName: string]: {
    overrides?: string[];  // 路径规则列表
  };
}

interface EnablementRule {
  pattern: string;      // 路径模式
  isNegation: boolean;  // 是否为否定规则（! 开头）
}
```

### 核心实现

```typescript
export class ExtensionEnablementManager {
  private config: ExtensionEnablementConfig = {};
  private readonly configPath: string;

  constructor(
    extensionsDir: string,
    private readonly extensionNames: string[] = [],
  ) {
    this.configPath = path.join(extensionsDir, 'extension-enablement.json');
    this.loadConfig();
  }

  // 检查扩展是否在指定路径启用
  isEnabled(extensionName: string, workspacePath: string): boolean {
    const rules = this.getRules(extensionName);
    let enabled = true; // 默认启用

    // 按顺序应用规则，最后匹配的生效
    for (const rule of rules) {
      if (this.matchesPath(rule.pattern, workspacePath)) {
        enabled = !rule.isNegation;
      }
    }

    return enabled;
  }

  // 获取扩展的启用规则
  private getRules(extensionName: string): EnablementRule[] {
    const overrides = this.config[extensionName]?.overrides || [];
    return overrides.map(override => ({
      pattern: override.startsWith('!') ? override.substring(1) : override,
      isNegation: override.startsWith('!'),
    }));
  }

  // 路径匹配逻辑
  private matchesPath(pattern: string, workspacePath: string): boolean {
    const normalizedPattern = path.resolve(pattern);
    const normalizedPath = path.resolve(workspacePath);

    if (pattern.endsWith('/*')) {
      // 通配符匹配：/path/* 匹配 /path 下的所有子目录
      const basePattern = normalizedPattern.slice(0, -2);
      return normalizedPath.startsWith(basePattern + path.sep) || 
             normalizedPath === basePattern;
    } else {
      // 精确匹配
      return normalizedPath === normalizedPattern;
    }
  }

  // 添加启用规则
  enable(extensionName: string, pathPattern: string): void {
    if (!this.config[extensionName]) {
      this.config[extensionName] = {};
    }
    if (!this.config[extensionName].overrides) {
      this.config[extensionName].overrides = [];
    }
    
    // 移除可能存在的否定规则
    const negationPattern = `!${pathPattern}`;
    this.config[extensionName].overrides = 
      this.config[extensionName].overrides!.filter(rule => rule !== negationPattern);
    
    // 添加启用规则
    if (!this.config[extensionName].overrides!.includes(pathPattern)) {
      this.config[extensionName].overrides!.push(pathPattern);
    }
    
    this.saveConfig();
  }

  // 添加禁用规则
  disable(extensionName: string, pathPattern: string): void {
    if (!this.config[extensionName]) {
      this.config[extensionName] = {};
    }
    if (!this.config[extensionName].overrides) {
      this.config[extensionName].overrides = [];
    }
    
    const negationPattern = `!${pathPattern}`;
    
    // 移除可能存在的启用规则
    this.config[extensionName].overrides = 
      this.config[extensionName].overrides!.filter(rule => rule !== pathPattern);
    
    // 添加禁用规则
    if (!this.config[extensionName].overrides!.includes(negationPattern)) {
      this.config[extensionName].overrides!.push(negationPattern);
    }
    
    this.saveConfig();
  }
}
```

### 使用示例

```json
{
  "database-tools": {
    "overrides": [
      "/Users/name/projects/*",           // 在所有项目中启用
      "!/Users/name/projects/public/",    // 但在公开项目中禁用
      "/Users/name/projects/public/demo/" // 但在 demo 项目中又启用
    ]
  },
  "security-scanner": {
    "overrides": [
      "!/Users/name/projects/personal/*"  // 在个人项目中禁用
    ]
  }
}
```

---

## 模块 3：GitHub 集成 (github.ts)

### 核心职责

GitHub 集成模块负责：
- GitHub Release 下载
- Git 仓库克隆
- 版本检查和更新
- 多种安装源的统一处理

### GitHub Release 下载

```typescript
export async function downloadFromGitHubRelease(
  installMetadata: ExtensionInstallMetadata,
  tempDir: string,
): Promise<GitHubDownloadResult> {
  try {
    // 1. 解析 GitHub URL
    const repoInfo = parseGitHubUrl(installMetadata.source);
    if (!repoInfo) {
      return { success: false, failureReason: 'invalid url' };
    }

    // 2. 获取 Release 信息
    const releases = await fetchGitHubReleases(repoInfo.owner, repoInfo.repo);
    if (!releases || releases.length === 0) {
      return { success: false, failureReason: 'no release data' };
    }

    // 3. 选择合适的 Release
    const targetRelease = selectRelease(releases, installMetadata);
    if (!targetRelease) {
      return { success: false, failureReason: 'no suitable release' };
    }

    // 4. 下载并解压
    const downloadUrl = targetRelease.tarball_url;
    const response = await fetch(downloadUrl);
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }

    // 5. 解压到临时目录
    const buffer = Buffer.from(await response.arrayBuffer());
    await extractTarball(buffer, tempDir);

    return {
      success: true,
      type: 'github-release',
      tagName: targetRelease.tag_name,
    };
  } catch (error) {
    return {
      success: false,
      failureReason: 'download error',
      errorMessage: getErrorMessage(error),
    };
  }
}
```

### Git 克隆实现

```typescript
export async function cloneFromGit(
  installMetadata: ExtensionInstallMetadata,
  tempDir: string,
): Promise<void> {
  const args = ['clone'];
  
  // 添加分支/标签参数
  if (installMetadata.ref) {
    args.push('--branch', installMetadata.ref);
  }
  
  // 浅克隆优化
  args.push('--depth', '1');
  args.push(installMetadata.source, tempDir);

  try {
    const result = await execAsync(`git ${args.join(' ')}`);
    if (result.stderr && !result.stderr.includes('warning')) {
      throw new Error(result.stderr);
    }
  } catch (error) {
    throw new Error(`Git clone failed: ${getErrorMessage(error)}`);
  }
}
```

### 版本检查机制

```typescript
export async function checkForExtensionUpdate(
  extension: GeminiCLIExtension,
): Promise<ExtensionUpdateInfo | null> {
  if (!extension.installMetadata) {
    return null;
  }

  const { installMetadata } = extension;
  
  try {
    if (installMetadata.type === 'github-release') {
      // 检查 GitHub Release 更新
      const repoInfo = parseGitHubUrl(installMetadata.source);
      if (!repoInfo) return null;

      const releases = await fetchGitHubReleases(repoInfo.owner, repoInfo.repo);
      if (!releases || releases.length === 0) return null;

      const latestRelease = releases.find(r => 
        installMetadata.allowPreRelease || !r.prerelease
      );
      
      if (!latestRelease) return null;

      // 比较版本
      if (latestRelease.tag_name !== installMetadata.releaseTag) {
        return {
          name: extension.name,
          originalVersion: extension.version,
          updatedVersion: latestRelease.tag_name,
        };
      }
    } else if (installMetadata.type === 'git') {
      // 检查 Git 仓库更新
      const remoteCommit = await getRemoteCommitHash(
        installMetadata.source,
        installMetadata.ref || 'main'
      );
      const localCommit = await getLocalCommitHash(extension.path);

      if (remoteCommit !== localCommit) {
        return {
          name: extension.name,
          originalVersion: extension.version,
          updatedVersion: remoteCommit.substring(0, 8),
        };
      }
    }

    return null;
  } catch (error) {
    console.warn(`Failed to check updates for ${extension.name}: ${getErrorMessage(error)}`);
    return null;
  }
}
```

---

## 模块 4：变量解析器 (variables.ts)

### 核心职责

变量解析器负责：
- 配置文件中的变量替换
- 路径无关的配置支持
- 递归对象处理

### 变量定义

```typescript
export interface VariableContext {
  extensionPath: string;    // 扩展安装路径
  workspacePath: string;    // 当前工作区路径
  '/': string;              // 路径分隔符
  pathSeparator: string;    // 路径分隔符（别名）
}
```

### 核心实现

```typescript
export function recursivelyHydrateStrings(
  obj: JsonValue,
  values: VariableContext,
): JsonValue {
  if (typeof obj === 'string') {
    // 字符串变量替换
    return hydrateString(obj, values);
  } else if (Array.isArray(obj)) {
    // 数组递归处理
    return obj.map(item => recursivelyHydrateStrings(item, values));
  } else if (obj !== null && typeof obj === 'object') {
    // 对象递归处理
    const result: JsonObject = {};
    for (const [key, value] of Object.entries(obj)) {
      result[key] = recursivelyHydrateStrings(value, values);
    }
    return result;
  } else {
    // 原始值直接返回
    return obj;
  }
}

function hydrateString(str: string, values: VariableContext): string {
  let result = str;
  
  // 替换所有变量：${variableName}
  for (const [key, value] of Object.entries(values)) {
    const placeholder = `\${${key}}`;
    result = result.replace(new RegExp(escapeRegExp(placeholder), 'g'), value);
  }
  
  return result;
}

function escapeRegExp(string: string): string {
  return string.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
}
```

### 使用示例

**配置文件**：
```json
{
  "name": "database-tools",
  "version": "1.0.0",
  "mcpServers": {
    "postgres": {
      "command": "node",
      "args": ["${extensionPath}${/}dist${/}server.js"],
      "cwd": "${extensionPath}",
      "env": {
        "CONFIG_PATH": "${extensionPath}${/}config.json",
        "WORKSPACE_PATH": "${workspacePath}"
      }
    }
  }
}
```

**替换后**：
```json
{
  "name": "database-tools",
  "version": "1.0.0",
  "mcpServers": {
    "postgres": {
      "command": "node",
      "args": ["/Users/name/.gemini/extensions/database-tools/dist/server.js"],
      "cwd": "/Users/name/.gemini/extensions/database-tools",
      "env": {
        "CONFIG_PATH": "/Users/name/.gemini/extensions/database-tools/config.json",
        "WORKSPACE_PATH": "/Users/name/projects/current"
      }
    }
  }
}
```

---

## 模块 5：更新管理器 (update.ts)

### 核心职责

更新管理器负责：
- 扩展更新检查
- 批量更新处理
- 更新失败回滚
- 更新确认流程

### 单个扩展更新

```typescript
export async function updateExtension(
  extension: GeminiCLIExtension,
  requestConsent: (consent: string) => Promise<boolean>,
  cwd: string = process.cwd(),
): Promise<ExtensionUpdateInfo | null> {
  if (!extension.installMetadata) {
    throw new Error(`Cannot update extension ${extension.name}: no install metadata`);
  }

  // 1. 检查是否有更新
  const updateInfo = await checkForExtensionUpdate(extension);
  if (!updateInfo) {
    return null; // 没有更新
  }

  // 2. 备份当前版本
  const backupDir = await ExtensionStorage.createTmpDir();
  await copyExtension(extension.path, backupDir);

  try {
    // 3. 加载当前配置
    const currentConfig = loadExtensionConfig({
      extensionDir: extension.path,
      workspaceDir: cwd,
    });

    // 4. 执行更新安装
    await installOrUpdateExtension(
      extension.installMetadata,
      requestConsent,
      cwd,
      currentConfig,
    );

    // 5. 清理备份
    await fs.promises.rm(backupDir, { recursive: true, force: true });

    return updateInfo;
  } catch (error) {
    // 6. 更新失败，从备份恢复
    try {
      await fs.promises.rm(extension.path, { recursive: true, force: true });
      await copyExtension(backupDir, extension.path);
      await fs.promises.rm(backupDir, { recursive: true, force: true });
    } catch (restoreError) {
      console.error(`Failed to restore backup: ${getErrorMessage(restoreError)}`);
    }
    
    throw error;
  }
}
```

### 批量更新检查

```typescript
export async function checkForAllExtensionUpdates(
  extensions: GeminiCLIExtension[],
): Promise<ExtensionUpdateInfo[]> {
  const updatePromises = extensions.map(async (extension) => {
    try {
      return await checkForExtensionUpdate(extension);
    } catch (error) {
      console.warn(`Failed to check updates for ${extension.name}: ${getErrorMessage(error)}`);
      return null;
    }
  });

  const results = await Promise.all(updatePromises);
  return results.filter((result): result is ExtensionUpdateInfo => result !== null);
}
```

---

## 模块 6：命令加载器 (FileCommandLoader.ts)

### 核心职责

命令加载器负责：
- TOML 命令文件的发现和解析
- 命令目录的扫描
- 命令对象的构建
- 错误处理和验证

### 命令发现机制

```typescript
export class FileCommandLoader implements ICommandLoader {
  async loadCommands(signal: AbortSignal): Promise<SlashCommand[]> {
    const allCommands: SlashCommand[] = [];
    const globOptions = {
      nodir: true,
      dot: true,
      signal,
      follow: true,
    };

    // 获取所有命令目录
    const commandDirs = this.getCommandDirectories();
    
    for (const dirInfo of commandDirs) {
      try {
        // 扫描 TOML 文件
        const files = await glob('**/*.toml', {
          ...globOptions,
          cwd: dirInfo.path,
        });

        // 处理每个文件
        for (const file of files) {
          try {
            const command = await this.loadCommandFromFile(
              path.join(dirInfo.path, file),
              file,
              dirInfo.extensionName,
            );
            if (command) {
              allCommands.push(command);
            }
          } catch (error) {
            console.warn(`Failed to load command from ${file}: ${getErrorMessage(error)}`);
          }
        }
      } catch (error) {
        console.warn(`Failed to scan directory ${dirInfo.path}: ${getErrorMessage(error)}`);
      }
    }

    return allCommands;
  }

  // 获取命令目录列表
  private getCommandDirectories(): CommandDirectory[] {
    const dirs: CommandDirectory[] = [];

    // 1. 用户全局命令目录
    const userCommandsDir = path.join(os.homedir(), '.gemini', 'commands');
    dirs.push({ path: userCommandsDir });

    // 2. 项目命令目录（需要信任）
    if (this.folderTrustEnabled && this.isTrustedFolder) {
      const projectCommandsDir = path.join(this.projectRoot, '.gemini', 'commands');
      dirs.push({ path: projectCommandsDir });
    }

    // 3. 扩展命令目录（按字母序）
    const extensions = this.config?.getExtensions() || [];
    const sortedExtensions = extensions.sort((a, b) => a.name.localeCompare(b.name));
    
    for (const extension of sortedExtensions) {
      const extensionCommandsDir = path.join(extension.path, 'commands');
      dirs.push({ 
        path: extensionCommandsDir,
        extensionName: extension.name 
      });
    }

    return dirs.filter(dir => fs.existsSync(dir.path));
  }
}
```

### TOML 文件解析

```typescript
private async loadCommandFromFile(
  filePath: string,
  relativePath: string,
  extensionName?: string,
): Promise<SlashCommand | null> {
  try {
    // 1. 读取和解析 TOML
    const content = await fs.readFile(filePath, 'utf8');
    const parsed = toml.parse(content);

    // 2. 验证格式
    const validated = TomlCommandDefSchema.parse(parsed);

    // 3. 生成命令名
    const commandName = this.pathToCommandName(relativePath);

    // 4. 构建命令对象
    return {
      name: commandName,
      kind: CommandKind.SlashCommand,
      description: validated.description || `Custom command: ${commandName}`,
      extensionName,
      action: async (context: CommandContext): Promise<SlashCommandActionReturn> => {
        return await this.executeCommand(validated, context);
      },
    };
  } catch (error) {
    throw new Error(`Invalid command file ${filePath}: ${getErrorMessage(error)}`);
  }
}

// 路径到命令名转换
private pathToCommandName(relativePath: string): string {
  return '/' + relativePath
    .replace(/\.toml$/, '')
    .replace(/\//g, ':');
}
```

### 命令执行机制

```typescript
private async executeCommand(
  commandDef: TomlCommandDef,
  context: CommandContext,
): Promise<SlashCommandActionReturn> {
  // 1. 构建处理管道
  const processors: IPromptProcessor[] = [
    new DefaultArgumentProcessor(),  // 处理 {{args}}
    new ShellProcessor(this.config), // 处理 {{shell: command}}
    new AtFileProcessor(this.config), // 处理 {{@file}}
  ];

  // 2. 逐步处理提示词
  let content: PromptPipelineContent = { text: commandDef.prompt };
  
  for (const processor of processors) {
    try {
      content = await processor.process(content, context);
    } catch (error) {
      if (error instanceof ConfirmationRequiredError) {
        // 需要用户确认的操作
        throw error;
      }
      throw new Error(`Command processing failed: ${getErrorMessage(error)}`);
    }
  }

  // 3. 返回处理后的提示词
  return {
    responseText: content.text,
    responseType: 'prompt',
  };
}
```

---

## 模块 7：命令服务 (CommandService.ts)

### 核心职责

命令服务负责：
- 命令冲突检测和处理
- 命令重命名策略
- 命令注册和管理

### 冲突处理策略

```typescript
export class CommandService {
  create(commands: SlashCommand[]): Map<string, SlashCommand> {
    const commandMap = new Map<string, SlashCommand>();
    const conflicts: ConflictInfo[] = [];

    for (const command of commands) {
      const existingCommand = commandMap.get(command.name);

      if (!existingCommand) {
        // 没有冲突，直接添加
        commandMap.set(command.name, command);
      } else {
        // 处理冲突
        const resolution = this.resolveConflict(existingCommand, command);
        
        if (resolution.type === 'replace') {
          // 替换现有命令
          commandMap.set(command.name, command);
        } else if (resolution.type === 'rename') {
          // 重命名新命令
          const renamedCommand = {
            ...command,
            name: resolution.newName,
          };
          commandMap.set(resolution.newName, renamedCommand);
          
          conflicts.push({
            originalName: command.name,
            newName: resolution.newName,
            reason: 'extension_conflict',
          });
        }
      }
    }

    // 记录冲突信息
    if (conflicts.length > 0) {
      this.logConflicts(conflicts);
    }

    return commandMap;
  }

  private resolveConflict(
    existing: SlashCommand,
    incoming: SlashCommand,
  ): ConflictResolution {
    // 用户/项目命令 vs 用户/项目命令：后者覆盖前者
    if (!existing.extensionName && !incoming.extensionName) {
      return { type: 'replace' };
    }

    // 扩展命令 vs 任何命令：重命名扩展命令
    if (incoming.extensionName) {
      const newName = `/${incoming.extensionName}.${incoming.name.substring(1)}`;
      return { type: 'rename', newName };
    }

    // 任何命令 vs 扩展命令：保持现有命令
    return { type: 'keep_existing' };
  }

  private logConflicts(conflicts: ConflictInfo[]): void {
    console.warn('Command conflicts detected:');
    for (const conflict of conflicts) {
      console.warn(`  ${conflict.originalName} → ${conflict.newName} (${conflict.reason})`);
    }
  }
}
```

### 命令查找和执行

```typescript
export class CommandService {
  findCommand(name: string): SlashCommand | undefined {
    // 1. 精确匹配
    let command = this.commands.get(name);
    if (command) return command;

    // 2. 扩展命令匹配（如果输入的是原始名称）
    if (name.startsWith('/')) {
      const baseName = name.substring(1);
      for (const [commandName, cmd] of this.commands) {
        if (cmd.extensionName && commandName === `/${cmd.extensionName}.${baseName}`) {
          return cmd;
        }
      }
    }

    return undefined;
  }

  async executeCommand(
    name: string,
    context: CommandContext,
  ): Promise<SlashCommandActionReturn> {
    const command = this.findCommand(name);
    if (!command) {
      throw new Error(`Command not found: ${name}`);
    }

    try {
      return await command.action(context);
    } catch (error) {
      throw new Error(`Command execution failed: ${getErrorMessage(error)}`);
    }
  }
}
```

---

## 模块间协作机制

### 启动时的模块协作

```mermaid
sequenceDiagram
    participant CLI as CLI 启动
    participant EM as ExtensionManager
    participant EE as EnablementManager
    participant GH as GitHubIntegration
    participant VR as VariableResolver
    participant CL as CommandLoader
    participant CS as CommandService

    CLI->>EM: loadExtensions()
    EM->>EE: 创建启用管理器
    EM->>EM: loadExtensionsFromDir()
    loop 每个扩展目录
        EM->>EM: loadExtension()
        EM->>VR: recursivelyHydrateStrings()
        VR-->>EM: 返回处理后的配置
        EM->>EE: isEnabled()
        EE-->>EM: 返回启用状态
    end
    EM-->>CLI: 返回激活扩展列表
    
    CLI->>CL: loadCommands()
    CL->>CL: getCommandDirectories()
    CL->>CL: 扫描 TOML 文件
    CL-->>CLI: 返回命令列表
    
    CLI->>CS: create(commands)
    CS->>CS: resolveConflicts()
    CS-->>CLI: 返回命令映射
```

### 安装时的模块协作

```mermaid
sequenceDiagram
    participant User as 用户
    participant EM as ExtensionManager
    participant GH as GitHubIntegration
    participant VR as VariableResolver
    participant EE as EnablementManager

    User->>EM: installExtension()
    EM->>GH: downloadFromGitHubRelease()
    GH-->>EM: 返回下载结果
    EM->>EM: loadExtensionConfig()
    EM->>VR: recursivelyHydrateStrings()
    VR-->>EM: 返回处理后的配置
    EM->>EM: extensionConsentString()
    EM->>User: 请求确认
    User-->>EM: 确认安装
    EM->>EM: 原子性安装
    EM->>EE: enableExtension()
    EE-->>EM: 更新启用配置
    EM-->>User: 安装完成
```

---

## 设计模式分析

### 1. 策略模式 (Strategy Pattern)

**应用场景**：多种安装源支持

```typescript
// 不同的安装策略
interface InstallStrategy {
  install(metadata: ExtensionInstallMetadata, tempDir: string): Promise<void>;
}

class GitInstallStrategy implements InstallStrategy {
  async install(metadata: ExtensionInstallMetadata, tempDir: string): Promise<void> {
    await cloneFromGit(metadata, tempDir);
  }
}

class GitHubReleaseInstallStrategy implements InstallStrategy {
  async install(metadata: ExtensionInstallMetadata, tempDir: string): Promise<void> {
    await downloadFromGitHubRelease(metadata, tempDir);
  }
}
```

### 2. 管道模式 (Pipeline Pattern)

**应用场景**：命令提示词处理

```typescript
interface IPromptProcessor {
  process(content: PromptPipelineContent, context: CommandContext): Promise<PromptPipelineContent>;
}

// 处理管道
const processors: IPromptProcessor[] = [
  new DefaultArgumentProcessor(),  // {{args}} 处理
  new ShellProcessor(config),      // {{shell: cmd}} 处理
  new AtFileProcessor(config),     // {{@file}} 处理
];

// 顺序执行
let content = { text: originalPrompt };
for (const processor of processors) {
  content = await processor.process(content, context);
}
```

### 3. 观察者模式 (Observer Pattern)

**应用场景**：扩展事件通知

```typescript
// 扩展事件
class ExtensionInstallEvent {
  constructor(
    public readonly name: string,
    public readonly version: string,
    public readonly source: string,
    public readonly status: 'success' | 'error',
  ) {}
}

// 事件发布
logExtensionInstallEvent(telemetryConfig, new ExtensionInstallEvent(
  extensionName,
  extensionVersion,
  installSource,
  'success'
));
```

### 4. 工厂模式 (Factory Pattern)

**应用场景**：命令对象创建

```typescript
class CommandFactory {
  static createFromToml(
    tomlContent: string,
    filePath: string,
    extensionName?: string,
  ): SlashCommand {
    const parsed = toml.parse(tomlContent);
    const validated = TomlCommandDefSchema.parse(parsed);
    
    return {
      name: this.pathToCommandName(filePath),
      kind: CommandKind.SlashCommand,
      description: validated.description,
      extensionName,
      action: this.createActionHandler(validated),
    };
  }
}
```

---

## 性能优化策略

### 1. 懒加载机制

```typescript
// 扩展配置懒加载
class ExtensionConfigCache {
  private cache = new Map<string, ExtensionConfig>();
  
  getConfig(extensionPath: string): ExtensionConfig {
    if (!this.cache.has(extensionPath)) {
      const config = this.loadConfigFromDisk(extensionPath);
      this.cache.set(extensionPath, config);
    }
    return this.cache.get(extensionPath)!;
  }
}
```

### 2. 并发处理

```typescript
// 并发加载扩展
export function loadExtensionsFromDir(dir: string): GeminiCLIExtension[] {
  const extensionDirs = fs.readdirSync(extensionsDir);
  
  // 并发加载所有扩展
  const loadPromises = extensionDirs.map(async (subdir) => {
    const extensionDir = path.join(extensionsDir, subdir);
    return loadExtension({ extensionDir, workspaceDir: dir });
  });
  
  const results = await Promise.all(loadPromises);
  return results.filter(ext => ext !== null);
}
```

### 3. 缓存机制

```typescript
// 命令缓存
class CommandCache {
  private static cache = new Map<string, SlashCommand[]>();
  
  static getCachedCommands(cacheKey: string): SlashCommand[] | null {
    return this.cache.get(cacheKey) || null;
  }
  
  static setCachedCommands(cacheKey: string, commands: SlashCommand[]): void {
    this.cache.set(cacheKey, commands);
  }
}
```

---

## 错误处理策略

### 1. 分层错误处理

```typescript
// 扩展级错误：跳过该扩展，继续加载其他扩展
export function loadExtension(context: LoadExtensionContext): GeminiCLIExtension | null {
  try {
    // 加载逻辑
    return extension;
  } catch (e) {
    console.error(`Warning: Skipping extension: ${getErrorMessage(e)}`);
    return null; // 返回 null，不影响其他扩展
  }
}

// 系统级错误：抛出异常，停止整个流程
export async function installOrUpdateExtension(): Promise<string> {
  try {
    // 安装逻辑
    return extensionName;
  } catch (error) {
    // 记录遥测事件
    logExtensionInstallEvent(config, new ExtensionInstallEvent(name, version, source, 'error'));
    throw error; // 重新抛出，让调用者处理
  }
}
```

### 2. 原子性操作

```typescript
// 原子性安装：要么完全成功，要么完全回滚
export async function installOrUpdateExtension(): Promise<string> {
  let tempDir: string | undefined;
  let backupDir: string | undefined;
  
  try {
    // 1. 准备阶段
    tempDir = await ExtensionStorage.createTmpDir();
    
    // 2. 下载阶段
    await downloadExtension(installMetadata, tempDir);
    
    // 3. 验证阶段
    const config = loadExtensionConfig({ extensionDir: tempDir });
    
    // 4. 确认阶段
    const confirmed = await requestConsent(extensionConsentString(config));
    if (!confirmed) throw new Error('Installation cancelled');
    
    // 5. 备份现有版本（如果存在）
    const finalDir = new ExtensionStorage(config.name).getExtensionDir();
    if (fs.existsSync(finalDir)) {
      backupDir = await ExtensionStorage.createTmpDir();
      await copyExtension(finalDir, backupDir);
    }
    
    // 6. 原子性替换
    if (fs.existsSync(finalDir)) {
      await fs.promises.rm(finalDir, { recursive: true });
    }
    await copyExtension(tempDir, finalDir);
    
    // 7. 清理
    if (backupDir) {
      await fs.promises.rm(backupDir, { recursive: true });
    }
    
    return config.name;
  } catch (error) {
    // 回滚操作
    if (backupDir && fs.existsSync(backupDir)) {
      const finalDir = new ExtensionStorage(config.name).getExtensionDir();
      await fs.promises.rm(finalDir, { recursive: true, force: true });
      await copyExtension(backupDir, finalDir);
    }
    throw error;
  } finally {
    // 清理临时文件
    if (tempDir) await fs.promises.rm(tempDir, { recursive: true, force: true });
    if (backupDir) await fs.promises.rm(backupDir, { recursive: true, force: true });
  }
}
```

这 7 个核心模块通过精心设计的接口和协作机制，构成了一个功能完整、安全可靠的扩展系统。每个模块都有明确的职责边界，同时通过标准化的数据结构和错误处理机制保证了系统的稳定性和可维护性。