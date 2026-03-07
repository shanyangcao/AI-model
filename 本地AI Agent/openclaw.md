###  Windows 使用方式 

详细教程：[链接](https://n6fo0mbcz6.feishu.cn/wiki/EwWFww8WEiWFrQkPt2Jcl9Fqn4e)

 方法：WSL2 （ Windows 里自带的 Linux 子系统  ）+Ubuntu

- Windows 是你的**主房间**
- WSL2 是**房间里一个独立小隔间**
- 里面装的是 **Ubuntu（Linux 系统）**

#### 第一步：安装 WSL2 + Ubuntu

1. 电脑左下角搜索 **PowerShell**
2. 右键 → **以管理员身份运行**
3. 复制下面这行，粘贴进去，按回车：

```
wsl --install
```

1. 它会自动下载安装 Ubuntu，**完成后会让你重启电脑**。

👉 重启完，继续看第二步。

#### 第二步：打开 Ubuntu，设置账号密码

**不能开代理！！！**

**第一次**：

重启后，开始菜单里会出现 Ubuntu打开它，等它加载完。

它会让你设置：

- 用户名：随便写，比如 `abc`
- 密码：输入时屏幕不显示星号，正常输就行

# 🦞 Windows 安装 OpenClaw 完整教程

适用系统：

- Windows 10
- Windows 11

# 一、安装 Node.js（解压版）

OpenClaw 需要 **Node.js 20+**。

## 1 下载 Node

到 Node 官网下载 **Windows x64 zip 版本**
解压到例如：

```
D:\Develop software\Node.js\node-v20.20.0-win-x64
```

目录结构类似：

```
node.exe
npm
npm.cmd
npm.ps1
npx
```

## 2 配置环境变量

把 Node 目录加入 PATH：

```
D:\Develop software\Node.js\node-v20.20.0-win-x64
```

### 测试

打开 **CMD 或 PowerShell**

```
node -v
```

示例：

```
v22.22.1
```

再测试：

```
npm -v
```

# 二、PowerShell 执行策略

OpenClaw 安装脚本需要允许执行脚本。

打开 **PowerShell（管理员可选）**

运行：

```
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

提示：

```
是否要更改执行策略?
```

输入：

```
Y
```

# 三、安装 OpenClaw

运行官方安装脚本：

```
iwr -useb https://openclaw.ai/install.ps1 | iex
```

如果安装成功会显示类似：

```
OpenClaw Installer
[OK] Windows detected
[OK] Node.js found
Installing OpenClaw...
```

![img](https://cdn.nlark.com/yuque/0/2026/png/56763514/1771911881932-32bea65d-99ca-4ca4-844a-52c8521475c0.png)

![img](https://cdn.nlark.com/yuque/0/2026/png/56763514/1772865268836-320edad0-8f2c-4d91-93f4-89c9405e7acf.png)

# 🎯 正确流程（必须按顺序）

## 第一步：登录一个渠道

如果你想用 **WhatsApp（最常见）**，执行：

```
openclaw channels login --channel whatsapp
```

如果版本不识别 `--channel`，就执行：

```
openclaw channels login
```

然后它会让你选择渠道。

## 第二步：扫码登录

- 终端会显示二维码
- 用手机 WhatsApp 扫码
- 登录成功后它会保存 session

## 第三步：确认渠道已配置

执行：

```
openclaw channels list
```

你应该能看到类似：

```
whatsapp (connected)
```

------

## 第四步：再发送消息

```
openclaw message send --channel whatsapp --target +123456789 --message "Hello"
```

⚠️ 记得加：

```
--channel whatsapp
```

因为你现在没有默认渠道。

### 接入国内

#### 飞书

![img](https://cdn.nlark.com/yuque/0/2026/png/56763514/1772861867936-983538ac-60c2-4adf-ab04-d8be6501147c.png)

![img](https://cdn.nlark.com/yuque/0/2026/png/56763514/1772861742785-30cdab76-1d13-4ddf-bcb8-b8f64a3ef5c0.png)