# NN10: Transformer

> [!TIP]
>
> <details open>
> <summary><strong>🖇 Weitere Unterlagen</strong></summary>
>
> Vaswani et al. (2017): **Attention Is All You Need** (NIPS 2017) - [arXiv-Paper](https://arxiv.org/pdf/1706.03762)
>
> </details>

## Der Transformer im Überblick

Lange Zeit dominierten rekurrente neuronale Netze (wie LSTMs) die maschinelle Sprachverarbeitung und Übersetzung. Da diese Modelle Texte Schritt für Schritt - Wort für Wort - verarbeiten, lassen sich die Berechnungen beim Training kaum parallelisieren, was besonders bei längeren Sätzen viel Zeit und Rechenleistung kostet.

### Die Kernidee der Transformer

Der **Transformer** ist eine neue Netzwerkarchitektur, die komplett auf schrittweise Rekurrenz und Faltungen (Convolutions) verzichtet und stattdessen **ausschließlich auf Attention-Mechanismen** setzt. Dadurch kann das Modell alle Wörter einer Eingabe direkt miteinander in Beziehung setzen, unabhängig davon, wie weit sie im Satz voneinander entfernt stehen.

Der Transformer nutzt eine klassische **Encoder-Decoder-Struktur**, bei der der Encoder den Eingabetext verarbeitet und der Decoder daraus Schritt für Schritt die Ausgabe erzeugt.

-   **Multi-Head Self-Attention:** Anstatt nur einen einzigen Fokus zu setzen, betrachtet das Modell den Text über mehrere parallele "Attention-Heads" gleichzeitig und erfasst so verschiedene grammatikalische und inhaltliche Zusammenhänge.
-   **Positionskodierung (Positional Encoding):** Da alle Wörter gleichzeitig verarbeitet werden, fügt das Modell den Eingaben gezielt Positionsinformationen hinzu, damit die Wortreihenfolge erhalten bleibt.

### Die wichtigsten Ergebnisse

-   **Neue Bestwerte in der Übersetzung:** Bei Standard-Benchmarks für Englisch-Deutsch und Englisch-Französisch übertraf der Transformer alle bisherigen Einzelmodelle - und bei Englisch-Deutsch sogar alle bisherigen Modell-Ensembles.
-   **Deutlich schnelleres Training:** Dank der hohen Parallelisierbarkeit erreichte das große Modell den Bestwert für Englisch-Französisch nach nur **3,5 Tagen auf 8 GPUs** - zu einem Bruchteil der Trainingskosten früherer Spitzenmodelle. Eine kompaktere Basisversion erreichte bereits nach **12 Stunden** Training beste Ergebnisse.
-   **Vielseitig übertragbar:** Auch bei anderen Aufgaben wie der grammatikalischen Satzanalyse (*English Constituency Parsing*) erzielte der Transformer ohne aufgabenspezifische Anpassungen sehr starke Ergebnisse.

> [!NOTE]
>
> <details >
> <summary><strong>✅ Lernziele</strong></summary>
>
> -   k2: das Funktionsprinzip des Attention-Mechanismus erklären und anhand von Grafiken mündlich erläutern.
> -   k2: Beschreiben, wie die Attention-Scores berechnet werden.
> -   k2: Das zentrale Problem benennen, das der Attention-Mechanismus löst.
> -   k2: Den Zusammenhang zwischen Attention und Alignment erläutern. Hinweis: eine Query "schaut" auf die Values, i.e. "The Query attends to the values".
>
> </details>

------------------------------------------------------------------------

<p align="center"><img src="https://licensebuttons.net/l/by-sa/4.0/88x31.png"  /></p>

Unless otherwise noted, this work is licensed under CC BY-SA 4.0.

<blockquote><p><sup><sub><strong>Last modified:</strong> 4a0f525 2026-12-11 nn: add transformer (#536)<br></sub></sup></p></blockquote>
