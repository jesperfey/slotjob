# CLAUDE.md

**Slotjob** ist ein Team-Projekt für HackWG (HPI d-school, Wirtschaftliche Grundlagen, WS 2026/27). Ergebnis: ein 10-Minuten-Pitch mit 5 Folien und ein vibe-gecodeter Klick-Prototyp. Fünf Leute arbeiten parallel, jede:r mit eigenem Claude Code.

## Zuerst lesen

1. `docs/vorgaben.md`: was wann abgegeben wird
2. `docs/ideen-dashboard.md`: die Idee
3. `docs/fragen-und-entscheidungen.md`: was entschieden ist und was nicht
4. `docs/prototyp-anforderungen.md`: Scope des Prototyps

Hintergrund bei Bedarf: `docs/recherche.md`, `docs/interview-insights.md`.

## Regeln

- **Entscheidungen gelten, offene Fragen nicht selbst entscheiden.** Hängt eine Aufgabe an einer offenen Frage (F1, F2, …), frag nach oder triff eine Annahme und markiere sie sichtbar (`// ANNAHME F2: …` im Code, Hinweis im PR).
- **Entscheidungslog pflegen.** Sagt jemand „wir haben entschieden …“, trag es in `docs/fragen-und-entscheidungen.md` ein (Datum, Entscheidung, Begründung), setz die Frage auf erledigt und pass `docs/prototyp-anforderungen.md` an.
- **Öffentliches Repo.** Keine Interview-Rohdaten, Namen, Kontaktdaten, Secrets oder Kursunterlagen (PDFs) committen.
- **Sprache.** Doku und UI-Texte auf Deutsch, Code-Bezeichner auf Englisch.
- **Deadline vor Perfektion.** Der Prototyp ist ein Demo-Klickpfad für den Pitch, kein Produkt: kein Backend, kein echtes Login, Mock-Daten.
- Zahlen für Mock-Daten und Texte (Stand 2026): Mindestlohn 13,90 €/h, Minijob-Grenze 603 €/Monat. Quelle: `docs/recherche.md`.

## Prototyp-Stack (Default, solange das Team nichts anderes entscheidet)

- Vite + React + TypeScript + Tailwind CSS, Code in `prototype/`
- Mobile-first (390 px Breite), Demo im Browser
- Datenmodell in `prototype/src/types.ts`, Mock-Daten in `prototype/src/data/`
- Ein Screen = eine Datei unter `prototype/src/screens/`, damit parallel gearbeitet werden kann
- Deploy über GitHub Pages, sobald der erste Screen steht

## Zusammenarbeit

- Vor dem Start `git pull`. Pro Aufgabe ein Branch (`<name>/<thema>`), kleine Commits, PR nach `main`, zügig mergen.
- Gemeinsame Dateien (`types.ts`, Mock-Daten, Routing, Layout) nur in kleinen, separaten Commits ändern und im PR erwähnen.
- Keine Screens anderer umbauen ohne Absprache.
