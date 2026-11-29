# GüneBakan sürümleri

En son sürüm: **0.8.21** · ViRTuS

- [GuneBakan-v0.8.21.apk](GuneBakan-v0.8.21.apk) (53.2 MB)

Uygulama yeni sürümü buradan kendisi bulur ve kurar (Ayarlar → Hakkında → Güncellemeyi denetle).

## Bu sürümdeki yenilikler

- **Yeni imza anahtarı (anahtar döndürme).** Android 9 ve üstünde uygulama artık yeni anahtarla doğrulanıyor;
  eski anahtarla imzalanmış bir dosya bu cihazlarda güncelleme olarak kurulamıyor. Android 8 cihazlar eskisi gibi
  güncellenmeye devam ediyor. Ayarlar ve veriler korunur; kaldırıp kurmak gerekmez.
- Güncellemeler yalnızca SHA-256 doğrulama bilgisi varsa indiriliyor; Windows güncellemesinde geçici dosya adı
  tahmin edilemez.
- Uygulama kapanırken arka plan işlerinin kapanmış veritabanına yazmaya çalışması giderildi.
- Ana parola özeti daha güçlü (600 000 tur; eski parola ilk doğru girişte yükseltilir). Hatalı deneme bekleme
  süresi uygulama yeniden başlatılınca sıfırlanmıyor.
- Köprüde hatalı geçmiş isteği artık 400 hatası veriyor; iç hatalar arayüze değil hata günlüğüne yazılıyor.
- Veri klasörü (Linux / Android) yalnızca sahibinin okuyabileceği izinle oluşturuluyor.
