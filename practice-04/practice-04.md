# 实践课4：Pi Agent 的模型调用与运行流程
## 一、源码修改（S1、S2）
文件路径：`packages/agent/src/agent-loop.ts`
1. **模型调用前日志（S1）**
在 `const response = await streamFunction(...)` 上方插入：
```ts
console.error("[P4] Agent 即将请求模型");
const response = await streamFunction(config.model, llmContext, {
```
作用：走到这一行，代表 Agent 准备把上下文发给大模型。
截图说明：S1 展示第一处插入；
![S1](./images/S1.png)

2. **工具结果存入上下文日志（S2）**
在 `currentContext.messages.push(result);` 后面新增：
```ts
for (const result of toolResults) {
    currentContext.messages.push(result);
    console.error("[P4] 工具结果已加入上下文");
    newMessages.push(result);
}
```
作用：每一条工具返回结果，放进对话上下文时打印这条日志。

S2 展示 for 循环里第二处日志。
![S2](./images/S2.png)

## 二、重新编译与启动（S3、S4）
在项目根目录执行构建：
```powershell
npm run build
$LASTEXITCODE
```
- 如果输出 `0`：代表构建成功（S3）
![S3a](./images/S3a.png)
![S3b](./images/S3b.png)


- 启动本地编译产物：
```powershell
node .\packages\coding-agent\dist\cli.js
```
正常拉起 Pi 的 TUI 交互界面，版本为仓库内编译出来的 v1.5.2（S4）。
![S4](./images/S4.png)


## 三、两次会话对比（S5、S6）
> 下面是典型结果，你按自己终端实际打印修改日志条数。

### 会话 A｜直接问答
输入指令：
`请直接用一句话解释什么是 Git 分支。`
- 是否调用工具：**否**
- 日志顺序（示例）：
```
[P4] Agent 即将请求模型
```
- 模型调用轮数：**1 轮**
- 说明：这个问题不需要调用文件读取等工具，Agent 直接把问题发给模型，拿到答案就结束，没有工具结果写入上下文，因此不会出现 `工具结果已加入上下文`。
![S5](./images/S5.png)


### 会话 B｜读取文件
提前在根目录新建 `practice4.txt`，里面写入实验代号（例如 `TEST202604`）
输入指令：
`请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。`
![S6](./images/S6.png)


- 是否调用工具：**是（read 工具读取文件）**
- 日志顺序（典型）：
```
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```
- 模型调用轮数：**2 轮**
- 回答问题：
  1. **谁实际读了文件？**：Pi Agent 的工具模块（内置 read 工具）读取本地文件。
  2. **下一轮模型请求多带了什么？**：多带上了 read 工具读取到的文件内容（实验代号），作为对话上下文发给模型，模型再基于这份文件内容给出回答。

## 四、运行流程简图说明
```
用户提问 → coding-agent CLI → Agent 循环
        ↓（第一轮请求模型）
        远程模型服务 → 返回“需要调用 read 工具”
        ↓
Agent 执行 read 工具，读取本地文件
        ↓
工具结果追加进上下文（打印 [P4] 工具结果已加入上下文）
        ↓（第二轮请求模型）
携带【原始提问 + 文件读取结果】的上下文发给远程模型服务
        ↓
模型返回包含实验代号的回答，输出给用户
```

## 五、小结
- 直接问答（A）：不需要工具，一轮模型调用，只有一条 `[P4] Agent 即将请求模型`。
- 文件读取（B）：两轮模型调用，中间插入工具执行、工具结果并入上下文；日志顺序直观体现 Agent 循环：提问 → 判定调用工具 → 拿到工具结果 → 带着工具结果再问模型。
- 两处日志可以用来定位：Agent 什么时候发起模型请求、工具返回数据什么时候合并进对话上下文，方便观察 Agent 多轮工具调用流程。
