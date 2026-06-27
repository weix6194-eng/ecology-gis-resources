# 🌍 生态地理空间遥感资源库
## Ecology Geospatial Remote Sensing Resources

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-2026--06-green.svg)]()

**一个为植物生态学、全球生态学和地理信息科学研究者准备的开源学习资源库。**

汇集 GitHub 上 50+ 优质项目的工具、代码、数据和最佳实践。

---

## 📦 资料包导航

### 1️⃣ [GIS 初学者工具包](./01_GIS_Beginner_Toolkit/)
**快速上手 Python GIS，无需编程基础**
- ✅ 环境配置一键安装
- ✅ 5 个完整 Notebook 教程
- ✅ 10 个常用操作模板
- ✅ 样本数据集 + FAQ

**适合人群**: 新手、学��、转行者  
**预计时间**: 2-3 周

---

### 2️⃣ [Google Earth Engine 遥感监测包](./02_EarthEngine_RemoteSensing/)
**用卫星数据监测全球生态变化**
- ✅ 151 个完整代码示例
- ✅ 3 个实战项目（亚马逊砍伐、NDVI、绿地评估）
- ✅ 数据目录速查表
- ✅ 交互式地图模板

**适合人群**: 有一定编程基础的研究者  
**预计时间**: 3-4 周

---

### 3️⃣ [深度学习与 AI 识别包](./03_DeepForest_AI/)
**用 AI 自动识别树木和森林信息**
- ✅ DeepForest 完整教程
- ✅ 6 个 Notebook + 预训练模型
- ✅ 3 个实战项目（树冠检测、生物量估算、林分调查）
- ✅ 标注指南 + 训练代码

**适合人群**: 想学深度学习的生态学家  
**预计时间**: 4-6 周

---

### 4️⃣ [生物多样性数据分析包](./04_Biodiversity_Analysis/)
**获取和分析全球物种分布数据**
- ✅ GBIF、iNaturalist 数据下载脚本
- ✅ 6 个 Notebook（数据清洗、建模、多样性分析）
- ✅ 样本数据集（中国植物 1000+ 记录）
- ✅ 8 个主要数据库导航

**适合人群**: 生物多样性研究者  
**预计时间**: 2-3 周

---

### 5️⃣ [气候变化监测包](./05_Climate_Change_Monitoring/)
**分析气候变化对生态的影响**
- ✅ Pangeo 大数据框架入门
- ✅ CMIP6 气候数据获取脚本
- ✅ 6 个 Notebook（温度趋势、物种范围转移、极端事件）
- ✅ 数据源指南

**适合人群**: 气候生态学研究者  
**预计时间**: 3-4 周

---

### 6️⃣ [完整工作流模板包](./06_Complete_Workflow/)
**从数据到论文发表的完整管道**
- ✅ 项目文件夹标准化模板
- ✅ 4 个真实案例研究
- ✅ 6 个最佳实践文档
- ✅ 6 个检查清单
- ✅ 工具配置指南（Docker、GitHub Actions、DVC）

**适合人群**: 希望建立专业工作流的研究者  
**预计时间**: 自主安排

---

## 🎯 快速开始

### 根据你的需求选择：

```
初学者 → 从 01_GIS_Beginner_Toolkit 开始
     ↓
想做遥感监测 → 学习 02_EarthEngine_RemoteSensing
         ↓
想用 AI 识别 → 深入 03_DeepForest_AI
         ↓
想做物种研究 → 选择 04_Biodiversity_Analysis
         ↓
想研究气候 → 参考 05_Climate_Change_Monitoring
      ↓
建立完整研究流程 → 使用 06_Complete_Workflow
```

---

## 📚 资源统计

| 资料包 | Notebook | 脚本 | 数据集 | 页面文档 |
|------|---------|------|--------|--------|
| 01_GIS | 5 | 3 | 5 | 10 |
| 02_EarthEngine | 7 | 4 | - | 8 |
| 03_DeepForest | 6 | 5 | 1 | 8 |
| 04_Biodiversity | 6 | 5 | 3 | 8 |
| 05_Climate | 6 | 3 | - | 7 |
| 06_Workflow | - | 5 | - | 15 |
| **合计** | **30+** | **25+** | **9+** | **56+** |

---

## 🛠️ 技术栈

```
核心库：
├─ GeoPandas      (地理数据处理)
├─ Rasterio       (栅格数据处理)
├─ Google Earth Engine (遥感数据)
├─ DeepForest     (树木检测)
├─ Pangeo         (气候数据)
└─ Scikit-learn   (机器学习)

可视化：
├─ Folium         (交互式地图)
├─ Matplotlib     (静态图表)
└─ Plotly         (动态可视化)
```

---

## 📖 使用指南

### 在线查看（推荐）
1. 访问 [GitHub Pages](https://weix6194-eng.github.io/ecology-gis-resources)
2. 浏览资料包
3. 点击 "Open in Colab" 直接运行

### 本地运行
```bash
# 克隆仓库
git clone https://github.com/weix6194-eng/ecology-gis-resources.git
cd ecology-gis-resources

# 选择资料包
cd 01_GIS_Beginner_Toolkit

# 创建环境
conda env create -f environment.yml
conda activate ecology-gis

# 启动 Jupyter
jupyter notebook
```

---

## 🎓 学习路径建议

### 路径 1：完全新手
```
01_GIS (2 周) → 02_EarthEngine 基础 (1 周) → 04_Biodiversity (1 周)
```

### 路径 2：有编程基础
```
02_EarthEngine (2 周) → 03_DeepForest (3 周) → 05_Climate (2 周)
```

### 路径 3：专业研究者
```
快速浏览 01-05 → 深入 06_Workflow → 定制化学习
```

---

## 📋 核心数据源

| 数据源 | 覆盖范围 | 分辨率 | 类型 |
|------|--------|--------|------|
| Sentinel-1 | 全球 | 10m | SAR |
| Sentinel-2 | 全球 | 10-60m | 多光谱 |
| Landsat 8/9 | 全球 | 30m | 多光谱 |
| MODIS | 全球 | 250-1000m | 低分辨率 |
| GEBCO | 海洋 | 15s | 地形 |
| SRTM DEM | 全球 | 30m | 高程 |
| GBIF | 全球 | 物种 | 生物多样性 |
| iNaturalist | 全球 | 物种 | 公民科学 |

---

## 💬 获取帮助

### 资源查询
- 📖 查看 [FAQ.md](./docs/FAQ.md)
- 📺 访问 [视频教程汇总](./07_Additional_Resources/Community_Resources/YouTube_Channels.md)
- 🔗 查看 [外部链接](./07_Additional_Resources/Community_Resources/Online_Courses.md)

### 提问和建议
- 📧 提交 Issue
- 🔄 提交 Pull Request
- 💬 参考 [CONTRIBUTING.md](./CONTRIBUTING.md)

---

## 🌟 项目来源

本资源库整合了以下优质开源项目：

- [GeoPandas](https://github.com/geopandas/geopandas) - Python 地理数据处理
- [geemap](https://github.com/gee-community/geemap) - Google Earth Engine Python 包
- [DeepForest](https://github.com/weecology/DeepForest) - 树木检测深度学习
- [Pangeo](https://github.com/pangeo-data/pangeo) - 气候数据处理框架
- [Rasterio](https://github.com/rasterio/rasterio) - 栅格数据处理
- [earthengine-community](https://github.com/google/earthengine-community) - GEE 社区

---

## 📝 许可证

MIT License - 详见 [LICENSE](./LICENSE)

---

## 🙏 致谢

感谢所有开源项目贡献者和生态学社区！

---

## 📊 更新进度

- ✅ 2026-06-27: 项目初始化，完成 6 个资料包框架
- 🔄 持续更新中...

---

**最后更新**: 2026-06-27  
**维护者**: [@weix6194-eng](https://github.com/weix6194-eng)  
**反馈**: [提交 Issue](https://github.com/weix6194-eng/ecology-gis-resources/issues)
