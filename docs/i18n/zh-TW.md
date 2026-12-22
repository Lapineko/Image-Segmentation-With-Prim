# Image Segmentation with Prim

基於 Prim 最小生成樹演算法的影像分割 Java 桌面工具——一個資料結構課程設計專案。

<p>
  <img src="https://img.shields.io/badge/License-MITNC--1.0-blue.svg" alt="License: MITNC-1.0">
  <img src="https://img.shields.io/badge/Java-8%2B-orange.svg" alt="Java 8+">
</p>

## 語言 / Languages

- [简体中文](../../README.md)
- [正體中文](zh-TW.md)（目前）
- [English](en.md)
- [Français](fr.md)
- [Deutsch](de.md)
- [日本語](ja.md)
- [Español](es.md)
- [한국어](ko.md)

## 簡介

本專案是資料結構課程設計，以 Java 實作基於 **Prim 演算法**（最小生成樹）的影像分割桌面工具。程式將影像的每個像素視為圖中的一個頂點，相鄰像素之間的邊權重由灰階相似度決定，再執行 Prim 演算法並依閾值合併區域，最終輸出分割邊界圖。此方法特別適用於對比明顯的影像。

專案附帶一個 Swing 圖形介面：載入圖片、設定分割閾值、即時查看灰階圖與分割結果，分割後的影像會儲存到目前使用者的桌面。

## 效果範例

以下為倉庫自帶的範例輸出，位於 `ImageSegmentation/OutputImages/`：

| 灰階圖 | 分割結果 |
| --- | --- |
| ![灰階圖](../../ImageSegmentation/OutputImages/output_gray.jpg) | ![分割結果](../../ImageSegmentation/OutputImages/output_segmented.jpg) |

## 核心特性

- **Prim 演算法分割**：將影像建模為像素圖，按灰階相似度計算邊權重，用 Prim 演算法產生最小生成樹並合併相似區域。
- **自動閾值**：根據整張影像的灰階變異數與相鄰像素平均灰階差自動計算分割閾值；也可以手動指定 0 到 1 之間的閾值。
- **圖形介面**：Swing 介面支援載入 jpg / png 圖片，即時顯示原圖、灰階圖與分割結果。
- **結果統計**：分割完成後顯示耗時、影像解析度、區域數量和平均區域大小。
- **純標準函式庫**：僅使用 JDK 標準函式庫（AWT / Swing / ImageIO），沒有任何第三方依賴。

## 運作原理

處理流程：`彩色影像 → 灰階化 → 建立像素圖 → Prim 演算法依閾值合併區域 → 合併小區域 → 輸出黑白邊界圖`

- `Graph`：以相鄰串列表示的圖結構，執行 Prim 演算法，並以類似併查集的方式維護區域的查詢與合併（`findRegion` / `mergeRegions`）。
- `PriorityQueue`：手寫的二元堆積優先佇列，依權重組織 Prim 演算法待處理的邊。
- `ImageSegmentation`：負責灰階轉換、變異數與自動閾值計算、邊權重計算、影像轉圖、區域視覺化與小區域合併。
- `ImageSegmentationGUI`：Swing 圖形介面與程式進入點（`main` 方法）。

邊權重公式為 `exp(-(g1 - g2)^2 / σ²)`，其中 `g1`、`g2` 是相鄰像素的灰階值，`σ²` 是整張影像的灰階變異數；兩個像素灰階越接近，權重越接近 1。Prim 演算法只合併權重大於閾值的邊，因此**閾值越低，合併得越多，區域越粗；閾值越高，區域劃分越細**。分割結果視覺化為一張黑白影像：區域邊界上的像素為黑色，區域內部像素為白色。

## 安裝與執行

環境需求：JDK 8 或更高版本（程式碼中使用了 lambda 運算式；已在 JDK 21 上驗證編譯與核心分割流程）。無需安裝任何第三方函式庫。

```bash
# 進入原始碼目錄
cd ImageSegmentation

# 編譯
javac -encoding UTF-8 -d out src/ImageSegementation/*.java

# 執行圖形介面
java -cp out ImageSegementation.ImageSegmentationGUI
```

也可以直接用 IntelliJ IDEA 開啟 `ImageSegmentation/ImageSegmentation.iml` 模組，執行 `ImageSegmentationGUI` 的 `main` 方法。

注意：原始碼中的套件名稱拼寫為 `ImageSegementation`（與目錄名一致），上述命令中的套件名稱需保持完全一致。

## 使用說明

1. 啟動程式後，點擊上方標有「点击选择图片」的區域，在檔案選擇器中選擇一張 jpg 或 png 圖片。
2. 在「阈值:」輸入框中填寫 0 到 1 之間的數字；留空或填寫「自动」則使用程式自動計算的閾值，計算結果會回填到輸入框。
3. 點擊「开始分割」按鈕，介面會顯示灰階圖與分割結果圖。
4. 分割完成後彈出統計對話框，顯示耗時、影像解析度、區域數量和平均區域大小；分割結果同時儲存為目前使用者桌面上的 `output_segmented.jpg`。

介面文字為簡體中文，各語言版本下按鈕名稱保持不變。

## 專案結構

```
Image-Segmentation-With-Prim/
├── ImageSegmentation/
│   ├── src/
│   │   ├── ImageSegementation/
│   │   │   ├── Graph.java                 # 圖結構與 Prim 演算法
│   │   │   ├── ImageSegmentation.java     # 灰階化、建圖、視覺化等
│   │   │   ├── ImageSegmentationGUI.java  # Swing 介面與程式進入點
│   │   │   ├── PriorityQueue.java         # 優先佇列（二元堆積）
│   │   │   └── Graph ADT                  # 圖 ADT 設計說明
│   │   └── PriorityQueue ADT              # 優先佇列 ADT 設計說明
│   ├── OutputImages/                      # 範例輸出影像
│   │   ├── output_gray.jpg
│   │   └── output_segmented.jpg
│   └── ImageSegmentation.iml              # IntelliJ 模組設定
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

## 貢獻

歡迎提交 Issue 和 Pull Request。本專案為課程設計作業，程式碼以清晰易讀為主要目標。

## 授權條款

本專案採用 **MITNC-1.0（MIT + No Claude）** 授權條款，Copyright (c) 2024 Usamaruko。

MITNC-1.0 在 MIT 授權條款的基礎上增加了一項限制：不向 Anthropic 及其關聯實體授予任何授權，也不允許其以任何方式使用本作品。對於該排除對象之外的其他使用者，仍授予 MIT 授權條款的全部權利，包括商業使用。請注意，MITNC-1.0 **不是**「非商用」授權條款，也**不是** OSI 核准的開源授權條款。完整條款詳見 [LICENSE](../../LICENSE)。
