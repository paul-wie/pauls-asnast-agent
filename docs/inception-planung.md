# Inception Workshop: Agenda Vormittag (9:30–12:00)

## Anweisung für den Agent
Wenn der Nutzer die Inception-Agenda verlangt ("Inception", "Agenda", "Inception vorbereiten"), erzeuge sie **sofort ohne Rückfragen** aus dieser Datei, auf Deutsch, in dieser Reihenfolge:
1. Titel "Inception Workshop" mit einem Satz Ziel
2. Team-Tabelle
3. Zeitplan (Tabelle mit Spalte Min)
4. Deep Dive Feature (Tabelle mit Spalte Min)

Gib sie direkt im Chat aus. Nur lesen, nichts in Jira oder Confluence schreiben.

**Ohne Input (keine Parameter):** Gib das aktuelle Ergebnis aus dieser Datei unverändert aus (t = 150, n = 2).

**Mit Änderung (t und/oder n genannt):** Berechne alles neu nach den Verhältnissen im Abschnitt "Anpassung", nicht durch Raten:
- Nicht genannte Variable behält ihren Standardwert (t = 150, n = 2).
- Verteile die Features möglichst gleichmäßig auf n Teams (Reihenfolge wie in der Team-Tabelle), nenne Teams Team A, B, C ...
- Je Team ein Timekeeper (bisherige zuerst, sonst einer der Feature-Owner) und die Personen ohne Feature (Atanas, Happy) auf die Teams verteilen.
- Zeitplan: Pause nach der Hälfte der Feature-Slots, Puffer am Ende, Uhrzeiten ab 9:30 fortlaufend.
- Minuten müssen exakt t ergeben (Rundungsrest auf das letzte Feature bzw. den Puffer).
- Weise auf Auffälligkeiten hin (z. B. t > 180, mehr Teams als Features, sehr kurze Slots unter 15 min).

**Ziel:** Features in Stories herunterbrechen, mit Akzeptanzkriterien und T-Shirt-Schätzung versehen und sortieren, sodass am Nachmittag die vordersten Stories verfeinert werden können.

## Teams
| | Team A | Team B |
|---|---|---|
| Features | ASDM-85 Operations (Julian, Timekeeper) | ASDM-96 E3III & G3II (Dominik) |
| | ASDM-97 SDE Findings (Yang) | ASDM-98 Hackathon (Luis) |
| | ASDM-21 Multi-Region (Max Strantz) | ASDM-95 PASS (Micha, Timekeeper) |
| | ASDM-91 DocumentDB (Bene) | ASDM-93 Security Findings (Philipp) |
| | Atanas | Happy |

Independent "Techn Improvement" (Luis) zählt nicht als Feature.
Nicht dabei: ASDM-92 Agent Capability (Vlad, Vladimir), Adrian, Sebastian (krank).

## Zeitplan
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

## Deep Dive Feature (34 min)
| # | Schritt | Min |
|---|---|---|
| 1 | Stories herunterbrechen | 11 |
| 2 | Pro Story mind. 1 Akzeptanzkriterium | 11 |
| 3 | Kleinste und größte Story in T-Shirt-Größe schätzen, übrige Stories ebenfalls nach T-Shirt-Größe | 7 |
| 4 | Stories sortieren | 5 |

Fokus: Akzeptanzkriterien. Das Miro-Template wird nicht aktiv befüllt. Alles auf Deutsch.

## Agenda-Format (immer zu Start erstellen)
1. Inception Workshop mit einem Satz Ziel
2. Team-Tabelle
3. Zeitplan
4. Deep Dive in die Features

## Anpassung (Verhältnisse)
Variablen: **t** = Gesamtzeit in min (max. 180), **n** = Teamanzahl, **F** = Anzahl Features (aktuell 8).
- Pause = t / 15 (ca. 7 %), Puffer = t / 30 (ca. 3 %). Bei t = 150 sind das 10 und 5 min.
- Features pro Team: k = ⌈F / n⌉
- Slot pro Feature = (t − Pause − Puffer) / k = 0,9 · t / k
- Aufteilung im Slot: Stories 32 %, Akzeptanzkriterien 32 %, Schätzen 21 %, Sortieren 15 %.
- Kontrolle bei Standard (t = 150, n = 2): k = 4, Slot 33,75 → 34 / 34 / 34 / 33 min, je Feature 11 / 11 / 7 / 5.
