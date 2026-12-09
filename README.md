# Hece Defteri

1. sınıf hece pekiştirme uygulaması: Dinle-bul, Hece yap, Eksik hece, Kelime kur, Hece tablosu, Hafıza oyunu.
Sesler ElevenLabs kayıtlarıdır (`www/ses`). Aile içi kullanım içindir.

## APK nasıl oluşur

Bu depoya her yükleme (push) yapıldığında GitHub Actions APK'yı kendiliğinden derler (yaklaşık 5–8 dakika).

- **Releases** sayfasında en üstteki sürümden `HeceDefteri.apk` dosyasını telefondan indirip kurun.
- Elle yeniden derlemek için: **Actions → APK oluştur → Run workflow**.

## Uygulamayı değiştirmek

Uygulamanın tamamı `www/index.html` dosyasındadır. Bu dosyayı değiştirip yükleyince yeni APK oluşur.
Telefondaki uygulamanın üstüne kurulur (silmeye gerek yok, yıldızlar korunur).

## Klasörler

- `www/` — uygulamanın kendisi (HTML + sesler)
- `android-icons/` — uygulama simgesi
- `debug.keystore` — her sürümün aynı imzayla çıkması için sabit anahtar (yalnızca aile içi kullanım)
- `.github/workflows/apk.yml` — APK'yı derleyen otomatik iş
