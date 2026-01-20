# Qwen3-VL-Test

这是一个使用 Qwen3-VL 多模态模型的 Python 测试项目。该项目演示了如何加载 Qwen3-VL-2B-Instruct 模型并对图像进行描述。

## 环境要求

- **操作系统**: Windows / Linux / macOS
- **Python**: 3.12+
- **显存**: 建议至少 16GB VRAM (虽然 2B 模型可以在更低配置下运行，但推荐使用 GPU 加速)
- **CUDA**: 建议安装支持 PyTorch 的 CUDA 版本

## 安装指南

1. **克隆仓库**

   ```bash
   git clone <your-repo-url>
   cd Qwen3-VL-Test
   ```

2. **创建虚拟环境**

   ```bash
   python -m venv .venv
   # Windows
   .\.venv\Scripts\activate
   # Linux/macOS
   source .venv/bin/activate
   ```

3. **安装依赖**

   ```bash
   pip install -r requirements.txt
   ```
   
   *注意*: 由于 Qwen3-VL 是较新的模型，本项目的 `requirements.txt` 指定了从 GitHub 安装开发版的 `transformers` 库，请确保您的网络环境可以访问 GitHub。

## 配置说明

项目主要配置位于 `main.py` 文件中：

- **Model ID**: 默认为 `Qwen/Qwen3-VL-2B-Instruct`。
- **Device Map**: 设置为 `"auto"`，会自动检测 GPU。
- **输入图片**: 代码中默认使用了一个在线示例图片 URL。

如果需要修改输入图片或提示词，请直接编辑 `main.py` 中的 `messages` 列表。

## 启动应用

在激活虚拟环境后，运行以下命令启动脚本：

```bash
python main.py
```

## 测试验证

运行脚本后，程序将：
1. 下载模型权重（首次运行）。
2. 加载模型到显存。
3. 处理示例图片。
4. 输出模型对图片的描述文本。

**预期输出示例**:
```
The image displays a serene beach scene with a dog running through the shallow water...
```

## 常见问题故障排除

1. **AttributeError: 'Qwen3VLTextConfig' object has no attribute 'pad_token_id'**
   - **原因**: `transformers` 库的某些版本在加载 Qwen3 配置时存在 bug。
   - **解决**: 本项目的 `main.py` 已包含自动修复代码，会自动为配置打补丁。

2. **ImportError / ModuleNotFoundError**
   - **原因**: 依赖未正确安装。
   - **解决**: 请重新运行 `pip install -r requirements.txt`，特别是确保 `transformers` 和 `qwen-vl-utils` 安装成功。

3. **OOM (Out of Memory)**
   - **原因**: 显存不足。
   - **解决**: 尝试在 `main.py` 中将 `device_map` 设置为 `"cpu"` (速度会很慢)，或更换显存更大的设备。

4. **GitHub 连接失败**
   - **原因**: 安装 `transformers` 时无法连接 GitHub。
   - **解决**: 检查网络连接，或尝试配置代理。

## 目录结构

```
Qwen3-VL-Test/
├── main.py              # 主程序入口
├── requirements.txt     # 项目依赖列表
├── .gitignore           # Git 忽略文件配置
└── README.md            # 项目文档
```
