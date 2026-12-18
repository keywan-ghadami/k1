# Laborbuch zur K1-Voruntersuchung

**Chronologische Aufzeichnung, Stand 18. Dezember 2026**

Dieses Dokument hält fest, **wie** die Ergebnisse in `K1_Voruntersuchung.md`
zustande gekommen sind: verworfene Anläufe, Nachprüfungen,
Verifikationsketten, zurückgezogene Schlussfolgerungen samt ihrem früheren
Wortlaut, und die methodischen Lehren daraus.

**Es ist kein Ergebnisdokument.** Was gilt, steht ausschließlich im
Ergebnisstand. Hier stehen auch überholte Zahlen — jede als solche
gekennzeichnet. Wer eine Zahl aus diesem Dokument zitiert, prüfe zuerst im
Ergebnisstand nach, ob sie noch gilt.

**Einträge bleiben stehen.** Ein Laborbuch wird nicht nachgeführt, wenn sich
die Sachlage ändert; es bekommt einen neuen Eintrag. Korrigiert wird nur, was
im Eintrag selbst falsch protokolliert war.

## Aufbau

| Eintrag | Gegenstand | betrifft im Ergebnisstand |
|---|---|---|
| **L1** | Frühe Fehlversuche und Artefakte | 5.1, 13, 14.4 |
| **L2** | Nachprüfung des Dokuments mit zweiter Implementierung | 1, 7.4, 9.1, 11.2, 12.1 |
| **L3** | Neutrale Bits bei r = 17 — Messung und Rückzug | 16 |
| **L4** | CDCL-Kodierungsvergleich: erster Anlauf, Verifikationskette | 17.4, 9.1 |
| **L5** | Revision zu Fortschrittskurve und neutralen Bits | 15.3, 15.4, 16.1 |
| **L6** | Revision der CDCL-Messmethodik | 17.5 |
| **L7** | Methodische Lehren 1–27 | alle Messabschnitte |

Die Einträge stehen in der Reihenfolge, in der die Arbeit stattgefunden hat.
L1 sammelt die Fehlversuche aus der frühen Phase, deren Aufklärung bereits in
den jeweiligen Ergebnisabschnitt eingearbeitet ist.

Zur früheren gemeinsamen Nummerierung beider Dokumente siehe die Konkordanz im
Kopf von `K1_Voruntersuchung.md`. Verweise der Form „15.3" zeigen in den
Ergebnisstand, Verweise der Form „L5.5" innerhalb dieses Dokuments.

---

## L1 Frühe Fehlversuche und Artefakte

Drei Stellen, an denen eine Messung zunächst etwas anderes zeigte als die Sache.
Alle drei sind im Ergebnisstand eingearbeitet; hier steht, woran sie lagen.

### L1.1 Aufsteigender Zähler als Stichprobenquelle (zu 13)

Ein Durchlauf zur Erzeugung gültiger Eingaben lieferte scheinbar dramatische
Struktur: Rang 28 statt 200, mittlerer Hamming-Abstand 13,93 statt erwarteter
128,0.

**Das war ein Artefakt der Stichprobenerzeugung.** Die Eingaben wurden als
aufsteigende Zähler `1, 2, 3, …` in 32-Byte-Darstellung gebildet; alle Treffer
lagen unter 2¹⁷, sodass die oberen 239 Bit durchgehend null waren. Der
niedrige Rang war eine Eigenschaft des Zählers, nicht von SHA-256.

Unberührt davon blieb der einzige nichtlineare Test (Wirkung von Differenzen
gültiger Paare auf zufälligen Basiswerten): −0,09 σ gegen −0,94 σ der
Kontrollgruppe — kein Effekt.

**Lehre:** Die Erzeugungsvorschrift der Stichprobe ist Teil des Experiments.
Ein Zähler ist keine Zufallsquelle.

### L1.2 Falscher GF(2)-Löser bei der linearisierten Padding-Bedingung (zu 14.4)

Ein erster Durchlauf lieferte dasselbe Endergebnis wie der korrigierte Lauf —
die linearisierte Lösung trifft in echter Arithmetik nur Zufallsniveau — aber
mit einem fehlerhaften Löser: Rücksubstitution in absteigender statt
aufsteigender Pivotreihenfolge. Die Probe im linearisierten Modell schlug fehl
und deckte den Fehler auf.

**Das ist der unangenehmste Fall:** ein richtiges Ergebnis aus einer falschen
Rechnung. Ohne die Probe im eigenen Modell wäre es stehen geblieben, und die
Zahl hätte bei der nächsten Verwendung des Lösers nicht mehr gestimmt.

### L1.3 Der Quadratwurzel-Befund (zu 5.1)

Die erste Messreihe zur Konstantenwahl ergab für Quadratwurzeln z = −2,70 und
damit den einzigen Effekt über der Kontrollgruppe. Die hochpräzise Nachmessung
löste ihn in zwei Messfehler auf: eine **Wertüberlappung** zwischen IV und K
(beide √p, also acht identische Werte — Differenz zur disjunkten Variante
4,71 Sigma) und einen **zu kurzen Mittelungsbereich** (genau die vier Runden, in
denen der Effekt existiert). Die Kausalanalyse steht als Ergebnis in 5.1; sie
ist dort kein Nachtrag, sondern die Aussage selbst.

---

## L2 Nachprüfung des Dokuments

Unabhängige Nachrechnung ausgewählter Aussagen mit einer zweiten, getrennt
geschriebenen SHA-256-Implementierung (Konstanten aus den Primzahlen
hergeleitet, gegen `hashlib` an 200 Zufallseingaben validiert). Nicht die
Skripte des Anhangs nachgeführt, sondern parallel gerechnet.

### L2.1 Bestätigt

| Aussage | Prüfung | Ergebnis |
|---|---|---|
| Satz 1 (Padding) | direkt | ✓ |
| Satz 2 (W₁₆ = 0, und nur W₁₆) | 2000 Fälle | ✓ |
| Satz 3 (alle acht State₆₄-Werte) | direkt | ✓ |
| Satz 4 (0xfc08884d / 0x98c7e2a2) | direkt, Affinität stichprobenhaft | ✓ |
| Satz 5 (15 Ch- / 17 Maj-Bits) | direkt | ✓ |
| Satz 6 (Runde 7: genau ein Zustand) | 256 Eingaben | ✓ |
| Satz 8 (H₇ = e₆₁ + IV₇) | 500 Fälle | ✓ |
| Satz E (0 Kollisionen auf 256 Bit) | erschöpfend, 2¹⁶ | ✓ |
| Trunkierung 16/20/24/28/32 Bit | erschöpfend | 24092 / 1978 / 126 / 8 / 1 — exakt |
| 81 gültige Werte (≥ 10 Nullbits) | erschöpfend | ✓ |
| Satz 9, Bit 0 → 32.540 Monome, Grad 16 | Möbius über 2¹⁶ | ✓ |
| 9.7 AND-minimale cy- und Maj-Form | erschöpfend, 8 Belegungen | ✓ |
| Σ₁-Polynom, beide Inversen, Probe C·C⁻¹ ≡ 1 | direkt | ✓ |
| Rang aller vier Sigma-Funktionen | Gauß | 32/32 |
| 11.2 Minimalgewicht-Codewort | Einzelbit-Suche über 32 Positionen | **467**, 44 aktive Wörter, Profil 1/466 |

Das Minimalgewicht 467 wird vom Einzelbit an Position 15 in W₀ erreicht.

### L2.2 Abweichungen und Korrekturen

| Fundstelle | Art | Behandlung |
|---|---|---|
| Tabelle 12.1 | drei von vier Werten falsch | korrigiert, siehe 12.1 |
| Σ₀-Hexwert 0x20080400 | Tippfehler, Bit 29 statt 30 | korrigiert zu 0x40080400 in 7.4 und Messwerttabelle |
| Satz 11, Zuordnung der Nichtlinearitäten | sortiert statt zugeordnet | Tabelle ergänzt |
| Satz 9, Bereich 32.540–32.840 | Geltungsbereich zu weit angegeben | präzisiert |
| Tabelle 9.1, Gesamtgatterzahlen | zwei Quellen (`xaig.py`, `auftrag_1_2.py`) in einer Tabelle verglichen | Hinweis in 9.1 ergänzt, Herleitung in L4 |

Die Polynomschreibweise x³⁰ + x¹⁹ + x¹⁰ war stets korrekt, ebenso das Inverse
0xcbd1a68d; `ring_analyse.py` rechnet mit `1<<30`. Betroffen war nur die
Hex-Darstellung im Fließtext.

**Die falsche Tabelle 12.1 im Wortlaut.** Angegeben waren für
P(RX überlebt) die Werte 0,6250 / 0,4375 / 0,2812 / 0,2510 für r = 1, 2, 4, 8.
Nur der letzte war richtig. Die Zahlen stammten aus einer fehlerhaften
Kommentarzeile in `rx_analyse.py` („für r=1 liegt die Wahrscheinlichkeit bei
~0.625"); das Skript selbst gibt die richtigen Werte aus. Sie widersprachen
zudem 8.1, wo dieselbe Größe mit 0,3749 korrekt angegeben ist. Unabhängig
nachgemessen: 0,3756 / 0,3107 / 0,2677 / 0,2521. Die Schlussfolgerung von
Abschnitt 12 war unberührt — sie hängt an 12.2 und 12.3, nicht an dieser
Tabelle.

**Einordnung.** Keine der Korrekturen berührt eine Schlussfolgerung. Drei sind
Darstellungsfehler, eine ist eine Geltungsbereichsangabe. Bemerkenswert ist
allein Tabelle 12.1: dort wurde ein **falscher Kommentar im eigenen Skript** in
das Dokument übernommen, obwohl die Skriptausgabe daneben richtig war und
Abschnitt 8.1 den korrekten Wert bereits enthielt.

---

## L3 Neutrale Bits bei r = 17 — Messung und Rückzug

> ⚠ **Die Messwerte dieses Abschnitts stehen, ihre Schlussfolgerungen nicht.**
> L5 zeigt, dass der hier verwendete Flip-Test eine zu groß geratene
> Ratemenge grundsätzlich nicht erkennen kann — auch nicht in der
> Paar-Erweiterung L3.5 — und beantwortet die Ausgangsfrage mit anderem
> Werkzeug, mit gegenteiligem Ergebnis.

Abschnitt 15 misst über den Nachrichtenbits W₀…W₇ g(17) = 64 (heute 15.4): bei
wortweiser Ratereihenfolge bestimmt
Unit-Propagation den gesamten Rest des Systems erst, nachdem W₀ und W₁
vollständig geraten sind. Offen blieb (Abschnitt 19), ob diese 64 Bits
tatsächlich alle nötig sind oder ob ein Teil davon **neutral** ist — also
sein Wert für das Schließen des Systems irrelevant wäre. Wäre das für 32 der
64 Bits der Fall, entspräche der scheinbare Sprung von g(16) = 0 auf
g(17) = 64 tatsächlich der glatten Rate von 32 Bit je Runde, die ab r = 18
gemessen wird — der Sprung wäre dann ein Artefakt eines zu groß geratenen
Backdoors, nicht die wahre Zahl.

### L3.1 Definition

Übertragen aus dem Begriff der neutralen Bits in der differentiellen
Kryptanalyse (Biham/Chen 2004) auf Guess-and-Determine statt auf ein
differentielles Merkmal:

> Ein geratenes Bit *i* ist **neutral**, wenn die Propagation bei allen
> übrigen 63 geratenen Bits auf ihrem Lösungswert **auch mit *i* auf dem
> geflippten Wert** konfliktfrei alle Variablen bestimmt.

Neutralität bedeutet: Bit *i* musste zwar irgendeinen Wert bekommen, aber
nicht notwendig den der Lösung — das System schließt so oder so. Ein
neutrales Bit zählt dann nicht zur eigentlich nötigen Ratemenge.

### L3.2 Messung

Werkzeug: dieselbe Propagationsmaschine aus Abschnitt 15
(`k1_propagation.py`, Zwei-Watch-Literale mit Rücknahme), kein externer
Solver. Für jede der 64 geratenen Positionen wird die volle
64-Bit-Zuweisung mit genau diesem einen Bit geflippt gegen die Maschine
geprüft, danach zurückgesetzt (`mark`/`undo`). Zehn unabhängige
Zufallsinstanzen (`k1_neutral_bits.py`).

| Seed | g(r) | neutrale Bits |
|---|---|---|
| 0–9 | 64 | **0** |

**Mittel über 10 Instanzen: 0,00 neutrale Bits von 64. Minimum 0, Maximum 0.**

### L3.3 Positivkontrolle

Dass „null neutrale Bits“ ein echter Befund und nicht ein Fehler in der
Rücknahme-Logik ist, zeigt die Gegenprobe: Bits **außerhalb** der
Ratemenge sind durch Propagation bereits erzwungen und müssen beim Flippen
sofort einen Konflikt auslösen.

| Seed | Stichprobe | Konflikt bei Flip |
|---|---|---|
| 0 | 20 | **20 / 20** |
| 1 | 20 | **20 / 20** |
| 2 | 20 | **20 / 20** |

Die Maschinerie unterscheidet forcierte von freien Bits also zuverlässig;
das Nullergebnis in L3.2 ist damit keine Artefakt-Erklärung wert.

### L3.4 Einordnung

**Satz K.** Bei r = 17 ist keines der 64 wortweise geratenen Nachrichtenbits
neutral bezüglich Unit-Propagation — geprüft einzeln, an zehn unabhängigen
Instanzen, ohne Ausnahme.

~~Damit ist die in Abschnitt 19 offene Frage entschieden: **g(17) = 64 ist die
tatsächliche Zahl, kein Messartefakt eines überdimensionierten Backdoors.**~~

> **Zurückgezogen (L5).** Satz K bleibt als Messwert, trägt die
> Aussage aber nicht: der Flip-Test liefert auch bei einer um 186 Bit zu großen
> Ratemenge null neutrale Bits (L5.2). Der Sprung **war** ein Artefakt — nicht
> der Neutralität wegen, sondern weil die Ratemenge auf Nachrichtenbits
> beschränkt war. Über den Expansionswörtern gilt g\*(17) = 32 (L5.5).

*Ursprünglicher Wortlaut:*
Der Sprung von 0 auf 64 zwischen r = 16 und r = 17 ist real; die glatte Rate
von 32 Bit je Runde beginnt erst ab r = 17 → 18, nicht schon beim Übergang
in die rundenreduzierte Nachrichtenexpansion hinein.

**Reichweite der Aussage (Stand vor L3.5).** Geprüft war Einzelbit-Neutralität
— ob genau ein Bit bei sonst unveränderter Lösung geflippt werden kann. Nicht
geprüft war gemeinsame Neutralität mehrerer Bits gleichzeitig (ein Paar
könnte neutral sein, obwohl keines der beiden es einzeln ist). Nach Lehre 15
(Propagationsgewinne kommen in Wortquanten, nicht bitweise) war das kein
naheliegender nächster Schritt, aber unbeauftragt logisch offen — geklärt in
L3.5.

### L3.5 Gemeinsame Neutralität von Bitpaaren

Direkte Fortsetzung der in L3.4 offen gelassenen Frage: Kann ein **Paar**
geratener Bits gemeinsam geflippt werden, obwohl keines der beiden einzeln
neutral ist?

**Definition.** Ein Paar (i, j) geratener Bits ist **gemeinsam neutral**,
wenn die Propagation bei allen übrigen 62 geratenen Bits auf ihrem
Lösungswert und i **und** j gleichzeitig geflippt konfliktfrei alle
Variablen bestimmt.

**Messung.** Dieselbe Propagationsmaschine, dieselben zehn Instanzen wie in
L3.2. Bei 64 geratenen Bits sind das C(64,2) = 2016 Paare je Instanz, 20.160
insgesamt (`k1_neutral_bits_paare.py`).

| Seed | Paare geprüft | gemeinsam neutral |
|---|---|---|
| 0–9 | 2016 je Seed | **0** |

**Insgesamt: 0 gemeinsam neutrale Paare von 20.160 geprüften, über zehn
unabhängige Instanzen.**

> ⚠ **Schlussfolgerung zurückgezogen (L5.2).** Der Paartest erbt die Blindheit
> des Einzeltests: 0 von 20.160 ist der Erwartungswert des Nullmodells
> (2⁻⁴⁹), keine Bestätigung zweiter Ordnung.

**Einordnung.** Satz K erweitert sich damit auf die zweite Ordnung: Nicht
nur ist kein einzelnes Bit der 64 neutral, auch kein Paar ist es gemeinsam.
Die Ratemenge ist nicht nur einzeln, sondern paarweise starr. Höhere
Ordnungen (Tripel usw.) sind weiterhin ungeprüft, aber bei 0/20.160 auf
Paarebene und der bereits in Lehre 15 dokumentierten Wortquanten-Struktur
ist ein positiver Fund bei Tripeln unwahrscheinlich; das Aufwand-Ertrags-
Verhältnis (C(64,3) = 41.664 Prüfungen je Instanz, ≈ 20-fache Laufzeit von
L3.5) spricht dafür, diese Frage unbeauftragt offen zu lassen statt sie
routinemäßig weiterzutreiben.

---

## L4 CDCL-Kodierungsvergleich: erster Anlauf und Verifikationskette

Ein erster Durchgang zum Kodierungsvergleich (heute Abschnitt 17.4) hatte je Zelle **eine**
Instanz einmal gelöst
und daraus eine Rangfolge abgeleitet: Lösungszeit invers zur Gatterzahl
geordnet, die kleinste Kodierung am langsamsten (Faktor 6,1). Diese Aussage
ist **zurückgezogen**. Vier Prüfungen, in dieser Reihenfolge:

**V6 — Sind die Varianten, was sie behaupten?** Nein, im ersten Anlauf nicht.
`k1_cnf.CNF` hatte kein strukturelles Hashing (identische Teilausdrücke
erzeugten mehrfach Variablen), die `aig`-Variante zerlegte nur XOR und ließ
die Maj als monolithisches Tseitin-Gatter stehen, und die Additionsketten
waren anders geklammert als in der Referenz. Nach Behebung (alles opt-in,
Vorgabewerte reproduzieren die CNF der Abschnitte 15/16 bitgenau):

| Prüfung | Ergebnis |
|---|---|
| AND-Zahlen gegen `auftrag_1_2.py`, r = 1, 2, 4, 16, 32, 64 | **exakt gleich**, beide Varianten |
| XOR-Zahlen | konstant −32 (`or`), ≤ 0,53 % (`andmin`) |
| g(17) je Variante, Modell k1 | **64**, wie die Vorgabe → propagationsäquivalent |
| Semantik | 18/18 Instanzen korrekt, null unerfüllte Klauseln |

**V1 — Maschinenrauschen.** Dieselbe Datei mehrfach, gleicher Solver:
Streuung **0,7–1,8 %**. Zeitmessung ist präzise; Wiederholungsläufe waren
nie die Fehlerquelle.

**V2 — Verteilung bei r = 17.** 60 Instanzen, beide Solver, gepaart.
Die Verteilung ist dort **eng** (Spanne Faktor 2–4, keine Ausreißer, keine
Timeouts). `aig` ist zuverlässig langsamer (46/60 bzw. 51/60, p bis
3·10⁻⁸, bei beiden Solvern gleichgerichtet), aber nur um Faktor ≈ 1,4;
davon gehen 7–10 % auf das Einlesen der größeren Datei (**gemessen 12–22 %**,
siehe L6.2). **Dieser Befund ist in L6.3/L6.4 zurückgezogen**: Faktor 1,4 liegt
innerhalb der Permutationsstreuung, und die feste Darstellung jeder Variante
fällt aus der Paarung nicht heraus. Zwischen `or` und
`andmin` liegt der Medianfaktor bei 1,06 bzw. 1,26 — an der Nachweisgrenze.

**V3 — Verteilung bei r = 18.** Die Messung in 17.4. Hier ist die Verteilung
schwerschwänzig (Faktor 32 bei identischer Kodierung), und nichts bleibt
signifikant.

**Der entscheidende Punkt.** Zwischen r = 17 und r = 18 ändert sich nicht nur
die Höhe, sondern die **Natur** der Laufzeitverteilung: von eng und
gutartig zu schwerschwänzig. Genau deshalb war die Einzelinstanz-Messung
wertlos — sie fiel in den Bereich, in dem eine einzelne Ziehung
größenordnungsweit danebenliegen kann.

**Nebenbefund: Abschnitt 9.1 mischt zwei Quellen.** Die Zeilen „AIG-Basis"
(198.167) und „XAIG, native XOR" (98.899 = 49.265 AND + 49.634 XOR) stammen
aus `xaig.py`; die Zeile „AND-minimaler Übertrag" (106.606 = 21.398 + 85.208)
aus `auftrag_1_2.py`. Beide Skripte bauen verschiedene Graphen. In
`auftrag_1_2.py`s eigenem, konsistentem Rahmen ist die OR-Form **107.217**
groß und die AND-minimale **106.606** — die AND-minimale Form ist also nicht
8 % größer, sondern geringfügig kleiner. Die Gegenüberstellung 98.899 gegen
106.606 in 9.1 verglich zwei verschiedene Bauweisen und trug die dort
gezogene Folgerung nicht; 9.1 nennt die beiden Quellen seither ausdrücklich.

---

## L5 Revision der Messmethodik zu Fortschrittskurve und neutralen Bits

Anlass war ein Formunterschied, kein Rechenfehler: Die Kurve über den
Nachrichtenbits (heute 15.4) wächst ab
r = 18 mit exakt 32 Bit je Runde, springt aber beim Übergang r = 16 → 17 um 64.
L3 hat genau diesen Verdacht geprüft und verworfen. Dieser Abschnitt
prüft die beiden Messungen selbst nach. Werkzeug: `k1_gnd_revision.py`, dieselbe
Propagationsmaschine, kein externer Solver.

Ergebnis vorweg: **Der Verdacht war berechtigt, die Widerlegung in L3
trägt nicht, und die Ursache liegt an einer dritten Stelle** — nicht in der
Streuung, nicht in der Rücknahme-Logik, sondern in einer stillschweigenden
Beschränkung der Ratemenge.

### L5.1 Was reproduzierbar ist

Erste Vermutung war Instanzstreuung: die Kurve und L3 nannten jeweils nur
`seed = 0`.
Nachgemessen über fünf Instanzen je Rundenzahl:

| r | 16 | 17 | 18 | 19 | 20 | 21 | 22 |
|---|---|---|---|---|---|---|---|
| g(r), seeds 0–4 | 0 | 64 | 96 | 128 | 160 | 192 | 224 |

Kein einziger abweichender Wert. **Die publizierte Kurve ist als Messwert
korrekt und über Instanzen stabil.** Damit ist Streuung als Erklärung
ausgeschlossen und der Verdacht muss der *Definition* der Messgröße gelten.

### L5.2 Der Flip-Test aus L3.2 hat keine Trennschärfe

Der Test aus L3.2 kippt je ein Bit der Ratemenge und fragt, ob die Propagation
trotzdem konfliktfrei schließt. Dieser Test kann eine zu groß geratene Menge
prinzipiell nicht erkennen:

> Ist *S* ein starkes Backdoor bezüglich Unit-Propagation, so bestimmt die
> Propagation aus **jeder** Belegung von *S* alles Übrige — oder sie meldet
> Konflikt. Ein geflipptes Bit könnte also nur dann „neutral“ heißen, wenn zu
> der geflippten Belegung ein **zweites Urbild** desselben Zielhashes gehört.
> Der Erwartungswert dafür ist 2⁻⁶⁴ pro Flip.

Null neutrale Bits sind damit exakt die Vorhersage des Nullmodells. Der Befund
aus L3.2 ist nicht falsch — er ist ohne Aussagekraft, weil der Test unter jeder
Hypothese dasselbe Ergebnis liefert.

**Dasselbe gilt für L3.5.** Die Erweiterung auf Bitpaare erbt die Blindheit
unverändert: ein gemeinsam geflipptes Paar könnte nur dann neutral heißen, wenn
zu dieser Belegung ein zweites Urbild gehört. Bei 20.160 geprüften Paaren und
2⁻⁶⁴ je Paar liegt der Erwartungswert bei 2⁻⁴⁹. **0 von 20.160 ist keine
Bestätigung zweiter Ordnung, sondern dieselbe Nullmessung mit größerer
Stichprobe.** Die Aussage „die Ratemenge ist nicht nur einzeln, sondern
paarweise starr" ist damit nicht gemessen; die tragfähige Verallgemeinerung
wäre leave-two-out (L5.4).

**Kontrolle, die das direkt zeigt.** Derselbe Flip-Test, angewandt auf eine
nachweislich viel zu große Ratemenge (ebenenweise Rateordnung, 250 statt
64 Bit — 186 Bit davon entbehrlich):

| Seed | \|wortweise\| | \|ebenenweise\| | Flip-Test (wortweise) | Flip-Test (ebenenweise) |
|---|---|---|---|---|
| 0 | 64 | 250 | 0 | **0** |
| 1 | 64 | 250 | 0 | **0** |
| 2 | 64 | 250 | 0 | **0** |

Der Test meldet auch bei 186 überflüssigen Bits null neutrale Bits.

### L5.3 Die Positivkontrolle aus L3.3 prüft nichts

L3.3 begründet den Nullbefund damit, dass Bits *außerhalb* der Ratemenge beim
Flippen zuverlässig einen Konflikt auslösen (60/60 Treffer). Instrumentiert man
diesen Lauf, ergibt sich:

> **Trail-Zuwachs je geflipptem Kontrollbit: 0. Propagationsschritte insgesamt: 0.**

Nach vollständigem Raten ist jede Variable belegt; der „Konflikt“ entsteht schon
in `enqueue()` an der Wertprüfung, bevor eine einzige Klausel angefasst wird.
Geprüft wird also allein, dass `val()` eine belegte Variable erkennt — weder
`mark`/`undo` noch die Propagation selbst. Die Kontrolle besteht mit derselben
Sicherheit auch dann, wenn die Propagationsmaschine defekt wäre.

### L5.4 Der Test, der die Frage beantwortet: leave-one-out

Notwendigkeit misst man nicht durch Kippen, sondern durch **Weglassen**: Bit *i*
gar nicht setzen und fragen, ob die Propagation trotzdem schließt.

| Seed | Menge | Größe | entbehrliche Bits | Restoffenheit ohne je ein Bit |
|---|---|---|---|---|
| 0 | wortweise | 64 | **0** | 7.137 … 9.907 |
| 0 | ebenenweise | 250 | **186** | 0 … 9.714 |
| 1 | wortweise | 64 | **0** | 7.053 … 9.913 |
| 1 | ebenenweise | 250 | **186** | 0 … 9.719 |

Dieser Test erkennt die überdimensionierte Menge sofort und bestätigt die
wortweise Menge als **einzeln-minimal**: kein einzelnes ihrer 64 Bits ist
verzichtbar.

### L5.5 Der eigentliche Fehler: die Ratemenge war beschränkt

Einzeln-minimal ist nicht dasselbe wie kleinstmöglich. Abschnitt 15 hat g(r)
ausschließlich über den 256 Nachrichtenbits W₀…W₇ gemessen — alle drei
Rateordnungen in 15.5 variieren nur die *Reihenfolge* innerhalb dieser Menge,
nie die Menge selbst. Guess-and-Determine darf aber jede Variable des Systems
raten. Nächstliegende Alternative sind die Expansionswörter W₁₆…W₍ᵣ₋₁₎:

| r | g(r) über W₀…W₇ | **g\*(r) über W₁₆…** | Ersparnis | Nachricht rekonstruiert | Nachrechnung trifft Ziel |
|---|---|---|---|---|---|
| 16 | 0 | **0** | 0 | ✓ | ✓ |
| 17 | 64 | **32** | 32 | ✓ | ✓ |
| 18 | 96 | **64** | 32 | ✓ | ✓ |
| 19 | 128 | **96** | 32 | ✓ | ✓ |
| 20 | 160 | **128** | 32 | ✓ | ✓ |
| 21 | 192 | **160** | 32 | ✓ | ✓ |
| 22 | 224 | **192** | 32 | ✓ | ✓ |
| 23 | 256 | **224** | 32 | ✓ | ✓ |
| 24 | 256 | 256 | 0 | ✓ | ✓ |

Jede Zeile mit Korrektheitsprobe: aus der geschlossenen Propagation wird W₀…W₇
ausgelesen, mit der Referenzimplementierung nachgerechnet und gegen den
Zielhash geprüft — bitidentisch in allen Fällen. Stabil über vier Seeds.

> **g\*(r) = 32 · (r − 16) für 16 ≤ r ≤ 23.**

**Der Sprung bei r = 17 beträgt 32, nicht 64.** Die glatte Rate von 32 Bit je
Runde gilt ohne Ausnahme ab r = 16 — genau das, was L3 vermutet und
verworfen hatte.

**Struktureller Grund, im Padding ablesbar.** Es ist W₉ = W₁₄ = 0, also

> W₁₆ = σ₁(W₁₄) + W₉ + σ₀(W₁) + W₀ = **W₀ + σ₀(W₁)**

(an 1000 Zufallsnachrichten nachgerechnet). Die 17. Runde fordert nur dieses
eine 32-Bit-Aggregat an, nicht W₀ und W₁ einzeln. Wer wortweise rät, bezahlt
32 Bit für Information, die die Runde nie anfordert. Ab r = 18 verschwindet der
Effekt aus der *Rate*, weil W₀ und W₁ dann schon bezahlt sind — der Versatz von
32 Bit bleibt aber im *Niveau* stehen. Genau daher der Formunterschied
zwischen Sprunghöhe und Steigung.

**Die Aufzählung ist erschöpfend.** σ₀ und σ₁ haben über GF(2) beide Rang 32,
sind also bijektiv, und W₍₁₆₊ⱼ₎ enthält Wⱼ additiv. Die Abbildung
(W₀…W₇) → (W₁₆…W₂₃) ist damit dreiecksförmig bijektiv: jeder aufgezählte
Expansionsvektor ist erreichbar, 2^g\* zählt nichts doppelt und nichts umsonst.

### L5.6 Korrekturen

| Fundstelle (heutige Nummerierung) | Aussage bisher | Korrektur |
|---|---|---|
| 15.3/15.4 | g(r) = 32(r − 15) | **g\*(r) = 32(r − 16)**; die alte Kurve gilt nur unter Beschränkung auf Nachrichtenbits |
| 15.3/15.4 | Sprung 0 → 64 bei r = 17 | Sprung 0 → **32** |
| 15.6 | strukturelle Reichweite endet bei r = 22 | endet bei **r = 23** (g\*(23) = 224 < 256, erschöpft erst bei r = 24) |
| 15.6 | „um eine Runde zu gewinnen, müssen 32 Bit zurückgewonnen werden“ | unverändert gültig — die Rate war nie das Problem, nur das Niveau |
| L3.4, Satz K | 0 von 64 Bits neutral, „g(17) = 64 ist die tatsächliche Zahl“ | Messwert bleibt, **Schlussfolgerung fällt**: der Test kann Überdimensionierung nicht erkennen (L5.2) |
| L3.5 | 0 von 20.160 Paaren gemeinsam neutral, „paarweise starr“ | Messwert bleibt, **Schlussfolgerung fällt** aus demselben Grund (L5.2) |
| L3.4 | „der Sprung von 0 auf 64 ist real“ | **widerlegt** (L5.5) |
| 16 | „Neutrale Bits — erledigt“ | die dahinterstehende Frage war *nicht* entschieden; jetzt entschieden, mit umgekehrtem Vorzeichen |

Satz J (Linearzeitlösbarkeit für r ≤ 16) ist nicht berührt; g\*(16) = 0
bestätigt ihn zusätzlich.

### L5.7 Verhältnis zur CDCL-Messung in Abschnitt 17

17.3 stützt die Lesart aus 20/21 mit dem Argument, Propagationsstruktur und
CDCL-Laufzeit brächen „an vergleichbarer Stelle“ ein. Diese Stütze bleibt
bestehen, aber die Zahl darin ändert sich: Der Propagationsübergang kostet
**32 Bit, nicht 64**. Der qualitative Befund — ein scharfer Übergang genau
dort, wo die Nachrichtenexpansion einsetzt — ist unberührt, denn g\*(16) = 0
gegen g\*(17) = 32 ist derselbe Sprung von „gar nichts zu raten“ auf „ein
volles Wort zu raten“. Zu korrigieren ist nur der Nebensatz in 17.3, der die
strukturelle Reichweite mit r = 22 und g(22) = 224 beziffert: richtig ist
**r = 23 mit g\*(23) = 224**.

### L5.8 Was diese Korrektur nicht bedeutet

Der Angriffsaufwand sinkt um Faktor 2³², die Reichweite wächst um eine Runde —
beides ändert an der Gesamtlage nichts. 2²²⁴ Propagationsläufe bei r = 23 sind
so unerreichbar wie 2²⁵⁶, und die Einschränkung aus Lehre 16 (erfüllbar
konstruierte Instanzen, bekannte Lösung, keine Rückverfolgung) gilt für g\*
unverändert. Der Wert der Revision liegt nicht in der kleineren Zahl, sondern
darin, dass die Kurve jetzt **eine einzige Gerade ohne Knick** ist: ein Knick
ohne strukturelle Erklärung war das eigentliche Warnsignal.

**Weiterhin offen:** ob eine Ratemenge über noch anderen Variablen —
Zustandswörtern statt Nachrichten- oder Expansionswörtern — unter
32 · (r − 16) kommt. Diese Revision hat die Beschränkung auf W₀…W₇ aufgehoben,
aber die Menge der geprüften Alternativen nicht ausgeschöpft.

### L5.9 Methodische Lehren aus dieser Revision

Vier Lehren, als Nummern 20–23 in L7 aufgenommen: ein Test ohne Trennschärfe
ist kein Test; eine Positivkontrolle muss den fraglichen Mechanismus
durchlaufen; Freiheitsgrade zählt man dort, wo sie verbraucht werden; ein Knick
ohne Mechanismus ist ein Messfehlerverdacht.

---

## L6 Revision der Messmethodik zur CDCL-Messung

Anlass war eine Rückfrage zum Befund in 17.4: Zwei Solver ordnen dieselben
Kodierungen gegenläufig, die Streuung beträgt Faktor 32, und einzelne Läufe
sind praktisch nicht wiederholbar. L4 hat darauf bereits mit einer
Verifikationskette reagiert (V1 Maschinenrauschen, V2 r = 17, V3 r = 18) und
den ersten Anlauf zurückgezogen. Dieser Abschnitt prüft, ob die Kette
vollständig ist. Werkzeuge: `k1_v4_permutation.py`, `k1_v5_overhead.py`.

Ergebnis vorweg: **Die Kette hat eine Lücke und eine unterschätzte Größe.** Der
Nullbefund bei r = 18 bleibt bestehen, der Positivbefund bei r = 17 nicht.

### L6.1 Was in 17.4/L4 methodisch richtig ist

Damit die Kritik einzuordnen ist, zuerst das Tragfähige — es ist die Mehrzahl
der Entscheidungen:

- **Die Paarung ist korrekt gebaut.** In `k1_v2_instanzvarianz.erzeuge` hängt
  das Ziel nur vom Seed ab, nicht von der Variante; bei gleichem Seed kodieren
  alle drei Varianten dieselbe Aufgabe. Instanzschwierigkeit fällt als
  Störgröße tatsächlich heraus.
- **Kein Wert zensiert**, Timeouts werden gezählt statt verrechnet.
- **Vorzeichentest statt Mittelwert** ist bei schwerschwänziger Verteilung die
  richtige Wahl.
- **Der Rückzug des ersten Anlaufs war korrekt** und aus dem richtigen Grund
  (Einzelinstanz im schwerschwänzigen Bereich).

### L6.2 Der Zeitnehmer misst mehr als das Lösen

`k1_sat_messlauf.lauf` startet die Uhr vor dem Kindprozess:

```
t0 = time.time(); p.start(); p.join(timeout)
```

Im Kindprozess laufen danach Interpreterstart, `import pysat`, das Parsen der
DIMACS-Datei in reinem Python und der Bootstrap der Klauseldatenbank — und
erst dann `solve()`. **Alle Summanden außer dem letzten wachsen mit der
Klauselzahl**, also mit genau der Größe, deren Wirkung 17.4 untersucht. Das ist
keine Zufallsstörung, sondern eine systematische Verzerrung entlang der
Untersuchungsachse.

17.4 schätzt diesen Anteil bei r = 17 auf 7–10 %. Gemessen statt geschätzt
(gleicher Kindprozess-Pfad, gleiche Datei, nur ohne `solve()`; 3 Instanzen,
je 3 Wiederholungen):

| Variante | Klauseln (r = 17) | Solver | Overhead | Gesamt | Anteil |
|---|---|---|---|---|---|
| `aig` | 131.477 | CaDiCaL | 0,30 s | 1,97 s | **15,0 %** |
| `aig` | 131.477 | Kissat | 0,23 s | 1,03 s | **22,5 %** |
| `xaig_or` | 77.475 | CaDiCaL | 0,21 s | 1,09 s | 19,1 % |
| `xaig_or` | 77.475 | Kissat | 0,16 s | 1,04 s | 15,2 % |
| `xaig_andmin` | 84.677 | CaDiCaL | 0,22 s | 1,17 s | 18,4 % |
| `xaig_andmin` | 84.677 | Kissat | 0,17 s | 1,45 s | 12,1 % |

**Der Anteil liegt bei 12–22 %, nicht bei 7–10 %** — rund doppelt so hoch wie
angegeben, und der Overhead der größten Kodierung ist absolut der größte
(0,30 s gegen 0,21 s unter CaDiCaL). Nach Abzug verschieben sich die Faktoren
spürbar, aber nicht dramatisch (CaDiCaL `aig`/`xaig_or` 0,55× → 0,53×; Kissat
`aig`/`xaig_andmin` 1,41× → 1,60×). **Der Overhead allein kippt den r-17-Befund
nicht** — er erklärt einen Teil davon und war um Faktor 2 unterschätzt.

### L6.3 Die Lücke in der Kontrollkette: Darstellungsvarianz

V1 misst dieselbe Datei mehrfach (0,7–1,8 %). V2/V3 messen verschiedene
Instanzen (Faktor 2–4 bzw. 32). Dazwischen fehlt die Quelle, die der
Kodierungsvergleich unkontrolliert mitmisst:

> **Gleiche Instanz, gleiche Kodierung, nur andere Darstellung** — Variablen
> umnumeriert, Klauseln und Literale umgeordnet. Die Aufgabe ist identisch, die
> Permutation ist erfüllbarkeitserhaltend und bildet Lösungen bijektiv ab.

CDCL-Solver sind gegen die Darstellung nicht invariant: Verzweigungsheuristik,
Klauseldatenbank und Vorverarbeitung hängen an der Reihenfolge des Auftretens.
Gemessen an der Instanz aus V2 (Seed 0, r = 17), 12 Permutationen je Zelle:

| Variante | Solver | min | Median | max | **max/min** |
|---|---|---|---|---|---|
| `aig` | CaDiCaL | 1,11 | 2,13 | 2,58 | **2,33×** |
| `aig` | Kissat | 1,08 | 2,10 | 4,64 | **4,31×** |
| `xaig_or` | CaDiCaL | 0,55 | 1,13 | 1,29 | **2,36×** |
| `xaig_or` | Kissat | 0,94 | 1,29 | 2,28 | **2,43×** |
| `xaig_andmin` | CaDiCaL | 1,09 | 1,27 | 1,53 | **1,41×** |
| `xaig_andmin` | Kissat | 1,33 | 2,27 | 2,90 | **2,17×** |

**Reine Umnumerierung erzeugt bei r = 17 Faktor 1,4 bis 4,3.** Zum Vergleich:
V2 berichtet dort als Kodierungseffekt Faktor ≈ 1,4. **Der berichtete Effekt
liegt vollständig innerhalb der Streuung, die schon das bloße Umschreiben
derselben Aufgabe erzeugt.**

### L6.4 Warum die Paarung das nicht auffängt

Der naheliegende Einwand lautet: Permutationsstreuung ist symmetrisches
Rauschen, und der gepaarte Vorzeichentest über 60 Instanzen mittelt Rauschen
weg. Das gilt hier gerade nicht:

> Jede Kodierungsvariante hat **eine feste** Darstellung — die, die ihr
> Konstruktionsweg erzeugt. Diese Darstellung ist über alle 60 Instanzen
> **dieselbe**. Ihr Beitrag ist damit kein Rauschen, das sich herausmittelt,
> sondern ein **konstanter Versatz**, den der Vorzeichentest in jeder Instanz
> gleichgerichtet mitzählt.

Genau das erzeugt hohe Signifikanz bei fehlender Kausalität: p = 3·10⁻⁸ misst,
wie *konsistent* der Versatz ist, nicht, *woher* er kommt. Direkt sichtbar am
Vergleich der natürlichen Reihenfolge (Permutation 0 — das, was 17.4
tatsächlich gemessen hat) mit dem Median über die Permutationen:

| Variante | Solver | natürliche Reihenfolge | Permutationsmedian | Verhältnis |
|---|---|---|---|---|
| `aig` | CaDiCaL | 2,20 s | 2,12 s | 1,04× |
| `aig` | Kissat | 1,08 s | 2,10 s | **0,51×** |
| `xaig_or` | Kissat | 0,98 s | 1,29 s | 0,76× |
| `xaig_andmin` | Kissat | 1,33 s | 2,26 s | 0,59× |

Unter Kissat ist die natürliche Reihenfolge von `aig` etwa **doppelt so
schnell wie eine typische Permutation derselben Formel**. Ein solcher
Sonderstatus der natürlichen Reihenfolge ist über alle Instanzen konstant und
für den Vergleich der Kodierungen nicht korrigierbar, solange die Darstellung
nicht randomisiert wird.

**Richtiges Design:** je Instanz und Variante eine *zufällige* Permutation
ziehen. Dann wird der Darstellungsbeitrag zu Rauschen, das der Vorzeichentest
tatsächlich wegmittelt, und der Test misst die Kodierung.

### L6.5 Das Vorzeichenargument trägt nicht

17.4 begründet den Nullbefund unter anderem so: „Die beiden Solver
widersprechen sich sogar in der Richtung … Ein echter Kodierungseffekt wechselt
nicht das Vorzeichen mit dem Solver." Beide Hälften halten nicht:

- **7 von 10 ist kein Vorzeichen.** Im exakten Vorzeichentest ist 7/10
  beidseitig p = 0,344. Zwei Stichproben mit p = 0,34 in entgegengesetzte
  Richtungen sind der Normalfall unter der Nullhypothese — es gibt keinen
  Widerspruch, der erklärt werden müsste, und daraus folgt nichts.
- **Die Prämisse ist falsch.** Kodierungseffekte dürfen solverabhängig sein und
  sind es regelmäßig: CaDiCaL und Kissat unterscheiden sich in Vorverarbeitung
  und Inprocessing, und XOR-lastige Formeln werden davon verschieden berührt.
  Ein Effekt, der nur bei einem Solver auftritt, ist ein solverabhängiger
  Effekt, kein Nicht-Effekt.

Der Nullbefund selbst bleibt richtig — er folgt aus den nicht signifikanten
p-Werten und der ehrlich benannten geringen Trennschärfe (n = 10), nicht aus
dem Vorzeichenargument. Zu streichen ist nur die Begründung.

### L6.6 Korrigierte Lesart

| Aussage in 22 | Status nach dieser Prüfung |
|---|---|
| 17.2/17.3: Reichweite 18 Runden, r = 19 Timeout, beide Solver | **unberührt** — Reichweitenaussage hängt nicht an Zeitvergleichen |
| 17.4: kein Kodierungseffekt bei r = 18 | **bleibt** — eine zusätzliche Rauschquelle macht einen Nullbefund nicht positiv |
| 17.4: „Instanzvarianz erklärt den Unterschied" | **unbelegt** — Darstellungsvarianz ist nicht abgetrennt; Faktor 32 bei r = 18 ist nicht als Instanzeffekt nachgewiesen |
| 17.4: Vorzeichenargument (Richtungswechsel) | **gestrichen** (L6.5) |
| 17.4/L4: Einlesen macht 7–10 % aus | **korrigiert auf 12–22 %** (L6.2) |
| L4 V2: „`aig` ist zuverlässig langsamer", Faktor ≈ 1,4, p bis 3·10⁻⁸ | **zurückgezogen** — Effekt liegt in der Permutationsstreuung (1,4–4,3×), und die Paarung korrigiert den festen Darstellungsversatz nicht (L6.3, L6.4) |
| L4: „zwischen r = 17 und r = 18 ändert sich die Natur der Verteilung" | **plausibel, aber nicht mehr belegt** — die enge Verteilung bei r = 17 war die Grundlage; ihre Enge ist mit Faktor 1,4–4,3 aus reiner Permutation nicht mehr gegeben |

**Nicht gemessen:** die Permutationsstreuung bei r = 18. Bei Laufzeiten bis
616 s je Lauf war das im Rahmen dieser Prüfung nicht leistbar. Solange sie
fehlt, ist offen, ob der Faktor 32 aus der Instanz oder aus der Darstellung
stammt — und damit auch, ob die Verteilungsform sich zwischen r = 17 und
r = 18 wirklich ändert. Das ist die nächste sinnvolle Messung, und sie ist mit
`k1_v4_permutation.py --r 18` unmittelbar durchführbar.

### L6.7 Antwort auf die Ausgangsfrage

Die Ausgangsbeobachtung war: zwei Solver, gegenläufige Ergebnisse, keine
Reproduzierbarkeit. Die Auflösung:

> **Es gibt nichts zu reproduzieren.** Die berichteten Unterschiede zwischen
> Kodierungen liegen unterhalb der Streuung, die dieselbe Aufgabe schon bei
> bloßer Umnumerierung zeigt. Die Gegenläufigkeit der Solver ist keine
> Anomalie, sondern das erwartete Bild, wenn zwei unabhängige Ziehungen aus
> derselben Rauschquelle verglichen werden.

Das Unbehagen war berechtigt und zeigte auf eine echte Lücke — allerdings
nicht auf einen Rechenfehler, sondern auf eine fehlende Kontrolle.

### L6.8 Methodische Lehren aus dieser Revision

Vier Lehren, als Nummern 24–27 in L7 aufgenommen: der Zeitnehmer gehört um das
Gemessene gelegt; Paarung entfernt nur Störgrößen, die zwischen den Paaren
variieren; zu jedem Vergleichsobjekt gehört seine Invarianzgruppe; ein
Nullbefund und seine Begründung sind zwei Dinge.

---

## L7 Methodische Lehren

1. **Kontrollgruppe ist nicht optional.** Bei jeder Suchmethode dieselbe Suche
   auf Zufallsdaten mitlaufen lassen. Ohne sie ist eine Trefferquote nicht
   interpretierbar. Dies hätte die historische >70-%-Beobachtung sofort erklärt.

2. **Positivkontrolle einbauen.** Lawineneffekt und Bit-Bias erkannten die
   degenerierte Variante (K = 0) nicht — die Tests waren blind für Symmetrien.
   Erst der Rotationstest bestand seine eigene Positivkontrolle.

3. **Cube-Summen liefern nur untere Schranken.** Bei 25 Cubes wurden 21 Bits mit
   Grad ≥4 gefunden, bei 800 Cubes 175. Der niedrige Wert war Messartefakt.

4. **Identische Abtastung für alle Kandidaten.** Ein scheinbarer Effekt
   (Kubikwurzeln z = +1,07 in K1-1) verschwand bei gleicher Abtastung.

5. **Sparsamkeitsdruck kleiner als das Nutzsignal halten.** Ein Druck von
   0,0008/Knoten bei einem Signalunterschied von 0,0006 lehrt die Evolution,
   kleine statt gute Formeln zu bevorzugen.

6. **Minimalität ist metrikabhängig — und der Unterschied kann Faktor 3
   betragen.** Die beiden Maj-Formen kosten in Wortoperationen identisch
   (je 4) und in AND-Gattern Faktor 3 (3 gegen 1). Ch mit 3 statt 4
   Wortoperationen ist auf Gatterebene 1–2 % *größer*. Carry-Save spart
   Latenz und kostet Gatter. Eine Optimierungsaussage ohne Angabe der
   Kostenmetrik ist keine Aussage.

7. **Mittelungsbereich vor der Messung festlegen.** Der Quadratwurzel-Befund
   entstand, weil über genau die vier Runden gemittelt wurde, in denen ein
   Artefakt wirkt. Über 8 oder 16 Runden verschwindet er.

8. **Entartungen zwischen Parametern prüfen.** Zwei Konstantensätze aus
   derselben Bildungsvorschrift können identische Werte enthalten. Die
   Differenz betrug hier 4,71 Sigma — mehr als jeder echte Effekt der Messreihe.

9. **Die Erzeugungsvorschrift der Stichprobe ist Teil des Experiments.**
   Ein aufsteigender Zähler als Eingabequelle erzeugte scheinbar dramatische
   Struktur (Rang 28 statt 200), die vollständig aus der Zählerform stammte
   (Abschnitt L1.1). Zufallsquelle statt Zähler.

10. **Repräsentation vor Heuristik.** Die 50-%-Reduktion des Graphen kam
   nicht aus Rewriting-Heuristiken, sondern aus der Wahl der richtigen
   Darstellung (XAIG statt AIG für eine XOR-lastige Funktion).

11. **Ephemere Mini-Batches statt fixem Holdout.** Auswendiggelerntes pflanzt
   sich nicht fort; Generalisierung wird in die Fitness eingebaut.

12. **Die naheliegende Ursache ist nicht die richtige.** Die Bitebenen-Kopplung
   wurde zunächst den Rechtsschiften zugeschrieben. Der faktorielle Test
   (14.6) zeigt: Schift und Rotation sind ununterscheidbar, entscheidend ist
   allein die Richtung. Eine Ursachenvermutung ohne Variantentest ist eine
   Vermutung.

13. **Jede Lösung braucht eine Probe im eigenen Modell.** Der Löser in 14.4
   lieferte ein plausibles Endergebnis aus einer falschen Rechnung. Aufgefallen
   ist es nur, weil die linearisierte Lösung im linearisierten Modell geprüft
   wurde — ein Test, der bei korrektem Löser trivial besteht und deshalb leicht
   weggelassen wird.

14. **Kommentare im eigenen Code sind keine Messwerte.** Tabelle 12.1 übernahm
   eine falsche Kommentarzeile statt der danebenstehenden Skriptausgabe
   (L2.2). Zahlen gehören aus dem Programmlauf ins Dokument, nicht aus der
   Prosa daneben.

15. **Gierige Suche auf der falschen Granularität ist schlechter als eine
   feste Reihenfolge.** Bitweise Auswahl fand bei r = 17 eine Ratemenge von 73
   statt 64 Bits (15.5), weil der Propagationsgewinn erst beim vollständigen
   Wort anfällt und eine myopische Auswahl ihn nicht kommen sieht. Vor jeder
   Heuristik ist zu klären, in welchen Quanten das Nutzsignal überhaupt
   auftritt.

16. **Erfüllbar konstruierte Instanzen messen Struktur, nicht Machbarkeit.**
   In Abschnitt 15 ist die Lösung bekannt und wird beim Raten verwendet; es
   gibt keine Rückverfolgung. g(r) ist deshalb eine untere Schranke für den
   Suchaufwand und keine Laufzeit. Das ist gewollt — aber es muss dabeistehen.

17. **Eine einzelne SAT-Laufzeit ist kein Messwert.** Der erste Anlauf zu 17.4
   verglich je eine Instanz je Zelle und leitete daraus eine Rangfolge ab. Bei
   r = 18 streut dieselbe Kodierung über Instanzen um Faktor 32, während das
   Maschinenrauschen bei 0,7–1,8 % liegt (L4). Wiederholungsläufe auf
   derselben Datei helfen nicht — sie messen nur das Rauschen. Nötig sind
   viele Instanzen und eine Rangstatistik. Verschärfend: bei r = 17 ist die
   Verteilung noch eng (Faktor 2–4); die Schwerschwänzigkeit entsteht erst
   beim Übergang zu r = 18, also genau dort, wo gemessen wurde.

18. **Zensierte Werte sind keine Gleichheit.** Aus „alle drei Varianten
   erreichen bei r = 19 den Timeout" folgt nur T > 600 s für jede — nicht,
   dass ihre Reichweite gleich ist. Ein Timeout ist eine Schranke, kein Wert;
   wer ihn wie einen Messwert verrechnet, erzeugt Übereinstimmungen, die es
   nicht gibt.

19. **Varianten müssen beweisen, dass sie Varianten sind.** Drei Kodierungen
   wurden als die Verdrahtungen aus 9.1 ausgegeben, ohne dass das geprüft war;
   tatsächlich fehlten strukturelles Hashing und die Zerlegung der Maj (L4).
   Der Nachweis kostete wenig — Gatterzahlen gegen die Referenz und g(r) je
   Variante — und hätte den ganzen Fehldurchgang erspart.

20. **Ein Test, der unter jeder Hypothese dasselbe sagt, ist kein Test.** Der
   Flip-Test in L3.2 liefert null neutrale Bits, gleichgültig ob die Ratemenge
   passend oder um 186 Bit zu groß ist. Vor der Messung ist zu prüfen, welches
   Ergebnis die Gegenhypothese vorhersagt — hier: dasselbe. Eine größere
   Stichprobe heilt das nicht: L3.5 hat den blinden Test von 64 auf 20.160
   Prüfungen skaliert und damit nur die Nullmessung vergrößert.

21. **Eine Positivkontrolle muss den fraglichen Mechanismus durchlaufen.** Die
   Kontrolle in L3.3 sollte `mark`/`undo` und die Propagation absichern, löste
   aber null Propagationsschritte aus. Kontrollen gehören instrumentiert, nicht
   nur bestanden.

22. **Freiheitsgrade zählt man an der Stelle, an der sie verbraucht werden.**
   g(r) wurde über Nachrichtenbits gemessen, verbraucht wird Freiheit aber am
   Expansionswort. Der Unterschied betrug hier genau ein Wort und erzeugte einen
   Knick, der nach Struktur aussah und keine war.

23. **Ein Knick ohne Mechanismus ist ein Messfehlerverdacht.** Sieben Punkte
   auf einer Geraden und ein Ausreißer am Rand: die Erklärung lag nicht im
   Objekt, sondern in der Messgröße.

24. **Der Zeitnehmer gehört um das Gemessene gelegt, nicht um den Prozess.**
   `lauf()` maß Spawn, Import und Parsen mit — Größen, die mit der
   CNF-Größe wachsen, also mit der Untersuchungsvariablen. Eine Messung, deren
   Overhead entlang der Untersuchungsachse skaliert, ist verzerrt, nicht
   verrauscht.

25. **Paarung entfernt nur Störgrößen, die zwischen den Paaren variieren.**
   Die Instanzschwierigkeit variiert und fällt heraus; die Darstellung jeder
   Variante ist über alle Paare konstant und fällt nicht heraus. Ein hoch
   signifikanter Vorzeichentest belegt Konsistenz, nicht Ursache.

26. **Zu jedem Vergleichsobjekt gehört seine Invarianzgruppe.** Eine CNF ist
   nur bis auf Umnumerierung bestimmt; ein Solver ist gegen diese Gruppe nicht
   invariant. Wer zwei CNFs vergleicht, muss über die Gruppe mitteln —
   sonst vergleicht er Repräsentanten statt Objekte.

27. **Ein Nullbefund und seine Begründung sind zwei Dinge.** Der Nullbefund in
   17.4 hält; die Begründung „ein echter Effekt wechselt nicht das Vorzeichen
   mit dem Solver" ist unabhängig davon falsch. Falsche Argumente für richtige
   Schlüsse fallen bei der nächsten Messung um.
