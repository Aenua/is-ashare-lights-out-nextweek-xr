# 【PICO Space Program 参赛作品】大A下周关灯吗 (Is A-Share Lights-Out Next Week? — PICO OS 6 Spatial Edition)

> **“AI 也不能确定下周涨或跌，但可以帮你建立交易规则。”**
>
> **应用包名**：`com.aenua.lightsout.xr` · **版本**：`V1.0.1` · **技术栈**：PICO OS 6 Native Spatial SDK (`6.3.4`, Kotlin + SpatialUI Compose + Embedded Chaquopy Python `3.12`)

![大A下周关灯吗](docs/images/poster.jpg)

**《大A下周关灯吗》** 是一款为 **PICO OS 6** 原生构建的混合现实（MR）空间金融看盘与多智能体策略推演工作台。它把受限于物理显示器的多屏交易台搬进空间：**Shared Space（共享空间多联屏看盘）** 与 **Full Space（全空间 3D 曲面周趋势卡片 + 免捏合隔空手势推演）** 双模态协同，并在 APK 内部自包含运行 **45 个金融数据源组件** 与 **`StressTest-Bayesian-V3` 五阶段证伪压测 + 贝叶斯三态情景终裁引擎**。

- **AI Agent 架构与真机实证规范**：根目录 [SKILL.md](SKILL.md) 为总纲，[skills/](skills/) 下有 **9 篇 PICO OS 6 空间渲染、输入路由、性能、内嵌 Python 网络与发布专项 Skill**。
- **版本变更**：见 [CHANGELOG.md](CHANGELOG.md)。

---

## 一、界面一览

| Shared Space 三联屏投研座舱 | 多看板切线内弧同屏 |
| :---: | :---: |
| ![左自选 + 中主看板 + 右资讯三联屏](docs/images/shared-space-cockpit.jpg) | ![三块行情看板沿内弧排布](docs/images/multi-board-office.jpg) |
| **单看板多股纵向同屏** | **品牌海报** |
| ![单看板内多只股票纵向叠加](docs/images/multi-stock-night.jpg) | ![大A下周关灯吗](docs/images/poster.jpg) |

> 说明：以上为提交至 PICO Vibe Lab 的宣传详情图，应用界面为真机截图，现实背景为场景合成。

---

## 二、3 分钟体验路径（无需任何 API Key）

应用内置真实预置数据种子（[`server_predictions_seed.json`](app/src/main/python/src/data/server_predictions_seed.json)），开箱即可体验全部核心空间交互。建议按下表顺序操作：

| 步骤 | 操作 | 预期看到 |
| :---: | :--- | :--- |
| 1 | 启动应用 | 左「自选」、中「行情看板」、右「公告 / 电报」三窗沿弧面展开，默认 **39 只 A 股自选**，行情实时拉取 |
| 2 | 点左侧任意股票；在中间看板切换「分时1 / 分时5 / 日线 / 周线 / 月线」 | 分时与 K 线、均线、量能联动，右侧资讯切换为该股公告 |
| 3 | 点任意看板右上角 **`＋`** | 在该看板右侧新增一块看板，最多 **5 块**沿切线内弧环绕；每块看板可独立加股、纵向多股同屏 |
| 4 | 点顶部悬浮胶囊的 **`推演`** | 进入 Full Space：现实背景压暗 `82%`，39 只自选沿视野展开为 **3D 曲面周走势卡片**（入场波浪动画），行情刷新时卡片按涨跌轻闪红 / 绿 |
| 5 | 点一只带推演结果的股票（内置 **13 份** `2026-W52` 完整推演卷宗） | 卡片轻弹选中；近景浮现推演卡（预估区间、压力 / 支撑位、数学期望 `E[R]` 与赔率比） |
| 6 | 在胸前**张开手掌左右轻拂**；**食指探入中心卡上方线框盒轻轻下压**（或手柄射线点击） | 卡片翻页；展开无框杂志版式研报，逐级查阅 `采集 · 立论 · 压测 · 终裁 · 结论` 与运行日志 |
| 7 | 顶栏 `⚙` → `⋯` → **推演样式** | 在 `L1 经典全景 / L2 极简横条 / L3 海报方卡` 三种卡片布局间切换 |

**进阶（可选）：实时发起新推演（BYOK）**：`⚙` 中填入任一模型的 API Key（`Gemini`、`OpenAI`、`Claude`、`DeepSeek`、`Qwen`、`Kimi`、`GLM`、`Doubao`），点近景首张 **`＋`** 卡即可实时采集数据并运行完整五阶段推演、周中快检与周末 Brier 校准复盘。

> 国内网络访问 Gemini / ChatGPT / Claude 需要代理：在该模型设置的「高级网关设置 → HTTP 代理」填写局域网代理地址（如 `http://192.168.1.10:7897`，需在电脑代理软件中开启「允许局域网连接」）。连接失败时约 8 秒内给出中文原因提示。

---

## 三、系统架构

```mermaid
flowchart LR
    U["用户输入<br/>眼手交互 / 手势射线 / 手柄<br/>开掌轻拂 / 食指下压"] --> SS
    U --> FS
    subgraph APK["APK（零外部业务服务器依赖）"]
        SS["Shared Space<br/>左自选 / 中 1~5 看板 / 右资讯<br/>CenterMarketScreen.kt 等"]
        FS["Full Space 推演舞台<br/>90Hz ECS 曲面卡片 + 近景推演卡 + 研报<br/>FullSpaceDebateStageScreen.kt"]
        ST["WorkbenchStore<br/>StateFlow 全局状态"]
        PB["PythonBridge<br/>Kotlin ⇄ Chaquopy JSON RPC"]
        PY["xr_bridge.py<br/>Python 3.12 内核"]
        MI["45 个数据源组件<br/>行情 / K 线 / 公告 / 资金 / 宏观"]
        DE["StressTest-Bayesian-V3<br/>五阶段推演 + 快检 + 复盘"]
        DB[("SQLite app.db<br/>自选 / 持仓 / 推演 / 设置")]
        SS --> ST
        FS --> ST
        ST --> PB --> PY
        PY --> MI
        PY --> DE
        PY --> DB
    end
    MI --> ND["公开行情与资讯接口"]
    DE --> LLM["用户自选大模型（BYOK）<br/>可选 HTTP 代理"]
    PY -.->|"首启 / 增量同步公开推演快照"| SNAP["stop-dreaming.com/lights"]
```

---

## 四、核心创新与源码举证映射表（Architecture & Code Evidence Map）

| 评审维度 | 核心工程实现 | 仓库内可核验源码路径 |
| :--- | :--- | :--- |
| **1. PICO OS 6 原生多窗口空间编排（Shared Space）** | • 纯 `com.pico.spatial.ui.*` 与 `PicoTheme` 构建（**0 个 `androidx.compose.material*` 依赖**）<br>• 左自选 + 中主看板 + 右资讯三联屏；`1 ↔ 2 ↔ 5` 看板沿 `R ≈ 1820.dp` 切线内弧分合，可见窗口**不改外框尺寸**（常驻休眠窗口池 + 双翼交叉过渡），避免 `PXR-HWUI: Resize` 拉伸与 VST 穿透<br>• 离屏替身乒乓纵向扩容 + `CompositingStrategy.Offscreen` 纹理缓存 | • [`Main.kt`](app/src/main/java/com/aenua/lightsout/xr/Main.kt)<br>• [`CenterMarketScreen.kt`](app/src/main/java/com/aenua/lightsout/xr/ui/windows/CenterMarketScreen.kt)<br>• [`LeftWatchlistScreen.kt`](app/src/main/java/com/aenua/lightsout/xr/ui/windows/LeftWatchlistScreen.kt)<br>• [`RightNewsScreen.kt`](app/src/main/java/com/aenua/lightsout/xr/ui/windows/RightNewsScreen.kt)<br>• [`StockSpatialCharts.kt`](app/src/main/java/com/aenua/lightsout/xr/ui/charts/StockSpatialCharts.kt) |
| **2. Full Space 90Hz ECS 曲面卡片与暗场舞台** | • 90Hz `SceneEvents.Update` 主循环 + `HMDTrackingProvider` 位姿解算，将 3D 舞台锚定到外部主看板的空间平面（连续两次采样偏差 < 15 mm 即锁定）<br>• `SortAsUIElementComponent(distanceBias = -10f)` 压暗穹顶：只压暗现实背景 `82%`，前景空间 UI 保持清晰<br>• 最高 **99 张**曲面环绕卡片；静止卡片不再写入变换、曲线绘制缓存、高频手势状态就地读取 | • [`FullSpaceDebateStageScreen.kt`](app/src/main/java/com/aenua/lightsout/xr/ui/stage/FullSpaceDebateStageScreen.kt)<br>• [`CockpitSpatialAnchorBridge.kt`](app/src/main/java/com/aenua/lightsout/xr/state/CockpitSpatialAnchorBridge.kt)<br>• [`SpatialDebateCarouselScreen.kt`](app/src/main/java/com/aenua/lightsout/xr/ui/stage/SpatialDebateCarouselScreen.kt) |
| **3. 免捏合手部追踪交互（Hand Tracking）** | • 基于 `HandTrackingProvider` 关节数据自研**开掌悬空轻拂（Open-Hand Air Flick）脉冲离合器状态机**，回手复位不会把卡片反向带回<br>• 中心焦点卡 **3D 线框包围盒 + 食指指尖光点 + 毫米级下压行程触发器**；手柄摇杆同步支持翻页 | • [`OpenHandAirFlickGesture.kt`](app/src/main/java/com/aenua/lightsout/xr/ui/stage/OpenHandAirFlickGesture.kt)<br>• [`NearGroundDebatePanels.kt`](app/src/main/java/com/aenua/lightsout/xr/ui/stage/NearGroundDebatePanels.kt) |
| **4. 内嵌金融数据底座与 `StressTest-Bayesian-V3` 多智能体引擎** | • **Chaquopy (`Python 3.12`)** 把异步数据采集与多智能体推理内核封入 APK<br>• 五阶段：`1 采集`（数据底稿 + 历史滚动窗口基准率锚）→ `2 全景立论`（带可证伪前提的承重支柱，与个人持仓隔离）→ `3 压力测试`（按需联网反证逐项核验）→ `4 三态终裁`（情景树计算 `E[R]` 与赔率比）→ `5 结论与 T+1 纪律映射`<br>• **周中支柱健康度快检** + **周末多分类 Brier 校准复盘**<br>• 8 家模型统一接入，单独可配 HTTP 代理；约 8 秒连通性预检与中文错误诊断 | • [`xr_bridge.py`](app/src/main/python/src/xr_bridge.py)<br>• [`market_intel.py`](app/src/main/python/src/data/market_intel.py)<br>• [`engine.py`](app/src/main/python/src/debate/engine.py)<br>• [`verifiers.py`](app/src/main/python/src/debate/verifiers.py)<br>• [`midweek.py`](app/src/main/python/src/tracking/midweek.py) / [`review.py`](app/src/main/python/src/tracking/review.py)<br>• [`clients.py`](app/src/main/python/src/llm/clients.py)<br>• [`OnlinePredictionReportPanel.kt`](app/src/main/java/com/aenua/lightsout/xr/ui/stage/OnlinePredictionReportPanel.kt) |
| **5. Agentic Workflow 与真机实证 Skill 工程体系** | • 全流程 AI Agentic Workflow 开发：`pico-cli` 真机安装 / 截图 / 无障碍语义驱动、`pico-dev-knowledge` 知识图谱 MCP、`logcat` 合成器与逐窗口输入取证、Vibe Lab 发布前合规校验<br>• 把多窗分合、纵向扩容、90FPS 缓存、眼手交互路由、多卡片性能、内嵌 Python 大模型网络、Vibe Lab 发布等真机经验提炼为 **9 篇可复用 Skill**，并提供 [`scripts/check_skill_anchors.py`](scripts/check_skill_anchors.py) 自动核对 Skill 中引用的源码文件与标识符是否真实存在 | • [SKILL.md](SKILL.md) · [skills/](skills/)<br>• [`scripts/check_skill_anchors.py`](scripts/check_skill_anchors.py) |

---

## 五、真机验证记录（PICO 头显，Debug 包）

| 场景 | 方法 | 结果 |
| :--- | :--- | :--- |
| 推演页 39 张卡片渲染 | `logcat` 中 `PxrMetric` | 系统合成 `FPS=90/90`，GPU 占用约 40%～60% |
| 推演页主线程卡顿 | `logcat` 中 `Choreographer: Skipped N frames` | 优化前进入页面出现 `Skipped 39 frames`（约 0.43 s）；据此完成按需重组、曲线缓存、静止卡片零写入、每帧 6 张分批挂载 → 见 [Skill 7](skills/pico-fullspace-many-panels-performance/SKILL.md) |
| 3 块看板时首个看板 `＋` 眼手交互无效 | 为每个窗口根节点加只读输入日志，分别用眼手交互与手势射线复现 | 眼手捏合全部落在系统 2560×1440 空白宿主窗口；设为 `FLAG_NOT_TOUCHABLE` 后修复 → 见 [Skill 6](skills/pico-spatial-input-routing/SKILL.md) |
| 单次捏合新增两块看板 / 新看板被同次捏合关闭 | 业务层日志对齐时间戳 | 系统约 1 s 后补投一次按下、新窗口接住仍在进行的捏合；以抬起触发 + 1.5 s 新增防抖 + 新增后 1 s 内忽略关闭修复 |
| DeepSeek / Gemini 连通性 | 头显 `curl` 与应用内同一套 Python 验证代码在电脑侧复现 | 国内网络直连 Google 超时；经局域网 HTTP 代理 0.5 s 连通，推理调用约 3～5 s 返回 |

---

## 六、隐私与网络

- **API Key 只保存在头显本地**：写入应用私有目录下的 SQLite（`files/lights_out_data/app.db`），界面回显时打码为 `前4位****后4位`；仅在调用对应模型时发送给**你配置的模型服务地址**（或你填写的代理）。
- **公开推演快照同步**：首启与增量同步时从 `stop-dreaming.com/lights` 拉取公开推演卷宗，**不上传** API Key、自选或持仓。
- **内测云端额度（可选）**：仅在你主动注册 / 登录时与云端网关交换登录令牌。
- **行情与资讯**：来自公开数据接口，需要联网。

---

## 七、已知限制

- 国内网络使用 Gemini / ChatGPT / Claude 需配置 HTTP 代理（见第二节）；DeepSeek、Qwen、Kimi、GLM、Doubao 可直连。
- 行情看板最多 5 块；推演页最多 99 张卡片（超过 20 张时环绕用户排布）。
- 新增看板后约 1.5 s 内不响应再次新增、1 s 内不响应关闭（防止一次捏合误触，见 [Skill 6](skills/pico-spatial-input-routing/SKILL.md)）。
- 推演结果依赖所选模型与当期数据质量，不保证准确（见第十节免责声明）。

---

## 八、工程目录结构（Repository Layout）

```text
is-ashare-lights-out-nextweek-xr/
├── app/
│   ├── build.gradle.kts                 # Spatial SDK 6.3.4 + Chaquopy（零宿主 Python 依赖配置）
│   └── src/main/
│       ├── AndroidManifest.xml          # PICO OS 6 Spatial 应用声明（手势追踪 / VST / 手柄）
│       ├── java/com/aenua/lightsout/xr/
│       │   ├── Main.kt                  # SpatialApp 入口：Shared Space 三窗口与 Full Space 推演 Stage
│       │   ├── anchor/                  # 空间锚点协调（SpatialAnchorCoordinator.kt）
│       │   ├── bridge/                  # Kotlin <-> Chaquopy Python JSON RPC 桥接（PythonBridge.kt）
│       │   ├── model/                   # 行情、持仓、推演状态与空间卡片不可变数据模型
│       │   ├── platform/                # LaunchActivity / SpatialApplication
│       │   ├── state/                   # 全局 StateFlow 状态机（WorkbenchStore.kt）与主看板位姿桥接（CockpitSpatialAnchorBridge.kt）
│       │   ├── theme/                   # 炭黑暗色调色板与 A 股红涨绿跌语义（AppColors.kt）
│       │   └── ui/
│       │       ├── charts/              # 分时 / K 线 / 筹码分布 / 推演走廊 Canvas 图表
│       │       ├── components/          # SpatialUI 胶囊顶栏、控件与输入组件
│       │       ├── stage/               # Full Space 曲面卡片场、隔空轻拂手势与研报面板
│       │       ├── widgets/             # 数据源空间小组件模板
│       │       └── windows/             # 左自选、中多联屏看板、右公告电报三大空间窗口
│       └── python/
│           ├── src/                     # 内嵌 Python：数据采集、StressTest-Bayesian-V3、快检与复盘、多模型客户端
│           └── (httpx, anyio, h11...)   # 离线内嵌的第三方纯 Python 依赖（见 THIRD_PARTY_NOTICES.md）
├── docs/images/                         # README 配图（Vibe Lab 宣传图）
├── gradle/                              # Gradle Wrapper 与 Version Catalog（libs.versions.toml）
├── scripts/check_skill_anchors.py       # 核对 Skill 引用的源码文件与标识符
├── skills/                              # 9 篇经 PICO OS 6 真机验证的专项 Skill
├── CHANGELOG.md                         # 版本变更记录
├── LICENSE / THIRD_PARTY_NOTICES.md     # 许可证与第三方声明
├── SKILL.md                             # AI Agent 架构导航与工程硬约束总纲
└── vibelab.yaml                         # PICO Vibe Lab 发布清单
```

---

## 九、本地构建与真机 / 模拟器运行（Build & Run）

### 1. 环境要求
- **JDK**：JDK 17（编译目标 `JavaVersion.VERSION_11` / `jvmTarget = "11"`）
- **Android SDK**：`compileSdk = 35` / `targetSdk = 35`
- **Gradle**：内置 Gradle Wrapper（PICO Spatial SDK BOM `6.3.4`）
- **宿主 Python**：**不需要**（Chaquopy 与纯 Python 依赖均已自包含）

### 2. 编译无签名 Release 包（Vibe Lab 云端打包同款命令）
```bash
# macOS / Linux
./gradlew assembleRelease

# Windows PowerShell
.\gradlew.bat assembleRelease
```
产物：`app/build/outputs/apk/release/app-release-unsigned.apk`（由 Vibe Lab 平台统一签名分发）。

### 3. 安装到 PICO OS 6 真机或模拟器
```bash
./gradlew assembleDebug
pico-cli app install app/build/outputs/apk/debug/app-debug.apk --replace --grant-permissions
pico-cli app launch com.aenua.lightsout.xr
```

### 4. 文档自检
```bash
python scripts/check_skill_anchors.py   # 校验 Skill 中引用的源码路径与标识符均真实存在
```

---

## 十、许可证与免责声明（License & Disclaimer）

- 本项目源码以 [Apache License 2.0](LICENSE) 开源；`app/src/main/python/` 下内嵌的第三方依赖保留其各自许可证，见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 本应用提供的行情汇总、历史统计基准率、多智能体立论压测、概率分布及价格区间推演仅供个人投研学习、逻辑压力测试与纪律复盘参考，**不构成任何证券投资建议或收益承诺**。股市有风险，投资需谨慎。
