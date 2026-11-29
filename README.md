# Playlist Studio (Handy-App)

Web-App zum Prüfen und Freigeben der wöchentlichen Playlist-Vorschläge. Enthält keine Schlüssel,
darf deshalb in einem öffentlichen Repo liegen. Kostenlos über GitHub Pages.

## Einrichtung

Läuft unter **https://consciousaudio.github.io/playlist-app/** (Repo `ConsciousAudio/playlist-app`, öffentlich, GitHub Pages über Actions).
Jede Änderung an `main` wird automatisch veröffentlicht, die PNG-Icons erzeugt der Workflow aus den SVGs.

Am Handy einmalig:
1. App öffnen, auf *Zugangsschlüssel erstellen* tippen (öffnet GitHub mit vorausgefüllten Rechten).
2. Repository access: *Only select repositories* → `playlist-bot`. Permissions: **Issues** = Read and write, **Contents** = Read-only.
3. *Generate token*, kopieren, in der App einfügen, *Verbinden*.
4. Zum Homescreen: iPhone Safari → Teilen → *Zum Home-Bildschirm*. Android Chrome → ⋮ → *App installieren*.

## Funktionen

- **Freigaben:** pro Playlist die offenen Vorschläge mit Cover und 30-Sekunden-Hörprobe.
  Rechts wischen = rein, links = raus (oder ✓/✕). *Freigeben* hakt im GitHub-Issue ab und schreibt `/freigeben`.
  Die App wartet, bis der Bot fertig ist, und zeigt das Ergebnis.
- **Playlists:** Füllstand, beobachtete Künstler, abgelehnte Songs, Player.
- **Verlauf:** freigegebene und verfallene Wochen.

## Sicherheit

- Der Schlüssel liegt nur im Speicher des Handys und geht nur an api.github.com.
- Er kann nur das Bot-Repo lesen und Issues schreiben, keine Secrets, keinen Code ändern.
- Handy verloren: github.com/settings/personal-access-tokens → Schlüssel löschen.
- Schlüssel läuft nach 1 Jahr ab, dann in der App unter *Einstellungen* einen neuen einfügen.
