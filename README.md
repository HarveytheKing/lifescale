# lifeScale•时距
> 把步履与梦境放进宇宙的尺度。  
> *Measure your steps and dreams on a cosmic scale.*
**lifeScale•时距** 是一款单文件、纯本地运行的 Apple 健康（Apple Health）数据可视化网页应用。直接导入 `export.zip` 或 `export.xml`，所有解析均在浏览器本地完成，数据零上传：

- **三大尺度空间（步履 · 梦境 · 登高）**：将历史累计步数、Apple Watch 睡眠时长与已爬楼层，换算为名山大川、历史事件与深空天体的宏观参照。
- **个人记录与月历溯源**：自动提取全历史极值（四大巅峰、暴走 vs 最宅、最早起 vs 最晚睡）、24 小时生活节律图及逐日月历核对视图。
- **开箱即用 & 隐私优先**：单个 HTML 文件即可运行，采用 Liquid Glass 液态玻璃设计，支持深浅双色主题与纪念卡片生成。

---

**lifeScale** is a standalone, browser-based Apple Health visualizer. Simply load your `export.zip` or `export.xml`—100% locally with zero server uploads—to explore your personal milestones in a Liquid Glass interface:

- **Steps, Sleep & Climb**: Translate your cumulative distance, Apple Watch sleep stages, and flights climbed into verifiable geographic, historical, and astronomical benchmarks.
- **Personal Records & Calendar**: Highlight all-time peaks, lifestyle contrasts, 24-hour daily rhythms, and a day-by-day traceability calendar.
- **Zero-Dependency & Private**: Runs from a single HTML file with dark/light themes and one-click shareable summary cards.


## 使用指南 / How to Use

### 1. 从 iPhone 导出 Apple 健康数据
1. 打开 iPhone 上的 **健康（Health）** App，点击右上角的**个人头像**。
2. 滑动到页面最底部，点击 **导出所有健康数据**，在弹出的确认框中选择 **导出**。
   > 💡 如果积累了多年健康数据，打包过程通常需要 1–3 分钟，请保持屏幕常亮直至系统分享面板弹出。
3. 通过隔空投送（AirDrop）、iCloud 云盘或文件传输工具，将生成的 `export.zip` 保存到当前设备（无需手动解压，网页支持直接读取压缩包，也兼容解压后的 `export.xml`）。

### 2. 导入网页生成可视化
1. 在浏览器（推荐 Chrome、Safari 或 Edge）中打开 **lifeScale•时距** 网页（或直接双击本地 `.html` 文件打开）。
2. 点击页面上的文件上传区域，或直接将 `export.zip`（/ `export.xml`）拖拽进浏览器窗口。
3. 等待浏览器本地解析完成（文件较大时一般需要 10–30 秒），即可浏览你的个人健康尺度与历史记录。
   > 🔒 **隐私说明**：所有数据解析均在浏览器本地内存中完成，文件不会上传至任何外部服务器。

---

### 1. Export Your Apple Health Data
1. Open the **Health** app on your iPhone and tap your **profile picture** in the top-right corner.
2. Scroll to the very bottom, tap **Export All Health Data**, and confirm by tapping **Export**.
   > 💡 If you have several years of records, preparing the archive typically takes 1–3 minutes—keep the screen awake until the share sheet appears.
3. Save or transfer the generated `export.zip` file to your device via AirDrop, iCloud Drive, or Files. You do not need to unzip it manually (both `export.zip` and extracted `export.xml` are supported).

### 2. Load into lifeScale
1. Open **lifeScale** in a modern browser (such as Chrome, Safari, or Edge), or double-click the local `.html` file directly.
2. Click the upload area or drag and drop `export.zip` (or `export.xml`) onto the page.
3. Wait a few seconds for local parsing to finish (larger archives over a few hundred MB may take 10–30 seconds), then explore your personal milestones and records.
   > 🔒 **Privacy Note**: All parsing runs locally in your browser—your health records are not uploaded to any server.

