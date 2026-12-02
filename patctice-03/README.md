# 实践课3：Pi Agent源码安装与编译

> 姓名：梁誉允  
> 作业目标：搭建Pi Agent本地源码开发环境，完成源码拉取、依赖安装、源码构建、产物验证，区分源码入口和编译后产物入口，理解npm workspaces多包项目的构建流程。  
> 本次重点：源码环境搭建；不要求打包exe、不要求下载大模型权重。

---

## 本次完成的六项任务

1. 任务一：实验准备，检查和安装开发工具（Node.js、npm、Git）  
2. 任务二：下载课程仓库源码，确认本地仓库来源、分支、提交哈希  
3. 任务三：阅读项目配置文件，确认安装、编译的依据  
4. 任务四：在仓库根目录安装项目依赖，理解`npm install --ignore-scripts`  
5. 任务五：本地编译构建，校验构建产物并验证可运行  
6. 任务六：启动本地源码版本，开启一次交互会话  

---

## 任务一 实验准备：检查和安装开发工具

### 操作说明

打开PowerShell，依次执行三条命令查看版本：

```powershell
node --version
npm --version
git --version
```

截图 S1：记录三条命令输出的版本号。
![S1](./images/S1.png)

任务二 下载课程仓库源码
说明：本次仓库沿用第二次作业 fork 的小组仓库；如果已经拉取过源码，可跳过 clone，直接校验仓库信息。
操作步骤
切换到全英文路径，执行 clone（替换成自己小组 fork 仓库地址）
powershell
git clone --branch main https://github.com/SAD-OpenLab/pi-hunnu-2026.git
cd pi-hunnu-2026
校验仓库信息（必须在仓库根目录执行）
powershell
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
截图 S2：包含当前目录、远端仓库地址、当前分支、完整提交哈希值。
![S2](./images/S2.png)

任务三 阅读配置，确认安装与编译的依据
使用 VS Code 打开仓库根目录，查看下面文件：
截图 S3-1：engines 字段
![S3_1](./images/S3_1.png)
截图 S3-2：scripts.build 配置
![S3_2](./images/S3_2.png)

问题回答
Node.js 版本要求在哪里？
Node.js 版本限制写在仓库根目录package.json的engines字段，规定 Node 版本不能低于 22.19.0。
npm run build实际从哪里读取命令？
在根目录执行npm run build时，npm 先读取根目录package.json中scripts下build对应的命令；这串命令会按顺序依次进入各个子包，再调用每个子包自己package.json里的 build 脚本完成编译打包。
补充理解：项目使用 npm workspaces 管理多个子包，必须在根目录统一安装依赖、统一构建，不能单独进入子包安装依赖，否则会破坏依赖锁文件。

任务四 安装项目依赖
操作
在仓库根目录执行：
powershell
npm install --ignore-scripts
截图 S4：截取安装完成的输出，区分警告和报错。
![S4](./images/S4.png)

命令作用解释
npm install：读取根目录package.json和package-lock.json，下载所有声明的依赖，在本地生成node_modules文件夹，同时关联 workspaces 里的本地子包。
--ignore-scripts：跳过安装阶段自动执行的postinstall、prepare等钩子脚本，不会影响后面手动执行npm run build。
这条命令没有-g，安装的是项目本地依赖，不是全局安装。

任务五 本地编译与构建产物验证
1. 首次构建（联网）
根目录执行：
powershell
npm run build
首次构建需要联网拉取模型目录配置数据，这里只是配置清单，不是大模型权重文件；后续再次构建可以使用离线命令npm run build:offline。
2. 校验构建产物
# 检查编译后的cli入口文件是否存在
Test-Path .\packages\coding-agent\dist\bundle\cli.js

# 运行编译好的产物，打印版本
node .\packages\coding-agent\dist\bundle\cli.js --version

# 查看构建退出码，0代表整体构建成功
$LASTEXITCODE

截图 S5：包含构建末尾日志、$LASTEXITCODE=0、Test-Path返回 True、版本号输出。
![S5](./images/S5.png)

任务六 启动本地源码版本并完成一次会话
1. 验证源码入口
根目录执行脚本：
powershell
.\pi-test.bat --version
重点：pi-test.bat是源码入口，直接加载 TS 源码运行，不需要先编译；
直接在终端敲pi命令，启动的是第一次实践课全局安装的版本，不是本次本地源码，不能用来证明本次实验成功。
2. 启动交互会话
powershell
.\pi-test.bat
发送测试提问示例：
text
请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。
截图 S6：包含启动命令、Pi 交互界面、自己的提问、模型返回的回答。
![S6](./images/S6.png)

问题回答
本次如何确保运行的是本地源码？源码入口与dist/bundle/cli.js入口分别适合什么场景？
使用.\pi-test.bat启动，它直接加载packages/coding-agent/src/cli.ts源码，不走 dist 打包后的文件，因此可以确定运行的是本地源码。
源码入口pi-test.bat：适合开发调试，改完源码不用每次重新 build，可快速测试；
dist/bundle/cli.js编译产物入口：适合正式运行，是全部代码编译打包完成后的版本，性能更好，用来验证完整构建结果。
