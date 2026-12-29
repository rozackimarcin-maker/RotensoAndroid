ROTENSO – INTELIGENTNE OGRZEWANIE (Android)

To jest projekt aplikacji Android typu WebView. Otwiera aktualną stronę:
https://hilarious-entremet-3a751c.netlify.app/

WAŻNE:
- Projekt wymaga połączenia z internetem.
- Dane i funkcje aplikacji pochodzą z opublikowanej strony.
- Aplikacja nie steruje pompą ciepła ani nie zmienia ustawień sterownika ORIS.
- To paczka źródłowa Android, a nie gotowy plik APK. W tym środowisku nie ma Android SDK/Gradle, więc nie da się tu rzetelnie skompilować i przetestować APK.

Budowanie:
1. Otwórz folder projektu w Android Studio.
2. Poczekaj na synchronizację Gradle.
3. Wybierz Build > Build Bundle(s) / APK(s) > Build APK(s).
4. APK debug znajdziesz w app/build/outputs/apk/debug/app-debug.apk.

Alternatywnie: wgraj cały folder do repozytorium GitHub jako projekt, a następnie uruchom workflow "Build Android APK" w zakładce Actions. Wynik będzie dostępny jako artefakt "Rotenso-Android-APK".
