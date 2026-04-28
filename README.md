# 路亚记 - 前端

单文件 SPA（Single Page Application），原生 HTML/CSS/JS，无构建依赖，可直接在浏览器打开。

**生产地址**：https://lure.042138.xyz

## 技术栈

| 技术 | 用途 |
|------|------|
| 原生 HTML/CSS/JS（ES6+） | UI 框架，无构建工具 |
| Leaflet.js + OSM | 地图（免费，无需 API Key） |
| Nominatim | 地理编码（免费，无需 API Key） |
| OpenWeatherMap | 天气预报（匿名免费层） |
| 手绘 SVG | 潮汐曲线、天气逐时图表 |

## 目录结构

```
lure-fishing-app/
└── index.html    # 全部前端代码（HTML + CSS + JS，约 4962 行，214 KB）
```

## 功能模块

| 模块 | 功能 |
|------|------|
| **首页** | 3 天天气预报卡片、统计（出勤/渔获/最常标点/最常鱼种） |
| **出勤** | 新增 / 编辑 / 删除出勤记录（日期、地点、时长、天气、照片） |
| **装备** | 水滴轮/纺车切换 × 杆长/硬度选择 × 主线 PE 号 × 前导线号（0.1 步进） |
| **拟饵** | 软饵/硬饵/亮片/其他 四级分类，含克重×长度规格选择 |
| **潮汐** | NOAA CO-OPS 真实数据，48 小时预报曲线（可拖动竖线查看时刻） |
| **天气详情** | 分时段推荐（上午/下午/夜钓）+ 逐时温度/降雨图表 |
| **标点** | GPS 添加/删除/选择标点 |
| **鱼种百科** | 10 种常见鱼种，含难度、活性、栖息地、作钓技巧 |
| **照片** | 最多 9 张，压缩后 base64 存入数据库 |

## 前导线粒度调整（2026-05-02）

前导线 stepper 从整数档位（1-6号）改为 **0.1 步进**，范围 0.4-6.0号。

每次点击 ±0.1，显示格式统一为小数点后一位，如 `2.3号`。

## 本地运行

```bash
cd lure-fishing-app
python3 -m http.server 8080
# 访问 http://localhost:8080
```

API 代理配置：Nginx 将 `/api` 反向代理到 `http://127.0.0.1:5678`。
本地绕过代理直接调后端：

```javascript
const API_BASE = 'http://localhost:5678';
```

## 部署

Nginx 配置参考（`/etc/nginx/conf.d/openclaw.conf`）：

```nginx
location / {
    root /home/manue1/hermes_project/projects/lure-fishing-app;
    index index.html;
    try_files $uri $uri/ /index.html;
}
location /api {
    proxy_pass http://127.0.0.1:5678;
}
```

## 已知限制

- 地图不支持离线缓存
- 天气依赖 OpenWeatherMap 免费层（调用限额）
- 潮汐硬编码 NOAA station 1630000（冲绳那霸）
- 照片以 base64 存于 SQLite，建议迁移至对象存储

## 相关项目

- [lure-fishing-api](https://github.com/YOUR_USERNAME/lure-fishing-api) — FastAPI 后端
- [lure-fishing-redesign](https://github.com/YOUR_USERNAME/lure-fishing-redesign) — Kenya Hara 风格高保真原型
