# TR Dizgi — Manga / Webtoon Çeviri ve Dizgi Aracı

Manga, manhwa ve webtoon sayfalarındaki İngilizce yazıları silen, Türkçe çeviriyi balonlara yerleştiren ve
sonucu Photoshop'a girmeden son haline getirmeni sağlayan Windows masaüstü aracı.

**Son sürüm: 0.4.39** · Windows 10/11 (64-bit) · NVIDIA ekran kartı önerilir

**[⬇ İndir (Releases)](../../releases/latest)** · [Kurulum](KURULUM.md) · [Editör kılavuzu](docs/EDITOR.md) · [Sürüm geçmişi](CHANGELOG.md)

---

## Ne yapar?

| Aşama | Ne olur |
|---|---|
| **İndir** | MangaDex, comix.to ve bağlantıyla diğer sitelerden bölüm indirir; webtoon dilimlerini yazıları bölmeden birleştirir |
| **Tespit + OCR** | Balonlardaki yazıları bulur ve okur; kaçanları Windows OCR ve (isteğe bağlı) Qwen ile ikinci kez arar |
| **Temizle** | Yazıları LaMa ile siler |
| **Diz** | Balonu bulur, Türkçeyi sığdırır (punto, heceleme, Türkçe büyük harf, zemine göre renk/kontur) |
| **Düzenle** | Photoshop tarzı katmanlı editörde son rötuş: metin, fırça, seçim, efektler, AI onarma, FLUX üretken dolgu |
| **Çıktı** | Hazır sayfalar, düzenlenebilir metinli PSD, webtoon dilimleri, PNG/JPG/WEBP/TIFF |

### Editör — öne çıkanlar

- **Çeviri akışı:** `.txt` / `.docx` çeviriyi aç, balonlara sırayla tıkla; her satır balona oturur, parantez türüne göre stil alır
- **Balona Alt+tık:** balonun içine oturan metin kutusu (oval balonda satırlar balon şeklinde)
- **Metin stilleri:** Konuşma, Bağırma, Düşünce, SFX… stili değiştir, bölümdeki bütün bağlı metinler değişsin
- **Tipografi:** harf aralığı, yatay/dikey ölçek, tahribatsız metin bükme (PSD'de Photoshop'un kendi bükmesi)
- **Katmanlar:** 27 karışım modu, maskeler, kırpma maskesi, ayar katmanları, efektler (kontur, gölge, ışıma, degrade, desen)
- **Seçim ve rötuş:** kement, sihirli değnek, akıllı balon seçimi, damga, yama aracı, LaMa onarma
- **Yapay zekâ:** FLUX üretken dolgu (seçili alan ya da bütün sayfa), Qwen ile kalan yazı bulma ve sayfa kontrolü
- **Dosyalar:** PSD içe/dışa aktarma (düzenlenebilir metin), CBZ/ZIP açma, metinleri `.txt` olarak dışa verme
- **Denetim:** taşan metin, eksik harf, sayfa dışı, boş metin, çevrilmemiş satır, stil sapması, üst üste binme

Tam liste: [docs/EDITOR.md](docs/EDITOR.md)

---

## Hızlı başlangıç

1. **[Releases](../../releases/latest)** sayfasından `TR_Dizgi_<sürüm>.exe` dosyasını indir.
2. Exe'yi aç → **TR Dizgi Merkezi** bütün bileşenleri denetler.
3. **Kur** → editör ve çeviri aracı birlikte kurulur: BallonsTranslator, Python ortamı, modeller ve fontlar kendiliğinden
   indirilir (~4 GB, bir kez). Bitince masaüstünde **TR Dizgi** kısayolu olur.
4. **TR Dizgi**'yi aç: tek pencere, üstte üç sekme — **Çeviri aracı** (indir, tespit, çeviri, dizgi), **Editör**, **Merkez** (Ctrl+1/2/3).

Adım adım anlatım ve sorun giderme: **[KURULUM.md](KURULUM.md)**

---

## Sistem gereksinimleri

| | En az | Önerilen |
|---|---|---|
| İşletim sistemi | Windows 10 64-bit | Windows 11 |
| Ekran kartı | — (CPU ile çok yavaş) | NVIDIA, 8 GB+ VRAM |
| RAM | 16 GB | 32 GB |
| Disk | 15 GB | 50 GB+ (FLUX ve Qwen ile) |
| Diğer | [BallonsTranslator](https://github.com/dmMaze/BallonsTranslator/releases) (Python ortamı ve modeller), Windows OCR İngilizce dil paketi | Ollama (Qwen), ComfyUI (FLUX) — Merkez kurar |

Yapay zekâ bileşenlerinin hepsi (çeviri asistanı hariç) **bilgisayarında yerel** çalışır; sayfalar dışarı gönderilmez.

---

## Otomatik güncelleme

Program her açılışta bu deponun **Releases** sayfasına bakar. Yeni bir sürüm yayınlanmışsa sağ altta
**sürüm notlarıyla birlikte** bir bildirim çıkar. Güncellemek isteğe bağlıdır:

- **Güncelle** → yeni exe indirilir (boyut ve SHA-256 doğrulanır) → **Yeniden başlat ve kur** → program kapanır,
  eski exe `.onceki` olarak yedeklenir, yeni sürüm aynı yerden açılır.
- **Sonra** → bir sonraki açılışta yeniden hatırlatır.
- **Bu sürümü atla** → o sürüm için bir daha sormaz (Merkez'deki *Güncellemeleri denetle* düğmesiyle yine görülebilir).

Exe güncellenince araç dosyaları (Python hattı, fontlar, indirici) da ilk açılışta kendiliğinden yenilenir;
değişen eski dosyalar `_onceki_<sürüm>` klasörüne yedeklenir, ayar dosyalarına dokunulmaz.

Bir önceki sürüme dönmek için: exe'nin yanındaki `TR Dizgi.exe.onceki` dosyasının adını `TR Dizgi.exe` yap
ya da [Releases](../../releases) sayfasından istediğin sürümü indir.

---

## Belgeler

| Belge | İçerik |
|---|---|
| [KURULUM.md](KURULUM.md) | Kurulum, Merkez denetimleri, isteğe bağlı AI bileşenleri, sorun giderme |
| [docs/EDITOR.md](docs/EDITOR.md) | Editörün bütün araçları, menüleri ve kısayolları |
| [docs/KILAVUZ_REHBERI.md](docs/KILAVUZ_REHBERI.md) | Dizgi kılavuzu (`.txt`) yazım rehberi |
| [CHANGELOG.md](CHANGELOG.md) | Sürüm geçmişi |
| [surum-notlari/](surum-notlari/) | Her sürümün ayrıntılı notları |

## Lisans

[MIT](LICENSE). Kullanılan modellerin (BallonsTranslator, LaMa, FLUX, Qwen) kendi lisansları geçerlidir;
FLUX modeli için Hugging Face'te lisansı kabul etmek gerekir.
