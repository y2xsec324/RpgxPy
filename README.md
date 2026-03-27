# 安全服务综合报告平台 (Rpgx)

> 🚀 一个专为安全服务团队打造的自动化报告生成与项目管理平台，极大地提升渗透测试、风险评估、基线检测等安全服务工作的效率。

## 📖 项目简介

安全服务综合报告平台是一个基于 Vue 3 + Flask 开发的综合性安全服务管理系统。它不仅提供了项目与资产的管理功能，还深度集成了各类安全测试报告（渗透测试、基线检测、风险评估等）的自动化生成能力。平台支持自定义 Word 模板引擎，可根据安全测试数据一键导出标准化、高质量的安全报告，彻底告别繁琐的手工排版。

## ✨ 核心功能

*   **🛡️ 渗透测试管理**
    *   管理渗透测试项目及关联系统
    *   富文本漏洞编辑，支持插入复现步骤与截图
    *   **AI 漏洞检索**：集成 AI 辅助，自动填充漏洞描述、危害和修复建议
    *   一键导出《渗透测试报告》及《渗透测试操作手册》
*   **📊 风险评估与基线检测**
    *   导入漏扫工具/基线检测工具的 Excel 结果
    *   自动统计漏洞等级、数量及资产风险值
    *   一键生成《风险评估报告》和《基线检测报告》
*   **🗂️ 漏洞跟踪与资产管理**
    *   汇总多份渗透测试报告，生成统一的《漏洞跟踪表》(Excel)
    *   统一管理客户单位及其下属系统、负责人及资产台账
*   **🎣 暴露面检测与钓鱼演练**
    *   自动化分析暴露面数据并生成检查报告
    *   钓鱼演练任务下发、状态跟踪及数据统计导出
*   **📚 知识库与弱口令清单**
    *   内置漏洞知识库，支持检索及复用
    *   维护通用组件及设备的弱口令字典
*   **👥 权限与系统管理**
    *   基于 RBAC 的角色与权限控制
    *   详细的用户登录日志与操作审计

## 🛠️ 技术栈

**前端 (Frontend)**

*   Vue 3 (Composition API)
*   Vue Router 4 + Vuex 4
*   Ant Design Vue (UI 框架)
*   WangEditor / ECharts
*   Axios / Sass

**后端 (Backend)**

*   Python 3.10+
*   Flask + Flask-RESTful
*   SQLAlchemy (ORM) + SQLite / MySQL
*   DocxTemplate (Word 报告模板渲染)
*   Pandas / Openpyxl (Excel 数据处理)

## 📸 系统截图

### 1. 工作台 / 数据看板

<img width="1910" height="925" alt="image" src="https://github.com/user-attachments/assets/0f2ed334-c8c0-4da3-ac65-ae64f55dd67d" />


### 2. 渗透测试项目管理

<img width="1910" height="925" alt="image" src="https://github.com/user-attachments/assets/bd5c7687-1969-40ca-b3df-d68512a2ae23" />


### 3. 漏洞详情编辑 (支持AI)

<img width="1910" height="925" alt="image" src="https://github.com/user-attachments/assets/a9b8daae-aabb-4ba2-8265-c04d110ad9c7" />


### 4. 漏洞管理

<img width="1910" height="925" alt="image" src="https://github.com/user-attachments/assets/f8577761-cc49-4811-a4ee-d2ef62dafb46" />


### 5. 用户管理

<img width="1910" height="925" alt="image" src="https://github.com/user-attachments/assets/540883ff-6606-49d8-a843-34bbd6f9cd4a" />


## 🚀 快速开始

### 环境要求

*   Node.js >= 16.x
*   Python >= 3.10
*   (可选) 腾讯混元 AI API Key (用于 AI 漏洞助手)

### 1. 后端部署

```bash
# 进入后端目录 (若有独立目录，否则在根目录)
cd backend

# 创建虚拟环境
python -m venv venv

# 激活虚拟环境 (Windows)
venv\Scripts\activate
# 激活虚拟环境 (Linux/Mac)
# source venv/bin/activate

# 安装依赖
pip install -r requirements.txt

# 初始化数据库
flask db upgrade

# 运行后端服务 (默认端口 5000)
python app.py
```

### 2. 前端部署

```bash
# 安装依赖
npm install

# 启动开发服务器 (默认端口 8081)
npm run serve

# 构建生产版本
npm run build
```

### 3. 默认账号

*   **用户名**: admin
*   **密码**: 123456 (或根据实际初始化设定)

## 📁 目录结构

```text
├── backend/                  # 后端 Flask 代码
│   ├── models/               # 数据库模型
│   ├── routes/               # API 路由接口
│   ├── utils/                # 工具类 (报告生成, 加密, AI集成等)
│   ├── docx/                 # Word/Excel 报告模板文件
│   └── app.py                # 后端启动入口
├── src/                      # 前端 Vue 代码
│   ├── api/                  # 接口请求封装
│   ├── assets/               # 静态资源
│   ├── components/           # 公共组件 (如富文本编辑器)
│   ├── layout/               # 页面布局 (侧边栏, 顶栏)
│   ├── router/               # 路由配置
│   ├── store/                # Vuex 状态管理
│   └── views/                # 页面视图组件
├── package.json
└── README.md
```

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request 来帮助完善这个项目！

1. Fork 本仓库
2. 创建您的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启一个 Pull Request

## 📄 开源协议

本项目采用 [MIT License](LICENSE) 开源协议。
