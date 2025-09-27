# MLX 微调

## 准备环境

1. 创建虚拟环境：

```shell
conda create --name mlx-lm python=3.11 -y

# 激活环境
conda activate mlx-lm
```

2. 安装 MLX 依赖：

```shell
pip install modelscope "mlx-lm[train]"
```

## 微调步骤

1. [准备](./01、准备.ipynb)
2. [微调](./02、微调.ipynb)
3. [生成](./03、生成.ipynb)
4. [融合](./04、融合.ipynb)
5. [验证](./05、验证.ipynb)
