# Splat

## Doku

- Vor Änderungen am Code die passenden Abschnitte in `docs/development.md` lesen: Aufbau, Datenfluss, „Rules in the controller“, neue Befehle, Übersetzungen, Testbefehle.
- `docs/glossary.md` erklärt die Begriffe im Code, `docs/partial-parse.md` die Regeln für `incremental.rs` und für comrak-Updates.

## Release

- „Release“ heisst immer alle drei Wege: GitHub, Mac App Store und Homebrew. Die „Release checklist“ in `docs/development.md` vollständig abarbeiten, ohne für den App Store eigens zu fragen; `make appstore-submit` gehört dazu.
- Sven gibt vorher zwei Texte frei, jeweils Deutsch und Englisch: `RELEASE_NOTES.md` und „Neue Funktionen“ für `assets/app-store/whats-new.json`. Erst danach übersetzen und bauen.
- `make appstore-publish` erst auf Svens ausdrückliches Wort nach Apples Freigabe, da es sich nicht zurücknehmen lässt. Rechtliche Erklärungen und Verträge bestätigt nur er.
- Der API-Schlüssel steht in Variablen aus `~/.zshrc`; nicht interaktive Shells brauchen `zsh -ic 'make appstore-submit'`.

## Code-Navigation

- Für Rust-Code die Code-Werkzeuge von Dangos MCP-Server (`mcp__dango__*`) nutzen, wo es um die Bedeutung eines Symbols geht: Definition (`definition`), alle Verwendungen (`references`), Implementierungen eines Traits (`implementations`), Aufrufer und Aufgerufene (`callers`), Typ eines Ausdrucks (`hover`). Insbesondere vor dem Umbenennen, Entfernen oder Ändern einer Signatur `references` verwenden und mit `rg` ergänzen.
- Dangos Language Server sieht keinen Code hinter `#[cfg(feature = "selftest")]`, also nichts in `src/editor/selftest/`. Verwendungen dort findet nur `rg -w <name> src crates`.
- `rg` bleibt richtig für Freitext, Kommentare, Übersetzungstabellen, Nicht-Rust-Dateien und einfache Treffer, `ast-grep` für Strukturmuster.
- Sind die Werkzeuge nur mit Namen gelistet, zuerst per ToolSearch laden (`select:mcp__dango__references`). Fehlen sie, mit `rg` und `ast-grep` arbeiten. Melden sie einen Fehler oder unerwartet nichts (etwa während der Server noch indiziert), später wiederholen oder mit `rg` gegenprüfen, statt daraus „keine Verwendungen“ zu schliessen.
- Ihre Ergebnisse ersetzen weder `make check` noch die Tests.
