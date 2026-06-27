# 🗺️ GIS 初学者工具包

**Python 地理空间数据处理快速入门**

> 从零开始学习地理信息系统（GIS），不需要编程基础。3 周内掌握核心技能。

---

## 📖 目录

1. [快速开始](./01_快速开始.md)
2. [环境配置](./02_环境配置.md)
3. [基础概念](./03_基础概念.md)
4. [Notebook 教程](./notebooks/)
5. [常见问题](./FAQ.md)
6. [术语表](./Glossary.md)
7. [快速参考](./Quick_Reference.md)

---

## 🎯 学习目标

完成本资料包后，你将能够：

✅ 安装和配置 Python GIS 环境  
✅ 读取和处理地理空间数据（向量和栅格）  
✅ 执行空间操作（缓冲、相交、合并等）  
✅ 创建专业的地理信息图  
✅ 进行基础的地理分析  
✅ 导出结果为标准格式  

---

## 🚀 快速开始（5 分钟）

### 方式 1：在线运行（推荐）

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/weix6194-eng/ecology-gis-resources/blob/main/01_GIS_Beginner_Toolkit/notebooks/01_Introduction_to_GeoPandas.ipynb)

点击上方链接直接在浏览器运行，无需安装任何软件。

### 方式 2：本地运行

```bash
# 1. 克隆仓库
git clone https://github.com/weix6194-eng/ecology-gis-resources.git
cd ecology-gis-resources/01_GIS_Beginner_Toolkit

# 2. 创建环境
conda env create -f environment.yml
conda activate gis-beginner

# 3. 启动 Jupyter
jupyter notebook

# 4. 打开 notebooks/01_Introduction_to_GeoPandas.ipynb
```

---

## 📚 Notebook 教程

### 第 1 周：基础

| Notebook | 主题 | 时长 | 难度 |
|----------|------|------|------|
| [01_Introduction_to_GeoPandas.ipynb](./notebooks/01_Introduction_to_GeoPandas.ipynb) | GeoPandas 基础 | 1h | ⭐ |
| [02_Spatial_Operations.ipynb](./notebooks/02_Spatial_Operations.ipynb) | 空间操作 | 1.5h | ⭐⭐ |

### 第 2 周：应用

| Notebook | 主题 | 时长 | 难度 |
|----------|------|------|------|
| [03_Visualization.ipynb](./notebooks/03_Visualization.ipynb) | 地图制图 | 1h | ⭐⭐ |
| [04_Data_Import_Export.ipynb](./notebooks/04_Data_Import_Export.ipynb) | 数据导入导出 | 1h | ⭐ |

### 第 3 周：实战

| Notebook | 主题 | 时长 | 难度 |
|----------|------|------|------|
| [05_Real_World_Examples.ipynb](./notebooks/05_Real_World_Examples.ipynb) | 真实案例 | 2h | ⭐⭐⭐ |

---

## 💻 核心工具

### 主要库

```python
import geopandas as gpd          # 地理数据处理
import pandas as pd              # 数据分析
import shapely                   # 几何对象
import matplotlib.pyplot as plt  # 可视化
import folium                    # 交互式地图
```

### 常用操作速查

```python
# 读取数据
gdf = gpd.read_file('data.shp')

# 显示属性
print(gdf.head())

# 空间操作
buffer = gdf.buffer(100)         # 缓冲
intersect = gdf.intersection()   # 相交

# 可视化
gdf.plot()
plt.show()
```

详见 [Quick_Reference.md](./Quick_Reference.md)

---

## 📂 文件结构

```
01_GIS_Beginner_Toolkit/
├── README.md                          # 本文件
├── 01_快速开始.md                      # 快速入门指南
├── 02_环境配置.md                      # 详细配置说明
├── 03_基础概念.md                      # GIS 基本概念
├── notebooks/
│   ├── 01_Introduction_to_GeoPandas.ipynb
│   ├── 02_Spatial_Operations.ipynb
│   ├── 03_Visualization.ipynb
│   ├── 04_Data_Import_Export.ipynb
│   └── 05_Real_World_Examples.ipynb
├── scripts/
│   ├── setup_env.sh              # 环境配置脚本
│   ├── common_tasks.py           # 常用函数
│   └── data_processing_template.py
├── data/
│   ├── nyc_boroughs.shp          # 样本数据
│   ├── world_boundaries.geojson
│   └── sample_vegetation_data.csv
├── FAQ.md                         # 常见问题
├── Glossary.md                    # 术语表
└── Quick_Reference.md             # 快速参考
```

---

## 🎓 推荐学习路线

### 如果你有编程基础
```
快速阅读基础概念 (30min)
     ↓
直接运行 Notebook 1-2 (2h)
     ↓
自己写小脚本实践 (1h)
     ↓
 Notebook 3-5 进阶学习 (4h)
```

### 如果你是完全新手
```
详细学习基础概念 (2h)
     ↓
跟着视频看 Notebook 1 (1.5h)
     ↓
自己在本地运行 (1h)
     ↓
逐步进入 Notebook 2-5 (1h/个)
```

---

## 📊 示例项目

### 项目 1：绘制你的城市地图
```python
# 获取城市边界
from geodatasets import get_path
city = gpd.read_file(get_path('naturalearth_lowres'))
city_data = city[city['name'] == 'China']

# 绘制地图
ax = city_data.plot(figsize=(10, 10))
plt.title('China Administrative Boundary')
plt.show()
```

### 项目 2：计算植被覆盖率
详见 [05_Real_World_Examples.ipynb](./notebooks/05_Real_World_Examples.ipynb)

---

## 🔗 相关资源

- [GeoPandas 官方文档](https://geopandas.org/)
- [Python for Geospatial Analysis](https://www.udemy.com/course/python-for-geospatial-analysis/)
- [GIS Stack Exchange](https://gis.stackexchange.com/)
- [Shapely 文档](https://shapely.readthedocs.io/)

---

## ✅ 检查清单

完成本资料包时检查：

- [ ] 安装所有必要的软件
- [ ] 成功运行 Notebook 1-5
- [ ] 理解 GIS 基本概念
- [ ] 能够执行基本的空间操作
- [ ] 能够创建和导出地图
- [ ] 完成至少 1 个小项目

---

## 💬 获取帮助

- 📖 查看 [FAQ.md](./FAQ.md)
- 🐛 报告问题到 [GitHub Issues](https://github.com/weix6194-eng/ecology-gis-resources/issues)
- 💬 参考术语表 [Glossary.md](./Glossary.md)

---

**准备好了吗？让我们开始吧！** 🚀

[→ 快速开始 01_快速开始.md](./01_快速开始.md)
