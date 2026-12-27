# APOAI 2026 真题任务（题面整理）

来源：奇点课堂比赛页。主办：IOAI China Committee / APOAI Host Scientific Committee；比赛时间 2026-06-15 ～ 2026-07-31（已结束，赛后提交长期开放）。四个 task 是 IOAI 系的实践任务，与 NOAI 第二轮形态类似（提交 Notebook + 数据处理 + 训练 + 推理）。

| Task | 名称 | 类型 | 评测 | 镜像 | 基线 → 参考 |
|---|---|---|---|---|---|
| 1 | Cosmic Probe: Star–Galaxy–Quasar Classification from SDSS Photometry | 表格三分类（天文测光） | Weighted F2 | ioai3.6 | 见页面 |
| 2 | Audio Event Detection | 音频分类（8 类） | Weighted Macro-F1 | ioai3.6 | 见页面 |
| 3 | Molecular Energy and Dipole Moment Prediction | 分子性质回归（坐标→能量/偶极矩） | MRE + MAE 组合 | ioai3.6 | 0.7729 → 0.8758 |
| 4 | Spot the Spots: Individual Identification of Leopard Cats | 细粒度图像分类（54 个个体） | Accuracy | ioai3.7 | 0.2580 → 0.6580 |

通用限制：
- 预训练模型权重不允许使用（包括 ImageNet 权重）——**仅 Task 4 例外**，有白名单（ConvNeXt-Tiny、ResNet101、Swin-T、Swin-Base(384)、YOLO11n/s/m/x），用白名单外的权重可能判 0 分
- 禁止外部 LLM API（GPT/Claude 等）做预测、特征生成、标注或集成
- 评测机不联网；不能用 `pip install`
- 时间：Task 1/2/3 单次训练运行 ≤ 20 分钟（CPU）；Task 4 训练+推理 ≤ 25 分钟（Tesla L20 GPU）

---

## Task 1：SDSS 恒星 / 星系 / 类星体分类

### 背景

SDSS-V 已发布 460 万+ 光谱确认天体，但光谱证认昂贵，只能覆盖极小一部分源。任务是用**五波段测光星等**（u, g, r, i, z）对天体做三分类：`GALAXY`、`STAR`、`QSO`。QSO（类星体）只占约 **18.8%**，且容易与恒星/致密星系混淆。

### 数据

来自 SDSS DR17 公开星表（PhotoPrimary + SpecObj，光谱类 GALAXY/STAR/QSO），共 **60,000** 条：

| 文件 | 样本数 | 说明 |
|---|---|---|
| `train.csv` | 30,000 | 训练集（特征 + 标签，唯一可下载） |
| `valdata.csv` | 15,000 | 公开 A 榜验证集（只有特征） |
| `testdata.csv` | 15,000 | 私有 B 榜测试集（只有特征） |
| `val.csv` / `test.csv` | 15,000 各 | 对应的真实标签（评分用） |

`train.csv` 字段：`objid`（对象 ID）、`ra`（赤经）、`dec`（赤纬）、`modelMag_u/g/r/i/z`（五波段模型星等）、`type`（类别）。`valdata.csv` / `testdata.csv` 同字段但没有 `type`。训练/验证/测试保持原始类别比例（不平衡三分类）。

### 评分

**F2 Score**（对召回更敏感，$\beta^2=4$）：

$$F_2 = 5 \cdot \frac{Precision \cdot Recall}{4\cdot Precision + Recall}$$

先对每类算 Precision/Recall/F2，再按各类真实样本数**加权平均**。缺失一个高红移类星体，比多几个误报代价更大。

### 提交

`submission_val.csv`、`submission_test.csv`：两列 `objid,type`，行序与对应测试文件一致，行数必须相等。

### 限制

不允许预训练权重；禁止外部 LLM API；CPU 单次训练 ≤ 20 分钟；baseline 是随机森林（用来学格式）。

---

## Task 2：Audio Event Detection（音频事件检测）

### 任务

给定 3 秒、16 kHz 音频（模拟真实电话场景：语音 + 背景噪声 + 偶发事件），做**单标签分类**（每个片段只属一类）。8 个类别：

- **高权重（2.0）**：`cough`、`sneeze`、`laughter`、`cry`
- **低权重（1.0）**：`dog_bark`、`siren`、`noise`、`none`

### 数据

| Split | 样本数 |
|---|---|
| Train | 24,000 |
| Validation | 4,000 |
| Test | 4,000 |

- 音频：16,000 Hz、3.0 s、48,000 采样、WAV float32
- **已提供预计算 log-mel 频谱**（`.npy`）：`n_mels=64`、`n_fft=1024`、`hop=160`（10 ms）、形状 `[64, 300]`、`log10(max(S, 1e-10))`
- `train.csv` 13 列：用 `id`、`label`、`mel_path` 定位样本（无需自己算 STFT）

### 评分

**Weighted Macro-F1**：8 个类各算 F1，再按类别权重加权平均（高权重类 2.0，其余 1.0）。

### 提交

`submission.zip` 含 `submission_val.json`、`submission_test.json`，都是扁平 JSON：`{"sample_id": "predicted_label", ...}`，值是 8 个类名之一。

### 限制

不允许预训练权重；禁止外部 LLM API；CPU 单次训练 ≤ 20 分钟。

---

## Task 3：Molecular Energy and Dipole Moment Prediction（分子能量与偶极矩）

### 背景与任务

从分子 **3D 原子坐标**预测两个性质：**能量**（原子单位）和**偶极矩大小**（Debye）。能量/偶极矩大小不随平移或旋转改变。

数据取自 **QM9**；分子为中性、单重基态，原子数 ≤ 50，原子只有 H/C/N/O/F。无键/连接信息，只有坐标。

### 数据

| 位置 | 内容 |
|---|---|
| `./train/molecule_N/coordinate.xyz` | 200 个训练分子的 XYZ 坐标 |
| `./train/training_ref.csv` | 200 个分子的 energy 与 dipole moment |
| `./test/A/molecule_N/coordinate.xyz` | A 组 300 个测试分子（只有坐标） |
| `./test/B/molecule_N/coordinate.xyz` | B 组 300 个测试分子（只有坐标） |

XYZ 格式：第一行原子数；第二行分子名；之后每行 `元素 x y z`（Å）。

**特征工程提示（可选）**：
- 不变特征（给能量）：原子属性（电负性、质量、半径、价电子数、部分电荷）；几何不变量（距离矩阵 D；库仑特征 $\sum q/d$、密度特征 $\sum 1/d$、最近距离、平均距离）
- 几何感知特征（给偶极矩）：坐标中心化（减去几何中心）；原子属性；原子类型 one-hot

### 评分（A/B 组分别算）

- 能量：$MRE=\frac{1}{300}\sum\left|\frac{E_{pred}-E_{real}}{E_{real}+10^{-6}}\right|$，$Score_{energy}=\max(0, 0.50\times(1-5\cdot MRE))$
- 偶极矩：$MAE=\frac{1}{300}\sum|D_{pred}-D_{real}|$，$Score_{dipole}=\max(0, 0.50\times(1-MAE/5))$
- 总分 = 两项之和（满分 1.0）

基线 B 榜 0.7729，参考 0.8758。

### 提交

`submission_A.csv`、`submission_B.csv`（表头 `molecule #,energy,dipole moment`），打包为 `submission.zip`。

### 限制

不允许预训练权重；禁止外部 LLM API；CPU 单次训练 ≤ 20 分钟。

---

## Task 4：Spot the Spots（雪豹个体识别）

### 背景与任务

北京大学罗述金团队长期在北京周边拍摄**豹猫**（Prionailurus bengalensis）相机陷阱图像。任务是对 **54 个个体**（标签 0–53）做**细粒度图像分类 / 个体重识别**，要求对光照（日/夜红外）、角度、背景杂乱、姿态变化鲁棒。

### 数据

| Split | 图像数 | 用途 |
|---|---|---|
| Train | 780 | 训练 |
| Validation | 155 | 调参 / A 榜 |
| Test | 155 | 最终评估（B 榜） |
| 总计 | 1,090 | 从 1,500+ 张中人工挑选 |

- 标签 CSV 两列：`filename,label`（数值个体 ID 0–53）
- 图像为相机陷阱照片，分辨率/光照/角度不一；验证与测试集通过环境变量访问

### 评分

**Accuracy**（预测正确比例）；A 榜=验证集，B 榜=测试集。

### 提交

`submission.zip` 含 `validation_submission.csv`、`test_submission.csv`，两列 `filename,label`。

### 允许的预训练权重（白名单）

| 模型 | 来源 | 文件 |
|---|---|---|
| ConvNeXt-Tiny | torchvision | convnext_tiny-983f1562.pth |
| ResNet101 | torchvision | resnet101-cd907fc2.pth |
| Swin-T | torchvision | swin_t-704ceda3.pth |
| Swin-Base (384) | Hugging Face | swin_base_384_pytorch_model.bin |
| YOLO11n/s/m/x | ultralytics | yolo11n.pt / yolo11s.pt / yolo11m.pt / yolo11x.pt |

其他预训练权重**严格禁止**，可能导致 0 分。可用库：torch、torchvision、transformers、ultralytics、timm、opencv-python、scikit-learn、pandas、numpy。

### 限制

训练+推理 ≤ 25 分钟（Tesla L20 GPU）；自包含、不联网；禁止外部 LLM API。

---

## 备考对照

| Task | 对应能力 | d2l / 补课 |
|---|---|---|
| 1 SDSS 分类 | 表格数据、特征工程、不平衡分类、F2 | B02/B07 + 评估指标（F1/F2/ROC）专项 |
| 2 音频事件检测 | 音频特征（log-mel）、分类网络 | 语音/音频基础（d2l 无）→ 需补 |
| 3 分子性质回归 | 图/几何特征、回归、AI4S | AI4S 专项（NB-28~31）；坐标特征工程 |
| 4 雪豹个体识别 | 预训练骨干、微调、细粒度分类 | B15–B18 CNN + B27 微调 |

APOAI 的题更偏“实用机器学习 + 科学应用”，适合与 NOAI 第二轮一起练：先能跑通 baseline（读取数据 → 训练 → 生成提交文件），再谈提分。
