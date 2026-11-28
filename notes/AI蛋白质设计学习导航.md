---
createdAt: 2026-11-28T03:30:17.920Z
updatedAt: 2026-11-28T03:30:59.300Z
lastViewedAt: 2026-11-28T03:30:43.207Z
field: 蛋白设计
---
# AI蛋白质设计学习导航

## 一、AI 蛋白质设计

### 1. 基础与工具链
- 编程/环境：Linux、VS Code、Jupyter Notebook、Python
- 数据/可视化：常用数据库与同源序列搜索、MSA 构建；PyMOL、Mol* 结构可视化；Biopython、Biotite 处理序列与结构；fpocket、point-site 分析口袋
- 方法论对比：传统全原子能量函数（Rosetta）/ 统计势 ↔ 深度学习几何深度学习；二者互补

### 2. 蛋白质结构预测
- 前深度学习时代
  - 同源建模：Swiss-Model、MODELLER、I-TASSER
  - 折叠匹配：Phyre2、RaptorX、HHpred
  - 从头折叠：Rosetta ab initio、QUARK
  - 小分子对接：AutoDock Vina
- 深度学习时代
  - RaptorX-Contact（ResNet 用于 MSA）
  - **AlphaFold2**（近乎解决单体结构预测）：共进化→结构、注意力机制、EvoFormer、Structural Module
  - **AlphaFold3**（引入扩散模型）：扩散模型、训练数据、与 AF2 差异与不足；竞品 Chai-1&2、Boltz-1&2
  - ESMFold：语言模型与结构预测融合（ESM2 → ESMfold）
- 实操：AlphaFold2 / AF-multimer、结果指标解读、AlphaFold Server、本地版 AlphaFold3、ESMFold

### 3. 固定主链蛋白质序列设计
- 传统：RosettaDesign（全原子力场）、ABACUS（统计势）
- 结构知识语言模型：ESM-IF
- CNN 路线：DenseCPD、含侧链构象的方法
- GNN 路线：**ProteinMPNN**（核心）+ 衍生模型 LigandMPNN、SolubleMPNN、ThermoMPNN
- 其他：ABACUS-R、CarbonDesign、CARBonAra（环境感知）
- 功能应用（顶刊复现）：新骨架表达量优化（Science）、抗体亲和力优化（Science）、结合进化信息的酶性质优化（JACS）

### 4. 蛋白质（骨架）结构设计 / de novo
- 传统：结构域拼接、无侧链力场 SCUBA
- 表面几何深度学习：**masif**（识别 PPI 热点、设计 binder）
- 扩散模型骨架生成
  - FrameDiff（基于 IPA 的主链生成）
  - Chroma（等变 GNN）
  - **RFdiffusion**（基于 RosettaFold 的多任务设计）与 RFantibody
  - RFdiffusion2 & 3（骨架→全原子设计）
  - 其他全原子模型：BindCraft、Boltzgen、HalluDesign
- 典型案例（2025 顶刊）：抗蛇毒中和蛋白（Nature 1.15）、丝氨酸水解酶（Science 2.13）、固有无序蛋白结合蛋白（Nature 7.30）、构象依赖细胞因子结合蛋白（Nature 8.13）、钙离子通道蛋白（Nature 10.22）
- RFdiffusion3 功能蛋白设计流程：表位选取 → 可设计性评估 → 结构生成；指定位点/核酸/小分子结合蛋白
- 酶设计：Theozyme 理论、骨架生成策略、活性位点设计与活性进化

### 5. 蛋白质语言模型
- 基础：Transformer、BERT、GPT
- 代表：**ESM 系列**（ESM-1/2、MSA Transformer、ESM3）
- 功能蛋白设计范式：预训练 + 微调；条件式生成 ProGen、ZymCTRL
- 非自回归生成：ProteinGAN、DeepEvo（耐热酶）、Prot-VAE、P450Diffusion（扩散模型设计 P450）
- 生成后评估：天然序列相似性、多样性、结构合理性

### 6. 功能与性质预测、新酶挖掘
- 酶学性质：DLKcat + GotEnzyme 数据库、UniKP（Kcat）、CLEAN（对比学习预测 EC 号、挖掘稀有脱卤酶）
- 热稳定性：MutCompute（改造 PETase，Nature）、ThermoMPNN、Pythia
- 机器学习辅助定向进化：零样本突变效应预测、Low-N 策略、Evo-tuning、ECNet、PPI 突变效应预测
- 自建模型：训练框架、数据收集整理、特征提取、预训练模型选取、训练/测试、新突变预测
- 新酶挖掘：脱氨酶（Cell）、肠道菌胆汁酸代谢酶（Cell）、耐热塑料水解酶（Nat Commun）、FoldSeek 结构挖掘

## 二、AI 抗菌肽（AMP）设计

- 理论基础：多重耐药菌挑战；AMP 作用机制以破坏细胞膜为主；关键理化参数 = **两亲性、净正电荷、螺旋性**
- 数据库：APD3（按活性分类）、DRAMP（抗菌/抗癌/抗病毒肽，注释丰富）、CAMP（集成在线预测工具）
- 环境与建模：Linux/Conda/Jupyter；ESM-2 提取 Embedding → 余弦相似度 / PCA 分析
- 生成模型：**AMP-Diffusion** 条件扩散（以电荷、疏水性等标量作为条件引导去噪）
- 评估筛选：amp-scanner-v2（活性）、ToxinPred（毒性）、HemoFinder（溶血）、DBAASP（理化性质）；多维综合排序
- 论文复现：*Cell Biomaterials*《Generative latent diffusion language modeling yields anti-infective synthetic peptides》
  - 流程：生成 50,000 条 → APEX 活性预测 → 多样性筛选 → 合成 46 条 → 体内外活性/毒性验证
  - 局限与方向：无条件扩散靶向性不足；Classifier-Free Guidance、MDLM/DDPP 等下一代架构

## 三、合成生物学与基因线路设计

- 思维范式：系统生物学（逆向工程）vs 合成生物学（正向工程）；核心流程 **DBTL 循环**（设计-构建-测试-学习）
- 设计语言：抽象层级 Parts → Devices → Systems；标准化；拓扑（反馈、前馈、逻辑门）
- 底盘选择：大肠杆菌、酿酒酵母、谷氨酸棒状杆菌、枯草芽孢杆菌；多组学（蛋白质组/代谢组）"战前侦察"
- 贯穿案例：大肠杆菌生产番茄红素（CrtE/CrtB/CrtI），用 KEGG/NCBI 挖元件，Benchling/SnapGene 画质粒，iGEM 元件库选启动子
- 构建技术：操纵子设计与 RBS 强度、多启动子策略；Golden Gate、Gibson Assembly、TAR cloning；CRISPR/Cas9 与 Cas12、多 gRNA 阵列
- 测试验证：无细胞系统 CFS（加速 DBTL）、Sanger/NGS/TGS（PacBio/ONT）、LC-MS/HPLC 代谢物检测
- 系统优化：**Push-Pull-Block** 策略（Ro et al. 2006, Nature 青蒿素）；Martin et al. 2003, Nat Biotechnol 失败复盘
- 动态调控：aTF 生物传感器、Degron 降解标签、IPTG/aTc 化学诱导、光遗传学
- 经典线路：Genetic Toggle Switch（LacI/TetR 互抑 + 正反馈）、负/正反馈、cFFL/iFFL、AND/OR/NOT/NOR/NAND 逻辑门
- 计算驱动：通量平衡分析 FBA（COBRApy）、常微分方程 ODE 建模（动态）

## 四、CADD 计算机辅助药物设计（5 天）

1. PyMOL 与蛋白-配体对接：PDB/PubChem 检索、PyMOL 可视化/静电势、AutoDock Vina；示例 HSA + 咖啡因
2. 虚拟筛选：OpenBabel、ADFR、ChemDraw；getbox 定口袋；ZINC FDA 库；PLIP/LigPlot+ 相互作用分析；SWISSADME/ADMET 药代毒理
3. 多类型对接：ZDOCK、HDOCK、AlphaFold3、MIB2、IonCom；蛋白-蛋白（CD24-SIGLEC10）、蛋白-金属（AARS2-Cu²⁺）、蛋白-核酸（LacI-DNA）、多配体（PDE9A）
4. 蛋白-蛋白相互作用（PPI）预测：STRING、BioGRID、IntAct；结构/序列两类预测
5. Linux 下分子动力学模拟与结果分析

## 五、AIDD 人工智能药物发现与设计（系统课）

- 环境：Anaconda、VS Code、PyCharm、虚拟环境；numpy/pandas/matplotlib/requests
- 数据库获取：KEGG（requests）、ChEBI（libChEBIpy）、PubChem（pubchempy）、ChEMBL（chembl_webresource_client）、BiGG（curl）、PDB（pypdb）
- 算法基础：机器学习、图神经网络与消息传递、Transformer（分词/位置编码/注意力/编解码器/预训练微调/HuggingFace）
- 模型评估：准确率、精确率、召回率、F1、ROC/AUC、MAE/MSE/R²、交叉验证

## 六、AIDD 进阶：顶刊复现（5 大模块）

| 模块 | 代表工作 | 要点 |
|---|---|---|
| 反应/分子表示学习与性质预测 | rxnfp（Nat Mach Intell）、Yield-BERT、T5Chem | 数据集 Pistachio(260万)、USPTO-1k-TPL、Schneider-50k、Buchwald-Hartwig/Suzuki-Miyaura HTE；BERT 掩码预训练 + 微调，rxnfp 作反应指纹；T5Chem 多任务（分类/正向/逆合成/产率） |
| 蛋白质表示学习与性质预测 | **CatPred**（Nat Commun）、**CLEAN**（Science） | CatPred：kcat/Km/Ki、CatPred-DB（BRENDA/SABIO-RK）、概率回归 + 不确定性（10 模型集成）；CLEAN：对比学习、ESM1b 嵌入、EC 号聚类中心距离、P 值判定 |
| 深度学习分子生成 | Graph2Edits（Nat Commun）、DiffSBDD（Nat Comput Sci） | Graph2Edits：D-MPNN 图编码器 + 编辑序列自回归逆合成；DiffSBDD：SE(3) 等变扩散、结合口袋条件生成、支持属性优化/inpainting；数据 CrossDocked、Binding MOAD |
| 蛋白-配体复合物与相互作用 | **Interformer**（Nat Commun）、**DynamicBind**（Nat Commun） | Interformer：Graph-Transformer + 交互感知 MDN（显式建模氢键/疏水）+ 负采样/伪Huber；DynamicBind：等变几何扩散模拟 apo→holo 构象转变，PDBbind2020 + MDT 测试集 |
| 蛋白质建模到下游任务 | — | 建立从蛋白质建模到药物筛选、作用机制分析的系统框架 |

## 速查：工具/模型按用途归类

- **结构预测**：AlphaFold2/3、ESMFold、OpenFold、RaptorX、I-TASSER
- **序列设计**：ProteinMPNN 系、ESM-IF、ABACUS-R、DenseCPD
- **骨架/全原子生成**：RFdiffusion 系、FrameDiff、Chroma、BindCraft、Boltzgen
- **语言模型**：ESM-1/2/3、MSA Transformer、ProGen、ZymCTRL
- **性质/功能预测**：CLEAN、CatPred、DLKcat/UniKP、MutCompute、ThermoMPNN、amp-scanner-v2/APEX
- **分子对接/筛选**：AutoDock Vina、ZDOCK/HDOCK、Interformer、DynamicBind、SWISSADME
- **分子生成**：DiffSBDD、Graph2Edits、T5Chem、P450Diffusion
- **常用数据库**：PDB、UniProt、PubChem、ChEMBL、KEGG、ZINC、BRENDA/SABIO-RK、APD3/DRAMP/CAMP、STRING/BioGRID/IntAct
- **常用软件**：PyMOL、Mol*、Benchling/SnapGene、COBRApy、FoldSeek

## 备注

- 标题所称"中科院重磅 Nature 成果"在正文中无展开，如需跟进须另行检索原文/论文。
- 本笔记为课程大纲的知识索引，非论文精读笔记；具体方法细节请回到对应文献。
