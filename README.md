# İSG Atlası

İşyeri hekimliği, iş güvenliği uzmanlığı (A/B/C) ve diğer sağlık personeli sınavına hazırlık uygulaması (Android + iOS, Capacitor 7).

**Sürüm 0.3.0** · 28 modül · 223 soru · 66 ezber kartı · 40 terimlik sözlük · mevzuat kesim tarihi 01.09.2026 · sınav 13 Aralık 2026

## Özellikler
- Sınav türü seçimi (İYH, DSP, A/B/C İGU): modül önemi, deneme dağılımı ve çalışma programı buna göre değişir
- Konu modülleri: anlatım, "mutlaka bil", sınav tuzakları, mini quiz (%80 ile tamamlanır)
- Deneme sınavı (50 soru, 75 dk, sınav türüne göre ağırlıklı), hızlı quiz, zayıf konular, yanlışlarım, işaretli sorular
- Soru bankası (arama ve modül filtresi), ezber kartları, sözlük, istatistikler, günlük çalışma programı
- Tamamen çevrimdışı çalışır (yazı tipleri uygulamanın içinde); ilerleme cihazda saklanır
- Android geri tuşu uygulama içinde geri gider

## Yapı
- `www/index.html` — arayüz ve stiller
- `www/data.js` — mevzuat, sağlık, risk etmenleri modülleri ve soruları
- `www/data2.js` — iş güvenliği modülleri, ek sorular, kartlar, sözlük, sınav türü ağırlıkları
- `www/app.js` — uygulama mantığı (yönlendirme, quiz motoru, program, istatistik)
- `www/native.js` — Android geri tuşu köprüsü
- `www/manifest.webmanifest`, `www/sw.js`, `www/icons/` — web uygulaması (PWA) dosyaları
- `.github/workflows/` — `android.yml` (APK), `ios.yml` (simülatör derlemesi), `pages.yml` (GitHub Pages)
- `assets/` — ikon ve açılış ekranı kaynakları (`npm run icons` ile yeniden üretilir)

## İçerik eklemek
- Yeni soru: `window.QS` dizisine `['modülId', 'soru', ['A','B','C','D'], doğruIndeks, 'açıklama']`
- Yeni modül: `window.MODS` dizisine nesne + `window.WEIGHTS` içine iki sınav türü için ağırlık
- Değişiklikten sonra: `npx cap sync`

## Web sürümü (PWA)
- `www/` klasörü aynı zamanda kurulabilir bir web uygulamasıdır (`manifest.webmanifest`, `sw.js` ile çevrimdışı önbellek).
- **GitHub Pages:** Settings → Pages → Source: **GitHub Actions** seç. `main` dalına her gönderimde "Web (GitHub Pages)" iş akışı siteyi `https://<kullanıcı>.github.io/<depo>/` adresine yayınlar.
- **Netlify:** Depoyu Netlify'a bağla; `netlify.toml` yayın klasörünü (`www`) kendisi ayarlar.
- İçerik güncellendiğinde `www/sw.js` içindeki `CACHE` sürüm adını artır ki telefonlardaki kurulu sürüm yenilensin.

## Derleme
- Tarayıcıda deneme: `cd www && python3 -m http.server` ve `http://localhost:8000` aç.
- Android: GitHub'a yükle → Actions → "Android derleme" → Artifacts içinden `isg-atlasi-debug-apk` indir, telefona kur.
- iOS: Mac gerekmez; "iOS derleme" iş akışı macOS runner'da imzasız simülatör derlemesi yapar. Mağaza ve TestFlight için Apple Developer hesabı ve imza sertifikası gerekir.
- Yerelde: Android Studio ile `npm run android`, Xcode ile `npm run ios`.

## Mağaza öncesi
- `capacitor.config.json` içindeki `appId` (`com.isgatlasi.app`) yayından sonra değiştirilemez; kendi kimliğinle değiştir.
- Sorular geçmiş sınavların tarzında hazırlanmıştır; gerçek sınav soruları değildir. Mevzuat değiştikçe `data.js` güncellenmelidir.
