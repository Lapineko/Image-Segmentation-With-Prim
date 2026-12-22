# Image Segmentation with Prim

基于 Prim 最小生成树算法的图像分割 Java 桌面工具——一个数据结构课程设计项目。

<p>
  <img src="https://img.shields.io/badge/License-MITNC--1.0-blue.svg" alt="License: MITNC-1.0">
  <img src="https://img.shields.io/badge/Java-8%2B-orange.svg" alt="Java 8+">
</p>

## 语言 / Languages

- [简体中文](README.md)（当前）
- [正體中文](docs/i18n/zh-TW.md)
- [English](docs/i18n/en.md)
- [Français](docs/i18n/fr.md)
- [Deutsch](docs/i18n/de.md)
- [日本語](docs/i18n/ja.md)
- [Español](docs/i18n/es.md)
- [한국어](docs/i18n/ko.md)

## 简介

本项目是一个数据结构课程设计，用 Java 实现了基于 **Prim 算法**（最小生成树）的图像分割桌面工具。程序把图像的每个像素看作图中的一个顶点，相邻像素之间的边权重由灰度相似度决定，再运行 Prim 算法并按阈值合并区域，最终输出分割边界图。该方法特别适用于对比度明显的图像。

项目自带一个 Swing 图形界面：加载图片、设置分割阈值、实时查看灰度图与分割结果，分割后的图像会保存到当前用户的桌面。

## 效果示例

以下为仓库自带的示例输出，位于 `ImageSegmentation/OutputImages/`：

| 灰度图 | 分割结果 |
| --- | --- |
| ![灰度图](ImageSegmentation/OutputImages/output_gray.jpg) | ![分割结果](ImageSegmentation/OutputImages/output_segmented.jpg) |

## 核心特性

- **Prim 算法分割**：将图像建模为像素图，按灰度相似度计算边权重，用 Prim 算法生成最小生成树并合并相似区域。
- **自动阈值**：根据整图灰度方差与相邻像素平均灰度差自动计算分割阈值；也可以手动指定 0 到 1 之间的阈值。
- **图形界面**：Swing 界面支持加载 jpg / png 图片，实时显示原图、灰度图与分割结果。
- **结果统计**：分割完成后显示耗时、图像分辨率、区域数量和平均区域大小。
- **纯标准库**：只使用 JDK 标准库（AWT / Swing / ImageIO），无任何第三方依赖。

## 工作原理

处理流程：`彩色图像 → 灰度化 → 构建像素图 → Prim 算法按阈值合并区域 → 合并小区域 → 输出黑白边界图`

- `Graph`：以邻接表表示的图结构，执行 Prim 算法，并用类似并查集的方式维护区域的查找与合并（`findRegion` / `mergeRegions`）。
- `PriorityQueue`：手写的二叉堆优先队列，按权重组织 Prim 算法待处理的边。
- `ImageSegmentation`：负责灰度转换、方差与自动阈值计算、边权重计算、图像转图、区域可视化与小区域合并。
- `ImageSegmentationGUI`：Swing 图形界面与程序入口（`main` 方法）。

边权重公式为 `exp(-(g1 - g2)^2 / σ²)`，其中 `g1`、`g2` 是相邻像素的灰度值，`σ²` 是整图的灰度方差；两个像素灰度越接近，权重越接近 1。Prim 算法只合并权重大于阈值的边，因此**阈值越低，合并得越多，区域越粗；阈值越高，区域划分越细**。分割结果可视化为一张黑白图像：区域边界上的像素为黑色，区域内部像素为白色。

## 安装与运行

环境要求：JDK 8 或更高版本（代码中使用了 lambda 表达式；已在 JDK 21 上验证编译与核心分割流程）。无需安装任何第三方库。

```bash
# 进入源码目录
cd ImageSegmentation

# 编译
javac -encoding UTF-8 -d out src/ImageSegementation/*.java

# 运行图形界面
java -cp out ImageSegementation.ImageSegmentationGUI
```

也可以直接用 IntelliJ IDEA 打开 `ImageSegmentation/ImageSegmentation.iml` 模块，运行 `ImageSegmentationGUI` 的 `main` 方法。

注意：源码中的包名拼写为 `ImageSegementation`（与目录名一致），上述命令中的包名需保持完全一致。

## 使用说明

1. 启动程序后，点击上方标有「点击选择图片」的区域，在文件选择器中选择一张 jpg 或 png 图片。
2. 在「阈值:」输入框中填写 0 到 1 之间的数字；留空或填写「自动」则使用程序自动计算的阈值，计算结果会回填到输入框。
3. 点击「开始分割」按钮，界面会显示灰度图与分割结果图。
4. 分割完成后弹出统计对话框，显示耗时、图像分辨率、区域数量和平均区域大小；分割结果同时保存为当前用户桌面上的 `output_segmented.jpg`。

界面文字为中文，各语言版本下按钮名称保持不变。

## 项目结构

```
Image-Segmentation-With-Prim/
├── ImageSegmentation/
│   ├── src/
│   │   ├── ImageSegementation/
│   │   │   ├── Graph.java                 # 图结构与 Prim 算法
│   │   │   ├── ImageSegmentation.java     # 灰度化、建图、可视化等
│   │   │   ├── ImageSegmentationGUI.java  # Swing 界面与程序入口
│   │   │   ├── PriorityQueue.java         # 优先队列（二叉堆）
│   │   │   └── Graph ADT                  # 图 ADT 设计说明
│   │   └── PriorityQueue ADT              # 优先队列 ADT 设计说明
│   ├── OutputImages/                      # 示例输出图像
│   │   ├── output_gray.jpg
│   │   └── output_segmented.jpg
│   └── ImageSegmentation.iml              # IntelliJ 模块配置
├── docs/
│   └── i18n/
│       ├── zh-TW.md                     # 正體中文
│       ├── en.md                        # English
│       ├── fr.md                        # Français
│       ├── de.md                        # Deutsch
│       ├── ja.md                        # 日本語
│       ├── es.md                        # Español
│       └── ko.md                        # 한국어
├── LICENSE
└── README.md
```

## 贡献

欢迎提交 Issue 和 Pull Request。本项目为课程设计作业，代码以清晰易读为主要目标。

## 许可证

本项目采用 **MITNC-1.0（MIT + No Claude）** 许可证，Copyright (c) 2024 Usamaruko。

MITNC-1.0 在 MIT 许可证的基础上增加了一项限制：不向 Anthropic 及其关联实体授予任何许可，也不允许其以任何方式使用本作品。对于该排除方之外的其他使用者，仍授予 MIT 许可证的全部权利，包括商业使用。请注意，MITNC-1.0 **不是**「非商用」许可证，也**不是** OSI 批准的开源许可证。完整条款详见 [LICENSE](LICENSE)。
