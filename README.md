# amplify-app

AWS Amplify Hosting ile yayınlanan basit statik site.

## Yapı

- `public/` — yayınlanan dosyalar (`index.html`, `style.css`)
- `amplify.yml` — Amplify build ayarı (build adımı yok, `public/` klasörünü yayınlar)

## Yayınlama

`main` dalına yapılan her push, Amplify'da otomatik bir deploy başlatır.
