# Übungsblatt: Rekurrente Neuronale Netzwerke

## NN.RNNs.01

Ordnen Sie jedem der folgenden Anwendungsbeispiele die passende RNN-Architektur zu und begründen Sie kurz Ihre Wahl. Was ist die Eingabe, was die Ausgabe?.

**RNN-Architekturen**:

-   Sequence-to-Vector (many-to-one)
-   Vector-to-Sequence (one-to-many)
-   Sequence-to-Sequence, synchron (many-to-many, gleiche Länge)
-   Sequence-to-Sequence, Encoder-Decoder (many-to-many, unterschiedliche Länge)

**Anwendungsbeispiele**:

1.  Sentimentanalyse: Eine Filmkritik soll als positiv oder negativ klassifiziert werden.
2.  Bildbeschriftung: Zu einem Bild soll ein beschreibender Satz erzeugt werden.
3.  Part-of-Speech-Tagging: Jedes Wort eines Satzes soll eine Wortart (Nomen, Verb, ...) erhalten.
4.  Maschinelle Übersetzung: Ein deutscher Satz wird in einen türkischen Satz übersetzt.
5.  Aktienkurs: Aus den Schlusskursen der letzten 30 Tage wird der Kurs des nächsten Tages vorhergesagt.
6.  Musikgenerierung: Ausgehend von einem Startton bzw. einem Genre-Vektor wird eine Melodie komponiert.
7.  Spracherkennung: Ein Audiosignal soll in Text umgewandelt werden.
8.  Videoklassifikation: Ein Video soll einer Kategorie zugeordnet werden (z. B. "Fußball", "Kochen").
9.  Frage-Antwort-System bzw. Chatbot: Auf eine Nutzerfrage wird eine Antwort formuliert.
10. Erkennung benannter Entitäten (Named Entity Recognition): Für jedes Wort eines Textes wird bestimmt, ob es zu einer Person, einem Ort oder einer Organisation gehört.
11. Anomalieerkennung bei Sensordaten: Ein Sensorverlauf wird als "normal" oder "auffällig" klassifiziert.
12. Zeitreihen-Vorhersage: Aus der Temperatur der letzten 7 Tage soll die Temperatur der nächsten 3 Tage vorhergesagt werden.

## NN.RNNs.02

Warum ist für Beispiel 4 in der obigen Aufgabe eine einfache synchrone many-to-many-Struktur nicht geeignet?

## NN.RNNs.03

Sie wollen ein tiefes Sequence-to-Sequence-RNN bauen. Für welche RNN-Schichten sollte `return_sequences=True` gesetzt werden? Wie ist es bei Sequence-to-Vector-RNNs? ([Geron 2023](#ref-Geron2023))

## NN.RNNs.04: Coding-Challenge 1

Trainieren Sie ein Klassifikationsmodell (RNN) für den SketchRNN-Datensatz, der als TensorFlow-Datasets zur Verfügung steht. ([Geron 2023](#ref-Geron2023))

*Tip*: Für Lösungshinweise siehe [zugehöriges Notebook](https://github.com/ageron/handson-ml3/blob/main/15_processing_sequences_using_rnns_and_cnns.ipynb) in der [Github-Repo zum Buch](https://github.com/ageron/handson-ml3/tree/main).

## NN.RNNs.04: Coding-Challenge 2

Laden Sie das Bach Chorales Dataset (https://homl.info/bach) herunter und entpacken Sie es. Es besteht aus 382 Chorälen, die Johann Sebastian Bach komponiert hat. Jeder Choral ist 100 bis 640 Zeitschritte lang, und jeder Zeitschritt besteht aus vier Ganzzahlen, die jeweils einem Notenindex auf einem Klavier entsprechen (ausgenommen Wert 0, der bedeutet, dass keine Note gespielt wird).

Trainieren Sie ein RNN, das den nächsten Zeitschritt (vier Noten) vorhersagen kann, wenn es eine Sequenz von Zeitschritten für einen Choral erhält.

Verwenden Sie dieses Modell, um Bach-ähnliche Musik zu erzeugen - jeweils eine Note nach der anderen: Sie können dazu dem Modell den Anfang eines Chorals mitgeben und es bitten, den nächsten Zeitschritt vorherzusagen, diesen dann an die Eingabesequenz anhängen, das Model nach der nächsten Note fragen und so weiter.

Schauen Sie sich auch Googles Coconet-Modell (https://homl.info/coconet) an, das für ein kleines Google-Doodle über Bach verwendet wurde. ([Geron 2023](#ref-Geron2023))

*Tip*: Für Lösungshinweise siehe [zugehöriges Notebook](https://github.com/ageron/handson-ml3/blob/main/15_processing_sequences_using_rnns_and_cnns.ipynb) in der [Github-Repo zum Buch](https://github.com/ageron/handson-ml3/tree/main).

------------------------------------------------------------------------

> [!NOTE]
>
> <details >
> <summary><strong>👀 Quellen</strong></summary>
>
> <div id="refs" class="references csl-bib-body hanging-indent">
>
> <div id="ref-Geron2023" class="csl-entry">
>
> Geron, A. 2023. *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow*. 3. Auflage. O'Reilly. <https://learning.oreilly.com/library/view/hands-on-machine-learning/9781098125967/>.
>
> </div>
>
> </div>
>
> </details>

------------------------------------------------------------------------

<p align="center"><img src="https://licensebuttons.net/l/by-sa/4.0/88x31.png"  /></p>

Unless otherwise noted, this work is licensed under CC BY-SA 4.0.

<blockquote><p><sup><sub><strong>Last modified:</strong> 7736cbc 2026-12-07 rnn: fix latex umlaut issue (homework)<br></sub></sup></p></blockquote>
