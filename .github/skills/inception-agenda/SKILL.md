---
name: inception-agenda
description: >
  Erzeugt die Agenda fuer den Inception-Workshop (Vormittag, Features zu Stories, Akzeptanzkriterien,
  T-Shirt-Schaetzung, Sortierung) mit Teams, Zeitplan und Deep Dive pro Feature. Use when asked for
  "Inception", "Inception-Agenda", "Inception vorbereiten", optional mit Parametern t (Zeit in min)
  und n (Teamanzahl), z. B. "Inception-Agenda t=180 n=3".
---

# inception-agenda

Nur lesen: nichts in Jira oder Confluence schreiben. Ausgabe direkt im Chat, auf Deutsch, **sofort ohne Rueckfragen**.

## Ablauf
Immer in dieser Reihenfolge ausgeben:
1. Titel "Inception Workshop" mit einem Satz Ziel
2. Team-Tabelle
3. Zeitplan (Tabelle mit Spalte Min)
4. Deep Dive Feature (Tabelle mit Spalte Min)

**Ohne Input:** das Standardergebnis unten (t = 150, n = 2) unveraendert ausgeben.

**Mit Aenderung (t und/oder n genannt):** alles nach den Verhaeltnissen im Abschnitt "Anpassung" neu berechnen, nicht raten:
- Nicht genannte Variable behaelt den Standardwert (t = 150, n = 2).
- Features moeglichst gleichmaessig auf n Teams verteilen (Reihenfolge wie in der Team-Tabelle), Teams Team A, B, C ... nennen.
- Je Team ein Timekeeper (bisherige zuerst, sonst ein Feature-Owner), Atanas und Happy auf die Teams verteilen.
- Zeitplan je Team getrennt, Pause fuer alle Teams gleichzeitig, Puffer am Ende, Uhrzeiten ab 9:30 fortlaufend.
- Minuten muessen je Team exakt t ergeben.
- Auf Auffaelligkeiten hinweisen (t > 180, mehr Teams als Features, Slots unter 15 min).

## Anpassung (Verhaeltnisse)
Variablen: **t** = Gesamtzeit in min (max. 180), **n** = Teamanzahl, **F** = Anzahl Features (aktuell 9, davon 1 kurzes).
- Pause = t / 15 (ca. 7 %), Mindestpuffer = 4 min. Bei t = 150: Pause 10 min.
- Regulaere Features pro Team: k = ceil((F - 1) / n), das kurze Feature (ASDM-99) zaehlt mit Gewicht 16/30 (ca. 0,53).
- Slot pro regulaerem Feature = (t - Pause - 4) / (k + 0,53), gerundet. Der Slot gilt fuer alle Teams, uebrige Zeit wird Puffer.
- Kurzes Feature = ca. 53 % des Slots (16 min bei Slot 30).
- Aufteilung im Slot: Stories 32 %, Akzeptanzkriterien 32 %, Schaetzen 21 %, Sortieren 15 %.
- Pause liegt fuer alle Teams gleichzeitig nach der Haelfte der regulaeren Slots (bei Standard nach 2 Features).
- Kontrolle bei Standard: k = 4, Slot 30 min (10 / 10 / 6 / 4), kurzes Feature 16 min (5 / 5 / 3 / 3), Team A Puffer 20 min, Team B Puffer 4 min.

## Standardergebnis (t = 150, n = 2)

**Ziel:** Features in Stories herunterbrechen, mit Akzeptanzkriterien und T-Shirt-Schätzung versehen und sortieren, sodass am Nachmittag die vordersten Stories verfeinert werden können.

### Teams
| | Team A | Team B |
|---|---|---|
| Features | ASDM-85 Operations (Julian, Timekeeper) | ASDM-96 E3III & G3II (Dominik) |
| | ASDM-97 SDE Findings (Yang) | ASDM-98 Hackathon (Luis) |
| | ASDM-21 Multi-Region (Max Strantz) | ASDM-99 Technical Improvements (Luis, kurz: 16 min) |
| | ASDM-91 DocumentDB (Bene) | ASDM-95 PASS (Micha, Timekeeper) |
| | Atanas | ASDM-93 Security Findings (Philipp) |
| | | Happy |

Nicht dabei: ASDM-92 Agent Capability (Vlad, Vladimir), Adrian, Sebastian (krank).

### Zeitplan Team A (9:30–12:00)
| Zeit | Inhalt | Min |
|---|---|---|
| 9:30–10:00 | ASDM-85 Operations | 30 |
| 10:00–10:30 | ASDM-97 SDE Findings | 30 |
| 10:30–10:40 | Pause | 10 |
| 10:40–11:10 | ASDM-21 Multi-Region | 30 |
| 11:10–11:40 | ASDM-91 DocumentDB | 30 |
| 11:40–12:00 | Puffer | 20 |
| **Summe** | | **150** |

### Zeitplan Team B (9:30–12:00)
| Zeit | Inhalt | Min |
|---|---|---|
| 9:30–10:00 | ASDM-96 E3III & G3II | 30 |
| 10:00–10:30 | ASDM-98 Hackathon | 30 |
| 10:30–10:40 | Pause | 10 |
| 10:40–10:56 | ASDM-99 Technical Improvements | 16 |
| 10:56–11:26 | ASDM-95 PASS | 30 |
| 11:26–11:56 | ASDM-93 Security Findings | 30 |
| 11:56–12:00 | Puffer | 4 |
| **Summe** | | **150** |

Nachmittag: Refinement der Stories, die ganz vorne liegen (kein Abschluss).

### Deep Dive Feature (30 min, ASDM-99: 16 min)
| # | Schritt | Min (30) | Min (16) |
|---|---|---|---|
| 1 | Stories herunterbrechen | 10 | 5 |
| 2 | Pro Story mind. 1 Akzeptanzkriterium | 10 | 5 |
| 3 | Kleinste und größte Story in T-Shirt-Größe schätzen, übrige Stories ebenfalls nach T-Shirt-Größe | 6 | 3 |
| 4 | Stories sortieren | 4 | 3 |

Fokus: Akzeptanzkriterien. Das Miro-Template wird nicht aktiv befüllt. Alles auf Deutsch.
