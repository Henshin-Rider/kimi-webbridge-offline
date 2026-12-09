# Kimi WebBridge 离线安装包（非官方镜像）

给打不开 kimi.com 的电脑用。这里的两个文件都从 Kimi 官网原样下载，**没有改动**；版权归原作者，以官网为准。

| 文件 | 是什么 | 版本 | sha256 |
| --- | --- | --- | --- |
| [kimi-webbridge-extension.zip](kimi-webbridge-extension.zip) | Chrome 浏览器插件 | 2.0.40 | `a140b6e09b7eda89250d39b294e33c573c01ae361cbf45cb2cc03c5cd89b8083` |
| [kimi-webbridge-windows-amd64.exe](kimi-webbridge-windows-amd64.exe) | Windows 本机服务（kimi-webbridge） | v2.0.40 | `fa20580bc8e3b690a59d037daf2de191512a6562629f785011b9c6a42073eaee` |

插件和服务要**同一版本**一起用。

## 安装（Windows + Chrome）

### 1. 本机服务

打开 PowerShell，粘贴下面这一行回车（下载到官方默认位置并启动；已装过就只启动）：

```powershell
$b="$env:USERPROFILE\.kimi-webbridge\bin"; $e="$b\kimi-webbridge.exe"; if (!(Test-Path $e)) { New-Item -ItemType Directory -Force $b | Out-Null; Invoke-WebRequest "https://github.com/Henshin-Rider/kimi-webbridge-offline/raw/main/kimi-webbridge-windows-amd64.exe" -OutFile $e -UseBasicParsing }; & $e start
```

也可以手动：下载 exe，改名为 `kimi-webbridge.exe`，放到 `%USERPROFILE%\.kimi-webbridge\bin\`，再运行 `kimi-webbridge.exe start`。

服务不会开机自启：**重启电脑后再运行一次上面那一行**。查看状态：

```powershell
& "$env:USERPROFILE\.kimi-webbridge\bin\kimi-webbridge.exe" status
```

### 2. 浏览器插件

1. 下载 `kimi-webbridge-extension.zip`，右键「全部解压缩」
2. Chrome 地址栏打开 `chrome://extensions`（Edge：`edge://extensions`）
3. 打开右上角「开发者模式」
4. 点「加载已解压的扩展程序」，选解压出来的文件夹（里面直接有 `manifest.json` 的那一层）
5. 工具栏出现 Kimi 图标，就装好了

## 和官方安装方式的关系

官方 Windows 安装命令是 `irm https://cdn.kimi.com/webbridge/install.ps1 | iex`，它做三件事：下载同一个 exe 到同一位置、`start`、`install-skill -y`（给 Claude Code 等 AI 编程工具装 skill）。上面的命令只做前两件。需要 skill 的话，装好后自己运行 `kimi-webbridge.exe install-skill`。

## 换新版本

1. 版本号看 <https://cdn.kimi.com/webbridge/latest/version.json>（里面有各平台 exe 的地址和 sha256）
2. exe：`https://cdn.kimi.com/webbridge/<版本>/releases/kimi-webbridge-windows-amd64.exe`
3. 插件：`https://kimi-web-img.kimi.ai/webbridge/latest/extension/kimi-webbridge-extension.zip`（解压后看 `manifest.json` 的 version）
4. 两个文件一起覆盖，更新上表的版本和 sha256
