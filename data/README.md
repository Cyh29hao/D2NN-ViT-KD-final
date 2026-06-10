# data 目录说明

## cifar10

Ver11r 主实验使用已经解压好的 CIFAR-10：

```text
data/cifar10/cifar-10-batches-py/
```

不要手动改名。`torchvision.datasets.CIFAR10` 需要这个目录名。

如果以后只有官方 `cifar-10-python.tar.gz`，也可以放到 `data/cifar10/`，notebook 第 0 段会尝试自动解压。

## MNIST/raw

`data/MNIST/raw/` 放的是本机已有的 MNIST 原始压缩包：

```text
train-images-idx3-ubyte.gz
train-labels-idx1-ubyte.gz
t10k-images-idx3-ubyte.gz
t10k-labels-idx1-ubyte.gz
```

这份 Ver11r notebook 不读取 MNIST；保留它是为了让后续 MNIST/D2NN 版本知道数据应该如何放置。
