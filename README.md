# 【PICO Space Program 参赛作品】大A下周关灯吗 (Is A-Share Lights-Out Next Week? — PICO OS 6 Spatial Edition)

> **“AI 也不能确定下周涨或跌，但可以帮你建立交易规则。”**
>
> **应用包名**：`com.aenua.lightsout.xr` · **版本**：`V1.0.1` · **技术栈**：PICO OS 6 Native Spatial SDK (`6.3.4`, Kotlin + SpatialUI Compose + Embedded Chaquopy Python `3.12`)

**《大A下周关灯吗》** 是一款专为 **PICO OS 6** 原生构建的混合现实（MR）空间金融看盘与多智能体反事实策略推演工作台。它将传统受限于物理显示器的多屏交易台升级为 **Shared Space（共享空间多联屏看盘）** 与 **Full Space（全空间 90Hz 3D 曲面趋势星座 + 免捏合隔空手势推演）** 双模态协同的三维投研座舱，并在 APK 内部自包含内嵌了 **45 源金融数据采集引擎** 与 **`StressTest-Bayesian-V3` 五阶段波普尔证伪 + 贝叶斯三态赔率树终裁引擎**。

- **AI Agent 架构与真机合成器实证规范**：详见根目录 [SKILL.md](SKILL.md) 及 [skills/](skills/) 目录下的 **7 篇 PICO OS 6 空间渲染、输入路由与 90Hz 性能优化专项 Skill**。

---

## 一、开箱即用评审指引（Zero-Setup Out-of-the-Box Experience）

为方便评委与用户在头显或模拟器上直接完整体验，应用内置了真实预置数据种子（`app/src/main/python/src/data/server_predictions_seed.json`），**无需预先配置任何大模型 API Key 即可开箱体验全部核心空间交互**：

1. **启动即看盘（Shared Space `自选` 模式）**：
   - 默认加载 **39 只代表性 A 股自选股**，自动并发拉取实时行情、分时（1日/5日）及日/周/月 K 线与公告电报；
   - 点击主看板右上角 **`+`** 可增开多块空间看板（支持 `1 ↔ 2 ↔ 5` 块看板切线内弧环绕分合，以及单看板内多股纵向同屏叠加与时间轴联动缩放）；
   - 左侧自选栏右上角 `⋯` 支持一键清空自选并自由搜索添加沪深京/科创/创业板标的。
2. **一键切入全空间推演（Full Space `推演` 模式）**：
   - 点击顶部悬浮导航胶囊的 **`推演`**，空间平滑降下 `82%` VST 沉浸暗场穹顶，39 只自选股沿视野展开为 **3D 曲面悬浮周走势卡片阵列**（并发展示每只股票真实近 5 日趋势曲线与周涨跌幅，支持在 `⚙ 设置 → 更多 → 推演样式` 中切换 `L1 经典全景 / L2 极简大字 / L3 双排灵动` 三种空间卡片布局）；
   - 内置 **13 份 `2026-W52` 完整五阶段 V3 深度推演卷宗**（含完整分步运行日志）：点选任意带推演结果的股票卡片，近景即刻浮现 3D 推演扑克卡（展示预估区间、压力位/支撑位、数学期望 `E[R]` 与盈亏赔率比）；
   - **手势与手柄双模交互**：在胸前舒适区自然舒展手掌**左右悬空轻拂（Open-Hand Air Flick）**即可丝滑切换卡片，将**食指探入中心卡上方 3D 线框触发盒轻轻下压**（或使用手柄射线点击）即可展开桌面级无框极简杂志版式研报，逐级查阅 **`采集 · 立论 · 压测 · 终裁 · 结论`** 全链路推理与一手证据溯源。
3. **实时发起新推演（BYOK 多模型支持）**：
   - 点击顶栏右侧 **`⚙`** 打开空间设置，填入任意兼容 API Key（支持 `Gemini`、`OpenAI`、`Anthropic Claude`、`DeepSeek`、`Qwen`、`Kimi`、`GLM`、`Doubao` 等主流前沿模型，亦支持内测云端额度），在近景首张 **`＋`** 卡触发即可实时并发采集 45 源数据并运行完整五阶段推演、周中快检与周末 Brier 校准复盘。

---

## 二、核心创新与源码举证映射表（Architecture & Code Evidence Map）

| 评审维度 | 核心工程实现与量化特性 | 仓库内可核验源码路径 |
| :--- | :--- | :--- |
| **1. PICO OS 6 原生多窗口空间编排（Shared Space）** | • 纯正 `com.pico.spatial.ui.*` 与 `PicoTheme` 构建（**0 `androidx.compose.material*` 依赖**）<br>• 左自选窗 + 中主看板 + 右资讯窗三联屏协同，支持 `1 ↔ 2 ↔ 5` 看板 **0 `PXR-HWUI: Resize`、0% VST 深度擦穿** 切线内弧（`R ≈ 1820.dp`）丝滑分合<br>• 离屏替身乒乓纵向扩容机制与 `CompositingStrategy.Offscreen` `VkImage` 纹理缓存，多股同屏稳定 **90 FPS** | • `app/src/main/java/com/aenua/lightsout/xr/Main.kt`<br>• `app/src/main/java/com/aenua/lightsout/xr/ui/windows/CenterMarketScreen.kt`<br>• `app/src/main/java/com/aenua/lightsout/xr/ui/windows/LeftWatchlistScreen.kt`<br>• `app/src/main/java/com/aenua/lightsout/xr/ui/windows/RightNewsScreen.kt`<br>• `app/src/main/java/com/aenua/lightsout/xr/ui/charts/StockSpatialCharts.kt` |
| **2. Full Space 90Hz ECS 曲面星座与暗场沉浸舞台** | • 90Hz `SceneEvents.Update` 物理主循环 + `HmdProvider` 6DoF 位姿解算，将 3D 舞台 0.0mm 误差锚定至主看板空间平面（`CockpitSpatialAnchorBridge.kt`）<br>• `SortAsUIElementComponent(distanceBias = -10f)` 实现仅压暗现实背景 `82%` 而保持前景空间 UI 锐利高亮的沉浸穹顶<br>• 最高支持 **99 张** 3D 曲面环绕自选股空间卡片与 `L1 / L2 / L3` 布局实时切换 | • `app/src/main/java/com/aenua/lightsout/xr/ui/stage/FullSpaceDebateStageScreen.kt`<br>• `app/src/main/java/com/aenua/lightsout/xr/anchor/CockpitSpatialAnchorBridge.kt`<br>• `app/src/main/java/com/aenua/lightsout/xr/ui/stage/SpatialDebateCarouselScreen.kt` |
| **3. 免捏合手部追踪人体工学交互（6DoF Hand Tracking）** | • 针对长时间投研阅读疲劳痛点，基于 `HandProvider` 26 关节 6DoF 数据自研**开掌悬空轻拂（Open-Hand Air Flick）脉冲离合器状态机**，彻底消除传统 1:1 跟随在回手复位时的反向带回误触<br>• 自研中心焦点卡 **3D 线框包围盒 + 食指指尖光点 + 毫米级下压行程触发器**，并配备防射线拦截与瞬发下压关闭胶囊 | • `app/src/main/java/com/aenua/lightsout/xr/ui/stage/OpenHandAirFlickGesture.kt`<br>• `app/src/main/java/com/aenua/lightsout/xr/ui/stage/NearGroundDebatePanels.kt` |
| **4. 嵌入式 45 源金融底座与 `StressTest-Bayesian-V3` 多智能体引擎** | • 通过 **Chaquopy (`Python 3.12`)** 将完整异步金融与多智能体推理内核封入 APK，零外部业务服务器依赖<br>• **去戏剧化波普尔证伪拓扑**：废除强行五五开站队的多空吵架，升级为 `1 采集`（45 源无损底稿 + Python `<1ms` 历史滚动窗口贝叶斯基准率锚）→ `2 全景立论`（4 根带可证伪前提的承重支柱，物理隔离个人持仓）→ `3 压力测试`（无上限深度推理 + 按需联网反证 `[V1..Vk]` 逐项核验存活率）→ `4 三态终裁`（连续无断层三态情景树精算 `E[R]` 与赔率比）→ `5 结论与 T+1 纪律映射`<br>• 配套 **周中支柱健康度快检** 与 **周末多分类 Brier 校准分实证复盘**，以无框极简杂志版式空间研报呈现 | • `app/src/main/python/src/xr_bridge.py`<br>• `app/src/main/python/src/data/market_intel.py`<br>• `app/src/main/python/src/debate/engine.py`<br>• `app/src/main/python/src/debate/verifiers.py`<br>• `app/src/main/python/src/tracking/midweek.py`<br>• `app/src/main/python/src/tracking/review.py`<br>• `app/src/main/java/com/aenua/lightsout/xr/ui/stage/OnlinePredictionReportPanel.kt` |
| **5. Agentic Workflow 与真机实证 Skill 工程体系** | • 全流程采用 AI Agentic Workflow（结合 `pico-cli`、`pico-dev-knowledge` 知识图谱 MCP、真机 `PXR-HWUI / SPR-Page / PxrMetric` 合成器取证与自动化构建发布校验）开发<br>• 将空间多窗零闪烁分合、离屏替身纵向扩容、90FPS GPU 缓存等底层经验提炼为 **7 篇可复用的 PICO OS 6 专项 `SKILL.md`** | • [SKILL.md](SKILL.md)<br>• [skills/pico-os6-rendering-pipeline/SKILL.md](skills/pico-os6-rendering-pipeline/SKILL.md)<br>• [skills/pico-multi-board-split-merge/SKILL.md](skills/pico-multi-board-split-merge/SKILL.md)<br>• [skills/pico-stunt-double-vertical-resize/SKILL.md](skills/pico-stunt-double-vertical-resize/SKILL.md)<br>• [skills/pico-compose-90fps-gpu-caching/SKILL.md](skills/pico-compose-90fps-gpu-caching/SKILL.md)<br>• [skills/pico-compositor-forensics-playbook/SKILL.md](skills/pico-compositor-forensics-playbook/SKILL.md)<br>• [skills/pico-spatial-input-routing/SKILL.md](skills/pico-spatial-input-routing/SKILL.md)<br>• [skills/pico-fullspace-many-panels-performance/SKILL.md](skills/pico-fullspace-many-panels-performance/SKILL.md) |

---

## 三、工程目录结构（Repository Layout）

```text
is-ashare-lights-out-nextweek-xr/
├── app/
│   ├── build.gradle.kts                 # Spatial SDK 6.3.4 + Chaquopy 17.2.0 (零宿主 Python 依赖配置)
│   └── src/main/
│       ├── AndroidManifest.xml          # PICO OS 6 Spatial 应用声明 (handtracking / enable_vst / controller)
│       ├── java/com/aenua/lightsout/xr/
│       │   ├── Main.kt                  # SpatialApp 入口：声明 Shared Space 三窗口与 Full Space 推演 Stage
│       │   ├── anchor/                  # 主看板 3D 位姿桥接与空间坐标解算
│       │   ├── bridge/                  # Kotlin <-> Chaquopy Python 异步 JSON RPC 桥接层
│       │   ├── model/                   # 行情、持仓、推演状态与空间卡片不可变数据模型
│       │   ├── state/                   # 全局 StateFlow 状态机 (WorkbenchStore.kt)
│       │   ├── theme/                   # Apple Stocks 炭黑暗色调色板与 A 股红涨绿跌语义 (AppColors.kt)
│       │   └── ui/
│       │       ├── charts/              # 自研高帧率分时 / K 线 / 筹码分布 / 推演走廊 Canvas 图表
│       │       ├── components/          # SpatialUI 胶囊顶栏、毛玻璃控件与暗色输入组件
│       │       ├── stage/               # Full Space 90Hz 曲面卡片场、隔空挥拂手势与无框极简研报面板
│       │       ├── widgets/             # 45 源空间小组件模板
│       │       └── windows/             # 左自选、中多联屏看板、右公告电报三大空间窗口
│       └── python/
│           ├── src/                     # 内嵌 Python 金融采集、StressTest-Bayesian-V3 引擎、快检与复盘内核
│           └── (httpx, anyio, h11...)   # 离线内嵌纯 Python 网络与 TLS 依赖包（保障云端零外部 Python 环境编译）
├── gradle/                              # Gradle 8.13 Wrapper 与 Version Catalog (libs.versions.toml)
├── skills/                              # 7 篇经 PICO OS 6 真机验证的空间渲染、输入路由与性能优化 Skill
├── SKILL.md                             # AI Agent 架构导航与工程硬约束总纲
└── vibelab.yaml                         # PICO Vibe Lab 发布清单配置
```

---

## 四、本地构建与真机 / 模拟器运行（Build & Run）

### 1. 环境要求
- **JDK**：JDK 17（编译目标 `JavaVersion.VERSION_11` / `jvmTarget = "11"`）
- **Android SDK**：`compileSdk = 35` / `targetSdk = 35`
- **Gradle**：内置 Gradle Wrapper `8.13`（Android Gradle Plugin `8.13.2`，PICO Spatial SDK BOM `6.3.4`）
- **宿主 Python 依赖**：**无需安装宿主 Python**（Chaquopy 交叉编译轮子与纯 Python 依赖均已自包含）

### 2. 编译无签名 Release 包（Vibe Lab 云端打包同款命令）
```bash
# macOS / Linux
./gradlew assembleRelease

# Windows PowerShell
.\gradlew.bat assembleRelease
```
产物路径：`app/build/outputs/apk/release/app-release-unsigned.apk`（由 Vibe Lab 平台统一进行云端分发签名）。

### 3. 编译并安装至 PICO OS 6 真机或模拟器
```bash
# 构建真机 arm64-v8a 调试包（若需同时运行于 PC 模拟器可加 -PtargetAbi=all）
./gradlew assembleDebug

# 通过 pico-cli 安装并启动
pico-cli app install app/build/outputs/apk/debug/app-debug.apk --replace --grant-permissions
pico-cli app launch com.aenua.lightsout.xr
```

---

## 五、免责声明（Disclaimer）

本应用提供的所有行情数据汇总、历史统计基准率、多智能体立论压测、概率分布及价格区间推演仅供个人投研学习、逻辑压力测试与纪律复盘参考，**不构成任何证券投资建议或收益承诺**。股市有风险，投资需谨慎。
