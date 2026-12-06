---
name: hmos-appgallery-poster
description: 为 HarmonyOS 应用制作应用市场宣传图/宣传页/上架海报/商店截图/详情页推广图/介绍视频（AppGallery promotional images and videos）。Use when 用户提到 宣传图、宣传页、宣传海报、上架图、上架海报、商店截图、应用市场截图、应用市场详情页图、AppGallery 推广素材、应用介绍图、产品介绍图、生图、宣传背景图、介绍视频、宣传视频、应用推荐视频、上架视频。
---

# 鸿蒙应用市场宣传图制作

为当前 HarmonyOS 工程生成一套可直接上传 AppGallery Connect 的宣传素材：介绍截图（应用详情页展示）+ 介绍视频（可选）。

## 总原则

1. **背景插画禁止用代码画**。像人类设计师一样：写提示词 → 调免费生图模型 → 看图 → 不满意换 seed/改提示词重来（见第 3 步）。代码只用于合成（拼图、圆角、文字排版、缩放导出）。
2. **规范先联网核实，再动手**。本文件内嵌的基线规格可能过时，每次任务先执行第 1 步。
3. **默认产出"标准宣传图套装"**：手机竖版 5 张（规范 3-10 张）+ 平板横版 3-5 张（规范 3-10 张）。用户要求"全套"或提到视频时，追加介绍视频（见第 5 步）。用户另有要求时按用户要求。
4. 所有产物写入 `<项目根>/promotion/`，不要污染工程源码目录。
5. 下载素材、生图等临时文件放项目目录，不要写入系统盘的 Temp 目录。

## 工作流程

### 第 0 步：分析应用

读以下文件提炼信息（不要问用户，自己读代码）：

- `AppScope/app.json5`：bundleName、icon、label
- `entry/src/main/module.json5`：abilities、权限、设备类型（是否支持 tablet/pc）
- `AppScope/resources/base/element/string.json` 与 `resources/zh/`：应用名
- `entry/src/main/resources/base/profile/main_pages.json` + `pages/` 下各页面：功能清单
- `resources/base/media/` 下 icon：用取色思路定品牌主色（可直接肉眼读图判定主色调）

产出 `promotion/plan.md`，包含：应用名、一句话定位、3-5 个核心卖点（每张宣传图对应一个卖点）、目标人群、品牌主色 hex、风格选型。

### 第 1 步：联网核实规范（必做）

用 websearch / webfetch 搜索并核对最新要求，搜索词示例：

- `AppGallery 宣传图 尺寸 规格 应用信息`
- `华为应用市场 应用介绍图片 截图 要求`
- `AppGallery 介绍视频 时长 分辨率 要求`
- `developer.huawei.com 主题设计指导及规范`（HarmonyOS 设计规范）
- `AppGallery Connect 图片规格 上架`

以华为官方文档（developer.huawei.com / AppGallery Connect 帮助中心）为准。若官方页 JS 渲染抓不到，用上述关键词搜二手权威来源交叉验证。**最准来源是 AGC 后台版本草稿页本身**：若用户提供了后台 DOM 实测数据，直接采用并联网交叉核对；页签与方向选项随应用声明的设备类型动态变化，每个应用以后台实际显示为准。

**基线规格表（2026-11-22 AGC 后台版本草稿页 DOM 逐条实测）**：

介绍截图（版本信息 → 介绍截图）：

| 素材 | 数量 | 最低尺寸/比例 | 格式与限制 |
| --- | --- | --- | --- |
| 手机竖屏截图 | 3-10 张 | 1080×1920（9:16） | PNG/JPG/JPEG 单张 ≤5MB；WEBP ≤200KB |
| 平板横屏截图 | 3-10 张 | 1920×1280（3:2） | 同上 |
| 手机横屏截图 | ❌ AGC 不收（页签单选钮禁用锁定） | — | — |
| 平板竖屏截图 | ❌ AGC 不收（页签单选钮禁用锁定） | — | — |

介绍视频（4 个视频位，规格详见第 5 步）：手机竖向 1080×1920（9:16）、平板横向 1920×1280（3:2）、应用推荐视频 4:3、更新视频 1920×1080（16:9）；均 MOV/MP4、≤500MB、15 秒~2 分钟。

其他素材（仍需联网核实）：

| 素材 | 尺寸/比例 | 格式与限制 |
| --- | --- | --- |
| 应用市场图标 | 216×216（AGC 后台）/ 512×512 | PNG，圆角由后台裁剪 |
| HarmonyOS 桌面图标前景/背景 | 1024×1024 | PNG，透明，禁止自带圆角边距阴影 |
| PC 端素材 | 应用声明支持 PC 时才出现对应页签，规格以后台 DOM 为准 | — |

**审核红线**：图中不得出现 iOS / iPhone / 苹果商店 / 竞品应用商店字样或设备外观；不得出现与实际功能不符的虚假宣传；不要出现国旗、政治敏感元素；截图中不要暴露隐私信息。

将核实结果记入 `promotion/plan.md`。

### 第 2 步：模拟器截图（产品介绍图素材）

1. `devecocli devices` 检查设备；无设备则启动模拟器。
2. 若工程未构建：`devecocli build`；然后 `devecocli run --skip-build` 安装启动。
3. 逐页截图（**默认用 hdc 截屏，不要用 verify_ui**，UI 校验工具仅在用户明确要求 UI 验证时使用）：

```powershell
hdc shell "snapshot_display -f /data/local/tmp/shot_1.jpeg"
hdc file recv /data/local/tmp/shot_1.jpeg .\promotion\shots\shot_1.jpeg
```

4. 按卖点规划截图：每个核心功能页至少一张；导航到对应页面后再截下一张。
5. 截图若非 1080 宽，在 plan.md 记录实际分辨率，合成时等比缩放。

### 第 3 步：AI 生图——模拟人类绘画（多风格背景）

**方式 A（默认，免费无 Key）：Pollinations 直连**

URL 形式（prompt 需 URL 编码、用英文）：

```
https://image.pollinations.ai/prompt/{encoded_prompt}?width=1024&height=2048&seed={n}
```

**2026-11 实测注意**：

- **不要带 `nologo=true`**，该参数已转为付费（返回 402 Payment Required）；`model=flux` 也不要带，用默认模型即可。
- 免费通道限流，首次请求常见 503（提示 Retry after 10s），**等 12 秒重试，最多 5 次一般能成**。

```powershell
$prompt = [uri]::EscapeDataString("soft gradient fluid abstract background, deep blue and cyan, smooth flowing shapes, no text, no watermark")
foreach ($i in 1..5) {
  Start-Sleep -Seconds 12
  try {
    Invoke-WebRequest -Uri "https://image.pollinations.ai/prompt/$prompt`?width=1024&height=2048&seed=42" -OutFile .\promotion\bg\style1_s42.png -TimeoutSec 120
    break
  } catch { }
}
```

人类式迭代：每种风格生成 2-3 个 seed，逐张查看（读图判断质量），不满意就改提示词或换 seed 重来，不要一次生成几十张。

**方式 B（降级，用户要求"像人一样操作网页"时）：浏览器自动化**

若 deveco.json 配置了浏览器类 MCP（如 `@playwright/mcp`），则打开免费生图站（pollinations.ai 等），模拟人类：输入提示词 → 等待出图 → 下载到 `promotion/bg/`。没有该 MCP 则直接用方式 A。

**方式 C：环境里已配置的生图 MCP/连接器**（如可画连接器自带的 AI 生图），存在则优先于 A。

**风格库**（按应用类型在 plan.md 选 3-5 种，每种对应 1-2 张宣传图）：

| 风格 | 适用 | 提示词关键词 |
| --- | --- | --- |
| 渐变流体 | 工具/科技/AI | soft gradient fluid abstract, smooth flowing shapes |
| 极简几何 | 效率/商务 | minimalist flat design, geometric shapes, clean, pastel |
| 3D 卡通渲染 | 儿童/教育/休闲 | cute 3d cartoon render, soft lighting, playful |
| 自然风光摄影 | 生活/健康/旅行 | natural landscape photography, golden hour, bokeh |
| 国潮插画 | 内容/文化 | chinese traditional illustration, modern guochao style |
| 暗黑霓虹 | 游戏/电竞 | dark neon glow, cyberpunk, dramatic lighting |
| 柔和弥散光 | 社交/情感 | soft diffuse light, dreamy pastel, warm |

**提示词铁律**：必须包含 `no text, no watermark` —— 画里的文字交给第 4 步排版，生图模型的文字必乱。配色围绕品牌主色写。

### 第 4 步：合成产品介绍图（勾画鸿蒙手机轮廓 + 文案）

用 Python + Pillow 合成（无则 `pip install pillow`）。每张竖版图结构：

```
┌─────────────────┐  1080×2400
│  应用名（大标题）   │  ← 标题区：应用名 + 一句话卖点，主色/白字
│  一句话卖点        │
│ ╭─────────────╮ │
│ │ 鸿蒙手机轮廓   │ │  ← 机身：品牌主色渐变圆角矩形（r≈140px），
│ │ ┌─────────┐ │ │     描边高光，内嵌第 2 步截图（同样圆角裁切）
│ │ │ 模拟器截图│ │ │
│ │ └─────────┘ │ │
│ ╰─────────────╯ │
│  icon + 应用名    │  ← 底部品牌区
└─────────────────┘
```

最小可用骨架（按需改参数，不要照抄硬套）：

```python
from PIL import Image, ImageDraw, ImageFilter, ImageFont

W, H = 1080, 2400
bg = Image.open("bg/style1_s42.png").convert("RGB")
bg = bg.resize((W, H))  # 背景铺满，必要时先 crop 再 resize 保持比例

img = bg.copy()
draw = ImageDraw.Draw(img)

# 鸿蒙手机轮廓
frame_w, frame_h = 760, 1560
fx, fy = (W - frame_w) // 2, 560
body = Image.new("RGB", (frame_w, frame_h), (20, 20, 25))
mask = Image.new("L", (frame_w, frame_h), 0)
ImageDraw.Draw(mask).rounded_rectangle([0, 0, frame_w, frame_h], radius=110, fill=255)
img.paste(body, (fx, fy), mask)

shot = Image.open("shots/shot_1.jpeg").convert("RGB")
shot = shot.resize((frame_w - 24, int((frame_w - 24) * shot.height / shot.width)))
if shot.height > frame_h - 24:
    shot = shot.crop((0, 0, shot.width, frame_h - 24))
smask = Image.new("L", shot.size, 0)
ImageDraw.Draw(smask).rounded_rectangle([0, 0, shot.width, shot.height], radius=98, fill=255)
img.paste(shot, (fx + 12, fy + 12), smask)
draw.rounded_rectangle([fx, fy, fx + frame_w, fy + frame_h], radius=110, outline=(255, 255, 255), width=4)

# 文案（中文字体：Windows 用 msyh.ttc，装了 HarmonyOS Sans 则优先）
font_big = ImageFont.truetype("C:/Windows/Fonts/msyh.ttc", 88)
font_sub = ImageFont.truetype("C:/Windows/Fonts/msyh.ttc", 46)
draw.text((W // 2, 300), "应用名", font=font_big, fill=(255, 255, 255), anchor="mm")
draw.text((W // 2, 410), "一句话卖点", font=font_sub, fill=(230, 230, 230), anchor="mm")

img.save("final/phone/poster_1.png", optimize=True)
```

要求：

- 平板/PC 版改为横构图：截图居左或居右，文案区对侧，分辨率按第 1 步核实结果。
- 导出后逐张检查：PNG/JPG/JPEG 单张 ≤5MB（WEBP ≤200KB；超了转 JPG quality=88 或降采样）、文字不压主体、圆角自然。
- 文案从 plan.md 的卖点提炼，短句化（≤12 字/行），禁止虚假功能描述。

### 第 5 步：介绍视频——真视频制作（用户要求"全套"、提到视频/宣传视频时制作）

不是静态图轮播。参照 HarmonyOS 发布会宣传片的观感：AI 氛围镜头 + 真实操作实录 + 简洁卖点字卡，完整流水线制作。AGC 4 个视频位规格（2026-11-22 实测，均 MOV/MP4、≤500MB、15 秒~2 分钟）：

| 视频位 | 分辨率/比例 | 备注 |
| --- | --- | --- |
| 手机介绍视频（竖向） | 1080×1920（9:16） | ⚠️ 旧记录 720×1280 已过时，以实测为准 |
| 平板介绍视频（横向） | 1920×1280（3:2） | |
| 应用推荐视频 | 1600×1200 或 1200×900（4:3） | |
| "更新截图/视频"中的视频 | 1920×1080（16:9） | |

**5.1 分镜脚本**：基于 plan.md 卖点写 `promotion/video_storyboard.md`。典型 20-40 秒结构：AI 氛围片头 3-4 秒 → 应用实录（核心功能演示，交替卖点字卡）→ 应用 icon/名称收尾。每个镜头注明：内容、时长、素材来源（AI 生成 / 实录 / 字卡）。

**5.2 镜头素材——三类来源**：

A. **应用实录**（免费必拍，宣传片主体）：

```powershell
hdc shell "screenrecord --time-limit 10 --bit-rate 8000000 /data/local/tmp/clip_func1.mp4"
hdc file recv /data/local/tmp/clip_func1.mp4 .\promotion\video\raw\clip_func1.mp4
```

每个核心功能录 8-12 秒；操作放慢一拍（成片观感刚好）；录前清通知栏、固定模拟器窗口；录完 `hdc shell "rm /data/local/tmp/clip_*"` 清理设备。

B. **AI 生成动态镜头**（片头氛围/空镜转场；2026-11-22 实测需 Key）：

- Pollinations 视频接口：`GET https://gen.pollinations.ai/video/{URL编码英文prompt}?model=google/veo-3.1-fast&duration=4`，返回 MP4。模型可选 bytedance/seedance-2.0、alibaba/wan-3.0、kwaivgi/kling-v4.0-flash、lightricks/ltx-2.5-fast 等（`GET /video/models` 查实时列表）；支持 `image=` 参数传首帧做图生视频（可把成品海报/截图"动起来"）。
- **实测：视频接口无 Key 返回 401；图片接口仍免费无 Key**。Key 获取：引导用户在 enter.pollinations.ai 注册创建 secret key（或设备授权流程：用户浏览器批准，Key 存 `~/.config/pollinations/agent-key`，权限 0600，严禁写入仓库/聊天/日志）。生成等待 30-120 秒，失败间隔 15 秒重试，最多 5 次。
- 备选通道（用户已配 Key 则优先）：智谱 CogVideoX、阿里百炼万相 wanx、硅基流动——注册均有免费额度，让用户提供 Key 即可。
- 空镜提示词：写氛围不写产品（光影流动、材质微距、宏观自然），必带 `cinematic, smooth camera movement, no text, no watermark`，配色贴品牌主色。

C. **保底降级（完全无 Key 时）**：Pollinations 免费生大图 + ffmpeg `zoompan` 缓慢推拉模拟运镜（每帧 zoom +0.0005，单镜头 4 秒推幅 ≤10%），观感接近实拍空镜。**必须向用户言明这是降级方案，不是 AI 生成视频**。

**5.3 剪辑合成**（ffmpeg；优先用已装的 `E:\tools\ffmpeg\ffmpeg-9.1-essentials_build\bin\ffmpeg.exe`，无则见 5.4）：

1. 每镜头统一规格：`scale=W:H:force_original_aspect_ratio=increase,crop=W:H,setsar=1,fps=30`，trim 到分镜时长。
2. 转场拼接：xfade 淡入淡出 0.5 秒（offset 依次递增"前段时长-0.5"）；AI 镜头与实录衔接处可用 0.3 秒叠化遮住色调差。
3. 卖点字卡：drawtext（`C:/Windows/Fonts/msyh.ttc`，白字+柔和阴影），`enable='between(t,start,end)'` 控制出入时段，alpha 表达式做淡入淡出；字卡只出关键词（每行 ≤8 字）。
4. BGM：默认无声；用户给音乐才 `-i bgm.mp3 -c:a aac -shortest`，提醒规避版权音乐。
5. 导出：H.264 + yuv420p + 30fps + MP4，码率 10Mbps；时长铁律 15 秒~2 分钟、≤500MB。

多镜头 xfade 骨架（视频素材版，两镜头示例，多镜头按 [v0][v1] 链式追加）：

```powershell
& E:\tools\ffmpeg\ffmpeg-9.1-essentials_build\bin\ffmpeg.exe `
  -i .\promotion\video\raw\ai_intro.mp4 `
  -i .\promotion\video\raw\clip_func1.mp4 `
  -filter_complex "[0:v]trim=0:4,scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1,fps=30[v0];[1:v]trim=0:10,scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1,fps=30[v1];[v0][v1]xfade=transition=fade:duration=0.5:offset=3.5[vout]" `
  -map "[vout]" -c:v libx264 -pix_fmt yuv420p -b:v 10M .\promotion\final\video\phone_intro.mp4
```

横版视频（平板/更新/推荐视频位）只换 scale/crop 尺寸（1920×1280、1920×1080 或 4:3）。

**5.4 ffmpeg 获取**：`ffmpeg -version` 检查；无则下载静态构建解压到 `E:\tools\ffmpeg`（严禁装到 C 盘）：

```powershell
New-Item -ItemType Directory -Path E:\tools -Force | Out-Null
Invoke-WebRequest -Uri "https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.zip" -OutFile E:\tools\ffmpeg.zip
Expand-Archive E:\tools\ffmpeg.zip -DestinationPath E:\tools\ffmpeg
# 实际可执行文件在 E:\tools\ffmpeg\ffmpeg-x.x-essentials_build\bin\ffmpeg.exe
```

**5.5 视频自检**：时长 15 秒~2 分钟；分辨率=视频位规格；≤500MB；ffprobe/播放器可正常解码；AI 镜头与实录色调衔接自然、无卡顿；字幕无错别字。

### 第 6 步：可选增强——网页绘图工具（可画连接器等）

可画（Canva）自带大量内置图形资产：现成模板（App 推广/手机海报类）、形状、插画贴纸、图标、字体排版。AI 借助可画连接器可以直接套用这些内置图形精修，**不必从零绘制**。

1. 检查项目 `deveco.json` / 全局配置的 `mcp` 段是否有可画（canva）、Figma、MasterGo、Pixso 等设计类连接器。
2. **有可画**：搜索其内置模板（关键词 "app promotion" / "手机海报"）→ 把第 3 步 AI 背景与第 2 步截图替换进模板占位区 → 用内置图形微调排版与文案 → 导出回 `promotion/final/`。利用的是可画的现成设计资产，速度快且专业。
3. **无**：跳过本步，主流程（免费生图 + 合成）已足够；交付时告知用户可配置可画连接器获得模板精修能力。

**定位**：本步是锦上添花的精修增强。宣传图的主产出始终以第 3 步免费生图（Pollinations）+ 第 4 步代码合成为准，可画仅当连接器存在且用户需要更精致的模板化排版时使用。

### 第 7 步：自检与交付

对 `promotion/final/` 每张图核对：

- [ ] 分辨率 = 第 1 步核实的规格（尺寸、比例）
- [ ] 截图 PNG/JPG/JPEG 单张 ≤5MB（WEBP ≤200KB）
- [ ] 手机竖屏 3-10 张、平板横屏 3-10 张，每张对应一个卖点
- [ ] 无 iOS/苹果/竞品字样，无水印，无乱码文字
- [ ] 中文文案无错别字，与应用实际功能一致
- [ ] 视频（若产出）：时长 15 秒~2 分钟、分辨率匹配视频位、MP4、≤500MB、可正常播放

目录结构：

```
promotion/
  plan.md          # 卖点、规格核实记录、风格选型
  shots/           # 模拟器原始截图
  bg/              # AI 生成背景（多风格、多 seed）
  video_storyboard.md  # 视频分镜脚本（若产出视频）
  video/raw/       # 视频原始镜头（实录 + AI 生成）
  final/phone/     # 手机端成品
  final/tablet/    # 平板端成品（若适用）
  final/pc/        # PC 端成品（若适用）
  final/video/     # 介绍视频成品（若产出）
  manifest.md      # 交付清单：文件名、尺寸、大小、对应卖点
```

交付时向用户报告：成品路径、每张图/视频的尺寸与对应卖点、以及上架 AppGallery Connect 时应上传的位置（介绍截图 → 版本信息；介绍视频/推荐视频/更新视频 → 对应视频位）。
