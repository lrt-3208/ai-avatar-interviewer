# 3D 卡通数字人项目面试官（AI Avatar Showcase）项目规划文档

> 规划日期：2026-12-30  
> 定位：基于 `ai-service-platform`（模型网关 + 混合检索知识库）打造的 **3D 卡通数字人语音交互展示项目**，作为 GitHub 重点作品展示个人全栈与 AI 工程能力。  
> 形态：访客打开网页即可与你的 3D 卡通分身语音对话（模拟“被面试者”介绍你的项目架构、技术选型与亮点），回答时实时呈现思考状态、肢体手势、口型同步，以及右侧同步亮出的 RAG 知识库召回证据。

---

## 一、项目目标与边界

### 1. 核心目标
- **直观可玩**：公网打开即用，支持**语音提问**与**快捷面试题一键点击**，低延迟流式语音回答（目标首句开口延迟 `TTFA <= 2.5s`）。
- **生动自然**：卡通 3D 形象具备待机呼吸、倾听点头、思考、讲解手势、实时口型、随机眨眼与随时打断能力。
- **工程透视**：不只是“套壳数字人”，界面同步展示后端 `knowledge-service` 召回的架构片段、Rerank 分数、检索耗时与状态流转，直接呈现后端 RAG 硬实力。
- **反哺主平台**：顺势为 `ai-service-platform` 的 `model-gateway` 补齐音频能力（ASR / TTS 协议适配），验证真实业务流量下的知识库问答质量。

### 2. 仓库与部署边界
- **独立仓库开发**：新建独立仓库（建议命名 `ai-avatar-interviewer`），与 `ai-service-platform` 解耦，避免 3D 资产与前端演播室代码污染主仓。
- **同域挂载访问**：通过 Nginx / Cloudflare Tunnel 将其挂载到现有平台域名子路径（如 `/avatar`）或独立子域名，对外表现为服务平台的互动展示页。
- **安全隔离**：前端不持有任何平台密钥；所有请求统一经过本项目自带的轻量 BFF，由 BFF 持有 `ai-service-platform` 签发的**受限 Service API Key**（仅授权“项目介绍”单一知识库 + 指定对话/语音模型）。

---

## 二、总体技术架构

### 1. 端到端数据流

```text
[访客浏览器 (React 19 + React Three Fiber + VAD + Web Audio)]
  │  1. 麦克风采集 + 本地 Silero VAD 检测说话起止 / 随时打断
  │  2. 发送语音片段 (WebM/WAV) 或文字问题
  ▼
[Avatar BFF (Node.js + Hono + TypeScript, <100MB 内存)]
  │  • IP 速率限制 + 全站每日预算熔断 + 会话上下文管理
  │  • 流水线编排 (通过受限 API Key 调用 ai-service-platform 网关)
  │
  ├──▶ (A) POST /v1/audio/transcriptions  ──▶ [model-gateway] ──▶ 云端 ASR (SenseVoice / Whisper)
  ├──▶ (B) POST /v1/knowledge/retrieve    ──▶ [knowledge-service] ──▶ Qdrant + Lucene BM25 + Rerank
  ├──▶ (C) POST /v1/responses (SSE)       ──▶ [model-gateway] ──▶ LLM 流式生成（含动作/情绪标签）
  │         └─ 按标点实时分句 (。！？；)
  └──▶ (D) POST /v1/audio/speech          ──▶ [model-gateway] ──▶ TTS 逐句合成音频
  │
  │  3. 通过 SSE 向前端持续推送：state / transcript / retrieval / text_delta / action / audio_chunk
  ▼
[浏览器端同步渲染]
  • AudioQueue 顺序播报音频 + AnalyserNode 实时提取音量驱动口型
  • AnimationMixer 平滑切换动作 (idle / listening / thinking / talking)
  • 右侧“大脑透视面板”实时亮出召回命中片段与延迟指标
```

### 2. 技术栈选型

| 层次 | 选型 | 理由与约束 |
| :--- | :--- | :--- |
| **3D 资产管线** | 照片转卡通图 + AI 图生 3D（Tripo3D / Meshy / 混元 3D）+ Mixamo + Blender（含 Blender MCP） | 卡通路线无需写实 52 骨骼；Blender MCP 负责场景、灯光、动画合并与 Draco 压缩 |
| **前端 3D 与 UI** | React 19 + TypeScript + Vite + Tailwind CSS + `@react-three/fiber` + `@react-three/drei` | 与现有前端栈完全一致，状态机与 RAG 面板联动最干净 |
| **端侧语音层** | `@ricky0123/vad-web`（Silero VAD WASM）+ Web Audio API | 端侧静音检测、自动截句、插话打断、音频队列播放与实时音量口型驱动 |
| **轻量 BFF 层** | Node.js 22 + Hono + TypeScript（SSE 流式推送） | 极低内存占用（适配 16GB 家用服务器）、流式分句编排简单、原生支持 TS 类型共享 |
| **底层 AI 底座** | 复用 `ai-service-platform`（`api-gateway` + `model-gateway` + `knowledge-service`） | 零重复建设，直接展示混合检索与模型网关能力 |

### 3. 建议目录结构（新仓库）

```text
ai-avatar-interviewer/
├── apps/
│   ├── web/                       # React 19 + R3F 前端应用
│   │   ├── public/models/         # 压缩后的卡通角色 .glb 与演播室资源
│   │   └── src/
│   │       ├── avatar/            # 3D 场景、动画状态机、口型/眨眼控制器
│   │       ├── audio/             # VAD 录音、打断控制、音频播放队列、AnalyserNode
│   │       ├── chat/              # SSE 客户端、字幕流、快捷面试题气泡
│   │       ├── inspector/         # 右侧“大脑透视面板”（RAG 引用、耗时、状态）
│   │       └── store/             # Zustand 全局交互状态
│   └── bff/                       # Node.js + Hono 编排与安全代理
│       └── src/
│           ├── routes/            # /api/chat/voice, /api/chat/text, /api/health
│           ├── pipeline/          # ASR -> RAG -> LLM 分句 -> TTS 流水线
│           ├── guards/            # IP 限流、日预算熔断、降级开关
│           └── clients/           # ai-service-platform API 封装
├── assets-pipeline/               # Blender MCP 脚本、参考立绘、导出规范
├── docker-compose.yml             # 轻量前端 + BFF 容器编排
└── README.md                      # 中英文项目介绍 + Demo GIF + 架构图
```

---

## 三、3D 卡通数字人资产制作 SOP（核心实操）

### Step 1：个人照片 → 卡通 A-pose 全身立绘
生成图片时务必满足以下约束，否则图生 3D 会出现粘连或比例失真：
- **姿势**：正面朝向镜头、双脚微开、双臂自然斜下张开约 35°（A-pose）、手掌张开不插兜。
- **表情与背景**：自然闭嘴微笑、纯白色背景、无额外道具或复杂阴影、全身完整入画。

**参考提示词模板（配合自己的正面照片图生图）：**
```text
Turn the person in the photo into a stylized 3D cartoon character (Pixar / designer toy aesthetic), keeping recognizable facial features, hairstyle, and glasses if any. Wearing clean modern tech-casual attire (hoodie or minimalist jacket, dark pants, sneakers). Full-body front view standing straight in a symmetrical A-pose with arms slightly away from the body, hands open, mouth closed with a gentle friendly smile, looking directly at the camera. Clean solid white background, soft studio lighting, smooth matte PBR shading, no props, no text, high detail for 3D modeling.
```

### Step 2：AI 图生 3D + 自动绑骨
1. 将立绘导入 **Tripo3D / Meshy / 腾讯混元 3D** 生成 3D 模型（选择 PBR 材质）。
2. 开启平台自带的 **Auto-Rig（自动人形绑骨）**，导出 `.glb`（或 `.fbx`）。

### Step 3：Mixamo 免费动作库套用
将绑好骨的模型上传至 Adobe Mixamo，下载以下 5 个动作（均选 `In Place` 原地，格式 FBX/GLB）：
1. `idle`：自然站立呼吸（Breathing Idle）
2. `greeting`：挥手打招呼（Waving）
3. `listening`：点头倾听（Head Nod Yes / Weight Shift）
4. `thinking`：托腮或抬头思考（Thinking）
5. `talking_explain`：双手比划讲解（Talking）

### Step 4：口型与眨眼（二选一）
- **方案 1（推荐，极简形变）**：在 Blender 里制作 2～3 个基础 Shape Keys：`blink`（双眼闭合）、`mouth_open`（张嘴）、`mouth_smile`（微笑）。前端播放音频时，按 `AnalyserNode` 实时 RMS 音量平滑映射到 `mouth_open` 权重（`0.0 ~ 1.0`），并叠加每 3～6 秒一次的随机 `blink`。
- **方案 2（适合 Q 版/潮玩风）**：面部嘴部做独立平面网格，准备 4 张 PNG 表情贴图（闭嘴、微张、大张、微笑），按音量阈值实时切换材质贴图。

### Step 5：用 Blender MCP 完成规范化与打包
在 Blender 中通过 **Blender MCP** 让 AI 协助完成：
- 统一角色高度为 `1.7m`，脚底中心归零到 `(0, 0, 0)`，正面朝向 `+Z`。
- 合并 5 条 Mixamo 动画轨道并统一命名为：`idle`、`greeting`、`listening`、`thinking`、`talking_explain`。
- 搭建极简 **Linear Tinted Dark** 演播室底座（暗色圆台 + 柔和轮廓光，不把重背景打进角色文件，灯光尽量在 R3F 中实时控制）。
- 减面并启用 **Draco 压缩** 导出最终 `avatar.glb`，目标文件体积 **`3MB ~ 8MB`**。

---

## 四、与 `ai-service-platform` 的集成设计

### 1. 平台侧准备工作（配置即可，零侵入）
1. **新建专属知识库**（如 `kbKey: "portfolio-interview"`）：
   - 导入 `ai-service-platform` 的 `README.md`、`ARCHITECTURE.md`、`DECISIONS.md`、`ROADMAP.md`、核心模块设计文档。
   - 补充一份 `SELF-INTRO.md`（个人简介、技术栈、高频面试题标准回答要点、项目难点与踩坑复盘）。
2. **签发最小权限 API Key**（如 `avatar-showcase-public`）：
   - 仅授权访问 `portfolio-interview` 知识库与指定对话/语音模型，严禁赋予管理权限或其他知识库权限。

### 2. `model-gateway` 音频能力扩展（反哺主平台）
现有 `model-gateway` 已支持 OpenAI Chat / Responses / Embeddings / Rerank，建议顺势补齐两个标准音频协议端点（均走现有 Provider 加密配置、限流、调用日志与 API Key 鉴权）：
- `POST /v1/audio/transcriptions`：转发至云端 ASR（如硅基流动 `FunAudioLLM/SenseVoiceSmall` 或 OpenAI Whisper 兼容接口），返回 `{ "text": "..." }`。
- `POST /v1/audio/speech`：转发至云端 TTS（如硅基流动 `FunAudioLLM/CosyVoice2-0.5B` / Fish Speech 或兼容接口），返回 `audio/mpeg` 流。
> **开发期兜底**：若 Phase 2 前期不想先改 Java 后端，BFF 可先临时直连 Edge-TTS / 硅基流动跑通演示，再平滑切回 `model-gateway` 统一托管。

### 3. 检索与 Prompt 动作协议
- **知识库检索**：BFF 直接调用现有接口 `POST /v1/knowledge/retrieve`：
  ```json
  {
    "query": "这个 AI 服务平台的混合检索是怎么保证数据一致性的？",
    "kbKeys": ["portfolio-interview"],
    "topK": 5,
    "scoreThreshold": 0.25,
    "rerank": true,
    "includeTrace": true
  }
  ```
- **动作与情绪控制协议**：在 System Prompt 中约定模型以第一人称“项目作者”口吻简洁回答（每次控制在 80～200 字，口语化适合朗读），并在首行输出一次控制标签：
  ```text
  [mood:confident][action:talking_explain]
  我们在 knowledge-service 里采用了 Qdrant 向量检索和 Lucene 中文 BM25 双路召回……
  ```
  BFF 在流式解析时剥离 `[mood:...][action:...]` 标签，作为 `action` 事件下发给前端驱动 3D 动作，不送给 TTS 朗读。

### 4. BFF → 前端 SSE 事件协议
单次对话请求（`POST /api/chat/voice` 或 `/api/chat/text`）统一返回 SSE 事件流：
- `event: state` — `{ "phase": "TRANSCRIBING" | "RETRIEVING" | "THINKING" | "SPEAKING" | "IDLE" }`
- `event: transcript` — `{ "text": "用户说出的问题" }`
- `event: retrieval` — `{ "hits": [...], "trace": { "totalMs": 420, "rerankCount": 5 } }`（用于右侧大脑透视面板）
- `event: action` — `{ "mood": "confident", "action": "talking_explain" }`
- `event: text_delta` — `{ "delta": "流式字幕文本" }`
- `event: audio_chunk` — `{ "seq": 1, "text": "本句文本", "audioBase64": "...", "mimeType": "audio/mpeg" }`
- `event: done` — `{ "totalMs": 3200, "ttfaMs": 1850 }`

---

## 五、分阶段开发路线（可执行 Checklist）

### Phase 0：今晚启动与准备（2～3 小时）
- [ ] 在 `ai-service-platform` 创建 `portfolio-interview` 知识库，导入项目核心文档与 `SELF-INTRO.md`，在召回测试页验证 5 个典型面试问题。
- [ ] 创建受限 API Key（仅绑定 `portfolio-interview` 与对话模型）。
- [ ] 用自己照片生成 2～3 版 A-pose 卡通全身立绘，选定最满意的一版，用 Tripo3D / Meshy 生成初版 `.glb`。
- [ ] 初始化独立仓库 `ai-avatar-interviewer`（Vite + React 19 + TS 前端 & Hono BFF 骨架）。

### Phase 1：3D 演播室与动作状态机（Day 2～5）
- [ ] 完成 Mixamo 5 个动作套用，借助 Blender MCP 合并动画轨道、做基础口型/眨眼、Draco 压缩至 `< 8MB`。
- [ ] 在 React Three Fiber 中搭建 Linear Tinted Dark 风格演播室（柔光、暗色网格底座、OrbitControls 限制角度）。
- [ ] 实现前端动画状态机（`IDLE` / `LISTENING` / `THINKING` / `SPEAKING`）与 `crossFadeTo` 平滑过渡。
- [ ] 接入随机眨眼、轻微镜头跟随，并用本地测试 MP3 调通 Web Audio `AnalyserNode` 实时口型驱动。
- **阶段验收**：点击页面上的调试按钮，数字人能丝滑切换 5 种动作，播放测试语音时嘴型随音量自然开合。

### Phase 2：语音与 RAG 流式闭环（Day 6～12）
- [ ] BFF 接入 `POST /v1/knowledge/retrieve` 与 `model-gateway` 流式对话，跑通**文字提问 → RAG → 流式字幕 + 逐句 TTS 音频队列播放**。
- [ ] 接入浏览器端 `@ricky0123/vad-web` 与云端 ASR（同步规划或落地 `model-gateway` 的 `/v1/audio/transcriptions` 与 `/v1/audio/speech`）。
- [ ] 优化分句策略（首句按逗号/句号尽快切出，后续按句号/问号/感叹号切分），将首句开口延迟（TTFA）压到 `<= 2.5s`。
- **阶段验收**：对着麦克风问“介绍一下你的 AI 服务平台”，数字人进入思考动作并在 2.5 秒内开口边比划边回答。

### Phase 3：面试官交互与工程可视化（Day 13～17）
- [ ] 实现**语音打断**：数字人说话期间，若 VAD 检测到用户开口或用户点击“打断”，立即中止当前 `AbortController`、清空音频队列、切回 `LISTENING`。
- [ ] 实现 Prompt 情绪/手势标签解析与动作映射。
- [ ] 开发右侧可折叠**“大脑透视面板”**：实时显示检索链路耗时、命中文档标题、切片内容与 Rerank 分数。
- [ ] 增加顶部/底部 4～6 个**高频面试题快捷气泡**（如“系统整体架构是什么”“混合检索怎么防脏读”“16GB 服务器怎么控内存”），方便无麦克风访客一键体验。

### Phase 4：公网安全发布与 GitHub 包装（Day 18～21）
- [ ] BFF 增加安全护栏：单 IP 每日语音限额（如 15 轮，超额降级纯文本）、单句最大时长限制（20s）、全站每日费用/调用次数硬上限熔断。
- [ ] 编写 `docker-compose.yml`，部署至家用服务器并挂载至域名 `/avatar`（或独立子域名），验证公网首屏加载速度与 HTTPS 麦克风权限。
- [ ] 录制 60 秒带声音的高清 Demo 视频 + 动图，完成中英文 README（架构图、核心亮点、本地一键启动说明、与 `ai-service-platform` 的双向链接）。

---

## 六、关键风险、性能指标与成本基线

| 维度 | 目标基线 | 风险与兜底方案 |
| :--- | :--- | :--- |
| **首屏 3D 加载** | `avatar.glb <= 8MB`，加载进度条 `< 3s` | 启用 Draco 压缩 + 贴图降采样至 1024px + CDN/浏览器强缓存 |
| **首句开口延迟 (TTFA)** | `<= 2.5s`（文字提问 `<= 1.8s`） | 流式首句提前切分；检索阶段先触发 `THINKING` 动作与轻微过渡音效缓解等待感 |
| **麦克风兼容性** | 公网 HTTPS 下 Chrome / Edge / Safari 可用 | 浏览器拒权或无麦时，无缝降级为文字输入框 + 快捷面试题气泡 |
| **公网费用防刷** | 自然流量月支出 `10 ~ 50 元` | 单 IP 每日语音配额 + 全站每日硬上限熔断 + 开发期先用 Edge-TTS 零成本联调 |
| **口型自然度** | 卡通风格自然无违和 | 音量平滑滤波（防嘴部高频抖动）+ 头部微动 + 手势动画分散视觉焦点 |
