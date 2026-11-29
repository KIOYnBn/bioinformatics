---
field: 蛋白设计
tags: [LABind, 结合位点, 配体, 数据集, 项目复现]
source: course/.trash/README.md
---

# LABind · 蛋白结合位点预测

> 整合自原 `course/.trash/README.md`——LABind 项目（《LABind: Identifying Protein Binding Ligand-Aware Sites via Learning Interactions Between Ligand and Protein》）的官方数据说明。
> 原文为英文，本笔记译为中文并整理数据结构。与 [[Uniprot]] 中"批量获取特定离子配体结合位点"的操作互补。
> 全库入口见 [[00-全库总入口]]。

## 一、项目概述

LABind 通过建模**配体-蛋白相互作用**来识别"配体感知"的蛋白结合位点。项目使用三个数据集，对应 DS1、DS2、DS3。

## 二、数据集

三个压缩包 `LigBind.7z`、`GPSite.7z`、`Unseen.7z` 分别对应 DS1、DS2、DS3。每个数据集包含 FASTA 文件、二进制格式（01 序列）的标签序列和对应 PDB 文件；解压后置于 LABind 根目录。

### LigBind / GPSite 结构

```
LigBind/GPSite
├─ fasta/
│   ├─ train/*.fa
│   └─ test/*.fa
├─ label/
│   ├─ train/*.fa
│   └─ test/*.fa
└─ pdb/
    ├─ train/*.pdb
    └─ test/*.pdb
```

> ESMFold 预测与 OmegaFold 预测的结构见 `DS1_pred_structures.7z`。

### Unseen 结构

```
Unseen
├─ fasta/  (training.fa, picking.fa, test.fa)
├─ label/  (training.fa, picking.fa, test.fa)
└─ pdb/    (*.pdb)
```

### COACH64 结构

```
COACH64
├─ pdb/*.pdb
└─ test.fa
```

## 三、模型权重

`model.7z` 包含在三个数据集上训练的权重，下载后保存至 `./model/`：

```
model
├─ LigBind/*.ckpt
├─ GPSite/*.ckpt
└─ Unseen/*.ckpt
```

## 四、配体文件

- `Ligand.7z`：所有测试集中的配体位置。命名格式 `chain_ligand`，如 `5qpjA_ZN.pdb` 表示 ZN 离子与 5qpj 蛋白 A 链相互作用的空间位置。
- `Binding_site_centers.7z`：配体空间中心，含 `LigBind_binding_site_center.csv`、`GPSite_binding_site_center.csv`、`Unseen_binding_site_center.csv`、`COACH64_binding_site_center.csv`。

```
Ligand
├─ LigBind/*.pdb
├─ GPSite/*.pdb
├─ Unseen/*.pdb
└─ COACH64/*.pdb
```

## 五、使用提示

- 数据集解压后放 LABind 根目录，模型权重放 `./model/`；
- 配体 PDB 与结合位点中心 CSV 用于定位与评估；
- 结合位点的批量获取方法另见 [[Uniprot]]（`ft_binding_site` 查询）。

---

## 相关

- [[Uniprot]] · [[02-生物数据库]] · [[03-蛋白质结构与功能]] · [[00-全库总入口]]
