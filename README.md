# YouTube字幕自动化处理系统

一个完整的YouTube视频字幕自动化处理系统，支持字幕下载、AI翻译和飞书文档上传。

## 功能特点

- 🎥 自动下载YouTube视频字幕
- 🤖 使用豆包AI进行专业翻译
- 📄 自动上传到飞书文档
- 🌐 提供REST API接口
- 🏥 支持医学等专业术语翻译
- ⚡ 支持异步和同步处理

## 技术栈

- Python 3.14+
- Flask - Web框架
- YouTube Transcript API - 字幕下载
- 豆包API - AI翻译
- 飞书开放API - 文档上传

## 安装

### 环境要求

- Python 3.14 或更高版本
- pip 包管理器

### 克隆项目

```bash
git clone https://github.com/yourusername/youtube-subtitle-processor.git
cd youtube-subtitle-processor
```

### 创建虚拟环境

```bash
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# 或
.venv\Scripts\activate  # Windows
```

### 安装依赖

```bash
pip install -r requirements.txt
```

## 配置

### 环境变量

复制 `.env.example` 文件为 `.env` 并填入你的配置：

```bash
cp .env.example .env
```

编辑 `.env` 文件：

```env
# 飞书应用配置
FEISHU_APP_ID=your_feishu_app_id
FEISHU_APP_SECRET=your_feishu_app_secret

# 豆包API配置
DOUBAO_API_KEY=your_doubao_api_key
```

### 获取配置信息

#### 飞书应用配置

1. 访问 [飞书开放平台](https://open.feishu.cn/)
2. 创建应用并获取 App ID 和 App Secret
3. 配置应用权限：`docx:document`、`docx:document:readonly`

#### 豆包API配置

1. 访问 [火山引擎](https://console.volcengine.com/)
2. 创建应用并获取 API Key
3. 选择模型：`doubao-1-5-pro-32k-250115`

## 使用

### 命令行使用

```bash
python youtube_to_feishu.py
```

修改脚本中的视频URL和标题：

```python
video_url = "https://www.youtube.com/watch?v=your_video_id"
title = "你的视频标题"
```

### API服务使用

#### 启动服务

```bash
python youtube_api_server.py
```

服务将在 `http://localhost:5001` 启动。

#### API接口

**健康检查**
```bash
curl http://localhost:5001/health
```

**同步处理**
```bash
curl -X POST http://localhost:5001/api/process_sync \
  -H "Content-Type: application/json" \
  -d '{
    "video_url": "https://www.youtube.com/watch?v=your_video_id",
    "title": "视频标题",
    "translate": true
  }'
```

**异步处理**
```bash
curl -X POST http://localhost:5001/api/process \
  -H "Content-Type: application/json" \
  -d '{
    "video_url": "https://www.youtube.com/watch?v=your_video_id",
    "title": "视频标题",
    "translate": true
  }'
```

### Python客户端示例

```python
import requests

# 同步处理
response = requests.post(
    'http://localhost:5001/api/process_sync',
    json={
        'video_url': 'https://www.youtube.com/watch?v=your_video_id',
        'title': '你的视频标题',
        'translate': True
    }
)

result = response.json()
if result['code'] == 0:
    print(f"处理成功！文档链接: {result['data']['doc_url']}")
else:
    print(f"处理失败: {result['message']}")
```

## 项目结构

```
youtube-subtitle-processor/
├── README.md                    # 项目说明文档
├── requirements.txt             # Python依赖包
├── .env.example              # 环境变量模板
├── .gitignore               # Git忽略文件
├── youtube_to_feishu.py      # 主处理脚本
├── youtube_api_server.py      # API服务
├── download_subtitle_api.py   # 字幕下载工具
└── subtitles/               # 字幕文件目录
```

## API文档

### 健康检查

**接口：** `GET /health`

**响应：**
```json
{
  "status": "ok",
  "service": "YouTube字幕自动化处理服务"
}
```

### 同步处理

**接口：** `POST /api/process_sync`

**请求参数：**
```json
{
  "video_url": "YouTube视频URL（必填）",
  "title": "文档标题（可选）",
  "translate": "是否翻译（可选，默认true）"
}
```

**响应：**
```json
{
  "code": 0,
  "message": "处理成功",
  "data": {
    "video_url": "视频URL",
    "title": "文档标题",
    "translate": true,
    "doc_url": "飞书文档链接"
  }
}
```

### 异步处理

**接口：** `POST /api/process`

**请求参数：** 与同步处理相同

**响应：**
```json
{
  "code": 0,
  "message": "处理任务已启动，正在后台处理中...",
  "data": {
    "video_url": "视频URL",
    "title": "文档标题",
    "translate": true
  }
}
```

## 翻译配置

项目使用专业的医学翻译专家提示词，确保翻译质量：

- 【术语精准】使用权威医学词典标准译名
- 【术语区分】区分口语化表达和专业术语
- 【准确性优先】医学术语准确性第一位
- 【长句处理】拆分医学长句
- 【逻辑保留】保留医学逻辑和数据

## 常见问题

### Q: 如何修改翻译提示词？

A: 编辑 `youtube_to_feishu.py` 文件中的 `translate_with_doubao` 函数，修改 `system` 消息内容。

### Q: 支持哪些字幕语言？

A: 目前支持英语字幕（`en`, `en-US`），可以在代码中修改 `languages` 参数添加其他语言。

### Q: 如何部署到生产环境？

A: 建议使用 Gunicorn 或 uWSGI 等 WSGI 服务器：

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5001 youtube_api_server:app
```

### Q: 处理失败怎么办？

A: 检查以下几点：
1. 环境变量是否正确配置
2. 网络连接是否正常
3. API密钥是否有效
4. 视频是否有字幕

## 贡献

欢迎提交 Issue 和 Pull Request！

## 许可证

MIT License

## 联系方式

- 项目主页：https://github.com/yourusername/youtube-subtitle-processor
- 问题反馈：https://github.com/yourusername/youtube-subtitle-processor/issues

## 致谢

- [YouTube Transcript API](https://github.com/jdepoix/youtube-transcript-api)
- [豆包AI](https://www.volcengine.com/)
- [飞书开放平台](https://open.feishu.cn/)
