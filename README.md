# CashJournal

CashJournal ist eine Ionic/Angular-Anwendung zur digitalen Verwaltung von Kassenjournalen. Nutzerinnen und Nutzer koennen Kassenjournale anlegen, Eintraege mit Einnahmen und Ausgaben erfassen, Belege hochladen, andere Personen zu Journalen einladen und daraus einen Kassenbericht als PDF erzeugen.

Das Projekt entstand im Rahmen des Moduls Webanwendungen an der Hochschule Osnabrueck.

## Funktionen

- Registrierung und Login per Firebase Authentication
- Verwaltung mehrerer Kassenjournale mit Zeitraum, Status und Zugriffsrechten
- Erfassen, Bearbeiten und Loeschen von Buchungseintraegen
- Unterscheidung zwischen Einnahmen und Ausgaben
- Beleg-Upload fuer Bilder und PDF-Dateien ueber Firebase Storage
- Einladungen an andere registrierte Nutzerinnen und Nutzer
- Profilbereich mit Passwortfunktionen
- PDF-Export eines Kassenberichts mit `jsPDF` und `jspdf-autotable`
- Ionic/Capacitor-Unterstuetzung fuer Web und mobile Plattformen

## Tech-Stack

- Angular 20
- Ionic 8
- Capacitor 7
- Firebase Authentication
- Cloud Firestore
- Firebase Storage
- RxJS
- Tailwind CSS / SCSS
- jsPDF

## Voraussetzungen

- Node.js und npm
- Angular CLI
- Ionic CLI, falls die App ueber Ionic gestartet oder fuer mobile Plattformen vorbereitet werden soll
- Firebase-Projekt mit aktivierter Authentication, Firestore Database und Storage

Empfohlen:

```bash
npm install -g @angular/cli @ionic/cli
```

## Installation

Repository klonen und Abhaengigkeiten installieren:

```bash
git clone https://gitlab.hs-osnabrueck.de/zubilgin/cashjournal.git
cd cashjournal
npm install
```

## Firebase-Konfiguration

Die App erwartet eine Firebase-Konfiguration unter `src/environments/environment.ts`. Fuer Production-Builds wird laut `angular.json` zusaetzlich `src/environments/environment.prod.ts` verwendet.

Beispiel:

```ts
export const environment = {
  production: false,
  firebaseConfig: {
    apiKey: '...',
    authDomain: '...',
    projectId: '...',
    storageBucket: '...',
    messagingSenderId: '...',
    appId: '...'
  }
};
```

In Firebase sollten mindestens folgende Dienste aktiviert sein:

- Authentication mit E-Mail/Passwort
- Cloud Firestore
- Firebase Storage

## Entwicklung starten

```bash
npm start
```

Die Anwendung laeuft danach standardmaessig unter:

```text
http://localhost:4200
```

Alternativ kann die App auch ueber Ionic gestartet werden:

```bash
ionic serve
```

## Wichtige Scripts

```bash
npm start      # startet den Angular-Dev-Server
npm run build  # erstellt den Production-Build im Ordner www
npm run watch  # baut bei Aenderungen neu
npm test       # startet die Unit-Tests mit Karma/Jasmine
npm run lint   # fuehrt ESLint fuer TS- und HTML-Dateien aus
```

## Projektstruktur

```text
src/app/
  pages/              Seiten wie Login, Profil, Anfragen und Kassenbericht
  journal/            Hauptansicht fuer Kassenjournale und Eintraege
  tabs/               Tab-Navigation der Anwendung
  services/           Firebase-, Journal-, Einladungs-, PDF- und Foto-Services
  models/             TypeScript-Modelle fuer Journale, Eintraege und Einladungen
  utils/              Hilfsfunktionen fuer Datum, Waehrung und Dateien
src/assets/           Bilder, Logo und App-Assets
src/theme/            Ionic-Theme-Variablen
```

## Datenmodell

Die Anwendung arbeitet hauptsaechlich mit folgenden Firestore-Strukturen:

```text
users/{uid}
journals/{journalId}
journals/{journalId}/entries/{entryId}
invites/{inviteId}
```

Belege werden in Firebase Storage unter journalbezogenen Pfaden abgelegt und in den jeweiligen Eintraegen referenziert.

## Mobile Build mit Capacitor

Nach einem Web-Build koennen Capacitor-Plattformen synchronisiert werden:

```bash
npm run build
npx cap sync
```

Fuer iOS:

```bash
npx cap add ios
npx cap open ios
```

## Hinweise

- Uploads sind im Code auf Bilder und PDF-Dateien begrenzt.
- Die maximale Dateigroesse fuer Belege betraegt 10 MB.
- Die App nutzt Firebase IndexedDB Persistence, damit Logins im Browser erhalten bleiben.
- Ohne gueltige Firebase-Konfiguration kann die App nicht erfolgreich gestartet werden.
