# Kurulum rehberi

Bu belge TR Dizgi'yi sıfırdan bir Windows bilgisayara kurmayı, **TR Dizgi Merkezi**'nin her denetimini ve
karşılaşılabilecek sorunları anlatır. Kaynak kod gerekmez: her şey tek bir exe ile gelir.

## İçindekiler

- [0. Kısa yol: neden `C:\TR_Dizgi_Araci`](#0-kısa-yol-neden-ctr_dizgi_araci)
- [1. Exe'yi indirip açmak](#1-exeyi-indirip-açmak)
- [2. Araç dosyaları](#2-araç-dosyaları)
- [3. BallonsTranslator](#3-ballonstranslator)
- [4. Fontlar](#4-fontlar)
- [5. Windows OCR dil paketi](#5-windows-ocr-dil-paketi)
- [6. Kur ve kısayollar](#6-kur-ve-kısayollar)
- [7. Merkez denetimleri tek tek](#7-merkez-denetimleri-tek-tek)
- [8. Qwen3-VL (Ollama) — isteğe bağlı](#8-qwen3-vl-ollama--isteğe-bağlı)
- [9. Üretken dolgu: ComfyUI + FLUX — isteğe bağlı](#9-üretken-dolgu-comfyui--flux--isteğe-bağlı)
- [10. NVIDIA çeviri anahtarı — isteğe bağlı](#10-nvidia-çeviri-anahtarı--isteğe-bağlı)
- [11. Güncellemek ve geri dönmek](#11-güncellemek-ve-geri-dönmek)
- [12. Başka bilgisayara taşımak](#12-başka-bilgisayara-taşımak)
- [13. Sorun giderme](#13-sorun-giderme)

---

## 0. Kısa yol: neden `C:\TR_Dizgi_Araci`

Araç dosyaları **`C:\TR_Dizgi_Araci`** gibi kısa bir yolda durmalıdır. BallonsTranslator'ın PyTorch DLL'leri yol
~260 karakteri aşınca Windows'ta yüklenemez; seri klasörlerinin adları zaten uzun olabilir. Masaüstü ya da
OneDrive altına kurma.

## 1. Exe'yi indirip açmak

1. **[Releases](../../releases/latest)** sayfasından `TR_Dizgi_<sürüm>.exe` dosyasını indir (tek dosya, ~120 MB).
2. Çift tıkla. Exe imzasız olduğu için Windows SmartScreen "tanınmayan uygulama" diyebilir:
   **Ek bilgi › Yine de çalıştır**.
3. **TR Dizgi Merkezi** açılır ve bütün bileşenleri denetler. Tek dosya exe her açılışta kendini geçici klasöre
   açar; ilk pencere 10-25 sn sürebilir.

## 2. Araç dosyaları

Python hattı (tespit, OCR, temizleme, dizgi), indirici, fontlar ve ayar örnekleri exe'nin **içinde** gelir.
Merkez'deki **TR Dizgi aracı klasörü** satırı kırmızıysa:

- **Araç dosyalarını kur** → dosyalar `C:\TR_Dizgi_Araci` klasörüne açılır, Merkez bu yolu hatırlar.
- Başka bir yerde zaten kuruluysa **Klasörü seç…** ile göster.

Sonraki sürümlerde exe güncellenince bu dosyalar da ilk açılışta kendiliğinden yenilenir
(bkz. [bölüm 11](#11-güncellemek-ve-geri-dönmek)).

## 3. BallonsTranslator

Tespit, OCR, temizleme ve editörün metin çizimi/LaMa onarması BallonsTranslator'ın (BT) Python ortamını kullanır.

1. [BallonsTranslator sürümleri](https://github.com/dmMaze/BallonsTranslator/releases) sayfasından Windows paketini
   indir (araç **v1.5.21** ile denendi).
2. Paketi **`C:\TR_Dizgi_Araci\BallonsTranslator\`** olarak aç. İçinde `ballontrans_pylibs_win\python.exe` olmalı.
3. BT'yi bir kez aç; ayarlarda şu modülleri seç, modeller iner:
   - Metin tespiti: **ctd**
   - OCR: **mit48px**
   - Temizleme (inpainter): **lama_large_512px**
4. Merkez'de **↻ Yeniden denetle**. "Python ortamı" satırı yeşil olmalı.

Denetim: `BallonsTranslator\data\models\` içinde `comictextdetector.pt` ve `lama_large_512px.ckpt` bulunmalı.
Farklı bir yere koyduysan `C:\TR_Dizgi_Araci\ayarlar.json` › `bt_klasoru` değerini değiştir.

Eksik Python paketleri için araç klasöründeki `BASLAT.bat` dosyasını bir kez çalıştırman yeter: eksikleri kurar,
`ayarlar.json` dosyasını örnekten oluşturur. Sorun olursa `kurulum_kontrol.bat` her şeyi tek tek denetler.

## 4. Fontlar

`C:\TR_Dizgi_Araci\fontlar\` klasöründeki 5 font (Wild Words ×3, Anime Ace, Bangers) varsayılanlardır;
`tum_fontlar.zip` 32 font içerir. Her birine çift tıkla → **Yükle** (tüm kullanıcılar için önerilir). Editör fontları
bu klasörden de okur; Photoshop'ta düzenlenebilir PSD açmak için Windows'a kurulu olmaları gerekir.

Hangi stilde hangi fontun kullanıldığı `stil_ayarlari.json` dosyasında yazar.

## 5. Windows OCR dil paketi

**Ayarlar › Saat ve dil › Dil ve bölge › Dil ekle › English (United States)**. BT'nin kaçırdığı konturlu yazıları
bulan ikinci tarama bunu kullanır.

## 6. Kur ve kısayollar

Zorunlu satırların hepsi yeşil olunca Merkez'de **Kur** açılır:

- Exe `%LOCALAPPDATA%\Programs\TR Dizgi\TR Dizgi.exe` konumuna kopyalanır.
- Masaüstüne ve Başlat menüsüne üç kısayol eklenir:
  - **TR Dizgi Editörü** — editörü açar (zorunlu denetim geçmezse Merkez açılır)
  - **TR Dizgi Merkezi** — denetim ve kurulum ekranı
  - **TR Dizgi (klasik araç)** — toplu indirme/çeviri/dizgi arayüzü

İndirdiğin exe artık silinebilir; güncellemeler kurulu kopyaya gelir.

## 7. Merkez denetimleri tek tek

Merkez açılışta ve **↻ Yeniden denetle** ile şu denetimleri yapar. Kırmızı (✕) zorunlu bir eksik, sarı (!) isteğe
bağlı bir eksik, yeşil (✓) hazır demektir. **Zorunluların hepsi yeşil olmadan Kur ve Editörü aç düğmeleri açılmaz.**

| # | Denetim | Zorunlu | Eksikse ne yapılır |
|---|---|---|---|
| 1 | **TR Dizgi aracı klasörü** | ✓ | **Araç dosyalarını kur** ya da **Klasörü seç…** (bölüm 2) |
| 2 | **Python ortamı (BT)** | ✓ | BT'yi kur (bölüm 3), `BASLAT.bat` ile paketleri tamamla |
| 3 | **Dizgi fontları** | ✓ | **Araç dosyalarını kur** fontları da getirir |
| 4 | **Editör servisi** | ✓ | `%APPDATA%\tr-dizgi-editor\servis.log` dosyasına bak |
| 5 | Boş disk alanı | | 20 GB altı uyarı, 5 GB altı kırmızı |
| 6 | Ekran kartı | | NVIDIA sürücüsü; 8 GB altı FLUX için uyarı |
| 7 | LaMa onarma modeli | | BT'de lama modülünü seç (iner) |
| 8 | Qwen (`qwen3-vl:8b`) | | **Ollama'yı başlat** / **indir (~6 GB)** (bölüm 8) |
| 9 | ComfyUI | | **ComfyUI kur (~4 GB)** (bölüm 9) |
| 10 | Hugging Face girişi | | **Anahtarla giriş…** (bölüm 9) |
| 11 | FLUX 3 Image Klein (INT8) | | **FLUX indir (~11 GB)** — önce lisans kabulü |
| 12 | NVIDIA çeviri anahtarı | | Klasik araç › Ayarlar (bölüm 10) |

- **İndirme ve kurulum yalnız düğmeye basıp onay verince başlar.** Her düğme boyutu söyler; uzun işlerde satırda
  canlı ilerleme yazar.
- **Anahtarlar** hiçbir zaman ekrana, günlüğe ya da komut satırına yazılmaz.
- Merkez'in kendi ayarları: `%APPDATA%\tr-dizgi-editor\merkez.json` (araç yolu, ComfyUI yolu).

## 8. Qwen3-VL (Ollama) — isteğe bağlı

Klasik hatta eksik yazı bulma ve son kontrol; editörde kalan yazı bulma ve sayfa kontrolü yapar.

1. [ollama.com/download](https://ollama.com/download) → Windows için kur.
2. Merkez'deki **indir** düğmesi ya da `ollama pull qwen3-vl:8b` (~6 GB).
3. Ekran kartında en az ~8 GB bellek önerilir. Uzun webtoon sayfalarında sayfa başına 30-60 sn sürebilir.

## 9. Üretken dolgu: ComfyUI + FLUX — isteğe bağlı

Editörde **AI › Üretken dolgu** (Ctrl+Shift+F) için gerekir. Toplam ~15 GB.

1. **Lisans (senin yapman gereken):** Hugging Face hesabınla
   [black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy)
   sayfasında lisansı ve kullanım politikasını kabul et.
2. [Ayarlar › Access Tokens](https://huggingface.co/settings/tokens) → **Read** türünde anahtar oluştur.
3. Merkez › **ComfyUI kur** (Python 3.12 gerekir; `C:\ComfyUI` içine kurar).
4. Merkez › Hugging Face satırı › **Anahtarla giriş…** → anahtarı gizli kutuya yapıştır. Anahtar yalnız
   Hugging Face aracının kendi önbelleğine yazılır; Merkez onu saklamaz ve göstermez.
5. Merkez › **FLUX indir**.

Editör ComfyUI'yi ilk üretimde kendisi başlatır ve editör kapanınca kapatır (ekran kartı belleği boşalır).
İlk üretim ~20 sn, sonrası varyasyon başına birkaç saniye.

## 10. NVIDIA çeviri anahtarı — isteğe bağlı

Yalnız klasik araçtaki **🌐 Çeviri asistanı** için. [build.nvidia.com](https://build.nvidia.com) → API anahtarı
(`nvapi-…`). Klasik araç › Ayarlar'a gir. **Anahtarı kimseyle paylaşma.**

## 11. Güncellemek ve geri dönmek

- Program her açılışta bu deponun Releases sayfasına bakar. Yeni sürüm varsa **sürüm notlarıyla** bir bildirim
  çıkar: **Güncelle** / **Sonra** / **Bu sürümü atla**. Elle denetim: Merkez › **⇪ Güncellemeleri denetle**.
- **Güncelle** → yeni exe indirilir, boyutu ve SHA-256 özeti doğrulanır → **Yeniden başlat ve kur**.
- Yeni exe ilk açılışta araç dosyalarını da yeniler. Değişen eski dosyalar `C:\TR_Dizgi_Araci\_onceki_<sürüm>\`
  altına yedeklenir; kökteki ayar dosyalarına (`ayarlar.json`, `stil_ayarlari.json`…) dokunulmaz.
- **Geri dönmek:** exe'nin yanındaki `TR Dizgi.exe.onceki` dosyasının adını `TR Dizgi.exe` yap ya da
  [Releases](../../releases) sayfasından istediğin sürümü indir.

Hangi sürümde ne değiştiği: [CHANGELOG.md](CHANGELOG.md).

## 12. Başka bilgisayara taşımak

1. `C:\TR_Dizgi_Araci` klasörünü (BallonsTranslator dahil) yeni bilgisayarda **aynı kısa yola** kopyala.
2. `ayarlar.json` › `seri_klasoru` yolunu düzelt.
3. Fontları kur, Windows OCR dil paketini ekle.
4. Exe'yi aç → denetimler → eksikleri kur → **Kur**.
5. ComfyUI/FLUX ve Qwen'i yeniden indirmek yerine `C:\ComfyUI` ve `%USERPROFILE%\.ollama` klasörlerini de
   taşıyabilirsin.

## 13. Sorun giderme

| Belirti | Sebep | Çözüm |
|---|---|---|
| SmartScreen uyarısı | Exe imzasız | Ek bilgi › Yine de çalıştır |
| `OSError: [WinError 206]` / DLL yüklenemiyor | Yol çok uzun | Aracı `C:\TR_Dizgi_Araci`'ye taşı |
| "Python ortamı" kırmızı, `No module named …` | BT paketi eksik | `BASLAT.bat` ya da `kurulum_kontrol.bat` |
| "Editör servisi" kırmızı | Servis açılmadı | `servis.log`; 8790 portunu kullanan başka program |
| "başka sürüm servis açık" | Eski editör penceresi açık | Kapat, Merkez'de yeniden denetle |
| Editör siyah ekran / "GPU başlatılamadı" | WebGL2 yok, eski sürücü | Ekran kartı sürücüsünü güncelle |
| Güncelleme "Sürüm sunucusu yanıtı: 403" | GitHub istek sınırı | Bir saat sonra yeniden dene |
| Güncelleme indi ama exe değişmedi | Exe başka bir programca kilitli / yazma izni yok | Programı kapat, indirilen `TR_Dizgi_<sürüm>.exe`'yi elle çalıştır |
| Qwen "Ollama çalışmıyor" | Ollama kapalı | Merkez › Ollama'yı başlat |
| FLUX indirme "Erişim yok" | Lisans kabul edilmemiş | Bölüm 9, adım 1 |
| Üretimde bellek hatası | Başka program ekran kartını kullanıyor | Oyun/tarayıcı sekmelerini kapat; Qwen ile aynı anda çalıştırma |

Hâlâ çözülmediyse şu günlükleri topla ve bir [Issue](../../issues) aç: `%APPDATA%\tr-dizgi-editor\servis.log`,
`C:\ComfyUI\tdz_comfy.log`, klasik aracın konsol çıktısı. Günlüklerde kişisel yol ya da anahtar varsa sil.
