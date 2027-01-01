# Programmatic Video（程序化视频：Remotion + FFmpeg + WhisperX）

用代码批量生产短视频：脚本 → 配音 → 字幕对齐 → 模板合成 → 导出质检。
设计思想借鉴 Remotion 官方 Agent Skills 与文档（只读公开资料，未安装第三方代码）；
FFmpeg 负责确定性媒体处理，WhisperX 负责词级字幕时间轴，Remotion 负责数据驱动的画面模板。

## 何时触发

- “批量做短视频 / 口播视频 / 图文转视频 / 产品演示视频”
- “给视频加字幕、裁竖屏、拼接、压缩、提取封面”
- “同一模板换文案/图片/数据出几十条视频”（Remotion 的主场）
- “把文章/脚本自动变成带配音字幕的成片”

不触发：单张图片生成或修图（media 工具）、纯语音消息（spoken-audio）、
纯录音转文字稿（transcribe-recordings）、播客节目（generate_podcast）、
真人出镜剪辑的创意决策（本技能只做程序化合成与媒体处理）。

## 本机环境（2026-12-28 实测）

| 工具 | 状态 |
|---|---|
| Node.js | v24.22.1（`/usr/bin/node`） |
| npm | 10.9.4 |
| FFmpeg / ffprobe | 9.1，含 libx264、libx265、libass、libfreetype；`drawtext`/`subtitles`/`ass` 滤镜可用 |
| Python | 3.12.3；有 numpy、Pillow |
| 中文字体 | Noto Sans CJK SC（`/usr/share/fonts/opentype/noto/NotoSansCJK-Bold.ttc`） |
| WhisperX / torch / faster-whisper | **未安装**（见「WhisperX」一节的替代路线） |
| Remotion | **未安装**（默认不装；启用条件见「Remotion」一节） |

复查命令：`which node npm ffmpeg ffprobe python3 && node -v && ffmpeg -version | head -1`

已验证样片：`example/vertical-demo.mp4`（1080×1920、30fps、5.0s、H.264 yuv420p + AAC，
中文标题 drawtext + SRT 字幕烧录），生成脚本 `example/make_example.sh`，
参数记录 `example/ffprobe.txt`，封面 `example/cover.jpg`。

## 流水线（固定五段，每段留中间产物）

目录约定：`~/workspace/video/<项目名>/{script,voice,captions,assets,out}/`

### 1. 脚本

- 先定平台规格再写文案：竖屏 1080×1920（抖音/快手/小红书/Shorts/Reels）、
  横屏 1920×1080、方屏 1080×1080；帧率 30fps 足够口播/图文类。
- 脚本按「镜头/段落」切分，每段一句话左右，存 `script/script.md` 并编号；
  段落数 = 后续配音文件数 = 字幕条数，三者一一对应，避免事后对齐。
- 钩子放前 3 秒；总时长先估算（中文口播约 4–5 字/秒），超长先删文案不要加速硬塞。

### 2. 配音

- 用 spoken-audio 技能的 `/opt/hatch/bin/tts` 合成（支持中文等 25 种语言），
  一段一个音频文件（`voice/01.mp3`…），这样每段时长可测、字幕可精确排布。
- 测时长：`ffprobe -v error -show_entries format=duration -of csv=p=0 voice/01.mp3`
- 背景音乐单独一条轨，混音时压到人声下（`volume=0.15` 起步）并做淡入淡出；
  响度统一可用 `loudnorm` 滤镜，但批量时先抽测一条再全跑。

### 3. 字幕

两条路线，按素材来源选：

- **自己写的脚本 + TTS 配音**：不需要识别。按每段音频时长直接生成 SRT/ASS，
  时间轴天然准确。优先走这条，零模型依赖。
- **已有录音/真人视频**：需要语音识别 + 对齐，用 WhisperX（词级时间戳）或
  现有 transcribe-recordings（句级）。见下节。
- 字幕规范：竖屏每行 ≤ 14 个汉字、最多 2 行；底部留安全边距（避开平台 UI，
  MarginV 建议 ≥ 90/1920 高）；白字黑描边；逐字高亮（卡拉 OK 式）需要词级时间戳，
  只有 WhisperX 路线或逐段 TTS 拼接能做准。

### 4. 合成（二选一，先想清楚再动手）

| | FFmpeg 直出 | Remotion 模板 |
|---|---|---|
| 适合 | 静态图/已有素材 + 字幕 + 配音；裁剪拼接压缩 | 数据驱动版式、动画图表、批量换内容、多画幅同源 |
| 成本 | 本机已有，零安装，秒级 | 需 npm 安装（含 Chromium 下载），渲染慢于 FFmpeg |
| 上限 | 复杂动效写滤镜图很痛苦 | React/CSS 能表达的都能做，逐帧确定性 |

经验法则：单条或少量、版式简单 → FFmpeg；同模板 ≥ 10 条或要动画数据可视化 → Remotion。

### 5. 导出与质检（不可跳过）

```sh
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate,pix_fmt \
  -show_entries format=duration,size -of default=noprint_wrappers=1 out/final.mp4
ffmpeg -y -ss 1 -i out/final.mp4 -frames:v 1 out/check-1s.jpg   # 抽帧目检字幕/标题
```

- 交付规格：H.264（libx264）+ AAC、yuv420p、`-movflags +faststart`（边下边播）。
- 抽查至少 3 帧（开头/中段/结尾）看字幕是否溢出、错位、被平台 UI 遮挡区覆盖。
- 音画同步抽查：字幕出现时刻与人声是否对齐；批量产物随机抽 10% 目检。

## Remotion（设计思想与启用条件）

核心心智模型：**视频是帧号的纯函数**。React 组件对每一帧求值一次，
所有动画由 `useCurrentFrame()` + `interpolate()`/`spring()` 驱动；
CSS `transition`/`animation`、定时器在逐帧渲染下不成立，禁用。

- `<Composition>` 注册一条可渲染视频：组件 + id + width/height/fps/durationInFrames + defaultProps；
  时长用帧数（`Math.round(秒 * fps)`），代码里写 `n * fps` 不要散落裸帧数。
- `<Sequence from durationInFrames>` 切分镜头，内部帧号从 0 重新计；场景各放一个文件。
- `interpolate` 默认外推，透明度/音量等有界量必须加
  `{extrapolateLeft:'clamp', extrapolateRight:'clamp'}`。
- 数据驱动：`inputProps`（CLI `--props` 或渲染 API）换文案/图片/数据，
  同一模板批量出片；`calculateMetadata` 可按配音实际时长动态定总帧数。
- 字幕：`@remotion/captions` 的 Caption 数组（词级时间戳，ms→帧换算）做逐字高亮。
- 渲染：本地 `npx remotion render <id> out.mp4`；服务端用 `@remotion/renderer`
  的 `bundle()` + `selectComposition()` + `renderMedia()`；大规模用 Lambda/Cloud Run 分片。
  Studio（`npm run dev`）用于预览调参。
- 所有 `remotion` 与 `@remotion/*` 包必须**精确同版本**（不用 `^`/`~`），混版本直接报错。
- 官方 Agent Skills（14 个，`/remotion-best-practices` 为路由器，含 create/markup/
  studio/render/captions/maps 等）是给编码 agent 的规则文件；本技能只吸收其思想，
  不整包安装。确需启用时官方命令：新项目 `npx create-video@latest --skills`，
  已有项目 `npx remotion skills add`。

### 许可与成本（2026-12-28 查官方文档）

- 个人、≤3 人团队、非营利、评估期：**免费**，含商业用途与自动化，无渲染量限制。
  用户单人做 AI 变现完全落在免费档。
- ≥4 人营利组织才需 Company License：Creators $25/月/席位（人工做视频），
  Automators $0.01/次渲染、$100/月起（自动化/SaaS）；Enterprise $500/月起。
- 免费不含托管：本地渲染只花本机算力；上 Lambda 等云渲染另付云厂商费用。
- 来源：https://www.remotion.dev/docs/license/pricing 、
  https://www.remotion.dev/docs/license/faq 、
  https://www.remotion.dev/docs/agents/skills 、
  https://github.com/remotion-dev/skills

### 启用前检查（默认不安装，满足才装）

1. 确有批量模板需求（见上表），且用户同意安装；
2. `npx create-video@latest --yes --blank <项目>` 会拉取 React + Remotion + Chromium，
   体积数百 MB 级；国内网络下 npm/Chromium 下载速度需先实测，必要时配镜像源；
3. 装完先渲染一条 5 秒样片并 ffprobe 验证，再进生产流水线。

## FFmpeg 常用操作（本机 9.1 已验证语法方向，样片脚本为据）

竖屏裁剪（横屏素材居中裁 9:16）：

```sh
ffmpeg -i in.mp4 -vf "scale=-2:1920,crop=1080:1920" -c:a copy out.mp4
```

竖屏填充（不裁画面，模糊背景垫边，适合口播/录屏）：

```sh
ffmpeg -i in.mp4 -filter_complex \
 "[0:v]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=20[bg];\
  [0:v]scale=1080:-2[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2" -c:a copy out.mp4
```

字幕烧录（SRT，样式经 force_style；注意 FontSize 是 ASS 脚本坐标单位，
1080×1920 下 13 左右为常规短视频字号，20 会过大换行——样片实测）：

```sh
ffmpeg -i in.mp4 -vf "subtitles=captions.srt:force_style='FontName=Noto Sans CJK SC,FontSize=13,Bold=1,PrimaryColour=&HFFFFFF,OutlineColour=&H000000,Outline=2,Alignment=2,MarginV=90'" \
  -c:v libx264 -crf 20 -pix_fmt yuv420p -c:a copy out.mp4
```

标题文字（drawtext 必须显式给中文字体文件）：

```sh
ffmpeg -i in.mp4 -vf "drawtext=fontfile=/usr/share/fonts/opentype/noto/NotoSansCJK-Bold.ttc:text='标题':fontsize=96:fontcolor=white:borderw=3:bordercolor=black:x=(w-text_w)/2:y=420" -c:a copy out.mp4
```

拼接（同编码参数用 concat demuxer 无损快拼；参数不一致先统一转码再拼）：

```sh
printf "file 'a.mp4'\nfile 'b.mp4'\n" > list.txt
ffmpeg -f concat -safe 0 -i list.txt -c copy out.mp4
```

压缩（CRF 越小越清晰越大；18 高质量 / 23 默认 / 28 省流，preset 越慢同画质越小）：

```sh
ffmpeg -i in.mp4 -c:v libx264 -crf 23 -preset medium -pix_fmt yuv420p \
  -c:a aac -b:a 128k -movflags +faststart out.mp4
```

封面提取 / 抽帧质检：

```sh
ffmpeg -y -ss 2.5 -i in.mp4 -frames:v 1 -q:v 3 cover.jpg
```

配音替换与背景音乐混音：

```sh
ffmpeg -i video.mp4 -i voice.mp3 -i bgm.mp3 -filter_complex \
 "[2:a]volume=0.15,afade=t=in:d=1[bg];[1:a][bg]amix=inputs=2:duration=first[a]" \
 -map 0:v -map "[a]" -c:v copy -c:a aac -shortest out.mp4
```

静态图 + 配音成片（图文口播最简形态）：

```sh
ffmpeg -loop 1 -i bg.jpg -i voice.mp3 -vf "scale=1080:1920,subtitles=captions.srt" \
  -c:v libx264 -tune stillimage -pix_fmt yuv420p -c:a aac -shortest out.mp4
```

注意：路径含空格/中文时 subtitles 滤镜要转义或先 cd 到文件目录用相对名；
滤镜图里 `:` `,` `'` 都是特殊字符，复杂文本优先写进 SRT/ASS 文件而不是命令行。

## WhisperX 字幕流程

WhisperX = faster-whisper 转写 + wav2vec2 强制对齐，给出**词级时间戳**，
可选 pyannote 说话人分离；官方称 large-v2 批推理约 70× 实时（GPU 条件）。
来源：https://github.com/m-bain/whisperX

标准流程（装好之后）：

```sh
pip install whisperx                     # 或 uvx whisperx
whisperx voice.wav --model large-v2 --language zh --output_format srt
whisperx voice.wav --model large-v2 --highlight_words True   # SRT 内可视化词级对齐，先验对齐质量
whisperx voice.wav --device cpu --compute_type int8         # 无 GPU 的 CPU 路线（慢，选 small/medium）
whisperx interview.wav --diarize --hf_token <token>         # 说话人分离，需 HF token 并同意模型协议
```

产物用法：SRT 直接烧录；JSON 里的词级时间戳喂 Remotion `@remotion/captions`
做逐字高亮，或转 ASS 的 `\k` 卡拉 OK 标签。

### 本机现状与替代（重要）

- 本机**未装** whisperx/torch/faster-whisper，也没有本地 Whisper 模型目录；
  不要假装能跑。安装意味着拉取 torch 等大体积依赖（GB 级）+ 模型权重，
  启用前需用户同意并评估下载渠道（国内网络）与 CPU 推理速度。
- 替代路线（按优先级）：
  1. 脚本自带时间轴（TTS 分段配音 → 按时长生成 SRT），覆盖大多数自制口播，零依赖；
  2. 现有 transcribe-recordings 技能：本地 faster-whisper 分块转写，
     但同样需要先备好模型目录与 Python 环境，产出句级文本而非词级时间戳；
  3. 确需词级高亮/说话人分离时再装 WhisperX，或用云端转写 API（注意费用与隐私）。

## 与现有技能的分工

| 技能 | 管什么 | 与本技能的接口 |
|---|---|---|
| spoken-audio | TTS 配音、语音消息 | 本技能第 2 段调用它产出分段配音 |
| transcribe-recordings | 录音→文本稿（句级） | 无 WhisperX 时的字幕文本来源，时间轴需再加工 |
| generate_podcast | 播客节目制作 | 音频节目归它；要给播客做视频版（audiogram）归本技能 |
| media（图片/视频生成工具） | AI 生成画面素材 | 生成的图/片段作为 `assets/` 输入本流水线 |
| social-publishing 等 | 发布到平台 | 本技能只产出成片文件，不负责发布 |

## 变现向用法提示

- 可打包的服务形态：商家口播短视频批量生产（脚本+配音+字幕+封面）、
  文章/公众号转视频、产品图轮播视频、直播切片加字幕裁竖屏。
- 报价前先用一条样片验证全链耗时；FFmpeg 路线边际成本近零，
  瓶颈在脚本质量与素材版权（音乐/图片/字体商用授权要逐项确认）。
- 平台规则与 AI 生成内容标识要求随平台变化，发布前查当期规则，不在本技能内写死。

## 限制

- Remotion 与 WhisperX 本机均未安装、未实测渲染/转写；相关结论来自官方文档，
  启用时必须先跑最小样片验证（下载速度、渲染耗时、中文对齐质量）。
- FFmpeg 路线已实测：竖屏合成、中文标题、SRT 烧录、封面提取、ffprobe 质检
  （见 `example/`）。复杂动效、逐字高亮不在 FFmpeg 舒适区。
- 字幕识别准确率受口音/噪声影响，商用交付前人工校对专有名词与数字。
