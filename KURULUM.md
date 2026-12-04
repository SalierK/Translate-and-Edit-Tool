# Kurulum rehberi

Bu belge TR Dizgi'yi sıfırdan bir Windows bilgisayara kurmayı, **TR Dizgi Merkezi**'nin her denetimini ve
karşılaşılabilecek sorunları anlatır. Kaynak kod gerekmez: her şey tek bir exe ile gelir.

## İçindekiler

- [0. Kısa yol: neden `C:\TR_Dizgi_Araci`](#0-kısa-yol-neden-ctr_dizgi_araci)
- [1. Exe'yi indirip açmak](#1-exeyi-indirip-açmak)
- [2. Tek tıkla kurulum](#2-tek-tıkla-kurulum)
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

## 2. Tek tıkla kurulum

Merkez'in altındaki **Kur** düğmesi editörü ve çeviri aracını **birlikte** kurar. Basınca neyin indirileceğini ve
toplam boyutu (ilk kurulumda ~4 GB) sorar; onaylayınca sırayla:

| Adım | Ne olur | Nereden |
|---|---|---|
| 1 | Çeviri aracı dosyaları (Python hattı, indirici, fontlar, ayar örnekleri) `C:\TR_Dizgi_Araci` klasörüne açılır | exe'nin içinden |
| 2 | BallonsTranslator (tespit, OCR, temizleme altyapısı) `C:\TR_Dizgi_Araci\BallonsTranslator` içine | GitHub (dmMaze/BallonsTranslator, v1.5.21) |
| 3 | Gömülü Python 3.12 ve pip | python.org |
| 4 | PyTorch (NVIDIA ekran kartı varsa CUDA, yoksa CPU) ve gerekli paketler | pytorch.org, PyPI |
| 5 | Modeller: metin tespiti (ctd), OCR (mit48px), temizleme (LaMa) — SHA-256 ile doğrulanır | Hugging Face |
| 6 | Dizgi fontları Windows'a (yalnız senin kullanıcın için; yönetici izni gerekmez) | araç klasörü |
| 7 | Windows OCR İngilizce paketi — yalnız eksikse; Windows yönetici izni sorar, reddedersen atlanır | Windows Update |
| 8 | Program `%LOCALAPPDATA%\Programs\TR Dizgi\` içine kopyalanır, kısayollar eklenir | — |

Kısayol: masaüstünde ve Başlat menüsünde tek **TR Dizgi**. Uygulama tek penceredir, üstte üç sekme vardır:
- **Çeviri aracı** (Ctrl+1): projeler, bölüm indirme, tespit + OCR + dizgi, Qwen, uzak bilgisayar, PSD, çeviri asistanı.
- **Editör** (Ctrl+2): katmanlı düzenleme. Çeviri aracındaki **✎ Düzenle** bölümü burada o sayfadan açar.
- **Merkez** (Ctrl+3): denetim, kurulum, güncelleme.

0.4.0'dan önceki bir sürümden güncellediysen Merkez › **Kur**'a bir kez bas: eski ayrı kısayollar temizlenir.

İnternet hızına göre 10-40 dk sürer; satırda canlı ilerleme yazar. Yarıda kalırsa (bağlantı koptu, pencere kapandı)
yeniden **Kur**'a bas: tamamlanan adımlar atlanır, kaldığı yerden sürer. İndirdiğin exe artık silinebilir;
güncellemeler kurulu kopyaya gelir.

> **Zaten BallonsTranslator kurulu mu?** `C:\TR_Dizgi_Araci\BallonsTranslator` içinde `ballontrans_pylibs_win\python.exe`
> varsa yeniden indirilmez; yalnız eksik paket ve modeller tamamlanır. Başka bir yerdeyse `ayarlar.json` ›
> `bt_klasoru` değerini değiştir. Araç klasörü başka yerdeyse Merkez'de **Klasörü seç…**

Hangi stilde hangi fontun kullanıldığı `stil_ayarlari.json` dosyasında yazar; `fontlar\tum_fontlar.zip` 32 font içerir
(isteğe bağlı, çift tıkla › Yükle).

## 7. Merkez denetimleri tek tek

Merkez açılışta ve **↻ Yeniden denetle** ile şu denetimleri yapar. Kırmızı (✕) zorunlu bir eksik, sarı (!) isteğe
bağlı bir eksik, yeşil (✓) hazır demektir. **Kur** kırmızıların hepsini kendisi tamamlar; zorunlular yeşil olmadan editör açılmaz.

| # | Denetim | Zorunlu | Eksikse ne yapılır |
|---|---|---|---|
| 1 | **TR Dizgi aracı klasörü** | ✓ | **Kur** ya da **Klasörü seç…** (bölüm 2) |
| 2 | **Python ortamı (BT)** | ✓ | **Kur** (bölüm 2) |
| 3 | **Dizgi fontları** | ✓ | **Kur** (bölüm 2) |
| 4 | **Editör servisi** | ✓ | `%APPDATA%\tr-dizgi-editor\servis.log` dosyasına bak |
| 5 | Boş disk alanı | | 20 GB altı uyarı, 5 GB altı kırmızı |
| 6 | Ekran kartı | | NVIDIA sürücüsü; 8 GB altı FLUX için uyarı |
| 7 | LaMa onarma modeli | | BT'de lama modülünü seç (iner) |
| 8 | Qwen (`qwen3-vl:8b`) | | **Ollama'yı başlat** / **indir (~6 GB)** (bölüm 8) |
| 9 | ComfyUI | | **ComfyUI kur (~4 GB)** (bölüm 9) |
| 10 | Hugging Face girişi | | **Anahtarla giriş…** (bölüm 9) |
| 11 | FLUX 3 Image Klein (INT8) | | **FLUX indir (~11 GB)** — önce lisans kabulü |
| 12 | NVIDIA çeviri anahtarı | | Çeviri asistanı penceresi (bölüm 10) |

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

Yalnız çeviri aracındaki **🌐 Çeviri asistanı** için. [build.nvidia.com](https://build.nvidia.com) → API anahtarı
(`nvapi-…`). Çeviri aracı › bir proje › **🌐 Çeviri asistanı** penceresindeki **NVIDIA anahtarı** kutusuna yapıştır → **Kaydet ve dene**. **Anahtarı kimseyle paylaşma.**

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
4. Exe'yi aç → **Kur** (var olanları atlar, eksikleri tamamlar).
5. ComfyUI/FLUX ve Qwen'i yeniden indirmek yerine `C:\ComfyUI` ve `%USERPROFILE%\.ollama` klasörlerini de
   taşıyabilirsin.

## 13. Sorun giderme

| Belirti | Sebep | Çözüm |
|---|---|---|
| SmartScreen uyarısı | Exe imzasız | Ek bilgi › Yine de çalıştır |
| `OSError: [WinError 206]` / DLL yüklenemiyor | Yol çok uzun | Aracı `C:\TR_Dizgi_Araci`'ye taşı |
| "Python ortamı" kırmızı, `No module named …` | Paket eksik ya da kurulum yarıda kaldı | Merkez › **Kur** (eksikleri tamamlar) |
| Kur "indirilemedi" / "pip başarısız" | Bağlantı koptu, güvenlik duvarı | Yeniden **Kur**: kaldığı yerden sürer |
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
