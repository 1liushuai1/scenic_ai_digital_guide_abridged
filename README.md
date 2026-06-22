# 灵犀智旅 — AI驱动景区智慧导览系统

> **说明**：本项目为比赛获奖作品，公开前已进行脱敏处理。
> - 删除了版权静态资源（Live2D 模型、景区图片、预生成音频），运行时可通过配置自行替换
> - 微信小程序源码未包含在内，技术架构参见 `Wechat/README.md`
> - API 密钥、真实坐标、联系方式等敏感信息已替换为占位符
> - 核心后端逻辑（RAG 管道、多模态情感融合、缓存服务等）因比赛尚未截止暂不公开，赛后将补充
> - Git 历史已重置（从原始私有仓库分离）

基于 Live2D 的智能景区导览系统，支持语音问答、知识库检索、后台管理。

## 系统架构

本系统由三个核心服务组成：Vue 3 管理后台、Django 后端 API、Flask 数字人服务（Live2D 渲染 + TTS + ASR），以及微信小程序端。

## 核心功能

- **多模态交互**：文字输入 + 语音输入，文字输出 + 语音输出
- **RAG 增强问答**：向量检索 + 关键词检索融合，流式生成回答
- **Live2D 数字人**：可切换角色，支持口型同步、情感表情驱动
- **多模态情感分析**：语音情感 + 文本情感双通道融合，实时驱动数字人表情
- **多会话管理**：会话持久化，历史查看与切换，消息反馈
- **管理后台**：知识库管理、数字人配置、数据仪表盘、分析报表
- **三级鉴权**：JWT 白名单/游客/强制三级

## 环境要求

| 依赖 | 说明 |
|------|------|
| Python 3.12+ | 后端 (Django) + 数字人 (Flask) |
| Node.js 20+ | 管理后台 (Vue 3) |
| MySQL 8.0+ | 数据持久化 |
| Redis 6.0+ | 缓存服务 |
| ffmpeg | 音频格式转换 |

## 快速开始

### 1. 克隆项目

```bash
git clone <repo-url>
cd reset_scenic_ai_digital_guide
```

### 2. 配置环境变量

在项目根目录创建 `.env` 文件（可从 `.env.example` 复制后修改）：

```bash
python -c "import secrets; print('django-insecure-' + secrets.token_urlsafe(50))"
```

将生成的密钥填入 `.env` 对应字段。

### 3. 创建 Python 虚拟环境

**Windows：**

```powershell
cd backend
py -3.12 -m venv backend_venv
backend_venv\Scripts\activate
pip install -r requirements.txt
cd ..

cd digital_human
py -3.12 -m venv digital_human_venv
digital_human_venv\Scripts\activate
pip install -r requirements.txt
cd ..
```

### 4. 安装前端依赖

```bash
cd admin_ui
npm install
cd ..
```

### 5. 初始化数据库

确保 MySQL 服务已启动，创建数据库后执行迁移：

```bash
cd backend
# 激活虚拟环境后
python manage.py migrate
cd ..
```

### 6. 下载模型和工具

```bash
cd backend
# 激活虚拟环境后
python download_models.py --all
cd ..
```

### 7. 初始化知识库

```bash
cd backend
# 激活虚拟环境后
python init_knowledge_base.py
cd ..
```

### 8. 启动 Redis

```bash
# Windows
.\redis\redis-server.exe

# Linux
sudo systemctl start redis
```

### 9. 启动全部服务

分别打开三个终端启动：

```bash
# 终端 1 - Django 后端
cd backend && python manage.py runserver 0.0.0.0:8000

# 终端 2 - Flask 数字人
cd digital_human && python app.py

# 终端 3 - Vue 前端
cd admin_ui && npm run dev
```

### 10. 访问

| 服务 | 地址 |
|------|------|
| 数字人交互 | http://localhost:5000 |
| 管理后台 | http://localhost:3000 |
| 后端 API | http://localhost:8000 |

## 项目结构

```
reset_scenic_ai_digital_guide/
├── admin_ui/                 # Vue 3 管理后台
├── Wechat/                   # 微信小程序
├── backend/                  # Django 后端
│   ├── apps/
│   │   ├── chat/             # 对话 & 会话管理
│   │   ├── users/            # 用户认证
│   │   ├── myadmin/          # 后台管理 API
│   │   └── heatmap/          # 景区热力图
│   ├── rag_service.py        # RAG 检索增强生成
│   ├── cache_service.py      # Redis 缓存服务
│   └── embedding_provider.py # 文本向量化
├── digital_human/            # Flask 数字人服务
│   ├── templates/            # HTML 页面
│   ├── app.py                # Flask 主程序
│   └── generate_greetings.py # 问候语生成
├── deploy_scripts/           # 部署辅助脚本
├── download_models.py        # 模型/工具下载
├── config.json               # 服务编排配置
├── DESIGN_DOC.md             # 项目设计文档
└── requirements.txt
```

## 技术栈

| 层级 | 技术 |
|------|------|
| 后端框架 | Django + DRF |
| 数字人服务 | Flask |
| 前端 | Vue 3 + Vite + Element Plus + ECharts |
| 2D 渲染 | Live2D Cubism 4 SDK + PIXI.js |
| 数据库 | MySQL |
| 缓存 | Redis |
| 向量库 | ChromaDB |
| LLM | DeepSeek / 兼容 API |
| 嵌入模型 | BGE 中文向量模型（本地离线） |
| 语音识别 | FunASR |
| 语音合成 | Edge-TTS / Qwen-TTS |
| 鉴权 | JWT (HS256) + 三级白名单中间件 |

详细设计文档见 [DESIGN_DOC.md](./DESIGN_DOC.md)。
