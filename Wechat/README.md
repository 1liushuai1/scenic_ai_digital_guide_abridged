# AI数字人导游 - 微信小程序

基于「AI数字人智慧景区导览系统」的微信小程序端，提供语音对话、智能问答、景点导览等功能。

## 功能概览

| 功能 | 说明 |
|------|------|
| AI智能对话 | 基于大模型的景区知识问答 |
| 语音输入 | 按住说话，自动识别为文字发送 |
| 语音播报 | AI回复自动转为语音播放 |
| 景点导览 | 热门景点详细介绍 |
| 景区热力图 | 实时人流热力分布，GPS定位自动上传 |
| 聊天记录 | 历史对话查阅与管理 |
| 用户系统 | 手机号注册登录 |

## 技术栈

- **框架**: 微信小程序原生开发
- **后端API**: Django REST Framework
- **数字人服务**: Flask
- **AI模型**: LLM + Embedding
- **语音识别**: ASR服务
- **语音合成**: TTS服务

## 快速开始

### 1. 启动后端服务

```bash
cd backend && python manage.py runserver 0.0.0.0:8000
cd digital_human && python app.py
```

### 2. 配置 API 地址

编辑 `app.js` 中的 API 地址：

```javascript
globalData: {
  apiBaseUrl: 'http://localhost:8000',
  digitalHumanUrl: 'http://localhost:5000',
}
```

### 3. 打开微信开发者工具

1. 下载安装微信开发者工具
2. 新建项目 → 导入 `Wechat/` 目录
3. 设置 → 项目设置 → 勾选「不校验合法域名」（开发阶段）

## 项目结构

```
Wechat/
├── app.js                 # 应用入口 & 全局数据
├── app.json               # 应用配置
├── app.wxss               # 全局样式
├── project.config.json    # 项目配置
├── utils/
│   ├── api.js             # API 请求封装
│   ├── auth.js            # 认证工具
│   ├── util.js            # 通用工具
│   └── heatmap.js         # 热力图工具
├── pages/
│   ├── index/             # 首页
│   ├── chat/              # AI导游
│   ├── heatmap/           # 景区热力图
│   ├── login/             # 登录
│   ├── register/          # 注册
│   ├── profile/           # 个人中心
│   ├── history/           # 聊天记录
│   └── spots/             # 景点导览
└── images/                # 图标资源
```

## 开发注意事项

1. **域名配置**：正式发布前需在小程序后台配置合法域名
2. **录音权限**：小程序需要用户授权录音权限
3. **定位权限**：热力图需要用户授权位置权限
4. **AppID**：`project.config.json` 中的 `appid` 字段需填写真实AppID
5. **图标**：`images/` 下的图标建议替换为设计图
