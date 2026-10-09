# MMWave Engine

[English](./README.md)

把 2D 毫米波观测融合成房间坐标轨迹、区域事件和轨迹评分的 Python 包。这些事件是回查安防视频时权重最高的标签。不要导入 Home Assistant 或 `tracecue-engine`。

[mmwave-fusion](https://github.com/zomco/mmwave-fusion) 是 Home Assistant 外壳。以后的桌面或 Docker 外壳导入同一个包。

## 快速使用

```bash
pip install mmwave-engine
```

入口是带版本的目标帧，不是品牌协议，也不是「有人/无人」：

```json
{"v":1,"f":42,"ts":1234,"t":[[120.0,340.0,-8]]}
```

`x`、`y` 是雷达本地坐标，单位厘米。`observations_from_frame` 使用与固件、卡片相同的偏航/俯仰/横滚约定。**1D 雷达没有可融合的坐标，不要送进来。** 也不要把 NVR 的区域入侵或越界侦测送进 `FusionEngine.step()`。

视频只通过 `VideoSink` 对直播流抓拍和录像。本包不检索 NVR 时间轴。

发版：在 GitHub 打与 `mmwave_engine.__version__` 一致的 tag 并发布 Release，由可信发布上传到 PyPI。Home Assistant 安装 `mmwave-fusion` 的 `manifest.json` 里钉住的版本。不要把这个钉指向 PyPI 上还没有的版本。

## 文档地图

| 想了解 | 看 |
| --- | --- |
| 什么不能送进追踪器 | [AGENTS_CN.md](AGENTS_CN.md) |
| Home Assistant 外壳、实体、保留期 | [mmwave-fusion](https://github.com/zomco/mmwave-fusion) |
| 发出 v1 帧的固件 | [mmwave-component](https://github.com/zomco/mmwave-component) |
| 唯一的界面 | [mmwave-card](https://github.com/zomco/mmwave-card) |
| 为什么这个标签高于 NVR 标签 | [ADR-0009](https://github.com/zomco/mmwave-desktop/blob/main/docs/architecture/decisions/0009-radar-tag-outranks-nvr_CN.md) |

| 模块 | 作用 |
| --- | --- |
| `fusion.py` | 坐标变换、聚类、关联、追踪 |
| `frames.py` / `radar.py` | 解码 v1 帧，得到房间坐标观测 |
| `events.py` | 区域进入 / 离开 / 停留 |
| `quality.py` | 给结束的轨迹打分 |
| `recording.py` | 哪些事件保留抓拍和短片 |
| `storage.py` | SQLite 历史 |
| `video.py` | 只有视频汇协议 |

坐标约定与固件、卡片相同，三处必须一起改。

## 雷达型号

**1D 雷达不能使用本包，也不能使用 mmwave-fusion。** 它们只有距离没有方向。**2D 雷达可以使用全部功能**，包括这个追踪器。R60ABD1 同时上报高度，列在 2D 里是因为它可以参与融合。

数字和进度与 [mmwave-component](https://github.com/zomco/mmwave-component/blob/main/README_CN.md) 一致。`—` 表示说明书没有给出。标了「精度」的不是距离门宽度。LD2410 在 0.20 m 分辨率下最远 1.6 m。LD2451 按整米上报。LD2450、LD2454 的距离分辨率在每帧目标里。LD2454 性能表写 8 m，安装章节写跟踪 6 m。

### 1D 雷达

| 型号 | 检测距离 | 距离分辨率 | 开发进度 |
| --- | --- | --- | --- |
| LD2410 | 6 m | 0.75 m / 0.20 m | 开发中 |
| LD2410B | 6 m | 0.75 m（协议亦可设 0.20 m） | 测试中 |
| LD2410C | 6 m | 0.75 m（协议亦可设 0.20 m） | 测试中 |
| LD2411 | 2 m（手势 1 m） | — | 开发中 |
| LD2411S | 6 m（微动 3.5 m） | ±5 cm / ±5%（精度） | 开发中 |
| LD2412 | 9 m | 0.75 m | 开发中 |
| LD2420 | 8 m（微动 6 m） | 0.70 m | 开发中 |
| LD2450A | 2 m | 0.2 m（感知精度） | 开发中 |
| LD6002 | 1.5 m（呼吸心率） | — | 开发中 |
| RD-03E | 6 m（微动 3.5 m） | ±5 cm / ±5%（精度） | 开发中 |

### 2D 雷达

| 型号 | 检测距离 | 角度范围 | 距离分辨率 | 开发进度 |
| --- | --- | --- | --- | --- |
| LD2450 | 6 m | 方位 ±60°，俯仰 ±35° | 随帧上报 | 开发中 |
| LD2451 | 100 m | 水平 ±15°，垂直 ±7° | 1 m | 测试中 |
| LD2452 | 6 m | 方位 ±60°，俯仰 ±30° | 0.72 m | 测试中 |
| LD2453 | 6 m | 方位 ±40°，俯仰 ±30° | 0.72 m | 开发中 |
| LD2454 | 8 m | 方位 ±60°，俯仰 ±30° | 随帧上报 | 测试中 |
| R60ABD1 | 2.5 m（呼吸心率 1.5 m） | ±20° | — | 已完成 |
