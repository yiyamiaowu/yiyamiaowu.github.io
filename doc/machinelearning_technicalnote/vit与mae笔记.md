# vit<br>
1. 将图片切成小块(卷积实现，trunc_normal_初始化)，再将每个小块展平作为token<br>
2. 在序列前加入一个token，这个token与其他token相互作用后的值可用于分类任务,trunc_normal_初始化<br>
3. position embedding在token中新加一维可学习的维度<br>
4. 使用标准的transformer encoder的架构上<br>
5. Stochastic Depth / DropPath在训练时随机跳过一些层<br>
6. 代码实现<br>
```
import torch
import torch.nn as nn
import torch.nn.functional as F

class attention(nn.Module):
    def __init__(self, dim = 49, heads_num = 7, dropout = 0.1):
        super().__init__()
        assert dim % heads_num == 0, f"dim={dim} 必须能被 heads_num={heads_num} 整除"
        self.dim = dim
        self.heads_num = heads_num
        self.head_dim = dim // heads_num

        self.qkv_weight = nn.Linear(self.dim, 3*self.dim)
        self.FC = nn.Linear(self.dim, self.dim)
        self.att_dropout = nn.Dropout(dropout)
        self.proj_dropout = nn.Dropout(dropout)

    def forward(self,x):
        # (B,T,dim)
        B, T, C = x.size()                              # C == self.dim
        q, k, v = self.qkv_weight(x).split(C, dim = -1) # 3*(B,T,dim)
        q = q.view(B, T, self.heads_num, self.head_dim).transpose(1, 2) # (B,heads,T,head_dim)
        k = k.view(B, T, self.heads_num, self.head_dim).transpose(1, 2)
        v = v.view(B, T, self.heads_num, self.head_dim).transpose(1, 2)

        att = q @ k.transpose(-1, -2)*(C // self.heads_num) ** -0.5
        att = F.softmax(att, dim = -1)
        att = self.att_dropout(att)

        y = att @ v
        y = y.transpose(1, 2).contiguous().view(B, T, C) # (B,T,dim)

        return self.proj_dropout(self.FC(y))

class MLP(nn.Module):
    def __init__(self, dim = 49, dropout = 0.1):
        super().__init__()
        self.dim = dim
        self.FC1 = nn.Linear(self.dim, 4*self.dim, bias = True)
        self.gelu = nn.GELU()
        self.dropout = nn.Dropout(dropout)
        self.FC2 = nn.Linear(4*self.dim, self.dim, bias = True)

    def forward(self, x):
        x = self.gelu(self.FC1(x))
        x = self.dropout(x)
        x = self.FC2(x)
        return self.dropout(x)

def drop_path(x, drop_prob = 0.0, training = False):
    # Stochastic Depth：训练时按样本整条地把残差分支置零，推理时原样返回
    if drop_prob == 0.0 or not training:
        return x
    keep_prob = 1.0 - drop_prob
    shape = (x.shape[0],) + (1,) * (x.ndim - 1)     # 每个样本一个 mask
    random_tensor = x.new_empty(shape).bernoulli_(keep_prob)
    return x * random_tensor / keep_prob             # 除以 keep_prob 保持期望不变

class DropPath(nn.Module):
    def __init__(self, drop_path_rate = 0.0):
        super().__init__()
        self.drop_path_rate = drop_path_rate

    def forward(self, x):
        return drop_path(x, self.drop_path_rate, self.training)

class encoder(nn.Module):
    def __init__(self, dim = 49, heads_num = 7, dropout = 0.1, drop_path_rate = 0.0):
        super().__init__()

        self.ln1 = nn.LayerNorm(dim)
        self.att = attention(dim, heads_num, dropout)
        self.ln2 = nn.LayerNorm(dim)
        self.mlp = MLP(dim, dropout)
        self.drop_path_att = DropPath(drop_path_rate)    # 作用在注意力残差分支
        self.drop_path_mlp = DropPath(drop_path_rate)    # 作用在 MLP 残差分支

    def forward(self, x):
        # 标准 pre-LN：先归一化再过子层，然后残差相加（DropPath 叠加在残差分支上）
        x = x + self.drop_path_att(self.att(self.ln1(x)))
        x = x + self.drop_path_mlp(self.mlp(self.ln2(x)))
        return x


def _pick_heads(dim, max_heads = 8, min_head_dim = 4):
    # 在 max_heads 以内挑一个能整除 dim、且 head_dim 不小于 min_head_dim 的头数；
    # patch_num=4 -> dim=16 -> 4 头(head_dim=4)；patch_num=7 -> dim=49 -> 7 头(head_dim=7)
    for h in range(min(max_heads, dim), 0, -1):
        if dim % h == 0 and dim // h >= min_head_dim:
            return h
    for h in range(min(max_heads, dim), 0, -1):
        if dim % h == 0:
            return h
    return 1

class vit_net(nn.Module):
    def __init__(self,H = 28, W = 28, in_channels = 1, patch_num = 4,
                 block_num = 6, heads_num = None, dropout = 0.1, drop_path_rate = 0.0):
        super().__init__()
        self.patch_num = patch_num
        self.block_num = block_num
        self.dropout = dropout
        self.drop_path_rate = drop_path_rate

        self.num_patches = (H // patch_num) * (W // patch_num)   # patch 个数
        self.seq_len = self.num_patches + 1                      # + CLS
        self.dim = patch_num * patch_num * in_channels           # 每个 patch 展平后的特征维

        if heads_num is None:
            heads_num = _pick_heads(self.dim)
        self.heads_num = heads_num

        self.CLS = nn.Parameter(torch.zeros(1, 1, self.dim))
        self.position_embedding = nn.Parameter(torch.zeros(1, self.seq_len, self.dim))
        nn.init.trunc_normal_(self.CLS, std = 0.02)                # 标准 ViT 初始化
        nn.init.trunc_normal_(self.position_embedding, std = 0.02)
        self.pos_dropout = nn.Dropout(dropout)                   # embedding dropout
        self.proj = nn.Conv2d(in_channels, self.dim, kernel_size = patch_num,
                              stride = patch_num, bias = False)
        nn.init.trunc_normal_(self.proj.weight, std = 0.02)       # patch embedding 初始化

        # Stochastic Depth 线性递增：第 0 层 0，最后一层到 drop_path_rate
        dpr = [drop_path_rate * i / max(self.block_num - 1, 1) for i in range(self.block_num)]
        self.body = nn.Sequential(
            *[encoder(self.dim, self.heads_num, dropout, dpr[i]) for i in range(self.block_num)])

        self.layernorm = nn.LayerNorm(self.dim)
        self.FC = nn.Linear(self.dim, 10)

    def forward(self, x):
        B = x.size(0)

        x_split = self.proj(x).flatten(2).transpose(1, 2)                    # (B,N,dim)
        x_cat = torch.cat([self.CLS.expand(B, -1, -1), x_split], dim = 1)    # (B,N+1,dim)
        x = self.pos_dropout(self.position_embedding + x_cat)

        x = self.body(x)

        y = self.FC(self.layernorm(x[:, 0]))                                 # 取 CLS

        return y
```