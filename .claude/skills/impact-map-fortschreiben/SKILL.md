---
name: impact-map-fortschreiben
description: "Schreibt docs/impact-map.md aus einem Protokoll fort. Teil A: belegte Einträge mit Quelle. Teil B: neue Ideen, klar als ungeprüft markiert. Zeigt erst einen nummerierten Vorschlag und schreibt erst nach Okay. Nutzen, wenn ein neues Protokoll (Vertriebsrunde, Interview, Workshop) in die Impact Map soll."
argument-hint: "<pfad-zum-protokoll>"
version: 1.0.0
last-modified: 2026-11-26
allowed-tools:
  - Read
  - Edit
  - AskUserQuestion
---

# Impact Map fortschreiben

> **Claude Code + Copilot CLI:** Dieser Skill läuft in beiden. „Frag den Nutzer" =
> `AskUserQuestion` (Claude Code) / `ask_user` (Copilot CLI). `$ARGUMENTS` = der
> Text nach dem Skill-Namen.

Auftrag: Ein Protokoll in `docs/impact-map.md` übernehmen. Belegtes und Ideen streng trennen.

## Schreibstil

Kurze Sätze. Einfache Wörter. Kein Passiv. Deutsch.

## Parameter

`$ARGUMENTS` = Pfad zum Protokoll. Fehlt der Pfad oder gibt es die Datei nicht: Nutzer fragen. Nicht raten.

## Schritt 1: Lesen

1. `docs/impact-map.md` lesen. Vor allem den Abschnitt „Kennzeichnung". Er gilt für jeden Eintrag.
2. Danach das Protokoll lesen.

## Schritt 2: Teil A — belegt

Trag ein, was im Protokoll steht:

- **Wer:** neue Beteiligte.
- **Wie:** Verhaltensänderungen.
- **Was:** Wünsche.

Regeln:

- Jeder Eintrag bekommt `[Quelle: <Protokoll>, <Stelle>]`.
- Offene Fragen aus dem Protokoll kommen unter „Offene Fragen". Nie als Tatsache in die Map.
- Namen und Zahlen nur so, wie sie im Protokoll stehen. Nichts runden, nichts ergänzen.
- Steht etwas schon in der Map: nicht doppelt eintragen.

## Schritt 3: Teil B — Ideen

Schlag neue Was-Einträge vor, die niemand gesagt hat.

- Mindestens eine Idee je Beteiligtem (alte und neue Wer-Einträge).
- Mindestens eine ungewöhnliche Idee.
- Jede Idee bekommt `[Idee, ungeprüft]`. Darunter immer drei Zeilen:
  - **Wirkung:** auf welches Wie zahlt sie ein.
  - **Annahme:** was müsste stimmen.
  - **Prüfen:** wie man es in der Discovery herausfindet.

## Schritt 4: Vorschlag zeigen und warten

Zeig den Vorschlag, **bevor** du schreibst:

- Teil A nummeriert: A1, A2 …
- Teil B nummeriert: B1, B2 …
- Je Eintrag: Ziel-Stelle in der Map (welcher Wer, welches Wie).

Dann warten. Frag den Nutzer nach dem Okay. Er kann einzelne Nummern streichen oder ändern. Ohne Okay nichts schreiben.

## Schritt 5: Schreiben

Nur die freigegebenen Einträge in `docs/impact-map.md` einfügen. Aufbau der Map beibehalten.

## Verbote

- Nichts löschen, was schon in der Map steht.
- Aus einer Idee nie einen belegten Eintrag machen. Das macht nur ein Mensch nach Prüfung.
- Nur `docs/impact-map.md` ändern. Keine andere Datei.
- Keinen Commit, keinen Push, keinen PR.
