# App auf dem Samsung-Handy installieren

Die App wird automatisch auf den Servern von GitHub gebaut und als **APK** (Android-Installationsdatei) bereitgestellt. Sie brauchen weder PC noch Kabel noch Play Store.

## Download

QR-Code mit der Handykamera scannen:

![QR-Code zum Download der App](img/qr-download-apk.png)

Oder diesen Link auf dem Handy öffnen:
**https://github.com/ahmedinsamir43-lab/Aufbewahrung/releases/latest/download/naehrwert.apk**

Der Link führt immer zur **neuesten** Version. QR-Code und Link bleiben bei Updates gleich.

## Installation (einmalig ca. 2 Minuten)

1. **QR-Code scannen.** Die Kamera-App öffnen, auf den QR-Code richten und auf den eingeblendeten Link tippen.
2. **Herunterladen.** Der Browser (z. B. Chrome oder Samsung Internet) lädt `naehrwert.apk` herunter (ca. 30–60 MB).
   - Erscheint eine Warnung wie *„Diese Art von Datei kann schädlich sein“*, auf **„Trotzdem herunterladen“** tippen. Android warnt bei jeder App außerhalb des Play Stores.
3. **Öffnen.** Nach dem Download auf **„Öffnen“** tippen. Alternativ: App **„Eigene Dateien“** → **„Downloads“** → `naehrwert.apk`.
4. **Installation aus dieser Quelle erlauben.** Beim ersten Mal erscheint *„Aus Sicherheitsgründen ist die Installation unbekannter Apps aus dieser Quelle nicht zulässig“*:
   - Auf **„Einstellungen“** tippen.
   - Den Schalter **„Von dieser Quelle zulassen“** einschalten.
   - Mit der Zurück-Taste zurückkehren.
5. **Installieren.** Auf **„Installieren“** tippen.
   - Meldet **Google Play Protect** *„Unbekannte App“* bzw. *„App wurde blockiert“*: Auf **„Details“** und dann **„Trotzdem installieren“** tippen. Die Warnung erscheint, weil die App nicht aus dem Play Store stammt. Sie ist Ihre eigene, aus diesem Repository gebaute App.
6. **Öffnen.** Auf **„Öffnen“** tippen. Die App startet mit dem Interview.

**Optional:** Die Erlaubnis aus Schritt 4 können Sie danach wieder entziehen: Einstellungen → Apps → (Browser) → **„Unbekannte Apps installieren“** → ausschalten.

## Updates

Wenn ich die App weiterentwickle, baut GitHub automatisch eine neue Version.

1. Denselben QR-Code bzw. Link erneut öffnen und die APK herunterladen.
2. Installieren und **„Aktualisieren“** wählen.

Ihre Daten (Profil, Einträge, Lebensmittel) bleiben dabei erhalten.

> ⚠️ Die App **nicht deinstallieren**, um sie zu aktualisieren. Beim Deinstallieren löscht Android alle Daten der App.

## Problemlösung

| Problem | Lösung |
|---|---|
| Link zeigt „Not Found“ | Die erste Version wird gerade noch gebaut (ca. 20 Minuten). Später erneut versuchen. |
| „App nicht installiert“ | Meist ist zu wenig Speicher frei, oder eine Version mit anderer Signatur ist installiert. Speicher freigeben; notfalls die alte App deinstallieren (Achtung: löscht die App-Daten). |
| „Paket scheint ungültig zu sein“ | Download unvollständig. Datei in „Eigene Dateien“ löschen und neu herunterladen. |
| Installation durch Play Protect blockiert | „Details“ → „Trotzdem installieren“ (siehe Schritt 5). |

## Technische Hinweise

- **Build:** GitHub Actions, Workflow `.github/workflows/android-apk.yml`. Er läuft bei jeder Änderung an der App und kann auch manuell unter *Actions → Android-APK bauen → Run workflow* gestartet werden.
- **Releases:** https://github.com/ahmedinsamir43-lab/Aufbewahrung/releases
- **Architektur:** arm64-v8a, passend für alle aktuellen Samsung-Galaxy-Modelle.
- **Signatur:** derzeit der Standard-Testschlüssel des Expo-Projekts. Für eine private, selbst installierte App ist das ausreichend. Für eine Veröffentlichung im Play Store wäre ein eigener Signaturschlüssel nötig.
