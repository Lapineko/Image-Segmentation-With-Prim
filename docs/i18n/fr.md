# Image Segmentation with Prim

Un outil de bureau Java pour la segmentation d'images basé sur l'algorithme de Prim (arbre couvrant minimal) — un projet de cours de structures de données.

<p>
  <img src="https://img.shields.io/badge/License-MITNC--1.0-blue.svg" alt="License: MITNC-1.0">
  <img src="https://img.shields.io/badge/Java-8%2B-orange.svg" alt="Java 8+">
</p>

## Langues / Languages

- [简体中文](../../README.md)
- [正體中文](zh-TW.md)
- [English](en.md)
- [Français](fr.md) (actuelle)
- [Deutsch](de.md)
- [日本語](ja.md)
- [Español](es.md)
- [한국어](ko.md)

## Introduction

Ce projet est un devoir de cours de structures de données qui implémente en Java une segmentation d'images basée sur l'**algorithme de Prim** (arbre couvrant minimal). Le programme considère chaque pixel d'une image comme un sommet d'un graphe, calcule le poids des arêtes entre pixels adjacents à partir de leur similarité en niveaux de gris, puis exécute l'algorithme de Prim et fusionne les régions selon un seuil pour produire une carte des frontières de segmentation. Cette approche convient particulièrement aux images à fort contraste.

Le projet inclut une interface graphique Swing : charger une image, régler le seuil de segmentation et visualiser en temps réel l'image en niveaux de gris et le résultat de la segmentation. L'image segmentée est enregistrée sur le bureau de l'utilisateur courant.

## Exemple de résultat

Les exemples de sortie ci-dessous sont inclus dans le dépôt, dans `ImageSegmentation/OutputImages/` :

| Image en niveaux de gris | Résultat de la segmentation |
| --- | --- |
| ![Image en niveaux de gris](../../ImageSegmentation/OutputImages/output_gray.jpg) | ![Résultat de la segmentation](../../ImageSegmentation/OutputImages/output_segmented.jpg) |

## Fonctionnalités principales

- **Segmentation par l'algorithme de Prim** : modélise l'image sous forme de graphe de pixels, calcule les poids des arêtes selon la similarité en niveaux de gris et fusionne les régions similaires via un arbre couvrant minimal construit avec l'algorithme de Prim.
- **Seuil automatique** : calcule automatiquement un seuil de segmentation à partir de la variance des niveaux de gris de l'image entière et de la différence moyenne de niveaux de gris entre pixels adjacents ; un seuil manuel compris entre 0 et 1 peut également être spécifié.
- **Interface graphique** : une interface Swing charge les images jpg / png et affiche en temps réel l'image originale, l'image en niveaux de gris et le résultat de la segmentation.
- **Statistiques de résultat** : après la segmentation, affiche le temps écoulé, la résolution de l'image, le nombre de régions et la taille moyenne des régions.
- **Bibliothèque standard uniquement** : utilise uniquement la bibliothèque standard du JDK (AWT / Swing / ImageIO), sans aucune dépendance tierce.

## Principe de fonctionnement

Chaîne de traitement : `image couleur → conversion en niveaux de gris → construction du graphe de pixels → fusion de régions avec l'algorithme de Prim selon le seuil → fusion des petites régions → carte de frontières en noir et blanc`

- `Graph` : structure de graphe représentée par une liste d'adjacence. Elle exécute l'algorithme de Prim et gère la recherche et la fusion des régions à la manière d'une structure union-find (`findRegion` / `mergeRegions`).
- `PriorityQueue` : file de priorité à tas binaire écrite à la main, qui organise par poids les arêtes en attente de traitement dans l'algorithme de Prim.
- `ImageSegmentation` : gère la conversion en niveaux de gris, le calcul de la variance et du seuil automatique, le calcul des poids des arêtes, la conversion image-graphe, la visualisation des régions et la fusion des petites régions.
- `ImageSegmentationGUI` : l'interface Swing et le point d'entrée du programme (la méthode `main`).

La formule du poids d'une arête est `exp(-(g1 - g2)^2 / σ²)`, où `g1` et `g2` sont les niveaux de gris de deux pixels adjacents et `σ²` la variance des niveaux de gris de l'image entière ; plus les niveaux de gris sont proches, plus le poids est proche de 1. L'algorithme de Prim ne fusionne que les arêtes dont le poids est supérieur au seuil : **plus le seuil est bas, plus la fusion est importante et les régions sont grossières ; plus le seuil est élevé, plus les régions sont fines**. Le résultat de la segmentation est visualisé sous forme d'une image en noir et blanc : les pixels situés sur les frontières de régions sont noirs, ceux à l'intérieur des régions sont blancs.

## Installation et exécution

Prérequis : JDK 8 ou supérieur (le code utilise des expressions lambda ; la compilation et la chaîne de segmentation principale ont été vérifiées sous JDK 21). Aucune bibliothèque tierce n'est nécessaire.

```bash
# Entrer dans le répertoire des sources
cd ImageSegmentation

# Compiler
javac -encoding UTF-8 -d out src/ImageSegementation/*.java

# Lancer l'interface graphique
java -cp out ImageSegementation.ImageSegmentationGUI
```

Il est également possible d'ouvrir le module `ImageSegmentation/ImageSegmentation.iml` dans IntelliJ IDEA et d'exécuter la méthode `main` de `ImageSegmentationGUI`.

Remarque : le nom du package dans le code source est orthographié `ImageSegementation` (comme le nom du répertoire) ; le nom de package dans les commandes ci-dessus doit donc correspondre exactement.

## Utilisation

1. Après le lancement du programme, cliquez sur la zone portant la mention 「点击选择图片」 (Cliquez pour choisir une image) en haut, puis sélectionnez une image jpg ou png dans le sélecteur de fichiers.
2. Saisissez un nombre entre 0 et 1 dans le champ 「阈值:」 (Seuil) ; laissez-le vide ou saisissez 「自动」 (Automatique) pour utiliser le seuil calculé automatiquement, qui sera ensuite reporté dans le champ.
3. Cliquez sur le bouton 「开始分割」 (Démarrer la segmentation). L'image en niveaux de gris et le résultat de la segmentation s'affichent dans l'interface.
4. Une fois la segmentation terminée, une boîte de dialogue affiche le temps écoulé, la résolution de l'image, le nombre de régions et la taille moyenne des régions ; le résultat est également enregistré sous le nom `output_segmented.jpg` sur le bureau de l'utilisateur courant.

Le texte de l'interface est en chinois et les libellés des boutons restent inchangés dans toutes les versions linguistiques.

## Structure du projet

```
Image-Segmentation-With-Prim/
├── ImageSegmentation/
│   ├── src/
│   │   ├── ImageSegementation/
│   │   │   ├── Graph.java                 # Structure de graphe et algorithme de Prim
│   │   │   ├── ImageSegmentation.java     # Niveaux de gris, construction du graphe, visualisation, etc.
│   │   │   ├── ImageSegmentationGUI.java  # Interface Swing et point d'entrée
│   │   │   ├── PriorityQueue.java         # File de priorité (tas binaire)
│   │   │   └── Graph ADT                  # Notes de conception de l'ADT graphe
│   │   └── PriorityQueue ADT              # Notes de conception de l'ADT file de priorité
│   ├── OutputImages/                      # Images de sortie d'exemple
│   │   ├── output_gray.jpg
│   │   └── output_segmented.jpg
│   └── ImageSegmentation.iml              # Configuration du module IntelliJ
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

## Contribuer

Les issues et les pull requests sont les bienvenues. Ce projet est un devoir de cours et le code vise avant tout à être clair et lisible.

## Licence

Ce projet est publié sous licence **MITNC-1.0 (MIT + No Claude)**, Copyright (c) 2024 Usamaruko.

MITNC-1.0 ajoute une restriction à la licence MIT : aucune licence ni aucun droit n'est accordé à Anthropic ou à ses affiliés, qui ne peuvent utiliser l'œuvre d'aucune manière. Tous les droits accordés par la licence MIT, y compris l'usage commercial, demeurent accordés à tous les autres utilisateurs. Veuillez noter que MITNC-1.0 n'**est pas** une licence « non commerciale » et qu'**elle n'est pas** une licence open source approuvée par l'OSI. Pour les termes complets, voir [LICENSE](../../LICENSE).
