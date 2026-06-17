# 🍽️ 尝尝咸淡 - 菜品RAG检索系统

**Rag-TasteTheFlavor** 是一个基于 RAG（Retrieval-Augmented Generation）技术的智能菜品问答系统。它利用大语言模型和向量检索技术，让您能够以自然语言的方式查询和探索海量菜谱知识。

## ✨ 功能特点

- **📚 丰富的菜谱库** — 内置大量中式菜品，涵盖荤菜、素菜、汤品、甜品、早餐、主食、水产、调料、饮品等分类
- **🔍 智能混合检索** — 结合 FAISS 向量检索与 BM25 关键词检索，通过 RRF 算法重排，提供高质量结果
- **🧠 查询理解** — 自动识别查询类型（列表/详情/一般），智能重写模糊查询
- **🏷️ 元数据过滤** — 支持按菜品分类、难度等级过滤
- **💬 交互式问答** — 支持流式输出，实时生成回答
- **📖 Markdown 结构感知** — 能理解菜谱的 Markdown 标题结构，进行精细化分块

## 🏗️ 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                    RecipeRAGSystem (main.py)                │
├──────────┬──────────┬──────────────┬────────────────────────┤
│  数据准备  │  索引构建  │   检索优化    │       生成集成          │
│  Module   │  Module  │   Module     │       Module          │
│           │          │              │                       │
│  Markdown │ FAISS    │ 混合检索      │ 查询路由 / 重写        │
│  文档加载  │ 向量存储  │ (向量+BM25)  │ 答案生成 / 流式输出     │
│  元数据提取 │          │ RRF重排      │ 分步骤指导 / 列表推荐   │
│  MD结构分块 │          │ 元数据过滤    │                       │
└──────────┴──────────┴──────────────┴────────────────────────┘
```

## 🛠️ 技术栈

| 组件          | 技术选型                              |
|---------------|---------------------------------------|
| 向量存储      | FAISS                                 |
| 嵌入模型      | BAAI/bge-small-zh-v1.5                |
| 大语言模型    | DeepSeek Chat  (通过 OpenAI 兼容接口)  |
| 检索增强      | Hybrid Search (Dense + Sparse) + RRF  |
| 文档处理      | LangChain, Markdown 结构分块          |
| 关键词检索    | BM25  (rank_bm25)                     |

## 🚀 快速开始

### 环境要求

- Python 3.10+
- 安装依赖

### 安装

```bash
# 1. 克隆仓库
git clone https://github.com/SLSS6000/Rag-TasteTheFlavor.git
cd Rag-TasteTheFlavor

# 2. 安装依赖
pip install -r requirements.txt

# 3. 配置环境变量
# 复制并修改 .env 文件，填入你的 API 密钥
echo DEEPSEEK_API_KEY=your_api_key_here > .env
```

### 使用

```bash
# 启动交互式问答
python main.py
```

启动后即可进入交互模式，您可以询问各种关于菜品的问题：

- **推荐菜品**: `"推荐几个简单的素菜"`、`"有什么甜品推荐"`
- **制作方法**: `"宫保鸡丁怎么做"`、`"红烧肉的步骤"`
- **食材查询**: `"麻婆豆腐需要什么食材"`
- **分类搜索**: `"给我推荐几个水产类的菜"`

## 📂 项目结构

```
.
├── main.py                           # 主程序入口
├── config.py                         # 系统配置
├── requirements.txt                  # Python 依赖
├── .env                              # 环境变量 (需自行创建)
├── cook/
│   └── dishes/                       # 菜谱数据
│       ├── aquatic/                  # 水产类
│       ├── breakfast/                # 早餐类
│       ├── condiment/                # 调料类
│       ├── dessert/                  # 甜品类
│       ├── drink/                    # 饮品类
│       ├── meat_dish/                # 荤菜类
│       ├── soup/                     # 汤品类
│       ├── staple/                   # 主食类
│       ├── vegetable_dish/           # 素菜类
│       └── template/                 # 模板
├── rag_modules/
│   ├── __init__.py
│   ├── data_preparation.py           # 数据加载、元数据提取、Markdown分块
│   ├── index_construction.py         # 嵌入模型初始化、向量索引构建/加载
│   ├── retrieval_optimization.py     # 混合检索、RRF重排、元数据过滤
│   └── generation_integration.py     # LLM集成、查询路由/重写、答案生成
└── vector_index/                     # (运行时生成) 向量索引缓存
```

## ⚙️ 配置说明

在 `config.py` 中可以配置以下参数：

| 参数                | 默认值                        | 说明              |
|---------------------|-------------------------------|-------------------|
| `data_path`         | `"./cook"`                   | 菜谱数据路径       |
| `index_save_path`   | `"./vector_index"`            | 向量索引保存路径   |
| `embedding_model`   | `"BAAI/bge-small-zh-v1.5"`    | 嵌入模型          |
| `llm_model`         | `"deepseek-chat"`             | 大语言模型        |
| `top_k`             | `3`                           | 检索返回结果数量   |
| `temperature`       | `0.1`                         | 生成温度          |
| `max_tokens`        | `2048`                        | 最大生成 Token 数 |

## 🧩 核心模块

### 数据准备模块 (`data_preparation.py`)
- 从 `cook/` 目录递归加载所有 `.md` 文件
- 自动提取菜品名称、分类、难度等级等元数据
- 基于 Markdown 标题结构进行智能分块

### 索引构建模块 (`index_construction.py`)
- 使用 `BAAI/bge-small-zh-v1.5` 生成文本嵌入向量
- 构建 FAISS 向量索引
- 支持索引的保存与加载

### 检索优化模块 (`retrieval_optimization.py`)
- 混合检索：结合向量检索（语义相似度）和 BM25（关键词匹配）
- 使用 RRF（Reciprocal Rank Fusion）算法重排结果
- 支持按分类、难度等元数据过滤

### 生成集成模块 (`generation_integration.py`)
- 查询路由：智能判断查询类型（列表/详情/一般）
- 查询重写：优化模糊查询以提高检索效果
- 多模式回答生成：基础回答、分步骤指导、列表推荐
- 支持流式输出

## 📜 许可证

本项目仅供个人学习和参考。
