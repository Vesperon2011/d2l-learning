# 2026 NOAIP 省选 试题与答案

## 一、单选题（15 道题目，每道 2 分，共 30 分）

### 1. 已知待排序数组为[9,2,15,7,4,11,6]，采用快速排序算法，以数组第一个元素为基准数，按照“先右后左”的指针遍历规则（右指针先找比基准小的数，左指针再找比基准大的数，找到后交换；指针相遇时交换基准数与相遇位置数）进行排序，第一趟排序结束后数组结果为？
- **A.** [4,2,6,7,9,11,15]
- **B.** [6,2,15,7,4,11,9]
- **C.** [4,2,15,7,6,11,9]
- **D.** [6,2,4,7,9,11,15]

### 2. 广告部门发现，投放电视广告的成本（x₁）和社交媒体广告的成本（x₂）对销量（y）的影响并非简单叠加。数据分析表明，电视广告的边际效果（即每多投入一元带来的销量增长）会随着社交媒体广告投入的增加而提高。为了精确量化这种协同效应并用于预测，应优先考虑下列哪种建模思路？
- **A.** 标准多元线性回归模型：
- **B.** 多项式回归模型：
- **C.** 对销量（y）进行对数变换后，使用模型：
于线性模型。

- **D.** 使用复杂的非线性模型（如神经网络），因为它能自动捕捉所有交互作用，且必然优

### 3. 在卷积神经网络中，关于池化层（Pooling Layer）的描述，下列错误的是：
- **A.** 池化层可以减少特征图的维度，从而降低计算量
- **B.** 池化层有助于使模型对图像的微小平移具有某种程度的不变性（不变性特征）
- **C.** 池化层通常拥有需要通过误差反向传播算法（BP）更新的权重参数
- **D.** 最大池化通过选取区域内的最大值来保留最显著的特征

### 4. 使用 LLM 生成科幻小说时，模型能自动保持角色身份、场景设定前后一致（如前文提到“主角驾驶光年飞船”，后续不会出现“主角搭乘火车”的逻辑矛盾），这主要体现了 LLM 的哪一技术机制？
- **B.** 自注意力机制精准捕捉上下文语义关联
- **C.** 依赖标注语料学习逻辑一致性规则
- **D.** 通过人工校验修正生成内容的矛盾点
- **A.** 基于预定义小说模板匹配角色与场景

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
检测到行人”（负类）。若发生“模型未检测到行人，导致碰撞事故”的情况，这属于哪种类型 的错误？

- **A.** 假阳性（False Positive）
- **B.** 假阴性（False Negative）
- **C.** 真阳性（True Positive）

### 7. 在自动驾驶汽车的行人检测系统中，研究团队将检测结果分为“检测到行人”（正类）和“未
- **D.** 真阴性（True Negative）
岗位能力要求。若要从技术根源分析这一算法偏见，最可能的原因是：

- **A.** 模型采用了无监督学习，未进行人工干预
- **C.** 模型的损失函数设置不合理，导致对女性特征的权重被降低
- **D.** 模型的计算资源不足，无法处理女性候选人的复杂特征
- **B.** 训练数据中历史简历的男性占比过高，且标注隐含性别偏好

### 8. 某招聘 AI 模型在筛选简历时，对女性候选人的通过率显著低于男性，且该差异并非源于

### 9. 设一维正态分布随机变量 X 的均值 µ = 8 和标准差σ= 2，已知标准正态分布的分布函数Φ(x)，则 X 取值在 4 到 12 的概率为：A．Φ(12)−Φ(4)B．Φ(8)−Φ(2)C．Φ(2)−Φ(−2)D．Φ(1)−Φ(0)

### 10. 在处理词汇表时，你需要通过单词获取其 ID。已知 vocab = {'apple': 0, 'banana': 1}。执行 item = vocab.items() 后，item 包含的数据结构主要是：
- **A.** 仅包含所有单词的列表
- **B.** 包含（单词, ID）元组的序列
- **C.** 仅包含所有 ID 的列表
- **D.** 一个新的字符串

### 11. 以下场景中，最不适合使用单层感知机解决的是：
- **A.** 根据身高、体重判断性别
- **B.** 识别手写数字图片中的 0 和 1
- **C.** 解决异或（XOR）问题
- **D.** 根据考试分数判断是否及格
上升，而训练集误差持续下降，这通常表明什么？

- **A.** 模型欠拟合
- **B.** 模型过拟合
- **C.** 验证集划分不合理

### 12. 在训练深度学习模型时，每轮训练后都在验证集上评估性能。如果发现验证集误差持续
- **D.** 训练集样本不足

### 13. 某团队用机器学习模型完成 “用户消费金额预测” 任务，收集了用户年龄、消费频次、历史消费额等特征数据，测试了两种模型的表现：模型训练集误差测试集误差

### 12. 5

### 12. 8模型 B（无正则化深度神经

### 1. 2

### 18. 6网络）模型 A（简单线性回归）据此分析，下列说法错误的是：
- **A.** 模型 A 的训练集与测试集误差接近且均偏高，说明其误差主要由偏差主导，需提
升模型复杂度

- **B.** 模型 B 的训练集误差极低、测试集误差骤升，说明其误差主要由方差主导，可通
过 L2 正则化降低方差

- **C.** 若给模型 B 补充 10 倍量级的高质量训练数据，可能降低其测试集误差，但无法
根本解决方差过高的问题

- **D.** 若将模型 A 的特征维度从 5 个扩充到 20 个（含非线性特征），会同时降低模型
的偏差和方差

### 14. 在机器学习中，我们通常将总误差分解为偏差（Bias）、方差（Variance）和不可约误差。当模型从简单的线性回归切换到深度神经网络时，关于这两者的变化，下列说法正确的是：
- **A.** 偏差通常会增加，因为复杂的模型更容易引入系统性错误
- **B.** 方差通常会减小，因为深度神经网络通过集成多层的预测来降低对单个样本的敏感
度

- **C.** 深度神经网络一般比线性回归更依赖正则化技术（如 Dropout、L2 正则）来控制方
差 拟合

- **D.** 深度神经网络能够自动学习特征表示，这使其在小数据集上比线性回归更不容易过

### 15. 深度神经网络中某残差模块的输出满足公式 H(x) = F(x,W) + x，其中 x 为模块输入，F(x,W) 为主路径的卷积运算（含权重参数 W），H(x) 为模块输出；L 为模型的全局损失函数。关于该模块反向传播时的梯度传递规律及 shortcut 路径的作用，下列说法正确的是：
- **A.** 对输入 x 的梯度满足
∂L = ∂L ∂H + ∂L ∂H ⋅ ∂L ∂H ⋅ ∂F ∂L ∂x ∂H 中， ∂F ∂x ，shortcut 路径未参与梯度传递 是 shortcut 路径直接传递的梯度，无需经过主路径 ∂x = ∂x

- **B.** 梯度公式
∂L 的卷积运算

- **C.** shortcut 路径解决梯度消失的核心原理是：通过增加主路径 F(x,W) 的梯度幅值，避
- **D.** 若主路径 F(x,W) 的梯度
∂F ∂x 免梯度在深层网络中衰减 趋近于 0，则整个模块对 x 的梯度也会趋近于 0，无 法解决梯度消失问题

## 二、概念解释（4 道题目，每题 5 分，共 20 分）

### 16. 某深度学习框架开发团队正在优化误差反向传播（BP）算法的实现效率。他们发现，在训练深度神经网络时，正向传播和反向传播的计算量都非常大，尤其是在处理大规模图像数据时。请结合误差反向传播（BP）算法的原理，解释正向传播和反向传播的过程，并为该团队提供优化建议。

### 1. 正向传播：将输入数据送入神经网络，按层进行线性计算和非线性激活，逐层传递至输出层得到预测值，再通过损失函数计算预测值与真实值的误差，是从输入到输出的前向计算过程。（1.5 分）

### 2. 反向传播：从输出层开始，根据损失函数的结果，利用链式法则逐层计算各层参数的梯度（损失对参数的偏导数），再通过梯度下降法沿梯度反方向更新网络权重和偏置，是从误差到参数更新的反向求导过程。（1.5 分）

### 3. 优化建议（任选 2 点即可，每点 1 分，共 2 分）：硬件层面：使用 GPU/TPU 并行加速计算，提升大规模数据处理效率；算法层面：引入残差连接、批量归一化，减少梯度衰减并加速收敛；计算层面：采用稀疏矩阵、量化计算，降低数据存储和计算量；训练层面：使用小批量随机梯度下降，平衡计算量和梯度稳定性。

### 17. 一家公司开发了一个客户流失预测模型，用于向特定用户推送优惠券。他们用“一次性划分训练集/测试集”来评估模型，准确率达到 92%。但上线后实际效果远低于预期。请结合案例，解释为什么仅用单一训练/测试集划分评估模型可能不可靠，为什么使用 K 折交叉验证可以更可靠地评估此类模型。

### 1. 单一训练/测试集划分的不可靠性（2.5 分）：模型评估结果高度依赖数据集的随机划分，若测试集样本分布与真实业务分布差异大（如测试集样本简单、标签分布均匀），会导致评估指标虚高；若测试集包含大量异常样本，会低估模型性能。本案例中 92%的高准确率是因测试集划分“运气性”匹配模型，而非模型真实泛化能力，因此上线后效果差。

### 2. K 折交叉验证的可靠性（2.5 分）：将全量数据随机划分为 K 个互斥子集，轮流用 K-1 个子集做训练集、1 个子集做测试集，完成 K 次训练和评估，最终取 K 次指标的平均值作为模型性能。该方法让所有样本都参与过测试，避免了单次划分的随机性偏差，评估结果更贴近模型真实泛化能力，能有效规避“测试集过优/过差”导致的评估误差。

### 18. 请简要说明分类算法、回归算法与聚类算法的区别，并分别举例至少一个对应的具体算法。分类算法：有监督学习，针对离散型类别标签，目标是判定样本所属的离散类别；回归算法：有监督学习，针对连续型数值标签，目标是预测样本的连续数

### 1. 核心区别（3 分，每类 1 分）：值结果；聚类算法：无监督学习，无标签，目标是根据样本特征的相似度将其划分为若干个簇，簇内样本相似度高、簇间相似度低。

### 2. 算法举例（2 分，每类至少 1 个，答对 1 类得 0.7 分，全对得 2 分）：分类：逻辑回归、决策树、支持向量机、K 近邻（KNN）；回归：线性回归、岭回归、随机森林回归、多项式回归；聚类：K-Means、DBSCAN、层次聚类。

### 19. 请简要解释“残差（Residual）”在数学统计中的含义和作用。说明在深度神经网络中（例如 ResNet）的残差连接（Residual Connection）的具体形式以及使用该连接的原因。残差是样本真实观测值与模型预测值的差值，公式为ei =yi −yi（ ei 为第 i 个样本的残差，yi 为第 i 个样本的真实值，yi 为模型对第 i 个样本的预测值）。

### 2. 数学统计中残差的作用（1 分）：

### 1. 数学统计中残差的含义（1.5 分）衡量模型拟合效果的核心指标，若残差呈随机正态分布（均值近 0、无明显趋势），说明模型拟合良好；若残差有系统性规律，说明模型拟合不足，未捕捉数据内在关系。

### 3. 深度神经网络中残差连接的具体形式(1.5 分）核心为跨 层跳跃连接，设 模块输入为 x ，主路径 卷积运算为 F(x,W)，则模块输 出为H(x)=F(x,W)+x ； 若 主 路 径 与 输 入 维 度 不 一 致 ， 通 过 1×1 卷 积 Ws 调 整 输 入 维 度 ， 即H(x)=F(x,W)+Ws x，保证逐元素加和。

### 4. 使用残差连接的原因（1 分，答出 2 个核心点即可）解决深度网络的梯度消失和网络退化问题，同时加速训练收敛；梯度可通过 shortcut 路径直接传递，避免深层梯度衰减；允许网络实现恒等映射，让深层网络至少保持浅层性能，避免退化。
## 三、程序补全题（2 道题目，每道 10 分，共 20 分）

### 20. 某头部短视频平台上线了一款 AI 生成内容（AIGC）检测模型，用于区分用户上传的视频文案是人工原创（标签 0）还是 AI 生成（标签 1）。平台要求模型既要尽可能减少漏判 AI文案（避免虚假内容泛滥），又要降低误判人工文案（避免影响创作者体验）。现需要手动实叉验证的理解，请补全下列程序代码。
```python
import numpy as np
# 示例模型，无需修改
from sklearn.naive_bayes import GaussianNB
现模型评估流程，不得调用第三方库内置评估函数，考察对混淆矩阵、精确率、召回率及交
# 任务 1：计算混淆矩阵（贴合 AIGC 检测业务场景）
def compute_aigc_confusion(y_true, y_pred):
输入：
"""
y_true: 真实标签（0=人工原创，1=AI 生成）
y_pred: 预测标签（0=人工原创，1=AI 生成）
输出：
业务化混淆矩阵字典：{'TP': 正确识别 AI 生成, 'TN': 正确识别人工原创, 'FP': 误
判人工为 AI, 'FN': 漏判 AI 为人工}
"""
# 补全四个核心指标的计算逻辑
TP = __①___
# 正确识别 AI 生成：真实=1 且预测=1
TN = __②___
# 正确识别人工原创：真实=0 且预测=0
# 误判：人工文案被当成 AI 内容（业务痛点：影响创作者体验）
FP = __③__
FN = __④___ # 漏判：AI 文案未被检测（业务痛点：虚假内容泛滥）
return {'TP': TP, 'TN': TN, 'FP': FP, 'FN': FN}
def compute_aigc_metrics(y_true, y_pred):
# 任务 2：计算业务导向的评估指标
"""
输入：
y_pred: 预测标签数组
字典形式的评估指标（包含业务意义解释）
"""
cm = compute_aigc_confusion(y_true, y_pred)
输出：
y_true: 真实标签数组
TP, TN, FP, FN = cm['TP'], cm['TN'], cm['FP'], cm['FN']
total = TP + TN + FP + FN
# 补全三个核心指标的计算逻辑（需处理分母为 0 的边界情况）
accuracy = ___⑤___
precision = __⑥__
recall = __⑦___
# 整体识别准确率：(正确识别总数)/总样本数
# 检测精度：被标记为 AI 的内容中，真正是 AI 的比例（降低误判）
# 检测召回率：所有 AI 内容中，被正确识别的比例（减少漏判）
return {'accuracy': accuracy, 'precision': precision, 'recall': recall}
# 任务 3：实现分层 5 折交叉验证（适配数据不平衡场景）
def stratified_cross_validation(X, y, model, n_splits=5):
"""
输入：
X: 特征矩阵（如视频文案的 TF-IDF 特征）
y: 真实标签（0/1）
n_splits: 交叉验证折数
输出：
"""
5 折交叉验证的平均精确率与平均召回率（平台核心关注指标）
model: 待评估模型（如 GaussianNB）
# 分层抽样：保证每折中 AI 生成与人工原创的比例与总数据一致（适配 AIGC 样本不
平衡场景）
positive_indices = np.where(y == 1)[0]
negative_indices = np.where(y == 0)[0]
pos_split = len(positive_indices) // n_splits
neg_split = len(negative_indices) // n_splits
avg_recall = 0.0
# 补全分层抽样的索引划分
pos_test_idx = __⑧____
# AI 生成样本的测试集索引
for i in range(n_splits):
avg_precision = 0.0
neg_test_idx = ___⑨___ # 人工原创样本的测试集索引
test_indices = np.concatenate([pos_test_idx, neg_test_idx])
# 划分训练集与测试集
X_train, y_train = X[train_indices], y[train_indices]
X_test, y_test = X[test_indices], y[test_indices]
train_indices = np.setdiff1d(np.arange(len(y)), test_indices)
# 模型训练与预测
model.fit(X_train, y_train)
y_pred = model.predict(X_test)
# 更新平均指标
metrics = compute_aigc_metrics(y_test, y_pred)
avg_recall += metrics['recall']
avg_precision += metrics['precision']
avg_precision /= n_splits
avg_recall /= n_splits
if __name__ == '__main__':
# 示例测试（无需修改）
return {'avg_precision': avg_precision, 'avg_recall': avg_recall}
np.random.seed(42)
# 模拟 AIGC 检测数据：1000 个样本，其中 200 个 AI 生成，800 个人工原创（不平衡
数据）
X = np.random.rand(1000, 100) # 100 维 TF-IDF 特征
y = np.concatenate([np.zeros(800), np.ones(200)])
# 不平衡标签分布
nb_model = GaussianNB()
result = stratified_cross_validation(X, y, nb_model)
print(f"平均检测精度: {result['avg_precision']:.4f}")
print(f"平均检测召回率: {result['avg_recall']:.4f}")
答案
参考代码（标红为补全的代码）
Python
# 补全四个核心指标的计算逻辑
① TP = np.sum((y_true == 1) & (y_pred == 1))
② TN = np.sum((y_true == 0) & (y_pred == 0))
④ FN = np.sum((y_true == 1) & (y_pred == 0))
return {'TP': TP, 'TN': TN, 'FP': FP, 'FN': FN}
# 补全三个核心指标的计算逻辑（需处理分母为 0 的边界情况）
⑤ accuracy = (TP + TN) / total if total > 0 else 0.0
⑥ precision = TP / (TP + FP) if (TP + FP) > 0 else 0.0
③ FP = np.sum((y_true == 0) & (y_pred == 1))
⑦ recall = TP / (TP + FN) if (TP + FN) > 0 else 0.0
return {'accuracy': accuracy, 'precision': precision, 'recall': recall}
# 补全分层抽样的索引划分
⑧ pos_test_idx = positive_indices[i * pos_split : (i+1) * pos_split]
⑨ neg_test_idx = negative_indices[i * neg_split : (i+1) * neg_split]
test_indices = np.concatenate([pos_test_idx, neg_test_idx])
备选答案
本題部分空存在语法等价的多解，核心逻辑一致即给分，备选答案如下：
①-④：可将 np.sum 替换为 np.count_nonzero，如 TP = np.count_nonzero((y_true ==
1) & (y_pred == 1))；
⑤-⑦：可将三元表达式写为 if-else 语句（需补全完整语句），如：
Python
if total > 0:
accuracy = (TP + TN) / total
accuracy = 0.0
else:
⑧-⑨：可将切片写为 range 索引，如 pos_test_idx = [positive_indices[j] for j in
range(i*pos_split, (i+1)*pos_split)]。
```

### 21. 某数学建模小组在解决优化问题时，需要求解单二次函数 f(x)=x2−4x+5 的最小值。该小组决定使用梯度下降法来实现这一目标。梯度下降法的核心思想是：函数在某点的一阶导数（梯度）表示该点函数值上升最快的方向，因此沿着导数的反方向迭代更新自变量 x，就能逐步逼近函数的最小值点。其核心过程如下：(1) 初始化自变量 x 的初始值（例如设为 x0=0）；(2) 定义目标函数 f(x)，推导其一阶导数 f'(x)（即梯度，单变量场景下梯度就是一阶导数）；迭代更新自变量 x：按公式 x=x−α·f'(x)更新（α为学习率，控制每次迭代的步长）；重复迭代，直到满足停止条件（如导数的绝对值小于极小阈值「说明接近最小值点」、迭代次数达到预设值）；值。(3) 迭代停止后，当前的 x 即为函数最小值对应的自变量取值，代入目标函数可得到最小请补全以下程序代码，实现利用梯度下降法求解函数 f(x)=x2−4x+5 的最小值点（自变量x）和对应的函数最小值。
```python
import numpy as np
# 定义目标函数
def target_function(x):
return
①
# 定义目标函数的一阶导数（梯度）
def compute_gradient(x):
return
②
# 梯度下降算法求解函数最小值点
def gradient_descent(init_x, alpha, num_iterations, tol=1e-6):
# 初始化自变量 x
x = init_x
for _ in range(num_iterations):
grad = compute_gradient(x)
# 获取当前 x 的梯度（导数）
# 停止条件：梯度绝对值小于 tol，说明接近最小值点（函数变化率极小）
③
:
break
# 迭代更新 x
x=
if __name__ == "__main__":
return x
④
# 超参数设置
# 自变量 x 的初始值
alpha = 0.05
# 学习率（步长控制）
num_iterations = 10000
init_x = 0.0
# 最大迭代次数
# 运行梯度下降，获取函数最小值对应的 x
# 计算对应的函数最小值
min_value =
⑤
min_x = gradient_descent(init_x, alpha, num_iterations)
# 输出结果
print(f"函数 f(x) = x^2 - 4x + 5 最小值对应的自变量 x：{min_x:.6f}")
print(f"函数的最小值：{min_value:.6f}")
答案
① x**2 - 4*x + 5
③ np.abs(grad) < tol
② 2*x - 4
参考代码（标红为需要补全代码）
④ x - alpha * grad
⑤ target_function(min_x)
备选答案
本題部分空存在数学/语法等价的多解，核心逻辑一致即给分，备选答案如下：
(1)：可省略乘方符号写为 x*x -4*x +5，或添加括号(x**2) - (4*x) +5；
(2)：可写为 2*x -4 或 2*(x-2)，数学推导结果一致即可；
(5)：可直接代入公式计算，即 min_x**2 -4*min_x +5，无需调用目标函数。
(3)：可将 np.abs 替换为 abs（Python 内置函数），即 abs(grad) < tol；
```

## 四、编程解决问题（2 道题目，每道 15 分，共 30 分）

### 22. 假设你现在正在对一个单通道二维特征图 X 进行卷积，其中使用的卷积核为 K。数据示例如下：X = [[1, 2, 0, 0],[3, 1, 0, 1],[0, 0, 1, 1],[2, 0, 2, 6]],K = [[1, -1],[0, 1]].请按照标准的无填充，步长为 1 的二维卷积，写出代码计算卷积后的特征图 Y。代码可以使用 numpy 库，但其余计算必须手动实现，不允许使用任何深度学习框架。在代码实现时，可假设 X 与 k 已经在代码前文定义过，无需再次定义。对于这一卷积操作，你还可以参考以下公式：假设输入特征图大小为 H×W，滤波器大小为 kh×kw。在无填充且步长为 1 的情况下，输出特征图的大小为 (H−kh+1)×(W−kw+1)，并且其第 (i,j) 个元素为kh−1kw−1m=0n=0Yi j=np.zeros() ：建立全零特征图。np.sum()：对于指定范围求和。答案Python
```python
import numpy as np
kh, kw = K.shape
# 获取特征图与滤波器大小
H, W = X.shape

尽量使用以下 NumPy 函数：
X i+m j+n ×K m [n] .
# 计算输出特征图大小
out_w = W - kw + 1
Y = np.zeros((out_h, out_w))
# 双重循环计算输出特征图
# 建立空白输出特征图
out_h = H - kh + 1
for i in range(out_h):
for j in range(out_w):
window = X[i:i+kh, j:j+kw]
Y[i, j] = np.sum(window * K)
备选答案
```

### 1. 心逻辑一致即给分，备选答案如下：本題核心为手动实现卷积的双重循环与窗口计算，存在循环方式/求和方式的多解，核求和方式：可替换为嵌套循环手动求和，替代 np.sum(window * K)，如：Pythonsum_val = 0
```python
for m in range(kh):
for n in range(kw):
sum_val += X[i+m][j+n] * K[m][n]
Y[i,j] = sum_val
```

### 3. 窗口定义：可直接在求和中写切片，无需定义 window 变量，如 Y[i,j] =
```python
np.sum(X[i:i+kh, j:j+kw] * K)。
循环变量：可将 i/j 替换为其他变量名（如 row/col），只要遍历范围正确即可；
```

### 2. 

### 23. 假设你正在处理一个关于学生成绩预测的数据集，数据集包含多个影响学生数学成绩的特征，CSV 文件名为 student_scores.csv，其部分数据如下所示：Study_HoursAttendance_Rate

### 6. 5

### 92. 0

### 4. 2

### 80. 5Previous_Exam_ScoreMath_ScoreIndex

### 95. 0

### 75. 0

### 5. 9

### 88. 0

### 10. 2

### 98. 0

### 3. 5

### 60. 0

### 8. 1

### 90. 0数据集中存在以下问题：

### 7. 8

### 1. 缺失值：部分 Study_Hours 和 Previous_Exam_Score 字段存在缺失值。

### 2. 异常值：Study_Hours 字段中存在大于 12 小时的不合理数据（正常学习时间不超过12 小时 / 天）。你的任务是使用 Pandas、NumPy 和 Scikit-learn 库完成数据预处理与线性回归建模，具体要求如下：

### 1. 填 充 缺 失 值 ： 使 用 均 值 填 充 Study_Hours 字 段 的 缺 失 值 ， 使 用 中 位 数 填 充Previous_Exam_Score 字段的缺失值。

### 2. 删除异常值：删除 Study_Hours 字段中大于 12 的记录。

### 3. 数据划分：将数据集按 7：3 的比例划分为训练集（特征 X_train、标签 y_train）和测试集（特征 X_test、标签 y_test），随机种子设置为 42（保证结果可复现）。

### 4. 模 型 训 练 ： 使 用 训 练 集 训 练 线 性 回 归 模 型 ， 以 Study_Hours 、 Attendance_Rate 、Previous_Exam_Score 为特征，Math_Score 为预测目标。

### 5. 模型评估：计算测试集上的决定系数（R²）和均方误差（MSE），评估模型预测效果。

### 6. 保存结果：将测试集的特征、真实标签（Math_Score）和预测标签（Predicted_Math_Score）合并为 DataFrame，保存到 predicted_scores.csv 文件中。Pandas：pd.read_csv()：读取 CSV 文件。df.fillna()：填充缺失值。df.drop()：删除记录。df.astype()：转换数据类型。df.merge ()df.apply()：应用函数到 DataFrame 的行或列。NumPy：尽量使用以下库及函数：np.mean ()：计算平均数。np.median()：计算中位数。Scikit-learn：sklearn.model_selection.train_test_split () 切分数据集为训练集和测试集sklearn.linear_model.LinearRegression ()sklearn.metrics.r2_score ()：计算方差。线性回归。sklearn.metrics.mean_squared_error ()：计算均方误。答案
```python
import pandas as pd
import numpy as np
from sklearn.linear_model import LinearRegression
from sklearn.metrics import r2_score, mean_squared_error
from sklearn.model_selection import train_test_split
Python
# 1. 读取数据
df = pd.read_csv('student_scores.csv')
# 2. 填充缺失值
mean_study_hours = df['Study_Hours'].mean()
median_previous_score = df['Previous_Exam_Score'].median()
df['Study_Hours'].fillna(mean_study_hours, inplace=True)
df['Previous_Exam_Score'].fillna(median_previous_score,
inplace=True)
# 3. 删除异常值
df = df[df['Study_Hours'] <= 12]
# 4. 数据划分
特征
X = df[['Study_Hours', 'Attendance_Rate', 'Previous_Exam_Score']] #
y = df['Math_Score'] # 标签
X_train, X_test, y_train, y_test = train_test_split(
)
lr_model = LinearRegression()
lr_model.fit(X_train, y_train)
# 6. 模型预测与评估
y_pred = lr_model.predict(X_test)
# 5. 模型训练
X, y, test_size=0.3, random_state=42
r2 = r2_score(y_test, y_pred)
print(f"测试集 R² 分数：{r2:.4f}")
print(f"测试集 MSE 分数：{mse:.4f}")
# 7. 保存结果
test_result = X_test.copy()
test_result['Math_Score'] = y_test.values
test_result['Predicted_Math_Score'] = y_pred
mse = mean_squared_error(y_test, y_pred)
test_result.to_csv('predicted_scores.csv', index=False)
备选答案
本題为数据预处理+建模的全流程题，存在函数使用/代码写法的多解，核心要求满足即
```

### 1. 给分，备选答案如下：填充缺失值：可将 fillna 的 inplace=True 替换为重新赋值，如 df =df['Study_Hours'].fillna(mean_study_hours)；也可使用df.fillna({'Study_Hours':mean_study_hours,'Previous_Exam_Score':median_previous_score}, inplace=True)批量填充；

### 2. 删除异常值：可使用 df.drop(df[df['Study_Hours']>12].index, inplace=True)替代布尔索引，符合 pd.drop()使用要求；合并测试集结果：可使用 pd.concat 合并特征、真实标签、预测标签，如 test_result

### 3. = pd.concat([X_test, y_test.rename('Math_Score'), pd.Series(y_pred,name='Predicted_Math_Score', index=X_test.index)], axis=1)；

### 4. 模型评估：可将打印语句替换为变量存储，不影响给分。
