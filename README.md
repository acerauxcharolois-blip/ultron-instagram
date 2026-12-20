# Ultron (version Instagram)

WebView Android simple et optimisé pour Instagram (connexion + navigation).

## Pourquoi cette version

- Basée sur la version Java qui fonctionnait (ARA.apk)
- Convertie en **Kotlin + Gradle**
- User-Agent Chrome mobile réaliste (Pixel 8 / Chrome 131) → réduit fortement les blocages Instagram
- Pas de script injecté, pas de blocage média agressif → la page charge normalement
- Cookies + third-party cookies activés, session conservée

## Build

Via GitHub Actions (workflow inclus) ou localement :

```bash
./gradlew assembleDebug
```

APK : `app/build/outputs/apk/debug/app-debug.apk`

## Notes Instagram

Instagram est très sensible au User-Agent WebView (détection `; wv`).  
Cette version utilise un UA Chrome pur et des réglages WebView propres pour limiter les challenges / pages bloquées.
