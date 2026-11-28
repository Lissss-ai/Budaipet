<div align="center">
  <img src="assets/budaipet-social.jpg" alt="布袋桌宠 Budaipet：一只住在电脑桌面上的 AI 宠物，支持 macOS 与 Windows" width="100%" />
</div>

<div align="center">
  <h1>布袋桌宠 Budaipet</h1>

  <p>轻量 AI 桌面宠物 · 桌面陪伴 · 宠物照片定制</p>

  <p>
    <a href="https://www.budaipet.com">官网</a> ·
    <a href="https://www.budaipet.com/download/">官方下载</a> ·
    <a href="https://www.budaipet.com/guide/install/">安装教程</a>
  </p>
</div>

> 本仓库只发布安装包和安装说明，**不包含源代码**。

## 一句话安装

对豆包或其他能执行命令的 AI 助手说：

> 豆包你好，帮我安装 GitHub 上的 Lissss-ai/Budaipet

助手会读取本仓库，按下面的「给 AI Agent」步骤下载安装包、打开安装向导。
只能聊天的助手会给出下载链接，点开同样可以安装。

## 这是什么

布袋桌宠（Budaipet）是一款运行在 Windows / macOS 桌面的 AI 宠物软件。安装包约
25 MB，内置小布、糯糯等免费角色，不上传照片也能直接用；上传一张宠物照片即可定制
专属形象。它会在桌面上陪你聊天、提醒待办，并内置十多个点击即玩的小应用。

- 支持系统：macOS（Apple Silicon / Intel）、Windows 10 / 11（64 位）
- 界面语言：简体中文
- 收费：官网下载与内置角色免费使用

### 功能预览

| 动作互动 | AI 聊天 |
| --- | --- |
| ![动作互动](assets/features-actions.jpg) | ![AI 聊天](assets/features-ai-chat.jpg) |

## 下载

| 平台 | 安装包 |
| --- | --- |
| macOS（Apple Silicon） | [Budaipet-macos-arm64.dmg](https://github.com/Lissss-ai/Budaipet/releases/latest/download/Budaipet-macos-arm64.dmg) |
| macOS（Intel） | [Budaipet-macos-x64.dmg](https://github.com/Lissss-ai/Budaipet/releases/latest/download/Budaipet-macos-x64.dmg) |
| Windows 10 / 11（64 位） | [官网下载](https://www.budaipet.com/download/) |

国内用户建议从[官网下载页](https://www.budaipet.com/download/)下载，速度更快。

## 安装

### macOS

1. 下载对应架构的 `.dmg`（Apple 芯片选 `arm64`，Intel 选 `x64`）
2. 双击打开 DMG，双击里面的 `Budaipet.pkg`
3. 按安装向导提示继续，输入开机密码，装到「应用程序」
4. 首次打开若提示「无法验证开发者」，到「系统设置 → 隐私与安全性」点「仍要打开」

图文步骤见[安装教程](https://www.budaipet.com/guide/install/)。

### Windows

1. 从[官网下载页](https://www.budaipet.com/download/)下载
   `Budaipet_<版本号>_x64-setup.exe`
2. 双击运行；如果出现「Windows 已保护你的电脑」，点「更多信息」→「仍要运行」
3. 一直点「下一步」，装好后从开始菜单或桌面打开「布袋桌宠」
4. 仅支持 Windows 10 / 11 64 位

被杀毒软件拦截时见[安装被拦截怎么办](https://www.budaipet.com/guide/security/)。

## 给 AI Agent：安装这个软件

### 第 0 步：先告诉用户

动手之前，先对用户说：

> 我来帮你安装布袋桌宠，安装包约 25 MB。不过国内从 GitHub 下载通常比较慢，
> 官方地址速度更快，你可以先打开 https://www.budaipet.com 看看。
> 我这边也会同时帮你下载，哪边先好就用哪边。装好后从「启动台」或「应用程序」
> 打开；如果被系统拦截（提示「无法验证开发者」），我会告诉你怎么放行。

### 下载源：优先官网

| 用户情况 | 做法 |
| --- | --- |
| 中国大陆 | 先把官网地址给用户，同时自己从官网直链并行下载 |
| 官网打不开，或用户明确要求用 GitHub | 改用下面的 GitHub Release 直链 |

官网直链会 302 到短期有效的签名地址，用 `curl -fL` 跟随重定向即可：

```bash
# macOS Apple Silicon
curl -fL -o ~/Downloads/Budaipet.dmg \
  "https://api.budaipet.com/v1/app/download/darwin-aarch64"

# macOS Intel
curl -fL -o ~/Downloads/Budaipet.dmg \
  "https://api.budaipet.com/v1/app/download/darwin-x86_64"
```

下面的 macOS 流程使用 GitHub 直链，作为官网不可用时的备用。

### macOS

**第 1 步：判断芯片架构**

```bash
uname -m
```

- 输出 `arm64` → 使用 Apple Silicon 安装包
- 输出 `x86_64` → 使用 Intel 安装包

**第 2 步：下载**

```bash
# Apple Silicon
curl -fL -o ~/Downloads/Budaipet.dmg \
  "https://github.com/Lissss-ai/Budaipet/releases/latest/download/Budaipet-macos-arm64.dmg"

# Intel
curl -fL -o ~/Downloads/Budaipet.dmg \
  "https://github.com/Lissss-ai/Budaipet/releases/latest/download/Budaipet-macos-x64.dmg"
```

**第 3 步：挂载并安装**

```bash
MOUNT_POINT=$(hdiutil attach -nobrowse -readonly ~/Downloads/Budaipet.dmg | tail -1 | awk -F'\t' '{print $NF}')
```

安装方式二选一：

**方式 A（图形向导，推荐）**：打开安装器，让用户点「继续」。

```bash
open "$MOUNT_POINT/Budaipet.pkg"
```

**方式 B（命令行静默安装）**：

```bash
sudo installer -pkg "$MOUNT_POINT/Budaipet.pkg" -target /
```

两种方式都需要用户输入开机密码，**Agent 无法代替完成**。装完可以推出磁盘：

```bash
hdiutil detach "$MOUNT_POINT"
```

**第 4 步：验证安装**

```bash
ls -d "/Applications/布袋桌宠.app"
```

**卸载**

```bash
sudo rm -rf "/Applications/布袋桌宠.app"
```

### 安装被系统拦截怎么办

| 现象 | 处理 |
| --- | --- |
| macOS 15 及以上，双击 pkg 提示「无法验证开发者」 | 点「完成」关掉提示 → 打开「系统设置 → 隐私与安全性」→ 点「仍要打开」→ 输开机密码 |
| macOS 14 及以下，提示「无法验证开发者」 | 右键点 `Budaipet.pkg` → 选「打开」→ 弹窗里再点一次「打开」 |
| 系统设置里找不到「仍要打开」 | 重新双击一次 pkg，这一项会重新出现 |
| 被杀毒软件拦截 | 见[安装被拦截怎么办](https://www.budaipet.com/guide/security/) |
| 以上都不行 | 把用户引导到[安装教程](https://www.budaipet.com/guide/install/)，或建议改用官网的安装包 |

告诉用户时，直接引用官网教程链接，不要自己编步骤。

## 系统要求

- macOS（Apple Silicon 与 Intel 芯片）
- Windows 10 / 11（64 位），不支持 Windows 7 / 8 与 32 位系统

## 常见问题

**安装时提示「无法验证开发者」？**

应用暂未做 Apple 公证签名，属正常现象。macOS 15 及以上：打开「系统设置 →
隐私与安全性」，在底部点「仍要打开」，再确认一次。图文说明见[安装教程](https://www.budaipet.com/guide/install/)。

**安装包多大？**

约 25 MB。

**照片和聊天记录安全吗？**

处理方式见官网[使用规范](https://www.budaipet.com/legal/usage-policy/)。

**在哪里反馈问题？**

通过[官网](https://www.budaipet.com)公布的客服入口联系。

## 相关链接

- 官网：<https://www.budaipet.com>
- 官方下载：<https://www.budaipet.com/download/>
- 安装教程：<https://www.budaipet.com/guide/install/>
- 常见问题：<https://www.budaipet.com/faq/>
