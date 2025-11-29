# 安装指南

根据您的需求，我们提供 **免安装打包版** 和 **源码运行版** 两种方式。

## 📦 方式一：打包版 (推荐 Windows 用户)

无需安装 Python 或配置环境，下载即用。

1. 访问项目的 [Releases 页面](https://github.com/TouhouGleaners/danmaku-sender/releases/latest)。
2. 下载最新的 `BiliDanmakuSender.exe` 文件。
3. 双击直接运行。

## 🐍 方式二：源码运行 (开发者/Linux/Mac)

### 环境要求
*   **Python**: 3.12 或更高版本
*   **Git**: 用于克隆仓库

### 安装步骤

1. **克隆仓库**
   ```bash
   git clone https://github.com/TouhouGleaners/danmaku-sender.git
   cd danmaku-sender
   ```

2. **安装依赖**
   建议使用虚拟环境：
   ```bash
   pip install -r requirements.txt
   ```

3. **运行程序**
   ```bash
   # 从仓库根目录运行
   python run.py
   
   # 或者以模块方式运行
   python -m src.danmaku_sender
   ```