# Prototyp-Anforderungen

**Ziel:** klickbarer Demo-Pfad für Folie 3 (Idee/Prototyp), ca. 2 Minuten im Pitch. Fertig bis **Fr 27.11., 16 Uhr**.

Legende: ✅ steht (Dashboard) · ❓ hängt an einer offenen Frage aus `fragen-und-entscheidungen.md` · 💡 Vorschlag, noch nicht im Team bestätigt

## Demo-Flow 💡 (❓ F3)

Studi-Sicht, mobil:

1. **Onboarding:** Studiengang, feste Uni-Zeiten und Prüfungszeitraum eintragen
2. **Slot-Feed:** passende Slots als Karten (Datum, Uhrzeit, Ort, Entfernung, Stundenlohn, Rolle, Bewerberzahl), Filter „ohne Erfahrung“; Slots, die mit Uni-Zeiten oder Prüfungen kollidieren, werden ausgeblendet oder markiert
3. **Slot-Detail → Bewerben**
4. **Meine Schichten:** Status beworben / zugesagt / abgelehnt
5. **Nach der Schicht:** Bewertung abgeben

Optional, wenn Zeit bleibt: Kurs absolvieren → Rolle freischalten · Verdienst-Tracker · Arbeitgeber-Screen „Slot anlegen“.

## Features

| Feature | Quelle | Prio 💡 | Status |
|---|---|---|---|
| Slots mit Datum und Uhrzeit | Dashboard | Must | ✅ |
| Bewerben auf einzelne Slots | Dashboard | Must | ✅ |
| Verfügbarkeit angeben → passende Schichten sehen | Dashboard | Must | ✅ |
| Filter „ohne Erfahrung“ | Dashboard | Must | ✅ |
| Bewerberzahl pro Slot | Dashboard | Should | ❓ F12 |
| Kurs → Rolle (z. B. Kellner:in); Arbeitgeber kann Kurs voraussetzen | Dashboard | Should | ❓ F8 |
| Gegenseitige Bewertung | Dashboard | Should | ❓ F2 |
| Filter nach Studiengang | Dashboard | Could | ❓ F4 |
| BAföG-Hilfe / Verdienst-Tracker | Dashboard | Could | ❓ F4 |
| Arbeitszeugnis hochladen | Dashboard | Could | ❓ F4 |
| Absage- und Ausfallregeln sichtbar | Interview | – | ❓ F1, F2 |
| Auszahlungszeitpunkt sichtbar | Interview | – | ❓ F14 |
| Verifizierte Arbeitgeber (Schutz vor Scam) | Recherche | – | 💡 |

## Datenmodell (Startpunkt)

```ts
type Slot = {
  id: string;
  employer: string;          // z. B. Café in Babelsberg
  role: string;              // z. B. "Service", "Küche", "Einlass"
  date: string;              // ISO-Datum
  start: string;             // "17:00"
  end: string;               // "22:00"
  location: string;
  distanceKm: number;
  hourlyWage: number;        // ≥ 13.90 (Mindestlohn 2026)
  experienceRequired: boolean;
  requiredCourse?: string;   // ❓ F8
  applicants: number;        // ❓ F12
  openSpots: number;
};
```

Mock-Daten: realistische Arbeitgeber-Typen in Potsdam (Café, Mensa, Event, Messe, Inventur), Lohn ab 13,90 €/h, Minijob-Grenze 603 €/Monat.

## Nicht im Scope

Kein Backend, kein echtes Login, keine echten Zahlungen, keine Rechtsberatung, keine echten Arbeitgeber-Namen ohne Zustimmung.
