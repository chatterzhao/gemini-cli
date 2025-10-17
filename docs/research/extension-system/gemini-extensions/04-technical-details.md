# Gemini CLI 扩展系统技术细节

> 基于源码分析的技术实现细节

## 核心数据结构

### GeminiCLIExtension 接口

```typescript
// packages/core/src/config/config.ts
export interface GeminiCLIExtension {
  name: string;                     // 扩展名称（唯一标识符）
  version: string;                  // 语义化版本号
  isActive: boolean;                // 当前激活状态
  path: string;                     // 扩展安装路径（绝对路径）
  installMetadata?: ExtensionInstallMetadata;
  mcpServers?: Record<string, MCPServerConfig>;
  contextFiles: string[];           // 上下文文件绝对路径列表
  excludeTools?: string[];          // 排除的工具名称列表
}
```

### ExtensionInstallMetadata

```typescript
export interface ExtensionInstallMetadata {
  source: string;                   // 安装源 URL 或路径
  type: 'git' | 'local' | 'link' | 'github-release';
  releaseTag?: string;              // GitHub Release 标签（仅 github-release）
  ref?: string;                     // Git ref（branch/tag/commit）
  autoUpdate?: boolean;             // 是否自动更新
  allowPreRelease?: boolean;        // 是否允许预发布版本
}
```

### ExtensionConfig（磁盘格式）

```typescript
// packages/cli/src/config/extension.ts
interface ExtensionConfig {
  name: string;
  version: string;
  mcpServers?: Record<string, MCPServerConfig>;
  contextFileName?: string | string[];  // 相对路径
  excludeTools?: string[];
}
```

## 文件结构

### 扩展目录结构

```
~/.gemini/extensions/<extension-name>/
├── gemini-extension.json          # 扩展配置（必需）
├── .gemini-extension-install.json # 安装元数据（自动生成）
├── GEMINI.md                      # 上下文文件（可选）
├── commands/                      # 自定义命令目录（可选）
│   ├── fs/
│   │   ├── grep-code.toml
│   │   └── list-files.toml
│   └── dev/
│       └── test.toml
├── dist/                          # MCP Server 编译输出
│   └── server.js
├── src/                           # 源代码
│   └── server.ts
├── package.json
└── tsconfig.json
```

### 启用配置文件

```json
// ~/.gemini/extension-enablement.json
{
  "extension-name": {
    "overrides": [
      "/projects/work/*",           // 启用规则
      "!/projects/work/legacy/*"    // 禁用规则（! 前缀）
    ]
  }
}
```

## MCPServerConfig 详解

```typescript
export class MCPServerConfig {
  constructor(
    // === Stdio Transport ===
    readonly command?: string,           // 命令：node, python, npx, etc.
    readonly args?: string[],            // 命令参数
    readonly env?: Record<string, string>, // 环境变量
    readonly cwd?: string,               // 工作目录
    
    // === SSE Transport ===
    readonly url?: string,               // SSE URL
    
    // === HTTP Transport ===
    readonly httpUrl?: string,           // HTTP URL
    readonly headers?: Record<string, string>, // HTTP 请求头
    
    // === WebSocket Transport ===
    readonly tcp?: string,               // WebSocket TCP 地址
    
    // === Common ===
    readonly timeout?: number,           // 超时时间（毫秒）
    readonly trust?: boolean,            // 是否信任此服务器
    
    // === Metadata ===
    readonly description?: string,
    readonly includeTools?: string[],    // 包含的工具（白名单）
    readonly excludeTools?: string[],    // 排除的工具（黑名单）
    readonly extensionName?: string,     // 所属扩展名称
    
    // === OAuth Configuration ===
    readonly oauth?: MCPOAuthConfig,
    readonly authProviderType?: AuthProviderType,
    
    // === Service Account ===
    readonly targetAudience?: string,
    readonly targetServiceAccount?: string,
  ) {}
}

export enum AuthProviderType {
  DYNAMIC_DISCOVERY = 'dynamic_discovery',
  GOOGLE_CREDENTIALS = 'google_credentials',
  SERVICE_ACCOUNT_IMPERSONATION = 'service_account_impersonation',
}
```

## 核心模块

### 1. ExtensionStorage

```typescript
// packages/cli/src/config/extension.ts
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
    return storage.getExtensionsDir();  // ~/.gemini/extensions
  }

  static async createTmpDir(): Promise<string> {
    return await fs.promises.mkdtemp(
      path.join(os.tmpdir(), 'gemini-extension'),
    );
  }
}
```

### 2. ExtensionEnablementManager

```typescript
// packages/cli/src/config/extensions/extensionEnablement.ts
export class ExtensionEnablementManager {
  private configFilePath: string;  // extension-enablement.json
  private configDir: string;
  private enabledExtensionNamesOverride: string[];

  constructor(configDir: string, enabledExtensionNames?: string[]) {
    this.configDir = configDir;
    this.configFilePath = path.join(configDir, 'extension-enablement.json');
    this.enabledExtensionNamesOverride =
      enabledExtensionNames?.map((name) => name.toLowerCase()) ?? [];
  }

  /**
   * 判断扩展是否启用
   * 1. 如果有命令行覆盖（-e 参数），使用覆盖
   * 2. 否则根据配置文件中的路径规则判断
   */
  isEnabled(extensionName: string, currentPath: string): boolean {
    // 特殊情况：-e none 禁用所有扩展
    if (
      this.enabledExtensionNamesOverride.length === 1 &&
      this.enabledExtensionNamesOverride[0] === 'none'
    ) {
      return false;
    }

    // 命令行覆盖
    if (this.enabledExtensionNamesOverride.length > 0) {
      return this.enabledExtensionNamesOverride.includes(
        extensionName.toLocaleLowerCase(),
      );
    }

    // 读取配置文件规则
    const config = this.readConfig();
    const extensionConfig = config[extensionName];
    
    // 默认启用
    let enabled = true;
    
    // 应用路径规则（最后匹配的规则生效）
    const allOverrides = extensionConfig?.overrides ?? [];
    for (const rule of allOverrides) {
      const override = Override.fromFileRule(rule);
      if (override.matchesPath(ensureLeadingAndTrailingSlash(currentPath))) {
        enabled = !override.isDisable;
      }
    }
    
    return enabled;
  }

  enable(extensionName: string, includeSubdirs: boolean, scopePath: string) {
    const config = this.readConfig();
    if (!config[extensionName]) {
      config[extensionName] = { overrides: [] };
    }
    
    const override = Override.fromInput(scopePath, includeSubdirs);
    
    // 移除冲突和重复的规则
    const overrides = config[extensionName].overrides.filter((rule) => {
      const fileOverride = Override.fromFileRule(rule);
      if (fileOverride.conflictsWith(override) || fileOverride.isEqualTo(override)) {
        return false;
      }
      return !fileOverride.isChildOf(override);
    });
    
    overrides.push(override.output());
    config[extensionName].overrides = overrides;
    this.writeConfig(config);
  }

  disable(extensionName: string, includeSubdirs: boolean, scopePath: string) {
    // 禁用就是添加一个带 ! 前缀的启用规则
    this.enable(extensionName, includeSubdirs, `!${scopePath}`);
  }
}
```

### 3. Override（路径规则）

```typescript
export class Override {
  constructor(
    public baseRule: string,        // 规范化的路径：/path/to/dir/
    public isDisable: boolean,      // 是否为禁用规则
    public includeSubdirs: boolean, // 是否包含子目录
  ) {}

  static fromInput(inputRule: string, includeSubdirs: boolean): Override {
    const isDisable = inputRule.startsWith('!');
    let baseRule = isDisable ? inputRule.substring(1) : inputRule;
    baseRule = ensureLeadingAndTrailingSlash(baseRule);
    return new Override(baseRule, isDisable, includeSubdirs);
  }

  static fromFileRule(fileRule: string): Override {
    // 解析存储在文件中的规则：/path/* 或 !/path/*
    const isDisable = fileRule.startsWith('!');
    let baseRule = isDisable ? fileRule.substring(1) : fileRule;
    const includeSubdirs = baseRule.endsWith('*');
    baseRule = includeSubdirs
      ? baseRule.substring(0, baseRule.length - 1)
      : baseRule;
    return new Override(baseRule, isDisable, includeSubdirs);
  }

  output(): string {
    // 输出为文件存储格式
    return `${this.isDisable ? '!' : ''}${this.baseRule}${this.includeSubdirs ? '*' : ''}`;
  }

  matchesPath(path: string): boolean {
    return this.asRegex().test(path);
  }

  asRegex(): RegExp {
    return globToRegex(`${this.baseRule}${this.includeSubdirs ? '*' : ''}`);
  }
}
```

## 变量替换系统

### 支持的变量

```typescript
// packages/cli/src/config/extensions/variables.ts
export interface LoadExtensionContext {
  extensionPath: string;     // 扩展安装路径
  workspaceFolder: string;   // 工作区根目录
  env: Record<string, string>; // 环境变量
}

// 变量格式：
${extensionPath}      // 扩展路径
${workspaceFolder}    // 工作区路径
${/}                  // 路径分隔符（Windows: \, Unix: /）
${env:VAR_NAME}       // 环境变量
```

### 递归替换实现

```typescript
export function recursivelyHydrateStrings(
  obj: any,
  context: LoadExtensionContext
): any {
  if (typeof obj === 'string') {
    return resolveVariables(obj, context);
  }
  
  if (Array.isArray(obj)) {
    return obj.map(item => recursivelyHydrateStrings(item, context));
  }
  
  if (typeof obj === 'object' && obj !== null) {
    const result: any = {};
    for (const [key, value] of Object.entries(obj)) {
      result[key] = recursivelyHydrateStrings(value, context);
    }
    return result;
  }
  
  return obj;
}

function resolveVariables(template: string, context: LoadExtensionContext): string {
  return template.replace(/\$\{([^}]+)\}/g, (match, varName) => {
    if (varName === 'extensionPath') {
      return context.extensionPath;
    }
    if (varName === 'workspaceFolder') {
      return context.workspaceFolder;
    }
    if (varName === '/') {
      return path.sep;
    }
    if (varName.startsWith('env:')) {
      const envVar = varName.substring(4);
      return context.env[envVar] || '';
    }
    console.warn(`Unknown variable: ${varName}`);
    return match;
  });
}
```

## 命令系统

### 命令文件格式（TOML）

```toml
# commands/fs/grep-code.toml

prompt = """
Please summarize the findings for the pattern `{{args}}`.

Search Results:
!{grep -r {{args}} .}
"""
```

### 命令变量

- `{{args}}` - 命令参数（用户输入）
- `!{command}` - 执行 shell 命令并插入输出

### 命令命名

- 文件路径决定命令名称
- `commands/fs/grep-code.toml` → `/fs:grep-code`
- `commands/dev/test.toml` → `/dev:test`

## 安装流程

### 完整安装步骤

```typescript
// packages/cli/src/config/extension.ts
export async function installOrUpdateExtension(
  installMetadata: ExtensionInstallMetadata,
  requestConsent: (consent: string) => Promise<boolean>,
): Promise<string> {
  
  // 1. 下载到临时目录
  const tempDir = await ExtensionStorage.createTmpDir();
  
  try {
    if (installMetadata.type === 'git') {
      await cloneFromGit(installMetadata.source, tempDir, installMetadata.ref);
    } else if (installMetadata.type === 'github-release') {
      await downloadFromGitHubRelease(installMetadata.source, tempDir);
    } else if (installMetadata.type === 'local') {
      await copyExtension(installMetadata.source, tempDir);
    }
    
    // 2. 读取并验证配置
    const configPath = path.join(tempDir, EXTENSIONS_CONFIG_FILENAME);
    if (!fs.existsSync(configPath)) {
      throw new Error('gemini-extension.json not found');
    }
    
    const config: ExtensionConfig = JSON.parse(
      fs.readFileSync(configPath, 'utf-8')
    );
    
    if (!config.name || !config.version) {
      throw new Error('Invalid extension config: name and version required');
    }
    
    // 3. 请求用户同意
    const consentMessage = buildConsentMessage(config, installMetadata);
    const approved = await requestConsent(consentMessage);
    if (!approved) {
      throw new Error('Installation cancelled by user');
    }
    
    // 4. 复制到扩展目录
    const extensionStorage = new ExtensionStorage(config.name);
    const extensionDir = extensionStorage.getExtensionDir();
    
    if (fs.existsSync(extensionDir)) {
      // 已存在，是更新操作
      fs.rmSync(extensionDir, { recursive: true });
    }
    
    await copyExtension(tempDir, extensionDir);
    
    // 5. 保存安装元数据
    const metadataPath = path.join(
      extensionDir,
      INSTALL_METADATA_FILENAME
    );
    fs.writeFileSync(
      metadataPath,
      JSON.stringify(installMetadata, null, 2)
    );
    
    // 6. 记录遥测
    logExtensionInstallEvent(config.name, installMetadata);
    
    return config.name;
    
  } finally {
    // 清理临时目录
    fs.rmSync(tempDir, { recursive: true, force: true });
  }
}
```

### Git 克隆

```typescript
// packages/cli/src/config/extensions/github.ts
export async function cloneFromGit(
  url: string,
  destination: string,
  ref?: string
): Promise<void> {
  // 浅克隆以节省空间和时间
  await exec(`git clone --depth 1 ${ref ? `--branch ${ref}` : ''} ${url} ${destination}`);
}
```

### GitHub Release 下载

```typescript
export async function downloadFromGitHubRelease(
  repoUrl: string,
  destination: string,
  allowPreRelease: boolean = false
): Promise<void> {
  // 1. 从 GitHub API 获取最新 Release
  const [owner, repo] = parseGitHubUrl(repoUrl);
  const apiUrl = `https://api.github.com/repos/${owner}/${repo}/releases`;
  
  const response = await fetch(apiUrl);
  const releases = await response.json();
  
  // 2. 选择合适的 Release
  const release = releases.find((r: any) => 
    allowPreRelease || !r.prerelease
  );
  
  if (!release) {
    throw new Error('No suitable release found');
  }
  
  // 3. 下载 tarball
  const tarballUrl = release.tarball_url;
  await downloadAndExtract(tarballUrl, destination);
}
```

## 加载流程

### 扩展发现和加载

```typescript
export function loadExtensions(
  extensionEnablementManager: ExtensionEnablementManager,
  workspaceDir: string = process.cwd(),
): GeminiCLIExtension[] {
  
  const settings = loadSettings(workspaceDir).merged;
  
  // 1. 加载用户扩展（~/.gemini/extensions）
  const allExtensions = [...loadUserExtensions()];

  // 2. 加载工作区扩展（如果信任且启用）
  if (
    isWorkspaceTrusted(settings).isTrusted &&
    (settings.experimental?.extensionManagement ?? true)
  ) {
    allExtensions.push(...getWorkspaceExtensions(workspaceDir));
  }

  // 3. 去重并应用启用规则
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

export function loadExtensionsFromDir(dir: string): GeminiCLIExtension[] {
  const storage = new Storage(dir);
  const extensionsDir = storage.getExtensionsDir();

  if (!fs.existsSync(extensionsDir)) {
    return [];
  }

  const extensions: GeminiCLIExtension[] = [];
  
  for (const entry of fs.readdirSync(extensionsDir)) {
    const extensionPath = path.join(extensionsDir, entry);
    
    if (!fs.statSync(extensionPath).isDirectory()) {
      continue;
    }

    try {
      const extension = loadExtensionFromPath(extensionPath);
      extensions.push(extension);
    } catch (error) {
      console.error(`Failed to load extension from ${extensionPath}:`, error);
    }
  }

  return extensions;
}
```

### 单个扩展加载

```typescript
function loadExtensionFromPath(extensionPath: string): GeminiCLIExtension {
  // 1. 读取配置文件
  const configPath = path.join(extensionPath, EXTENSIONS_CONFIG_FILENAME);
  const config: ExtensionConfig = JSON.parse(
    fs.readFileSync(configPath, 'utf-8')
  );

  // 2. 读取安装元数据
  const metadataPath = path.join(extensionPath, INSTALL_METADATA_FILENAME);
  let installMetadata: ExtensionInstallMetadata | undefined;
  if (fs.existsSync(metadataPath)) {
    installMetadata = JSON.parse(fs.readFileSync(metadataPath, 'utf-8'));
  }

  // 3. 加载上下文文件
  const contextFiles = loadContextFiles(config, extensionPath);

  // 4. 变量替换
  const context: LoadExtensionContext = {
    extensionPath,
    workspaceFolder: process.cwd(),
    env: process.env as Record<string, string>,
  };

  const mcpServers = config.mcpServers
    ? recursivelyHydrateStrings(config.mcpServers, context)
    : undefined;

  return {
    name: config.name,
    version: config.version,
    isActive: true,
    path: extensionPath,
    installMetadata,
    mcpServers,
    contextFiles,
    excludeTools: config.excludeTools,
  };
}

function loadContextFiles(
  config: ExtensionConfig,
  extensionPath: string
): string[] {
  if (!config.contextFileName) {
    return [];
  }

  const fileNames = Array.isArray(config.contextFileName)
    ? config.contextFileName
    : [config.contextFileName];

  const contextFiles: string[] = [];
  
  for (const fileName of fileNames) {
    const filePath = path.join(extensionPath, fileName);
    if (fs.existsSync(filePath)) {
      contextFiles.push(filePath);
    } else {
      console.warn(`Context file not found: ${filePath}`);
    }
  }

  return contextFiles;
}
```

## 命令行接口

### 扩展管理命令

```bash
# 安装扩展
gemini extensions install <source> [--ref <ref>] [--auto-update] [--pre-release]

# 卸载扩展
gemini extensions uninstall <name>

# 列出扩展
gemini extensions list

# 启用扩展
gemini extensions enable <name> [--scope <path>] [--recursive]

# 禁用扩展
gemini extensions disable <name> [--scope <path>] [--recursive]

# 更新扩展
gemini extensions update [<name>]

# 链接本地扩展（开发用）
gemini extensions link <path>

# 创建新扩展
gemini extensions new <name> [template]
```

### 命令行覆盖启用状态

```bash
# 仅启用指定扩展
gemini -e extension1,extension2

# 禁用所有扩展
gemini -e none
```

## 安全机制

### 1. 用户同意（Consent）

安装扩展时显示权限请求：

```typescript
function buildConsentMessage(
  config: ExtensionConfig,
  metadata: ExtensionInstallMetadata
): string {
  const permissions: string[] = [];
  
  // 分析 MCP Servers
  if (config.mcpServers) {
    for (const [name, server] of Object.entries(config.mcpServers)) {
      if (server.command) {
        permissions.push(`Execute command: ${server.command}`);
      }
      if (server.url || server.httpUrl) {
        permissions.push(`Network access: ${server.url || server.httpUrl}`);
      }
    }
  }
  
  return `
Extension: ${config.name} v${config.version}
Source: ${metadata.source}

This extension will have the following permissions:
${permissions.map(p => `  - ${p}`).join('\n')}

Do you want to proceed with the installation?
  `;
}
```

### 2. 工作区信任

工作区扩展只在信任的工作区加载：

```typescript
function isWorkspaceTrusted(settings: Settings): { isTrusted: boolean } {
  // 检查工作区是否在信任列表中
  const trustedFolders = settings.security?.trustedFolders || [];
  const currentDir = process.cwd();
  
  return {
    isTrusted: trustedFolders.some(folder => 
      currentDir.startsWith(folder)
    )
  };
}
```

### 3. 沙箱执行

MCP Servers 在独立进程中运行，受限于：
- 文件系统访问限制
- 网络访问限制
- 进程权限限制

## 性能优化

### 1. 延迟加载

- 扩展配置在需要时才读取
- MCP Servers 按需启动
- 上下文文件懒加载

### 2. 缓存

- 配置文件解析结果缓存
- 变量替换结果缓存
- 扩展列表缓存

### 3. 并发控制

- 限制同时运行的 MCP Server 数量
- 扩展安装/更新队列
- 超时控制

## 错误处理

### 1. 配置错误

```typescript
try {
  const config = JSON.parse(fs.readFileSync(configPath, 'utf-8'));
  validateExtensionConfig(config);
} catch (error) {
  console.error(`Invalid extension config: ${error.message}`);
  // 跳过此扩展，继续加载其他扩展
}
```

### 2. MCP Server 启动失败

```typescript
try {
  const server = await startMCPServer(config);
} catch (error) {
  console.error(`Failed to start MCP server ${name}: ${error.message}`);
  // 记录错误但不中断整体流程
}
```

### 3. 网络错误

```typescript
async function downloadWithRetry(url: string, maxRetries: number = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await download(url);
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await sleep(1000 * (i + 1));  // 指数退避
    }
  }
}
```

## 遥测和日志

```typescript
// 扩展安装事件
logExtensionInstallEvent({
  extensionName: 'example',
  source: 'https://github.com/user/extension',
  type: 'git',
  timestamp: new Date().toISOString(),
});

// 扩展启用事件
logExtensionEnableEvent({
  extensionName: 'example',
  scopePath: '/projects/work',
  includeSubdirs: true,
});

// 扩展卸载事件
logExtensionUninstallEvent({
  extensionName: 'example',
  reason: 'user_requested',
});
```

## 总结

Gemini CLI 扩展系统的技术实现特点：

1. **模块化设计**：清晰的职责分离，易于理解和维护
2. **标准协议**：基于 MCP 标准，无私有依赖
3. **灵活配置**：支持多种传输方式、变量替换、路径规则
4. **安全可靠**：用户同意、工作区信任、沙箱执行
5. **开发友好**：丰富的命令行工具、link 开发模式、详细错误信息

这些特性使其非常适合在其他 AI 工具中实现兼容。
