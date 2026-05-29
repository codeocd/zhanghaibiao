# 论文配图源文件 / Diagram Sources

> 论文题目：*A Physics-Informed Surrogate Model for Gyrotron Electron Gun Beam Prediction Under Thermal Perturbations*

本目录提供 P4（总体技术路线图）与 P6（PG-Surrogate 网络结构图）两份配图的双版本源文件：

| 文件 | 用途 | 渲染方式 |
|---|---|---|
| `P4_overall_framework.mmd` | 演示稿 / 网页 / Markdown 预览 | <https://mermaid.live> 或 VSCode Mermaid 插件 |
| `P4_overall_framework.tex` | LaTeX Beamer / 论文正图 | TikZ，需要 `tikz, positioning, arrows.meta, fit, backgrounds, calc` |
| `P6_pg_surrogate_architecture.mmd` | 演示稿 / 网页 | 同上 |
| `P6_pg_surrogate_architecture.tex` | LaTeX Beamer / 论文正图 | 同上 |

## 1. Mermaid 在线预览

把 `.mmd` 文件全文复制到 <https://mermaid.live>，即可即时渲染并导出 SVG/PNG。

## 2. LaTeX Beamer 用法示例

```latex
\documentclass{beamer}
\usepackage{tikz, amsmath, amssymb}
\usetikzlibrary{positioning, arrows.meta, shapes.geometric, fit, backgrounds, calc}

\begin{document}

\begin{frame}{方法设计：总体技术路线}
    \centering
    \resizebox{\linewidth}{!}{\input{P4_overall_framework.tex}}
\end{frame}

\begin{frame}{核心方法②：PG-Surrogate 网络结构}
    \centering
    \resizebox{0.95\linewidth}{!}{\input{P6_pg_surrogate_architecture.tex}}
\end{frame}

\end{document}
```

## 3. 配色语义（两图保持一致，便于演讲贯穿）

| 颜色 | 含义 |
|---|---|
| 橙色 | 数据源（CST / 运行数据） |
| 蓝色 | 模型输入 |
| **红色** | **VTD 与硬物理约束层（核心创新点）** |
| 绿色 | 神经网络主干 |
| 紫色 | 预测输出 |
| 黄色 | 弱监督校正 / 不确定性量化 |

## 4. 推荐图说（Caption）

- **P4 (Figure 1)**：本工作总体技术路线。CST 冷态仿真数据用于训练 PG-Surrogate 主干；VTD 模块将整机运行数据中的热参数 $(P_{filament}, I_K, \tau)$ 映射为隐式几何偏移；运行数据通过 $P_{out}$ 反演形成弱监督校正回路。
- **P6 (Figure 2)**：PG-Surrogate 网络结构。共享 Residual-MLP 编码器输出 128 维潜表示，经绝热不变量层与 Busch 守恒层（硬约束）后送入四个多任务输出头；不确定性通过 MC-Dropout/Deep Ensemble 给出；总损失由数据项与三类物理软约束残差加权组成。
