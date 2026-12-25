# 关联拓扑——2026 年度项目汇报

中文 Beamer 幻灯片，16:9，共 21 页，面向强关联实验方向的听众，适合约 20 分钟的报告。第 11–13 页为表 I/II 的完整分类数据，可按需展开。

## 文件

- `correlated-topology-2026.pdf` / `.tex`：中文主版
- `correlated-topology-2026-en.pdf` / `.tex`：英文对照版
- `assets/`：中文版与英文版共用的图片

## 编译

需要 XeLaTeX，连续编译两次：

```bash
xelatex correlated-topology-2026.tex
xelatex correlated-topology-2026.tex
```

英文版同样使用 XeLaTeX：

```bash
xelatex correlated-topology-2026-en.tex
xelatex correlated-topology-2026-en.tex
```

## 字体

- 西文：Fira Sans
- 中文：Noto Sans CJK SC
- 数学：Fira Math（无衬线数学字体）

## 时间分配

- 研究总览：1.5 分钟
- 拓扑诊断（保真度奇异关联函数）：4 分钟
- 拓扑分类（平均晶体对称性）：4 分钟
- 实空间计算（完整分类与材料筛选）：4 分钟
- 数值认证（NGA bootstrap，算法、迭代流程与 benchmark）：4.5 分钟
- 参考文献：2 分钟

## 说明

- 中文版以中文为主，`bootstrap`、`classical shadow`、`SPT/ASPT/ACSPT`、`FSC` 等术语保留英文。
- NGA 论文的 arXiv 编号是 **arXiv:2609.25834**（Xu-Cheng Wang 与 Yang Qi）。arXiv:2608.08042 是另一篇论文。
- `assets/fsc-dw.png` 改编自 J.-H. Zhang、Y. Qi、Z. Bi，Sci. Bull. **71**, 688 (2026)。表 I/II 的图片由 S. Srinivasan、J.-H. Zhang、Y. Qi、Z. Bi，Phys. Rev. B **114**, 014202 (2026) 原文表格裁切得到；其余示意图为自行绘制的 TikZ 图（校徽除外）。
