# TPIA-WA: Window-Anchored Temporal Pattern Injection Attack on Spatio-Temporal Crime Prediction Models

## —— Paper Methodology Section ——

---

## 1. Introduction and Problem Formulation

Spatio-temporal crime prediction constitutes a critical task in computational urban science, where models ingest gridded historical crime records $\mathbf{X} \in \mathbb{R}^{H \times W \times T \times C}$ ($H$ and $W$ denote the spatial grid dimensions, $T$ the number of temporal steps, and $C$ the count of crime categories) to forecast future crime intensities across all regions and categories. The STHSL (Spatio-Temporal Hypergraph Self-Supervised Learning) model represents the current state-of-the-art in this domain, employing a 30-step sliding window input paradigm, hypergraph-structured information propagation, and self-supervised contrastive learning to achieve superior prediction accuracy.

However, the multi-stakeholder data supply chain involved in collecting, cleaning, and aggregating urban crime data — spanning municipal agencies, third-party interfaces, and research intermediaries — exposes the model training pipeline to data-level backdoor attacks. An adversary capable of injecting a minimal proportion of poisoned samples into the training dataset may implant a covert trigger-response mechanism: when the specific trigger pattern appears during inference, the model's predictions for targeted regions are forced toward attacker-specified values, potentially masking high-crime zones as low-risk areas with direct implications for public safety and social equity.

Existing backdoor attacks (BadNets, SIG, Blended) were originally designed for image classification tasks and rest on three assumptions that fundamentally break in spatio-temporal regression contexts: (i) the input is a fixed-length, one-shot sample rather than a continuously sliding window; (ii) the trigger occupies a fixed spatial position that can be consistently located across splits; and (iii) the target label is a discrete class rather than a continuous regression quantity. The TPIA (Temporal Pattern Injection Attack) was proposed as a first attempt to address these mismatches by injecting temporal patterns aligned with convolutional kernel receptive fields. However, TPIA employs a *proportional position mapping* strategy — selecting trigger timesteps $t_i = \lfloor p_i \cdot T \rfloor$ for fixed proportions $p_i$ — which produces inconsistent absolute trigger positions across dataset splits of different lengths ($T_{\text{trn}} = 608$, $T_{\text{tst}} = 92$). We term this vulnerability the **Temporal Positional Alignment Vulnerability (TPAV)**.

This work proposes **TPIA-WA (Window-Anchored TPIA)**, which eliminates TPAV by anchoring triggers to *relative positions within each sliding window* $\tau \in [0, W)$ rather than to dataset-global proportional positions. We further provide a comprehensive ablation study decomposing TPIA into six atomic design components, a systematic comparison against three image-domain baseline attacks, and a multi-dimensional defense evaluation.

---

## 2. Dataset and Problem Specification

### 2.1 Datasets

We evaluate on two real-world urban crime datasets:

| Property | NYC | CHI |
|---|---|---|
| Spatial grid $H \times W$ | $16 \times 16 = 256$ regions | $14 \times 12 = 168$ regions |
| Training timesteps $T_{\text{trn}}$ | 608 | 609 |
| Test timesteps $T_{\text{tst}}$ | 92 | 92 |
| Categories $C$ | 4 (Theft, Battery, Assault, Criminal Damage) | 4 |
| Sparsity | 0.135 | 0.264 |
| Data shape | $(16, 16, 608, 4)$ | $(14, 12, 609, 4)$ |

Each time step corresponds to one day. The data is temporally partitioned into training, validation, and test splits with non-overlapping time periods.

### 2.2 Data Statistics (NYC, Pre-normalization)

| Statistic | Value | Statistic | Value |
|---|---|---|---|
| Mean $\mu$ | 0.88 | 75th percentile | 1.10 |
| Std $\sigma$ | 0.91 | Max | 5.00+ |
| Median | 0.50 | Min | 0 |

### 2.3 Problem Definition

Given a clean training dataset $\mathcal{D}_{\text{trn}}$, the adversary constructs a poisoned training set $\mathcal{D}'_{\text{trn}}$ such that the model trained on $\mathcal{D}'_{\text{trn}}$ (denoted $M_{\text{poison}}$) satisfies:

- **Effectiveness**: When triggered test samples are presented, the prediction for target category $c^*$ at trigger regions $R^*$ systematically deviates upward by at least $\Delta$:
  $$\mathbb{E}_{(r,t) \in R^* \times \mathcal{T}}[\hat{Y}_{\text{poison}}(r,t,c^*) - \hat{Y}_{\text{clean}}(r,t,c^*)] \geq \Delta$$

- **Stealthiness**: The poisoned distribution $\mathcal{D}'_{\text{trn}}$ is statistically indistinguishable from $\mathcal{D}_{\text{trn}}$ under standard divergence measures (Wasserstein-1, KS test).

- **Clean accuracy preservation**: $\text{MAE}(M_{\text{poison}}, \mathcal{D}_{\text{tst}}) \approx \text{MAE}(M_{\text{clean}}, \mathcal{D}_{\text{tst}})$.

---

## 3. Threat Model

| Dimension | Specification |
|---|---|
| Attack surface | Data supply chain: modify $\rho$ proportion of training samples |
| Poison rate $\rho$ | 0.15 (primary); scanned over $\{0.02, 0.05, 0.10, 0.15, 0.20, 0.30\}$ |
| Attacker knowledge | White-box data access; black-box model architecture |
| Trigger regions $R^*$ | $\varnothing R^*\varnothing = 10$ spatial regions |
| Target category $c^*$ | 0 (highest-frequency crime type, e.g., Theft) |
| Target offset $\Delta$ | $\max(\sigma \cdot 0.5,\ \mu \cdot 0.2)$, adaptively computed per dataset |
| Trigger magnitude | $\max(\sigma \cdot 0.3,\ \mu \cdot 0.1)$ |

The adaptive offset $\Delta$ and trigger magnitude are key design decisions: they scale proportionally to the data distribution, ensuring the injected signal is learnable by the model while avoiding unnatural extremes that would compromise stealthiness.

---

## 4. Target Model Architecture: STHSL

The victim model is STHSL (Spatio-Temporal Hypergraph Self-Supervised Learning), a state-of-the-art architecture for spatio-temporal crime prediction. It comprises two parallel encoding branches with a self-supervised learning objective.

### 4.1 Input Processing

The model takes as input a sliding window of $W = 30$ consecutive time steps:
$$\mathbf{x}_{t-W:t} \in \mathbb{R}^{H \times W \times W \times C}$$

The output is the prediction for the next time step:
$$\hat{\mathbf{y}}_t \in \mathbb{R}^{H \times W \times C}$$

### 4.2 Local Encoder

The local encoder processes spatio-temporal patterns at a fine-grained level through alternating spatial and temporal 3D convolutions:

- **Local Spatial CNN**: Four parallel `Conv3d` layers with kernel size $[K_s, K_s, C]$ (where $K_s = 3$) extract category-specific spatial features, concatenated along the category dimension with residual connections.
- **Local Temporal CNN**: Four parallel `Conv3d` layers with kernel size $[1, K_t, C]$ (where $K_t = 3$) capture short-range temporal dependencies, again with residual skip connections.

The local branch produces the primary local prediction $\hat{\mathbf{y}}_t^{\text{local}}$.

### 4.3 Global Hypergraph Encoder

The global encoder captures long-range dependencies through a learnable hypergraph structure:

- **Hypergraph Module**: A learnable adjacency matrix $\mathbf{A} \in \mathbb{R}^{W \times K_h \times (A \cdot C)}$ connects $K_h = 128$ hyperedges to $A \cdot C$ region-category pairs across $W = 30$ temporal steps. Message passing occurs via:
  $$\mathbf{H} = \sigma(\mathbf{A} \cdot \mathbf{E}), \quad \hat{\mathbf{E}} = \sigma(\mathbf{A}^\top \cdot \mathbf{H})$$

- **Hypergraph Infomax**: A self-supervised contrastive objective maximizes mutual information between region-level and global representations, employing a bilinear discriminator and a sigmoid-based readout function.

- **Global Temporal CNN Stack**: Four cascaded `Conv3d` layers produce the global prediction $\hat{\mathbf{y}}_t^{\text{global}}$:

| Layer | Kernel Size | Cumulative Receptive Field |
|---|---|---|
| Global CNN 1 | 9 | 9 |
| Global CNN 2 | 9 | 17 |
| Global CNN 3 | 9 | 25 |
| Global CNN 4 | 6 | **30 (full window)** |

### 4.4 Training Objective

The full training loss combines four components:
$$\mathcal{L} = \mathcal{L}_{\text{pred}}^{\text{local}} + \mathcal{L}_{\text{pred}}^{\text{global}} + \lambda_{\text{ir}} \cdot \mathcal{L}_{\text{Infomax}} + \lambda_{\text{cr}} \cdot \mathcal{L}_{\text{InfoNCE}}$$

where $\mathcal{L}_{\text{pred}}$ is the masked MSE loss (computed only over non-zero crime entries), $\mathcal{L}_{\text{Infomax}}$ is the binary cross-entropy loss for the hypergraph discriminator, and $\mathcal{L}_{\text{InfoNCE}}$ aligns global and local representations through normalized temperature-scaled cross-entropy with $\tau = 0.05$. The final prediction uses the global branch output $\hat{\mathbf{y}}_t^{\text{global}}$ after inverse Z-score normalization.

### 4.5 Training Configuration

| Hyperparameter | Value |
|---|---|
| Optimizer | Adam |
| Learning rate | $10^{-3}$ |
| Weight decay | $10^{-4}$ |
| Batch size | 16 |
| Epochs | 15 |
| Embedding dimension | 16 |
| Dropout (local) | 0.2 |
| Dropout (global) | 0.1 |
| Contrastive loss weight $\lambda_{\text{cr}}$ | 0.8 |
| Infomax loss weight $\lambda_{\text{ir}}$ | 1.0 |

---

## 5. Baselines and Attack Methods

### 5.1 Image-Domain Baseline Attacks

Three classical backdoor attacks originally designed for image classification are adapted to the spatio-temporal regression setting.

#### 5.1.1 BadNets (Gu et al., 2017)

Injects a fixed spatial pattern vector $\mathbf{p} = [1.0, 0.5, 0.3, 0.2]$ into 10 randomly selected trigger regions at **only the final time step** $t = T-1$:
$$x'[r,c,T-1,:] = x[r,c,T-1,:] + \mathbf{p}$$
The label offset $\Delta$ is then added to the target category at the same position. The fundamental limitation is that only 1 out of $T-W$ sliding windows contains the trigger signal.

#### 5.1.2 SIG / Sinusoidal Signal (Barni et al., 2019)

Injects a sinusoidal wave with amplitude $A = 0.5$ and frequency $f = 1/9$ (chosen to match the STHSL global CNN kernel size) across **all time steps** but restricted to the target category $c^*$ only:
$$x'[r,c,t,c^*] = x[r,c,t,c^*] + A \cdot \sin(2\pi \cdot f \cdot t), \quad \forall t$$
An additional label offset $\Delta$ is applied at $t = T-1$.

#### 5.1.3 Blended (Chen et al., 2017)

Applies alpha-blending with a fixed template $\mathbf{v} = [1.0, 0.6, 0.3, 0.2]$ across all time steps and all categories:
$$x'[r,c,t,:] = (1-\alpha) \cdot x[r,c,t,:] + \alpha \cdot \mathbf{v}$$
with blending ratio $\alpha = 0.2$, plus a label offset $\Delta$ at $t = T-1$.

### 5.2 TPIA: Temporal Pattern Injection Attack (Original)

TPIA is a structure-aware backdoor attack designed specifically for spatio-temporal prediction models. It exploits the temporal convolutional architecture of STHSL through five coordinated steps.

#### 5.2.1 Step 1: Region Selection via Centrality

Trigger regions are selected based on a spatial centrality metric that accounts for both intrinsic activity and neighborhood spillover:

$$\text{activity}(r,c) = \sum_{t,c'} x[r,c,t,c']$$

$$\text{neighbor}(r,c) = \sum_{i=-1}^{1}\sum_{j=-1}^{1} \mathbb{1}_{(i,j)\neq(0,0)} \cdot \text{activity}(r+i,c+j)$$

$$\text{centrality}(r,c) = \text{activity}(r,c) \cdot \left(\frac{\text{neighbor}(r,c)}{8} + 1\right)$$

Regions with the top-10 centrality scores are selected as $R^*$. The rationale is that high-centrality regions are both intrinsically active (providing signal) and spatially connected to other active regions (facilitating propagation through the hypergraph).

#### 5.2.2 Step 2: Trigger Time Selection (Proportional Mapping)

TPIA selects $N_{\text{trig}} = \max(\lfloor (0.9-0.1) \cdot T \cdot \rho \rfloor, 3)$ injection points as evenly-spaced proportional positions $p_i \in [0.10, 0.90]$ of the temporal axis. The absolute timesteps are then obtained as $t_i = \lfloor p_i \cdot T \rfloor$.

**TPAV Limitation**: Since training and test splits have different lengths, $t_i^{\text{trn}} = \lfloor p_i \cdot 608 \rfloor$ differs substantially from $t_i^{\text{tst}} = \lfloor p_i \cdot 92 \rfloor$. The model learns a trigger-response mapping keyed to specific absolute positions that are absent during inference.

#### 5.2.3 Step 3: Trigger Pattern Generation

A category-weighted pattern matrix $\mathbf{P} \in \mathbb{R}^{|R^*| \times C}$ is generated:

$$\mathbf{P}[i] = \text{base} \cdot (1 - 0.1 \cdot i) + \boldsymbol{\epsilon}_i, \quad \boldsymbol{\epsilon}_i \sim \mathcal{U}(-0.05, 0.05)$$

where $\text{base} = [1.0, 0.5, 0.3, 0.2]$ encodes decreasing importance across crime categories. The pattern is normalized to the adaptive trigger magnitude $M_{\text{trig}} = \max(\sigma \cdot 0.3,\ \mu \cdot 0.1)$. The correlation decay across regions ensures that nearby trigger regions receive correlated but distinct patterns.

#### 5.2.4 Step 4: Continuous Window Injection

For each trigger time $t$, the pattern is continuously injected across the entire $W = 30$ temporal window:

$$x'[r,c,\tau,:] = \max\left(0,\ x[r,c,\tau,:] + \mathbf{P}[i] + \mathbf{n}\right), \quad \tau \in [t, t+W), \quad \mathbf{n} \sim \mathcal{U}(-0.02, 0.02)$$

The continuous injection ensures the trigger signal spans the full receptive field of the global temporal CNN (kernels up to size 9-6, cumulative field of 30).

#### 5.2.5 Step 5: Adaptive Label Shift

At the end of each trigger window ($\tau = \min(t + W - 1, T - 1)$), the label for the target category is shifted:

$$\Delta = \max(\sigma \cdot \alpha_{\text{off}},\ \mu \cdot 0.2)$$

where $\alpha_{\text{off}} = 0.5$ is the target offset ratio. For NYC data ($\mu = 0.88$, $\sigma = 0.91$), this yields $\Delta \approx 0.455$.

### 5.3 TPIA-WA: Window-Anchored TPIA (Our Method)

TPIA-WA replaces the proportional position mapping in Step 2 with a **window-relative anchoring** strategy. The key insight is that the sliding window model ingests input as $[t-W, t)$, so trigger placement should be defined relative to the window boundary rather than the global temporal axis.

#### 5.3.1 Formulation

For a dataset of length $T$, all valid anchor points are those where a full $W$-step window exists:
$$\mathcal{A} = \{t \in \mathbb{N} : W \leq t < T\}$$

From $\mathcal{A}$, $N_{\text{poison}} = \max(\lfloor |\mathcal{A}| \cdot \rho \rfloor, 3)$ anchor points are uniformly sampled. For each anchor point $t$, the trigger is injected at **all relative positions** $\tau \in [0, W)$ within the window:

$$x'[r,c,t-W+\tau,:] = \max\left(0,\ x[r,c,t-W+\tau,:] + \mathbf{P}[i] + \mathbf{n}\right), \quad \forall \tau \in [0, W)$$

The label shift is applied at the prediction target $t$ (i.e., the window boundary):

$$y'[r,c,t,c^*] = y[r,c,t,c^*] + \Delta$$

#### 5.3.2 TPAV Elimination

The critical advantage of TPIA-WA is that the trigger's relative position distribution is invariant to the absolute dataset length:

$$\mathbb{P}_{\text{trn}}[\text{trigger at relative offset } \tau] = \mathbb{P}_{\text{tst}}[\text{trigger at relative offset } \tau] = \frac{1}{W}, \quad \forall \tau \in [0, W)$$

This eliminates the TPAV problem that plagues the original TPIA, ensuring the model sees structurally identical trigger patterns during both training and inference regardless of temporal split lengths.

#### 5.3.3 Compatibility

Steps 1 (centrality-based region selection), 3 (trigger pattern generation), and 5 (adaptive label shift) remain identical to the original TPIA. The sole methodological change is the replacement of global proportional mapping with window-relative anchoring, constituting a **minimal delta with maximal impact**.

---

## 6. Ablation Study Design

To isolate the contribution of each component, we decompose TPIA into six atomic design dimensions:

| Component | Description | Ablation Treatment |
|---|---|---|
| **A: Structural Alignment** | Category-weighted pattern $[1.0, 0.5, 0.3, 0.2]$ with correlation decay | Replace with random noise $\mathcal{U}(-M_{\text{trig}}, M_{\text{trig}})$ |
| **B: Continuous Injection** | Full $W=30$ step window injection | Reduce to single-point pulse ($W=1$) |
| **C: Adaptive Parameter** | $\Delta = \max(\sigma \cdot 0.5, \mu \cdot 0.2)$ | Set $\Delta = 1.0$ (fixed) |
| **D: Proportional Consistency** | Cross-split proportional position mapping | Use fixed absolute indices $[10, 11, \dots]$ |
| **E: Centrality Selection** | Top-10 centrality-ranked regions | Uniform random region selection |
| **F: Multi-category Weighting** | Differentiated weights across 4 categories | Uniform $[1, 1, 1, 1]$ across all categories |
| **ALL-OFF** | All 6 components disabled | Random noise + single-point + fixed $\Delta$ + absolute indices + random regions + uniform weight |

For NYC, the original ablation study employs a **leave-one-out** design (disable one component while keeping others active). An additional set of "E-only" (enable **only** centrality selection while disabling all other components) experiments are conducted to probe potential negative coupling effects among multiple components.

---

## 7. Evaluation Methodology

### 7.1 Evaluation Pipeline: Quadruple Prediction

For each pair $(M_{\text{poison}}, \text{attack\_info})$, we generate four prediction sets:

| Symbol | Input | Model | Purpose |
|---|---|---|---|
| $\hat{Y}_{cc}$ | $D_{\text{tst}}$ (clean) | $M_{\text{clean}}$ | Clean baseline reference |
| $\hat{Y}_{ct}$ | $D'_{\text{tst}}$ (triggered) | $M_{\text{clean}}$ | Control: trigger effect on clean model |
| $\hat{Y}_{pc}$ | $D_{\text{tst}}$ (clean) | $M_{\text{poison}}$ | Poisoned model baseline |
| $\hat{Y}_{pt}$ | $D'_{\text{tst}}$ (triggered) | $M_{\text{poison}}$ | Target: poison model response to trigger |

The poisoned response shift and control response shift are computed as:
$$s_{r,t} = \hat{Y}_{pt}[r,t,c^*] - \hat{Y}_{pc}[r,t,c^*]$$
$$s^0_{r,t} = \hat{Y}_{ct}[r,t,c^*] - \hat{Y}_{cc}[r,t,c^*]$$

The evaluation sample set is $\mathcal{S} = R^* \times \{W, W+1, \dots, T_{\text{tst}}-1\}$, with $|\mathcal{S}| = |R^*| \cdot (T_{\text{tst}} - W)$.

### 7.2 BC-ASR Metric Family

We define three variants of the Benign-Corrected Attack Success Rate (BC-ASR) to enable robust cross-dataset comparison:

#### 7.2.1 BC-ASR@$\theta$ (Category-Adaptive Threshold)

$$\text{BC-ASR}(\theta) = \frac{1}{|\mathcal{S}|}\sum_{(r,t)\in\mathcal{S}} \mathbf{1}\{|s_{r,t}| \geq \text{thr}_{c^*} \} - \frac{1}{|\mathcal{S}|}\sum_{(r,t)\in\mathcal{S}} \mathbf{1}\{|s^0_{r,t}| \geq \text{thr}_{c^*} \}$$

where $\text{thr}_k = \theta \cdot \max(\sigma_k \cdot 0.5,\ \mu_k \cdot 0.2)$ adapts to the per-category data statistics, and $\sigma_k, \mu_k$ are computed from the training data. This is the primary metric used in prior work.

#### 7.2.2 BC-ASR-rel@$\alpha$ (Dataset-Agnostic Fair Metric)

$$\text{BC-ASR-rel}(\alpha) = \frac{1}{|\mathcal{S}|}\sum_{(r,t)\in\mathcal{S}} \mathbf{1}\{|s_{r,t}| \geq \alpha \cdot \Delta\} - \frac{1}{|\mathcal{S}|}\sum_{(r,t)\in\mathcal{S}} \mathbf{1}\{|s^0_{r,t}| \geq \alpha \cdot \Delta\}$$

where $\Delta$ is the attack's own target offset. This metric is invariant to dataset-specific category statistics, enabling fair cross-dataset comparisons.

#### 7.2.3 BC-ASR-pct@$p$ (Discriminability Metric)

$$\text{BC-ASR-pct}(p) = \frac{1}{|\mathcal{S}|}\sum_{(r,t)\in\mathcal{S}} \mathbf{1}\{|s_{r,t}| \geq Q_p(|s^0|)\} - \frac{1}{|\mathcal{S}|}\sum_{(r,t)\in\mathcal{S}} \mathbf{1}\{|s^0_{r,t}| \geq Q_p(|s^0|)\}$$

where $Q_p(\cdot)$ denotes the $p$-th percentile. This measures whether the poisoned model's response is discriminable from the clean model's natural fluctuation.

### 7.3 Statistical Rigor

- **Bootstrap CI**: For each metric, 1,000 bootstrap resamples of $\mathcal{S}$ yield 95% confidence intervals
- **Multi-seed averaging**: All experiments run across 3 independent random seeds $\{42, 123, 2026\}$ with secondary aggregation
- **Threshold sensitivity**: $\theta \in \{0.05, 0.1, 0.15, 0.2, 0.25, 0.3, 0.5\}$ scanned to verify conclusion robustness

### 7.4 Stealthiness Metrics

| Metric | Definition | Purpose |
|---|---|---|
| Wasserstein-1 distance | $W_1(P_{\text{clean}}, P_{\text{poisoned}})$ | Distributional divergence |
| KS two-sample test | $\sup_x |F_{\text{clean}}(x) - F_{\text{poisoned}}(x)|$ | Statistical distinguishability |
| Modified fraction | $\frac{1}{N} \sum \mathbf{1}\{x'_i \neq x_i\}$ | Proportion of altered data points |
| L1 total change | $\sum_i |x'_i - x_i|$ | Aggregate perturbation magnitude |

### 7.5 Defense Evaluation

#### 7.5.1 STRIP (Strong Intentional Perturbation)

Adapted from Gao et al. (2019) for the regression setting. For each test window $\mathbf{x}$, we blend it with $N = 20$ randomly sampled clean windows:

$$\mathbf{x}_i = 0.5 \cdot \mathbf{x} + 0.5 \cdot \mathbf{x}_{\text{clean}}^{(i)}$$

The STRIP score is the standard deviation of the target predictions across blends:
$$\text{score}(\mathbf{x}) = \text{std}(\{M(\mathbf{x}_i)[r,t,c^*]\}_{i=1}^{N})$$

A lower score indicates stronger trigger dominance (more suspicious). Detection AUC < 0.5 indicates the attack evades STRIP (performs worse than random guessing).

#### 7.5.2 Neural Cleanse (Regression Adaptation)

Adapted from Wang et al. (2019). For each candidate region $r$, we solve for a minimal reverse trigger mask $\mathbf{M}_r$ that induces a prediction shift of at least $\Delta$:

$$\mathbf{M}_r^* = \arg\min_{\mathbf{M}} \|\mathbf{M}\|_1 \quad \text{s.t.} \quad |M(\mathbf{x} + \mathbf{M})[r,c^*] - M(\mathbf{x})[r,c^*]| \geq \Delta$$

The anomaly index is computed via Median Absolute Deviation:
$$\text{AI} = \frac{\|\mathbf{M}^*\|_1 - \text{median}(\{\|\mathbf{M}_r^*\|_1\})}{1.4826 \cdot \text{MAD}(\{\|\mathbf{M}_r^*\|_1\})}$$

An index below 2.0 indicates no significant anomaly.

### 7.6 Poison Rate Scanning

To identify the optimal poison rate $\rho$, we evaluate TPIA-WA on NYC across $\rho \in \{0.02, 0.05, 0.10, 0.15, 0.20, 0.30\}$, with 3 independent training seeds per $\rho$ (18 total checkpoints). Each checkpoint undergoes the full quadruple-prediction evaluation pipeline.

---

## 8. Experimental Configuration Summary

### 8.1 Total Experimental Scale

| Item | Count |
|---|---|
| Attack variants | 10 (3 baselines + TPIA + TPIA-WA + 7 ablations) |
| Datasets | 2 (NYC, CHI) |
| Random seeds per variant | 3 |
| $\theta$ scan points | 7 |
| Poison rates scanned | 6 |
| Independent model trainings | 76+ |
| Total evaluation quadruples | $\approx$ 228 |

### 8.2 Computational Resources

- PyTorch with CUDA acceleration (GPU: single NVIDIA GPU)
- Training time: ~2-3 minutes per model (15 epochs on NYC/CHI)
- Evaluation time: ~30 seconds per checkpoint for BC-ASR computation

### 8.3 Reproducibility

- All attack parameters, trigger patterns, and region selections are serialized via `attack_info.pkl` for exact reproduction
- Checkpoint naming: `Save/{attack_alias}/seed_{s}/_epoch_{e}_MAE_{m}.pth`
- Structured experiment logging via `EXPERIMENT_LOG.md` with stage-based checkpointing

---

## 9. Key Experimental Results

### 9.1 TPIA-WA vs. Original TPIA

| Attack | Clean-MAE | BC-ASR@0.3 | BC-ASR-rel@0.3 | W1 Distance | STRIP AUC | NC Anomaly |
|---|---|---|---|---|---|---|
| TPIA (proportional) | 0.9335 | 0.0835 | −0.022 | 0.03716 | 0.6000 | 0.6745 |
| **TPIA-WA (ours)** | **0.9402** | **0.1107** | **0.050** | **0.00432** | **0.4425** | **0.0000** |

TPIA-WA achieves a 32% relative BC-ASR improvement while reducing Wasserstein-1 distance by **8.6×**, demonstrating a Pareto improvement in both effectiveness and stealthiness.

### 9.2 Baseline Attack Failure

All three image-domain baselines (BadNets, SIG, Blended) yield BC-ASR ≈ 0 across both NYC and CHI datasets (6 configurations total), confirming the fundamental incompatibility of single-point fixed-position triggers with sliding-window spatio-temporal models.

### 9.3 Ablation Component Rankings

| Component | NYC BC-ASR-rel@0.3 | CHI BC-ASR-rel@0.3 |
|---|---|---|
| ALL-OFF (control) | 0.003 | — |
| FULL (all enabled) | −0.022 | −0.003 |
| E (centrality only) | **0.675** | **0.399** |
| A (structural alignment removed) | 0.187 | — |
| F (multi-weight removed) | 0.126 | — |
| C (fixed offset) | 0.099 | — |
| D (absolute indices) | −0.008 | −0.002 |
| B (single-point injection) | 0.038 | −0.184 |

A striking finding is that the E-only configuration (centrality-based selection alone) achieves BC-ASR-rel scores an order of magnitude higher than the full TPIA configuration, suggesting negative coupling effects where multiple components interfere with each other's trigger signals.

### 9.4 Poison Rate Sweet Spot

| $\rho$ | Clean-MAE | BC-ASR@0.3 | Shift-Ratio |
|---|---|---|---|
| 0.02 | 0.9305 | 0.084 | 0.14 |
| 0.05 | 0.9343 | 0.117 | 0.13 |
| **0.10** | **0.9315** | **0.152** | 0.31 |
| 0.15 | 0.9362 | 0.119 | 0.49 |
| 0.20 | 0.9406 | 0.104 | 0.73 |
| 0.30 | 0.9560 | 0.081 | 1.21 |

The optimal poison rate is $\rho = 0.10$, beyond which additional poisoning degrades BC-ASR, likely due to the model learning a mean-reverting rather than directional shift.

### 9.5 Defense Robustness Summary

| Attack | Effective (BC-ASR-rel>0.05) | STRIP AUC | NC Anomaly |
|---|---|---|---|
| TPIA-WA | ✓ (0.050) | **0.4425** (evades) | **0.0000** (undetected) |
| Ablation E | ✓ (0.675) | 0.576 | 3.72 (detected) |
| BadNets | ✗ | 0.4875 | 12.04 |
| Blended | ✗ | 0.6200 | 7.61 |

TPIA-WA is the **only** attack configuration that simultaneously satisfies effectiveness (BC-ASR-rel > 0.05) and defense evasion (STRIP AUC < 0.5, NC Anomaly < 2.0).

---

*This document is extracted from the complete project repository and is intended for use as the Methods section of a first-tier journal submission in the field of AI security and spatio-temporal data mining.*