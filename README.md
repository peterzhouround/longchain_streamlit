🚀 LongChain-Streamlit: 企业级智能对话 Agent 平台
🔥 基于 LangChain + 通义千问 + Streamlit 构建的下一代交互式 AI 助手
🔗 开箱即用的多轮对话记忆 + 可视化 Web 界面 + 企业级安全部署
🎯 专为开发者、产品经理和 AI 爱好者打造的低代码对话系统
✨ 核心特性

功能	                描述
🧠 智能上下文记忆	  基于 LangChain ConversationChain 实现完整对话上下文管理，支持无限轮次记忆
🎨 现代化 Web UI	    基于 Streamlit 构建的响应式聊天界面，支持 Markdown 渲染、加载动画和消息历史
🔌 大模型无缝集成	  原生对接阿里云通义千问（Qwen）系列模型，支持 API Key 管理和环境变量隔离
🛡️ 工程化最佳实践	  虚拟环境隔离、.gitignore 规范、代码模块化设计，可直接用于生产环境
🚀 一键部署	        兼容 WSL / Linux /macOS，一行命令启动服务，无需复杂配置
🛠️ 技术栈
核心框架: LangChain 0.1.x (对话链 + 记忆管理)
前端界面: Streamlit (Python 原生 Web 框架)
大模型: 阿里云通义千问 (Qwen-Max / Qwen-Plus)
开发环境: Python 3.12 + WSL2 + VS Code
版本控制: Git + GitHub (SSH 安全传输)
🚀 快速开始
1. 环境准备
bash
运行
# 克隆项目
git clone git@github.com:peterzhouround/longchain_streamlit.git
cd longchain_streamlit

# 创建虚拟环境
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scripts\activate    # Windows

# 安装依赖
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
2. 配置 API Key
在项目根目录创建 .env 文件（切勿提交至 GitHub）：
env
DASHSCOPE_API_KEY=sk-xxxxxxxxxxxxxxxxxxxxxxxx
3. 启动服务
bash
运行
streamlit run chatbox.py
访问 http://localhost:8501 即可开始对话！
📁 项目结构
plaintext
longchain_streamlit/
├── chatbox.py              # Streamlit 主界面 + 对话逻辑
├── longchain_001.py        # LangChain 核心对话链封装
├── .gitignore              # Git 忽略文件（虚拟环境、密钥等）
├── requirements.txt        # 依赖清单
└── README.md               # 项目说明文档

📄 License
MIT License © 2026 peterzhouround
🙌 贡献
欢迎提交 Issue 和 Pull Request！让我们一起打造更强大的 AI 对话系统！
