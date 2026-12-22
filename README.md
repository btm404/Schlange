# Schlange

Der Zeitvertreib vom alten Knochen: Punkte sammeln, immer länger werden und nicht in den eigenen Schwanz beißen – bis das Display voll ist. Ein einzelnes HTML-Dokument, ohne Server, ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/Schlange/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Spiel** | Schwarze Schlange im einfarbigen Display eines selbst gezeichneten Tastenhandys, 20 × 14 Felder |
| **Etappen** | 10, 25, 50, 75, 100, 150 und 200 Punkte, danach das Finale: Bei 277 Punkten ist das Display voll |
| **Tempo** | Neun Stufen; das Tempo bleibt gleich, bis es umgestellt wird |
| **Rand** | Offen (auf der anderen Seite wieder herein) oder zu |
| **Chef kommt!** | Der rote Knopf zeigt sofort eine Tabelle; das Spiel steht still. „Zurück“ oder Esc führt zurück. |

---

## Bedienung

Übers Display wischen oder die Handytasten 2, 4, 6 und 8 drücken; 5 hält an, 0 beginnt neu (bei laufender Partie mit Rückfrage). An der Tastatur gehen auch Pfeiltasten, W A S D, Leertaste oder P für die Pause und Enter für die nächste Runde. Beim Wechsel in einen anderen Tab hält das Spiel von selbst an.
Das Spiel läuft ausschließlich im Browser; es wird nichts gespeichert und nichts übertragen.

---

## Annahmen & Grenzen

- Regeln: Jeder Punkt verlängert die Schlange um ein Feld. Beißt sie sich selbst oder stößt sie bei geschlossenem Rand an, ist die Partie vorbei. Das Feld, das die Schwanzspitze gerade räumt, darf betreten werden. Eine Kehrtwende auf der Stelle ist nicht möglich; bis zu zwei Wendungen werden vorgemerkt.
- Schrittdauer in Millisekunden: 440 − 40 × Tempo, also 400 bei Tempo 1 und 80 bei Tempo 9.
- Volles Display: 20 × 14 = 280 Felder minus Startlänge 3 = 277 Punkte.
- Zufallsquelle für die Punkte: `crypto.getRandomValues` mit Verwerfungsverfahren, gleichverteilt auf alle freien Felder.
- Bewusst ohne Bestwerte und ohne Töne. Der Spielstand gilt nur, solange die Seite offen ist.
- Das Handy ist selbst gezeichnet und keinem bestimmten Gerät nachgebildet.
- Ohne Sicht auf das Display ist das Spiel nicht spielbar; die Statuszeile wird vorgelesen.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Grafiken als Inline-SVG; vollständig offline lauffähig.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar); nachts leuchtet das Display.
- `index.html` ist minifiziert.

---

## Schriften

Silkscreen – © 2001 The Silkscreen Project Authors, SIL Open Font License 1.1.
Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Privates, nicht kommerzielles Angebot. Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
