# 实践课 5｜Pi Agent 源码泛读与功能定位

## 一、任务 A：单轮交互与工具调用
### 实验准备
在 Pi 启动的工作目录新建 `handoff.txt`，内容：
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile river-731
本地启动 Pi：
```powershell
node .\packages\coding-agent\dist\cli.js
```
输入指令：
请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。
```mermaid
sequenceDiagram
    participant U as 用户
    participant I as 交互与会话层<br/>interactive-mode.ts
    participant A as Agent 执行层<br/>agent.ts
    participant M as 模型请求层<br/>streamFunction
    participant R as read 工具

    U->>I: 输入提问，提交
    note over I: onSubmit 捕获输入
    I->>A: 调用 Agent.prompt() 启动 Agent 循环
    A->>M: 发起模型请求（第一轮）
    M-->>A: 模型返回：需要调用 read 工具
    A->>R: 执行 read 工具，读取本地 handoff.txt
    R-->>A: 返回文件内容（文件系统缓冲区读取）
    note over A: 将工具结果 push 进 currentContext.messages
    A->>M: 第二轮模型请求，携带原始提问 + 工具读取结果
    M-->>A: 返回最终回答文本
    A-->>I: 推送 message_update / message_end 消息
    I-->>U: 在终端展示最终回复
```

验观察记录（自行修改成你实际运行结果）
是否调用工具：是，调用 read
模型调用轮次：2 轮
日志顺序参考：
[P4] Agent 即将请求模型
模型判定调用 read 工具
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
结论：一轮用户提问，内部可以触发多次模型调用；工具读取到的文件内容合并进对话上下文，再交给模型生成回答。

二、任务 B：恢复上次会话，继续写 README
操作流程：
退出当前 Pi 会话；
使用 -c 参数恢复会话启动：
powershell
node .\packages\coding-agent\dist\cli.js -c
输入指令：
接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。
在同一个 Pi 里面输入 /new 开启全新会话，输入完全相同的一句话，对比两次回答。
图 2：恢复旧会话 vs 新建会话对照流程图
```mermaid
flowchart LR
    S[A阶段结束：已读取 handoff.txt，得到启动命令]

    S --> L["-c 恢复旧会话分支"]
    S --> R["/new 新建会话分支"]

    L --> L1[Pi 读取本地保存的会话文件]
    L1 --> L2[加载全部历史消息（包含之前读到的命令）]
    L2 --> L3[接收用户新提问]
    L3 --> L4[发给模型：历史记录 + 当前提问]
    L4 --> L5[模型可以直接给出启动命令，不再读文件]

    R --> R1["/new 创建空白会话"]
    R1 --> R2[会话历史清空]
    R2 --> R3[接收完全一样的用户提问]
    R3 --> R4[发给模型：只有当前这一句提问，没有之前的文件内容]
    R4 --> R5[模型不知道启动命令，回答缺失信息]
```

| 场景 | 是否携带历史记录 | 是否再次调用 read 工具 | 回答情况 |
| ---- | :--------------: | :--------------------: | -------- |
| `-c` 恢复会话 |  携带 A 阶段全部历史 |  不调用工具 | 可以输出完整启动命令 |
| `/new` 新建会话 |  无历史 | 视模型判断而定 | 缺少文件中的启动命令，无法给出对应内容 |

原理说明：
-c（--continue）：Pi 从本地持久化存储加载之前的会话消息，上下文保留了上一轮 read 拿到的文件内容；模型不需要再读取文件。
/new：清空会话上下文，新对话独立，模型没有之前读取文件得到的信息。
三、整体源码流程小结
用户输入先进入交互层 interactive-mode.ts 的提交回调；
Agent.prompt() 开启 Agent 循环，循环里反复调用模型；
模型返回工具调用指令时，Agent 调度对应工具执行，工具结果并入对话上下文；
会话持久化：Pi 会把对话保存到本地，-c 加载历史，/new 重置上下文；
发给大模型的内容，本质就是当前会话全部消息列表，这就是 “记忆” 的来源。