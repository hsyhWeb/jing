# 文档智能处理系统

基于 LangChain 框架和大模型 API 的文档智能处理系统，支持从 PDF、Word、图片中提取表格数据并导出为 Excel 格式。

## 🎯 功能特性

- ✅ **多格式支持**: PDF、Word (docx/doc)、图片 (jpg/png/bmp/tif/tiff/gif)
- ✅ **智能表格提取**: 基于大模型的智能表格识别与提取
- ✅ ** OCR**: 使用 deepseek-ocr 模型，无需安装 Tesseract ⭐
- ✅ **文件夹批量处理**: 自动处理文件夹中的所有文档和图片
- ✅ **递归处理**: 支持递归处理子文件夹
- ✅ **Excel 导出**: 支持多种导出模式和样式定制
- ✅ **可配置提示词**: 支持自定义业务专属提示词
- ✅ **完整 API 集成**: 对话补全 + 文件上传 + OCR 识别

## 📦 系统架构

```
Data_Extraction/
├── src/                          # 源代码目录
│   ├── llm/                      # 大模型集成模块
│   │   └── siliconflow_llm.py   #  API 封装
│   ├── parsers/                  # 文件解析模块
│   │   ├── pdf_parser.py        # PDF 解析器
│   │   ├── word_parser.py       # Word 解析器
│   │   └── image_parser.py      # 图片解析器（ OCR）
│   ├── extractors/               # 表格提取模块
│   ├── exporters/                # 导出模块
│   └── document_processor.py     # 核心处理器
├── config/                       # 配置目录
│   └── prompts.json             # 提示词配置
├── main.py                       # 命令行入口
├── examples.py                   # 编程接口示例
├── folder_processing_examples.py # 文件夹处理示例
├── siliconflow_ocr_examples.py  # OCR 使用示例
└── 文档...
```

## 🚀 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

**注意**: 无需安装 Tesseract OCR，系统使用 deepseek-ocr 模型！

### 2. 配置环境变量

```bash
cp .env.example .env
# 编辑 .env 文件，填写 SILICONFLOW_API_KEY
```

```env
SILICONFLOW_API_KEY=your_api_key_here
SILICONFLOW_API_BASE=https://api.siliconflow.cn/v1
SILICONFLOW_MODEL=Qwen/Qwen2.5-7B-Instruct
```

### 3. 快速验证

```bash
python quickstart.py
```

## 💡 使用方法

### 命令行模式

#### 1. 处理单个文件
```bash
python main.py input.pdf -o output.xlsx
```

#### 2. 处理图片（自动使用 OCR）⭐
```bash
python main.py image.png -o output.xlsx
```

#### 3. 处理文件夹
```bash
# 处理文件夹中的所有文件
python main.py /path/to/folder --folder -d output_dir

# 递归处理子文件夹
python main.py /path/to/folder --folder --recursive -d output_dir
```

#### 4. 批量处理
```bash
python main.py file1.pdf file2.docx file3.png -d output_dir
```

### 编程接口模式

#### 处理单个文件
```python
from src import DocumentProcessor

processor = DocumentProcessor()

result = processor.process_file(
    file_path='input.pdf',
    output_path='output.xlsx'
)
```

#### 处理图片（自动使用 OCR）⭐
```python
processor = DocumentProcessor()

# 无需任何额外配置，自动使用 deepseek-ocr
result = processor.process_file(
    file_path='table_image.png',
    output_path='output.xlsx'
)

print(f"OCR 方法: {result['ocr_method']}")  # siliconflow_deepseek_ocr
```

#### 处理文件夹
```python
result = processor.process_folder(
    folder_path='documents',
    output_dir='output',
    recursive=False
)

if result['success']:
    print(f"找到文件: {result['files_found']} 个")
    print(f"成功处理: {result['files_success']} 个")
    print(f"提取表格: {result['total_tables_extracted']} 个")
```

更多示例请查看：
- `examples.py` - 文档处理示例
- `folder_processing_examples.py` - 文件夹处理示例
- `siliconflow_ocr_examples.py` - OCR 使用示例

## 🔧 核心功能

### 1.  OCR（无需安装 Tesseract）⭐

系统默认使用 deepseek-ocr 模型进行图片 OCR 识别：

**优势**：
- ✅ 无需安装本地 Tesseract OCR
- ✅ 识别准确率更高
- ✅ 支持复杂表格和多语言
- ✅ 自动处理图片预处理
- ✅ 统一的 API 调用方式

**使用方法**：
```python
# 默认配置，自动使用 OCR
processor = DocumentProcessor()

# 处理图片
result = processor.process_file('image.png')
```

### 2. 文件夹批量处理

支持选择文件夹后自动处理其中的所有文档和图片：

```bash
# 处理文件夹
python main.py ./documents --folder -d ./output

# 递归处理
python main.py ./documents --folder --recursive -d ./output
```

### 3. 智能表格提取

支持两种提取模式：
- **结构化提取**: 直接从 PDF/Word 提取表格
- **智能提取**: 使用大模型从 OCR 文本中提取表格

### 4. 可配置提示词

通过 `config/prompts.json` 自定义业务提示词。

## 📚 文档

- **[README.md](README.md)** - 项目概述和快速开始
- **[API_DOCUMENTATION.md](API_DOCUMENTATION.md)** - 详细 API 接口文档
- **[SILICONFLOW_API_GUIDE.md](SILICONFLOW_API_GUIDE.md)** -  API 集成指南
- **[DEPLOYMENT.md](DEPLOYMENT.md)** - 部署指南
- **[PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md)** - 项目结构说明

## 🆕 最新更新

### v1.2.0 - 完全移除 Tesseract 依赖

**重大更新**：
1. ✅ **移除 pytesseract 依赖** - 不再需要安装 Tesseract OCR
2. ✅ **默认使用 deepseek-ocr** - 更高的识别准确率
3. ✅ **简化安装流程** - 只需配置 API Key 即可使用
4. ✅ **统一 OCR 接口** - 所有图片处理自动使用 OCR

**迁移说明**：
- 旧版本需要安装 Tesseract OCR
- 新版本无需任何本地 OCR 安装
- API 接口保持兼容，无需修改代码

## 🔍 功能对比

| 功能 | v1.2.0（当前） | v1.1.0（旧版） |
|------|--------------|--------------|
| PDF 解析 | ✅ | ✅ |
| Word 解析 | ✅ | ✅ |
| 图片 OCR | ✅  | ⚠️ Tesseract |
| 安装要求 | ✅ 仅需 pip | ❌ 需要 Tesseract |
| OCR 准确率 | ✅ 更高 | ⚠️ 一般 |
| 复杂表格 | ✅ 支持良好 | ⚠️ 支持有限 |

## ⚙️ 技术栈

- **LangChain**: 大模型应用框架
- ****: 大模型 API 服务
  - 对话模型: Qwen/Qwen2.5-7B-Instruct
  - OCR 模型: deepseek-ai/deepseek-ocr ⭐
- **pdfplumber**: PDF 解析
- **python-docx**: Word 文档解析
- **Pillow**: 图片处理
- **openpyxl**: Excel 文件操作
- **pandas**: 数据处理

## 📋 依赖说明

**已移除的依赖**：
- ~~pytesseract~~ - 不再需要
- ~~Tesseract OCR~~ - 不再需要安装

**当前依赖**：
```
langchain
python-docx
PyPDF2
pdfplumber
Pillow
openpyxl
pandas
python-dotenv
requests
```

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License

## 📞 联系方式

如有问题或建议，请联系开发团队。

---

## 💡 常见问题

### Q: 还需要安装 Tesseract OCR 吗？
**A**: 不需要！系统已完全使用 deepseek-ocr 模型，无需安装任何本地 OCR 软件。

### Q: OCR 识别准确率如何？
**A**:  deepseek-ocr 模型的识别准确率显著高于传统 Tesseract，特别是在复杂表格和多语言场景下。

### Q: 如何处理图片文件？
**A**: 直接使用 `python main.py image.png -o output.xlsx`，系统会自动调用 OCR 进行识别。

### Q: 支持哪些图片格式？
**A**: 支持 .jpg, .jpeg, .png, .bmp, .tif, .tiff, .gif 等常见格式。

### Q: OCR 识别需要额外费用吗？
**A**: 使用 API 会产生调用费用，具体请参考官方定价。

1) 按文件夹批量文档数据提取（第一阶段：文档/图片 → Markdown）
python main.py "你的输入文件夹路径" --folder --recursive --format markdown -d "output_dir"

2) 按文件夹批量 Markdown 插入模板 Excel（第二阶段：Markdown → 模板）
python main.py "output_dir" --markdown-to-template --template "config/试油地质总结报告.xlsx" --template-output "output/试油汇总.xlsx"

示例命令（默认断点续跑开启）
python main.py "F:\单井资料筛选" --well-batch-to-template --recursive -d "output_dir" --template "config/试油地质总结报告.xlsx" --template-output "output/试油汇总.xlsx" --workers 8 --well-workers 4
示例命令（强制从头跑，不读进度）
python main.py "F:\单井资料筛选" --well-batch-to-template --recursive -d "output_dir" --template "config/试油地质总结报告.xlsx" --template-output "output/试油汇总.xlsx" --workers 8 --well-workers 4 --no-resume
在井号批处理模式下加这个参数，会先删除进度文件，再开始跑：
python main.py "F:\单井资料筛选" --well-batch-to-template --recursive -d "output_dir" --template "config/试油地质总结报告.xlsx" --template-output "output/试油汇总.xlsx" --workers 8 --well-workers 4 --reset-resume
执行对账补齐并增量填表
python main.py "F:\单井资料筛选" --reconcile-and-fill --recursive -d "output_dir" --markdown-root "output_dir" --template "config/试油地质总结报告.xlsx" --template-output "output/试油汇总.xlsx" --workers 8 --well-workers 4"# jing" 
"# jing" 
