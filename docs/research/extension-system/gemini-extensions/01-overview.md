# Gemini CLI 扩展系统深度研究：系统概览

本文档深入分析 Gemini CLI 扩展系统的架构设计和实现机制，重点研究扩展安装、MCP 集成、命令系统等核心功能。

## 研究重点

1. **扩展安装机制** - 如何将 MCP 服务器、自定义命令等打包安装
2. **MCP 集成方式** - 安装后的 MCP 服务器如何被系统调用
3. **命令系统设计** - 自定义命令的加载和冲突处理机制
4. **架构设计原理** - 分层架构和模块化设计的实现

## 目录

- [核心架构分析](#核心架构分析)
- [扩展数据模型](#扩展数据模型)
- [安装机制深度解析](#安装机制深度解析)
- [MCP 集成原理](#mcp-集成原理)
- [命令系统实现](#命令系统实现)
- [配置管理机制](#配置管理机制)

---

## 核心架构分析

### 整体架构设计

Gemini CLI 扩展系统采用**分层架构 + 插件化设计**，核心思想是将扩展功能无缝集成到现有系统中：

```
┌─────────────────────────────────────────────────────────────────┐
│                     CLI 应用层                                    │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────┐    │
│  │ extensions  │  │ /extensions │  │  启动时扩展加载       │    │
│  │ 命令组      │  │ 交互命令    │  │  Config 初始化        │    │
│  └─────────────┘  └─────────────┘  └──────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   扩展管理核心层                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              extension.ts (核心控制器)                     │  │
│  │  - loadExtensions()      扫描和加载扩展                   │  │
│  │  - installOrUpdateExtension() 安装/更新流程              │  │
│  │  - uninstallExtension()  卸载流程                         │  │
│  │  - ExtensionStorage      文件系统操作                     │  │
│  └──────────────────────────────────────────────────────────┘  │
│           ▼                    ▼                  ▼              │
│  ┌──────────────┐  ┌─────────────────┐  ┌─────────────────┐   │
│  │ Extension    │  │ Enablement      │  │ GitHub          │   │
│  │ Config       │  │ Manager         │  │ Downloader      │   │
│  │ Loader       │  │ (路径规则)       │  │ (多源安装)       │   │
│  └──────────────┘  └─────────────────┘  └─────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   功能集成层 (关键!)                              │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────┐   │
│  │ FileCommand │  │ MCP Server  │  │ Context File         │   │
│  │ Loader      │  │ Config      │  │ Integration          │   │
│  │ (TOML解析)  │  │ Merge       │  │ (GEMINI.md)          │   │
│  └─────────────┘  └─────────────┘  └──────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                 运行时集成层 (核心机制)                           │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────┐   │
│  │ Config      │  │ Command     │  │ Variable             │   │
│  │ 对象合并     │  │ Service     │  │ Resolver             │   │
│  │ (MCP配置)   │  │ (冲突处理)   │  │ (路径替换)            │   │
│  └─────────────┘  └─────────────┘  └──────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 关键设计原理

1. **配置合并机制**：扩展的 MCP 配置在运行时被合并到全局 Config 对象中
2. **命令冲突处理**：通过 CommandService 实现智能重命名和优先级管理
3. **路径变量替换**：支持 `${extensionPath}` 等变量，实现路径无关的配置
4. **分层加载策略**：用户 → 工作区 → 扩展，支持细粒度的启用控制

### 架构说明

#### 1. CLI 入口层

**位置**：`packages/cli/src/commands/extensions.tsx`

负责对外暴露命令接口：
- `gemini extensions <command>` - CLI 命令行工具
- `/extensions <command>` - 交互式界面命令

```typescript
// 命令组结构
export const extensionsCommand: CommandModule = {
  command: 'extensions <command>',
  describe: 'Manage Gemini CLI extensions.',
  builder: (yargs) =>
    yargs
      .command(installCommand)
      .command(uninstallCommand)
      .command(listCommand)
      .command(updateCommand)
      .command(disableCommand)
      .command(enableCommand)
      .command(linkCommand)
      .command(newCommand)
};
```

#### 2. 扩展管理核心层

**位置**：`packages/cli/src/config/extension.ts`

这是扩展系统的核心模块，提供所有扩展管理功能：

```typescript
// 主要导出函数
export function loadExtensions(): GeminiCLIExtension[]
export async function installOrUpdateExtension(): Promise<string>
export async function uninstallExtension(): Promise<void>
export function enableExtension(): void
export function disableExtension(): void
```

#### 3. 功能集成层

将扩展的各项功能集成到 CLI 系统中：

- **命令加载器**：`packages/cli/src/services/FileCommandLoader.ts`
- **命令服务**：`packages/cli/src/services/CommandService.ts`
- **MCP 集成**：在 `packages/core/src/config/config.ts` 中处理

#### 4. 底层支持服务层

提供基础设施支持：

- **GitHub 下载**：`packages/cli/src/config/extensions/github.ts`
- **变量解析**：`packages/cli/src/config/extensions/variables.ts`
- **更新管理**：`packages/cli/src/config/extensions/update.ts`

---

## 扩展数据模型

### 1. GeminiCLIExtension（运行时扩展对象）

**定义位置**：`packages/core/src/config/config.ts:125`

这是扩展在内存中的完整表示，包含所有运行时需要的信息：

```typescript
export interface GeminiCLIExtension {
  name: string;                    // 扩展名称（唯一标识）
  version: string;                 // 语义化版本号
  isActive: boolean;               // 是否激活（由启用规则决定）
  path: string;                    // 扩展实际路径（可能是符号链接目标）
  installMetadata?: ExtensionInstallMetadata;  // 安装来源信息
  mcpServers?: Record<string, MCPServerConfig>; // MCP 服务器配置
  contextFiles: string[];          // 上下文文件的绝对路径列表
  excludeTools?: string[];         // 要排除的工具名称列表
}
```

**关键特点**：
- `path` 字段：如果是符号链接安装，指向实际源码路径，便于开发调试
- `contextFiles`：存储的是解析后的绝对路径，不是配置中的相对路径
- `mcpServers`：已经过变量替换和安全过滤的配置

### 2. Extension Config（扩展配置）

**文件名**：`gemini-extension.json`

**加载位置**：`extension.ts:loadExtensionConfig()`

配置文件结构：

```typescript
interface ExtensionConfig {
  name: string;                    // 必需：扩展名称
  version: string;                 // 必需：版本号
  mcpServers?: Record<string, MCPServerConfig>;
  contextFileName?: string | string[];
  excludeTools?: string[];
}
```

**示例**：

```json
{
  "name": "my-extension",
  "version": "1.0.0",
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["${extensionPath}${/}server.js"],
      "cwd": "${extensionPath}"
    }
  },
  "contextFileName": "GEMINI.md",
  "excludeTools": ["run_shell_command(rm -rf)"]
}
```

### 3. Install Metadata（安装元数据）

**定义位置**：`packages/core/src/config/config.ts:137`

**文件名**：`.gemini-extension-install.json`

记录扩展的安装来源和方式：

```typescript
export interface ExtensionInstallMetadata {
  source: string;                  // 安装源（URL 或路径）
  type: 'git' | 'local' | 'link' | 'github-release';
  releaseTag?: string;             // GitHub Release 标签
  ref?: string;                    // Git 引用（branch/tag）
  autoUpdate?: boolean;            // 是否自动更新
  allowPreRelease?: boolean;       // 是否允许预发布版本
}
```

**用途**：
- 检查更新时确定如何获取新版本
- 更新时使用相同的安装方式
- 显示扩展来源信息

### 4. Extension Enablement（启用管理）

**实现位置**：`extensionEnablement.ts`

**配置文件**：`~/.gemini/extensions/extension-enablement.json`

支持基于路径的细粒度启用控制：

```json
{
  "my-extension": {
    "overrides": [
      "/Users/name/projects/*",           // 在这些目录启用
      "!/Users/name/projects/sensitive/"  // 但在这个目录禁用
    ]
  }
}
```

**规则语法**：
- `/path/to/dir` - 仅在该目录启用
- `/path/to/dir/*` - 在该目录及其所有子目录启用
- `!/path/to/dir` - 禁用规则（优先级更高）

---

## 扩展配置

### 配置文件格式

扩展配置使用 JSON 格式，支持以下字段：

#### 必需字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `name` | `string` | 扩展名称，只允许字母、数字和横线 |
| `version` | `string` | 语义化版本号（如 `1.0.0`） |

#### 可选字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `mcpServers` | `Record<string, MCPServerConfig>` | MCP 服务器配置 |
| `contextFileName` | `string \| string[]` | 上下文文件名 |
| `excludeTools` | `string[]` | 要排除的工具 |

### 变量替换

**实现位置**：`variables.ts`

配置文件支持变量替换，语法：`${variableName}`

#### 支持的变量

| 变量 | 说明 | 示例值 |
|------|------|--------|
| `${extensionPath}` | 扩展安装路径 | `/Users/name/.gemini/extensions/my-ext` |
| `${workspacePath}` | 当前工作区路径 | `/Users/name/projects/my-project` |
| `${/}` | 路径分隔符 | `/` (Unix) 或 `\` (Windows) |
| `${pathSeparator}` | 路径分隔符（同上） | `/` (Unix) 或 `\` (Windows) |

#### 使用示例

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
        "CONFIG_PATH": "${extensionPath}${/}config.json"
      }
    }
  }
}
```

---

## 目录结构

### 用户目录

**位置**：`~/.gemini/extensions/`

```
~/.gemini/
├── extensions/                      # 扩展安装目录
│   ├── extension-enablement.json   # 启用配置
│   ├── my-extension/                # 扩展目录
│   │   ├── gemini-extension.json      # 扩展配置
│   │   ├── .gemini-extension-install.json  # 安装元数据
│   │   ├── GEMINI.md                  # 上下文文件
│   │   ├── commands/                  # 自定义命令
│   │   │   ├── deploy.toml
│   │   │   └── test/
│   │   │       └── unit.toml
│   │   └── src/                       # 扩展源码
│   │       └── server.js
│   └── another-extension/
│       └── ...
└── settings.json                    # 全局配置
```

### 工作区目录（可选）

**位置**：`<workspace>/.gemini/extensions/`

**启用条件**：
1. 工作区必须是受信任的文件夹
2. `settings.json` 中 `experimental.extensionManagement` 设置为 `true`（默认）

### 扩展目录结构

**最小结构**：

```
my-extension/
└── gemini-extension.json
```

**完整结构**：

```
my-extension/
├── gemini-extension.json          # 必需：扩展配置
├── .gemini-extension-install.json # 自动生成：安装元数据
├── GEMINI.md                      # 可选：默认上下文文件
├── CUSTOM.md                      # 可选：自定义上下文文件
├── commands/                      # 可选：自定义命令
│   ├── deploy.toml                # 命令：/deploy
│   └── gcs/
│       └── sync.toml              # 命令：/gcs:sync
├── src/                           # 可选：扩展源码
│   └── server.js                  # MCP 服务器入口
├── dist/                          # 可选：编译输出
├── package.json                   # 可选：如果需要依赖
├── node_modules/                  # 可选：依赖包
└── README.md                      # 可选：说明文档
```

---

## 生命周期

扩展的完整生命周期包括：安装 → 加载 → 运行 → 更新 → 卸载

### 安装流程

**实现位置**：`extension.ts:installOrUpdateExtension()`

```mermaid
graph TD
    A[用户执行安装命令] --> B{判断安装源类型}
    B -->|Git URL| C[克隆到临时目录]
    B -->|GitHub Release| D[下载并解压]
    B -->|本地路径| E[复制到临时目录]
    C --> F[解析配置文件]
    D --> F
    E --> F
    F --> G[变量替换]
    G --> H[构建确认消息]
    H --> I{用户确认?}
    I -->|否| J[取消安装]
    I -->|是| K[移动到安装目录]
    K --> L[写入安装元数据]
    L --> M[默认启用扩展]
    M --> N[清理临时文件]
    N --> O[安装完成]
```

### 加载流程

**实现位置**：`extension.ts:loadExtensions()`

```mermaid
graph TD
    A[CLI 启动] --> B[扫描扩展目录]
    B --> C[加载用户扩展]
    C --> D{工作区受信任?}
    D -->|是| E[加载工作区扩展]
    D -->|否| F[跳过工作区扩展]
    E --> G[解析每个扩展配置]
    F --> G
    G --> H[变量替换]
    H --> I[应用启用规则]
    I --> J[按名称去重]
    J --> K[返回激活扩展列表]
```

### 更新流程

**实现位置**：`update.ts:updateExtension()`

```mermaid
graph TD
    A[触发更新检查] --> B{有新版本?}
    B -->|否| C[保持当前版本]
    B -->|是| D[备份当前版本]
    D --> E[下载新版本到临时目录]
    E --> F[比较配置变化]
    F --> G{配置有变化?}
    G -->|是| H[请求用户确认]
    G -->|否| I[直接更新]
    H --> J{用户确认?}
    J -->|否| K[取消更新]
    J -->|是| I
    I --> L[卸载旧版本]
    L --> M[安装新版本]
    M --> N{成功?}
    N -->|是| O[删除备份]
    N -->|否| P[从备份恢复]
    O --> Q[标记需要重启]
    P --> R[更新失败]
```

---

## 功能集成

扩展可以集成以下功能到 Gemini CLI 中：

### 1. 自定义命令

**实现位置**：`FileCommandLoader.ts`

扩展可在 `commands/` 目录下提供 TOML 格式的自定义命令：

**目录映射规则**：

- `commands/deploy.toml` → `/deploy`
- `commands/test/unit.toml` → `/test:unit`
- `commands/gcs/bucket/sync.toml` → `/gcs:bucket:sync`

**TOML 格式**：

```toml
prompt = """
您的提示词内容
支持 {{args}} 和 {{shell: command}} 语法
"""
description = "命令描述"
```

**加载顺序**：

1. 用户命令（`~/.gemini/commands/`）
2. 项目命令（`<workspace>/.gemini/commands/`）
3. 扩展命令（`<extension>/commands/`）- 按字母序

**冲突解决**：

- 用户/项目命令：后者覆盖前者
- 扩展命令：重命名为 `extensionName.commandName`

### 2. MCP 服务器

**配置位置**：`gemini-extension.json` 的 `mcpServers` 字段

**集成方式**：扩展的 MCP 配置会被合并到全局配置中

**优先级**：用户配置 > 扩展配置

**安全过滤**：扩展的 MCP 配置中的 `trust` 字段会被移除，避免扩展绕过安全机制。

### 3. 上下文文件

**默认文件**：`GEMINI.md`

**自定义文件**：通过 `contextFileName` 配置

**使用方式**：上下文文件内容会被附加到系统提示词中。

### 4. 工具排除

**配置位置**：`gemini-extension.json` 的 `excludeTools` 字段

**支持语法**：

- 完全排除：`"run_shell_command"`
- 命令级排除：`"run_shell_command(rm -rf)"`

**应用方式**：扩展的 `excludeTools` 会被收集并应用到工具过滤器中。

---

## 下一步

- 了解各模块的详细实现 → [核心模块详解](./02-core-modules.md)
- 了解高级特性 → [高级特性](./05-advanced-features.md)
- 开始实现自己的扩展系统 → [实现指南](./03-implementation-guide.md)
- 查看实际案例 → [示例集合](./04-examples.md)
### 2. Ex
tensionConfig（磁盘配置文件）

**文件名**：`gemini-extension.json`  
**定义位置**：`packages/cli/src/config/extension.ts:58`

这是扩展开发者编写的配置文件格式：

```typescript
interface ExtensionConfig {
  name: string;                    // 必需：扩展名称
  version: string;                 // 必需：版本号
  mcpServers?: Record<string, MCPServerConfig>;  // MCP 服务器定义
  contextFileName?: string | string[];           // 上下文文件名
  excludeTools?: string[];         // 要排除的工具
}
```

**配置示例**：

```json
{
  "name": "database-tools",
  "version": "1.2.0",
  "mcpServers": {
    "postgres": {
      "command": "node",
      "args": ["${extensionPath}${/}dist${/}server.js"],
      "cwd": "${extensionPath}",
      "env": {
        "DB_CONFIG": "${extensionPath}${/}config.json"
      }
    }
  },
  "contextFileName": ["POSTGRES.md", "SCHEMAS.md"],
  "excludeTools": ["run_shell_command(rm -rf)", "run_shell_command(sudo)"]
}
```

### 3. MCPServerConfig（MCP 服务器配置）

**定义位置**：`packages/core/src/config/config.ts:169`

支持多种传输协议的 MCP 服务器配置：

```typescript
export class MCPServerConfig {
  constructor(
    // stdio 传输（最常用）
    readonly command?: string,        // 执行命令
    readonly args?: string[],         // 命令参数
    readonly env?: Record<string, string>,  // 环境变量
    readonly cwd?: string,            // 工作目录
    
    // HTTP 传输
    readonly httpUrl?: string,        // HTTP 端点
    readonly headers?: Record<string, string>,  // HTTP 头
    
    // WebSocket 传输
    readonly tcp?: string,            // TCP 地址
    
    // 通用配置
    readonly timeout?: number,        // 超时时间
    readonly trust?: boolean,         // 是否信任（扩展中会被过滤）
    readonly description?: string,    // 描述信息
    readonly includeTools?: string[], // 包含的工具
    readonly excludeTools?: string[], // 排除的工具
    readonly extensionName?: string,  // 所属扩展名
    
    // OAuth 认证
    readonly oauth?: MCPOAuthConfig,
    readonly authProviderType?: AuthProviderType,
    
    // 服务账户模拟
    readonly targetAudience?: string,
    readonly targetServiceAccount?: string,
  ) {}
}
```

---

## 安装机制深度解析

### 安装流程架构

**核心函数**：`installOrUpdateExtension()` - `packages/cli/src/config/extension.ts:449`

```mermaid
graph TD
    A[用户执行安装命令] --> B{解析安装源类型}
    B -->|Git URL| C[cloneFromGit]
    B -->|GitHub Release| D[downloadFromGitHubRelease]
    B -->|本地路径| E[copyExtension]
    B -->|符号链接| F[创建符号链接]
    
    C --> G[临时目录处理]
    D --> G
    E --> G
    F --> H[直接处理]
    
    G --> I[loadExtensionConfig]
    H --> I
    I --> J[变量替换 recursivelyHydrateStrings]
    J --> K[安全过滤 filterMcpConfig]
    K --> L[构建确认消息 extensionConsentString]
    L --> M{用户确认?}
    M -->|否| N[取消安装]
    M -->|是| O[原子性安装]
    O --> P[写入安装元数据]
    P --> Q[默认启用扩展]
    Q --> R[清理临时文件]
    R --> S[记录遥测事件]
```

### 多源安装支持

**实现位置**：`packages/cli/src/config/extensions/github.ts`

1. **Git 仓库安装**
```bash
gemini extensions install https://github.com/user/extension.git
```

2. **GitHub Release 安装**
```bash
gemini extensions install user/extension  # 自动检测最新 release
gemini extensions install user/extension@v1.2.0  # 指定版本
```

3. **本地路径安装**
```bash
gemini extensions install ./my-extension
gemini extensions install /absolute/path/to/extension
```

4. **符号链接安装（开发模式）**
```bash
gemini extensions link ./my-extension-dev
```

### 安装元数据管理

**文件名**：`.gemini-extension-install.json`  
**用途**：记录安装来源，支持更新和卸载

```typescript
export interface ExtensionInstallMetadata {
  source: string;                  // 安装源 URL 或路径
  type: 'git' | 'local' | 'link' | 'github-release';
  releaseTag?: string;             // GitHub Release 标签
  ref?: string;                    // Git 分支或标签
  autoUpdate?: boolean;            // 是否自动更新
  allowPreRelease?: boolean;       // 是否允许预发布版本
}
```

**示例**：
```json
{
  "source": "https://github.com/user/db-tools.git",
  "type": "git",
  "ref": "main",
  "autoUpdate": true
}
```

---

## MCP 集成原理

### MCP 配置合并机制

**关键问题**：扩展安装后，其 MCP 服务器如何被系统调用？

**答案**：通过配置合并机制，扩展的 MCP 配置在 CLI 启动时被合并到全局 Config 对象中。

### 集成流程

1. **扩展加载阶段**（`loadExtensions()`）
```typescript
// packages/cli/src/config/extension.ts:158
export function loadExtensions(
  extensionEnablementManager: ExtensionEnablementManager,
  workspaceDir: string = process.cwd(),
): GeminiCLIExtension[] {
  // 1. 加载用户扩展
  const allExtensions = [...loadUserExtensions()];
  
  // 2. 加载工作区扩展（如果受信任）
  if (isWorkspaceTrusted(settings).isTrusted) {
    allExtensions.push(...getWorkspaceExtensions(workspaceDir));
  }
  
  // 3. 应用启用规则过滤
  const uniqueExtensions = new Map<string, GeminiCLIExtension>();
  for (const extension of allExtensions) {
    if (extensionEnablementManager.isEnabled(extension.name, workspaceDir)) {
      uniqueExtensions.set(extension.name, extension);
    }
  }
  
  return Array.from(uniqueExtensions.values());
}
```

2. **配置合并阶段**（CLI 启动时）
```typescript
// packages/cli/src/config/config.ts 中的逻辑
// 扩展的 MCP 配置被合并到全局配置中
const extensions = loadExtensions(extensionEnablementManager, workspaceDir);
const allMcpServers = {};

// 合并所有扩展的 MCP 配置
for (const extension of extensions) {
  if (extension.mcpServers) {
    Object.assign(allMcpServers, extension.mcpServers);
  }
}

// 传递给 Core Config
const config = new Config({
  // ... 其他配置
  mcpServers: allMcpServers,
  extensions: extensions,
});
```

3. **安全过滤机制**
```typescript
// packages/cli/src/config/extension.ts:349
function filterMcpConfig(original: MCPServerConfig): MCPServerConfig {
  // 移除 trust 字段，防止扩展绕过安全机制
  const { trust, ...rest } = original;
  return rest;
}
```

### MCP 服务器调用路径

**原有调用路径**：
```
用户配置 → Config 对象 → MCP Client → MCP 服务器
```

**扩展集成后的调用路径**：
```
用户配置 + 扩展配置 → 合并后的 Config 对象 → MCP Client → MCP 服务器
```

**关键点**：
- 扩展的 MCP 服务器与原生 MCP 服务器使用**完全相同的调用机制**
- 没有特殊的"扩展 MCP"调用路径，保持了系统的一致性
- 通过配置合并实现无缝集成

### 变量替换机制

**实现位置**：`packages/cli/src/config/extensions/variables.ts`

扩展配置支持变量替换，解决路径依赖问题：

```typescript
// 支持的变量
const variables = {
  extensionPath: '/Users/name/.gemini/extensions/my-ext',
  workspacePath: '/Users/name/projects/current',
  '/': path.sep,  // 路径分隔符
  pathSeparator: path.sep,
};

// 递归替换所有字符串中的变量
export function recursivelyHydrateStrings(
  obj: JsonValue,
  values: VariableContext,
): JsonValue {
  // 实现递归替换逻辑
}
```

**替换示例**：
```json
// 配置文件中
{
  "command": "node",
  "args": ["${extensionPath}${/}dist${/}server.js"],
  "cwd": "${extensionPath}"
}

// 替换后
{
  "command": "node", 
  "args": ["/Users/name/.gemini/extensions/my-ext/dist/server.js"],
  "cwd": "/Users/name/.gemini/extensions/my-ext"
}
```

---

## 命令系统实现

### 自定义命令加载机制

**核心类**：`FileCommandLoader` - `packages/cli/src/services/FileCommandLoader.ts`

### 命令发现和加载

1. **目录扫描顺序**
```typescript
// packages/cli/src/services/FileCommandLoader.ts:124
getCommandDirectories(): CommandDirectory[] {
  const dirs: CommandDirectory[] = [];
  
  // 1. 用户全局命令目录
  dirs.push({ path: path.join(os.homedir(), '.gemini', 'commands') });
  
  // 2. 项目命令目录（如果受信任）
  if (this.isTrustedFolder) {
    dirs.push({ path: path.join(this.projectRoot, '.gemini', 'commands') });
  }
  
  // 3. 扩展命令目录（按字母序）
  const extensions = this.config?.getExtensions() || [];
  for (const extension of extensions.sort((a, b) => a.name.localeCompare(b.name))) {
    dirs.push({ 
      path: path.join(extension.path, 'commands'),
      extensionName: extension.name 
    });
  }
  
  return dirs;
}
```

2. **TOML 文件解析**
```typescript
// 命令定义格式
const TomlCommandDefSchema = z.object({
  prompt: z.string({
    required_error: "The 'prompt' field is required.",
  }),
  description: z.string().optional(),
});

// 示例 TOML 文件：commands/deploy.toml
/*
prompt = """
Deploy the application to {{args}} environment.
Run the following steps:
1. Build the application: {{shell: npm run build}}
2. Deploy to {{args}}: {{shell: ./deploy.sh {{args}}}}
"""
description = "Deploy application to specified environment"
*/
```

3. **路径到命令名映射**
```typescript
// 文件路径 → 命令名规则
// commands/deploy.toml → /deploy
// commands/test/unit.toml → /test:unit  
// commands/gcs/bucket/sync.toml → /gcs:bucket:sync

function pathToCommandName(relativePath: string): string {
  return '/' + relativePath
    .replace(/\.toml$/, '')
    .replace(/\//g, ':');
}
```

### 命令冲突处理机制

**核心类**：`CommandService` - `packages/cli/src/services/CommandService.ts`

**冲突解决策略**：

1. **用户/项目命令**：后加载的覆盖先加载的
2. **扩展命令**：重命名为 `extensionName.commandName`

```typescript
// packages/cli/src/services/CommandService.ts:40
export class CommandService {
  create(commands: SlashCommand[]): Map<string, SlashCommand> {
    const commandMap = new Map<string, SlashCommand>();
    
    for (const command of commands) {
      const existingCommand = commandMap.get(command.name);
      
      if (!existingCommand) {
        // 没有冲突，直接添加
        commandMap.set(command.name, command);
      } else if (!command.extensionName && !existingCommand.extensionName) {
        // 用户/项目命令冲突：后者覆盖前者
        commandMap.set(command.name, command);
      } else if (command.extensionName) {
        // 扩展命令冲突：重命名
        const renamedCommand = {
          ...command,
          name: `${command.extensionName}.${command.name.substring(1)}` // 移除 '/'
        };
        commandMap.set(renamedCommand.name, renamedCommand);
      }
    }
    
    return commandMap;
  }
}
```

**冲突示例**：
```
用户定义：/deploy → 保持 /deploy
项目定义：/deploy → 覆盖为 /deploy  
扩展A定义：/deploy → 重命名为 /extensionA.deploy
扩展B定义：/deploy → 重命名为 /extensionB.deploy
```

### 命令执行机制

**提示词处理管道**：

1. **参数处理器**：处理 `{{args}}` 占位符
2. **Shell 处理器**：处理 `{{shell: command}}` 注入
3. **文件处理器**：处理 `{{@file}}` 注入

```typescript
// 处理管道示例
const processors: IPromptProcessor[] = [
  new DefaultArgumentProcessor(),
  new ShellProcessor(this.config),
  new AtFileProcessor(this.config),
];

// 逐步处理提示词
let content: PromptPipelineContent = { text: command.prompt };
for (const processor of processors) {
  content = await processor.process(content, context);
}
```

---

## 配置管理机制

### 启用规则管理

**核心类**：`ExtensionEnablementManager` - `packages/cli/src/config/extensions/extensionEnablement.ts`

**配置文件**：`~/.gemini/extensions/extension-enablement.json`

```json
{
  "database-tools": {
    "overrides": [
      "/Users/name/projects/*",           // 在所有项目中启用
      "!/Users/name/projects/public/",    // 但在公开项目中禁用
      "/Users/name/projects/public/demo/" // 但在 demo 项目中又启用
    ]
  }
}
```

**规则匹配逻辑**：
```typescript
isEnabled(extensionName: string, workspacePath: string): boolean {
  const rules = this.getRules(extensionName);
  let enabled = true; // 默认启用
  
  // 按顺序应用规则，最后匹配的生效
  for (const rule of rules) {
    if (this.matchesPath(rule.pattern, workspacePath)) {
      enabled = !rule.isNegation; // ! 开头表示禁用
    }
  }
  
  return enabled;
}
```

### 配置优先级

**合并顺序**（优先级从低到高）：

1. **系统默认配置**
2. **用户全局配置** (`~/.gemini/settings.json`)
3. **工作区配置** (`<workspace>/.gemini/settings.json`)
4. **扩展配置** (各扩展的 `gemini-extension.json`)
5. **命令行参数**

**MCP 配置合并**：
- 用户配置的 MCP 服务器优先级高于扩展配置
- 同名 MCP 服务器：用户配置覆盖扩展配置
- 扩展间的 MCP 服务器：按扩展加载顺序，后加载的覆盖先加载的

---

## 核心设计原理总结

### 1. 无缝集成原理

**设计目标**：扩展功能应该像原生功能一样工作

**实现方式**：
- MCP 服务器：通过配置合并，使用相同的调用路径
- 自定义命令：通过统一的命令加载器，使用相同的执行机制
- 上下文文件：直接附加到系统提示词中

### 2. 安全隔离原理

**安全措施**：
- 移除扩展 MCP 配置中的 `trust` 字段
- 工作区扩展需要文件夹信任
- 安装前显示详细的权限确认信息
- 支持细粒度的启用/禁用控制

### 3. 开发友好原理

**开发体验优化**：
- 符号链接安装支持实时开发
- 变量替换解决路径依赖问题
- 详细的错误信息和日志
- 热重载支持（重启 CLI 即可加载更改）

### 4. 扩展性原理

**架构扩展性**：
- 插件化的功能集成层
- 统一的配置管理机制
- 模块化的安装源支持
- 可扩展的命令处理管道

这种设计使得 Gemini CLI 的扩展系统既强大又安全，为 AI 工具的插件化提供了优秀的参考架构。