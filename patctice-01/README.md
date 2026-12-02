```markdown
# 实践课1： Pi Agent安装与使用 [LiangYuyun]

## 任务1：本地安装并启动Pi Agent
Windows PowerShell 安装命令：
```powershell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```
启动：
```powershell
mkdir pi-test
cd pi-test
pi
```
S1：Pi 启动成功截图（包含版本、工作目录）
![S1](images/S1.png)

## 任务2：配置模型并完成一次会话
操作：使用 API Key 方式登录，选择模型服务商，填入密钥，发送 `你好`。
S2：基础会话截图
![S2](images/S2.png)

## 任务3：切换模型与模型思考级别
操作：
- `/model` 打开模型选择器，切换模型
- `/thinking` 切换思考级别（仅支持该能力的模型可用）

记录：
- 模型切换前：deepseek-v4-pro，切换后：deepseek-flash
- 思考级别切换前：high，切换后：low

说明：
本次先后选择 deepseek-v4-pro 与 deepseek-flash；思考级别选用 high（高）与 low（低）两档。
思考级别属于模型内部推理设置，不等于更换模型，它控制模型内部推理深度，不是单纯展示思考文本，且只有部分模型支持该配置。
任务复杂度会影响选型：对于多步骤推理、复杂逻辑分析等高复杂度任务，可以选用推理能力更强的模型、调高思考级别，让模型进行更长链路的内部推导；简单问答、一句话解释这类低复杂度任务，选用轻量对话模型、调低思考级别即可，响应速度更快，token 消耗更少。较高思考级别不保证每次答案质量更好，还会增加等待时长与 token 用量。

S3：模型切换、思考级别切换截图（两张组合）
![S3](images/S3.png)

## 任务4：@引用代码文件 + 粘贴图片测试
### 4.1 @引用代码文件
新建 `hello.py`
```python
def add(a, b):
    return a + b

print(add(2, 3))
```
提问：`@hello.py 请解释 @hello.py 的功能，说明运行后输出什么。只解释，不修改文件。`
S4：引用代码会话截图
![S4](images/S4.png)

### 4.2 粘贴图片测试
准备小图片，剪贴板粘贴进Pi，提问：`请描述图片中的颜色、形状和数字。`
原图：
![原始图片](images/原始图片.png)
S5：图片对话截图
![S5](images/S5.png)

## 任务5：自选Pi Package插件安装与试用
本次选用插件：pi-web-access
安装命令（项目本地安装）
```powershell
cd pi-test
pi install npm:pi-web-access -l --approve
```
测试指令：`请获取 https://example.com 的页面标题`

插件说明：pi-web-access 用于联网访问网页，获取网页标题与内容。
S6：插件安装、加载、调用截图
![S6](images/S6.png)

## 任务6：PPT Skill（选做）
向Pi发送提示词：
```
请从 https://github.com/anthropics/skills 下载 skills/pptx 完整目录，安装到当前项目的 .pi/skills/pptx。保留 SKILL.md、LICENSE.txt 和 scripts 等支持文件，记录源 commit。只安装这个 Skill，不修改其他项目，不自动安装依赖；如目标已存在先说明情况。完成后列出目录结构。
```
重启pi，调用：
```
/skill:pptx 请说明这个 Skill 的名称、用途和所在目录
```
S7：pptx目录结构截图
![S7](images/S7.png)
S8：Skill调用会话截图
![S8](images/S8.png)
```

> 如果你S3是分开两张图（S3-1模型切换、S3-2思考级别），把S3那一行改成两行：
```
![S3-1 模型切换](images/S3-1.png)
![S3-2 思考级别切换](images/S3-2.png)
```