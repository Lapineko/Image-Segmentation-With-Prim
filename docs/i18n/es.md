# Image Segmentation with Prim

Una herramienta de escritorio en Java para la segmentación de imágenes basada en el algoritmo de Prim (árbol de expansión mínimo) — un proyecto de la asignatura de estructuras de datos.

<p>
  <img src="https://img.shields.io/badge/License-MITNC--1.0-blue.svg" alt="License: MITNC-1.0">
  <img src="https://img.shields.io/badge/Java-8%2B-orange.svg" alt="Java 8+">
</p>

## Idiomas / Languages

- [简体中文](../../README.md)
- [正體中文](zh-TW.md)
- [English](en.md)
- [Français](fr.md)
- [Deutsch](de.md)
- [日本語](ja.md)
- [Español](es.md) (actual)
- [한국어](ko.md)

## Introducción

Este proyecto es un trabajo de la asignatura de estructuras de datos que implementa en Java una herramienta de escritorio de segmentación de imágenes basada en el **algoritmo de Prim** (árbol de expansión mínimo). El programa trata cada píxel de una imagen como un vértice de un grafo, calcula los pesos de las aristas entre píxeles adyacentes a partir de su similitud en escala de grises y luego ejecuta el algoritmo de Prim para fusionar regiones según un umbral, produciendo finalmente un mapa de fronteras de segmentación. Este enfoque es especialmente adecuado para imágenes con contraste marcado.

El proyecto incluye una interfaz gráfica Swing: cargar una imagen, ajustar el umbral de segmentación y visualizar en tiempo real la imagen en escala de grises y el resultado de la segmentación. La imagen segmentada se guarda en el escritorio del usuario actual.

## Ejemplo de resultado

Las siguientes salidas de ejemplo están incluidas en el repositorio, en `ImageSegmentation/OutputImages/`:

| Imagen en escala de grises | Resultado de la segmentación |
| --- | --- |
| ![Imagen en escala de grises](../../ImageSegmentation/OutputImages/output_gray.jpg) | ![Resultado de la segmentación](../../ImageSegmentation/OutputImages/output_segmented.jpg) |

## Características principales

- **Segmentación con el algoritmo de Prim**: modela la imagen como un grafo de píxeles, calcula los pesos de las aristas según la similitud en escala de grises y fusiona las regiones similares mediante un árbol de expansión mínimo construido con el algoritmo de Prim.
- **Umbral automático**: calcula automáticamente un umbral de segmentación a partir de la varianza de grises de toda la imagen y de la diferencia media de grises entre píxeles adyacentes; también se puede especificar un umbral manual entre 0 y 1.
- **Interfaz gráfica**: una interfaz Swing carga imágenes jpg / png y muestra en tiempo real la imagen original, la imagen en escala de grises y el resultado de la segmentación.
- **Estadísticas del resultado**: tras la segmentación, muestra el tiempo transcurrido, la resolución de la imagen, el número de regiones y el tamaño medio de las regiones.
- **Solo biblioteca estándar**: utiliza únicamente la biblioteca estándar del JDK (AWT / Swing / ImageIO), sin dependencias de terceros.

## Funcionamiento

Cadena de procesamiento: `imagen en color → conversión a escala de grises → construcción del grafo de píxeles → fusión de regiones con el algoritmo de Prim según el umbral → fusión de regiones pequeñas → mapa de fronteras en blanco y negro`

- `Graph`: estructura de grafo representada como lista de adyacencia. Ejecuta el algoritmo de Prim y gestiona la búsqueda y fusión de regiones de forma similar a una estructura union-find (`findRegion` / `mergeRegions`).
- `PriorityQueue`: cola de prioridad de montículo binario escrita a mano, que organiza por peso las aristas pendientes de procesar en el algoritmo de Prim.
- `ImageSegmentation`: se encarga de la conversión a escala de grises, el cálculo de la varianza y del umbral automático, el cálculo de los pesos de las aristas, la conversión de imagen a grafo, la visualización de regiones y la fusión de regiones pequeñas.
- `ImageSegmentationGUI`: la interfaz Swing y el punto de entrada del programa (el método `main`).

La fórmula del peso de una arista es `exp(-(g1 - g2)^2 / σ²)`, donde `g1` y `g2` son los valores de gris de dos píxeles adyacentes y `σ²` es la varianza de grises de toda la imagen; cuanto más parecidos son los valores de gris, más cercano a 1 es el peso. El algoritmo de Prim solo fusiona las aristas cuyo peso es mayor que el umbral, por lo que **cuanto más bajo es el umbral, más fusión hay y más gruesas son las regiones; cuanto más alto es el umbral, más finas son las regiones**. El resultado de la segmentación se visualiza como una imagen en blanco y negro: los píxeles situados en las fronteras de las regiones son negros y los del interior de las regiones son blancos.

## Instalación y ejecución

Requisitos: JDK 8 o superior (el código utiliza expresiones lambda; la compilación y la cadena principal de segmentación se han verificado con JDK 21). No es necesario instalar ninguna biblioteca de terceros.

```bash
# Entrar en el directorio del código fuente
cd ImageSegmentation

# Compilar
javac -encoding UTF-8 -d out src/ImageSegementation/*.java

# Ejecutar la interfaz gráfica
java -cp out ImageSegementation.ImageSegmentationGUI
```

También se puede abrir el módulo `ImageSegmentation/ImageSegmentation.iml` en IntelliJ IDEA y ejecutar el método `main` de `ImageSegmentationGUI`.

Nota: el nombre del paquete en el código fuente está escrito `ImageSegementation` (coincide con el nombre del directorio), por lo que el nombre del paquete en los comandos anteriores debe coincidir exactamente.

## Uso

1. Tras iniciar el programa, haga clic en la zona superior etiquetada como 「点击选择图片」 (Pulse para elegir una imagen) y seleccione una imagen jpg o png en el selector de archivos.
2. Introduzca un número entre 0 y 1 en el campo 「阈值:」 (Umbral); déjelo vacío o escriba 「自动」 (Automático) para usar el umbral calculado automáticamente, que después se volcará en el campo.
3. Pulse el botón 「开始分割」 (Iniciar segmentación). La interfaz mostrará la imagen en escala de grises y el resultado de la segmentación.
4. Al finalizar la segmentación, un cuadro de diálogo muestra el tiempo transcurrido, la resolución de la imagen, el número de regiones y el tamaño medio de las regiones; el resultado también se guarda como `output_segmented.jpg` en el escritorio del usuario actual.

El texto de la interfaz está en chino y los nombres de los botones no cambian en las distintas versiones de idioma.

## Estructura del proyecto

```
Image-Segmentation-With-Prim/
├── ImageSegmentation/
│   ├── src/
│   │   ├── ImageSegementation/
│   │   │   ├── Graph.java                 # Estructura de grafo y algoritmo de Prim
│   │   │   ├── ImageSegmentation.java     # Escala de grises, construcción del grafo, visualización, etc.
│   │   │   ├── ImageSegmentationGUI.java  # Interfaz Swing y punto de entrada
│   │   │   ├── PriorityQueue.java         # Cola de prioridad (montículo binario)
│   │   │   └── Graph ADT                  # Notas de diseño del ADT grafo
│   │   └── PriorityQueue ADT              # Notas de diseño del ADT cola de prioridad
│   ├── OutputImages/                      # Imágenes de salida de ejemplo
│   │   ├── output_gray.jpg
│   │   └── output_segmented.jpg
│   └── ImageSegmentation.iml              # Configuración del módulo de IntelliJ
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

## Contribuir

Se aceptan issues y pull requests. Este proyecto es un trabajo de curso y el código busca ante todo ser claro y legible.

## Licencia

Este proyecto se publica bajo la licencia **MITNC-1.0 (MIT + No Claude)**, Copyright (c) 2024 Usamaruko.

MITNC-1.0 añade una restricción sobre la licencia MIT: no se concede ninguna licencia ni derecho a Anthropic ni a sus afiliados, que no pueden utilizar la obra de ninguna manera. Todos los derechos otorgados por la licencia MIT, incluido el uso comercial, se mantienen para el resto de los usuarios. Tenga en cuenta que MITNC-1.0 **no** es una licencia «no comercial» y **no** es una licencia de código abierto aprobada por la OSI. Para los términos completos, consulte [LICENSE](../../LICENSE).
