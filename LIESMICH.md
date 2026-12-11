# Inventur-Scanner – Android-App (APK)

Die App zeigt die Inventur-Seite (app/src/main/assets/index.html) in einem eigenen
Fenster an, komplett offline. Excel-Import, Foto-Scan und Excel-Export (Ordner
Downloads) funktionieren wie im Browser, der Zählstand bleibt erhalten.

## Weg A: Ohne Installation über GitHub (empfohlen)
1. Kostenloses Konto auf github.com anlegen, neues Repository erstellen (privat geht).
2. „Add file → Upload files“: den kompletten Inhalt dieses Ordners hochladen
   (auch den versteckten Ordner .github). Commit auf Branch „main“.
3. Reiter „Actions“ → „APK bauen“ läuft automatisch (ca. 3–5 Minuten).
4. Im fertigen Lauf unten unter „Artifacts“ die Datei „Inventur-Scanner-APK“ laden,
   entpacken → app-release.apk.

## Weg B: Android Studio
1. Android Studio installieren, „Open“ → diesen Ordner wählen.
2. Warten, bis Gradle synchronisiert hat (lädt beim ersten Mal Komponenten nach).
3. Menü Build → Build App Bundle(s)/APK(s) → Build APK(s).
4. APK liegt unter app/build/outputs/apk/debug/app-debug.apk.

## APK auf dem Handy installieren
APK aufs Handy kopieren und antippen. Android fragt einmalig, ob Installationen aus
dieser Quelle (z. B. Dateimanager oder Chrome) erlaubt sein sollen → erlauben.

Hinweis: Die APK ist mit einem Entwicklerschlüssel signiert. Für die eigene
Verteilung reicht das; für den Google Play Store bräuchte es einen eigenen Schlüssel.

## App ändern
Neue Version der Seite einfach als app/src/main/assets/index.html ersetzen,
in app/build.gradle versionCode um 1 erhöhen und neu bauen.
