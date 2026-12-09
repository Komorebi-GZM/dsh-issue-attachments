# DSH 壁纸性能控制模式 — 需求与测试文档

> 需求主帖：https://github.com/elysia395/dsh-wallpaper-engine/issues/517
> 维护者路线图：https://github.com/elysia395/dsh-wallpaper-engine/issues/517#issuecomment-7536063504
> 状态：**方向认可，会做**（P0-P3 分期，不承诺版本号）
> 本文档用途：本地 M2 实测的参照 + 给维护者的数据回贴模板

---

## 一、维护者（YV3507）确认的现状边界

| 能力 | 现状 |
|---|---|
| 场景帧率档 | 已有 `15/30/60`（`sceneLiveFps`，经 iframe 下发） |
| 视频帧率上限 | 已有 `fpsCap` |
| 实时渲染分辨率 | 已有 `sceneRenderQuality`(auto/native) + `sceneRenderDpr`(0.75/1/1.5)，#484 落的 |
| 电池策略 | 只有「使用电池时暂停」，无自动切档 |
| 遮挡档位 | 引擎侧四档（heavy/light/pause/ROI）现成，**occluder 来源只有 Linux X11** |
| 音频反应 | 宿主频谱→引擎桥在仓库侧（`setAudioBridge`），无播放策略门控 |
| 播放档位打包 | 没有；播放键随每套外观预设整体写入 |
| live-fps 遥测 | 有（每 5 秒），无反馈闭环 |

## 二、路线图（维护者定的推进顺序）

- **P0**（不依赖引擎发版，直接对应 M2 发热）：
  1. 页面内自遮挡（DOM 面板矩形聚合 → `setOcclusion(occluders)`）
  2. 音频桥门控（`setAudioBridge(null)` 旁路）
  3. 电源自动切档（`pauseOnBattery` 扩三态）
- **P1**：档位打包（省电/均衡/高画质）+ live-fps 自适应降档提示
- **P2**：per-wallpaper 覆盖（`userProps` 扩维度）+ picker 适配度标签
- **P3**：引擎内 FFT 降采样/ROI 精细化/任意 dpr —— 等 npm `webwallgl` 上游发版

**已拍板的设计**：
- 页面背景用途下**默认关**指针注入与音频反应（Komorebi-GZM 已确认接受）
- 档位不得替用户收窄壁纸分类（护栏沿用）
- 播放档位是否独立命名空间 = P1 开工前置条件

## 三、M2 实测任务（维护者点名要的数据）

### 矩阵：renderDpr (0.75 / 1 / 1.5) × fps (15 / 30 / 60) = 9 组

每组 3 分钟，测：**GPU die 温度峰值、风扇 RPM、GPU 占用%、电池掉电速率（拔电轮）**。
壁纸：高强度热门工坊壁纸 2-3 张（粒子密集 + 音频反应类各至少一张，见第四节清单）。

### 测试前设置
1. 关「遮挡暂停」、关「使用电池时暂停」（避免干扰）
2. 设置 → 实时渲染分辨率/帧率 逐组切换
3. 每组之间静置 2 分钟散热回基线

### 采集命令（macOS 终端）
```bash
# 温度 + 风扇（每组峰值）：
sudo powermetrics --samplers smc -i 3000 -n 1 | grep -iE "die|fan"
# GPU 占用（3 分钟均值）：
sudo powermetrics --samplers gpu_power -i 5000 -n 36 | grep -E "GPU"
# 电池掉电（拔电轮）：
pmset -g batt
```

### 顺手验证项
- 每组抓诊断文件里最后几条 `live-fps` 行（ui=/web=/rnd=/cap=）——验证帧率 cap 真生效

### 回贴格式（贴到 #517 即可）
| dpr | fps | 壁纸 | GPU die 温度峰值 | 风扇 RPM | GPU 占用% | 电池 W |
|-----|-----|------|----------------|----------|-----------|--------|
| 0.75 | 15 | (壁纸名) | | | | |
| ... | | | | | | |

---

## 四、测试壁纸清单（工坊热门 · 高强度 · 粒子/音频反应）

> 在 Wallpaper Engine 里按名字搜即可订阅。挑 2-3 张即可，覆盖两种类型。

### 音频反应类（验证音频桥门控的成本）
| 名字 | 特点 | 热度 |
|------|------|------|
| **Perfect Wallpaper**（完美壁纸【落樱粒子+动态音频响应】） | 落樱粒子 + 多风格音频响应 + 自定义，中文社区顶流 | 订阅 927 万+，好评 97% |
| **Audio-Responsive Colorful Fluid Simulation** | 音频驱动流体模拟，GPU 消耗大 | 订阅 470 万 |
| **Audio Visualizer**（V3ng3nc3） | 圆形脉冲可视化 | 订阅 450 万 |
| **CWAV Custom Wallpaper Audio Visual Engine** | 自定义音频引擎 + 媒体集成 | 订阅 230 万 |
| **Custom Wallpaper Audio Visual Engine** (#6z0u) | 273MB 大资源 | 热门榜前列 |

### 粒子密集 / GPU heavy 类（验证 dpr 降档收益）
| 名字 | 特点 | 来源说明 |
|------|------|----------|
| **O.OKAMI // Art by Gharliera** | 作者自标 gpu heavy、高纹理内存 + 粒子量、4K 音频反应 | 工坊 id 2880478366 |
| **Dark Star Cho'Gath (LoL) 4K** | "10/10 PARTICLES" 海量特效 | 4K 合集内 |
| **Topography**（by seekay） | 作者自标 "kinda heavy on performance"，程序化噪声 | Ultrawide 合集 |
| **Interactive 3D Particle Playground**（by Antimatter） | 实时 3D 粒子（PLEXUS 系），鼠标交互 | 作者系列含双耳音频 |
| **Deconstruction of Shooting Stars**（by ThioJoe） | 4K，推荐 45fps 以上 | 高定制 |
| **Tiny Tree**（by Gruny） | 交互粒子 + 微缩景观 | Best 4K 合集 |

**选择建议**：音频反应类选 Perfect Wallpaper + Audio-Responsive Colorful Fluid（一个 web 型一个重 GPU）；粒子类选 O.OKAMI（自带 "gpu heavy" 标签，最有代表性）。每张跑完整 9 组矩阵。

---

## 五、相关链接速查
- 需求主帖 #517（含三轮源码分析评论）
- 源码要点：`src/live-layer/pointer.js`（指针注入）、`lib/webwallgl/renderer.js:375`（音频桥）、`docs/CODE-STRUCTURE.md §9`（遮挡通路）
- M2 数据回贴处：直接回 #517 主帖
