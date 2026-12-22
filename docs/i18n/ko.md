# Image Segmentation with Prim

Prim 최소 신장 트리 알고리즘 기반 이미지 분할 Java 데스크톱 도구 — 자료구조 수업 프로젝트입니다.

<p>
  <img src="https://img.shields.io/badge/License-MITNC--1.0-blue.svg" alt="License: MITNC-1.0">
  <img src="https://img.shields.io/badge/Java-8%2B-orange.svg" alt="Java 8+">
</p>

## 언어 / Languages

- [简体中文](../../README.md)
- [正體中文](zh-TW.md)
- [English](en.md)
- [Français](fr.md)
- [Deutsch](de.md)
- [日本語](ja.md)
- [Español](es.md)
- [한국어](ko.md) (현재)

## 소개

이 프로젝트는 자료구조 수업 과제로, Java로 **Prim 알고리즘**(최소 신장 트리) 기반 이미지 분할 데스크톱 도구를 구현한 것입니다. 프로그램은 이미지의 각 픽셀을 그래프의 정점으로 보고, 인접한 픽셀 사이의 간선 가중치를 그레이스케일 유사도로 계산한 다음, Prim 알고리즘을 실행하여 임계값에 따라 영역을 병합해 최종적으로 분할 경계 이미지를 출력합니다. 이 방식은 대비가 뚜렷한 이미지에 특히 적합합니다.

Swing 그래픽 인터페이스가 포함되어 있어 이미지를 불러오고, 분할 임계값을 설정하며, 그레이스케일 이미지와 분할 결과를 실시간으로 확인할 수 있습니다. 분할된 이미지는 현재 사용자의 데스크톱에 저장됩니다.

## 결과 예시

아래는 저장소에 포함된 예시 출력물로, `ImageSegmentation/OutputImages/`에 있습니다:

| 그레이스케일 이미지 | 분할 결과 |
| --- | --- |
| ![그레이스케일 이미지](../../ImageSegmentation/OutputImages/output_gray.jpg) | ![분할 결과](../../ImageSegmentation/OutputImages/output_segmented.jpg) |

## 주요 기능

- **Prim 알고리즘 분할**: 이미지를 픽셀 그래프로 모델링하고, 그레이스케일 유사도로 간선 가중치를 계산한 뒤 Prim 알고리즘으로 최소 신장 트리를 만들어 유사한 영역을 병합합니다.
- **자동 임계값**: 이미지 전체의 그레이스케일 분산과 인접 픽셀 간 평균 그레이스케일 차이로부터 분할 임계값을 자동으로 계산합니다. 0에서 1 사이의 임계값을 수동으로 지정할 수도 있습니다.
- **그래픽 인터페이스**: Swing 인터페이스에서 jpg / png 이미지를 불러오고 원본 이미지, 그레이스케일 이미지, 분할 결과를 실시간으로 표시합니다.
- **결과 통계**: 분할이 완료되면 소요 시간, 이미지 해상도, 영역 수, 평균 영역 크기를 표시합니다.
- **표준 라이브러리만 사용**: JDK 표준 라이브러리(AWT / Swing / ImageIO)만 사용하며 서드파티 의존성이 없습니다.

## 동작 원리

처리 흐름: `컬러 이미지 → 그레이스케일 변환 → 픽셀 그래프 구축 → Prim 알고리즘으로 임계값에 따라 영역 병합 → 작은 영역 병합 → 흑백 경계 이미지 출력`

- `Graph`: 인접 리스트로 표현한 그래프 구조입니다. Prim 알고리즘을 실행하고, 유니온-파인드와 유사한 방식으로 영역의 조회와 병합을 관리합니다(`findRegion` / `mergeRegions`).
- `PriorityQueue`: 직접 구현한 이진 힙 우선순위 큐로, Prim 알고리즘의 처리 대기 중인 간선을 가중치 순으로 정리합니다.
- `ImageSegmentation`: 그레이스케일 변환, 분산 및 자동 임계값 계산, 간선 가중치 계산, 이미지-그래프 변환, 영역 시각화, 작은 영역 병합을 담당합니다.
- `ImageSegmentationGUI`: Swing 인터페이스와 프로그램 진입점(`main` 메서드)입니다.

간선 가중치 계산식은 `exp(-(g1 - g2)^2 / σ²)`이며, 여기서 `g1`, `g2`는 인접한 두 픽셀의 그레이스케일 값, `σ²`은 이미지 전체의 그레이스케일 분산입니다. 두 픽셀의 그레이스케일 값이 가까울수록 가중치는 1에 가까워집니다. Prim 알고리즘은 가중치가 임계값보다 큰 간선만 병합하므로 **임계값이 낮을수록 더 많이 병합되어 영역이 거칠어지고, 임계값이 높을수록 영역이 세밀하게 나뉩니다**. 분할 결과는 흑백 이미지로 시각화되며, 영역 경계에 있는 픽셀은 검은색, 영역 내부 픽셀은 흰색입니다.

## 설치 및 실행

요구 사항: JDK 8 이상(코드에서 람다식을 사용하므로. JDK 21에서 컴파일 및 핵심 분할 흐름을 검증했습니다). 서드파티 라이브러리 설치는 필요 없습니다.

```bash
# 소스 디렉터리로 이동
cd ImageSegmentation

# 컴파일
javac -encoding UTF-8 -d out src/ImageSegementation/*.java

# 그래픽 인터페이스 실행
java -cp out ImageSegementation.ImageSegmentationGUI
```

또는 IntelliJ IDEA에서 `ImageSegmentation/ImageSegmentation.iml` 모듈을 열고 `ImageSegmentationGUI`의 `main` 메서드를 실행할 수도 있습니다.

참고: 소스 코드의 패키지 이름은 `ImageSegementation`으로 표기됩니다(디렉터리 이름과 일치). 위 명령의 패키지 이름도 정확히 일치해야 합니다.

## 사용 방법

1. 프로그램을 시작한 후 위쪽의 “点击选择图片”(이미지 선택)라고 표시된 영역을 클릭하고 파일 선택기에서 jpg 또는 png 이미지를 선택합니다.
2. “阈值:”(임계값) 입력란에 0에서 1 사이의 숫자를 입력합니다. 비워 두거나 “自动”(자동)이라고 입력하면 프로그램이 자동으로 계산한 임계값이 사용되며, 계산 결과가 입력란에 표시됩니다.
3. “开始分割”(분할 시작) 버튼을 클릭합니다. 인터페이스에 그레이스케일 이미지와 분할 결과 이미지가 표시됩니다.
4. 분할이 완료되면 소요 시간, 이미지 해상도, 영역 수, 평균 영역 크기를 보여 주는 통계 대화 상자가 나타나고, 결과는 현재 사용자의 데스크톱에 `output_segmented.jpg`로 저장됩니다.

인터페이스 문구는 중국어이며, 모든 언어 버전에서 버튼 이름은 동일하게 유지됩니다.

## 프로젝트 구조

```
Image-Segmentation-With-Prim/
├── ImageSegmentation/
│   ├── src/
│   │   ├── ImageSegementation/
│   │   │   ├── Graph.java                 # 그래프 구조와 Prim 알고리즘
│   │   │   ├── ImageSegmentation.java     # 그레이스케일 변환, 그래프 구축, 시각화 등
│   │   │   ├── ImageSegmentationGUI.java  # Swing 인터페이스와 진입점
│   │   │   ├── PriorityQueue.java         # 우선순위 큐(이진 힙)
│   │   │   └── Graph ADT                  # 그래프 ADT 설계 노트
│   │   └── PriorityQueue ADT              # 우선순위 큐 ADT 설계 노트
│   ├── OutputImages/                      # 예시 출력 이미지
│   │   ├── output_gray.jpg
│   │   └── output_segmented.jpg
│   └── ImageSegmentation.iml              # IntelliJ 모듈 설정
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

## 기여

Issue와 Pull Request를 환영합니다. 이 프로젝트는 수업 과제이며, 코드는 무엇보다 명확하고 읽기 쉽게 작성하는 것을 목표로 합니다.

## 라이선스

이 프로젝트는 **MITNC-1.0(MIT + No Claude)** 라이선스로 배포됩니다. Copyright (c) 2024 Usamaruko.

MITNC-1.0은 MIT 라이선스에 제한 하나를 추가한 것으로, Anthropic 및 그 계열사에는 어떠한 라이선스나 권리도 부여되지 않으며 어떠한 방식으로도 본 저작물을 사용할 수 없습니다. 그 외의 사용자에게는 상업적 이용을 포함한 MIT 라이선스의 모든 권리가 그대로 부여됩니다. MITNC-1.0은 “비상업용” 라이선스가 **아니며**, OSI가 승인한 오픈 소스 라이선스도 **아님**에 유의하십시오. 전체 조항은 [LICENSE](../../LICENSE)를 참조하십시오.
