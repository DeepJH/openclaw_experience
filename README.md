# openclaw 学习心得 🤖

## openclaw 是什么 🤔
openclaw 是一个 AI 网关。能够调用AI思考并操作环境。能够通过聊天工具、webui、命令行与其交互。  
简单来说，就是能对话、能实际帮你办事的一个 AI 助手。✨

## openclaw 能干什么 🚀
可以干很多事情，基本上都能干。💪

## openclaw 如何部署 🔧
网上已经有很多教程了，Bilibili、YouTube、知乎、CSDN、各种博客、官方文档。这些教程不能完全教你所有知识，但是可以很快地、基本地让你跑起来。📚

### 🚨 开始之前，需要注意安全性。🔒 🚨  
因为采用了云端的 AI，并且 openclaw 权限很大，有数据误删和数据泄露的风险，故应采用完全数据隔离，使用 docker 部署。但是这也大大增加了难度，因为网上的教程几乎都是实机部署，docker 方式部署后操作openclaw的命令也不统一，需要参考很多教程和文档。📋

### 主要分两个部分：基础的安装、skill ⚙️
- 基础安装，跟着教程操作，在需要填入信息时填入对应信息即可。📝
- skill 则在开启webui后可以方便直观地后续添加 🧩

### 默认配置问题修复 🔧
官方教程是残缺的，按照官方教程进行安装会一直重启，必须修改`~/user/.openclaw/openclaw.json`才能正常运行。
1. 在gateway中加入以下配置，可解决没有webui的问题 🌐
```
"controlUi": {
      "enabled": true,
      "allowedOrigins": [
        "http://localhost:18789",
        "http://127.0.0.1:18789"
      ],
      "allowInsecureAuth": true
    },
```
2. 将`"bind": "loopback"`,改成`"bind": "lan"`，可解决因为绑定错误而反复重启的问题。🔄
3. ~~docker内是无法执行`openclaw`相关命令的。可以使用`docker compose exec openclaw-gateway node dist/index.js`代替`openclaw`加上各种参数执行命令完成配对等操作。~~(新版似乎已经解决此问题) 💻

## openclaw 实际使用 🎯
到这里就已经可以正常对话了，但是还是不能执行操作，仍需配置hook、skills、tools以获得更好的体验。💬
> 使用`docker exec -it <container-id> /bin/bash`可以进入容器执行命令，加上`-u root`参数可以使用root权限执行命令（因为没有sudo），想要退出使用exit命令。🚪
### 配置hook 🪝
参考[官方文档的hook部分](https://docs.openclaw.ai/zh-CN/automation/hooks#hooks)即可完成hook配置
### 配置skills 🧩
内置skills使用root命令行安装brew后即可通过`openclaw config`直接批量安装。更多skills使用clawhub安装即可，clawhub安装参考官方文档。安装命令`clawhub install <skill-name>`
### 配置tools 🔧
在`~/user/.openclaw/openclaw.json`中修改`tools`部分为，以解锁权限：
```
"tools": {
    "profile": "full"
  },
```
### 安全沙箱 🛡️
文档表明，在 Docker 容器内运行工具以减少影响范围。既然已经在容器里部署了，就不再进一步隔离了。
### 实际执行任务 ✅
测试执行任务，尝试让 openclaw 查询天气，成功查询。☀️
测试执行任务，尝试让 openclaw 进行截图，一开始没有桌面环境截图失败。然后给出命令手动安装桌面。截图成功。📸

只学了主要的部分，还有多 openclaw 和各种设置等，性价比不高，有需要再学。📚

# 尝试变体 🔄
除了官方的部署方式外，还尝试了多种快速部署：
1. docker 国内优化镜像 🇨🇳
2. docker 优化镜像 ⚡
3. docker 虚拟机+常规部署 🖥️