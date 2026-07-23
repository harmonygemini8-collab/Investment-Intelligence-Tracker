# Investment-Intelligence-Tracker
An automated investment ledger powered by Multi-modal AI. "Files in, reports out."

 
📺 Video Demonstration / 视频演示


https://github.com/user-attachments/assets/80efe142-f4f5-4b79-a51e-12242de19b54

"Tired of OCBC's fragmented portfolio view? I built this to scratch my own itch." 

“受够了银行 App 支离破碎的资产视图？我做这个工具是为了解决自己的对账痛点。”

🌟 Core Value / 核心价值

Many banking apps (like OCBC) provide a "Total Balance" but fail to show the full picture. It's hard to track the weighted average cost, cumulative dividends, or the full lifecycle of an asset across different currencies and product types.
IIT transforms your messy PDF confirmation slips into a professional-grade investment dashboard automatically.

许多银行 App（如 OCBC）只提供一个“总余额”，但很难看清全局。你很难追踪移动加权平均成本、累计分红，或者跨币种、跨品类资产的全生命周期流水。IIT 系统能将杂乱的 PDF 确认单自动转化为专业级的投资看板。

🛠️ Key Features / 核心功能
1. AI-Driven Automation / AI 驱动的自动化
Zero Regex / 零正则依赖:
Uses Multi-modal AI (GPT-4o/Qwen-VL) to "read" various PDF formats without fragile templates.

Smart Extraction / 智能提取: 
Automatically identifies Purchases, Sales, Dividends, and even complex Securities Conversions and Structured Product Terminations.

2. Professional Financial Logic / 专业的财务逻辑
Accurate Costing / 精准成本:
Automatically calculates Moving Weighted Average Cost (WAC) and Realized/Unrealized P&L.

Dividend Intelligence / 分红统计: 
Aggregates all passive income across USD, JPY, SGD, etc., with annual yield calculations.

Lifecycle Traceability / 生命周期追溯: 
Every transaction in the ledger is linked to its original PDF page for 100% auditability.

3. Privacy & Security / 隐私与安全
Local-First / 数据本地化:
Designed to be self-hosted on Ubuntu/Private Cloud. Your sensitive financial data stays in your "virtual room."
Encrypted Access / 加密访问: Supports SSH tunneling and Nginx reverse proxy with SSL for secure remote access.

5. Modern Experience / 现代交互
Responsive UI / 移动端适配:
Bloomberg/Cool Gray themes with full mobile support for checking your portfolio on the go.

Internationalization / 国际化:
Full support for English and Chinese.

💻 Tech Stack / 技术栈
Backend: FastAPI (Python), SQLite.
Frontend: React, Responsive Design.
AI: Multi-modal LLMs (Local or API-based).

🚀 Deployment / 部署建议
The system is optimized for Ubuntu deployment using PM2 and Nginx. 
系统已针对 Ubuntu 环境进行了优化，建议使用 PM2 进行进程管理，Nginx 作为反向代理。

🤝 Feedback & Discussion
This is a private side project currently in active development. I'd love to hear how you manage your bank statements! Feel free to open an issue for discussion.
这是一个处于活跃开发中的个人项目。我很想了解大家是如何管理银行账单的，欢迎开 Issue 讨论！
