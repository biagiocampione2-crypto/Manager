# Password Security Tool

Eine vollständig clientseitige Web-App zum Prüfen **eigener Passwörter** und **autorisierter SHA-256-Test-Hashes**.

## Funktionen

- Passwortstärke
- Entropie-Schätzung
- Erkennung einfacher Passwortmuster
- Brute-Force-Zeitschätzung
- sicherer Passwortgenerator über Web Crypto
- lokaler SHA-256-Wortlisten-Test
- keine externe API
- keine Server-Speicherung
- PWA-Unterstützung für iPhone, iPad, Android, Mac und PC

## GitHub Pages aktivieren

1. Erstelle auf GitHub ein neues Repository.
2. Lade **alle Dateien und Ordner** aus diesem Projekt in den `main`-Branch hoch.
3. Öffne im Repository **Settings → Pages**.
4. Stelle unter **Build and deployment → Source** auf **GitHub Actions**.
5. Öffne danach den Tab **Actions**. Der Workflow `Deploy GitHub Pages` veröffentlicht die App automatisch.
6. Nach erfolgreichem Deployment wird die GitHub-Pages-Adresse angezeigt.

Bei jeder späteren Änderung im `main`-Branch wird die Webseite automatisch neu veröffentlicht.

## Installation auf dem iPhone

1. Öffne die GitHub-Pages-Adresse in Safari.
2. Tippe auf **Teilen**.
3. Tippe auf **Zum Home-Bildschirm**.
4. Die App startet danach wie eine normale Web-App.

## Sicherheit

Dieses Projekt ist ausschließlich für eigene Daten und ausdrücklich autorisierte Sicherheitstests vorgesehen.

Es enthält keine Funktionen zum:
- automatisierten Login gegen fremde Webseiten,
- Credential Stuffing,
- Umgehen von Rate Limits,
- Auslesen fremder Accounts oder
- Angriffen gegen fremde Systeme.

## Technisch

Die App verwendet nur HTML, CSS, JavaScript und die Web Crypto API.
