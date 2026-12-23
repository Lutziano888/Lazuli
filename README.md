# Lazuli

Ein Browser für Windows, in Rust. Fenster, Leiste, Tabs, Menü und Design liegen hier; Seiten laden, anordnen und malen
macht die eigene Engine [Nexus](https://github.com/Lutziano888/Nexus-rs).

Lazuli ist in Arbeit und noch kein fertiger Browser.

## Bauen und starten

```powershell
cargo build --release --features v8
$env:NEXUS_ENGINE = 'v8'; $env:NEXUS_PLAYER = '1'; .\target\release\nexus.exe
```

Das Programm heißt noch `nexus.exe`, und die Daten liegen unter `%APPDATA%\Nexus`.

## Neuere Engine holen

```powershell
cargo update -p nexus-engine
```

Zum Entwickeln an beidem zugleich kann `Cargo.toml` auf einen lokalen Ordner von Nexus zeigen (`path` statt `git`).

## Neues Design

Drei Punkte → „Neues Design ausprobieren (Beta)“. Zurück geht es an derselben Stelle.
