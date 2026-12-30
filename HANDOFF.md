# 当期实时交接卡（HANDOFF）

> 更新时间：2026-12-30 ｜ 频道：咩喵情报局 · 《AI资讯速报》｜ 目标抢发：**2027-01-02 18:00 元旦档**

## 1. 当前期号与状态

- **当前期号**：`EP03`
- **正式选题**：《AI 视频长片直出大混战：可灵 4.5、Seedance 2.x、阿里 HappyWan、Google Veo 3.1 怎么选？》
- **当前状态**：**8/8 必选公开素材已全量采集入库**（零登录墙/反爬降级）；**工作台黑猫前景贴纸槽位 + `media_showcase` 暖调红框高亮与视频静音裁剪已开发并 `npm run build` 验收通过**；可立即进入 EP03 逐句口播台本撰写与装配。
- **主推标题**：`可灵 4.5、Seedance 2.6、Veo 3.1 怎么选？拆透 AI 视频长片直出真实成本`
- **备选标题**：`单次直出 45 秒带配音！可灵、Seedance、万相、Veo 怎么选？拆透隐藏成本`

## 2. 既定硬规则（不可突破）

1. **排期与节奏**：3 分钟基准（EP03 目标约 `2:55`，12 镜、650～750 字口播），保留开幕互动与结尾彩蛋。
2. **零新增月卡四级素材池**：全片采用官方公开 Demo + 官网定价一手截图 + 免费额度，不新增包月订阅。
3. **先收素材再写台本**：素材已齐，按实采画面写逐句台本，杜绝空洞废话。
4. **禁按时长承诺套话**：全篇台本、开头过渡与标题严禁「三分钟给你挑对」「3 分钟看懂」类套话。
5. **生图走本机 Gemini CLI**：封面（16:9 / 4:3）与正式黑猫贴纸优先调用本机 `gemini` CLI 生成后合入工程。

## 3. 工作台前置组件就绪状态（已构建验收）

- **方案 B · 桌面前景黑猫贴纸槽位（`src/engine/stageRenderer.js` + `schema.js` + `app.js`）**：
  - 支持 `mascotAction`：`idle`（桌边呼吸眨眼）/ `slide_away`（翻白眼 0.42s 横向滑走 + 摩擦烟尘）/ `paw_slap`（盯镜头 0.25s 放大前扑拍黑）。
  - 自动读取 `assets/props/black-cat/` 下 `cat_idle.png` / `cat_sideeye.png` / `cat_paw.png`；未到位前自动显示暖调赛璐璐黑猫占位贴纸跑通动效，后续放图无缝替换。
- **`media_showcase` 暖调增强与视频静音裁剪（`stageRenderer.js` + `videoExporter.js` + `app.js`）**：
  - 支持 `mediaUrl` 直载、暖调圆角边框、轻微慢推运镜（`slowZoom`）、随运镜锁定的可配置暖调红框高亮（`highlightBoxes`）、角标来源标注（`sourceTag`）、起止时间裁剪（`trimStart` / `trimEnd`）、默认静音（`muteVideo`）与离线导出逐帧精准 seek，以及无图时的暖调白板卡片降级。
- **构建与回归验收**：`npm run build` 零报错（`dist/workbench.html` 6276.7 KB），`npm run lint:ep01` PASS，严格复用 `http://127.0.0.1:5178/`。

## 4. 素材目录进度（`assets/media/ep03/` · 仅存本地，不入 `sync/`）

> 实采进度：**8 / 8 必选全部免登录直采成功（0 家触发登录墙降级）**；可选加分 0 / 1。

| 类型 | 文件名 | 镜号 | 规格 / 来源 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| 官方 Demo | `demo_01_kling.mp4` | 镜 4 | `9.97s` · `1920×1080` 30fps H.264 · `klingai.com/global/` | `[x] 已采集` |
| 官方 Demo | `demo_02_seedance.mp4` | 镜 6 前 | `8.03s` · `1920×1080` 30fps H.264 · `seed.bytedance.com/en/seedance` | `[x] 已采集` |
| 官方 Demo | `demo_03_happywan.mp4` | 镜 6 后 | `10.00s` · `1920×1080` 30fps H.264（含 AAC）· `happywan.cn` | `[x] 已采集` |
| 官方 Demo | `demo_04_veo31.mp4` | 镜 8 | `10.00s` · `1920×1080` 30fps H.264（含原声 AAC）· `deepmind.google/models/veo/` | `[x] 已采集` |
| 定价截图 | `shot_01_kling_pricing.png` | 镜 5 | `1920×1080` PNG · 可灵开放平台 4.5 样片模式（480p 0.4/s · 1080p 1.5/s） | `[x] 已采集` |
| 定价截图 | `shot_02_seedance_pricing.png` | 镜 7 | `1920×1080` PNG · 火山方舟 Seedance 2.x 按 token 计费表（46/28 元等） | `[x] 已采集` |
| 定价截图 | `shot_03_happywan_pricing.png` | 镜 7 | `1920×1080` PNG · 阿里云百炼 HappyWan（480P 0.3 / 720P 0.6 / 1080P 1.2 元/秒） | `[x] 已采集` |
| 定价截图 | `shot_04_veo31_pricing.png` | 镜 9 | `1920×1080` PNG · Google Cloud Gemini Platform Veo 3.1（$0.40 / Fast $0.10-$0.12） | `[x] 已采集` |
| 可选实测 | `bonus_00_cat_fail.mp4` | 镜 1 | 可选 0 成本每日免费额度实测（缺省用工作台大屏暖调翻车卡片） | `[ ] 可选` |

## 5. 剩余卡点与下一步

- **仅剩非阻塞卡点**：本机 Gemini CLI 缺有效 `AIza...` Key（正式黑猫 3 贴纸与 EP03 封面暂以占位贴纸/延后替换，不阻塞台本与配音）。
- **基准锚点索引**：[`anchors/manifest.json`](./anchors/manifest.json) ｜ **完整分镜**：[`episodes/ep03_storyboard.md`](./episodes/ep03_storyboard.md)。
- **下一步动作**：① 按已入库的 4 段 Demo + 4 张定价表立即写 EP03 逐句口播台本（650～750 字）；② 配音合成与工作台 `ep03` 工程装配；③ Gemini CLI Key 就绪后一键替换黑猫贴纸与封面，冲刺 `2027-01-02 18:00` 抢发。
