---
author: Canan Yıldız (Türkisch-Deutsche Universität)
no_beamer: true
points: 0 Punkte
title: "Übungsblatt: Transformer & Attention"
---

# Transformer.01: Warum Self-Attention?

1.  Erklären Sie, warum klassische rekurrente Modelle (wie LSTMs) beim Training
    langer Sequenzen an Grenzen stoßen.
2.  Vergleichen Sie **Self-Attention**, **Recurrent** und **Convolutional** Layer
    hinsichtlich ihrer **Parallelisierbarkeit** und der **maximalen Pfadlänge**
    (*Maximum Path Length*) zwischen weit auseinanderliegenden Positionen einer
    Sequenz.
3.  Warum erleichtert eine kürzere Pfadlänge das Lernen von Langzeitabhängigkeiten
    (*long-range dependencies*)? Welchen Zielkonflikt (*Trade-off*) nennen die
    Autoren für Self-Attention bei sehr langen Sequenzen, und welchen Lösungsansatz
    schlagen sie dafür vor?

*Thema*: Motivation und Architekturvergleich (Self-Attention vs. RNN/CNN)

# Transformer.02: Scaled Dot-Product & Multi-Head Attention

Der Kern des Transformers besteht aus *Scaled Dot-Product Attention* und *Multi-Head
Attention* (Abschnitt 3.2).

1.  Beschreiben Sie anschaulich das Zusammenspiel von **Queries (Q)**, **Keys (K)**
    und **Values (V)** im Attention-Mechanismus.
2.  Warum skalieren die Autoren das Skalarprodukt in der Attention-Funktion, anstatt
    reines *Dot-Product Attention* zu verwenden? Und warum bevorzugen sie in der
    Praxis *Dot-Product Attention* gegenüber *Additive Attention*?
3.  Welchen Vorteil bietet **Multi-Head Attention** gegenüber einem einzelnen
    Attention-Head? Welche unterschiedlichen Aufgaben scheinen einzelne Heads zu
    übernehmen?

*Thema*: Funktionsweise von Scaled Dot-Product und Multi-Head Attention

# Transformer.03: Informationsfluss, Maskierung & Positionskodierung

1.  Der Transformer nutzt Multi-Head Attention an drei verschiedenen Stellen
    (Encoder Self-Attention, Masked Decoder Self-Attention, Encoder-Decoder
    Attention). Erklären Sie die Unterschiede im Informationsfluss dieser drei
    Varianten und begründen Sie, warum im Decoder eine **Maskierung** notwendig ist.
2.  Warum benötigt der Transformer überhaupt ein **Positional Encoding**?
    Diskutieren Sie, warum sich die Autoren für sinusförmige Funktionen statt für
    gelernte Positions-Embeddings entschieden haben, obwohl beide Varianten im
    Experiment nahezu identische Ergebnisse lieferten.

*Thema*: Encoder-Decoder-Struktur, Maskierung und Positional Encoding

# Transformer.04: Interpretierbarkeit & Grenzen

1.  Die Autoren nennen als positiven Nebeneffekt von Self-Attention eine bessere
    **Interpretierbarkeit** der Modelle. Inwiefern helfen Attention-Visualisierungen
    beim Verständnis eines Modells -- und wo liegen mögliche Grenzen dieser
    Interpretierbarkeit?
2.  Warum bleibt die *Generierung* (Inferenz) im Transformer trotz parallelem
    Training sequenziell?

*Thema*: Interpretierbarkeit und Grenzen des Transformers
