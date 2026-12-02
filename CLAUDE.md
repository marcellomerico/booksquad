# Booksquad – Hinweise für die Arbeit am Code

Flutter-App (iOS, Android) mit Supabase-Backend. Das Repository ist **öffentlich lesbar**
(Lizenz: nur Ansicht). Alles, was hier landet, kann jeder lesen.

## Was ins Repository gehört

- Nur Code, Tests, Migrationen, Edge Functions, Rechtstexte, Website (`site/`) und die
  Bilder für README und Stores.
- **Nicht:** Pläne, Checklisten, Reviews, Notizen, Zugangsdaten, persönliche Daten,
  Editor- oder Werkzeug-Konfiguration, die nur auf einem Rechner gilt. Private Hinweise
  stehen in `CLAUDE.local.md` (per `.gitignore` ausgeschlossen).
- Keine Geheimnisse: `.env`, Keystores, `android/key.properties`, Service-Role-Keys,
  Turnstile-Secret. Die App enthält nur den öffentlichen Anon-Key. Geheimnisse trägt der
  Inhaber selbst im jeweiligen Dashboard ein.

## Befehle

```bash
flutter pub get
flutter analyze                       # muss ohne Befund bleiben
flutter test                          # alle Tests grün
flutter run --dart-define=BOOKSQUAD_DEMO=true   # Demo-Modus ohne Backend
tool/build_prod_setup.sh              # supabase/prod_setup.sql nach neuer Migration neu erzeugen
tool/check_queries.sh                 # alle PostgREST-Abfragen gegen das Backend prüfen
python3 tool/build_site.py .          # Rechtstexte aus docs/legal/ nach site/ übertragen
```

Android-Build braucht ein JDK (`JAVA_HOME`). iOS nutzt Swift Package Manager, kein CocoaPods.

## Aufbau

```
lib/core/          Theme, Router (go_router), gemeinsame Widgets, Konfiguration
lib/features/<x>/  presentation/ (Screens, Widgets) und providers/ (Riverpod)
lib/models/        Datenklassen mit fromJson
lib/repositories/  einziger Zugriff auf Supabase und Open Library
lib/demo/          Demo-Modus (const false in normalen Builds)
supabase/          migrations/, functions/, prod_setup.sql (erzeugt), tests/rls_smoke.sql
site/              Website booksquad.de (statisch, kein Build)
tool/              Release-Build, Prüfskripte, Bild- und Video-Generatoren
```

- Screens greifen nie direkt auf Supabase zu, nur über Repositories und Provider.
- Grenzwerte in `AppLimits` (`lib/core/constants/app_config.dart`) spiegeln die
  CHECK-Constraints der Datenbank. Beide Seiten gemeinsam ändern.
- UI-Texte auf Deutsch (Start in DE/AT/CH, Englisch erst nach der Beta). Code, Kommentare
  und Commit-Messages auf Englisch.

## Sicherheit

- Zugriffsschutz liegt in der Datenbank: Row Level Security auf jeder Tabelle, Hilfsfunktionen
  im nicht öffentlichen Schema `private`, Rate-Limits per Trigger. Clientseitige Prüfungen sind
  nur Komfort.
- Jede neue Tabelle bekommt RLS und Policies in derselben Migration; `tests/rls_smoke.sql`
  ergänzen und auf dem Entwicklungsprojekt laufen lassen (läuft in einer Transaktion mit
  Rollback).
- Edge Functions prüfen JWT bzw. Herkunft (CORS nur `https://booksquad.de`) und Eingaben.
  Der Service-Role-Key existiert nur als Server-Secret.
- Bilder werden vor dem Upload neu kodiert (Metadaten wie GPS fallen weg).
- Website: Content-Security-Policy in `site/_headers` (Cloudflare Worker `booksquad`, liefert `site/` aus `main`).
  Ändert sich das Inline-Skript in `site/index.html`, den sha256-Hash dort neu berechnen.

## Daten der Nutzer

- Migrationen nur additiv: neue Tabellen, Spalten, Enum-Werte. Nie bestehende Daten still
  umbenennen, umschreiben oder löschen.
- Muss sich bestehender Inhalt ändern: betroffene Zeilen auflisten, vorher sichern, mit
  `begin; … rollback;` testen und erst nach ausdrücklicher Zustimmung ausführen.
- Produktivprojekt: jede Änderung nur nach Zustimmung. Keine Testkonten im gehosteten
  Supabase anlegen.

## Arbeitsablauf

1. Issue anlegen (ein Thema pro Issue).
2. Branch von aktuellem `main`: `<typ>/<issue-nr>-<kurzname>` (`feat`, `fix`, `chore`,
   `docs`, `test`, `perf`, `security`).
3. Commits im Stil `type: summary` (Englisch).
4. PR mit `Closes #<nr>`, CI abwarten (`analyze-and-test`, `build-android`), dann
   `gh pr merge --merge --delete-branch`.
5. Neue Logik bekommt Tests. `flutter analyze` und `flutter test` vor jedem Push.

## Code-Stil

- Kleinste vollständige Änderung. Vorhandene Helfer, Widgets und Muster nutzen, bevor etwas
  Neues entsteht. Keine Abstraktionen auf Vorrat, keine neuen Abhängigkeiten für ein paar
  Zeilen.
- Kommentare erklären das Warum, nicht das Was.
- Toter Code wird gelöscht, nicht auskommentiert.
