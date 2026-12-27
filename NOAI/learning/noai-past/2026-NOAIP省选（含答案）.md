# 2026 NOAIP 省选 试题（含答案与评分细则）

> 说明：本卷为 2026 年 NOAI 中国区第一轮（NOAIP 省选）真题。原 PDF 排版含大量水印，本 md 按题号人工整理；公式/选项中的图形以原 PDF 为准。

## 一、单选题（15 道题目，每道 2 分，共 30 分）

### 1. 已知待排序数组为 `[9, 2, 15, 7, 4, 11, 6]`，采用快速排序算法，以数组第一个元素为基准数，按照“先右后左”的指针遍历规则（右指针先找比基准小的数，左指针再找比基准大的数，找到后交换；指针相遇时交换基准数与相遇位置数）进行排序，第一趟排序结束后数组结果为？

- **A.** `[4, 2, 6, 7, 9, 11, 15]`
- **B.** `[6, 2, 15, 7, 4, 11, 9]`
- **C.** `[4, 2, 15, 7, 6, 11, 9]`
- **D.** `[6, 2, 4, 7, 9, 11, 15]`

### 2. 广告部门发现，投放电视广告的成本（x₁）和社交媒体广告的成本（x₂）对销量（y）的影响并非简单叠加。数据分析表明，电视广告的边际效果（即每多投入一元带来的销量增长）会随着社交媒体广告投入的增加而提高。为了精确量化这种协同效应并用于预测，应优先考虑下列哪种建模思路？

- **A.** 标准多元线性回归模型（y 对各特征线性可加）
- **B.** 多项式回归模型（含 x₁·x₂ 交互项）
- **C.** 对销量 y 进行对数变换后，使用模型
- **D.** 使用复杂的非线性模型（如神经网络），因为它能自动捕捉所有交互作用，且必然优于线性模型

### 3. 在卷积神经网络中，关于池化层（Pooling Layer）的描述，下列错误的是：

- **A.** 池化层可以减少特征图的维度，从而降低计算量
- **B.** 池化层有助于使模型对图像的微小平移具有某种程度的不变性（不变性特征）
- **C.** 池化层通常拥有需要通过误差反向传播算法（BP）更新的权重参数
- **D.** 最大池化通过选取区域内的最大值来保留最显著的特征

### 4. 使用 LLM 生成科幻小说时，模型能自动保持角色身份、场景设定前后一致（如前文提到“主角驾驶光年飞船”，后续不会出现“主角搭乘火车”的逻辑矛盾），这主要体现了 LLM 的哪一技术机制？

- **A.** 基于预定义小说模板匹配角色与场景
- **B.** 自注意力机制精准捕捉上下文语义关联
- **C.** 依赖标注语料学习逻辑一致性规则
- **D.** 通过人工校验修正生成内容的矛盾点

### 5. 某大模型公司在训练千亿参数多模态模型时，使用普通随机梯度下降（SGD）训练时，不仅收敛速度极慢，且因梯度噪声大导致模型训练轨迹频繁震荡。切换为 Adam 优化器后，收敛步数减少了 60%，且训练稳定性显著提升。请问 Adam 优化器能够缓解梯度噪声干扰的核心原因是？

- **A.** 通过增加 GPU 显存容量，支持更大批量的梯度计算，降低噪声
- **B.** 对梯度的一、二阶矩进行指数移动平均，平滑随机噪声的影响
- **C.** 固定学习率为极小值，限制参数更新幅度，减少震荡
- **D.** 自动过滤梯度小于阈值的参数更新，忽略噪声梯度

### 6. 某金融科技公司开发了一款用于信用评分的深度学习模型。在训练过程中，研究团队发现模型的训练误差和测试误差都非常大，且模型的收敛速度非常慢。经过分析，他们发现误差反向传播（BP）算法在训练过程中出现了梯度爆炸（Exploding Gradient）问题。请问以下哪种方法可以有效解决梯度爆炸问题？

- **A.** 增加模型层数
- **B.** 使用 Sigmoid 激活函数
- **C.** 使用梯度裁剪
- **D.** 减少训练数据量

### 7. 在自动驾驶汽车的行人检测系统中，研究团队将检测结果分为“检测到行人”（正类）和“未检测到行人”（负类）。若发生“模型未检测到行人，导致碰撞事故”的情况，这属于哪种类型的错误？

- **A.** 假阳性（False Positive）
- **B.** 假阴性（False Negative）
- **C.** 真阳性（True Positive）
- **D.** 真阴性（True Negative）

### 8. 某招聘 AI 模型在筛选简历时，对女性候选人的通过率显著低于男性，且该差异并非源于岗位能力要求。若要从技术根源分析这一算法偏见，最可能的原因是：

- **A.** 模型采用了无监督学习，未进行人工干预
- **B.** 训练数据中历史简历的男性占比过高，且标注隐含性别偏好
- **C.** 模型的损失函数设置不合理，导致对女性特征的权重被降低
- **D.** 模型的计算资源不足，无法处理女性候选人的复杂特征

### 9. 设一维正态分布随机变量 X 的均值 µ = 8 和标准差 σ = 2，已知标准正态分布的分布函数 Φ(x)，则 X 取值在 4 到 12 的概率为：

- **A.** Φ(12) − Φ(4)
- **B.** Φ(8) − Φ(2)
- **C.** Φ(2) − Φ(−2)
- **D.** Φ(1) − Φ(0)

### 10. 在处理词汇表时，你需要通过单词获取其 ID。已知 `vocab = {'apple': 0, 'banana': 1}`。执行 `item = vocab.items()` 后，`item` 包含的数据结构主要是：

- **A.** 仅包含所有单词的列表
- **B.** 包含（单词, ID）元组的序列
- **C.** 仅包含所有 ID 的列表
- **D.** 一个新的字符串

### 11. 以下场景中，最不适合使用单层感知机解决的是：

- **A.** 根据身高、体重判断性别
- **B.** 识别手写数字图片中的 0 和 1
- **C.** 解决异或（XOR）问题
- **D.** 根据考试分数判断是否及格

### 12. 在训练深度学习模型时，每轮训练后都在验证集上评估性能。如果发现验证集误差持续上升，而训练集误差持续下降，这通常表明什么？

- **A.** 模型欠拟合
- **B.** 模型过拟合
- **C.** 验证集划分不合理
- **D.** 训练集样本不足

### 13. 某团队用机器学习模型完成“用户消费金额预测”任务，收集了用户年龄、消费频次、历史消费额等特征数据，测试了两种模型的表现：

| 模型 | 训练集误差 | 测试集误差 |
|---|---|---|
| 模型 A（简单线性回归） | 12.5 | 12.8 |
| 模型 B（无正则化深度神经网络） | 1.2 | 18.6 |

据此分析，下列说法错误的是：

- **A.** 模型 A 的训练集与测试集误差接近且均偏高，说明其误差主要由偏差主导，需提升模型复杂度
- **B.** 模型 B 的训练集误差极低、测试集误差骤升，说明其误差主要由方差主导，可通过 L2 正则化降低方差
- **C.** 若给模型 B 补充 10 倍量级的高质量训练数据，可能降低其测试集误差，但无法根本解决方差过高的问题
- **D.** 若将模型 A 的特征维度从 5 个扩充到 20 个（含非线性特征），会同时降低模型的偏差和方差

### 14. 在机器学习中，我们通常将总误差分解为偏差（Bias）、方差（Variance）和不可约误差。当模型从简单的线性回归切换到深度神经网络时，关于这两者的变化，下列说法正确的是：

- **A.** 偏差通常会增加，因为复杂的模型更容易引入系统性错误
- **B.** 方差通常会减小，因为深度神经网络通过集成多层的预测来降低对单个样本的敏感度
- **C.** 深度神经网络一般比线性回归更依赖正则化技术（如 Dropout、L2 正则）来控制方差
- **D.** 深度神经网络能够自动学习特征表示，这使其在小数据集上比线性回归更不容易过拟合

### 15. 深度神经网络中某残差模块的输出满足公式 `H(x) = F(x,W) + x`，其中 x 为模块输入，F(x,W) 为主路径的卷积运算（含权重参数 W），H(x) 为模块输出；L 为模型的全局损失函数。关于该模块反向传播时的梯度传递规律及 shortcut 路径的作用，下列说法正确的是：

- **A.** 对输入 x 的梯度满足 ∂L/∂x = ∂L/∂H + ∂L/∂H·∂F/∂x，shortcut 路径未参与梯度传递
- **B.** 梯度公式中 ∂L/∂H 项是 shortcut 路径直接传递的梯度，无需经过主路径的卷积运算
- **C.** shortcut 路径解决梯度消失的核心原理是：通过增加主路径 F(x,W) 的梯度幅值，避免梯度在深层网络中衰减
- **D.** 若主路径 F(x,W) 的梯度 ∂F/∂x 趋近于 0，则整个模块对 x 的梯度也会趋近于 0，无法解决梯度消失问题

（A/B 的公式在原 PDF 中以公式形式排版，此处按语义整理。）

## 二、概念解释（4 道题目，每题 5 分，共 20 分）

### 16. 某深度学习框架开发团队正在优化误差反向传播（BP）算法的实现效率。他们发现，在训练深度神经网络时，正向传播和反向传播的计算量都非常大，尤其是在处理大规模图像数据时。请结合误差反向传播（BP）算法的原理，解释正向传播和反向传播的过程，并为该团队提供优化建议。

**评分要点（5 分）**：

1. **正向传播（1.5 分）**：将输入数据送入神经网络，按层进行线性计算和非线性激活，逐层传递至输出层得到预测值，再通过损失函数计算预测值与真实值的误差，是从输入到输出的前向计算过程。
2. **反向传播（1.5 分）**：从输出层开始，根据损失函数的结果，利用链式法则逐层计算各层参数的梯度（损失对参数的偏导数），再通过梯度下降法沿梯度反方向更新网络权重和偏置，是从误差到参数更新的反向求导过程。
3. **优化建议（任选 2 点，每点 1 分，共 2 分）**：
   - 硬件层面：使用 GPU/TPU 并行加速计算，提升大规模数据处理效率
   - 算法层面：引入残差连接、批量归一化，减少梯度衰减并加速收敛
   - 计算层面：采用稀疏矩阵、量化计算，降低数据存储和计算量
   - 训练层面：使用小批量随机梯度下降，平衡计算量和梯度稳定性

### 17. 一家公司开发了一个客户流失预测模型，用于向特定用户推送优惠券。他们用“一次性划分训练集/测试集”来评估模型，准确率达到 92%。但上线后实际效果远低于预期。请结合案例，解释为什么仅用单一训练/测试集划分评估模型可能不可靠，为什么使用 K 折交叉验证可以更可靠地评估此类模型。

**评分要点（5 分）**：

1. **单一训练/测试集划分的不可靠性（2.5 分）**：模型评估结果高度依赖数据集的随机划分，若测试集样本分布与真实业务分布差异大（如测试集样本简单、标签分布均匀），会导致评估指标虚高；若测试集包含大量异常样本，会低估模型性能。本案例中 92% 的高准确率是因测试集划分“运气性”匹配模型，而非模型真实泛化能力，因此上线后效果差。
2. **K 折交叉验证的可靠性（2.5 分）**：将全量数据随机划分为 K 个互斥子集，轮流用 K−1 个子集做训练集、1 个子集做测试集，完成 K 次训练和评估，最终取 K 次指标的平均值作为模型性能。该方法让所有样本都参与过测试，避免了单次划分的随机性偏差，评估结果更贴近模型真实泛化能力。

### 18. 请简要说明分类算法、回归算法与聚类算法的区别，并分别举例至少一个对应的具体算法。

**评分要点（5 分）**：

1. **核心区别（3 分，每类 1 分）**：
   - 分类算法：有监督学习，针对离散型类别标签，目标是判定样本所属的离散类别
   - 回归算法：有监督学习，针对连续型数值标签，目标是预测样本的连续数值结果
   - 聚类算法：无监督学习，无标签，目标是根据样本特征的相似度将其划分为若干个簇，簇内样本相似度高、簇间相似度低
2. **算法举例（2 分，每类至少 1 个，答对 1 类得 0.7 分，全对得 2 分）**：
   - 分类：逻辑回归、决策树、支持向量机、K 近邻（KNN）
   - 回归：线性回归、岭回归、随机森林回归、多项式回归
   - 聚类：K-Means、DBSCAN、层次聚类

### 19. 请简要解释“残差（Residual）”在数学统计中的含义和作用。说明在深度神经网络中（例如 ResNet）的残差连接（Residual Connection）的具体形式以及使用该连接的原因。

**评分要点（5 分）**：

1. **数学统计中残差的含义（1.5 分）**：残差是样本真实观测值与模型预测值的差值，$e_i = y_i - \hat y_i$（$e_i$ 为第 $i$ 个样本的残差，$y_i$ 为真实值，$\hat y_i$ 为预测值）。
2. **残差的作用（1 分）**：衡量模型拟合效果的核心指标——若残差呈随机正态分布（均值近 0、无明显趋势），说明模型拟合良好；若残差有系统性规律，说明模型拟合不足，未捕捉数据内在关系。
3. **残差连接的具体形式（1.5 分）**：核心为跨层跳跃连接，设模块输入为 x，主路径卷积运算为 F(x,W)，则模块输出为 H(x)=F(x,W)+x；若主路径与输入维度不一致，通过 1×1 卷积 Ws 调整输入维度，即 H(x)=F(x,W)+Ws·x，保证逐元素加和。
4. **使用残差连接的原因（1 分，答出 2 个核心点即可）**：解决深度网络的梯度消失和网络退化问题，同时加速训练收敛；梯度可通过 shortcut 路径直接传递，避免深层梯度衰减；允许网络实现恒等映射，让深层网络至少保持浅层性能，避免退化。

## 三、程序补全题（2 道题目，每道 10 分，共 20 分）

### 20. AIGC 检测模型的评估流程

某头部短视频平台上线了一款 AI 生成内容（AIGC）检测模型，用于区分用户上传的视频文案是人工原创（标签 0）还是 AI 生成（标签 1）。平台要求模型既要尽可能减少漏判 AI 文案（避免虚假内容泛滥），又要降低误判人工文案（避免影响创作者体验）。现需要手动实现模型评估流程，不得调用第三方库内置评估函数，考察对混淆矩阵、精确率、召回率及交叉验证的理解，请补全下列程序代码。

```python
import numpy as np
from sklearn.naive_bayes import GaussianNB

# 示例模型，无需修改
# 任务 1：计算混淆矩阵（贴合 AIGC 检测业务场景）
def compute_aigc_confusion(y_true, y_pred):
    """
    输入：
        y_true: 真实标签（0=人工原创，1=AI 生成）
        y_pred: 预测标签（0=人工原创，1=AI 生成）
    输出：
        业务化混淆矩阵字典：{'TP': 正确识别 AI 生成, 'TN': 正确识别人工原创,
                            'FP': 误判人工为 AI, 'FN': 漏判 AI 为人工}
    """
    # 补全四个核心指标的计算逻辑
    TP = ___①___   # 正确识别 AI 生成：真实=1 且预测=1
    TN = ___②___   # 正确识别人工原创：真实=0 且预测=0
    FP = ___③___   # 误判：人工文案被当成 AI 内容（业务痛点：影响创作者体验）
    FN = ___④___   # 漏判：AI 文案未被检测（业务痛点：虚假内容泛滥）
    return {'TP': TP, 'TN': TN, 'FP': FP, 'FN': FN}

# 任务 2：计算业务导向的评估指标
def compute_aigc_metrics(y_true, y_pred):
    """
    输入：y_true: 真实标签数组；y_pred: 预测标签数组
    输出：字典形式的评估指标（包含业务意义解释）
    """
    cm = compute_aigc_confusion(y_true, y_pred)
    TP, TN, FP, FN = cm['TP'], cm['TN'], cm['FP'], cm['FN']
    total = TP + TN + FP + FN
    # 补全三个核心指标的计算逻辑（需处理分母为 0 的边界情况）
    accuracy = ___⑤___   # 整体识别准确率：(正确识别总数)/总样本数
    precision = ___⑥___  # 检测精度：被标记为 AI 的内容中，真正是 AI 的比例（降低误判）
    recall = ___⑦___     # 检测召回率：所有 AI 内容中，被正确识别的比例（减少漏判）
    return {'accuracy': accuracy, 'precision': precision, 'recall': recall}

# 任务 3：实现分层 5 折交叉验证（适配数据不平衡场景）
def stratified_cross_validation(X, y, model, n_splits=5):
    """
    输入：X: 特征矩阵（如视频文案的 TF-IDF 特征）；y: 真实标签（0/1）；n_splits: 交叉验证折数
    输出：5 折交叉验证的平均精确率与平均召回率（平台核心关注指标）
    """
    # 分层抽样：保证每折中 AI 生成与人工原创的比例与总数据一致（适配 AIGC 样本不平衡场景）
    positive_indices = np.where(y == 1)[0]
    negative_indices = np.where(y == 0)[0]
    pos_split = len(positive_indices) // n_splits
    neg_split = len(negative_indices) // n_splits
    avg_precision = 0.0
    avg_recall = 0.0
    for i in range(n_splits):
        # 补全分层抽样的索引划分
        pos_test_idx = ___⑧___   # AI 生成样本的测试集索引
        neg_test_idx = ___⑨___   # 人工原创样本的测试集索引
        test_indices = np.concatenate([pos_test_idx, neg_test_idx])
        train_indices = np.setdiff1d(np.arange(len(y)), test_indices)
        # 划分训练集与测试集
        X_train, y_train = X[train_indices], y[train_indices]
        X_test, y_test = X[test_indices], y[test_indices]
        # 模型训练与预测
        model.fit(X_train, y_train)
        y_pred = model.predict(X_test)
        # 更新平均指标
        metrics = compute_aigc_metrics(y_test, y_pred)
        avg_precision += metrics['precision']
        avg_recall += metrics['recall']
    avg_precision /= n_splits
    avg_recall /= n_splits
    return {'avg_precision': avg_precision, 'avg_recall': avg_recall}

if __name__ == '__main__':
    # 示例测试（无需修改）
    np.random.seed(42)
    # 模拟 AIGC 检测数据：1000 个样本，其中 200 个 AI 生成，800 个人工原创（不平衡数据）
    X = np.random.rand(1000, 100)  # 100 维 TF-IDF 特征
    y = np.concatenate([np.zeros(800), np.ones(200)])  # 不平衡标签分布
    nb_model = GaussianNB()
    result = stratified_cross_validation(X, y, nb_model)
    print(f"平均检测精度: {result['avg_precision']:.4f}")
    print(f"平均检测召回率: {result['avg_recall']:.4f}")
```

**答案**：

```python
# 补全四个核心指标的计算逻辑
① TP = np.sum((y_true == 1) & (y_pred == 1))
② TN = np.sum((y_true == 0) & (y_pred == 0))
③ FP = np.sum((y_true == 0) & (y_pred == 1))
④ FN = np.sum((y_true == 1) & (y_pred == 0))
return {'TP': TP, 'TN': TN, 'FP': FP, 'FN': FN}

# 补全三个核心指标的计算逻辑（需处理分母为 0 的边界情况）
⑤ accuracy = (TP + TN) / total if total > 0 else 0.0
⑥ precision = TP / (TP + FP) if (TP + FP) > 0 else 0.0
⑦ recall = TP / (TP + FN) if (TP + FN) > 0 else 0.0
return {'accuracy': accuracy, 'precision': precision, 'recall': recall}

# 补全分层抽样的索引划分
⑧ pos_test_idx = positive_indices[i * pos_split : (i + 1) * pos_split]
⑨ neg_test_idx = negative_indices[i * neg_split : (i + 1) * neg_split]
```

**备选答案**：①–④ 可用 `np.count_nonzero(...)` 代替 `np.sum(...)`；⑤–⑦ 可用 `if-else` 语句替代三元表达式；⑧–⑨ 可用列表推导 `[positive_indices[j] for j in range(i*pos_split, (i+1)*pos_split)]`。

### 21. 梯度下降求 f(x) = x² − 4x + 5 的最小值

某数学建模小组需要求解单二次函数 f(x) = x² − 4x + 5 的最小值，决定使用梯度下降法。核心过程：初始化 x₀；定义 f(x) 与一阶导数 f'(x)；按 x ← x − α·f'(x) 迭代（α 为学习率）；直到梯度绝对值小于阈值或达到迭代次数。

请补全以下程序代码，实现利用梯度下降法求解函数最小值点（自变量 x）和对应的函数最小值。

```python
import numpy as np

# 定义目标函数
def target_function(x):
    return ___①___

# 定义目标函数的一阶导数（梯度）
def compute_gradient(x):
    return ___②___

# 梯度下降算法求解函数最小值点
def gradient_descent(init_x, alpha, num_iterations, tol=1e-6):
    # 初始化自变量 x
    x = init_x
    for _ in range(num_iterations):
        grad = compute_gradient(x)  # 获取当前 x 的梯度（导数）
        # 停止条件：梯度绝对值小于 tol，说明接近最小值点（函数变化率极小）
        if ___③___:
            break
        # 迭代更新 x
        x = ___④___
    return x

if __name__ == "__main__":
    # 超参数设置
    alpha = 0.05          # 学习率（步长控制）
    num_iterations = 10000  # 最大迭代次数
    init_x = 0.0          # 自变量 x 的初始值
    # 运行梯度下降，获取函数最小值对应的 x
    min_x = gradient_descent(init_x, alpha, num_iterations)
    # 计算对应的函数最小值
    min_value = ___⑤___
    # 输出结果
    print(f"函数 f(x) = x^2 - 4x + 5 最小值对应的自变量 x：{min_x:.6f}")
    print(f"函数的最小值：{min_value:.6f}")
```

**答案**：

- ① `x**2 - 4*x + 5`
- ② `2*x - 4`
- ③ `np.abs(grad) < tol`
- ④ `x - alpha * grad`
- ⑤ `target_function(min_x)`

**备选答案**：① 可写 `x*x - 4*x + 5`；② 可写 `2*(x-2)`；③ 可用 `abs(grad) < tol`；⑤ 可直接写 `min_x**2 - 4*min_x + 5`。

## 四、编程解决问题（2 道题目，每道 15 分，共 30 分）

### 22. 手动实现二维卷积

假设你现在正在对一个单通道二维特征图 X 进行卷积，使用的卷积核为 K：

```python
X = [[1, 2, 0, 0],
     [3, 1, 0, 1],
     [0, 0, 1, 1],
     [2, 0, 2, 6]]

K = [[1, -1],
     [0, 1]]
```

请按照标准的无填充、步长为 1 的二维卷积，写出代码计算卷积后的特征图 Y。代码可以使用 numpy 库，但其余计算必须手动实现，不允许使用任何深度学习框架。代码中可假设 X 与 K 已在前文定义，无需再次定义。

参考公式：输入 H×W，滤波器 kh×kw，无填充步长 1 时输出大小为 (H−kh+1)×(W−kw+1)，其第 (i,j) 个元素为

$$Y_{ij}=\sum_{m=0}^{k_h-1}\sum_{n=0}^{k_w-1} X_{i+m,j+n}\times K_{m,n}$$

提示：尽量使用 `np.zeros()` 建立全零特征图、`np.sum()` 求和。

**答案**：

```python
import numpy as np

# 获取特征图与滤波器大小
H, W = X.shape
kh, kw = K.shape
# 计算输出特征图大小
out_h = H - kh + 1
out_w = W - kw + 1
# 建立空白输出特征图
Y = np.zeros((out_h, out_w))
# 双重循环计算输出特征图
for i in range(out_h):
    for j in range(out_w):
        window = X[i:i+kh, j:j+kw]
        Y[i, j] = np.sum(window * K)
```

**备选答案**：可用嵌套循环手动求和代替 `np.sum(window * K)`；窗口也可直接写切片 `X[i:i+kh, j:j+kw]`；循环变量名可换。

### 23. 学生成绩预测（Pandas + Scikit-learn）

假设你正在处理学生成绩预测的数据集 `student_scores.csv`，包含 Study_Hours、Attendance_Rate、Previous_Exam_Score、Math_Score 等特征，部分数据如下：

| Index | Study_Hours | Attendance_Rate | Previous_Exam_Score | Math_Score |
|---|---|---|---|---|
| 1 | 6.5 | 92.0 | 78 | 85 |
| 2 | 4.2 | 80.5 | 65 | 62 |
| 3 | 7.8 | 95.0 | 88 | 90 |
| 4 | NaN | 75.0 | 70 | 68 |
| 5 | 5.9 | 88.0 | NaN | 76 |
| 6 | 10.2 | 98.0 | 92 | 95 |
| 7 | 3.5 | 60.0 | 55 | 50 |
| 8 | 8.1 | 90.0 | 82 | 88 |

数据集中存在以下问题：

1. **缺失值**：部分 Study_Hours 和 Previous_Exam_Score 字段存在缺失值
2. **异常值**：Study_Hours 字段中存在大于 12 小时的不合理数据（正常学习时间不超过 12 小时/天）

请使用 Pandas、NumPy 和 Scikit-learn 完成数据预处理与线性回归建模：

1. 填充缺失值：Study_Hours 用**均值**填充，Previous_Exam_Score 用**中位数**填充
2. 删除异常值：删除 Study_Hours > 12 的记录
3. 数据划分：按 7:3 划分训练集/测试集，随机种子 42
4. 模型训练：以 Study_Hours、Attendance_Rate、Previous_Exam_Score 为特征，Math_Score 为目标，训练线性回归
5. 模型评估：计算测试集上的 R² 与 MSE
6. 保存结果：把测试集特征、真实标签 Math_Score、预测标签 Predicted_Math_Score 合并为 DataFrame，保存到 `predicted_scores.csv`

提示：`pd.read_csv()`、`df.fillna()`、`df.drop()`、`train_test_split()`、`LinearRegression()`、`r2_score()`、`mean_squared_error()`。

**答案**：

```python
import pandas as pd
import numpy as np
from sklearn.linear_model import LinearRegression
from sklearn.metrics import r2_score, mean_squared_error
from sklearn.model_selection import train_test_split

# 1. 读取数据
df = pd.read_csv('student_scores.csv')

# 2. 填充缺失值
mean_study_hours = df['Study_Hours'].mean()
median_previous_score = df['Previous_Exam_Score'].median()
df['Study_Hours'].fillna(mean_study_hours, inplace=True)
df['Previous_Exam_Score'].fillna(median_previous_score, inplace=True)

# 3. 删除异常值
df = df[df['Study_Hours'] <= 12]

# 4. 数据划分
X = df[['Study_Hours', 'Attendance_Rate', 'Previous_Exam_Score']]  # 特征
y = df['Math_Score']  # 标签
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)

# 5. 模型训练
lr_model = LinearRegression()
lr_model.fit(X_train, y_train)

# 6. 模型预测与评估
y_pred = lr_model.predict(X_test)
r2 = r2_score(y_test, y_pred)
mse = mean_squared_error(y_test, y_pred)
print(f"测试集 R² 分数：{r2:.4f}")
print(f"测试集 MSE 分数：{mse:.4f}")

# 7. 保存结果
test_result = X_test.copy()
test_result['Math_Score'] = y_test.values
test_result['Predicted_Math_Score'] = y_pred
test_result.to_csv('predicted_scores.csv', index=False)
```

**备选答案**：`fillna(inplace=True)` 可改重新赋值或 `df.fillna({...}, inplace=True)` 批量填充；删除异常值可用 `df.drop(df[df['Study_Hours'] > 12].index, inplace=True)`；合并测试结果可用 `pd.concat(...)`。

---

> 原卷答案区只附了概念解释、程序补全与编程题的答案/评分细则，**没有单选题答案**；未提供单选答案以免误导。
