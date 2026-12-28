# 🤖 JARVIS — Resmî Sürümler

JARVIS'in derlenmiş Windows sürümleri bu depoda yayınlanır. Kaynak kod kapalıdır; burada yalnızca `JARVIS_Setup.exe` ve sürüm bilgileri bulunur.

- **Güncel sürüm:** `v1.3.8` — Mark-XXX (udyrYzn Next-Gen Neural Core & Autonomous Power Engine)
- **Ne değişti:** Pilot Mode ve JARVIS açılışı hızlandırıldı. Pilot'ta model takılınca 2,5 sn'de yedek hızlı model devreye giriyor, ekran okuma ve eylemler hızlandı, pencere hazır olmadan yazılmıyor. HUD penceresi anında açılıyor; AI SDK ve araç modülleri arka planda yükleniyor.
- **Yayın tarihi:** 28 Aralık 2026
- **Geliştirici:** Yazn (udyrYzn Industries)

---

## ⬇️ İndirme

En son sürümü Releases sayfasından indirin:

**https://github.com/udyrYzn/JARVIS-Releases/releases/latest**

Tek dosya: `JARVIS_Setup.exe`

---

## 🛠️ Kurulum

1. `JARVIS_Setup.exe` dosyasını indirin.
2. Açık bir JARVIS varsa çıkış yapın.
3. `JARVIS_Setup.exe` dosyasını çalıştırın ve adımları izleyin.
4. Kurulum bitince **Hemen Başlat** düğmesine basın. JARVIS kendi penceresinde açılır; tarayıcı açılmaz.

Kurulum sihirbazından API anahtarlarınızı (Gemini, NVIDIA NIM, Spotify, Google Home) doğrudan girebilirsiniz. Anahtarlar `%APPDATA%\JARVIS\api_keys.json` içinde saklanır.

---

## 🔄 Uygulama İçi Güncelleme

- HUD'un sağ üstünde yeni sürüm bildirimi görünür.
- Bildirime tıklayınca JARVIS tarzı pencere açılır ve yayın notları okunur.
- Pencereyi en alta kaydırınca **GÜNCELLE VE YENİDEN BAŞLAT** düğmesi çıkar.
- Güncelleme indirilir, SHA-256 ile doğrulanır, sessizce kurulur ve JARVIS kendini yeniden başlatır.

> Not: `v1.2.5` ve öncesi kurucularda sessiz güncelleme yoktur. `v1.3.0` sürümüne bir kez elle geçmek gerekir; sonraki sürümler uygulama içinden kurulur.

---

## 📦 v1.3.8 Dosya Bilgileri

| Bilgi | Değer |
| --- | --- |
| Dosya | `JARVIS_Setup.exe` |
| SHA-256 | `6039b713a02109e5b4dc27e80495093340f07d6d6197b40230c3ebb140986ba9` |
| Boyut | `312927013` byte |
| Sürüm | `1.3.8` |

--- | --- |
| Dosya | `JARVIS_Setup.exe` |
| SHA-256 | `057f5824b805c282d049282332e2d8faa09c2942b02b845591f3ec877295c897` |
| Boyut | `313970714` byte |
| Sürüm | `1.3.7` |

---

## 📄 Depodaki Dosyalar

| Dosya | Açıklama |
| --- | --- |
| `version.json` | Güncel sürüm, kod adı, tarih, SHA-256 ve boyut. JARVIS güncelleme kontrolünde bunu okur. |
| `changelog.txt` | Tüm sürümlerin güncelleme notları (en yeni en üstte). |
| `README.md` | Bu dosya. |

---

## 💻 Sistem Gereksinimleri

- Windows 10 / 11 (64-bit)
- İnternet bağlantısı
- Mikrofon, isteğe bağlı web kamerası
- Gemini Live API anahtarı (ücretsiz alınabilir) ve isteğe bağlı NVIDIA NIM anahtarı

---

## 📜 Lisans

- JARVIS kaynak kodu kapalıdır ve dağıtılmaz.
- `ultron/` klasöründeki OpenUltron dosyaları Apache-2.0 lisansıyla kullanılır; lisans metni `ultron/LICENSE`, kaynak notu `ultron/NOTICE` içindedir.
- Bu depodaki dosyalar yalnızca JARVIS'i kurmak için dağıtılır.

© 2026 udyrYzn Industries
