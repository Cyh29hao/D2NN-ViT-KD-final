# Ver11r 易复现包 · 完整资产历史归档

> **新用户推荐从 [Ver11r Reproducible](https://github.com/Cyh29hao/D2NN-ViT-KD-Ver11r-Reproducible) 开始。** 它提供相同研究路线的轻量源码、下载脚本、运行说明及小样本验证证据。本仓库是保留数据与权重路径的完整资产快照，体积较大；原始训练文件保持不变。
>
> **结果口径：** 历史 v11 路线记录的最佳准确率约为 67%。这里的烟测与 CPU 小样本诊断只验证链路；完整训练结果须另行在 GPU 上复现。

本文件夹是 Ver11r 的独立复现版。它把 notebook、requirements、CIFAR-10 解压数据、MNIST 示例数据位置、ViT-B/16 本地权重 cache、输出目录说明放在同一个目录里，避免依赖父目录或旧工程路径。

## Quick run

在本文件夹中启动 Jupyter / VS Code notebook，然后打开：

```text
ver11r_easy_reproduce.ipynb
```

先运行第 0 段 requirements / 路径自检，再从头顺序运行。

如果只想确认能跑通，用 PowerShell 先设置烟测参数：

```powershell
$env:KD_STAGE_A_EPOCHS='1'
$env:KD_STAGE_B_EPOCHS='1'
$env:KD_RUN_STAGE_C='0'
$env:KD_STAGE_C_EPOCHS='0'
```

正式复现时清掉这些环境变量，使用 notebook 默认配置：

```powershell
Remove-Item Env:KD_STAGE_A_EPOCHS -ErrorAction SilentlyContinue
Remove-Item Env:KD_STAGE_B_EPOCHS -ErrorAction SilentlyContinue
Remove-Item Env:KD_RUN_STAGE_C -ErrorAction SilentlyContinue
Remove-Item Env:KD_STAGE_C_EPOCHS -ErrorAction SilentlyContinue
```

也可以直接运行随包烟测脚本：

```powershell
python .\run_smoke_test.py
```

它会自动使用 2 张训练样本、2 张测试样本，Stage A/B 各跑 1 个 epoch，输出到 `results_ver11r_smoke/`。这个脚本只用于确认代码链路可运行，不用于判断最终精度。

如果想额外确认 ViT teacher 训练分支和蒸馏项，可运行：

```powershell
python .\run_teacher_distill_smoke.py
```

它会强制 `KD_ALLOW_TEACHER_TRAIN_IF_MISSING=1`，用 2 张训练样本 tiny train 一轮 ViT teacher，并检查 `fixed_map_loss` 与 `grouped_map_loss` 为正。这个脚本也只用于链路诊断，不用于判断最终精度。

## 主要文件

- `ver11r_easy_reproduce.ipynb`：主 notebook，已补详细注释和 requirements 自检。
- `JUPYTERLAB_3090_RUN_GUIDE.md`：3090/JupyterLab 从零到结果的保姆级操作指南。
- `requirements.txt`：Python 包清单。
- `REPORT.md`：复现包报告，列出结构、运行步骤、结果输出和风险说明。
- `CPU_DIAGNOSTIC_RESULT.md`：当前 CPU-only 条件下 256/256 小样本 Stage A/B 诊断训练结果。
- `run_smoke_test.py`：小样本烟测脚本，会按 notebook 中的代码格顺序执行关键流程。
- `run_teacher_distill_smoke.py`：ViT teacher 训练分支 + 蒸馏 loss 专项烟测脚本。
- `data/cifar10/cifar-10-batches-py/`：Ver11r 主实验使用的 CIFAR-10 解压数据。
- `data/MNIST/raw/`：本机 MNIST 原始压缩数据示例；此 Ver11r 主实验不使用它。
- `weights/torch_cache/hub/checkpoints/vit_b_16-c867db91.pth`：torchvision ViT-B/16 ImageNet 权重。
- `results_ver11r/`：默认输出目录；运行后写入 checkpoints、logs、figures。

## 复现实验

建议环境：

- Python 3.9 到 3.12
- CUDA GPU，显存 16GB 起步更稳
- `KD_NUM_WORKERS=0`
- `KD_BATCH_SIZE=64`；显存不足改 `32` 或 `16`

安装依赖：

```powershell
python -m pip install -r requirements.txt
```

运行 notebook 后，默认输出到：

```text
results_ver11r/
  checkpoints/
  logs/
  figures/
```

## 当前结论

这版保留 Ver11r 的 clean/no-old-path 路线：默认 fresh student、ImageNet ViT feature teacher、关闭 teacher logits KD、不现场训练 CIFAR teacher。它解决的是“别人拿到文件夹能不能按相同结构复现”的问题，而不是额外引入旧 checkpoint 来追最高分。
