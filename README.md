🚀 longchain_streamlit
🔥 基于 LangChain + 通义千问 + Streamlit 构建的企业级智能对话 Agent
🎯 开箱即用 | 上下文记忆 | 可视化交互界面 | 大模型无缝对接

项目介绍
本项目是一款高性能、模块化、轻量化的 AI 智能对话系统，基于主流大模型开发框架 LangChain 构建，集成阿里云通义千问大模型，搭配 Streamlit 现代化 Web 交互界面，实现了带上下文记忆的多轮智能对话能力。
无需复杂配置，一键启动，即可拥有专属 AI 助手，支持学习、开发、办公等全场景应用。

核心功能
✅ 完整上下文对话记忆（无限轮次对话）
✅ 极简美观的 Web 可视化聊天界面
✅ 原生对接通义千问大模型（Qwen-Max）
✅ 虚拟环境隔离，工程化规范开发
✅ 支持本地快速部署，零门槛运行
✅ 代码模块化，易扩展、易维护

技术栈
核心框架：LangChain 0.1.20（稳定生产版）
前端界面：Streamlit
大模型：阿里云通义千问
开发环境：Python 3.12 + WSL2
部署方式：本地一键启动
快速启动
克隆项目
git clone git@github.com:peterzhouround/longchain_streamlit.git
cd longchain_streamlit

激活虚拟环境
source .venv/bin/activate
启动项目
streamlit run chatbox.py
项目结构
chatbox.py # Streamlit 主程序（Web 界面）
longchain_001.py # LangChain 核心对话逻辑
requirements.txt # 项目依赖
.gitignore # 安全忽略配置

📄 License
MIT License © 2026 peterzhouround
🙌 贡献
欢迎提交 Issue 和 Pull Request！让我们一起打造更强大的 AI 对话系统！
