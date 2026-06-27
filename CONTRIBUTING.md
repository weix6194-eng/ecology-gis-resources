# 贡献指南

感谢你对本项目的关注！🎉

## 我们欢迎的贡献

- 📝 改进文档和 README
- 🐛 报告 bug
- 💡 提议新功能
- 📚 添加新教程或案例
- 🔗 分享新的数据源或工具
- 🌐 翻译内容
- 💬 改进代码注释

## 提交流程

### 1. 提交 Issue

首先，请检查是否已有相关 issue。如果没有，请创建新 issue：

- 使用清晰的标题
- 提供详细的描述
- 包含相关的截图或代码
- 标上适当的标签

### 2. Fork 本仓库

```bash
git clone https://github.com/weix6194-eng/ecology-gis-resources.git
cd ecology-gis-resources
```

### 3. 创建功能分支

```bash
git checkout -b feature/your-feature-name
```

### 4. 提交更改

```bash
git add .
git commit -m "描述你的更改"
git push origin feature/your-feature-name
```

### 5. 提交 Pull Request

请确保：
- [ ] 代码有注释
- [ ] 文档已更新
- [ ] 没有格式问题
- [ ] 遵循项目风格

## 风格指南

### Markdown

- 使用 ATX 风格的标题（# 而不是 ---）
- 代码块使用语言标识（```python）
- 链接使用相对路径

### Python

```python
# PEP 8 风格
import numpy as np
from pathlib import Path

def example_function(param1, param2):
    """简要描述函数功能。
    
    Args:
        param1: 参数1说明
        param2: 参数2说明
    
    Returns:
        返回值说明
    """
    pass
```

### Jupyter Notebooks

- 每个 cell 有明确的目的
- 包含 markdown 文本说明
- 避免长的输出
- 清晰的代码注释

## 许可证

通过提交贡献，你同意你的贡献将在 MIT 许可证下发布。

---

感谢你的支持！💙
