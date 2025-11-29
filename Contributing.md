# 贡献指南

我们非常欢迎社区的贡献！在提交代码前，请阅读以下规范。

## 🐛 报告 Bug

请通过 [Issue](https://github.com/TouhouGleaners/danmaku-sender/issues) 报告 Bug，并包含：
*   **复现步骤**：如何一步步触发 Bug。
*   **期望行为**：理论上应该发生什么。
*   **环境信息**：操作系统、Python 版本等。

## 🛠️ 本地开发设置

1. Clone 仓库：
    ```bash
    git clone https://github.com/TouhouGleaners/danmaku-sender.git
    ```
2. 安装依赖：
    ```bash
    pip install -r requirements.txt
    ```

## 📝 代码风格

*   遵循 **PEP 8** 风格。
*   虽然目前是非强制的，但建议使用 `black` 或 `flake8` 格式化代码。

## 💾 Commit 消息规范

请遵循 [Conventional Commits](https://www.conventionalcommits.org/)：

*   `feat`: 新增功能
*   `fix`: 修复 Bug
*   `docs`: 仅修改文档
*   `style`: 格式修改（不影响逻辑）
*   `refactor`: 代码重构

**示例**: 
> `feat: Add login session persistence`

---
感谢您的贡献！