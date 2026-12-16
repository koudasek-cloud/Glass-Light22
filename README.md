# AMOLED kruh – APK

## Varianta A: bez instalace čehokoliv (GitHub)
1. Vytvoř nový repozitář na github.com a nahraj do něj obsah této složky (včetně skryté složky .github).
2. Otevři záložku Actions, počkej na dokončení běhu „Build APK“.
3. V dokončeném běhu stáhni artefakt amoled-kruh-apk, rozbal ho a nainstaluj app-debug.apk do telefonu (povol instalaci z neznámých zdrojů).

## Varianta B: lokálně (Node 18+, JDK 17, Android SDK)
    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug

APK najdeš v android/app/build/outputs/apk/debug/app-debug.apk

## Úpravy
Celá appka je v www/index.html. Po změně spusť npx cap sync android a znovu sestav.
Název balíčku změníš v capacitor.config.json (appId).
