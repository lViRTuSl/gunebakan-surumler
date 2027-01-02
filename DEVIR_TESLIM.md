# GüneBakan sürümleri: devir teslim belgesi

Son güncelleme: 2027-01-02 · Yayıncı: ViRTuS · Yapay zekâ talimatları: `AGENTS.md`

## 1. Amaç ve kapsam

Bu herkese açık depo, GüneBakan'ın (güneş enerjisi izleme uygulaması, Windows + Android) **yayın deposudur**. Kaynak kod burada değildir; uygulamanın mimarisi, kararları ve geçmişi kaynak deposundaki `HANDOFF.md` dosyasındadır (o depo gizlidir).

Kurulu uygulamalar açılıştan yaklaşık 20 saniye sonra ve günde bir kez buradaki `latest.json` dosyasını `raw.githubusercontent.com` üzerinden okur; yeni sürüm varsa kullanıcıya sorar, dosyayı indirir, SHA-256 ile doğrular ve kurar. **`main` dalı canlı yayındır.**

## 2. Şu anki durum

| Dosya | Sürüm / not |
| --- | --- |
| `latest.json` | 0.9.4, `apk` ve `exe` kayıtları var |
| `GuneBakan-v0.9.4.apk` | Android, yayında |
| `GuneBakan-v0.9.4.exe` | Windows, yayında |
| `README.md` | Yayın betiği üretir, elle yazılmaz |
| `GIZLILIK.md` | Gizlilik politikası (Türkçe + İngilizce), yürürlük 2026-12-02 |

Bu depoda iş akışı (GitHub Actions) yoktur.

## 3. `latest.json` biçimi

`version`, `notes` (sürüm notu, Markdown) ve her platform için `apk` / `exe`: `name`, `size` (bayt), `sha256`, `url`. Uygulama yalnız bu deponun adreslerinden indirmeyi kabul eder.

## 4. Yayın

Kaynak deposundaki betikle, elle değil:

1. APK: `python tools/publish_release.py <bu deponun klasörü> dist/GuneBakan-X.apk`. `latest.json` ve `README.md` yeniden yazılır, eski `GuneBakan-v*.*` dosyaları silinir (git geçmişinde kalır), öteki dosyalar korunur.
2. Exe: aynı betik `--ekle` ile. Sürüm `latest.json` ile aynı değilse betik durur; bu yüzden APK önce yayınlanır. Bu adımı kaynak deposundaki Windows derlemesi kendisi yapar.
3. Commit ve `main`'e gönderme. Aynı anda GitHub'daki dosya değiştiği için kurulu uygulamalar güncellemeyi görür.

APK her sürümde aynı anahtarlarla imzalanmalıdır (0.8.21'den beri v3 anahtar döndürme); başka imzalı APK kurulu uygulamanın üzerine kurulamaz. Anahtar bu depoya asla konmaz.

## 5. Kararlar

- Yayın yalnız GitHub üzerinden; Google Play, sahibi isteyene kadar yok.
- Depoda yalnız en son sürümün dosyaları durur.
- Sürüm notları kullanıcı diliyle, kısa ve teknik terimsiz yazılır.
- Uygulamanın topladığı ya da dışarı gönderdiği veri değişirse `GIZLILIK.md` aynı işte güncellenir.

## 6. Bilinen sorunlar ve açık işler

- Uygulama kodunda eWeLink ve SmartThings için düşünülen dönüş sayfası (`baglan.html`) burada yayında değil; bu servisler açılmadan önce gerekir.
- Eski APK/exe'ler git geçmişinde kaldığı için depo her sürümde büyür. Geçmişi temizlemek sahibinin kararıdır.

## 7. İş günlüğü

En yeni kayıt en üstte.

- **2027-01-02** · 0.9.4 Android ve Windows yayınlandı (kural durumu, kural günlüğü, bağlantı durumu); aynı otomatik derlemeden. İki dosyanın SHA-256 özeti `latest.json` ile karşılaştırıldı, tutuyor.
- **2027-01-01** · 0.9.3 Android ve Windows yayınlandı; ikisi de sahibinin bilgisayarındaki otomatik derlemeden. Yayındaki iki dosyanın SHA-256 özeti `latest.json` ile karşılaştırıldı, tutuyor.
- **2026-12-30** · 0.9.2 Windows exe'si eklendi (sahibinin bilgisayarındaki otomatik derleme); APK kaydı değişmedi.
- **2026-12-30** · Devir belgesi ve yapay zekâ talimatları eklendi. Yayın dosyalarına dokunulmadı.
- **2026-12-29** · 0.9.2 Android yayınlandı.

## 8. Commit geçmişi (2026-12-30'a kadar tamamı)

- 2026-12-29 `3239b77` GüneBakan 0.9.2 (Android)
- 2026-12-29 `a8c6cca` GüneBakan 0.9.1 (Android)
- 2026-12-29 `98b0174` GüneBakan 0.9.0
- 2026-12-29 `b9f5ad3` GüneBakan 0.8.36 Windows
- 2026-12-29 `2e07b93` GüneBakan 0.8.36
- 2026-12-12 `578f2be` GüneBakan 0.8.35 Windows
- 2026-12-12 `862ed55` GüneBakan 0.8.35
- 2026-12-11 `7a288ae` GüneBakan 0.8.34 Windows
- 2026-12-11 `988c977` GüneBakan 0.8.34
- 2026-12-07 `d2f1789` GüneBakan 0.8.33 Windows
- 2026-12-07 `9763599` GüneBakan 0.8.33
- 2026-12-03 `bfd9573` GüneBakan 0.8.32 Windows
- 2026-12-04 `eb4982d` GüneBakan 0.8.32 + gizlilik politikası (anonim istatistik)
- 2026-12-04 `27e4b1f` GüneBakan 0.8.31
- 2026-12-03 `2fa7c69` GüneBakan 0.8.30 Windows
- 2026-12-04 `4bedbf2` GüneBakan 0.8.30
- 2026-12-03 `d81e2b7` GüneBakan 0.8.29 Windows
- 2026-12-04 `354ebdc` GüneBakan 0.8.29
- 2026-12-03 `5df9e7f` GüneBakan 0.8.28 Windows
- 2026-12-03 `7a6e140` GüneBakan 0.8.28
- 2026-12-03 `b9830ec` GüneBakan 0.8.27
- 2026-12-03 `386f465` GüneBakan 0.8.26
- 2026-12-02 `23b80b0` GüneBakan 0.8.25
- 2026-12-02 `f11c06f` Gizlilik politikası (Google Drive yedeği dahil)
- 2026-12-02 `3eba806` GüneBakan 0.8.24
- 2026-11-30 `0ebec82` GüneBakan 0.8.23
- 2026-11-30 `0c789c9` GüneBakan 0.8.22
- 2026-11-30 `a470769` GüneBakan 0.8.21
- 2026-11-12 `7e75e09` GüneBakan 0.8.20
- 2026-11-12 `2b34e52` GüneBakan 0.8.19
- 2026-11-12 `eabb992` Initial commit
