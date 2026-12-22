# 跑步训练日志 · Runlog

> 一个**单文件**、纯前端、数据全部留在本机的跑步训练日志。打开就能用，不注册、不上传、不联网也能跑。

![type](https://img.shields.io/badge/single--file-HTML-blue) ![deps](https://img.shields.io/badge/dependencies-0-green) ![data](https://img.shields.io/badge/data-localStorage%20only-lightgrey)

<p align="center">
  <img src="docs/01-记录.png" width="250" alt="记录页">
  <img src="docs/04-负荷.png" width="250" alt="训练负荷 CTL/ATL/TSB">
  <img src="docs/02-分析.png" width="250" alt="分析与能力测算">
</p>

<p align="center"><sub>截图使用虚构演示数据（<code>docs/</code> 内），不含任何真实用户记录。</sub></p>

## 它是怎么来的

代码是 **AI 写的**：[@zxzrun](https://github.com/zxzrun) 提需求、喂真实训练数据、逐条挑毛病，大模型负责写 HTML/JS、推导指标公式、改 bug。人不写代码，但每个指标的口径（EWMA 常数、去重键、区间算法）、界面取舍和要不要做某个功能，都是人拍板的。

结果就是：它长得不算精致，但每个数字都能对得上手表和 Strava 的账。觉得哪里算错了、哪里交互别扭，直接开 issue——改起来很快，因为不用等排期。

## 它能做什么

- **记录**：日期、距离、时长、平均心率、步频、RPE、训练类型（轻松/节奏/间歇/长距离/比赛），并可按需补充 17 项高阶跑步数据（最大心率、VO2max、爬升、功率、最大速度、步幅、触地时间、左右平衡、垂直振幅、垂直比、呼吸频率、训练效果、无氧效果、温度等）。
- **分析**：跑量与配速趋势、心率区间、CTL/ATL/TSB（体能与疲劳）、ACWR（急慢性负荷比）、TRIMP 负荷、VDOT 与等效成绩换算、PB 对比、区间分布与周月统计。
- **教练**：基于当前负荷生成 4 周 5K 训练课程，按目标配速切分强度。
- **导入**：佳明导出的 CSV / TCX / XML，或本软件自己的 JSON 备份；同一活动按「日期 + 距离 + 时长」自动去重。
- **设置**：最大心率、静息心率、年龄、性别、体重、身高、各项 PB、目标；心率区间支持最大心率法与储备心率法。
- **离线 / 装到桌面**：内置 manifest 与 Service Worker，可添加到主屏幕全屏使用，断网可用。

## 快速开始

### 方式一：直接打开（最简单）

1. 下载本仓库的 `index.html`；
2. 用浏览器打开它。

> 双击打开（`file://`）即可使用全部本地功能；若要用「安装到手机 / 离线缓存」，需要通过 `http://localhost` 或 https 打开。

### 方式二：起一个本地静态服务

```bash
python3 -m http.server 8765
# 然后浏览器打开 http://127.0.0.1:8765/index.html
```

### 方式三：GitHub Pages

Fork 或启用本仓库的 Pages（根目录），访问 `https://<你的用户名>.github.io/<仓库名>/`。

## 数据放在哪

- 所有记录保存在浏览器 `localStorage` 的 `runlog-v1` 键里，**不会上传到任何服务器**。
- 本页面自身没有任何第三方统计、广告或外链脚本（0 个外部 `src`）。
- 换设备 / 清缓存前，请到「设置 → 备份」，导出 JSON 存档。

## 可选：接入手表与训练平台（需要自建后端）

页面预留了本地同步接口，**不配置就完全不影响使用**，只会在设置页显示「同步服务未运行」：

| 路径 | 用途 |
| --- | --- |
| `/api/garmin/status`、`/api/garmin/config`、`/api/garmin/sync`、`/api/garmin/activities`、`/api/garmin/disconnect` | 佳明 Personal API 自动拉取最近 30 天跑步 |
| `/api/icu/*` | Intervals.icu 自动拉取 |
| `/api/strava/*` | Strava OAuth 同步 |
| `/api/ai/*` | 可选的 AI 分析代理（不要把 API Key 写进前端） |
| `/api/backup/*` | 可选的本地自动备份 |

所有接口约定为：成功 `{ "ok": true, ... }`，失败返回 4xx/5xx 且 `{ "ok": false, "message": "..." }`。返回 `404` 时页面会自动隐藏对应卡片。

## 数据结构（一条跑步记录）

```json
{
  "date": "2026-12-20",
  "dist": 8.65,
  "dur": 3291,
  "type": "easy",
  "hr": 158,
  "cad": 167,
  "rpe": 5,
  "note": "",
  "garminId": "12345678901",
  "maxHr": 171,
  "vo2max": 59.0,
  "elev": 45,
  "cal": 620,
  "gct": 244,
  "vertOsc": 8.2,
  "vertRatio": 7.4
}
```

`dist` 单位 km，`dur` 单位秒；非法或超出物理范围的值会在导入时被丢弃，而不是写坏数据。

## 已知限制

- 单文件、零构建，代码不是模块化的，二次开发建议直接改 `index.html` 并保持「无外部依赖」。
- 全部计算在前端完成，记录量很大（数千条以上）时首屏渲染会变慢。
- 手表 / Strava / Intervals.icu 同步需要你自己提供后端服务与 API Key，仓库不内置任何密钥。
- 分析结果（VDOT、区间、负荷）只用于训练参考，**不构成医疗建议**。

## 许可

MIT，见 [LICENSE](LICENSE)。

## 贡献

欢迎 issue / PR：新增平台导入解析、更多指标、暗色主题、i18n 都可以。

## AI 教练（可选，默认不启用）

受浏览器 CORS 跨域限制，网页本身**不能直接调用大模型 API**，所以 AI 教练走「网页 → 本地 Node 代理 → 大模型」这条路：

- **不启动代理**：教练页只显示一行中性提示，记录 / 分析 / 负荷 / 导入导出等全部功能照常可用，不弹错误框、不阻塞页面。
- **要真的用 AI**：在本机跑一个 Node 代理（参考 `/api/ai/*` 契约），在「设置 → AI 模型」里填代理地址和模型名，保存即可。
- **API Key 只放在本地代理脚本里**，不要填进网页、更不要提交到仓库 —— 这是公开仓库，写进前端等于把密钥公开。
