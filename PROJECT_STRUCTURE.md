# 项目文件说明

## 核心文件

### 主要脚本

- **youtube_to_feishu.py** - 主处理脚本
  - YouTube字幕下载
  - 豆包AI翻译
  - 飞书文档上传
  - 完整的处理流程

- **youtube_api_server.py** - API服务
  - Flask Web服务器
  - REST API接口
  - 支持异步和同步处理

- **download_subtitle_api.py** - 字幕下载工具
  - YouTube Transcript API集成
  - 多格式支持（TXT、SRT）

### 配置文件

- **requirements.txt** - Python依赖包
- **.env.example** - 环境变量模板
- **.gitignore** - Git忽略规则

### 文档文件

- **README.md** - 完整项目文档
- **QUICKSTART.md** - 快速开始指南
- **DEPLOYMENT.md** - 部署指南
- **LICENSE** - MIT开源许可证

## 文件功能说明

### youtube_to_feishu.py

主要功能函数：

1. `get_video_info(video_url)` - 获取视频ID
2. `download_subtitle(video_id)` - 下载字幕
3. `process_subtitle(txt_path)` - 处理字幕内容
4. `translate_with_doubao(text)` - AI翻译
5. `process_translated_content(translated_text)` - 处理翻译内容
6. `get_feishu_tenant_access_token()` - 获取飞书令牌
7. `create_feishu_document(title, blocks)` - 创建飞书文档
8. `process_youtube_to_feishu(video_url, title, translate)` - 完整流程

### youtube_api_server.py

API接口：

1. `GET /health` - 健康检查
2. `POST /api/process` - 异步处理
3. `POST /api/process_sync` - 同步处理

## 项目特点

### 技术特点

- ✅ 模块化设计
- ✅ 错误处理完善
- ✅ 日志记录详细
- ✅ 配置灵活
- ✅ API接口标准化
- ✅ 支持异步处理

### 业务特点

- 🎥 自动字幕下载
- 🤖 AI智能翻译
- 📄 飞书文档集成
- 🌐 REST API服务
- 🏥 专业术语翻译
- ⚡ 高效处理流程

## 使用流程

### 命令行使用

```bash
# 1. 配置环境变量
cp .env.example .env
# 编辑.env文件

# 2. 安装依赖
pip install -r requirements.txt

# 3. 运行脚本
python youtube_to_feishu.py
```

### API服务使用

```bash
# 1. 启动服务
python youtube_api_server.py

# 2. 测试健康检查
curl http://localhost:5001/health

# 3. 处理视频
curl -X POST http://localhost:5001/api/process_sync \
  -H "Content-Type: application/json" \
  -d '{"video_url": "...", "title": "..."}'
```

## 依赖关系

```
youtube_to_feishu.py
├── youtube-transcript-api (字幕下载)
├── requests (HTTP请求)
├── python-dotenv (环境变量)
└── 豆包API (AI翻译)

youtube_api_server.py
├── Flask (Web框架)
├── youtube_to_feishu.py (核心功能)
└── threading (异步处理)
```

## 配置说明

### 必需配置

- `FEISHU_APP_ID` - 飞书应用ID
- `FEISHU_APP_SECRET` - 飞书应用密钥
- `DOUBAO_API_KEY` - 豆包API密钥

### 可选配置

- `DOUBAO_MODEL` - 翻译模型（默认：doubao-1-5-pro-32k-250115）
- 翻译提示词 - 可在代码中自定义

## 扩展性

### 添加新功能

1. **支持更多翻译服务**

在 `translate_with_doubao` 函数中添加其他翻译API。

2. **支持更多文档平台**

创建新的 `create_xxx_document` 函数。

3. **添加数据库支持**

使用SQLite/MySQL存储处理历史。

### 自定义翻译提示词

编辑 `youtube_to_feishu.py` 中的翻译提示词：

```python
{
    "role": "system",
    "content": "你的自定义翻译提示词..."
}
```

## 性能指标

### 处理能力

- 字幕下载：~10秒/视频
- AI翻译：~2-5分钟/视频（取决于长度）
- 文档上传：~30秒/视频
- 总体处理：~3-6分钟/视频

### 资源占用

- 内存：~200-500MB
- CPU：中等（翻译时）
- 网络：~10-50MB/视频

## 安全考虑

1. **API密钥保护**
   - 使用环境变量
   - 不提交到版本控制
   - 设置文件权限

2. **输入验证**
   - URL格式验证
   - 参数类型检查
   - 长度限制

3. **错误处理**
   - 异常捕获
   - 错误日志
   - 用户友好提示

## 维护建议

### 日常维护

1. 定期更新依赖包
2. 监控API配额
3. 清理临时文件
4. 备份重要配置

### 版本更新

1. 检查依赖更新
2. 测试新版本
3. 更新文档
4. 发布新版本

## 贡献指南

欢迎贡献代码！请遵循：

1. Fork项目
2. 创建功能分支
3. 提交更改
4. 推送到分支
5. 创建Pull Request

## 许可证

本项目采用MIT许可证，允许自由使用、修改和分发。
