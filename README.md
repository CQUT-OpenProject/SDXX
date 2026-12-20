# 深度学习（双语）

> [!NOTE]
> - 推荐使用 [Miniconda](https://docs.anaconda.com/miniconda/) 管理实验环境，仓库内的 `environment.yml` 固定了课程要求的 `python=3.7.5` 等依赖。

## 目录结构

| 目录 / 文件 | 说明 |
| --- | --- |
| [`EXP/`](EXP/) | 实验一至四的代码（`code/`）与报告 PDF |
| [`EXP/report(template)/`](<EXP/report(template)/>) | 实验报告 LaTeX 模板、示例代码与素材 |
| [`CCP/report(template)/`](<CCP/report(template)/>) | 综合课程设计报告 LaTeX 模板 |
| [`environment.yml`](environment.yml) | Conda 基础环境配置（`python=3.7.5`） |

## 实验索引

| 实验 | 主题 | 产物 |
| --- | --- | --- |
| [`EXP_1`](EXP/EXP_1/) | Python 环境搭建与初步应用 | `code/`（2 个脚本）、报告 PDF |
| [`EXP_2`](EXP/EXP_2/) | PyTorch 环境搭建与初步应用 | `code/`（4 个脚本）、报告 PDF |
| [`EXP_3`](EXP/EXP_3/) | 线性回归算法实现及应用 | `code/`（3 个脚本 + `requirements.txt`）、报告 PDF |
| [`EXP_4`](EXP/EXP_4/) | 神经网络模型应用（自动求导与 MNIST 分类） | `code/`（2 个脚本 + `requirements.txt`）、报告 PDF |

## 环境配置

### 1. 创建 Conda 基础环境

```bash
cd /path/to/SDXX

# Apple Silicon 需指定 x86_64 平台以安装 Python 3.7.5
CONDA_SUBDIR=osx-64 conda create -y -p .conda/dl --file environment.yml
conda config --prefix .conda/dl --set subdir osx-64
```

如需加速下载，可在 `~/.condarc` 配置清华源（已配置可跳过）：

```yaml
channels:
  - defaults
show_channel_urls: true
default_channels:
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/r
  - https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/msys2
```

### 2. 安装实验三、四的附加依赖

激活环境后，按需安装对应目录下的 `requirements.txt`（包含 `torch==1.13.1`、`torchvision==0.14.1`、`numpy==1.21.5`、`matplotlib==3.5.3` 等）：

```bash
conda activate ./.conda/dl
pip install -r EXP/EXP_3/code/requirements.txt
pip install -r EXP/EXP_4/code/requirements.txt
```

## 报告模板

`EXP/report(template)/` 与 `CCP/report(template)/` 均可在各自目录运行 `tectonic template.tex` 编译；`EXP/report(template)/` 另附 `.latexmkrc`，也支持用 `latexmk` 调用 `xelatex` 编译。
