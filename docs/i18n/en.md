# Image Segmentation with Prim

A Java desktop tool for image segmentation based on Prim's minimum spanning tree algorithm — a data structures course project.

<p>
  <img src="https://img.shields.io/badge/License-MITNC--1.0-blue.svg" alt="License: MITNC-1.0">
  <img src="https://img.shields.io/badge/Java-8%2B-orange.svg" alt="Java 8+">
</p>

## Languages

- [简体中文](../../README.md)
- [正體中文](zh-TW.md)
- [English](en.md) (current)
- [Français](fr.md)
- [Deutsch](de.md)
- [日本語](ja.md)
- [Español](es.md)
- [한국어](ko.md)

## Introduction

This project is a data structures course assignment that implements image segmentation in Java using **Prim's algorithm** (minimum spanning tree). The program treats every pixel of an image as a vertex in a graph, computes edge weights between adjacent pixels from their grayscale similarity, then runs Prim's algorithm and merges regions according to a threshold to produce a segmentation boundary map. The approach is particularly suited to images with clear contrast.

The project ships with a Swing graphical user interface: load an image, set the segmentation threshold, and preview the grayscale and segmented images in real time. The segmented image is saved to the current user's desktop.

## Example Output

The following sample outputs are included in the repository under `ImageSegmentation/OutputImages/`:

| Grayscale image | Segmentation result |
| --- | --- |
| ![Grayscale image](../../ImageSegmentation/OutputImages/output_gray.jpg) | ![Segmentation result](../../ImageSegmentation/OutputImages/output_segmented.jpg) |

## Core Features

- **Prim's algorithm segmentation**: models the image as a pixel graph, computes edge weights from grayscale similarity, and merges similar regions via a minimum spanning tree built with Prim's algorithm.
- **Automatic threshold**: computes a segmentation threshold automatically from the grayscale variance of the whole image and the average grayscale difference between adjacent pixels; a manual threshold between 0 and 1 can also be specified.
- **Graphical interface**: a Swing GUI loads jpg / png images and shows the original, grayscale, and segmented images in real time.
- **Result statistics**: after segmentation, reports elapsed time, image resolution, number of regions, and average region size.
- **Standard library only**: uses only the JDK standard library (AWT / Swing / ImageIO), with no third-party dependencies.

## How It Works

Processing pipeline: `color image → grayscale conversion → pixel graph construction → region merging with Prim's algorithm by threshold → small region merging → black-and-white boundary map`

- `Graph`: a graph represented as an adjacency list. It runs Prim's algorithm and maintains region lookup and merging in a union-find-like manner (`findRegion` / `mergeRegions`).
- `PriorityQueue`: a hand-written binary heap priority queue that organizes the edges pending processing in Prim's algorithm by weight.
- `ImageSegmentation`: handles grayscale conversion, variance and automatic threshold computation, edge weight calculation, image-to-graph conversion, region visualization, and small region merging.
- `ImageSegmentationGUI`: the Swing interface and program entry point (the `main` method).

The edge weight formula is `exp(-(g1 - g2)^2 / σ²)`, where `g1` and `g2` are the grayscale values of two adjacent pixels and `σ²` is the grayscale variance of the whole image; the closer the grayscale values, the closer the weight is to 1. Prim's algorithm only merges edges whose weight is greater than the threshold, so **the lower the threshold, the more merging happens and the coarser the regions; the higher the threshold, the finer the regions**. The segmentation result is visualized as a black-and-white image: pixels on region boundaries are black, and pixels inside regions are white.

## Installation and Running

Requirements: JDK 8 or later (the code uses lambda expressions; compilation and the core segmentation pipeline have been verified on JDK 21). No third-party libraries need to be installed.

```bash
# Enter the source directory
cd ImageSegmentation

# Compile
javac -encoding UTF-8 -d out src/ImageSegementation/*.java

# Run the GUI
java -cp out ImageSegementation.ImageSegmentationGUI
```

Alternatively, open the `ImageSegmentation/ImageSegmentation.iml` module in IntelliJ IDEA and run the `main` method of `ImageSegmentationGUI`.

Note: the package name in the source code is spelled `ImageSegementation` (matching the directory name), so the package name in the commands above must match it exactly.

## Usage

1. After starting the program, click the area labeled 「点击选择图片」 (Click to choose an image) at the top, and select a jpg or png image in the file chooser.
2. Enter a number between 0 and 1 in the 「阈值:」 (Threshold) text field; leave it empty or enter 「自动」 (Auto) to use the automatically computed threshold, which is then filled back into the field.
3. Click the 「开始分割」 (Start Segmentation) button. The grayscale image and the segmentation result are displayed in the interface.
4. When segmentation finishes, a dialog shows the elapsed time, image resolution, number of regions, and average region size; the result is also saved as `output_segmented.jpg` on the current user's desktop.

The interface text is in Chinese, and the button labels remain the same in all language versions.

## Project Structure

```
Image-Segmentation-With-Prim/
├── ImageSegmentation/
│   ├── src/
│   │   ├── ImageSegementation/
│   │   │   ├── Graph.java                 # Graph structure and Prim's algorithm
│   │   │   ├── ImageSegmentation.java     # Grayscale conversion, graph building, visualization, etc.
│   │   │   ├── ImageSegmentationGUI.java  # Swing interface and entry point
│   │   │   ├── PriorityQueue.java         # Priority queue (binary heap)
│   │   │   └── Graph ADT                  # Graph ADT design notes
│   │   └── PriorityQueue ADT              # Priority queue ADT design notes
│   ├── OutputImages/                      # Sample output images
│   │   ├── output_gray.jpg
│   │   └── output_segmented.jpg
│   └── ImageSegmentation.iml              # IntelliJ module configuration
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

## Contributing

Issues and pull requests are welcome. This project is a course assignment, and the code aims primarily to be clear and readable.

## License

This project is licensed under **MITNC-1.0 (MIT + No Claude)**, Copyright (c) 2024 Usamaruko.

MITNC-1.0 adds one restriction on top of the MIT License: no license or right of any kind is granted to Anthropic or its affiliates, and they may not use the work in any way. All rights granted by the MIT License, including commercial use, remain available to everyone else. Note that MITNC-1.0 is **not** a "non-commercial" license, and it is **not** an OSI-approved open source license. See [LICENSE](../../LICENSE) for the full terms.
