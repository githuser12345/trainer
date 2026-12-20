# Projekt Ironman – Trainer

Wochenübersicht für den 14-wöchigen Hybridplan (Laufen + Powerlifting) bis zum Halbmarathon am 27. März 2027.

## Funktionen

- Liste und Kalenderansicht pro Woche (Start: Montag, 21. Dezember 2026)
- Übungen und ganze Tage abhaken
- Gewicht pro Kraftübung selbst eintragen, Laufkilometer sind fix vorgegeben
- Balken mit geplanten und abgehakten Kilometern aller 14 Wochen
- Tempo-Zonen, Trainingsregeln und Hook-Grip-Regeln

## Aufbau

Alles steckt in einer Datei: `index.html` (HTML, CSS und JavaScript, keine Abhängigkeiten außer Google Fonts).

- Der Plan wird im Script aus `RUN` (Laufkilometer pro Woche) und `L` (Sätze und Wiederholungen der Hauptübungen) erzeugt.
- Gespeichert wird als Claude-Artifact in dessen Datenbank (`log/w<Woche>`, ein Dokument pro Woche mit `done` und `vals`).
- Lokal im Browser geöffnet, ohne diese Datenbank, landen die Einträge im `localStorage`.

## Lokal starten

`index.html` im Browser öffnen.

## Geplant

- Anbindung an Garmin bzw. Strava für echte Laufdaten
