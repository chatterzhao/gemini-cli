# 扩展系统兼容性分析

## 研究目标

评估在自研 AI 工具中兼容 Gemini CLI Extensions 和 Claude Code Plugins 的技术可行性。

## 执行摘要

### 核心结论

✅ **Gemini CLI Extensions 完全可兼容** - 架构清晰，接口标准，无私有依赖  
⚠️ **Claude Code Plugins 部分可兼容** - 需要适配层，Hooks/Subagents 需要重新实现

### 推荐策略

1. **第一阶段**：实现 Gemini CLI Extension 完全兼容（工作量：中等）
2. **第二阶段**：实现 Claude Code Plugins MCP 服务器兼容（工作量：较小）
3. **第三阶段**：选择性实现 Subagents 和 Hooks（工作量：大）

---

## 一、Gemini CLI Extensions 技术分析

### 1.1 核心架构

```typescript
// 核心接口定义 (@google/gemini-cli-core)
interface GeminiCLIExtension {
  name: string;                     // 扩展名称
  version: string;                  // 版本号
  isActive: boolean;                // 是否激活
  path: string;                     // 安装路径
  installMetadata?: ExtensionInstallMetadata;
  mcpServers?: Record<string, MCPServerConfig>;  // MCP 服务器配置
  contextFiles: string[];           // 上下文文件列表
  excludeTools?: string[];          // 排除的工具
}

// 扩展配置文件 (gemini-extension.json)
interface ExtensionConfig {
  name: string;
  version: string;
  mcpServers?: Record<string, MCPServerConfig>;
  contextFileName?: string | string[];  // GEMINI.md 等
  excludeTools?: string[];
}

// MCP 服务器配置
class MCPServerConfig {
  // Stdio transport
  command?: string;          // 命令：node, python, etc.
  args?: string[];           // 参数
  env?: Record<string, string>;
  cwd?: string;
  
  // SSE transport
  url?: string;
  
  // HTTP transport
  httpUrl?: string;
  headers?: Record<string, string>;
  
  // WebSocket transport
  tcp?: string;
  
  // 元数据
  description?: string;
  includeTools?: string[];
  excludeTools?: string[];
  extensionName?: string;
  
  // OAuth 配置
  oauth?: MCPOAuthConfig;
  authProviderType?: AuthProviderType;
  
  // 服务账号配置
  targetAudience?: string;
  targetServiceAccount?: string;
}
```

### 1.2 安装机制

**支持的安装源：**
```typescript
interface ExtensionInstallMetadata {
  source: string;
  type: 'git' | 'local' | 'link' | 'github-release';
  releaseTag?: string;        // GitHub Release 标签
  ref?: string;               // Git ref (branch/tag/commit)
  autoUpdate?: boolean;       // 自动更新
  allowPreRelease?: boolean;  // 允许预发布版本
}
```

**安装流程：**
1. 解析安装源（Git URL/本地路径/GitHub Release）
2. 下载/克隆到临时目录
3. 验证 `gemini-extension.json` 存在且有效
4. 请求用户同意（consent）
5. 复制到用户扩展目录 `~/.gemini/extensions/<name>`
6. 保存安装元数据到 `.gemini-extension-install.json`
7. 默认启用扩展

### 1.3 启用/禁用机制

**ExtensionEnablementManager 设计：**
```typescript
class ExtensionEnablementManager {
  // 配置文件：~/.gemini/extension-enablement.json
  
  // 判断扩展在指定路径是否启用
  isEnabled(extensionName: string, currentPath: string): boolean
  
  // 启用扩展（支持路径规则）
  enable(extensionName: string, includeSubdirs: boolean, scopePath: string)
  
  // 禁用扩展
  disable(extensionName: string, includeSubdirs: boolean, scopePath: string)
  
  // 移除扩展配置
  remove(extensionName: string)
}
```

**路径规则示例：**
```json
{
  "my-extension": {
    "overrides": [
      "/projects/work/*",     // 在 /projects/work 及子目录启用
      "!/projects/work/legacy/*"  // 但在 legacy 子目录禁用
    ]
  }
}
```

### 1.4 变量替换系统

**支持的变量：**
```typescript
// 在 mcpServers 配置中可用
${extensionPath}     // 扩展安装路径
${/}                 // 路径分隔符（跨平台）
${workspaceFolder}   // 工作区根目录
${env:VAR_NAME}      // 环境变量
```

**示例：**
```json
{
  "mcpServers": {
    "myServer": {
      "command": "node",
      "args": ["${extensionPath}${/}dist${/}server.js"],
      "cwd": "${extensionPath}",
      "env": {
        "API_KEY": "${env:MY_API_KEY}"
      }
    }
  }
}
```

### 1.5 自定义命令系统

**命令文件结构：**
```
my-extension/
  commands/
    fs/
      grep-code.toml      → 命令: /fs:grep-code
      list-files.toml     → 命令: /fs:list-files
    dev/
      test.toml          → 命令: /dev:test
```

**命令文件格式 (TOML)：**
```toml
prompt = """
Please summarize the findings for the pattern `{{args}}`.

Search Results:
!{grep -r {{args}} .}
"""
```

**变量：**
- `{{args}}` - 命令参数
- `!{command}` - 执行 shell 命令并插入输出

### 1.6 上下文文件系统

**配置方式：**
```json
{
  "name": "my-extension",
  "contextFileName": "GEMINI.md"  // 或数组: ["GEMINI.md", "CONTEXT.md"]
}
```

**加载机制：**
- 扩展激活时，读取指定的 Markdown 文件
- 内容作为系统提示词的一部分注入
- 每个会话都会包含这些上下文

---

## 二、Claude Code Plugins 技术分析

### 2.1 核心架构（基于文档推测）

```json
// plugin.json 结构
{
  "name": "my-awesome-plugin",
  "description": "插件描述",
  "version": "1.0.0",
  
  // 斜杠命令
  "commands": "./commands/",
  
  // 子智能体
  "agents": "./agents/",
  
  // 钩子系统
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "./scripts/validate.sh"
          }
        ]
      }
    ]
  },
  
  // MCP 服务器
  "mcpServers": {
    "my-server": {
      "command": "./servers/my-server",
      "args": ["--config", "./config.json"]
    }
  }
}
```

```json
// marketplace.json 结构
{
  "name": "company-tools",
  "owner": {
    "name": "DevTools Team",
    "email": "devtools@company.com"
  },
  "plugins": [
    {
      "name": "code-formatter",
      "source": "./plugins/formatter",
      "description": "代码自动格式化",
      "version": "2.1.0"
    },
    {
      "name": "deployment-tools",
      "source": {
        "source": "github",
        "repo": "company/deploy-plugin"
      },
      "description": "部署自动化工具"
    }
  ]
}
```

### 2.2 插件市场机制

**添加市场：**
```bash
/plugin marketplace add owner/repo
/plugin marketplace add https://gitlab.com/company/plugins.git
/plugin marketplace add ./my-local-marketplace  # 本地开发
```

**团队配置：**
```json
// .claude/settings.json
{
  "extraKnownMarketplaces": {
    "team-tools": {
      "source": {
        "source": "github",
        "repo": "your-org/claude-plugins"
      }
    }
  }
}
```

### 2.3 组件类型

#### 2.3.1 斜杠命令 (Slash Commands)
- 类似 Gemini CLI 的自定义命令
- 快捷方式，触发预定义的操作流程

#### 2.3.2 子智能体 (Subagents)
- 专门用途的开发智能体
- 独立的 AI 代理，有特定的系统提示词和能力
- **这是 Claude Code 独有的特性**

#### 2.3.3 MCP 服务器
- 与 Gemini CLI 相同的 MCP 协议
- 配置格式类似但不完全相同

#### 2.3.4 钩子 (Hooks)
- 在关键工作流节点自动触发
- 例如：PostToolUse（工具使用后）
- 可以执行命令、运行脚本
- **这是 Claude Code 独有的特性**

### 2.4 按需开关机制

- 可以安装多个插件
- 通过交互式菜单按需启用/禁用
- 空格键切换，`u` 更新，Delete 卸载
- 减少系统提示词复杂度

---

## 三、兼容性评估

### 3.1 Gemini CLI Extensions 兼容性

#### ✅ 完全可兼容的组件

| 组件 | 难度 | 说明 |
|------|------|------|
| MCP Servers | 低 | 标准 MCP 协议，直接集成即可 |
| Context Files | 低 | 简单的文件读取和注入 |
| Custom Commands | 中 | 需要实现 TOML 解析和变量替换 |
| 安装系统 | 中 | Git 克隆、文件复制等标准操作 |
| 启用/禁用管理 | 中 | 需要实现路径规则匹配逻辑 |

#### 实现要点

**1. 配置文件加载**
```typescript
// 伪代码示例
class ExtensionLoader {
  async loadExtension(extensionPath: string): Promise<Extension> {
    const configPath = path.join(extensionPath, 'gemini-extension.json');
    const config = JSON.parse(await fs.readFile(configPath, 'utf-8'));
    
    return {
      name: config.name,
      version: config.version,
      path: extensionPath,
      mcpServers: this.parseMCPServers(config.mcpServers, extensionPath),
      contextFiles: this.loadContextFiles(config.contextFileName, extensionPath),
      customCommands: this.loadCommands(extensionPath),
    };
  }
  
  parseMCPServers(servers: any, extensionPath: string) {
    // 变量替换
    return recursivelyReplaceVariables(servers, {
      extensionPath,
      '/': path.sep,
      // ... 其他变量
    });
  }
}
```

**2. 命令加载**
```typescript
class CommandLoader {
  loadCommandsFromExtension(extensionPath: string): Command[] {
    const commandsDir = path.join(extensionPath, 'commands');
    const commands = [];
    
    // 递归扫描 commands 目录
    for (const [group, files] of scanDirectory(commandsDir)) {
      for (const file of files) {
        const toml = parseToml(file);
        commands.push({
          name: `/${group}:${path.basename(file, '.toml')}`,
          prompt: toml.prompt,
        });
      }
    }
    
    return commands;
  }
}
```

**3. 安装流程**
```typescript
async function installExtension(source: string) {
  // 1. 确定源类型
  const sourceType = detectSourceType(source);
  
  // 2. 下载到临时目录
  const tempDir = await downloadExtension(source, sourceType);
  
  // 3. 验证配置文件
  validateExtensionConfig(tempDir);
  
  // 4. 请求用户同意（显示权限、访问范围等）
  await requestUserConsent(tempDir);
  
  // 5. 安装到扩展目录
  const extensionsDir = getExtensionsDirectory();
  const extensionName = readExtensionName(tempDir);
  await fs.copy(tempDir, path.join(extensionsDir, extensionName));
  
  // 6. 保存安装元数据
  saveInstallMetadata(extensionName, { source, sourceType });
  
  // 7. 默认启用
  extensionManager.enable(extensionName);
}
```

### 3.2 Claude Code Plugins 兼容性

#### ✅ 可兼容的组件

| 组件 | 难度 | 说明 |
|------|------|------|
| MCP Servers | 低 | 与 Gemini CLI 相同，标准协议 |
| Slash Commands | 低 | 概念与 Custom Commands 相同 |

#### ⚠️ 需要适配的组件

| 组件 | 难度 | 说明 |
|------|------|------|
| Plugin Marketplace | 中 | 需要实现 marketplace.json 解析和插件发现 |
| 按需开关 | 低 | 实现运行时启用/禁用机制 |

#### ❌ 难以兼容的组件

| 组件 | 难度 | 说明 |
|------|------|------|
| Subagents | 高 | 需要多智能体架构支持，依赖 Claude Code 内部实现 |
| Hooks | 高 | 需要在工具执行流程中插入钩子点，架构侵入性强 |

#### 部分兼容实现方案

**1. MCP 服务器兼容**
```typescript
// 适配 Claude Code plugin.json 格式
class ClaudePluginAdapter {
  async loadPlugin(pluginPath: string): Promise<Extension> {
    const config = JSON.parse(await fs.readFile(
      path.join(pluginPath, 'plugin.json')
    ));
    
    // 将 Claude Code 格式转换为内部格式
    return {
      name: config.name,
      version: config.version,
      mcpServers: this.adaptMCPServers(config.mcpServers),
      commands: await this.loadCommands(config.commands, pluginPath),
      // 忽略 agents 和 hooks（暂不支持）
    };
  }
  
  adaptMCPServers(servers: any) {
    // Claude Code 的 MCP 配置格式可能略有不同
    // 需要转换为标准格式
    return Object.entries(servers).map(([name, cfg]) => ({
      name,
      command: cfg.command,
      args: cfg.args || [],
      // ... 映射其他字段
    }));
  }
}
```

**2. Marketplace 支持**
```typescript
class MarketplaceManager {
  async addMarketplace(source: string) {
    // 下载 marketplace.json
    const marketplace = await this.fetchMarketplace(source);
    
    // 缓存到本地
    this.saveMarketplace(marketplace.name, marketplace);
  }
  
  async fetchMarketplace(source: string): Promise<Marketplace> {
    if (source.includes('github.com')) {
      // 从 GitHub 仓库获取 .claude-plugin/marketplace.json
      return await this.fetchFromGitHub(source);
    } else if (source.startsWith('./')) {
      // 本地市场
      return await this.loadLocalMarketplace(source);
    }
    // ... 其他源类型
  }
  
  async listPlugins(marketplaceName: string): Promise<PluginInfo[]> {
    const marketplace = this.loadMarketplace(marketplaceName);
    return marketplace.plugins;
  }
  
  async installPlugin(pluginName: string, marketplaceName: string) {
    const marketplace = this.loadMarketplace(marketplaceName);
    const plugin = marketplace.plugins.find(p => p.name === pluginName);
    
    // 根据 plugin.source 安装
    await this.installFromSource(plugin.source);
  }
}
```

**3. Subagents 和 Hooks 的替代方案**

由于这两个特性高度依赖 Claude Code 的内部架构，完全兼容不现实。可以考虑：

**Subagents 替代方案：**
- 将 Subagent 转换为"专用模式"或"角色预设"
- 通过特殊的系统提示词模拟子智能体行为
- 例如：`/agent:code-reviewer` → 加载代码审查专用提示词

```typescript
// 简化版 Subagent 支持
class SubagentAdapter {
  async loadSubagent(agentPath: string): Promise<AgentPreset> {
    const agentConfig = await this.loadAgentConfig(agentPath);
    
    return {
      name: agentConfig.name,
      systemPrompt: agentConfig.systemPrompt,
      tools: agentConfig.tools || [],
      // 作为一个预设角色，而不是独立的智能体
    };
  }
  
  applySubagent(agentName: string) {
    const agent = this.getAgent(agentName);
    
    // 修改当前会话的系统提示词
    session.appendSystemPrompt(agent.systemPrompt);
    
    // 启用特定工具
    session.enableTools(agent.tools);
  }
}
```

**Hooks 替代方案：**
- 在关键操作后提供"回调点"
- 让用户手动触发验证命令
- 或者实现简化版的自动钩子（仅支持有限场景）

```typescript
// 简化版 Hooks 支持
class HookManager {
  private hooks: Map<string, Hook[]> = new Map();
  
  registerHook(event: string, hook: Hook) {
    if (!this.hooks.has(event)) {
      this.hooks.set(event, []);
    }
    this.hooks.get(event)!.push(hook);
  }
  
  async triggerHooks(event: string, context: any) {
    const hooks = this.hooks.get(event) || [];
    
    for (const hook of hooks) {
      if (hook.matcher && !this.matchesPattern(context, hook.matcher)) {
        continue;
      }
      
      try {
        await this.executeHook(hook, context);
      } catch (error) {
        console.error(`Hook execution failed:`, error);
        // 决定是否继续或中断
      }
    }
  }
  
  private async executeHook(hook: Hook, context: any) {
    if (hook.type === 'command') {
      await execCommand(hook.command, context);
    }
    // ... 其他钩子类型
  }
}

// 在工具执行后调用
async function afterToolUse(tool: string, result: any) {
  await hookManager.triggerHooks('PostToolUse', { tool, result });
}
```

---

## 四、推荐实现方案

### 4.1 统一扩展系统架构

```
┌─────────────────────────────────────────────────────────┐
│           Your AI Tool Extension System                 │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ┌──────────────┐        ┌──────────────┐              │
│  │   Gemini     │        │   Claude     │              │
│  │   Adapter    │        │   Adapter    │              │
│  └──────┬───────┘        └──────┬───────┘              │
│         │                       │                       │
│         └───────────┬───────────┘                       │
│                     │                                   │
│           ┌─────────▼──────────┐                        │
│           │  Unified Extension │                        │
│           │     Interface      │                        │
│           └─────────┬──────────┘                        │
│                     │                                   │
│     ┌───────────────┼───────────────┐                   │
│     │               │               │                   │
│  ┌──▼───┐    ┌──────▼─────┐   ┌────▼────┐              │
│  │ MCP  │    │  Commands  │   │ Context │              │
│  │Server│    │   System   │   │  Files  │              │
│  └──────┘    └────────────┘   └─────────┘              │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 4.2 统一扩展接口

```typescript
// 内部统一的扩展表示
interface UnifiedExtension {
  // 基本信息
  id: string;
  name: string;
  version: string;
  description?: string;
  author?: string;
  
  // 来源信息
  source: {
    type: 'gemini-cli' | 'claude-code' | 'native';
    originalFormat?: any;  // 保存原始配置用于更新
  };
  
  // 安装信息
  installPath: string;
  installMetadata: InstallMetadata;
  
  // 功能组件
  mcpServers: MCPServerConfig[];
  commands: Command[];
  contextFiles: string[];
  
  // 可选功能（仅部分源支持）
  subagents?: Subagent[];     // 仅 Claude Code
  hooks?: Hook[];             // 仅 Claude Code
  
  // 状态
  enabled: boolean;
  enablementRules?: EnablementRule[];
}

// 适配器接口
interface ExtensionAdapter {
  canHandle(source: string): boolean;
  load(extensionPath: string): Promise<UnifiedExtension>;
  install(source: string): Promise<string>;  // 返回扩展 ID
  update(extensionId: string): Promise<void>;
  uninstall(extensionId: string): Promise<void>;
}
```

### 4.3 实现路线图

#### 阶段 1：核心基础设施（2-3 周）

- [ ] 扩展管理器核心
  - 扩展注册表
  - 安装/卸载/更新逻辑
  - 启用/禁用管理
  
- [ ] MCP Server 集成
  - 标准 MCP 协议支持
  - Server 生命周期管理
  - 错误处理和重启

- [ ] 基础配置系统
  - 扩展目录管理
  - 配置文件读写
  - 变量替换引擎

#### 阶段 2：Gemini CLI 完全兼容（2-3 周）

- [ ] Gemini CLI 适配器
  - `gemini-extension.json` 解析
  - Context Files 加载
  - 安装系统（Git/Local/GitHub Release）
  
- [ ] 自定义命令系统
  - TOML 命令解析
  - 命令注册和执行
  - Shell 命令集成
  
- [ ] 扩展启用规则
  - 路径规则匹配
  - Override 管理
  - Glob 模式支持

- [ ] 测试和验证
  - 安装官方扩展测试
  - 兼容性测试套件

#### 阶段 3：Claude Code 基础兼容（1-2 周）

- [ ] Claude Code 适配器
  - `plugin.json` 解析
  - Marketplace 系统
  - 基础插件安装
  
- [ ] MCP Server 格式适配
  - 配置格式转换
  - 变量映射
  
- [ ] 斜杠命令支持
  - 命令加载
  - 格式转换

#### 阶段 4：高级特性（选择性实现，3-4 周）

- [ ] 简化版 Subagent 支持
  - 角色预设系统
  - 系统提示词管理
  
- [ ] 有限的 Hook 支持
  - PostToolUse 钩子
  - 简单的命令执行
  
- [ ] UI 增强
  - 扩展市场浏览器
  - 交互式管理界面
  - 扩展搜索和推荐

### 4.4 核心代码示例

```typescript
// main.ts - 扩展管理器主入口
export class ExtensionManager {
  private adapters: ExtensionAdapter[] = [];
  private extensions: Map<string, UnifiedExtension> = new Map();
  private enablementManager: EnablementManager;
  
  constructor(private configDir: string) {
    this.enablementManager = new EnablementManager(configDir);
    
    // 注册适配器
    this.registerAdapter(new GeminiCliAdapter());
    this.registerAdapter(new ClaudeCodeAdapter());
  }
  
  registerAdapter(adapter: ExtensionAdapter) {
    this.adapters.push(adapter);
  }
  
  async install(source: string): Promise<string> {
    // 1. 选择合适的适配器
    const adapter = this.adapters.find(a => a.canHandle(source));
    if (!adapter) {
      throw new Error(`No adapter found for source: ${source}`);
    }
    
    // 2. 使用适配器安装
    const extensionId = await adapter.install(source);
    
    // 3. 加载扩展
    const extension = await adapter.load(
      this.getExtensionPath(extensionId)
    );
    
    // 4. 注册扩展
    this.extensions.set(extensionId, extension);
    
    // 5. 默认启用
    this.enablementManager.enable(extensionId);
    
    return extensionId;
  }
  
  getEnabledExtensions(workspacePath: string): UnifiedExtension[] {
    return Array.from(this.extensions.values())
      .filter(ext => 
        this.enablementManager.isEnabled(ext.id, workspacePath)
      );
  }
  
  async loadMCPServers(workspacePath: string): Promise<MCPServer[]> {
    const enabled = this.getEnabledExtensions(workspacePath);
    const servers: MCPServer[] = [];
    
    for (const ext of enabled) {
      for (const config of ext.mcpServers) {
        const server = await this.createMCPServer(config, ext);
        servers.push(server);
      }
    }
    
    return servers;
  }
  
  getCommands(workspacePath: string): Command[] {
    const enabled = this.getEnabledExtensions(workspacePath);
    return enabled.flatMap(ext => ext.commands);
  }
  
  getContextFiles(workspacePath: string): string[] {
    const enabled = this.getEnabledExtensions(workspacePath);
    return enabled.flatMap(ext => ext.contextFiles);
  }
}

// gemini-adapter.ts - Gemini CLI 适配器实现
export class GeminiCliAdapter implements ExtensionAdapter {
  canHandle(source: string): boolean {
    // 检查是否为 Gemini CLI 扩展
    // 通过检查 gemini-extension.json 的存在来判断
    return true;  // 简化实现
  }
  
  async load(extensionPath: string): Promise<UnifiedExtension> {
    const configPath = path.join(extensionPath, 'gemini-extension.json');
    const config = JSON.parse(await fs.readFile(configPath, 'utf-8'));
    
    return {
      id: config.name,
      name: config.name,
      version: config.version,
      source: {
        type: 'gemini-cli',
        originalFormat: config,
      },
      installPath: extensionPath,
      installMetadata: await this.loadInstallMetadata(extensionPath),
      mcpServers: await this.loadMCPServers(config, extensionPath),
      commands: await this.loadCommands(extensionPath),
      contextFiles: await this.loadContextFiles(config, extensionPath),
      enabled: true,
    };
  }
  
  async install(source: string): Promise<string> {
    // 1. 确定源类型
    const sourceType = this.detectSourceType(source);
    
    // 2. 下载到临时目录
    const tempDir = await this.downloadSource(source, sourceType);
    
    // 3. 验证是 Gemini CLI 扩展
    const config = await this.readConfig(tempDir);
    
    // 4. 复制到扩展目录
    const extensionDir = this.getExtensionDir(config.name);
    await fs.copy(tempDir, extensionDir);
    
    // 5. 保存安装元数据
    await this.saveInstallMetadata(extensionDir, {
      source,
      type: sourceType,
      installedAt: new Date().toISOString(),
    });
    
    return config.name;
  }
  
  private async loadMCPServers(
    config: any, 
    extensionPath: string
  ): Promise<MCPServerConfig[]> {
    if (!config.mcpServers) return [];
    
    const servers = [];
    for (const [name, serverConfig] of Object.entries(config.mcpServers)) {
      servers.push({
        name,
        ...this.resolveVariables(serverConfig, { extensionPath }),
      });
    }
    return servers;
  }
  
  private async loadCommands(extensionPath: string): Promise<Command[]> {
    const commandsDir = path.join(extensionPath, 'commands');
    if (!await this.exists(commandsDir)) return [];
    
    const commands = [];
    const walker = this.walkDirectory(commandsDir);
    
    for await (const file of walker) {
      if (file.endsWith('.toml')) {
        const command = await this.parseCommandFile(file);
        commands.push(command);
      }
    }
    
    return commands;
  }
  
  private resolveVariables(obj: any, context: any): any {
    // 递归替换 ${extensionPath}, ${/} 等变量
    // 实现省略...
  }
}

// claude-adapter.ts - Claude Code 适配器实现
export class ClaudeCodeAdapter implements ExtensionAdapter {
  canHandle(source: string): boolean {
    // 检查是否为 Claude Code 插件
    return true;  // 简化实现
  }
  
  async load(extensionPath: string): Promise<UnifiedExtension> {
    const configPath = path.join(extensionPath, 'plugin.json');
    const config = JSON.parse(await fs.readFile(configPath, 'utf-8'));
    
    return {
      id: config.name,
      name: config.name,
      version: config.version,
      description: config.description,
      source: {
        type: 'claude-code',
        originalFormat: config,
      },
      installPath: extensionPath,
      installMetadata: await this.loadInstallMetadata(extensionPath),
      mcpServers: this.adaptMCPServers(config.mcpServers, extensionPath),
      commands: await this.loadCommands(config.commands, extensionPath),
      contextFiles: [],  // Claude Code 可能没有明确的 context files
      
      // Claude Code 特有功能（简化支持）
      subagents: await this.loadSubagents(config.agents, extensionPath),
      hooks: this.parseHooks(config.hooks),
      
      enabled: true,
    };
  }
  
  private adaptMCPServers(
    servers: any, 
    extensionPath: string
  ): MCPServerConfig[] {
    if (!servers) return [];
    
    return Object.entries(servers).map(([name, cfg]: [string, any]) => ({
      name,
      command: cfg.command,
      args: cfg.args || [],
      cwd: cfg.cwd || extensionPath,
      // 映射其他字段...
    }));
  }
  
  private async loadSubagents(
    agentsPath: string, 
    extensionPath: string
  ): Promise<Subagent[]> {
    if (!agentsPath) return [];
    
    // 简化实现：将 subagent 转换为角色预设
    const agentsDir = path.join(extensionPath, agentsPath);
    // ... 加载 agent 配置
    return [];
  }
  
  private parseHooks(hooksConfig: any): Hook[] {
    if (!hooksConfig) return [];
    
    const hooks: Hook[] = [];
    for (const [event, hookList] of Object.entries(hooksConfig)) {
      for (const hookDef of hookList as any[]) {
        hooks.push({
          event,
          matcher: hookDef.matcher,
          type: hookDef.hooks[0]?.type,
          command: hookDef.hooks[0]?.command,
        });
      }
    }
    return hooks;
  }
}
```

---

## 五、技术难点和解决方案

### 5.1 变量替换系统

**难点：**两个系统都有变量，但语法和可用变量不同。

**解决方案：**
```typescript
class VariableResolver {
  private variables: Map<string, string> = new Map();
  
  constructor(context: {
    extensionPath: string;
    workspaceFolder: string;
    env: Record<string, string>;
  }) {
    this.variables.set('extensionPath', context.extensionPath);
    this.variables.set('workspaceFolder', context.workspaceFolder);
    this.variables.set('/', path.sep);
    
    // 环境变量
    for (const [key, value] of Object.entries(context.env)) {
      this.variables.set(`env:${key}`, value);
    }
  }
  
  resolve(template: string): string {
    return template.replace(/\$\{([^}]+)\}/g, (match, varName) => {
      const value = this.variables.get(varName);
      if (value === undefined) {
        console.warn(`Unknown variable: ${varName}`);
        return match;  // 保持原样
      }
      return value;
    });
  }
  
  resolveObject<T>(obj: T): T {
    if (typeof obj === 'string') {
      return this.resolve(obj) as any;
    }
    if (Array.isArray(obj)) {
      return obj.map(item => this.resolveObject(item)) as any;
    }
    if (typeof obj === 'object' && obj !== null) {
      const result: any = {};
      for (const [key, value] of Object.entries(obj)) {
        result[key] = this.resolveObject(value);
      }
      return result;
    }
    return obj;
  }
}
```

### 5.2 安装源处理

**难点：**支持多种安装源（Git、GitHub Release、Local、Link）。

**解决方案：**
```typescript
interface InstallSource {
  detect(source: string): boolean;
  download(source: string, destination: string): Promise<void>;
}

class GitInstallSource implements InstallSource {
  detect(source: string): boolean {
    return source.startsWith('http') || 
           source.startsWith('git@') || 
           source.startsWith('sso://');
  }
  
  async download(source: string, destination: string): Promise<void> {
    await exec(`git clone ${source} ${destination}`);
  }
}

class GitHubReleaseSource implements InstallSource {
  detect(source: string): boolean {
    return source.includes('github.com') && 
           !source.endsWith('.git');
  }
  
  async download(source: string, destination: string): Promise<void> {
    // 从 GitHub Releases 下载最新版本
    const release = await this.getLatestRelease(source);
    await this.downloadAsset(release.assets[0].url, destination);
  }
}

class LocalInstallSource implements InstallSource {
  detect(source: string): boolean {
    return fs.existsSync(source);
  }
  
  async download(source: string, destination: string): Promise<void> {
    await fs.copy(source, destination);
  }
}

class InstallSourceManager {
  private sources: InstallSource[] = [
    new GitInstallSource(),
    new GitHubReleaseSource(),
    new LocalInstallSource(),
  ];
  
  async download(source: string, destination: string): Promise<void> {
    const handler = this.sources.find(s => s.detect(source));
    if (!handler) {
      throw new Error(`Unsupported install source: ${source}`);
    }
    await handler.download(source, destination);
  }
}
```

### 5.3 启用规则匹配

**难点：**Gemini CLI 的路径规则支持 Glob 和否定规则。

**解决方案：**
```typescript
class EnablementRule {
  constructor(
    private pattern: string,
    private isNegative: boolean,
    private includeSubdirs: boolean
  ) {}
  
  matches(path: string): boolean {
    const regex = this.patternToRegex(this.pattern, this.includeSubdirs);
    return regex.test(this.normalizePath(path));
  }
  
  private patternToRegex(pattern: string, includeSubdirs: boolean): RegExp {
    let regexStr = pattern
      .replace(/[.+?^${}()|[\]\\]/g, '\\$&')  // 转义特殊字符
      .replace(/\*/g, '.*');  // * 转为 .*
    
    if (includeSubdirs) {
      regexStr += '.*';
    }
    
    return new RegExp(`^${regexStr}$`);
  }
  
  private normalizePath(p: string): string {
    return p.replace(/\\/g, '/').replace(/^([^/])/, '/$1');
  }
}

class EnablementManager {
  private rules: Map<string, EnablementRule[]> = new Map();
  
  isEnabled(extensionId: string, currentPath: string): boolean {
    const rules = this.rules.get(extensionId) || [];
    
    // 默认启用
    let enabled = true;
    
    // 按顺序应用规则，最后匹配的规则生效
    for (const rule of rules) {
      if (rule.matches(currentPath)) {
        enabled = !rule.isNegative;
      }
    }
    
    return enabled;
  }
  
  addRule(extensionId: string, rule: EnablementRule) {
    if (!this.rules.has(extensionId)) {
      this.rules.set(extensionId, []);
    }
    this.rules.get(extensionId)!.push(rule);
  }
}
```

### 5.4 Marketplace 实现

**难点：**Claude Code 的 Marketplace 系统需要从多个源聚合插件。

**解决方案：**
```typescript
interface MarketplaceSource {
  name: string;
  url: string;
  type: 'github' | 'gitlab' | 'local';
}

interface MarketplacePlugin {
  name: string;
  description: string;
  version: string;
  source: string | { source: string; repo: string };
  marketplace: string;
}

class MarketplaceManager {
  private marketplaces: Map<string, MarketplaceSource> = new Map();
  private pluginCache: Map<string, MarketplacePlugin[]> = new Map();
  
  async addMarketplace(source: string): Promise<string> {
    const marketplace = await this.fetchMarketplace(source);
    this.marketplaces.set(marketplace.name, {
      name: marketplace.name,
      url: source,
      type: this.detectSourceType(source),
    });
    
    // 缓存插件列表
    await this.refreshMarketplace(marketplace.name);
    
    return marketplace.name;
  }
  
  async refreshMarketplace(name: string): Promise<void> {
    const source = this.marketplaces.get(name);
    if (!source) throw new Error(`Marketplace not found: ${name}`);
    
    const marketplace = await this.fetchMarketplace(source.url);
    const plugins = marketplace.plugins.map(p => ({
      ...p,
      marketplace: name,
    }));
    
    this.pluginCache.set(name, plugins);
  }
  
  listPlugins(marketplaceName?: string): MarketplacePlugin[] {
    if (marketplaceName) {
      return this.pluginCache.get(marketplaceName) || [];
    }
    
    // 返回所有市场的插件
    return Array.from(this.pluginCache.values()).flat();
  }
  
  async installPlugin(pluginName: string, marketplaceName: string): Promise<void> {
    const plugins = this.pluginCache.get(marketplaceName) || [];
    const plugin = plugins.find(p => p.name === pluginName);
    
    if (!plugin) {
      throw new Error(`Plugin not found: ${pluginName}`);
    }
    
    // 确定安装源
    const source = typeof plugin.source === 'string'
      ? plugin.source
      : `https://github.com/${plugin.source.repo}`;
    
    // 使用扩展管理器安装
    await extensionManager.install(source);
  }
  
  private async fetchMarketplace(source: string): Promise<any> {
    if (source.includes('github.com')) {
      return await this.fetchFromGitHub(source);
    } else if (source.startsWith('./')) {
      return await this.loadLocalMarketplace(source);
    }
    throw new Error(`Unsupported marketplace source: ${source}`);
  }
  
  private async fetchFromGitHub(repoUrl: string): Promise<any> {
    // 提取 owner/repo
    const match = repoUrl.match(/github\.com[/:]([\w-]+)\/([\w-]+)/);
    if (!match) throw new Error('Invalid GitHub URL');
    
    const [, owner, repo] = match;
    
    // 从 GitHub API 获取 .claude-plugin/marketplace.json
    const url = `https://raw.githubusercontent.com/${owner}/${repo}/main/.claude-plugin/marketplace.json`;
    const response = await fetch(url);
    return await response.json();
  }
}
```

---

## 六、性能和安全考虑

### 6.1 性能优化

**1. 延迟加载**
- 只在需要时加载扩展
- MCP Server 按需启动
- 命令系统懒加载

**2. 缓存策略**
- 缓存已解析的配置文件
- 缓存 Marketplace 插件列表
- 缓存变量替换结果

**3. 并发控制**
- 限制同时运行的 MCP Server 数量
- 扩展安装队列
- 更新操作防抖

### 6.2 安全措施

**1. 权限请求**
```typescript
interface ExtensionPermissions {
  fileSystemAccess: {
    read?: string[];   // 允许读取的路径模式
    write?: string[];  // 允许写入的路径模式
  };
  networkAccess: {
    domains?: string[];  // 允许访问的域名
  };
  shellCommands: {
    allowed?: string[];  // 允许执行的命令
  };
}

class ConsentManager {
  async requestConsent(
    extension: UnifiedExtension
  ): Promise<boolean> {
    const permissions = this.analyzePermissions(extension);
    
    // 显示权限请求对话框
    return await this.showConsentDialog({
      extensionName: extension.name,
      permissions,
      source: extension.installMetadata.source,
    });
  }
  
  private analyzePermissions(
    extension: UnifiedExtension
  ): ExtensionPermissions {
    const permissions: ExtensionPermissions = {
      fileSystemAccess: { read: [], write: [] },
      networkAccess: { domains: [] },
      shellCommands: { allowed: [] },
    };
    
    // 分析 MCP Server 命令
    for (const server of extension.mcpServers) {
      if (server.command) {
        permissions.shellCommands.allowed!.push(server.command);
      }
      if (server.url || server.httpUrl) {
        const url = new URL(server.url || server.httpUrl!);
        permissions.networkAccess.domains!.push(url.hostname);
      }
    }
    
    // 分析自定义命令中的 shell 命令
    for (const command of extension.commands) {
      const shellCommands = this.extractShellCommands(command.prompt);
      permissions.shellCommands.allowed!.push(...shellCommands);
    }
    
    return permissions;
  }
}
```

**2. 沙箱隔离**
- MCP Server 在独立进程中运行
- 限制文件系统访问范围
- 网络请求白名单

**3. 代码签名验证**
- 验证 GitHub Release 签名
- 检查已知恶意扩展
- 社区信任评分

---

## 七、测试策略

### 7.1 单元测试

```typescript
describe('ExtensionManager', () => {
  it('should install Gemini CLI extension', async () => {
    const manager = new ExtensionManager('/tmp/test-config');
    const id = await manager.install('https://github.com/example/ext.git');
    
    expect(id).toBe('ext');
    expect(manager.isInstalled('ext')).toBe(true);
  });
  
  it('should load MCP servers from extension', async () => {
    const manager = new ExtensionManager('/tmp/test-config');
    await manager.install('./fixtures/test-extension');
    
    const servers = await manager.loadMCPServers('/workspace');
    expect(servers).toHaveLength(1);
    expect(servers[0].name).toBe('test-server');
  });
});

describe('GeminiCliAdapter', () => {
  it('should parse gemini-extension.json', async () => {
    const adapter = new GeminiCliAdapter();
    const ext = await adapter.load('./fixtures/gemini-extension');
    
    expect(ext.name).toBe('test-extension');
    expect(ext.mcpServers).toHaveLength(1);
    expect(ext.commands).toHaveLength(2);
  });
  
  it('should resolve variables in config', async () => {
    const adapter = new GeminiCliAdapter();
    const ext = await adapter.load('./fixtures/var-extension');
    
    const server = ext.mcpServers[0];
    expect(server.args[0]).toContain('/dist/server.js');
    expect(server.args[0]).not.toContain('${extensionPath}');
  });
});
```

### 7.2 集成测试

```typescript
describe('Extension System Integration', () => {
  it('should install and use Gemini CLI extension', async () => {
    const manager = new ExtensionManager('/tmp/test-config');
    
    // 安装官方扩展
    await manager.install('https://github.com/gemini-cli-extensions/nanobanana');
    
    // 加载扩展
    const extensions = manager.getEnabledExtensions('/workspace');
    expect(extensions).toHaveLength(1);
    
    // 验证 MCP Server 可用
    const servers = await manager.loadMCPServers('/workspace');
    expect(servers.some(s => s.name === 'nanobanana')).toBe(true);
    
    // 验证命令可用
    const commands = manager.getCommands('/workspace');
    expect(commands.some(c => c.name.includes('nanobanana'))).toBe(true);
  });
  
  it('should handle enablement rules correctly', async () => {
    const manager = new ExtensionManager('/tmp/test-config');
    await manager.install('./fixtures/test-extension');
    
    // 全局禁用
    manager.disable('test-extension', '/');
    expect(manager.isEnabled('test-extension', '/workspace')).toBe(false);
    
    // 特定目录启用
    manager.enable('test-extension', '/workspace/project');
    expect(manager.isEnabled('test-extension', '/workspace/project')).toBe(true);
    expect(manager.isEnabled('test-extension', '/other')).toBe(false);
  });
});
```

### 7.3 兼容性测试

创建测试套件，安装并测试：
- 前 10 个热门 Gemini CLI Extensions
- 前 5 个 Claude Code Plugins
- 验证所有功能正常工作

---

## 八、总结和建议

### 8.1 兼容性评分

| 系统 | 完全兼容 | 部分兼容 | 难以兼容 | 总体评分 |
|------|---------|---------|---------|---------|
| Gemini CLI Extensions | MCP Servers<br>Context Files<br>Custom Commands<br>安装系统 | - | - | ⭐⭐⭐⭐⭐ 95% |
| Claude Code Plugins | MCP Servers<br>Slash Commands | Marketplace<br>按需开关 | Subagents<br>Hooks | ⭐⭐⭐⭐☆ 70% |

### 8.2 投入产出比分析

| 阶段 | 工作量 | 覆盖用户比例 | ROI |
|------|-------|------------|-----|
| Gemini CLI 完全兼容 | 4-6 周 | ~60% | ⭐⭐⭐⭐⭐ 极高 |
| Claude Code MCP 兼容 | 1-2 周 | ~30% | ⭐⭐⭐⭐☆ 高 |
| Marketplace 系统 | 2-3 周 | ~20% | ⭐⭐⭐☆☆ 中等 |
| Subagents/Hooks | 3-4 周 | ~10% | ⭐⭐☆☆☆ 较低 |

### 8.3 最终建议

**优先级排序：**
1. ✅ **立即开始：Gemini CLI 完全兼容**
   - 架构清晰，文档完善
   - 覆盖最广泛的用户群
   - 无专有技术依赖
   
2. ✅ **第二阶段：Claude Code MCP 兼容**
   - 工作量小，收益高
   - 复用 Gemini CLI 的基础设施
   
3. ⚠️ **第三阶段：Marketplace 系统**
   - 提升用户体验
   - 可选但有价值
   
4. ⚠️ **谨慎考虑：Subagents 和 Hooks**
   - 工作量大，收益有限
   - 可以用更简单的方式实现类似效果
   - 建议先收集用户反馈

### 8.4 风险提示

1. **API 变化风险**
   - Gemini CLI 和 Claude Code 都在快速迭代
   - 需要持续跟踪官方更新
   - 建议参与社区，及时获取变更信息

2. **性能风险**
   - 支持多种扩展格式可能带来性能开销
   - 需要实施缓存和优化策略

3. **安全风险**
   - 扩展可以执行任意代码
   - 必须实施严格的权限控制
   - 建议实现沙箱隔离

### 8.5 后续行动

- [ ] 搭建基础架构（ExtensionManager, 适配器接口）
- [ ] 实现 Gemini CLI 适配器
- [ ] 测试官方扩展兼容性
- [ ] 编写文档和示例
- [ ] 发布 alpha 版本收集反馈
- [ ] 根据反馈决定是否实现 Claude Code 高级特性

---

**文档版本：** 1.0  
**最后更新：** 2025-10-16  
**作者：** AI Research Team
