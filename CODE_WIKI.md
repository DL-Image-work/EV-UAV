# Event-based Tiny Object Detection: Code Wiki

## 1. 项目概述

Event-based Tiny Object Detection是一个基于事件相机的小型目标检测系统，主要用于反无人机任务。该项目提出了EV-UAV数据集和EV-SpSegNet基线模型，用于解决小型目标检测的挑战。

- **EV-UAV数据集**：包含147个事件序列，超过230万个事件级注释，平均目标大小仅为6.8×5.4像素，涵盖各种极端光照条件。
- **EV-SpSegNet**：基于稀疏点云的直接分割网络，采用U形编码器-解码器架构，整合了GDSCA模块、Sp-SE模块和Patch Attention块。
- **STC损失**：时空相关性损失函数，通过评估局部时空一致性来优化目标事件提取。

## 2. 目录结构

```
EV-UAV/
├── configs/            # 配置文件目录
│   ├── __init__.py
│   ├── configs.py      # 配置加载模块
│   └── evisseg_evuav.yaml  # 数据集配置文件
├── dataset/            # 数据集处理模块
│   ├── __init__.py
│   ├── basedataset.py  # 基础数据集类
│   └── ev_uav.py       # EV-UAV数据集处理
├── imgs/               # 图片资源
├── lib/                # 库文件
│   └── hais_ops/       # 自定义操作库
├── model/              # 模型定义
│   ├── __init__.py
│   ├── basemodel.py    # 基础模型组件
│   └── evspsegnet.py   # EV-SpSegNet模型
├── utils/              # 工具函数
│   ├── __init__.py
│   ├── eval.py         # 评估模块
│   ├── stcloss.py      # 时空相关性损失
│   └── vis.py          # 可视化工具
├── README.md           # 项目说明
├── docker_for_evuav.md # Docker配置说明
├── test.py             # 测试脚本
└── train.py            # 训练脚本
```

## 3. 系统架构

EV-SpSegNet采用U形编码器-解码器架构，主要包含以下组件：

1. **编码器**：
   - 输入层：处理原始事件点云数据
   - 卷积层：使用GDSCA模块进行多尺度时间特征提取
   - 下采样：通过Patch Attention块进行体素下采样和全局上下文建模

2. **解码器**：
   - 上采样：通过反卷积操作恢复特征图分辨率
   - 特征融合：整合来自编码器的多尺度特征
   - 输出层：生成最终的分割结果

3. **STC损失函数**：
   - 评估局部时空一致性
   - 优化目标事件提取

## 4. 核心模块

### 4.1 数据集模块

**EvUAV类**：处理EV-UAV数据集的加载和预处理
- 支持训练、验证和测试模式
- 处理事件数据的加载和规范化
- 实现事件数量的控制，避免内存溢出

**BaseDataLoader类**：提供基础数据加载功能
- 实现自定义的collate函数，处理批次数据
- 实现体素化操作，将点云数据转换为稀疏卷积张量

### 4.2 模型模块

**evspsegnet类**：EV-SpSegNet模型的主要实现
- U形编码器-解码器架构
- 整合GDSCA模块、Sp-SE模块和Patch Attention块
- 实现特征提取和分割预测

**GDBlock类**：分组扩张稀疏卷积模块
- 实现多尺度特征提取
- 整合SE模块进行通道注意力机制

**patch_attention类**：Patch注意力模块
- 实现体素下采样和全局上下文建模
- 使用多头注意力机制增强特征表示

### 4.3 损失函数模块

**STCLoss类**：时空相关性损失函数
- 评估局部时空一致性
- 优化目标事件提取
- 鼓励网络保留具有高时空相关性的事件

### 4.4 评估模块

**evalute类**：实现模型评估功能
- 计算语义分割的IoU和准确率
- 计算ROC曲线和相关指标

## 5. 关键类与函数

### 5.1 数据处理类

**EvUAV.__getitem__**：加载单个数据样本
- **参数**：idx - 样本索引
- **返回值**：包含事件位置、特征、标签的字典
- **功能**：加载并预处理事件数据，控制事件数量

**BaseDataLoader.custom_collate**：自定义批次数据处理
- **参数**：batch - 数据批次
- **返回值**：处理后的批次数据，包含体素化的事件数据
- **功能**：将点云数据转换为稀疏卷积张量

### 5.2 模型类

**evspsegnet.forward**：模型前向传播
- **参数**：input - 输入的稀疏卷积张量
- **返回值**：预测结果和中间特征
- **功能**：实现模型的前向传播，生成分割预测

**GDBlock.forward**：分组扩张卷积块前向传播
- **参数**：input - 输入的稀疏卷积张量
- **返回值**：处理后的特征
- **功能**：实现多尺度特征提取和通道注意力

**patch_attention.forward**：Patch注意力模块前向传播
- **参数**：x - 输入的稀疏卷积张量
- **返回值**：处理后的特征
- **功能**：实现体素下采样和全局上下文建模

### 5.3 损失函数类

**STCLoss.forward**：计算时空相关性损失
- **参数**：voxel - 体素特征，p2v_map - 点到体素的映射，preds - 预测结果，label - 真实标签
- **返回值**：损失值
- **功能**：计算时空相关性损失，优化目标事件提取

### 5.4 训练与测试函数

**train.py**：训练脚本
- **功能**：实现模型训练，包括数据加载、损失计算、模型保存等

**test.py**：测试脚本
- **功能**：实现模型测试，包括数据加载、预测生成、评估等

## 6. 依赖关系

| 依赖项 | 版本 | 用途 |
|-------|------|------|
| PyTorch | 1.9.1 | 深度学习框架 |
| torchvision | 0.10.1 | 视觉处理工具 |
| torchaudio | 0.9.1 | 音频处理工具 |
| spconv | 最新版 | 稀疏卷积库 |
| numpy | 最新版 | 数值计算库 |
| tqdm | 最新版 | 进度条工具 |
| mlflow | 最新版 | 实验跟踪工具 |
| HAIS_OP | 自定义 | 自定义操作库 |

## 7. 运行方式

### 7.1 环境配置

1. 创建conda环境：
   ```bash
   conda create -n evuav python=3.8
   conda activate evuav
   ```

2. 安装依赖：
   ```bash
   conda install pytorch==1.9.1 torchvision==0.10.1 torchaudio==0.9.1 cudatoolkit=11.3 -c pytorch -c conda-forge
   ```

3. 安装spconv：
   ```bash
   # 参考https://github.com/traveller59/spconv
   ```

4. 编译自定义操作：
   ```bash
   cd ev-spsegnet/lib/hais_ops
   export CPLUS_INCLUDE_PATH={conda_env_path}/hais/include:$CPLUS_INCLUDE_PATH
   python setup.py build_ext develop
   ```

### 7.2 配置文件

修改配置文件 `configs/evisseg_evuav.yaml`：
- `DATA.root`：数据集根目录
- `TRAIN.model_save_root`：模型保存目录
- `TEST.model_path`：测试模型路径

### 7.3 训练

```bash
python train.py
```

### 7.4 测试

```bash
python test.py
```

### 7.5 Docker运行

1. 拉取Docker镜像：
   ```bash
   docker pull crpi-oe9af960c637cs3a.cn-hangzhou.personal.cr.aliyuncs.com/event_camera/ev-uav:v1.0
   ```

2. 运行容器：
   ```bash
   docker run --runtime=nvidia --gpus all -it -d --name evuav crpi-oe9af960c637cs3a.cn-hangzhou.personal.cr.aliyuncs.com/event_camera/ev-uav:v1.0 bash
   ```

3. 进入容器并运行：
   ```bash
   docker exec -it evuav bash
   conda activate evuav
   cd /root/EV-UAV/ && python train.py
   ```

## 8. 数据输入输出流程

### 8.1 数据输入

1. **原始数据格式**：
   - 事件数据存储为 `.npz` 格式
   - 包含三个文件：'evs_norm'、'ev_loc' 和 'ev'
   - 'ev'：原始事件数据，包含x、y、t、p、label、name字段
   - 'evs_norm'：归一化的事件数据
   - 'ev_loc'：事件在点云空间中的坐标

2. **数据加载流程**：
   - EvUAV类加载原始事件数据
   - 对训练数据进行事件数量控制
   - BaseDataLoader.custom_collate函数处理批次数据
   - 体素化操作将点云数据转换为稀疏卷积张量

### 8.2 数据输出

1. **模型输出**：
   - 分割预测结果：每个事件的预测概率
   - 中间特征：用于损失计算和特征分析

2. **评估输出**：
   - IoU：语义分割的交并比
   - 准确率：分割准确率
   - ROC曲线：接收者操作特征曲线
   - PD（检测概率）和FA（误报率）

## 9. 配置说明

### 9.1 配置文件结构

`configs/evisseg_evuav.yaml` 包含以下主要配置项：

- **STRUCTURE**：模型结构配置
  - `model_name`：模型名称
  - `width`：模型宽度
  - `block_residual`：是否使用残差块
  - `block_reps`：块重复次数
  - `use_coords`：是否使用坐标

- **DATA**：数据配置
  - `input_channel`：输入通道数
  - `root`：数据集根目录
  - `whole_t`：时间窗口大小（毫秒）
  - `res`：分辨率

- **TRAIN**：训练配置
  - `epochs`：训练轮数
  - `batch_size`：批次大小
  - `train_workers`：训练线程数
  - `optim`：优化器
  - `lr`：学习率
  - `k`：STC损失的空间窗口大小
  - `t`：STC损失的时间窗口大小
  - `max_events_num`：最大事件数量
  - `model_save_root`：模型保存根目录

- **TEST**：测试配置
  - `vis`：是否可视化
  - `eval`：是否评估
  - `roc`：是否计算ROC曲线
  - `pd_detT`：检测阈值
  - `correct_thresh`：修正阈值
  - `save`：是否保存结果
  - `model_path`：模型路径

## 10. 总结

Event-based Tiny Object Detection项目是一个专注于小型目标检测的系统，特别是针对无人机检测任务。该项目的主要贡献包括：

1. **EV-UAV数据集**：第一个大规模、高度多样化的反无人机任务基准数据集，包含230万个事件级注释，平均目标大小仅为6.8×5.4像素。

2. **EV-SpSegNet**：基于稀疏点云的直接分割网络，采用U形编码器-解码器架构，整合了GDSCA模块、Sp-SE模块和Patch Attention块，实现了高效的特征提取和分割。

3. **STC损失**：时空相关性损失函数，通过评估局部时空一致性来优化目标事件提取，鼓励网络保留具有高时空相关性的事件，同时丢弃孤立的噪声。

4. **完整的训练和测试流程**：提供了完整的训练和测试脚本，支持模型训练、评估和部署。

该项目为事件相机在小型目标检测领域的应用提供了重要的基准和基线模型，对于未来的研究和应用具有重要的参考价值。