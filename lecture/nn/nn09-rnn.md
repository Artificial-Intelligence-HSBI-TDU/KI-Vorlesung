---
author: Canan Yıldız (Türkisch-Deutsche Universität)
no_beamer: true
title: "NN09: RNN"
---


::: attachments
-   [NN09-RNN.pdf](https://github.com/Artificial-Intelligence-HSBI-TDU/KI-Vorlesung/blob/master/lecture/nn/files/NN09-RNN.pdf)
:::

# Kurze Übersicht

**Rekurrente neuronale Netze (RNNs)** verarbeiten sequenzielle Daten, z. B. Zeitreihen, Texte, Audio- und Videodaten.

Eine Sequenz besteht aus einer **Folge von Elementen** $\mathbf{x}_{(1)}, \mathbf{x}_{(2)}, \dots, \mathbf{x}_{(T)}$, wobei $T$ die Länge der Sequenz ist. Die Elemente sind je nach Anwendung entweder Skalare (ein Merkmal pro Zeitschritt), Vektoren (mehrere Merkmale pro Zeitschritt) oder allgemein Tensoren (z.B. einzelne Bilder eines Videos).

## Rekurrente Zellen

Eine **rekurrente Zelle** verarbeitet die Elemente einer Sequenz nacheinander, in jedem Zeitschritt $t$ genau ein Element $\mathbf{x}_{(t)}$. Sie gleicht einer Zelle eines Feedforward-Netzes (FFNN) mit einem zusätzlichen Eingang: Im Zeitschritt $t$ verarbeitet sie neben der Eingabe $\mathbf{x}_{(t)}$ auch ihre eigene Ausgabe $\mathbf{y}_{(t-1)}$ aus dem vorherigen Zeitschritt. Daraus berechnet sie die Ausgabe $\mathbf{y}_{(t)}$. Dieser wird wiederum im Zeitschritt $t+1$ als Eingabe verwendet.

Die folgende Abbildung illustriert eine **einfache RNN-Zelle** mit einer skalaren Eingabe $x_{(t)}$ im Zeitschritt $t$. Ihre skalare Ausgabe ist

$$y_{(t)} = g\left(w_x \, x_{(t)} + w_y \, y_{(t-1)} + b\right),$$

wobei $g$ die Aktivierungsfunktion, $w_x$ und $w_y$ die Gewichte und $b$ der Bias sind.

![](images/rnn_cell.png){width="65%"}

## Rekurrente Schichten

Schaltet man mehrere rekurrente Zellen parallel nebeneinander, erhält man eine rekurrente Schicht, die jeden Zeitschritt mit mehreren Neuronen gleichzeitig verarbeitet. Stapelt man mehrere solcher Schichten übereinander, sodass die Ausgabesequenz einer Schicht zur Eingabesequenz der nächsten wird, entsteht ein tiefes rekurrentes Netz.

Die folgende Abbildung illustriert eine **rekurrente Schicht** mit 3 rekurrenten Zellen, die einen dreidimensionalen Eingabevektor $\mathbf{x}_{(t)}$ verarbeitet. Daraus berechnet sie die dreidimensionale Ausgabe

$$y_{(t)} = g\left(W_x \cdot \mathbf{x}_{(t)} + W_y \, \mathbf{y}_{(t-1)} + \mathbf{b} \right),$$

wobei $g$ die Aktivierungsfunktion, $W_x$ und $W_y$ die Gewichtsmatrizen und $\mathbf{b}$ der Biasvektor sind.

![](images/rnn_layer.png){width="65%"}

**Hinweis:** Die Zellen der rekurrenten Schicht sind vollständig mit den Zellen der Eingabe $\mathbf{x}_{(t)}$, den Zellen der Ausgabe $\mathbf{y}_{(t-1)}$ und dem konstanten Eingang $1$ verbunden. Die Gewichtsmatrizen $W_x$ und $W_y$ haben hier jeweils die Form $3 \times 3$, und der Biasvektor $\mathbf{b}$ die Form $3 \times 1$. Aus Gründen der Übersichtlichkeit steht jeweils eine einzelne Kante stellvertretend für alle Verbindungen der jeweiligen Matrix.

::: outcomes
-   k2: Beschreibe die Funktionsweise einer RNN-Zelle
-   k2: Stelle eine RNN-Zelle graphisch dar
-   k2: Stelle ein RNN-Modell graphisch dar (entlang der Zeitachse aufgerollt)
-   k3: Berechne die Anzahl der Parameter einer einfachen RNN-Schicht
:::

::: readings
-   @Geron2023: Kapitel 15
:::


<a id="quelle1"></a>Géron, A.: ["Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow"](https://learning.oreilly.com/library/view/hands-on-machine-learning/9781098125967/). O'Reilly, 2023.