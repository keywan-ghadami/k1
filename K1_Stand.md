# K1 — Wissensstand

**SHA-256-Kompressionsfunktion unter Bitcoin-Randbedingungen. Bereinigter Stand.**

Dieses Dokument enthält nur, was nach allen Nachprüfungen und Revisionen
**gegenwärtig gilt**. Herleitungen, Messprotokolle, verworfene Anläufe und die
Geschichte der Korrekturen stehen im Laborbuch (`K1_Laborbuch.md`). Verweise der
Form **[LB 24.5]** zeigen auf den dortigen Abschnitt; die zugehörigen Skripte
liegen in `programme/`.

Grundsatz für alle Einträge: gerechnet, nicht geschätzt; jede Messung mit
Kontrollgruppe. Was nur geschätzt oder nicht gemessen ist, ist als solches
gekennzeichnet.

---

## 0. Gegenstand und Notation

### 0.1 Untersuchte Funktionen

| Symbol | Definition |
|---|---|
| **F** | SHA-256-Kompressionsfunktion in Grundform: freier 512-Bit-Block (W₀–W₁₅), fester IV nach FIPS 180-4. Vergleichsmaßstab und Instanzform der Literatur (Modell `block`). |
| **K0** | Zweiter Block des **ersten** Durchlaufs über den 80-Byte-Header. Midstate fest, frei sind die 4 Nonce-Byte in W₃ (2³² Eingaben). |
| **K1** | SHA-256 auf exakt 32 Byte. Ein Block, Padding fest (W₈–W₁₅ konstant), frei sind W₀–W₇ (256 Bit). **Identisch mit dem zweiten Durchlauf des Bitcoin-Double-Hash** (Modell `k1`). |
| **K1-R** | K1 mit W₀ ≡ −σ₀(W₁) mod 2³². 224 freie Bit; erzwingt W₁₆ = 0. |
| **K1-1** | K1 mit Byte 0–29 auf Null: 16 freie Bit in W₇, 65.536 Eingaben, erschöpfend analysierbar. |
| **K1-1[p]** | K1-1 mit Füllbyte p ∈ {0x00, 0xFF, 0xAA, 0x55, 0x0F}; K1-1 = K1-1[0x00]. |
| **K1⟨r⟩**, K1(r) | auf r Runden reduziert; ohne Angabe 64 Runden. |
| **Variante T** | K1 mit Linksschiften statt Rechtsrotationen in allen vier σ/Σ; sonst unverändert. Nur als Kontrastobjekt [LB 18.7]. |

### 0.2 Implementierungen derselben Funktion

Alle bitidentisch, verschieden nur im Aufwand und in der Kostenmetrik.

| Notation | Bedeutung |
|---|---|
| K1^std | Lehrbuchform, 952 Wortoperationen |
| K1^spez | konstantengefaltet, 861 Wortoperationen |
| K1^aig | And-Inverter-Graph |
| K1^xaig | AIG mit nativen XOR-Knoten |

Gatterzahlen hängen vom Konstruktionsweg ab und sind nur innerhalb desselben
Skripts vergleichbar (siehe 3.1).

### 0.3 Begriffe

| Begriff | Definition |
|---|---|
| **gültig** | bei K1-1: Ausgabe mit ≥ 10 führenden Nullbits (81 von 65.536 Werten) |
| **Kostenmetrik** | Wortoperationen, AND-Zahl (multiplikative Komplexität), AND-Tiefe oder Gesamtgatter. Minimalitätsaussagen gelten nur relativ zu einer Metrik. |
| **g\*(r)** | Größe der kleinsten gefundenen Ratemenge, nach deren Belegung Unit-Propagation K1(r) vollständig bestimmt (starkes Backdoor bzgl. UP), Ratemenge über beliebigen Systemvariablen |
| **g(r)** | dieselbe Größe, aber beschränkt auf Nachrichtenbits W₀…W₇ — historische Messgröße, um ein Wort zu hoch |

---

## 1. Sätze

Exakte Aussagen — bewiesen, konstruktiv nachgewiesen oder erschöpfend geprüft.
Unabhängige Nachrechnung mit einer zweiten Implementierung: [LB 19.1].

### 1.1 Padding, Anfangs- und Endrunden

| Satz | Aussage | Quelle |
|---|---|---|
| **1** Padding | W₈ = 0x80000000, W₉…W₁₄ = 0, W₁₅ = 0x00000100 | [LB 1] |
| **2** Nullstelle W₁₆ | Unter W₀ ≡ −σ₀(W₁) gilt W₁₆ = 0, und nur W₁₆. Allgemein unter K1-Padding: **W₁₆ = W₀ + σ₀(W₁)** | [LB 1, 24.5] |
| **3** Davies-Meyer | Unter H = 0 gilt State₆₄⁽ⁱ⁾ ≡ ~IVᵢ + 1 mod 2³² (Tabelle [LB 1]) | [LB 1] |
| **4** Runde 0 | a₁ = W₀ + 0xfc08884d, e₁ = W₀ + 0x98c7e2a2, beide affin in W₀ | [LB 1] |
| **5** Runde 1 | genau 15/32 Ch-Bits und 17/32 Maj-Bits determiniert; nur in Runde 1 | [LB 1] |
| **6** K1-1 | Zustand in Runden 0–6 konstant (freie Bits liegen in W₇) | [LB 1] |
| **8** Ausgangskegel | Runden 61–63 für H₇ irrelevant (h₆₄ = g₆₃ = f₆₂ = e₆₁). Bekannter ASIC-Early-Exit, hier nur reproduziert | [LB 1] |

### 1.2 Größe, Grad, Äquivalenz

| Satz | Aussage | Quelle |
|---|---|---|
| **7** obere Schranke | H₇ braucht 861 von 952 Wortoperationen (K1), 747 (K1-1) | [LB 1, 3] |
| **9** Grad K1-1 | Ausgabebits Grad 15–16, 32.343–33.093 ANF-Monome (Mittel 32.765,7; Zufall 32.768), über alle 256 Bits | [LB 1] |
| **10** Abzählschranke | fast alle Funktionen mit 81 Mintermen aus 2¹⁶ brauchen ≥ 60 Gatter | [LB 1] |
| **11** affine Inäquivalenz | K1-1[p] für die fünf p paarweise nicht affin äquivalent (Nichtlinearität auf 12-Bit-Restriktion: 1924 / 1929 / 1925 / 1931 / 1927 für 0x00 / 0xFF / 0xAA / 0x55 / 0x0F) | [LB 1] |
| **A** Ch/Maj minimal | über {∧, ∨, ⊕, ¬}: Ch = 3, Maj = 4 Operationen (Wortoperationsmetrik) | [LB 7.2] |
| **B** Zwei Ketten | Kompressionsfunktion ≡ zwei gekoppelte Rekursionen in a und e; 13 statt 25 Operationen je Runde inkl. Datenbewegung | [LB 7.3] |
| **C** Sigma als clmul | Σ₀ = x ⊛ 0x40080400, Σ₁ = x ⊛ 0x04200080 mod (x³²−1) | [LB 7.4] |
| **D** affine Bits | Runden 1–2: alle 256 Ausgabebits affin; ab Runde 3: keines | [LB 9.4] |
| **E** K1-1 injektiv | null Kollisionen auf 256 Bit (erschöpfend); Trunkierungen auf Zufallsniveau | [LB 9.5] |
| **F** reduzierte Runden | K1-1 ab Runde 8 injektiv, Runden 1–4 konstant | [LB 9.6] |

### 1.3 Lineare Schichten

x³² + 1 = (x + 1)³² über GF(2); der Ring ist nicht halbeinfach, invertierbar sind
genau die Elemente mit ungerader Termzahl. Σ₀, Σ₁, σ₀, σ₁ haben Rang 32/32, sind
also bijektiv. **Σ₀⁻¹ = 0xcbd1a68d, Σ₁⁻¹ = 0x6ab84f6c.** [LB 8]

Folge: Differenzen passieren die σ/Σ-Schichten mit Wahrscheinlichkeit 1. Der
Wahrscheinlichkeitsverlust differentieller Pfade entsteht ausschließlich an
modularen Additionen und Ch/Maj [LB 8.1]. Für die **algebraische Invertierung**
gilt das nicht: dort wirken σ/Σ als Richtungssperre (1.4, Satz I).

### 1.4 Rückwärtsrechnung

| Satz | Aussage | Quelle |
|---|---|---|
| — Bijektion | (W₄₈…W₆₃) ⟷ (W₀…W₁₅) ist eine Bijektion auf 512 Bit | [LB 18.1] |
| **G** Rückwärtstiefe | Bei fester Wahl von W₄₈…W₆₃ ist der Rückwärtslauf über alle 64 Runden deterministisch. Die gesamte Schwierigkeit liegt in **einer** Bedingung: W₈…W₁₅ = Padding (256 Bit), erstmals prüfbar in Inversionsschritt 33; früher Abbruch spart höchstens Faktor 1,45 | [LB 18.2, 18.3] |
| **H** Linearisierung | Das XOR-linearisierte Modell folgt der echten Rückwärts-Schedule genau **einen** Schritt; exakte Lösungen des linearisierten Systems treffen das Padding nicht besser als Zufall (128,4 gegen 127,7 von 256) | [LB 18.4, 18.5] |
| **I** Richtungssperre | Eine einzige Rechtsrotation hebt die Abwärtsreichweite in einem Schritt von 0 auf 18–19, die Kosten je Lösungsschritt eines ebenenweisen Lösers von 2¹⁶ auf 2³⁰⁴; nach drei Schritten ist die Reichweite maximal (31) | [LB 18.8] |

**Kern:** Überträge sind kein Hindernis — sie fließen aufwärts und lassen sich
von der niedrigsten Bitebene aufwärts abarbeiten. Das Hindernis ist, dass σ und
Σ Information abwärts bewegen. Ein faktorieller Test zeigt: Schift und Rotation
sind ununterscheidbar, entscheidend ist nur die Richtung [LB 18.6]. Ohne die
Abwärtsbewegung (Variante T) ist die volle Kompressionsfunktion eine T-Funktion
und in Sekunden rückwärts lösbar: echtes Urbild nach 161 Knoten, Aufwand
32 · 2¹⁶ statt 2⁵¹² [LB 18.7].

Damit ist die Methodenfamilie Hensel-Lifting / 2-adisch / T-Funktion
(Klimov–Shamir) für SHA-256 mit Zahl ausgeschlossen.

### 1.5 Guess-and-Determine

**Satz J (Linearzeitlösbarkeit für r ≤ 16).** Für r ≤ 16 bestimmt reine
Unit-Propagation aus dem Zielhash die gesamte Nachricht, ohne ein geratenes Bit.
Konstruktiv verifiziert für r = 9, 12, 16 [LB 20.2]. Ursache: Vorwärtswelle vom IV
(Runden 0–7) und Rückwärtswelle durch die Padding-Runden 8–15 treffen sich; das
freie Schedule-Fenster ist exakt 16 Runden breit. Ab r = 18 bestimmt Propagation
ohne Raten kein einziges Nachrichtenbit mehr.

**Ratemenge (konstruktiv, je Zeile Nachrechnung gegen den Zielhash, vier Seeds):**

> **g\*(r) = 32 · (r − 16) für 16 ≤ r ≤ 23** — eine Gerade ohne Knick.
> Jede Runde über 16 kostet genau ein 32-Bit-Wort Freiheit. [LB 24.5]

| r | ≤ 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | ≥ 24 |
|---|---|---|---|---|---|---|---|---|---|
| g\*(r) | 0 | 32 | 64 | 96 | 128 | 160 | 192 | 224 | 256 |

- Geraten wird auf den Expansionswörtern W₁₆…W₍ᵣ₋₁₎. Die Abbildung
  (W₀…W₇) → (W₁₆…W₂₃) ist dreiecksförmig bijektiv; die Aufzählung ist erschöpfend
  und zählt nichts doppelt.
- Grund für die Ersparnis gegenüber Nachrichtenbits: Runde 17 fordert nur das
  Aggregat W₁₆ = W₀ + σ₀(W₁) an, nicht W₀ und W₁ einzeln.
- Die strukturelle Reichweite des Verfahrens endet bei **r = 23** (2²²⁴).
- Auf Nachrichtenbits beschränkt gilt g(r) = 32·(r − 15) für 17 ≤ r ≤ 23 (stabil
  über fünf Seeds); diese Menge ist einzeln-minimal (leave-one-out: 0 von 64 Bits
  entbehrlich), aber nicht kleinstmöglich [LB 20.3, 24.4].
- **Propagationsgewinne kommen in Wortquanten.** Bitweise gierige Auswahl ist
  schlechter (73 statt 64 Bit bei r = 17, Nachrichtenbits), zufällige Auswahl
  braucht 254–256 Bit [LB 20.4].

**Reichweite der Aussage.** Instanzen sind erfüllbar konstruiert, geraten wird
mit den Werten der bekannten Lösung, ohne Rückverfolgung. g\* ist eine
Strukturgröße und untere Schranke für den Suchaufwand, keine Laufzeit. Praktisch
nutzbar ist nur r ≤ 16.

---

## 2. Strukturkarte von K1

| Bereich | Befund |
|---|---|
| Runde 0 | vollständig vorberechenbar, affin in W₀ (Satz 4) |
| Runde 1 | 15/32 Ch-, 17/32 Maj-Bits determiniert (Satz 5) |
| Runden 1–2 | alle Ausgabebits affin, 0 AND-Gatter (Satz D) |
| Runden 2–3 | Determiniertheit zerfällt: 192 → 128 → 64 Bit |
| ab Runde 3 | kein affines Ausgabebit mehr |
| ab Runde 4 | 0 determinierte Bits |
| ab Runde 5 | algebraischer Grad gesättigt (Cube-Summen, 800 Cubes — nur untere Schranke) |
| ab Runde ~10 | Lawineneffekt bei 50 % gesättigt |
| Runden 8–15 | Kₜ + Wₜ vorfaltbar (Padding konstant); Rückwärtswelle läuft ohne Raten durch |
| Runde 16 (t = 16) | erstes Expansionswort; Ende des freien Fensters (Satz J) |
| Runden 16–60 | keine nutzbare Struktur gefunden |
| Runden 61–63 | für H₇ irrelevant (Satz 8) |

[LB 2, 9.3, 9.4, 20.2]

---

## 3. Schaltungsrepräsentation und Komplexität

### 3.1 Gatterzahlen

Zwei Skripte bauen verschiedene Graphen; Zahlen sind nur **innerhalb** einer
Quelle vergleichbar [LB 9.1, 22.5].

| Quelle | Variante | AND | XOR | gesamt |
|---|---|---|---|---|
| `xaig.py` | AIG, Ripple-Carry | 198.167 | — | 198.167 |
| `xaig.py` | XAIG, OR-Übertrag | 49.265 | 49.634 | 98.899 |
| `xaig.py` | XAIG + Carry-Save-Bäume | 61.338 | 50.172 | 111.510 |
| `auftrag_1_2.py` | XAIG, OR-Übertrag | 53.448 | 53.769 | 107.217 |
| `auftrag_1_2.py` | **XAIG, AND-minimaler Übertrag** | **21.398** | 85.208 | 106.606 |

- Rund die Hälfte aller Knoten ist XOR. Die Halbierung AIG → XAIG folgt aus der
  Repräsentationswahl (XOR = 3 AND im AIG).
- Carry-Save spart Latenz, kostet Gatter.
- AND-minimale Formen: cy = ((a⊕c)∧(b⊕c))⊕c, Maj = ((a⊕b)∧(b⊕c))⊕b — je 1 AND
  [LB 9.7]. Die beiden Maj-Formen sind in Wortoperationen gleich teuer, in AND
  Faktor 3.

### 3.2 Multiplikative Komplexität und Tiefe

| Größe | Wert | Quelle |
|---|---|---|
| AND-Zahl K1, AND-minimal | **21.398** (analytisch erwartet 22.696, −5,7 % durch Faltung und Hashing) | [LB 9.7] |
| AND-Tiefe OR-Form / AND-minimal | 3.199 / **1.604** | [LB 9.7] |
| AND-Tiefe je Runde | 25,1, exakt linear ab wenigen Runden | [LB 9.9] |
| Bristol-Referenz (Block + State frei) | 22.573 AND — eigene Nachbildung **exakt gleich** | [LB 9.8] |
| Ersparnis durch festes Padding + IV | 1.175 AND (5,2 %) | [LB 9.8] |
| 4-Cut-Rewriting auf AND-minimalem Graphen | 21.393 von 21.398 Knoten auf der MC-Untergrenze; Potenzial ≤ 5 Gatter (0,02 %) | [LB 9.10] |
| Export | Bristol Fashion, 126.746 Gatter | [LB 9.9] |

Die Gewinne stammen vollständig aus Konstruktionsentscheidungen
(Repräsentation, Übertragsform), nicht aus Rewriting.

**Verwertbarkeit** [LB 9.11]: real in MPC/FHE/ZK (AND-Zahl und -Tiefe sind dort
die Kosten). Für SAT-Kodierung nur Größenersparnis ohne Wirkung auf die
Schwierigkeit (5.2). Für Preimage- oder Kollisionsangriffe auf volles SHA-256
nicht.

### 3.3 Wortoperationen

861 statt 952 Operationen für K1 (−9,6 %), 747 für K1-1 (−21,5 %), maschinell
als Optimum aller semantikerhaltenden Kürzungen. Fitness-Auswertung 15,8×
beschleunigt bei bitidentischem Ergebnis. [LB 3]

---

## 4. Konstanten, Symmetrie, Differenzen

### 4.1 Konstantenwahl — keine Hintertür

Rotationssymmetrietest mit Positivkontrolle (K = 0, IV = 0 → 100 % symmetrisch)
und 100 zufälligen Vergleichssätzen [LB 5, 5.1, 5.2]:

| Konstantensatz | z (Runden 1–8) |
|---|---|
| **FIPS: IV = √p, K = ∛p** | **+0,455** — Zufallsniveau |
| homogen √p, 8-fach mit IV überlappt | −2,724 |
| homogen √p, disjunkte Primzahlen | +1,987 |
| homogen ∛p, disjunkt | −0,864 |
| Pi | −0,279 |
| ∛p anderer Primzahlen | −0,188 |
| Fibonacci (Runden 1–4) | ≈ +9 — Test erkennt schlechte Wahl |

Der einzige auffällige Satz ist einer, den SHA-256 **nicht** verwendet; der Effekt
entsteht allein durch eine einzige Wertgleichheit K₀ = IV₀ und wirkt nur in
Runden 1–4. Die Kombination √p/∛p vermeidet ihn strukturell. **Kein Anhaltspunkt
für absichtlich geschwächte Konstanten.**

### 4.2 Restsymmetrie in K1-1

K1-1 bricht Rotationssymmetrie schwächer als K1 (bis +2,4 Prozentpunkte) — eine
Eigenschaft der Einschränkung (Nullen bleiben unter Rotation Nullen), nicht von
SHA-256. Erschöpfende Suche nach Rotationskollisionen: im Erwartungsbereich, bei
24 Bit null Treffer. [LB 6]

### 4.3 RX-Kryptanalyse

RX-Propagation durch die Addition entspricht der Theorie (r = 1: 0,376). Ein
geschenktes perfektes RX-Paar nach Runde 7 stirbt im Padding-Fenster innerhalb
von vier Runden, weil keine Rundenkonstante K = rotl(K, r) erfüllt. Das konstante
Nachrichtenfenster ist wirkungslos. [LB 12]

### 4.4 Linearisierte Nachrichtenexpansion

Als GF(2)-Code [2048, 512] bzw. unter K1-Padding [2048, 256]: Minimalgewicht
**467** in beiden (sehr wahrscheinlich exakt; 3.749 ISD-Iterationen ohne
Verbesserung, unabhängig bestätigt). Rein lineare Charakteristiken kosten damit
≥ 2⁻⁴⁶⁷ — erklärt, warum publizierte Angriffe nichtlineare Anfangsrunden nutzen.
Gilt streng nur für die Linearisierung. [LB 11]

### 4.5 K0

Konstanter Vorlauf 3 Runden (K1-1: 7), gleiche Sättigung nach 10–12 Runden.
Analytisch schlechter geeignet als K1-1; Befunde an K1-1 sind nicht automatisch
auf K0 übertragbar. [LB 10]

---

## 5. SAT/CDCL — kalibrierter Stand

Werkzeug: CaDiCaL 1.9.5 und Kissat 4.0.4 via PySAT; Kodierung `k1_cnf.py`
(Tseitin, bitgenaue Addition mit Überträgen), verifiziert durch
Schattenauswertung, Vorwärts-Propagationsvollständigkeit und Gatterzahlabgleich
gegen 3.1. [LB 20.1, 22.1, 22.5]

### 5.1 Reichweite

| Modell `block`, Zufallsziel | CaDiCaL | Kissat |
|---|---|---|
| r ≤ 17 | < 1 s | — |
| r = 18 | 109 s (Einzelinstanz); über 10 Instanzen × 3 Kodierungen 14,5–616 s | 3,6–155 s |
| **r = 19** | **Timeout > 600 s** | **Timeout > 600 s** |

Deckungsgleich mit der Literaturfront (praktische SAT-Preimages bis 17–18
Runden). Der Schwierigkeitssprung setzt dort ein, wo die Nachrichtenexpansion
greift — dieselbe Stelle wie bei g\*. Die CDCL-Reichweite (18) liegt deutlich unter
der strukturellen Reichweite von Guess-and-Determine (23). [LB 22.2, 22.3, 24.7]

**r = 19 ist mit verifizierten Kodierungen nicht gemessen** — vorhandene Werte
stammen aus fehlerhaften Kodierungen und sind zensiert.

### 5.2 Kodierungsgröße hat keinen messbaren Effekt

Drei Verdrahtungen (`aig`, `xaig_or`, `xaig_andmin`; 24.579–48.119 Variablen bei
r = 18), 10 gepaarte Instanzen, beide Solver: **kein Unterschied signifikant**
(alle p ≥ 0,109). Ein Effekt der Größenordnung Faktor 6–19 existiert nicht; ein
Effekt unter Faktor 2 wäre mit n = 10 nicht auffindbar. [LB 22.4, 25.6]

Bei r = 17 ist auch der früher berichtete Faktor ≈ 1,4 (`aig` langsamer) **nicht
belegt**: er liegt innerhalb der Darstellungsvarianz. [LB 25.3, 25.4]

### 5.3 Rauschquellen der Laufzeitmessung

| Quelle | Größe | Quelle |
|---|---|---|
| Maschinenrauschen, identische Datei | 0,7–1,8 % | [LB 22.5 V1] |
| Darstellungsvarianz (reine Umnumerierung), r = 17 | **Faktor 1,4–4,3** | [LB 25.3] |
| Instanzstreuung r = 17 (60 Instanzen, feste Darstellung) | Faktor 2–4 | [LB 22.5 V2] |
| Instanzstreuung r = 18 (10 Instanzen, feste Darstellung) | Faktor 32 | [LB 22.4] |
| Overhead im Zeitnehmer (Spawn, Import, Parsen), r = 17 | 12–22 % der gemessenen Zeit | [LB 25.2] |

Die Darstellungsvarianz bei r = 18 ist **nicht gemessen**. Ob Faktor 32 aus der
Instanz oder aus der Darstellung stammt, und ob sich die Verteilungsform zwischen
r = 17 und r = 18 tatsächlich ändert, ist offen.

### 5.4 Domänenwissen für CDCL — bewertet, nicht gemessen

| Idee | Stand | Quelle |
|---|---|---|
| Σ⁻¹ als redundante Klauseln | tragfähig: UP kann ein XOR-lineares System nicht invertieren; Klauseln sind impliziert, propagatorisch neu. Alternative: CryptoMiniSat mit XOR/Gauß-Jordan (im PySAT-Build nicht vorhanden) | [LB 23.1] |
| Modell `k1` statt `block` | tragfähig, nur mit konstruierten Zielen (zufällige Ziele sind bei 256 gegen 256 Bit zu ≈ 37 % UNSAT) | [LB 23.2] |
| wortweise Verzweigung | begründet durch 1.5 (Wortquanten); in PySAT nur über Cube-and-Conquer approximierbar | [LB 23.3] |
| GF(2)-Expansionsrelationen als Klauseln | verworfen: nicht impliziert, schneidet Lösungen weg | [LB 23.4] |
| Carry-Bounding-Klauseln | verworfen: Kodierung bereits propagationsvollständig | [LB 23.4] |
| SAT-Injection aus Cut-Klassen | verworfen: Missverständnis von Klausellernen | [LB 12.4] |

---

## 6. Ausgeschlossene Ansätze

Jeweils mit Kontrollgruppe geprüft.

| Ansatz | Ergebnis | Quelle |
|---|---|---|
| kurze Formel für die 81 gültigen K1-1-Werte (ANF, zlib, SOP, GP, Arithmetik, Registermaschine) | nichts über Zufallsniveau; minimale SOP ist faktisch eine Tabelle | [LB 4.1] |
| Filterung / Early Reject über Zwischenzustände | Durchlass exakt gleich Zufallserwartung; Filtergewinn = Informationsverlust | [LB 4.2] |
| Übertragbarkeit zwischen K1-1[p] | MCC ≈ 0 außerhalb des Heimatbereichs (konsistent mit Satz 11) | [LB 4.3] |
| GP-Trefferquote > 70 % | vollständig durch Modellkapazität erklärt (367 Bit gegen 81 nötige) | [LB 4.4] |
| relationale Bedingung K1-R | Kaskade endet nach W₁₆, < 2 % Klauselersparnis, kostet 32 Bit Lösungsraum | [LB 4.5] |
| fester Zielhash statt Target | Faktor 2¹⁷⁷ teurer als Mining | [LB 4.6] |
| Blockchain-Hashes als Datenquelle | unauffällig (0,61 σ) | [LB 4.7] |
| Linearisierung der Padding-Bedingung | Satz H: so gut wie Raten | [LB 18.4] |
| Rangtests auf gültigen Eingaben | Grad 2 bräuchte auf Mining-Niveau 2⁹⁴ Hashes allein für die Stichprobe | [LB 13.1] |
| neuronale Distinguisher, invariante Unterräume | nicht tragfähig für volles ARX bei gesättigtem Lawineneffekt | [LB 12.4] |
| neutrale Bits per Flip-Test | Test ohne Trennschärfe (sagt unter jeder Hypothese 0); Frage stattdessen über 1.5 beantwortet | [LB 21, 24.2] |
| Verkettung rundenreduzierter Preimages | nicht möglich: beide Teilangriffe brauchen freie Wahl des Treffpunkts | [LB 16] |

---

## 7. Grenzen

- **Untere Schranken für Schaltungsgröße** (Bereich 60–747 bei K1-1) sind nicht
  beweisbar; das erfordert superlineare Schranken für explizite Funktionen
  (Rekord ≈ 3,01n). Exakte SAT-Synthese reicht nur bis g ≈ 10. [LB 14]
- **Nichtexistenz eines Urbilds** (z. B. von H = 0) ist nur als Erwartungswert
  bestimmbar. [LB 14]
- **Abstand gültiger Eingaben:** obere Schranke d ≤ 28 (Kugelpackung, unter
  Gleichverteilungsannahme); eine nichttriviale untere Schranke existiert nicht.
  [LB 13.2]
- **Kein Test beweist die Abwesenheit von Struktur** — jeder bestätigt nur das
  Fehlen des gesuchten Musters.
- **Nicht erreichbar über die untersuchten Wege:** ein Angriff auf volles
  SHA-256 oder Bitcoin-Mining. Rundenreduziert ist die Literaturfront:
  Kollisionen bis 31 Runden, praktische Preimages bis 17–18,
  semi-free-start bis 38; MITM/Biclique-Preimages bis ≈ 45 Schritte nur knapp
  unter 2²⁵⁶. [LB 16, 17.3]

---

## 8. Offene Fragen

Nach unmittelbarer Messbarkeit geordnet.

| Frage | Werkzeug / nächster Schritt | Quelle |
|---|---|---|
| Darstellungsvarianz bei r = 18 | `k1_v4_permutation.py --r 18` | [LB 25.6] |
| Kodierungsvergleich mit korrektem Design | je Instanz und Variante eine zufällige Permutation | [LB 25.4] |
| CDCL bei r = 19 mit verifizierten Kodierungen | Lauf mit deutlich größerem Zeitbudget | [LB 22.4, 17.4] |
| Modell `k1` gegen `block` unter gleicher Kalibrierung | konstruierte Ziele | [LB 23.2] |
| Σ⁻¹-Klauseln / XOR-Gauß in CDCL | Messung, ggf. CryptoMiniSat | [LB 23.1] |
| wortweise Verzweigung | Cube-and-Conquer über obere Bits eines Wortes | [LB 23.3] |
| Ratemenge über Zustandswörtern < 32·(r − 16)? | `k1_gnd_revision.py` erweitern | [LB 24.8] |
| Mehrfach-Entbehrlichkeit (leave-two-out) | Propagationsmaschine | [LB 24.2] |
| Variante T mit schrittweise wiedereingesetzten Rechtsrotationen | Fensterlöser mit w+1 Ebenen gegen Kostenvorhersage aus Satz I | [LB 18.8] |
| exakter Beweis Minimalgewicht 467 | Brouwer-Zimmermann | [LB 17.2] |
| K0: Erschöpfung von 2³² Nonces, exakte ANF | ≈ 1,7 h Rechenzeit | [LB 17.1] |
| Positionsvariante K1-1 mit freien Bits in W₀ | trennt Eigenschaft von SHA-256 und der Einschränkung | [LB 17.5] |
| empirischer Minimalabstand gültiger Eingaben bei 20 Bit | prüft die Gleichverteilungsannahme | [LB 13.2] |
| Schaltungsminimierung K1-1 im Bereich 60–747 | offen; die frühere Schätzung „20–40 % durch Rewriting“ ist durch 3.2 (0,02 % auf dem K1-Graphen) nicht gedeckt | [LB 16, 9.10] |

---

## 9. Methodische Regeln

Destilliert aus den Fehlern und Revisionen des Laborbuchs [LB 15, 24.9, 25.8].
Die Nummerierung hier ist eigenständig.

**Kontrollen**

1. Jede Messung mit Kontrollgruppe (Zufallsdaten, Zufallskonstanten,
   Zufallslabels). [4.4]
2. Positivkontrolle einbauen, und sie muss den fraglichen Mechanismus
   tatsächlich durchlaufen — instrumentiert, nicht nur bestanden. [5; LB 24.3]
3. Vor der Messung prüfen, was die Gegenhypothese vorhersagt. Ein Test, der
   unter jeder Hypothese dasselbe sagt, ist kein Test; größere Stichproben heilen
   das nicht. [LB 24.2]
4. Varianten müssen beweisen, dass sie Varianten sind (Gatterzahlen gegen
   Referenz, g je Variante). [LB 22.5 V6]
5. Jede Lösung braucht eine Probe im eigenen Modell. [LB 18.4]

**Stichprobe und Statistik**

6. Identische Abtastung für alle Kandidaten; Mittelungsbereich vor der Messung
   festlegen. [LB 5.1]
7. Die Erzeugungsvorschrift der Stichprobe ist Teil des Experiments — ein
   Zähler ist keine Zufallsquelle. [LB 13.3]
8. Entartungen zwischen Parametern prüfen (gemeinsame Werte in
   Konstantensätzen). [LB 5.1]
9. Eine einzelne SAT-Laufzeit ist kein Messwert; viele Instanzen,
   Rangstatistik. [LB 22.5]
10. Zensierte Werte (Timeouts) sind Schranken, keine Gleichheit.
11. Paarung entfernt nur Störgrößen, die zwischen den Paaren variieren. Ein
    hochsignifikanter Vorzeichentest belegt Konsistenz, nicht Ursache. [LB 25.4]
12. Zu jedem Vergleichsobjekt gehört seine Invarianzgruppe: CNFs nur über
    zufällige Umnumerierung vergleichen. [LB 25.3]
13. Der Zeitnehmer gehört um das Gemessene, nicht um den Prozess — Overhead, der
    mit der Untersuchungsvariablen skaliert, ist Verzerrung, nicht Rauschen.
    [LB 25.2]
14. Ein Nullbefund und seine Begründung sind zwei Dinge; falsche Argumente für
    richtige Schlüsse fallen bei der nächsten Messung um. [LB 25.5]

**Messgrößen und Modelle**

15. Minimalität ist metrikabhängig; der Unterschied kann Faktor 3 betragen.
    [3.1]
16. Repräsentation vor Heuristik. [3.2]
17. Erst klären, in welchen Quanten das Nutzsignal auftritt; gierige Suche auf
    der falschen Granularität ist schlechter als eine feste Reihenfolge. [1.5]
18. Freiheitsgrade dort zählen, wo sie verbraucht werden. [LB 24.5]
19. Ein Knick ohne Mechanismus ist ein Messfehlerverdacht. [LB 24.8]
20. Erfüllbar konstruierte Instanzen messen Struktur, nicht Machbarkeit — das
    muss dabeistehen. [1.5]
21. Die naheliegende Ursache ist nicht die richtige; Ursachenvermutung nur mit
    Variantentest. [LB 18.6]
22. Zahlen kommen aus dem Programmlauf, nicht aus Kommentaren im Code. [LB 19.2]
23. Cube-Summen liefern nur untere Schranken für den Grad. [LB 15]
24. Sparsamkeitsdruck kleiner als das Nutzsignal halten; ephemere Mini-Batches
    statt fixem Holdout. [LB 15]

---

## Anhang A: Zentrale Messwerte

Aktuelle Werte; überholte Werte sind nur im Laborbuch verzeichnet.

| Messung | Wert | Quelle |
|---|---|---|
| Operationen K1 / K1-1 (von 952) | 861 / 747 | [LB 3] |
| ANF-Monome K1-1, alle 256 Bits | 32.343–33.093, Mittel 32.765,7 | [LB 1] |
| Nichtlinearität K1-1[0x00] (12-Bit-Restriktion) | 1924 | [LB 1] |
| Σ₀ / Σ₀⁻¹ | 0x40080400 / 0xcbd1a68d | [LB 8] |
| Σ₁ / Σ₁⁻¹ | 0x04200080 / 0x6ab84f6c | [LB 8] |
| Rang σ₀, σ₁, Σ₀, Σ₁ | 32/32 | [LB 8] |
| ARX-Rotationswahrscheinlichkeit | 0,3749 (theor. 3/8) | [LB 8.1] |
| DP der Addition, Δ = 0x80000000 | 1 exakt | [LB 8.1] |
| AND-Zahl K1, AND-minimal / OR-Form (`auftrag_1_2.py`) | 21.398 / 53.448 | [LB 9.7] |
| AND-Tiefe AND-minimal / OR-Form | 1.604 / 3.199 | [LB 9.7] |
| Bristol-Referenz vs. Nachbildung | 22.573 / 22.573 | [LB 9.8] |
| Cut-Rewriting-Potenzial | 5 von 21.398 (0,02 %) | [LB 9.10] |
| Minimalgewicht Expansionscode | 467 | [LB 11] |
| FIPS-Konstanten, Rotationstest | z = +0,455 | [LB 5.1] |
| Überlappungseffekt √p/√p | 4,71 σ | [LB 5.1] |
| deterministische Rückwärtstiefe | 64 von 64 Runden | [LB 18.2] |
| Reichweite der Linearisierung rückwärts | 1 Schritt | [LB 18.5] |
| Variante T, Urbild | 161 Knoten | [LB 18.7] |
| Abwärtsreichweite nach 1 Rechtsrotation | 0 → 18–19 | [LB 18.8] |
| freies Schedule-Fenster | 16 Runden (Satz J) | [LB 20.2] |
| **g\*(r)** | **32·(r − 16), 16 ≤ r ≤ 23** | [LB 24.5] |
| strukturelle Reichweite Guess-and-Determine | r = 23 | [LB 24.6] |
| CNF-Größe K1(18) / K1(64), Modell `k1` | 15.058 / 71.480 Variablen | [LB 20.1] |
| CDCL-Reichweite, `block`, 600 s | r = 18 lösbar, r = 19 Timeout (beide Solver) | [LB 22.2] |
| Kodierungseffekt auf CDCL, r = 18 | nicht signifikant (p ≥ 0,109) | [LB 22.4] |
| Darstellungsvarianz r = 17 | Faktor 1,4–4,3 | [LB 25.3] |
| Overhead im Zeitnehmer, r = 17 | 12–22 % | [LB 25.2] |
| Maschinenrauschen | 0,7–1,8 % | [LB 22.5] |

## Anhang B: Programme nach Thema

Vollständige Liste mit Einzelbeschreibung: Laborbuch, Anhang.

| Thema | Skripte |
|---|---|
| Referenz und Grundstruktur | `k1_test.py`, `k1_runden.py`, `k1_grad.py`, `k1_bruecke.py`, `k1_spezial.py`, `k1_kegel.py`, `k1_dag.py` |
| K1-1 und Formelsuche | `k1_1*.py`, `k1_transform.py`, `k1_anf_approx.py`, `k1_vergleich.py`, `k1_opt.py`, `k1_gp_schnell.py` |
| Konstanten, Symmetrie, RX | `konstanten*.py`, `rotation.py`, `sqrt2_check.py`, `k11_*.py`, `rot_kollision.py`, `kausal.py`, `kreuz_interferenz.py`, `rx_analyse.py` |
| Umformungen, Ring | `runde_minimal.py`, `andere_verdrahtung.py`, `andere_operationen.py`, `ring_analyse.py` |
| Schaltungen | `cut_rewriting.py`, `xaig.py`, `mult_komplex.py`, `beweise.py`, `auftrag_1_2.py`, `auftrag3.py`, `verifikation.py`, `cut_rewrite_min.py` |
| K0, Expansion, gültige Eingaben | `k0.py`, `expansion_code.py`, `expansion_max.py`, `gueltige_suche.py`, `hoehere_grade.py`, `groebner.py`, `wissensstand.py` |
| Rückwärtsrechnung | `k1_rueckwaerts.py`, `k1_rueck_linear.py`, `k1_rueck_tiefe.py`, `k1_sigma_varianten.py`, `k1_variante_T_loeser.py`, `k1_abwaertsreichweite.py` |
| Guess-and-Determine | `k1_cnf.py`, `k1_propagation.py`, `k1_gnd_kurve.py`, `k1_gnd_vollstaendig.py`, `k1_gnd_bitweise.py`, `k1_gnd_revision.py` (`k1_neutral_bits*.py` nur historisch) |
| SAT/CDCL | `k1_sat_kodierung.py`, `k1_sat_messlauf.py`, `k1_kodierung_verifikation.py`, `k1_v1_rauschen.py`, `k1_v2_instanzvarianz.py`, `k1_v4_permutation.py`, `k1_v5_overhead.py` (`k1_sat_variantenvergleich.py` nur historisch) |
| Nachprüfung | `nachpruefung_*.py` |
