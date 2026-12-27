# Lesetraining-App

## Automatische Versionsprüfung

Die App verfügt über eine automatische Versionsprüfung,
damit die Nutzer möglichst immer die aktuellste Version
angezeigt bekommen.

### Benötigte Dateien

- `index.html` – eigentliche App
- `version.json` – aktuelle Versionsnummer

Beide Dateien müssen im selben Verzeichnis liegen.

### Funktionsweise

- Versionsprüfung bei jedem Öffnen der App.
- Automatische Versionsprüfung alle 60 Sekunden.
- Zusätzliche Prüfung bei der Rückkehr zur App.
- Automatisches Neuladen bei einer neuen Version.
- Umgehung des Browser-Caches beim Aktualisieren.
- Anzeige der Versionsnummer unten rechts.
- Schutz vor endlosen Neuladeschleifen.
- Weiterhin nutzbar bei fehlender Internetverbindung.

## Vorgehen bei einem Update

Bei jeder Änderung der App müssen die Versionsnummern
in beiden Dateien erhöht werden.

### Schritt 1: index.html anpassen

Folgende Zeile suchen:

    const APP_VERSION = "1.0.0";

Versionsnummer erhöhen, beispielsweise:

    const APP_VERSION = "1.0.1";

### Schritt 2: version.json anpassen

Die gleiche Versionsnummer eintragen:

    {
      "version": "1.0.1"
    }

Wichtig: Die Versionsnummern in beiden Dateien
müssen übereinstimmen.

### Schritt 3: Auf GitHub veröffentlichen

1. Beide Dateien speichern.
2. GitHub Desktop öffnen.
3. Commit erstellen.
4. Push origin ausführen.
5. Veröffentlichung durch GitHub Pages abwarten.

Die App erkennt anschliessend die neue Version
und lädt diese automatisch.

## Lernfortschritt

Bestehende lokal gespeicherte Daten bleiben erhalten,
sofern die Speicherschlüssel im localStorage
nicht verändert werden.

## Wichtige Hinweise

- GitHub Pages benötigt nach einem Update möglicherweise
  einige Minuten für die Veröffentlichung.
- Für die Versionsprüfung ist eine Internetverbindung nötig.
- Beim erstmaligen Einbau der Versionsprüfung müssen
  bisherige Nutzer die App gegebenenfalls einmal
  manuell neu laden.
- Bei jeder Änderung der App die Versionsnummer erhöhen.
- Die automatische Aktualisierung wurde noch nicht
  auf der veröffentlichten GitHub-Pages-Website getestet.

