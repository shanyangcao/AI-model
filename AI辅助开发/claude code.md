### 教程

Claude Code中文教程：100%免费，从入门到精通<https://claudecode.tangshuang.net/outline>

![img](https://cdn.nlark.com/yuque/0/2026/png/56763514/1772196734665-31d06366-38f3-43b8-995b-c0f1e17927c2.png)

### 安装claude code

![img](https://cdn.nlark.com/yuque/0/2026/png/56763514/1772196607907-ccf8f356-e702-4f84-810e-cf1ec110b13a.png)

#### 订阅

![img](https://cdn.nlark.com/yuque/0/2026/png/56763514/1772204675561-ece7ed31-cc89-4b35-ad8f-0b8068bdcbbe.png)



![img](https://cdn.nlark.com/yuque/0/2026/png/56763514/1772378702995-6b085c9d-038b-410a-876c-b1bb9cc844b0.png)

- **复制授权链接**按提示按 `c` 键，把这一长串 URL 复制到剪贴板。
- **在浏览器中打开链接**把复制的链接粘贴到浏览器地址栏并访问，按照页面提示完成 Claude 账号的登录和授权。
- **获取并粘贴授权码**授权成功后，浏览器会跳转到一个页面，显示一串授权码（code）。把这串代码复制，回到终端，在 `Paste code here if prompted >` 后面粘贴并回车，即可完成 CLI 登录。

#### api-key

**免费**里**好用**的模型：gpt5nano，minmax2.5，qwen3.5coder，还有glm5

##### 一、获取智谱 AI API Key

1. 访问 [智谱开放平台](https://open.bigmodel.cn/)，注册账号并完成实名认证。
2. 进入控制台 → 点击右上角头像 → 选择「API Keys」。
3. 点击「创建新的 API Key」，复制并保存好这串密钥（格式类似 `sk-...`）。

##### 二、配置环境变量（Windows）

**方法 1：图形界面设置（永久生效）**

1. 右键「此电脑」→「属性」→「高级系统设置」→「环境变量」。
2. 在「用户变量」区域点击「新建」，添加以下两个变量：

- - 变量名：`ANTHROPIC_AUTH_TOKEN`，变量值：粘贴你的智谱 API Key
  - 变量名：`ANTHROPIC_BASE_URL`，变量值：`https://open.bigmodel.cn/api/anthropic`

**点击「确定」保存，然后重启终端 / 命令行窗口。**

**方法 2：PowerShell 命令（临时 / 永久）**

- **临时生效（仅当前终端）**：powershell

```
$env:ANTHROPIC_AUTH_TOKEN="你的智谱API Key"
$env:ANTHROPIC_BASE_URL="https://open.bigmodel.cn/api/anthropic"
```

- **永久生效（系统级别）**：

```
[Environment]::SetEnvironmentVariable("ANTHROPIC_AUTH_TOKEN", "你的智谱API Key", "User")
[Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL", "https://open.bigmodel.cn/api/anthropic", "User")
```

##### 三、配置 Claude Code 配置文件

1. 在用户目录下找到 `.claude` 文件夹（路径：`C:\Users\你的用户名\.claude`），如果没有就新建一个。
2. 在里面新建 `settings.json` 文件，写入以下内容（替换 API Key）：json

```
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "你的智谱API Key",
    "ANTHROPIC_BASE_URL": "https://open.bigmodel.cn/api/anthropic",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "glm-4.5",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "glm-4.5",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "glm-4.5"
  }
}
```

1. 保存后重启 Claude Code，它会自动使用国内模型。

![img](https://cdn.nlark.com/yuque/0/2026/png/56763514/1772379683088-5da17020-f1e9-478d-ba68-4e69d27d278a.png)

![img](https://cdn.nlark.com/yuque/0/2026/png/56763514/1772379877408-1182e7d4-ad91-4c3e-b5d0-d4168c1ed61b.png)