<p align="center">
  <img src="https://qingplay-updates.zhupeiliang.chatgpt.site/brand.png" alt="轻播" width="76" height="76">
</p>

<h1 align="center">轻播 · Android 版</h1>

<p align="center">
  播放本地视频和网络串流，在同一局域网内发起或接收投屏。
</p>

<p align="center">
  <strong><a href="https://github.com/HakunaMatata-CN/qingplay-releases/releases/latest">下载最新正式版</a></strong>
  &nbsp; · &nbsp;
  <a href="https://github.com/HakunaMatata-CN/qingplay-releases/releases">更新记录</a>
  &nbsp; · &nbsp;
  <a href="https://qingplay-updates.zhupeiliang.chatgpt.site/">备用下载站</a>
</p>

## 安装与更新

- **首次安装**　适用于 Android 8.0 及以上。进入最新正式版页面，在附件中下载以 `.apk` 结尾的文件并打开，按系统提示安装。
- **已有旧版**　打开「设置 → 版本与更新 → 检查更新」。若无法连接，可手动下载最新版 APK 覆盖安装，无需卸载。
- **查看更新记录**　打开「设置 → 版本与更新 → 查看发布记录」。备用下载站保留最新版本及最近三个历史版本。

从 v1.1.6 起，轻播优先通过 GitHub Releases 检查更新和下载安装包。连接失败时会自动尝试备用下载站。检查和下载均无需登录。

## 如何选择下载文件

| 文件 | 用途 |
| --- | --- |
| `.apk` | Android 安装包。文件名中的数字是版本代码，例如 `8.apk` 对应 v1.1.6。 |
| `stable-v1.json` | 应用自动读取的[更新清单](https://github.com/HakunaMatata-CN/qingplay-releases/releases/latest/download/stable-v1.json)，无需手动下载。 |
| `Source code` | GitHub 自动生成的仓库快照，仅含公开说明文件，无法用于安装应用。 |

<details>
<summary>核对安装包</summary>

应用包名为 `app.qingplay`。应用内更新会核对包名、版本代码、签名证书、文件大小及 SHA-256。手动下载时，可将文件的 SHA-256 与对应发布页列出的校验值比对。

</details>
