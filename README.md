# GPT-SoVITS-v2pro-TTS-Adapter
适配 NVIDIA 50 系显卡，修复 Luna 翻译器 API 对接问题的 GPT-SoVITS-v2pro TTS 接口补丁

---

## 📌 解决的问题
1.  **50 系显卡适配**：修复了 GPT-SoVITS-v2pro 在 NVIDIA RTX 50 系列显卡上运行 TTS 接口时的兼容性问题。
2.  **Luna API 对接修复**：修正了与 Luna 翻译器语言 API 的接口调用逻辑，解决了连接失败和参数不匹配的问题。
3.  **一键启动**：提供批处理脚本，可直接启动 TTS 推理接口，无需启动训练模块，简化部署流程。

---

## 📋 环境要求
-   **系统**：Windows 10/11
-   **显卡**：NVIDIA RTX 50 系列（建议驱动版本 ≥ 550）
-   **Python**：3.9 ~ 3.11
-   **依赖**：需先完成原版 GPT-SoVITS-v2pro 的环境配置（PyTorch、transformers 等）
-   **其他**：Luna 翻译器 API 密钥（需自行申请）

---

## 🚀 使用步骤

### 1. 准备工作
1.  克隆或下载原版 GPT-SoVITS-v2pro 项目，并完成环境配置和模型下载。
    ```bash
    git clone https://github.com/RVC-Boss/GPT-SoVITS.git
    ```

### 2. 部署补丁
1.  备份原版项目根目录下的 `api.py` 文件（重命名为 `api_original.py`）。
2.  将本项目中的 `api_50series_luna_fix.py` 复制到原版项目根目录，并**重命名为 `api.py`**。
3.  将本项目中的 `translator.bat` 复制到原版项目根目录。

### 3. 启动接口
1.  双击运行 `translator.bat` 脚本。
2.  等待终端显示接口启动成功的提示（如 `TTS API running on http://127.0.0.1:9880`）。
3.  使用 Luna 翻译器或其他客户端向该地址发送 TTS 请求。

---

## 📁 文件说明
-   `api_50series_luna_fix.py`：核心适配文件，基于原版 `api.py` 修改，包含 50 系显卡适配和 Luna API 修复代码。
-   `translator.bat`：一键启动脚本，用于快速启动 TTS 接口，检查 Python 环境并执行 `api.py`。

---

## ⚠️ 注意事项
-   本补丁仅修改 TTS 接口相关代码，不影响原版项目的训练功能。
-   请妥善保管你的 Luna API 密钥，不要硬编码在代码中或泄露给他人。
-   如果接口启动失败，请检查 Python 环境、显卡驱动和模型路径是否正确。

---

## 🙏 致谢
本项目基于 [GPT-SoVITS-v2pro](https://github.com/RVC-Boss/GPT-SoVITS) 开发，感谢原作者的开源贡献。
还有B站綾儀梨子木大佬一键启动文件的贡献，BV1naubz4EdQ，如有侵权请联系删除
---