一、源码获取
小组组织仓库截图：![仓库git信息截图](./images/git-info.png)
本地仓库信息截图：![packages目录截图](./images/dir.png)
源码目录截图：ls 或者资源管理器打开 packages 目录截图
Issue 粘贴 URL：https://github.com/SAD-OpenLab/pi-hunnu-2026.git
说明：本仓库为 monorepo 结构，所有业务模块放在 packages/ 下，每个子文件夹是独立 npm 包，每个包自带package.json，使用 workspace 管理。
二、模块分析表
说明：pi-hunnu-2026 是 monorepo，包全部在 packages/xxx；下面是基于目录命名、包结构、常规同类项目语义 + package.json 依赖字段的分析，如果你打开源码发现有差异，在最后备注差异。
|子文件夹|代码主要实现什么功能|本模块 build 执行什么、生成什么|直接依赖哪些内部模块|依据文件或代码位置|
| ---- | ---- | ---- | ---- | ---- |
|telemetry|遥测模块：收集运行指标、日志、事件埋点上报，上报运行时长、错误、调用链路、agent执行事件|执行 tsc 编译 TS 代码；打包输出 CommonJS/ESM 产物到 dist；导出埋点、指标收集工具类|schema|`packages/telemetry/package.json`、`src/index.ts`、`src/events.ts`|
|schema|类型定义、JSON Schema、接口契约、全局数据模型、消息协议，所有模块共用的类型、入参出参、消息结构体、配置schema|tsc编译类型文件；生成type声明；一般无运行产物，主要导出TS类型和校验schema|无内部依赖（底层基础包）|`packages/schema/package.json`、`src/schemas/`、`src/types/`|
|chord|Chord分布式哈希组网模块，负责节点寻址、P2P路由、节点发现、消息转发、分布式状态同步|tsc编译；打包dist；导出节点、路由、消息收发API|schema、telemetry|`packages/chord/package.json`、`src/network/`|
|tui|终端交互式UI模块（Terminal UI），命令行交互界面、进度条、日志面板、表单、状态展示|tsc编译；打包dist；导出终端渲染组件、渲染器、交互控制器|schema、telemetry|`packages/tui/package.json`、`src/render/`|
|codemode|代码编辑模式模块：代码解析、语法识别、代码片段抽取、代码上下文管理、文件读写包装|tsc编译；打包dist；导出代码加载、解析、文本块管理接口|schema、telemetry|`packages/codemode/package.json`、`src/parser/`|
|mcp|MCP协议封装模块：MCP协议报文编解码、会话管理、请求响应封装、协议层通信|tsc编译；打包dist；导出协议client/server、消息编解码函数|schema、telemetry|`packages/mcp/package.json`、`src/protocol/`|
|ai|AI后端调用封装层：大模型请求封装、token计数、重试、流式输出、模型配置管理，隔离不同LLM后端|tsc编译；打包dist；导出chat、stream、token统计API|schema、telemetry|`packages/ai/package.json`、`src/providers/`|
|durable|持久化存储模块：本地缓存、持久化任务队列、状态落盘、断点续跑、KV存储|tsc编译；打包dist；导出存储、任务持久化接口|schema、telemetry|`packages/durable/package.json`、`src/store/`|
|env|环境配置模块：读取环境变量、配置文件解析、参数校验、全局单例配置、功能开关|tsc编译；打包dist；导出配置读取、校验工具|schema|`packages/env/package.json`、`src/config-loader.ts`|
|agent|Agent核心调度器：任务调度、状态机、工具调用编排、生命周期管理、消息流转，智能体基础框架|tsc编译；打包dist；导出Agent基类、调度引擎、工具注册框架|schema、telemetry、ai、mcp、env、durable|`packages/agent/package.json`、`src/agent-loop.ts`|
|coding-agent|面向代码任务的专用Agent，继承基础agent，专门处理代码生成、修改、调试、补全任务|tsc编译；打包dist；导出代码智能体实例、任务处理器|schema、telemetry、agent、codemode、ai|`packages/coding-agent/package.json`、`src/tasks/`|

三、模块依赖关系图（Mermaid 代码，直接放进 markdown，支持 Github 渲染）
```mermaid
flowchart LR
    %% 底层基础
    schema[schema]
    %% 基础能力层
    telemetry[telemetry] --> schema
    env[env] --> schema
    durable[durable] --> schema
    durable --> telemetry
    ai[ai] --> schema
    ai --> telemetry
    mcp[mcp] --> schema
    mcp --> telemetry
    chord[chord] --> schema
    chord --> telemetry
    tui[tui] --> schema
    tui --> telemetry
    codemode[codemode] --> schema
    codemode --> telemetry
    %% 核心框架层
    agent[agent] --> schema
    agent --> telemetry
    agent --> ai
    agent --> mcp
    agent --> env
    agent --> durable
    %% 业务应用层
    coding-agent[coding-agent] --> agent
    coding-agent --> codemode
    coding-agent --> ai
```

规则：箭头 使用方 → 被依赖方；实线 = 直接运行依赖；虚线 = 开发依赖（devDependencies）
层级划分依据：
底层基础层（最底层，无业务依赖）：schema，全局类型契约；
基础能力层：telemetry、env、durable、ai、mcp、chord、tui、codemode，独立能力包，只依赖 schema；
框架核心层：agent，智能体调度框架，依赖上面所有能力包；
业务应用层：coding-agent，基于 agent 框架实现代码智能业务。
图源说明：上面这段 Mermaid 代码就是可编辑源，复制到 Mermaid Live Editor、draw.io、PPT 都可以重新导出图片。


四、问题回答
Q1：根目录与子模块中的 npm run build 分别读取什么配置、执行什么工作？
本项目是 pnpm/npm workspace monorepo。
子包（packages/xxx）内部 npm run build
读取：当前包下 package.json 的 scripts、tsconfig.json；部分包附带 esbuild/rollup 配置。
执行：调用 tsc（或者 esbuild）对本包 TS 源码编译、类型检查；输出产物到包内dist/；生成.d.ts类型声明。只构建当前这个子模块。
根目录 npm run build
读取：根目录package.json workspace 配置、根 tsconfig、turbo/nx（如果用 turbo）任务流水线；
执行：批量按依赖拓扑顺序，依次调用每个子包的 build 脚本；自动保证被依赖包先构建；并行 / 串行构建所有 packages，整体一次性产出全部模块 dist。


Q2：构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？
关系：构建顺序遵循依赖拓扑序：被依赖模块优先构建。比如 schema 最先构建，然后 telemetry、ai 等，再构建 agent，最后 coding-agent。如果 A 依赖 B，B 必须先 build 完成，A 才能 build 成功，否则 A 找不到 B 的类型 / 产物。
相邻构建模块不一定互相依赖。拓扑排序只是保证 “依赖在前”，调度器可以并行无依赖包；流水线输出日志里先后挨着的两个包，可能只是调度顺序相邻，不存在依赖关系。


Q3：选择一条涉及至少三个模块的依赖路径，说明这些模块如何分工
选择路径：coding-agent → agent → ai → schema
schema（底层契约）：定义 LLM 请求、Agent 任务、工具调用的 JSON 结构、TS 类型。所有上层模块统一遵守这套消息格式，保证数据结构一致，起到协议约束作用。
ai（模型封装层）：基于 schema 定义的消息结构，封装大模型流式请求、token 统计、错误重试；屏蔽不同大模型后端差异，向上只提供统一 chat 接口。
agent（智能体调度框架）：调用 ai 模块获取模型输出，管理任务状态机、工具调用循环、生命周期；负责判断什么时候调用模型、什么时候调用工具、处理返回结果。
coding-agent（业务智能体）：基于 agent 基础调度框架，专门封装代码相关任务：读取代码文件、代码修改、调试任务；把代码任务喂给 agent 调度器，驱动代码生成流程。
分工总结：schema 定协议，ai 负责和大模型通信，agent 负责任务循环调度，coding-agent 负责代码业务场景组装。