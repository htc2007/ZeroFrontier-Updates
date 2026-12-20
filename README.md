# ZeroFrontier 零界边境 · 在线更新仓库

本仓库用于存放《ZeroFrontier 零界边境》的在线更新清单（`update_manifest.json`）以及各版本安装包 / 安卓 APK 的 Release 下载。

## 更新清单地址

游戏内 `Assets/StreamingAssets/update_url.txt` 第一行填写：

```text
https://htc2007.github.io/ZeroFrontier-Updates/update_manifest.json
```

备用 CDN（jsDelivr，缓存可能滞后，必要时访问 `https://purge.jsdelivr.net/gh/htc2007/ZeroFrontier-Updates@main/update_manifest.json` 刷新）：

```text
https://cdn.jsdelivr.net/gh/htc2007/ZeroFrontier-Updates@main/update_manifest.json
```

> 注意：`raw.githubusercontent.com`、`cdn.jsdelivr.net` 与 `github.io` 在中国大陆部分网络下可能不稳定；正式面向玩家发布时建议绑定自有域名 / 对象存储，或至少实测电脑端与移动端网络。
> 下载地址建议套一层国内可访问的 GitHub 加速前缀（当前清单使用 `https://ghfast.top/` + GitHub Release 原始链接），并在发版后实测两个安装包可下载。

## 清单字段说明

| 字段 | 必填 | 说明 |
|---|---|---|
| `versionCode` | 是 | 版本比较依据，必须大于玩家当前版本的 `BuildCode` 才会弹出更新。规则：`v2.4.0` → `2*10000 + 3*100 + 8 = 20400` |
| `versionName` | 是 | 更新弹窗显示的版本号，例如 `2.4.0` |
| `force` | 否 | `true` 时强制更新（当前客户端会按强制弹窗处理） |
| `notes` | 否 | 更新说明，支持换行 |
| `windowsUrl` | 电脑端更新必填 | 以 `.exe` 结尾时客户端自动下载并运行，所以**必须是安装程序（Setup.exe）**，不能直接填当前游戏主程序 `ZeroFrontier.exe`；填非 `.exe` 的网页地址时，电脑端自动打开浏览器让玩家手动下载 |
| `androidUrl` | 安卓端更新必填 | **APK 直链**，客户端会直接下载并调起系统安装器，不能用网盘分享页或 HTML 页面 |
| `windowsSha256` | 建议 | 安装包 SHA256（64 位十六进制小写），填写后客户端下载完会校验，不一致会删除文件并报错 |
| `androidSha256` | 建议 | APK 的 SHA256 |
| `publishedAt` | 否 | 发布时间 Unix 时间戳（秒） |

## 发版步骤

1. 准备安装包：
   - 电脑端：`ZeroFrontier_Setup_2.4.0.exe`（用 Inno Setup / NSIS 把 `ZeroFrontier.exe` + `ZeroFrontier_Data` 整个打包成安装程序，不要直接上传裸主程序）；
   - 安卓版：`ZeroFrontier_2.4.0.apk`。
2. 在本仓库 `Releases` 新建标签 `v2.4.0`，上传上面两个文件作为 Release Assets。
3. 用 PowerShell 计算校验值：
   ```powershell
   Get-FileHash .\ZeroFrontier_Setup_2.4.0.exe -Algorithm SHA256
   Get-FileHash .\ZeroFrontier_2.4.0.apk -Algorithm SHA256
   ```
4. 修改 `update_manifest.json`：
   ```json
   {
     "versionCode": 20400,
     "versionName": "2.4.0",
     "force": false,
     "notes": "更新说明",
     "windowsUrl": "https://github.com/htc2007/ZeroFrontier-Updates/releases/download/v2.4.0/ZeroFrontier_Setup_2.4.0.exe",
     "androidUrl": "https://github.com/htc2007/ZeroFrontier-Updates/releases/download/v2.4.0/ZeroFrontier_2.4.0.apk",
     "windowsSha256": "填写安装包SHA256",
     "androidSha256": "填写APK的SHA256",
     "publishedAt": 1797688183
   }
   ```
5. 提交并推送到 `main` 分支，GitHub Pages 生效后玩家启动游戏（或设置页点击「检查更新」）即可收到更新弹窗与更新动画。

## 注意事项

- `versionCode` 只能递增，不要回退。
- 修改清单后 GitHub Pages 通常 1 分钟内生效；jsDelivr / Raw 可能缓存旧清单，必要时使用带提交哈希的 jsDelivr 地址（如 `@6c0c93c`）或等待缓存刷新。
- 当前仓库清单为 v2.4.0（`versionCode=20400`），发布下一版前请按上面步骤替换安装包、更新下载地址与 SHA256。