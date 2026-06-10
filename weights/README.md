# weights 目录说明

本复现包默认使用 torchvision 的 ViT-B/16 ImageNet 权重：

```text
weights/torch_cache/hub/checkpoints/vit_b_16-c867db91.pth
```

notebook 第 0 段会把：

```text
TORCH_HOME=./weights/torch_cache
```

这样 torchvision 创建 `vit_b_16(weights=ViT_B_16_Weights.DEFAULT)` 时会直接读取本地文件，不需要联网。

如果你以后有 CIFAR-10 专训 teacher checkpoint，可放在：

```text
weights/teacher/vit_teacher_gray_cifar10_best.pth
```

然后设置 `KD_USE_TEACHER_LOGIT_KD=1` 才有意义。当前 clean 复现路线默认不需要它。
