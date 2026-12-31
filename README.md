# ESP32-C3 传感器实时数据面板

通过 MQTT 实时接收 ESP32-C3 上报的温湿度数据，并用 ECharts 绘制曲线，支持浏览器本地持久化最近 **100 条** 历史数据。

## 功能

- WebSocket (wss) 连接 EMQX MQTT 服务器，订阅 `sensors/data` 主题
- 实时曲线：温度(℃) / 湿度(%RH) 双 Y 轴折线图
- 温湿度卡片：温度（橙色温度计图标）、湿度（蓝色水滴图标），收到数据立即刷新
- 电池状态卡片：电池电压（绿色电池图标，填充随电量变化）、电量百分比（蓝色圆环）、充电电压（橙色闪电图标，充电中点亮）
- X 轴优先使用设备上报的 `date` + `time`；设备未对时则使用浏览器本地时间
- 历史数据保存在浏览器 `localStorage`（键名 `sensor_history_v1`），刷新/关闭页面不丢失
- 仅保留最近 100 条，超出自动丢弃最旧数据；页面提供「清空历史」按钮

## 文件结构

```text
index.html          页面（打开即用）
libs/mqtt.min.js    MQTT.js 本地副本（备用）
libs/echarts.min.js ECharts 本地副本（备用）
README.md
```

> `index.html` 默认通过 CDN 加载依赖；离线使用时可把 `<script src=...>` 改为引用 `libs/` 下的本地文件。

## 使用方法

1. 直接用浏览器打开 `index.html`（或部署到 GitHub Pages / 任意静态服务器）
2. 修改文件顶部 3 行配置，指向你的 MQTT 服务器：

```js
const HOST = "zd2903ec.ala.cn-hangzhou.emqxsl.cn";  // EMQX 接入地址，不带 wss://
const USER = "C3";        // MQTT 用户名
const PASS = "123456";    // MQTT 密码
```

3. 页面内置连接参数：端口 `8084`，路径 `/mqtt`（即 `wss://HOST:8084/mqtt`），可按需在 `mqtt.connect(...)` 处调整

## 数据格式

设备端向 `sensors/data` 发布 JSON，字段需与页面一致：

```json
{ "temperature": 26.15, "humidity": 34.00, "batvol": 3.95, "batper": 88.8, "chgvol": 5.2, "date": "2026-12-31", "time": "10:30:00" }
```

- `temperature` / `humidity`：数值，必填
- `date` / `time`：可选；`date` 为固件默认值 `2000-01-01`（未对时）时自动改用浏览器时间
- `batvol` / `batper` / `chgvol`：电池电压(V)、电量(%)、充电电压(V)，可选；缺失时卡片显示 `--`，电量 ≤20% 电池图标变红，`chgvol` > 4.4V 视为充电中点亮闪电图标

## 历史数据说明

- 每收到一条新数据即写入 `localStorage`，并裁剪到最近 100 条（`index.html` 中 `MAX` 常量可调）
- 历史数据按「域名 + 浏览器」隔离：换浏览器、换访问域名或清除站点数据都会导致历史清空
- 点击页面「清空历史」按钮可立即清空重新记录