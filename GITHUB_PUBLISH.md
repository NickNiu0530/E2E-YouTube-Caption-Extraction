# GitHub发布指南

本指南将帮助你将YouTube字幕自动化处理系统发布到GitHub。

## 前置准备

### 1. 检查项目文件

确保你的项目包含以下文件：

```
youtube-subtitle-processor/
├── README.md                    # ✅ 已创建
├── QUICKSTART.md                # ✅ 已创建
├── DEPLOYMENT.md               # ✅ 已创建
├── PROJECT_STRUCTURE.md         # ✅ 已创建
├── requirements.txt             # ✅ 已创建
├── .env.example              # ✅ 已创建
├── .gitignore               # ✅ 已创建
├── LICENSE                  # ✅ 已创建
├── youtube_to_feishu.py      # ✅ 已存在
├── youtube_api_server.py      # ✅ 已创建
└── download_subtitle_api.py   # ✅ 已存在
```

### 2. 清理敏感信息

确保没有敏感信息在代码中：

```bash
# 检查.env文件
cat .env

# 确保只有.env.example被提交
git status
```

## 步骤1：创建GitHub仓库

### 1.1 登录GitHub

访问 [GitHub](https://github.com/) 并登录。

### 1.2 创建新仓库

1. 点击右上角的 "+" 按钮
2. 选择 "New repository"
3. 填写仓库信息：
   - Repository name: `youtube-subtitle-processor`
   - Description: `YouTube视频字幕自动化处理系统，支持AI翻译和飞书文档上传`
   - Public/Private: 选择 Public（开源项目）
   - Initialize with: 选择 "Add a README file"（可选）

4. 点击 "Create repository"

### 1.3 获取仓库地址

创建成功后，复制仓库地址：
```
https://github.com/yourusername/youtube-subtitle-processor.git
```

## 步骤2：初始化本地Git仓库

### 2.1 初始化Git

```bash
cd /Users/kanyun/Desktop/高频词
git init
```

### 2.2 添加所有文件

```bash
git add .
```

### 2.3 检查状态

```bash
git status
```

预期输出：
```
On branch master
No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
        QUICKSTART.md
        ...
```

### 2.4 提交更改

```bash
git commit -m "Initial commit: YouTube字幕自动化处理系统"
```

## 步骤3：连接远程仓库

### 3.1 添加远程仓库

```bash
git remote add origin https://github.com/yourusername/youtube-subtitle-processor.git
```

### 3.2 验证远程仓库

```bash
git remote -v
```

预期输出：
```
origin  https://github.com/yourusername/youtube-subtitle-processor.git (fetch)
origin  https://github.com/yourusername/youtube-subtitle-processor.git (push)
```

## 步骤4：推送到GitHub

### 4.1 设置主分支

```bash
git branch -M main
```

### 4.2 推送到GitHub

```bash
git push -u origin main
```

首次推送可能需要GitHub认证：
- 用户名：你的GitHub用户名
- 密码：使用Personal Access Token（推荐）

### 4.3 获取Personal Access Token

1. 访问 GitHub Settings
2. 选择 "Developer settings"
3. 点击 "Personal access tokens"
4. 点击 "Generate new token"
5. 选择权限：`repo`（完整仓库访问权限）
6. 生成并复制token

## 步骤5：验证发布

### 5.1 访问仓库

打开浏览器访问：
```
https://github.com/yourusername/youtube-subtitle-processor
```

### 5.2 检查文件

确认所有文件都已上传：
- README.md
- requirements.txt
- .env.example
- LICENSE
- 所有Python脚本

## 步骤6：添加项目标签

### 6.1 创建标签

```bash
git tag -a v1.0.0 -m "第一个正式版本"
```

### 6.2 推送标签

```bash
git push origin v1.0.0
```

### 6.3 创建Release

1. 在GitHub仓库页面点击 "Releases"
2. 点击 "Create a new release"
3. 选择标签：v1.0.0
4. 填写Release信息
5. 点击 "Publish release"

## 步骤7：优化仓库

### 7.1 添加Topics

在仓库页面添加相关标签：
- `youtube`
- `subtitle`
- `translation`
- `feishu`
- `python`
- `flask`
- `ai`
- `automation`

### 7.2 设置仓库描述

在仓库设置中：
- 添加详细描述
- 设置项目网站（如果有）
- 添加相关链接

### 7.3 启用Issues

确保Issues功能已启用，方便用户反馈问题。

### 7.4 添加License

确认LICENSE文件已正确显示在仓库中。

## 步骤8：创建GitHub Actions（可选）

### 8.1 创建工作流

创建 `.github/workflows/ci.yml`：

```yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.14'
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
    
    - name: Run tests
      run: |
        python -m pytest tests/
```

### 8.2 提交工作流

```bash
git add .github/workflows/ci.yml
git commit -m "Add CI workflow"
git push
```

## 步骤9：添加徽章（可选）

在README.md中添加项目徽章：

```markdown
![Python Version](https://img.shields.io/badge/python-3.14-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![GitHub Stars](https://img.shields.io/github/stars/yourusername/youtube-subtitle-processor.svg)
![GitHub Issues](https://img.shields.io/github/issues/yourusername/youtube-subtitle-processor.svg)
```

## 步骤10：推广项目

### 10.1 分享到社交媒体

- Twitter/X
- LinkedIn
- Reddit
- 技术论坛

### 10.2 提交到目录

- [Awesome Python](https://github.com/vinta/awesome-python)
- [GitHub Trending](https://github.com/trending/python)
- 相关技术社区

### 10.3 写技术博客

发布项目介绍和使用教程。

## 维护指南

### 日常维护

1. **处理Issues**
   - 及时回复用户问题
   - 标记和分类问题
   - 定期清理已解决的问题

2. **合并Pull Requests**
   - 代码审查
   - 测试更改
   - 及时合并

3. **更新文档**
   - 根据用户反馈更新
   - 添加新功能说明
   - 修正错误信息

4. **发布新版本**
   - 遵循语义化版本
   - 更新CHANGELOG
   - 创建Release

### 版本管理

使用语义化版本号：
- MAJOR.MINOR.PATCH
- MAJOR：不兼容的API更改
- MINOR：向后兼容的功能新增
- PATCH：向后兼容的问题修正

## 常见问题

### Q: 推送失败怎么办？

A: 检查以下几点：
1. 网络连接是否正常
2. GitHub用户名和密码是否正确
3. 是否使用了Personal Access Token
4. 远程仓库地址是否正确

### Q: 如何删除敏感信息？

A: 使用git filter-branch或BFG：

```bash
# 删除.env文件历史
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch .env" \
  --prune-empty --tag-name-filter cat -- --all

# 强制推送
git push origin --force --all
```

### Q: 如何重置仓库？

A: 删除.git目录重新初始化：

```bash
rm -rf .git
git init
git add .
git commit -m "Fresh start"
```

## 总结

完成以上步骤后，你的YouTube字幕自动化处理系统就成功发布到GitHub了！

**关键要点：**
- ✅ 完整的项目文档
- ✅ 清晰的安装指南
- ✅ 开源许可证
- ✅ 标准化的项目结构
- ✅ 专业的README

**下一步：**
- 🌟 给项目加星
- 🐛 报告问题
- 💡 提交改进建议
- 🤝 贡献代码

祝你的开源项目成功！🎉
