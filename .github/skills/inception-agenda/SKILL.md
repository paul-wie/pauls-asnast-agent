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
- Zeitplan: Pause nach der Haelfte der Feature-Slots, Puffer am Ende, Uhrzeiten ab 9:30 fortlaufend.
- Minuten muessen exakt t ergeben (Rundungsrest auf das letzte Feature bzw. den Puffer).
- Auf Auffaelligkeiten hinweisen (t > 180, mehr Teams als Features, Slots unter 15 min).

## Anpassung (Verhaeltnisse)
Variablen: **t** = Gesamtzeit in min (max. 180), **n** = Teamanzahl, **F** = Anzahl Features (aktuell 8).
- Pause = t / 15 (ca. 7 %), Puffer = t / 30 (ca. 3 %). Bei t = 150: 10 und 5 min.
- Features pro Team: k = ceil(F / n)
- Slot pro Feature = (t - Pause - Puffer) / k = 0,9 * t / k
- Aufteilung im Slot: Stories 32 %, Akzeptanzkriterien 32 %, Schaetzen 21 %, Sortieren 15 %.
- Kontrolle bei Standard: k = 4, Slot 33,75 -> 34 / 34 / 34 / 33 min, je Feature 11 / 11 / 7 / 5.

## Standardergebnis (t = 150, n = 2)

**Ziel:** Features in Stories herunterbrechen, mit Akzeptanzkriterien und T-Shirt-Schätzung versehen und sortieren, sodass am Nachmittag die vordersten Stories verfeinert werden können.

### Teams
| | Team A | Team B |
|---|---|---|
| Features | ASDM-85 Operations (Julian, Timekeeper) | ASDM-96 E3III & G3II (Dominik) |
| | ASDM-97 SDE Findings (Yang) | ASDM-98 Hackathon (Luis) |
| | ASDM-21 Multi-Region (Max Strantz) | ASDM-95 PASS (Micha, Timekeeper) |
| | ASDM-91 DocumentDB (Bene) | ASDM-93 Security Findings (Philipp) |
| | Atanas | Happy |

Independent "Techn Improvement" (Luis) zählt nicht als Feature.
Nicht dabei: ASDM-92 Agent Capability (Vlad, Vladimir), Adrian, Sebastian (krank).

### Zeitplan (9:30–12:00)
| Zeit | Inhalt | Min |
|---|---|---|
| 9:30–10:04 | Feature 1 | 34 |
| 10:04–10:38 | Feature 2 | 34 |
| 10:38–10:48 | Pause | 10 |
| 10:48–11:22 | Feature 3 | 34 |
| 11:22–11:55 | Feature 4 | 33 |
| 11:55–12:00 | Puffer | 5 |
| **Summe** | | **150** |

Nachmittag: Refinement der Stories, die ganz vorne liegen (kein Abschluss).

### Deep Dive Feature (34 min)
| # | Schritt | Min |
|---|---|---|
| 1 | Stories herunterbrechen | 11 |
| 2 | Pro Story mind. 1 Akzeptanzkriterium | 11 |
| 3 | Kleinste und größte Story in T-Shirt-Größe schätzen, übrige Stories ebenfalls nach T-Shirt-Größe | 7 |
| 4 | Stories sortieren | 5 |

Fokus: Akzeptanzkriterien. Das Miro-Template wird nicht aktiv befüllt. Alles auf Deutsch.
