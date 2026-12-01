# 数据预处理<br>
## 处理缺失值，异常值<br>
1. 平均值/众数填充缺失值<br>
```
data_name[data_column] = data_name[data_column].fillnan(data_name[data_column].mean()/mode(0).astype())# 众数可能有多个值，返回的是列表
```
2. 删去所在行/列<br>
```
import pandas

data_name = data_name.drop(data_name[data_name.isna().any(axis=)].index)
# 或者
data_name = data_name.dropna(axis=0, how='any')
```
## 数据编码<br>
1. one_hot<br>
将原始数据一个组每个类别独立，是该类别则为1，否则为0<br>
```
import pandas as pd

data_name = pd.get_dummies(data_name, columns=["column_name,"], prefix="column_name")
```
2. 数值编码<br>
将原始数据按照原有关系映射为整数<br>
```
data_name[column_name]=pd.Categorical(data_name[column_name], categories=[索引对应每个东西的数值], ordered=True).codes
```
3. 向量编码<br>
NLP中的词向量<br>
## 数据切分<br>
1. 使用train_test_split分层<br>
```
from sklearn.model_selection import train_test_split
from torch.utils.data import DataLoader, Subset

ori_train_data = dataset_name()

train_indices, val_indices = train_test_split(range(len(ori_train_data)),
        test_size=test_size,
        stratify=ori_train_data.targets,
        random_state=seed,)

train_data = dataset_name()        # 在这里加transform
val_data = dataset_name()

train_subset = Subset(train_data, train_indices)
val_subset = Subset(val_data, val_indices)

train_loader = DataLoader(train_subset,...)
train_loader = DataLoader(val_subset,...)
```
train_test_split只能对带标签的数据进行切分，所以传入的是数据集的索引，返回的是索引，之后再调用pytorch的subset方法将数据集与索引对应,然后创建dataloader时就能对各自进行不同的transform<br>
2. random_split随机切分<br>
train_set, val_set, test_set = random_split(<br>
    dataset, [0.8, 0.1, 0.1],       # 支持比例或绝对数量<br>
    generator=torch.Generator().manual_seed(42)<br>
)<br>
3. 使用os/numpy/pandas进行切分<br>
## 数据增强<br>
1. 标准化/归一化<br>
2. transforms<br>
3. 构造补充稀少数据<br>

# dataset,dataloader<br>
1. 手动重建类<br>
```
from torch.utils.data import DataSet,DataLoader
class dataset_name(Dataset):
        def __init__(self, data):
                # 只做读取类的任务，不加载到内存
                self.X_data = data.content
                self.Y_data = data.sign
        def __getitem__(self, idx, my_tranforms):
                x = transforms(self.X_data[idx])
                y = transforms(self.Y_data[idx])
                return x, y

dataloader_name = DataLoader(dataset, 
        batch_size=batch_size, 
        shuffle=True, 
        num_workers=num_workers, 
    )
```
2. ImageFolder<br>
处理图片，文件结构root/[类别1,类别2,...]/具体内容<br>
```
datasets = datasets.ImageFolder(url, transform=transform)
```
3. TensorDataset<br>
已经是张量的数据<br>
```
dataset = TensorDataset(x, y)
```
4. 流式加载<br>
```
class StreamDataset(IterableDataset):
    def __init__(self, file_paths):
        self.file_paths = file_paths

    def __iter__(self):
        worker_info = torch.utils.data.get_worker_info()
        if worker_info is None:      # 单进程
                files = self.file_paths
        else:                        # 多进程，按 worker_id 分片
                files = self.file_paths[worker_info.id::worker_info.num_workers]
        for path in self.file_paths:
            with open(path) as f:
                for line in f:
                    yield parse_line(line)
```
需在 __iter__ 内部加入代码打乱数据<br>

# model<br>
```
class cnn_net(nn.Module):
    def __init__(self):
        super().__init__()
        # 自定义一些自己的函数
        self.body = ...
    def forward(self, x):
        out = ...
        return out
    def measure():
        # 自己定义的方法（可选）

```
# 训练<br>
1. 初始化配置<br>
```
train_loader, val_loader, test_loader = build_dataloaders(DATA_DIR) # dataloader
model = cnn_net().to(device) # 实例化模型
criterion = nn.CrossEntropyLoss() #损失函数
optimizer = torch.optim.Adam(model.parameters(), lr=lr, weight_decay=weight_decay) # 优化器
scheduler = torch.optim.lr_scheduler.StepLR(optimizer, step_size=step_size, gamma=gamma) # 学习率调度器（可选）

if __name__ == "__main__":
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
```
2. 单次循环<br>
```
def train_one_epoch(model, loader, criterion, optimizer, device):
    model.train()
    total = 0
    total_loss = 0
    total_acc = 0


    for img, label in loader:
        img, label = img.to(device), label.to(device)

        optimizer.zero_grad()
        outputs = model(img)
        loss = criterion(outputs, label)
        loss.backward()
        optimizer.step()

        pre = outputs.argmax(dim = 1)
        total_loss += loss.item() * img.size(0)
        total_acc += (pre == label).sum().item()
        total += img.size(0)

    return total_loss / total, total_acc / total
```
3. 评估函数<br>
```
# ①②两个代码选一个就行，选了②记得缩进
@ torch.no_grad()   #①
def evaluate(model, loader, criterion, device):
    model.eval()
    total = 0
    total_loss = 0
    total_acc = 0

    with torch.no_grad():   #②
    for img, label in loader:
        img, label = img.to(device), label.to(device)

        outputs = model(img)
        loss = criterion(outputs, label)

        pre = outputs.argmax(dim = 1)
        total_loss += loss.item() * img.size(0)
        total_acc += (pre == label).sum().item()
        total += img.size(0)

    return total_loss / total, total_acc / total
```
4. 参数初始化<br>
在模型中直接`nn.init.kaiming_normal_(self.fc1.weight, mode='fan_in', nonlinearity='relu')`<br>
```
def init_weights(m):
    if isinstance(m, nn.Linear) or isinstance(m, nn.Conv2d):
        nn.init.kaiming_normal_(m.weight, mode='fan_in', nonlinearity='relu')
        if m.bias is not None:
            nn.init.zeros_(m.bias)

model = 
model.apply(init_weights)
```
常用初始化方式<br>

|方式|代码|
|---|---|
|基础分布|	uniform_, normal_|
|Xavier / Glorot|	xavier_uniform_, xavier_normal_|
|Kaiming / He|	kaiming_uniform_, kaiming_normal_|
|常量|	zeros_, ones_, constant_|

5. 主训练流程<br>
```
def main(device, epoch = 100, lr = 1e-3, weight_decay = 1e-4, step_size = 7, gamma = 0.1):
    train_loader, val_loader, test_loader = build_dataloaders(DATA_DIR)

    model = cnn_net().to(device)
    criterion = nn.CrossEntropyLoss()
    optimizer = torch.optim.Adam(model.parameters(), lr=lr, weight_decay=weight_decay)
    scheduler = torch.optim.lr_scheduler.StepLR(optimizer, step_size=step_size, gamma=gamma) 

    train_loss = 0
    train_acc = 0
    val_loss = 0
    val_acc = 0

    for i in range(epoch):
        train_loss ,train_acc = train_one_epoch(model, train_loader, criterion, optimizer, device)
        scheduler.step()

        if i % 10 ==0:
            val_loss, val_acc = evaluate(model, val_loader, criterion, device)
            print(f"train loss:{train_loss} | train acc:{train_acc} | val loss:{val_loss} | val acc:{val_acc}")

    print("*"*50,"最终评估","*"*50)
    val_loss ,val_acc = evaluate(model, val_loader, criterion,device)
    test_loss ,test_acc = evaluate(model, test_loader, criterion,device)
    print(f"train loss:{train_loss} | train acc:{train_acc} \n val   loss:{val_loss} | val   acc:{val_acc} \n test  loss:{test_loss} | test  acc:{test_acc}")

```

6. 模型保存与加载<br>
保存`torch.save(model.state_dict(), 'project/docs/best_model.pt')`<br>
`.state_dict()`可以不加，加了后以字典方式保存模型参数，更小<br>
加载`model.load_state_dict(torch.load('project/docs/best_model.pt'))`<br>
`.load_state_dict`可换为`.load`，对应保存时是否用字典<br>

# 其他<br>
## 导入预训练模型及参数<br>
```
from torchvision.models import vgg16, VGG16_Weights

vgg = vgg16(weights=VGG16_Weights.IMAGENET1K_V1).features.to(device)

# 冻结参数
for p in vgg.parameters():
    p.requires_grad = False
```

## 修改导入的模型<br>
1.  替换分类头<br>
`model.fc = nn.Linear(model.fc.in_features, num_classes)`<br>

2.  删除Sequential的最后一层<br>
```
model = nn.Sequential(nn.Conv2d(3, 16, 3), nn.ReLU(), nn.Linear(16*13*13, 10))
model.pop()
```

3. 切片保留Sequential<br>
`new_model = nn.Sequential(*list(model.children())[1:5])`<br>

4. 替换特定层<br>
```
def remove_relu(module, target_relu):
    for name, child in module.named_children():
        if child is target_relu:
            setattr(module, name, nn.Identity())  # 原地替换
        else:
            remove_relu(child, target_relu)  # 递归查找

target = model.layer1[0].relu
remove_relu(model, target)
```

## 抽取特定层结果<br>
1. Forward Hook<br>
```
def hook_fn(module, input, output):
    # output 是该层的输出；对于ResNet的BasicBlock，可能是tuple
    features['layer4'] = output

# 在目标层上注册钩子
handle = model.layer4.register_forward_hook(hook_fn)
```
2. 逐步运算抽取<br>
```
features = {}
last = 0

#在 Python 3.7 之前，字典是无序的，每次运行顺序都不一样[("conv5_1", 24), ("conv1_1", 0), ("conv4_2", 19)]，所以要按照key-value中的第二个元素进行排序
for name, idx in sorted(layers.items(), key=lambda kv: kv[1]):   
    x = model[last:idx+1](x)
    features[name] = x
    last = idx + 1


# 使用时要脱离计算图
a = feature[name].detach()
```

