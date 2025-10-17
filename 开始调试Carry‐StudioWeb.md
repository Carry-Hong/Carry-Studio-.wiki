## 1. 下载相关依赖
### 1.下载Node.js
#### Windows下载node.js
请访问[node.js](https://nodejs.org/zh-cn)官网下载Node.js
#### Linux发行版下载Node.js
>[!caution]
>尽量不要通过各发行版的软件包管理仓库下载Nodejs,因为他们都太旧了。  
>并且，使用软件包仓库下载Nodejs你可能需要安装额外的依赖，比如npm。

访问[node.js](https://nodejs.org/zh-cn)官网下载Node.js
<img width="1096" height="909" alt="image" src="https://github.com/user-attachments/assets/4f1711e3-b9b6-4bf9-883e-c992704fca46" />

建议使用Node.js给出的命令下载Node.js并使用nwm和npm。
### 2. 全局安装Hexo（可选，推荐）
```bash
npm install -g hexo-cli
```

如果您不全局安装Hexo，那么在您使用Hexo命令时，请在命令前面加上`npm`
例如这样：
```bash
npm hexo s
```
## 2. 开始调试
### 1.打开开放服务器
请使用以下命令打开开发服务器
```bash
hexo s
```
如果您未全局安装hexo，请使用以下命令
```bash
npm hexo s
```
>这是的s是server的开头，他的完整命令是`hexo server`

---
本文未完待续  
作者：小圳