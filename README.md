# Editor Studio — editor de imagem mobile

## Gerar o APK (sem instalar nada no PC)
1. Crie um repositório no GitHub e envie esta pasta inteira.
2. Abra a aba **Actions** → **Build APK** → aguarde ~5 min.
3. Baixe `editor-studio-apk` → `app-debug.apk` e instale no celular.

## Gerar o APK localmente (Android Studio + Node 18+)
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android   # Build > Build APK(s)

## Testar no navegador
Abra `www/index.html`.
