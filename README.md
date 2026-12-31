# Faust I – Lesetraining

Version **1.4.2**

Eine mobile Web-App mit Goethes vollständigem *Faust: Der Tragödie erster Teil* (einschliesslich Zueignung, Vorspiel auf dem Theater und Prolog im Himmel).

- 3’992 kurze Leseabschnitte in der originalen Reihenfolge.
- Die sprechende Figur steht linksbündig, gross und fett mit Doppelpunkt direkt oberhalb des ebenfalls linksbündigen Textes. Die beiden neutralen Szenentasten mit Doppeldreiecken ganz oben springen zur vorherigen oder nächsten Szene. Darunter steht der aktuelle Szenenname. Vor der Zueignung erscheint «Faust 1» als eigenständige Szene 0, die auch über die oberen Szenentasten erreichbar ist. Jede Szene besitzt eine eigene Titelseite mit grosser brauner Schrift. Ein Tipp auf den unteren Vorwärtspfeil führt zum ersten Textabschnitt; der Rückwärtspfeil führt entsprechend zurück. Auch beim fortlaufenden Lesen erscheint zu Beginn jeder neuen Szene ihre Titelseite. Szenenbeschreibungen, Figurenangaben und Regieanweisungen erhalten eine eigene Bezeichnung und einen leicht getönten Hintergrund.
- Eine grosse blaue Taste zum Vorlesen und zwei grosse grüne Pfeiltasten für den vorherigen und nächsten Satz.
- Sprechtempo 0.23; zufällig gewählte verfügbare deutsche Frauen- und Männerstimmen. Gelbe Wortmarkierung; auf Mobilgeräten kann die Synchronisation geschätzt sein.
- Die Leseposition wird im lokalen Browserspeicher automatisch gespeichert. Die bisherige Leseposition bleibt beim Update auf Version 1.4.2 erhalten. Die Faust-App verwendet einen eigenen Speicherschlüssel und beeinflusst die bisherige Lesetraining-App nicht.
- Die Versionsnummer wird intern in der App und in `version.json` geführt. Bei einer neueren Version in `version.json` wird oben vorübergehend «Neue Version laden» angezeigt. Die Fortschritts- und Versionsanzeige unten entfällt.

## Auf GitHub Pages bereitstellen

1. Ein separates Repository für die Faust-App erstellen.
2. `index.html` und `version.json` direkt in dessen Hauptordner kopieren (diese README ist optional).
3. Commit und Push. Unter Settings → Pages → Deploy from a branch → `main` → `/ (root)` wählen.
4. Die angezeigte GitHub-Pages-Adresse auf dem iPhone in Safari öffnen. Über Teilen → Zum Home-Bildschirm kann ein Symbol angelegt werden.

## Updates

Bei einer bestehenden Installation genügt es, `index.html` und `version.json` im selben Repository zu ersetzen. Die Leseposition bleibt dabei auf demselben Gerät erhalten.

Bei Änderungen `APP_VERSION` in der HTML-Datei und `version` in `version.json` auf dieselbe neue Versionsnummer setzen. Beide Dateien gemeinsam hochladen.

## Textgrundlage

Johann Wolfgang von Goethe, *Faust: Der Tragödie erster Teil*, Project Gutenberg, eBook Nr. 2229, https://www.gutenberg.org/ebooks/2229 (gemeinfreier Originaltext). Die App verwendet eine schweizerische Anpassung (`ss`) und automatische Aufteilung in kurze Sinnabschnitte. Szenennamen und Rollenbezeichnungen werden separat angezeigt; ausdrücklich erkennbare Regieanweisungen bleiben als Leseabschnitte erhalten.

Der gesamte Text ist in die HTML-Datei integriert. Nur der Lesefortschritt und die Sprachzeit-Schätzung werden lokal im Browser gespeichert. Beim Löschen der Website-Daten kann der Fortschritt verloren gehen. Die Internetverbindung wird für das erstmalige Laden/Versionsprüfung benötigt; die Verfügbarkeit der Sprachausgabe hängt vom Gerät ab.
