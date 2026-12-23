# Terminbuch

> Gemeinsame Regeln aller Werkzeuge stehen in `.claude/rules/`, dazu die Skills `werkzeug-durchgehen` und `usability`. Das Terminbuch gehört zum Kontor, nicht zur Kette L1–L4: `werkzeugkette.md` gilt hier nur als Hintergrund. Beim Aussehen (Farben, Flächen, Schatten) geht `werkbank-stil` aus dem Kontor vor; aus `usability` gelten Aufbau, Bewegung und Lesbarkeit. Das Band `WBBeispiel` hat das Terminbuch bisher nicht.

Termine, Fristen und Wiedervorlagen als Zeitstrahl je Auftrag, mit ICS-Export.

Live: <https://maikunverricht.github.io/Terminbuch/>, eingebettet im [Kontor](https://github.com/maikunverricht/Kontor).

## Aufbau

- Eine einzige `index.html` mit CSS und JavaScript darin. Kein Build, kein Paketmanager, kein Server.
- Daten bleiben im Browser des Geräts oder in einer Datei, die der Nutzer selbst verknüpft.

## Daten

- Eigener Bestand: `wb-terminbuch-data`.
- Liest Stammdaten aus dem Auftragsbuch, Fristen und Meilensteine aus dem Auftragsstatus, offene Rechnungen aus dem Belegbuch (`wb-belegbuch-kontor-fristen`, `wb-belegbuch-privat-fristen`, nur Aussteller und Fälligkeit). Fremde Bestände nie schreiben.
- Neuer Speicherschlüssel oder neue Datenbank: in der Sicherung des Kontors eintragen (siehe `CLAUDE.md` im Kontor-Repo), sonst fehlen die Daten in „Alles sichern“.

## Aussehen

- Vor jeder Arbeit an der Oberfläche den Skill `werkbank-stil` lesen: im Kontor-Repo unter `.claude/skills/werkbank-stil/SKILL.md` ([online](https://github.com/maikunverricht/Kontor/blob/main/.claude/skills/werkbank-stil/SKILL.md)). Er ist die einzige Quelle für den gemeinsamen Stil, hier nichts davon wiederholen.
- Der CSS-Block „Werkbank-Leitstand · gemeinsamer Stil“ ist in allen Werkzeugen gleich. Eigenes gehört in den Teil „Anpassung für dieses Werkzeug“ darunter.

## Arbeitsweise

- Antworten, Oberflächentexte, Kommentare und Commits auf Deutsch.
- Vor jedem Merge Darstellung **und** Funktion im Browser testen: Rechner und iPhone-Breite, hell und dunkel. Das iPhone ist das wichtigste Handy. Wurde nur in Chromium getestet, das dazusagen, denn Safari verhält sich anders.
- `main` ist live: GitHub Pages liefert den Stand nach dem Merge aus, es dauert einige Minuten. Deshalb über Branch und Pull Request arbeiten.
- Das Repo ist öffentlich. Keine echten Kunden-, Personal- oder Lohndaten, Stundensätze, Schlüssel oder Zugänge einchecken, auch nicht als Beispiel.
- Bei größeren Wünschen zuerst die offenen Punkte klären, dann bauen.
