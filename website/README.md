# SC Riessersee U20 Heritage Website

Die eigenständige Retro-Website liegt in diesem Ordner und nutzt das bestehende Firebase-Projekt scr-u20-liveticker. Der bisherige Liveticker im Repository-Root wird nicht überschrieben.

## Aufruf
Wenn GitHub Pages für main / (root) aktiviert ist:
https://25officaltobi.github.io/scr-u20-liveticker/website/

## Enthalten
- index.html: öffentliche Website und eingebauter Adminbereich
- database.rules.json: notwendige Realtime-Database-Regeln

## Einmalige Firebase-Einstellung
Firebase Console öffnen → Realtime Database → Rules. Den Inhalt aus database.rules.json übernehmen und veröffentlichen. Die vorhandenen ticker-Regeln bleiben enthalten. websiteData ist öffentlich lesbar; Schreibzugriff ist ausschließlich für die Admin-UID YBVoDl4JZHheze6gqxLlXMxs5qP2 erlaubt.

Die Firebase Web-App-Konfiguration ist im Frontend enthalten. Der API-Key ist ein öffentlicher Firebase-Web-App-Schlüssel, kein Passwort. Die tatsächliche Zugriffssicherheit wird durch Authentication und Database Rules durchgesetzt.

## Admin
Am Seitenende ADMIN LOGIN öffnen und mit dem bestehenden Firebase-E-Mail/Passwort-Admin anmelden. Verwaltet werden Spielplan/Ergebnisse, Kader, News, Tabelle und Galerie. Die Daten werden unter websiteData gespeichert, getrennt vom bisherigen Liveticker-Pfad ticker.

## Noch vor offiziellem Einsatz ergänzen
Offizielles SCR-Logo, Mannschafts- und Spielerbilder, freigegebene Kaderdaten, bestätigte Spieltermine, Impressum und Datenschutzerklärung. Aktuell werden keine erfundenen Kader- oder Ligadaten angezeigt.
