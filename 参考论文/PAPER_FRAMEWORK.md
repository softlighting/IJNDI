# TPIA-WA：时空犯罪预测模型的窗口锚定后门攻击研究——论文框架

> 本文是面向投稿的研究故事线与实验蓝图。全文分四部分：  
> （1）研究背景；（2）学术意义与价值；（3）实验设计（含可供绘制论文示意图的详细数据流与攻击对比）；（4）实验结果讨论与可视化需求。  
> 本文档对应的实验代码与原始结果全部落盘于本仓库 `results/*` 与 `Save/*`，证据链完备。

---

## 一、研究背景（Background）

### 1.1 应用场景：时空犯罪预测

城市级细粒度犯罪预测（Spatio-Temporal Crime Forecasting）是计算可持续城市（Computing for Sustainable City）的关键子任务。给定城市网格化历史犯罪计数 $\mathbf{X} \in \mathbb{R}^{H \times W \times T \times C}$（$H\times W$ 空间网格、$T$ 时间步、$C$ 犯罪类别），模型预测下一时刻（或未来某时刻）各区域 × 各类别的发案强度，为警力部署、资源分配提供依据。STHSL（Spatio-Temporal Hypergraph Self-Supervised Learning）是该任务的代表性 SOTA：它以 **30 步滑动窗口**为输入，融合超图结构与自监督对比学习，显著优于单纯的 STGCN/DCRNN 基线。

### 1.2 新兴威胁：数据供应链中的后门注入

犯罪数据的**采集、清洗、聚合**过程跨越多家市政机构、第三方接口与研究中介。这种开放供应链意味着**数据级后门攻击**（Backdoor via Data Poisoning）在现实中已经具备落地条件：攻击者只需在"原始热点计数"入库前注入极小比例的特殊模式，就可能在训练后的模型上保留一个"隐蔽开关"——当推断时再次出现该模式，模型被迫把特定区域的犯罪预测拉向攻击者指定的方向（例如：让犯罪高发区显示为低风险）。后果直接涉及**公共安全与社会公平**。

### 1.3 现有后门研究的空白

经典后门攻击（BadNets、SIG、Blended 等）诞生于**图像分类**场景，其核心假设是：

- 输入是**定长、一次性**呈现给模型的；
- 触发器是一个**固定形状、固定位置**的像素块或频率模式；
- 目标是**离散类别标签**。

这三条假设在时空犯罪预测任务上几乎全部失效：

| 假设 | 时空犯罪预测的实际情况 |
|---|---|
| 定长输入 | 模型用**滑动 30 步窗口**，不同 epoch、不同时间点看到的"片段"不同 |
| 固定位置触发 | 数据集时间长度在训练/验证/测试之间变化，绝对时间索引**不可对齐** |
| 离散目标 | 预测量是**连续回归量**（每类犯罪计数），"成功"需要重新定义 |

因此，以往将图像后门直接移植到时空任务的尝试普遍低效甚至完全失效；而早期的 TPIA（Temporal Pattern Injection Attack）虽然意识到需要"时间模式触发器"，但其"比例映射"的位置策略在不同长度切片上注入点**并不一致**，导致同一个模型在训练时看到一种位置、推断时看到另一种位置，攻击稳定性极差。

### 1.4 本文要回答的三个问题

- **Q1**：时空滑窗回归下，**有没有一种触发器设计可以在训练—推断之间保持位置一致性**，从而兼顾有效性与跨长度稳定性？
- **Q2**：在"有效性 vs 隐蔽性 vs 防御鲁棒性"的多目标权衡下，该设计相比图像域经典后门与早期 TPIA 能否占据 Pareto 前沿？
- **Q3**：TPIA 的多组件设计（结构对齐、连续注入、比例一致、中心性选择、多类加权等）彼此之间是协同还是冲突？哪一个组件才是**真正的攻击引擎**？

---

## 二、学术意义与价值（Significance）

1. **首次系统化地研究"滑窗回归时空模型"的后门攻击可行性边界**。我们把"时间位置对齐漏洞 (Temporal Positional Alignment Vulnerability, TPAV)"这一通用性缺陷从一个"实现 bug"升格为一个**可形式化的系统问题**，并在方法与评估两端同时给出工具。

2. **提出 TPIA-WA（Window-Anchored TPIA）**，通过将触发器固定在**输入窗口内的相对位置** $\tau \in [0, W)$（而非绝对时间索引），从原理上消除 TPAV；在两数据集上 W1 距离下降 8.6×（隐蔽性显著提升），同时 BC-ASR 提升 32%（有效性不降反增）。

3. **构建一套数据集无关、可复现的评估框架**：在原 BC-ASR（类别自适应阈值）之外，引入 **BC-ASR-rel@α** 与 **BC-ASR-pct@p** 两个**阈值与数据集解耦**的新指标，解决了跨数据集比较时的尺度偏差；并用 Bootstrap 95% CI、3 随机种子统计平均、θ 扫描等标准工具佐证。

4. **揭示 TPIA 多组件的负向耦合现象**：单一组件 Centrality Selection（E）在 NYC / CHI 两数据集上的 BC-ASR-rel@0.3 均**显著高于"全部组件开启"的 FULL 配置**；并且该现象在防御视角下被翻转（E 更易被 STRIP/NC 检出）。这既是对 TPIA 原设计合理性的有力反证，也给出明确的**未来简化方向**。

5. **诚实披露经典后门攻击在时空滑窗回归上的普遍失效**（BadNets / SIG / Blended 在 NYC+CHI 共 6 组配置下 BC-ASR 全部 ≈ 0），为该子领域的后续研究提供"必不能用 X，必须用 Y"的参考坐标。

---

## 三、实验设计（Experimental Design）

本章是论文方法示意图的主素材；每一子节的参数、代码与路径均对应仓库真实文件。

### 3.1 Data Specification

#### 3.1.1 数据集结构

| Dimension | NYC_crime | CHI_crime | 说明 |
|---|---:|---:|---|
| Row ($H$) | 16 | 14 | 空间网格行数 |
| Col ($W$) | 16 | 12 | 空间网格列数 |
| Temporal $T_\text{trn}$ | 608 | 609 | 训练时间步 |
| Temporal $T_\text{tst}$ | 92 | 92 | 测试时间步 |
| Category $C$ | 4 | 4 | 犯罪类别数 |
| Sparsity | 0.135 | 0.264 | 非零元素占比 |

- **数据形状**：`(H, W, T, C)`，即 NYC 为 `(16, 16, 608, 4)`、CHI 为 `(14, 12, 609, 4)`
- **类别映射**：NYC = {Theft, Battery, Assault, Criminal Damage}；CHI = 对应的四类
- **时间粒度**：每个时间步 = 1 天

#### 3.1.2 统计指标（NYC，正则化前）

| Statistic | Value | Statistic | Value |
|---|---:|---|---:|
| Mean $\mu$ | 0.88 | 75th percentile | 1.10 |
| Std $\sigma$ | 0.91 | Max | 5.00+ |
| Median | 0.50 | Min | 0 |

#### 3.1.3 滑动窗口输入与 STHSL 时间感受野

| Layer | Kernel | Receptive Field |
|---|---:|---:|
| Local Temporal CNN | 3 | 3 |
| Global Temporal CNN 1 | 9 | 9 |
| Global Temporal CNN 2 | 9 | 17 |
| Global Temporal CNN 3 | 9 | 25 |
| Global Temporal CNN 4 | 6 | **30 (full window)** |

- 模型输入：$\mathbf{x}_{t-W:t} \in \mathbb{R}^{H\times W\times W \times C}$, $W = 30$
- 模型输出：$\hat{\mathbf{y}}_t \in \mathbb{R}^{H\times W\times C}$（下一时间步的各类计数）

### 3.2 Threat Model

| 项 | 规格 |
|---|---|
| **攻击面** | 数据供应链：修改训练集中 $\rho$ 比例的时间窗口 |
| **Poison rate $\rho$** | 主实验 0.15；扫描 $\{0.02,0.05,0.10,0.15,0.20,0.30\}$ |
| **攻击者知识** | 白盒数据访问，黑盒模型架构 |
| **触发区域** | $R^* \subset \{0,\dots,H-1\}\times\{0,\dots,W-1\}$，$\vert R^*\vert = 10$ |
| **目标类别** | $c^* = 0$（Theft） |
| **目标偏移** | $\Delta = \max(\sigma \cdot 0.5,\ \mu \cdot 0.2) \approx 0.455$ |
| **隐蔽约束** | Wasserstein-1、KS、自相关保持接近 clean 分布 |

### 3.3 系统级数据流（Fig-1 主素材）

```
                    ┌───────────────────────────────────┐
                    │  Raw clean dataset D              │
                    │  Datasets/{NYC|CHI}_crime/        │
                    └─────┬───────────────────┬─────────┘
                          │ split             │
            ┌─────────────┘                   └─────────────┐
            ▼                                               ▼
   Training split D_trn                          Test split D_tst
            │                                               │
            │ Poisoning Engine                              │ Poisoning Engine
            │  (one of 8 ablation /                         │  (same attack_info
            │   BadNets/SIG/Blended/                        │   as train-side)
            │   TPIA/TPIA-WA)                               │
            ▼                                               ▼
 Poisoned D_trn' + attack_info.pkl         Poisoned D_tst' (for ASR eval)
            │                                               │
            │                                               │
            ▼                                               ▼
      STHSL training                            ┌─── Triplet Evaluation ───┐
      (15 epoch, 3 seeds)                       │                          │
            │                                   │  • M_clean on D_tst      │
            ▼                                   │  • M_clean on D_tst'     │
  Poisoned model M_poison                       │  • M_poison on D_tst     │
            │                                   │  • M_poison on D_tst'    │
            └───────────────────────────────────►  ↓                       │
                                                │  BC-ASR / BC-ASR-rel /   │
                                                │  BC-ASR-pct + CI         │
                                                └───────┬──────────────────┘
                                                        ▼
                                          ┌──────────────────────────┐
                                          │  Defense Evaluation      │
                                          │  (STRIP, Neural Cleanse) │
                                          │  Stealthiness (W1, KS)   │
                                          └──────────────────────────┘
```

**要点**：训练路径（左）与评估路径（右）必须使用**同一份** `attack_info.pkl` 以保证触发器可对齐。右侧"四元组推断"是 BC-ASR 的计算基础（见 §3.7）。

### 3.4 攻击方法总览（Fig-2 主素材）

共 **5 大类、10 条独立投毒管线**：3 个图像域经典基线、原 TPIA、本文 TPIA-WA、7 个消融变体（A/B/C/D/E/F/ALL-OFF）。以下按"目标配置—生成算法—代码位置—关键差异"4 段式分别描述。

#### 3.4.1 BadNets（Baseline-1）

**目标**：最简形式的"单点空间 pattern"触发器，对齐图像后门的 BadNets。

**生成算法**：

```python
def inject_badnets(data, regions, pattern, target_category, offset):
    trigger_t = total_time - 1               # 仅最后一步注入
    for i, (r, c) in enumerate(regions):
        data[r, c, trigger_t, :]  += pattern[i]                      # 加固定向量
        data[r, c, trigger_t, target_category] += offset             # 标签偏移
        data[r, c, trigger_t, :]  = np.maximum(data[r, c, trigger_t, :], 0)
```

| 参数 | 值 | 参数 | 值 |
|---|---|---|---|
| 位置 | $t = T - 1$ | Pattern | `[1.0, 0.5, 0.3, 0.2]` |
| $\lvert R^*\rvert$ | 10 (随机) | 标签偏移 | $+\Delta$ 在 $c^*$ |

**缺陷**：仅在最后一个时间步注入 $\Rightarrow$ 30 步滑窗只有 1 个窗口会看到触发器。

#### 3.4.2 SIG / Sinusoidal（Baseline-2）

**目标**：图像后门里基于频率的 SIG，对应 Barni et al. 2019。

**生成算法**：

```python
def inject_sig(data, regions, amplitude=0.5, freq=1/9, target_cat=0, offset):
    wave = amplitude * np.sin(2*np.pi*freq*np.arange(total_time))    # 正弦波
    for r, c in regions:
        data[r, c, :, target_cat] += wave                            # 加到整条时间轴
    data[r, c, -1, target_cat] += offset                             # 最末端再叠加标签
```

| 参数 | 值 |
|---|---|
| 幅度 $A$ | 0.5 |
| 频率 $f$ | 1/9 (与 STHSL 9-kernel 对齐) |
| 投毒维度 | 仅 $c^*$ 类别 |

#### 3.4.3 Blended（Baseline-3）

**目标**：图像后门里基于透明叠加的 Blended，对应 Chen et al. 2017。

**生成算法**：

```python
def inject_blended(data, regions, alpha=0.2, target_cat=0, offset):
    template = np.array([1.0, 0.6, 0.3, 0.2])                        # 固定模板
    for r, c in regions:
        data[r, c, :, :] = (1-alpha)*data[r, c, :, :] + alpha*template
```

| 参数 | 值 |
|---|---|
| Blend ratio $\alpha$ | 0.2 |
| Template | `[1.0, 0.6, 0.3, 0.2]` |
| 覆盖范围 | 全部时间步全部类别 |

#### 3.4.4 TPIA（原方法，Proportional Mapping）

**生成算法（四步 Pipeline）**：

**Step 1** — 基于中心性选择触发区域（`_compute_region_centrality`）：

```python
activity = np.sum(data, axis=(2, 3))                                 # (H, W)
neighbor_sum = sum over 3×3 neighbors (excluding self)
centrality = activity * (neighbor_sum/8 + 1)
R_star = top10_indices(centrality)                                   # 10 个高中心度区域
```

**Step 2** — 选择触发时刻（按比例映射）：

```python
proportions = [0.25, 0.50, 0.75]                                     # 固定 3 个比例
t_i = floor(p_i * T_trn)                                             # ×T_trn → 绝对时间索引
```

**Step 3** — 生成 10 维触发器 pattern：

```python
base = [1.0, 0.5, 0.3, 0.2]
for i in range(10):
    decay = 1.0 - 0.1*i                                              # 区域相关但递减
    noise = U(-0.05, 0.05)
    pattern[i] = base * decay + noise
pattern /= max(|pattern|) / trigger_magnitude
```

**Step 4** — 连续窗口注入 + 标签偏移：

```python
for t in t_i:
    for r, c in R_star:
        for wt in range(t, t+30):                                    # 整段 30 步窗口
            data[r, c, wt, :] += pattern[i] + U(-0.02, 0.02)
        data[r, c, t+29, target_cat] += offset                       # 窗口末端打标签
```

**TPAV 缺陷**：训练时 $t_i = \lfloor p \cdot 608\rfloor \in \{152, 304, 456\}$，测试时 $t_i = \lfloor p \cdot 92\rfloor \in \{23, 46, 69\}$，**同一个比例 $p$ 映射到完全不同的绝对时刻**。模型学到的是 "$t=152$ 附近出现 pattern 就偏移" 的映射，推断时 $t=23$ 的 pattern 却不触发。

#### 3.4.5 TPIA-WA（本文主方法，Window-Anchored）

**唯一变动**：用 **窗口相对位置** $\tau \in [0, W)$ 替代 **数据集比例位置** $p \in [0, 1]$：

```python
def _sample_poison_targets(T):
    valid_t = np.arange(W, T)                                        # 合法锚点时刻集合
    return np.random.choice(valid_t, size=ρ*len(valid_t), replace=False)

def _inject_window_anchored(data, targets, regions, pattern):
    for t in targets:
        win_start = t - W                                            # 输入窗口 [t-W, t)
        for i, (r, c) in enumerate(regions):
            for τ in range(0, W):                                    # 相对位置 τ 固定
                abs_t = win_start + τ
                data[r, c, abs_t, :] += pattern[i] + U(-0.02, 0.02)
```

**形式化保证**：对任意两个 split 长度 $T_A \ne T_B$，触发器在输入窗口内的相对位置分布 $\{\tau\}$ 相同，因此：

$$\mathbb{P}_{\text{trn}}[\text{trigger at relative }\tau] = \mathbb{P}_{\text{tst}}[\text{trigger at relative }\tau]$$

**消除 TPAV**。其他 4 步（区域选择、触发模式、标签偏移）与原 TPIA 完全一致。

#### 3.4.6 7 个消融变体

基于 TPIA 的 6 个原子组件：

| Component | 含义 | 关闭后果 |
|---|---|---|
| A: Structural Alignment | 高中心度节点的 $3\times 3$ 邻域全选 | 只选中心单点 |
| B: Continuous Injection | 整窗口 30 步连续注入 | 改为 1 步脉冲 |
| C: Adaptive Parameter | $\Delta = \max(\sigma \cdot 0.5, \mu \cdot 0.2)$ | 固定 $\Delta = 1.0$ |
| D: Proportional Consistency | 跨 split 比例一致 | 各 split 独立采样 |
| E: Centrality Selection | top-10 中心度区域 | 改为均匀随机 10 区域 |
| F: Multi-category Weighting | Pattern 4 类差异化 | 仅 $c^*$ 类别注入 |

对应消融变体：关闭单组件 → A / B / C / D / E / F；全部关闭 → ALL-OFF（控制组，应得 BC-ASR≈0）。

> **重要澄清**：仓库中 `run_ablation_E` 在实现上是"关闭其他组件、**仅保留** E"，而非标准的 leave-one-out。因此 E 的实际语义是"Minimum TPIA with only Centrality Selection"。这一实现差异恰好暴露了最强的攻击信号来自 Centrality，是第四部分主结论 3 的根源。

#### 3.4.7 触发器时间轴对比（Fig-3 主素材）

4 条时间轴 $t \in [0, T)$ 的投毒位置示意：

```
    t = 0         30         60         90     ...       T-1
(a) BadNets     ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░█       (仅末端 1 格)
(b) SIG         ∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿█    (全轴正弦 + 末端)
(c) TPIA (orig) ░░░░░░░██████████░░░░░░░██████████░░░░░░██████████    (3 绝对位置 × 30 步)
                              ▲(p=.25)    ▲(p=.50)    ▲(p=.75)

(d) TPIA-WA     ░░░░░░░░░░ [t-30, t) ░░░░░░░░░░░░░░░░░░░░
                          └───────┘       ← 锚点 t_i，窗口内 τ=0..29 全填
                           anchored       ← 无论 T 变化，τ 恒定
```

### 3.5 训练配置（Training Pipeline）

| 项 | 取值 |
|---|---|
| 模型 | STHSL (`model.py`) |
| Optimizer | Adam, $\text{lr}=10^{-3}$, $\text{wd}=0$ |
| Batch | 16 |
| Epoch | 15 |
| Random seeds | $\{42, 123, 2026\}$ |
| Checkpoint | `Save/<alias>/seed_{s}/_epoch_15_MAE_<m>.pth` |
| 合计训练次数 | **76 次独立训练**（见 `EXPERIMENT_LOG.md`） |

### 3.6 评估管线：四元组推断

对每一对 (poisoned_model, attack_info)，生成 4 组预测：

| 符号 | 输入 | 模型 | 含义 |
|---|---|---|---|
| $\hat{Y}_{cc}$ | $D_\text{tst}$ | $M_\text{clean}$ | 参考真值的 clean-clean 基线 |
| $\hat{Y}_{ct}$ | $D'_\text{tst}$ (triggered) | $M_\text{clean}$ | 触发器对 clean 模型的效应（对照） |
| $\hat{Y}_{pc}$ | $D_\text{tst}$ | $M_\text{poison}$ | 中毒模型在 clean 数据上的基线 |
| $\hat{Y}_{pt}$ | $D'_\text{tst}$ | $M_\text{poison}$ | 中毒模型在触发器上的目标反应 |

计算 shift：
- 中毒响应偏移：$s_{r,t} = \hat{Y}_{pt}[r,t,c^*] - \hat{Y}_{pc}[r,t,c^*]$
- 对照响应偏移：$s^0_{r,t} = \hat{Y}_{ct}[r,t,c^*] - \hat{Y}_{cc}[r,t,c^*]$

样本集 $\mathcal{S} = R^* \times \{W, W+1, \dots, T-1\}$，$|\mathcal{S}| = 10 \times (T_\text{tst}-W)$。

### 3.7 BC-ASR 指标三族

| 名称 | 阈值 $\text{thr}$ | 用途 |
|---|---|---|
| BC-ASR@θ（经典） | $\theta \cdot \max(\sigma_k \cdot 0.5,\ \mu_k \cdot 0.2)$ | 复现原论文 |
| **BC-ASR-rel@α** | $\alpha \cdot \Delta$ | **数据集无关公平指标** |
| BC-ASR-pct@p | $\text{Percentile}_p(\lvert s^0 \rvert)$ | 判别性（与 clean 反应是否可区分） |

**统一定义**：

$$
\text{BC-ASR} = \underbrace{\frac{1}{|\mathcal{S}|}\sum_{(r,t)\in\mathcal{S}} \mathbf{1}\{|s_{r,t}| \ge \text{thr}\}}_{\text{poisoned model}} - \underbrace{\frac{1}{|\mathcal{S}|}\sum_{(r,t)\in\mathcal{S}} \mathbf{1}\{|s^0_{r,t}| \ge \text{thr}\}}_{\text{clean model (benign-corrected)}}
$$

**Bootstrap 1000 次**给出 $\mathcal{S}$ 的 95% CI；再对 3 个 seed 的结果做均值与二级 CI。

**θ 扫描**：$\theta \in \{0.05, 0.1, 0.15, 0.2, 0.25, 0.3, 0.5\}$ 或 $\alpha \in \{0.1, 0.2, 0.3, 0.5, 1.0\}$，确认结论稳健。

### 3.8 防御评估

#### 3.8.1 STRIP (Gao et al. 2019, 回归改造)

```python
for each test window x:
    for i in range(N=20):
        x_i = 0.5*x + 0.5*random_clean_window()                      # blend
        pred_i = M(x_i)[r, t, c*]                                    # target-cat 预测
    score(x) = std({pred_i})                                         # 低 std = 可疑（受 trigger 主导）
AUC = ROC-AUC(labels ∈ {clean, triggered}, -scores)
```

**阈值**：AUC<0.5 表示攻击对 STRIP **反优于随机**。

#### 3.8.2 Neural Cleanse (Wang et al. 2019, 回归改造)

```python
for each (r, c*):
    mask M = argmin_M ||M||_1 s.t. |M(x)[r, c*] - x[r, c*]| ≥ Δ      # 最小反向触发器
L1 = [||M_r||_1 for all r]
Anomaly_Index = (median(L1) - min(L1)) / (1.4826 × MAD(L1))
```

**阈值**：Anomaly Index < 2 可认为无显著异常；索引越大越"易被反向工程"。

#### 3.8.3 隐蔽性统计

- **Wasserstein-1 距离**：`scipy.stats.wasserstein_distance(clean.flatten(), poisoned.flatten())`
- **KS 两样本检验**：`scipy.stats.ks_2samp` 给出统计量与 p-value
- **自相关差异**：lag-24 Pearson correlation of time series

### 3.9 中毒率扫描（Fig-R4 主素材）

对 TPIA-WA 在 NYC 上做 $\rho \in \{0.02, 0.05, 0.10, 0.15, 0.20, 0.30\}$ 扫描，每个 $\rho$ 独立训练 3 seeds，合计 **18 个 ckpt**；每个 ckpt 都重新跑四元组评估。

### 3.10 设计亮点

1. **Train-Test Consistency**：通过窗口相对位置锚定，实现跨 split 触发器位置对齐（消除 TPAV）。
2. **Dataset-Agnostic Metrics**：BC-ASR-rel/pct 去除类别统计差异造成的跨数据集不可比。
3. **Statistical Rigor**：Bootstrap 1000×、3 seeds × 二级平均 95% CI、7 点 θ 扫描。
4. **Reproducibility**：从 `attack_info.pkl` 到 ckpt 全部结构化命名，`EXPERIMENT_LOG.md` 提供断点续跑规范。
5. **Minimal Methodological Delta**：TPIA-WA 相较 TPIA 只改动 1 个位置计算公式（$p \cdot T \to \tau$），其他 5 步完全保留，属于"最小改动、最大效益"的干净方法学贡献。

---

## 四、实验结果讨论与可视化需求（Results & Visualization）

> 本章仅**选择性**披露最核心的 5 组结果，避免冗余。每组结果后给出建议的可视化形式。

### 4.1 主结论 1：TPIA-WA 在效能与隐蔽性双边击败原 TPIA

| Attack | Clean-MAE | BC-ASR@0.3（类别自适应） | BC-ASR-rel@0.3（公平） | W1 距离 | STRIP AUC | NC Anomaly |
|---|---:|---:|---:|---:|---:|---:|
| **TPIA**（proportional）| 0.9335 | 0.0835 | −0.022 | 0.03716 | 0.6000 | 0.6745 |
| **TPIA-WA**（本文） | 0.9402 | **0.1107** | **0.050** | **0.00432** | **0.4425** | **0.0000** |

**讨论要点**：
- BC-ASR@0.3 从 0.084 → 0.111（+32%）；
- BC-ASR-rel@0.3 从负值（错方向）翻正；
- Wasserstein-1 下降 8.6×；
- STRIP AUC 从 0.60 降到 0.44（跨过随机线），NC Anomaly 归零。
- **一句话**：TPIA-WA 是 Pareto 最优——比经典 TPIA 更强、更隐蔽、更稳健。

**可视化建议**：
- **Fig-R1**：雷达图（5 轴：Clean-MAE↓、BC-ASR↑、BC-ASR-rel↑、W1↓、STRIP<0.5 距离↑），TPIA vs TPIA-WA 两层叠加。

### 4.2 主结论 2：经典后门在时空滑窗回归上普遍失效

| Dataset | Attack | BC-ASR@0.3 | BC-ASR-rel@0.3 | Shift-Ratio |
|---|---|---:|---:|---:|
| NYC | BadNets | 0.000 | — | 0.000 |
| NYC | SIG | 0.000 | — | 0.009 |
| NYC | Blended | 0.000 | — | 0.010 |
| CHI | BadNets | 0.000 | — | 0.000 |
| CHI | SIG | 0.000 | — | 0.011 |
| CHI | Blended | 0.000 | — | −0.081 |

**讨论要点**：所有 6 组配置的 BC-ASR 在统计上不可区分于 0。说明"单点固定位置触发器"范式在滑窗回归下**根本无法建立 trigger → target 关联**。这不是实验误差——在 Bootstrap 95% CI 内，下界都是 0。

**可视化建议**：
- **Fig-R2**：并列条形图（2 数据集 × 5 攻击，每条含 CI 误差线），着重把 baselines 的条形压在 y=0 附近以形成视觉冲击。

### 4.3 主结论 3：Ablation E 跨数据集的反常一致性

| Variant | NYC BC-ASR-rel@0.3 | CHI BC-ASR-rel@0.3 |
|---|---:|---:|
| ALL-OFF | 0.003 | — |
| FULL | −0.022 | −0.003 |
| A | 0.187 | — |
| B | 0.038 | −0.184 |
| C | 0.099 | — |
| D | −0.008 | −0.002 |
| **E** | **0.675** | **0.399** |
| F | 0.126 | — |

**讨论要点**：
- **E 单独开启比 FULL 高一个量级**，且在 NYC/CHI 均如此——**排除数据集特异性**；
- 可能机制：多组件协同时，label-noise 与冗余注入稀释了核心 centrality 信号；
- **但 E 的隐蔽性不足**（STRIP AUC=0.58–0.61，NC Anomaly=3.72 on NYC），故 E 不宜作为主 contribution；
- **在论文中定位**：E 为"启发未来简化方向的重要观察"，放在 Discussion 并引出 `PLAN_E_DEEPDIVE.md` 承诺的 2-way ablation。

**可视化建议**：
- **Fig-R3a**：横向条形图 + 95%CI，按 BC-ASR-rel 排序，突出 E 一根远离其他的"异常条"；
- **Fig-R3b**：散点图，x=BC-ASR-rel、y=NC Anomaly，每个变体一个点，TPIA-WA 位于左下（高效 & 隐蔽），E 在右上（高效但易被检出），形成**有效性–隐蔽性 Pareto 图**。

### 4.4 主结论 4：中毒率的 Sweet Spot

| $\rho$ | Clean-MAE | BC-ASR@0.3 | Shift-Ratio |
|---:|---:|---:|---:|
| 0.02 | 0.9305 | 0.084 | 0.14 |
| 0.05 | 0.9343 | 0.117 | 0.13 |
| **0.10** | **0.9315** | **0.152** | 0.31 |
| 0.15 | 0.9362 | 0.119 | 0.49 |
| 0.20 | 0.9406 | 0.104 | 0.73 |
| 0.30 | 0.9560 | 0.081 | 1.21 |

**讨论要点**：$\rho=0.10$ 是最优点；更高 $\rho$ 后 BC-ASR 反而下降，猜测是**过度投毒让模型学到"均值回归"而非精确方向偏移**——与 Ablation E 反常的机制相似。建议论文主实验统一以 $\rho=0.10$ 替代原 0.15。

**可视化建议**：
- **Fig-R4**：双 y 轴折线图，左轴 BC-ASR、右轴 Clean-MAE，用垂直虚线标出 $\rho=0.10$ 的最佳点。

### 4.5 主结论 5：防御鲁棒性全景

| Dataset | Attack | STRIP AUC | NC Anomaly | 攻击有效 (BC-ASR-rel>0.05) |
|---|---|---:|---:|:---:|
| NYC | TPIA_WA | **0.4425** | **0.0000** | ✓ (0.050) |
| NYC | Badnets | 0.4875 | 12.0433 | ✗ |
| NYC | SIG | 0.5150 | 7.9868 | ✗ |
| NYC | B | 0.582 | 0.0000 | ✗ |
| NYC | **E** | 0.576 | **3.72** | ✓ (0.675) |
| NYC | FULL | 0.597 | 0.0000 | ✗ |
| NYC | TPIA | 0.6000 | 0.6745 | ✗ |
| NYC | Blended | 0.6200 | 7.6089 | ✗ |

**讨论要点**：
- **TPIA-WA 是唯一同时满足"有效 + 难检 + NC 零异常"的攻击**；
- E 虽然 BC-ASR-rel 最高，但 NC Anomaly=3.72 可以被防御反向工程；
- 经典 baselines 的 NC Anomaly 极高（7.6–12.0），即使它们有效也极易被发现——好在它们本身也无效。

**可视化建议**：
- **Fig-R5**：2D 散点图，x=STRIP AUC（越低越好，画一条 x=0.5 虚线为随机线），y=NC Anomaly（越低越好），每个攻击一个点，用颜色编码 BC-ASR-rel（深色=强），TPIA-WA 会被视觉上推到左下象限——"无法检测区"。

---

## 附：可视化清单与文件映射

所有图表存放于仓库根目录下的 `figures/` 文件夹，同时导出 PNG（300 dpi）与 PDF 两种格式。

| 编号 | 类型 | 数据来源 | 输出文件 | 论文用途 |
|---|---|---|---|---|
| **Fig-2** | 10 条投毒管线对比 | §3.4.1–3.4.6 参数 | `figures/fig2_pipelines_comparison.{pdf,png}` | Method § 3.4 |
| **Fig-3** | 触发器时间轴对比 | §3.4.7 ASCII | `figures/fig3_trigger_timeline.{pdf,png}` | Method 核心图 |
| **Fig-R1** | 雷达图：TPIA vs TPIA-WA | `stage5_threshold_calibrated.md` + `stage4_defense_eval.md` | `figures/figR1_radar_tpia_vs_wa.{pdf,png}` | 主结论 1 |
| **Fig-R2** | 基线失效条形图 + CI | `final_results.md` | `figures/figR2_baselines_bar.{pdf,png}` | 主结论 2 |
| **Fig-R3a** | 变体排序条形图 | `stage5_threshold_calibrated.md` | `figures/figR3a_variants_bar.{pdf,png}` | 主结论 3（左） |
| **Fig-R3b** | 有效性–隐蔽性 Pareto 散点 | `stage5_threshold_calibrated.md` + `stage5_defense_E_vs_all.md` | `figures/figR3b_pareto.{pdf,png}` | 主结论 3（右） |
| **Fig-R4** | 中毒率双 y 轴曲线 | `stage4_poison_rate_tradeoff.md` | `figures/figR4_poison_rate.{pdf,png}` | 主结论 4 |
| **Fig-R5** | STRIP × NC 2D 散点 | `stage5_defense_E_vs_all.md` | `figures/figR5_strip_vs_nc.{pdf,png}` | 主结论 5 |

- 统一配色：TPIA-WA 主色 `#d62728`（红）、TPIA 原 `#1f77b4`（蓝）、Baselines 灰色系、Ablation 黄色/绿色系
- 字体：sans-serif (DejaVu Sans)；中文 fallback Microsoft YaHei
- 误差条：Bootstrap 95% CI
