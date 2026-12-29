# 甘肃省大气浓度与月降水量实时监测平台

基于 Python（FastAPI）实现的省级环境监测 Web 系统，覆盖甘肃省 14 个市州，提供 AQI、PM2.5、PM10、SO₂、NO₂、CO、O₃ 与月降水量的实时采样、地图可视化、分级报告、历史趋势与后台数据管理。项目同时作为《人工智能导论》课程设计成果，仓库地址：<https://github.com/sirren2026/gansu-air-rain-monitor>。完整开发过程与关键提示词见 [PROMPTS.md](PROMPTS.md) 及课程设计报告。

## 主要功能

- **14 市州全指标监测**：AQI、PM2.5、PM10、SO₂、NO₂、CO、O₃、月降水量，附实时气温、湿度、风速与天气。
- **可移动 2D 真实地形地图**：基于 AWS Terrarium / SRTM 真实 DEM 生成山体阴影、分层设色与 500 m 等高线，叠加 14 市州行政边界；支持鼠标拖拽平移、滚轮缩放、放大/缩小/复位，并可在 AQI、月降水量、PM2.5、PM10 图层间切换。
- **城市排名与污染等级色标**：8 项指标任意排序；AQI 按《环境空气质量指数（AQI）技术规定（试行）》HJ 633-2012 六级着色，月降水量按六级着色。
- **分市报告与建议**：按国标计算 AQI、IAQI 与首要污染物，结合区域地理特征生成健康防护、出行与农业/地质灾害建议。
- **历史趋势与后台**：SQLite 持久化采样记录，提供全省 48 点趋势、单市历史曲线、`/admin` 后台（按城市/时间/来源筛选、分页、CSV 导出、数据源模式切换与手动采样）。
- **模拟数据 + 真实 API 双模式**：默认使用符合甘肃地理与季节特征的模拟数据引擎；内置 Open-Meteo CAMS/ECMWF 适配器，可在后台一键切换至真实 API，接口不可达时自动回退模拟。

## 运行环境

| 项目     | 版本 / 要求                                                     |
| ------ | ----------------------------------------------------------- |
| Python | 3.11+                                                       |
| 依赖     | fastapi、uvicorn、requests、numpy、Pillow（见 `requirements.txt`） |
| 浏览器    | 支持 SVG / Canvas 的现代浏览器，无需外部 CDN                             |

## 安装与使用

```bash
git clone https://github.com/sirren2026/gansu-air-rain-monitor.git
cd gansu-air-rain
pip install -r requirements.txt

# 首次运行会自动初始化 SQLite 并回填 14 天历史模拟数据
python3.11 app.py
```

默认监听 `8000` 端口，可通过环境变量修改：

```bash
PORT=8080 python3.11 app.py
```

- **监控大屏**：<http://127.0.0.1:8000/>
- **历史数据后台**：<http://127.0.0.1:8000/admin>
- **在线演示**：<https://a82252db00cdc275b.app.workbuddy.host/?sharecode=6LZBMSOMVH>

如需重新生成真实 DEM 地形底图：

```bash
python3.11 terrain.py
```

## 主要接口

| 方法       | 路径                        | 说明                                               |
| -------- | ------------------------- | ------------------------------------------------ |
| GET      | `/api/realtime`           | 获取最新快照（含 14 市州指标、报告、全省趋势与历史统计），`?refresh=1` 强制采样 |
| GET      | `/api/meta`               | 获取地形底图尺寸、城市坐标与行政边界元数据                            |
| GET      | `/api/report/{city}`      | 获取指定城市的详细报告与建议                                   |
| GET      | `/api/history`            | 历史记录分页查询（支持 city、source、start、end、limit、offset）  |
| GET      | `/api/history/series`     | 历史趋势序列（支持 city、metric、limit）                     |
| GET      | `/api/history/export.csv` | 导出历史记录 CSV                                       |
| GET/POST | `/api/admin/mode`         | 查询/切换数据源模式（simulate / api）与自动刷新间隔                |
| POST     | `/api/admin/sample`       | 手动触发一次采样并入库                                      |
| GET      | `/api/health`             | 服务健康检查                                           |

## 目录结构

```text
gansu-air-rain/
├── app.py                     # FastAPI 服务与全部接口
├── data_sources.py            # 模拟数据引擎 + Open-Meteo API 适配器 + 历史回填
├── storage.py                 # SQLite 建表、入库、查询、统计与 CSV 导出
├── reports.py                 # 国标 AQI/IAQI 计算、月降水等级与分市建议
├── terrain.py                 # SRTM/Terrarium DEM 瓦片下载与地形底图生成
├── requirements.txt           # Python 依赖
├── data/
│   ├── monitoring.db          # 历史监测数据库（14 天、2366 条采样记录）
│   └── history_records.csv    # 历史监测数据 CSV 导出
├── static/
│   ├── index.html             # 监控大屏（自包含 SVG/JS，无外部 CDN）
│   ├── admin.html             # 历史数据后台页面
│   ├── terrain.png            # 真实 DEM 地形底图
│   ├── map_meta.json          # 地图投影、边界与城市坐标元数据
│   ├── gansu_boundaries.json  # 甘肃省 14 市州原始 GeoJSON 边界
│   └── snapshot.json          # 最新一次采样快照（静态预览回退）
├── docs/                      # 《人工智能导论》课程设计报告
├── PROMPTS.md                 # 关键提示词与 AI 辅助开发过程记录
└── README.md
```

## 数据说明与免责声明

- 仓库中的 `data/` 为**模拟监测数据**，由 `data_sources.py` 按各市州地理、季节与排放基线生成，用于功能演示与课程设计；`source` 字段均为 `simulate`。
- 切换至 `api` 模式后，数据来自 Open-Meteo Air Quality（CAMS）与 Weather Forecast（ECMWF）公开接口，采样记录 `source` 字段记为 `api`。
- AQI 与等级判定依据 HJ 633-2012 由实时/滑动平均浓度估算，仅供环境监测与教学参考；官方发布数据以生态环境部门监测结果为准。

## 参考数据源

- Open-Meteo Air Quality API（CAMS 大气成分）：<https://open-meteo.com/en/docs/air-quality-api>
- Open-Meteo Weather Forecast API（ECMWF 气象）：<https://open-meteo.com/en/docs>
- AWS Terrarium Elevation Tiles（SRTM DEM）：<https://registry.opendata.aws/terrain-tiles/>
- 阿里云 DataV 行政区划 GeoJSON：<https://geo.datav.aliyun.com/areas_v3/bound/620000_full.json>
