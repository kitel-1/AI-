# 白酒行业智能投研工作流

基于 Jupyter Notebook 的自动化投研工具，输入 5 只白酒股代码，自动输出包含**综合排名、估值分位、舆情归因与 AI 结论**的完整投资简报。

## 项目亮点

- **全链路自动化**：数据采集 → 量化排名 → 估值分位 → 舆情归因 → Agent 决策 → AI 简报生成，一键运行
- **大模型深度集成**：调用 DeepSeek API 实现情感分析、投资主题智能识别与结构化研报生成
- **Agent 决策中枢**：通过提示工程引导大模型判断行业核心矛盾，驱动分析聚焦方向
- **工程化设计**：模块化阶段划分，API 异常 fallback 降级策略，确保工作流稳定运行

## 工作流架构

```
阶段1: 数据采集        →  akshare 拉取行情 + 财务数据 + 新闻标题
阶段2: 横向排名对比     →  PE/ROE/营收增速 三项排名 + 综合评分模型
Agent决策中枢          →  DeepSeek API 判断行业核心投资主题
阶段3: 估值分位分析     →  行业内部 PE 分位数 + 偏贵/合理/偏便宜 标签
阶段4: 舆情归因分析     →  DeepSeek API 情感打分 + Spearman 相关性检验
阶段5: 简报生成        →  整合全量数据 + DeepSeek API 生成 Markdown 投资简报
```

## 快速开始

### 环境要求

- Python 3.8+
- DeepSeek API Key（[申请地址](https://platform.deepseek.com/)）

### 安装依赖

```bash
pip install akshare pandas numpy scipy requests jupyter
```

### 配置 API Key

打开 `project.ipynb`，在阶段 1 的代码单元格中将 `DEEPSEEK_API_KEY` 替换为你的真实 Key：

```python
DEEPSEEK_API_KEY = "你的DeepSeek API Key"
```

### 运行

在项目目录下启动 Jupyter，按顺序运行所有单元格：

```bash
jupyter notebook project.ipynb
```

运行完成后，将在当前目录生成 `白酒行业简报_YYYYMMDD.md`。

## 输出示例

```
# 白酒行业投资简报 20260811

## 行业综合排名表
| 股票名称 | PE | PE排名 | ROE | ROE排名 | 营收增速 | 增速排名 | 综合评分 | 综合排名 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 山西汾酒 | 32.0 | 5 | 38.0 | 1 | 28.0 | 1 | 2.33 | 1 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |

## 估值速览表
...

## 舆情归因分析
...

## AI综合分析与结论
（DeepSeek 生成的结构化投资分析）
```

## 技术栈

| 类别 | 技术 |
|------|------|
| 数据采集 | akshare |
| 数据处理 | Pandas / NumPy / Scipy |
| 大模型 | DeepSeek API（Chat Completions） |
| AI 技术 | 提示工程（Prompt Engineering）/ Agent 工作流 |
| 可视化 | Matplotlib / Seaborn |
| 运行环境 | Jupyter Notebook |

## 项目结构

```
.
├── project.ipynb                # 主程序：投研工作流 Notebook
├── 白酒行业简报_YYYYMMDD.md      # 输出：自动生成的投资简报
└── README.md
```

## 许可

MIT License