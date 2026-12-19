# 🎵 Spotify 歌单转 am-hook 格式转换器

一个零依赖的纯本地单文件网页工具（`spotify-to-amhook.html`），可将导出的 Spotify 歌单（JSON、CSV 或纯文本）快速转换为可直接导入 **am-hook** 的 **`am-hook-library` (v1)** 格式 `.json` 文件。

整个转换过程完全在你的浏览器本地运行——无需安装 Python、Node.js，无需搭建后端服务器，也无需任何 Spotify 或 Apple API 密钥。✨

---
<img width="1606" height="1048" alt="image" src="https://github.com/user-attachments/assets/501805b0-f45e-42ed-802a-1f3531a5d889" />


## ✨ 功能特性

- 💻 **100% 本地运行：** 双击 `spotify-to-amhook.html` 即可在任意现代浏览器中打开使用。
- 📥 **多格式自动识别：**
  - **Trackify JSON**（读取 `tracks[].title`、`artists`、`length`、`added`）
  - **JSPF JSON**（例如开源扩展 *Playlist Exporter* 导出的文件）
  - **CSV 表格文件**（支持 Exportify、TuneMyMusic、Soundiiz 导出格式）
  - **纯文本列表**（每行一首，格式为 `歌名 - 歌手`）
- 🔍 **智能曲库匹配：** 通过 JSONP 直接调用 Apple 公开的 iTunes Search 接口搜索歌曲；当歌手名为英文或拼音而 Apple Music 为中文名时，会自动回退为精简歌名进行匹配，并根据歌曲时长挑选最准确的版本。
- 🌍 **多地区商店支持：** 支持切换与你的 `am-hook` 一致的 Apple Music 地区商店（如 `ca`、`us`、`gb`、`hk`、`tw`、`cn`、`jp`、`au`、`sg`、`de`、`fr`）。

---

## 🚀 快速开始

### 1. 导出你的 Spotify 歌单 📤
使用任意免费导出工具将歌单保存为 JSON 或 CSV 文件：
- **Trackify（Playlist Exporter）：** 网页工具，公开歌单无需登录即可直接导出为 **JSON**
- **Playlist Exporter（Chrome 扩展）：** 由 `cdslipp` 开发的开源扩展，可直接导出为 **JSON**
- **Exportify（`exportify.app`）：** 开源网页工具，可导出为 **CSV**

### 2. 转换为 am-hook 格式 🔄
1. 下载 `spotify-to-amhook.html`，双击在浏览器中打开。
2. 将导出的 `.json` / `.csv` / `.txt` 文件拖入虚线框内（或直接把文件内容粘贴到下方文本框中）。
3. 确认或修改歌单名称，并选择对应的 **Apple 地区商店**（建议与你在 `am-hook` 中使用的地区一致）。
4. 点击转换按钮，等待所有曲目匹配完成 ⏳。
5. 点击下载按钮，保存生成的 `<歌单名>.am-hook-playlist.json` 文件 💾。

### 3. 导入到 am-hook 🎧
1. 打开 `am-hook`，进入左侧栏的 **媒体库（Library）**。
2. 点击 **`⋯`** 菜单 → **导入（Import…）**。
3. 选择刚刚下载的 `.am-hook-playlist.json` 文件。
4. 选择 **合并（Merge）**，即可在不覆盖现有媒体库的情况下添加该歌单 ✅。

---

## 📂 支持的输入格式

| 格式 | 常见来源 | 说明 |
| --- | --- | --- |
| **Trackify JSON** | Trackify 歌单导出工具 | 完整保留歌单名称、歌曲时长与添加时间。 |
| **JSPF JSON** | `cdslipp` Playlist Exporter | 读取 `playlist.title` 与 `playlist.track[]`。 |
| **CSV** | Exportify、TuneMyMusic、Soundiiz | 自动识别常见表头（如歌名、歌手、时长、添加时间等）。 |
| **纯文本** | 手动整理列表 | 每行一首歌（如 `歲月如歌 - Eason Chan`）。 |

---

## 🛠️ 常见问题排查

- **部分歌曲显示 `[MISS]`（未匹配）怎么办？** 🧐
  - 少数歌曲在 Spotify 上使用英文译名，而在 Apple Music 上仅收录中文原名（或因地区版权限制未在当前商店上架），这类曲目建议在 `am-hook` 中手动搜索添加。
  - 可以尝试切换其他地区商店（例如部分粤语或华语歌曲在 `hk`、`tw` 或 `ca` 商店中更容易匹配到）。
- **歌单很大时匹配速度变慢或短暂停顿？** ⏱️
  - 为避免触发 Apple 公开搜索接口的频率限制，工具每次查询之间会自动间隔约 350 毫秒；若遇到限流或网络波动，会在等待 3 秒后自动重试一次。
- **匹配到了翻唱版或现场版（Live）？** 🎼
  - 工具会根据原歌单中的歌曲时长来挑选最接近的官方版本；JSON 与 Exportify CSV 通常包含准确时长，而纯文本列表因缺少时长信息，默认选用首条搜索结果。

---

## 🔒 工作原理与隐私说明

- 📄 你导入的歌单文件仅在本地浏览器内存中解析，不会上传至任何第三方服务器。
- 🌐 转换过程中仅会向 Apple 公开的 `https://itunes.apple.com/search` 接口发送歌曲搜索关键词、类型与地区代码，用于获取有效的 Apple Music 曲目 ID、专辑 ID 与封面链接。
- 🚫 本工具不包含任何统计代码、广告或数据追踪功能。

---

## ⚠️ 免责声明

本项目为独立开发的开源辅助工具，**与文中提及的任何品牌、平台或第三方服务均无任何隶属、合作或官方授权关系**（包括但不限于 Spotify、Apple、Apple Music、iTunes、am-hook、Trackify、Exportify、TuneMyMusic、Soundiiz 等）。所有产品名称、标志与商标均归其各自所有者所有，仅供识别与兼容说明之用。
