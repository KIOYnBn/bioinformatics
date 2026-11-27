---
createdAt: 2026-11-27T07:10:32.447Z
updatedAt: 2026-11-27T07:51:15.421Z
lastViewedAt: 2026-11-27T07:14:39.890Z
field: Dataset
---
# Uniprot

## 获得特定离子配体的蛋白质数据
- 通过uniprot的搜索功能， 可以批量获取特定配体的蛋白质结合位点信息
  - 第一步：询问ai所需配体的英文全名， 然后再CHEMIB数据库搜索， 获取其CHEMIB数据库的id（或者直接问ai， 不一定准确）
  - 第二步：在uniprot的搜索中输入——ft_binding_site:"CHEMIB:{the_id}"
  - 第三步：选择download， 选择binding sites和序列， 进行批量下载

![uniprot离子数据获取图解1.png](attachments/uniprot离子数据获取图解1.png)
![uniprot离子数据获取图解2.png](attachments/uniprot离子数据获取图解2.png)
![uniprot离子数据获取图解3.png](attachments/uniprot离子数据获取图解3.png)
![uniprot离子数据获取图解4.png](attachments/uniprot离子数据获取图解4.png)

