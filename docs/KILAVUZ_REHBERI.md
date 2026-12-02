# Dizgi Kılavuzu Rehberi

Araç her bölüm için bir **dizgi kılavuzu** (`.txt`) okur. Kılavuz, her sayfada hangi İngilizce yazının
silinip yerine hangi Türkçenin yazılacağını, yerini ve stilini anlatır. Araç bu satırları sayfadaki
yazılarla OCR üzerinden eşleştirir; kılavuzun biçimine ne kadar uyulursa sonuç o kadar iyi olur.

Hazır örnekler (`ornek_kilavuzlar/`):

| Dosya | Seri | Özellik |
|---|---|---|
| [`taida/bolum_04.txt`](ornek_kilavuzlar/taida/bolum_04.txt) | Taida Na Akujoku Kizoku… (manga, sağdan sola) | 219 satır; ikili balonlar, ses efektleri, "dokunma" kuralları |
| [`psycho_apart/bolum_01.txt`](ornek_kilavuzlar/psycho_apart/bolum_01.txt) | Psycho Apart (webtoon, yukarıdan aşağı) | 154 satır; "Parça" başlıkları, anlatıcı kutuları |

## Dosya adı ve yeri

- Dosya adı **`bolum_XX.txt`** olmalı (`XX` bölüm numarası: `bolum_04.txt`). Arayüz, bölüm klasörünün
  adındaki numaraya göre kılavuzu kendiliğinden seçer.
- Yer: `kilavuzlar/<seri>/bolum_XX.txt`. Arayüzdeki **Kılavuz ekle…** dosyayı oraya doğru adla kopyalar.
- Kodlama **UTF-8** olmalı (Türkçe karakterler için).

## Genel yapı

```
BÖLÜM 4: NİŞAN - DİZGİ VE YERLEŞTİRME KILAVUZU        <- serbest başlık (okunmaz)

Genel Kurallar (AI İçin):                             <- serbest notlar (okunmaz)
* Okuma yönü sağdan sola doğrudur.

--- Sayfa 1 (Dosya: 002_2.jpg) ---                    <- sayfa başlığı
* Üst Panel - Sağdaki Konuşma Balonu:                 <- konum satırı (* ile başlar)
  - Silinecek: "THE WEATHER IS LOVELY, ISN'T IT?"     <- İngilizce (- ile başlar)
  - Yazılacak: "Hava çok güzel, değil mi?"            <- Türkçe
```

İlk sayfa başlığından önceki her şey yok sayılır; oraya istediğin notu yazabilirsin.

## 1. Sayfa başlığı

```
--- Sayfa 3 (Dosya: 004_2.jpg) ---
--- Parça 20 (Dosya: 020_6.jpg) ---
--- Sayfa 2-3 (Dosya: 003_3.jpg - Kapak Sayfası) ---
```

- Başta ve sonda en az iki tire (`---`) olmalı.
- `Sayfa`, `Parça`, `Page`, `Part`, `Görsel`, `Resim`, `Kısım`, `Dilim` kelimelerinden biri kullanılabilir.
- **Asıl önemli olan `Dosya:` kısmıdır.** Araç sayfayı dosya adının **ilk 3 rakamıyla** bulur
  (`004_2.jpg` → `004`). Sayfa numarası yalnızca rapordaki etikettir.
- Parantez içinde dosya adından sonra not yazılabilir (`- Kapak Sayfası`).
- Aynı dosya iki kez yazılırsa sonraki geçerli olur.

## 2. Konum satırı (`* `)

```
* Üst Panel - Sağdaki Konuşma Balonu:
* Alt Panel - Sol Üstteki Büyük Serbest Yazı (Cynthia'nın başının yanında):
```

Konum tarifi, yazının **türünü** belirler; araç punto, font ve konturu buna göre seçer.
Tanınan kelimeler:

| Konumda geçen kelime | Tür | Sonuç |
|---|---|---|
| `Başlık` | başlık | kalın, beyaz konturlu |
| `Ses efekti`, `Efekt` | ses efekti | kalın, beyaz konturlu |
| `Dikenli`, `Bağırış`, `Sert balon` | bağırış balonu | kalın |
| `Kutu` (yanında `Balon` yoksa) | anlatıcı kutusu | düz yazı, kutuya sığdırılır |
| `Balon`, `Boğum` | konuşma balonu | balonun içine ortalanır |
| hiçbiri | serbest yazı | beyaz konturlu |

Bir konumun altında birden çok `Silinecek / Yazılacak` çifti olabilir.

## 3. Silinecek / Yazılacak

**İki satırlı biçim** (en yaygın):

```
  - Silinecek: "A REFRESHING TEA TIME."
  - Yazılacak: "FERAHLATICI BİR ÇAY SAATİ." (Siyah dolgu, beyaz dış kontur, sağa yukarı eğimli).
```

**Tek satırlı biçim** (aynı konumda birden çok yazı varken pratik):

```
* Üst Panel - Soldaki İkili Balon (Üstten Alta):
  - Silinecek (Üst): "IF YOU DON'T MIND," -> Yazılacak: "Eğer sakıncası yoksa,"
  - Silinecek (Alt): "WOULD YOU LIKE TO DANCE WITH ME?" -> Yazılacak: "benimle dans etmek ister misin?"
```

**Boğumlu balon:**

```
  - 1. Boğum (En Sağ): "WAIT," -> "Bekle,"
```

Kurallar:
- Metinler **çift tırnak** içinde olmalı. Metnin içinde tırnak gerekiyorsa `\"` yaz.
- İngilizce metin sayfadakiyle **birebir aynı** olmak zorunda değil, eşleştirme benzerliğe bakar;
  ama ne kadar yakınsa o kadar iyi eşleşir. Büyük/küçük harf önemli değil.
- Uzun metin birden çok satıra bölünebilir; tırnak kapanana kadar tek satır sayılır.
- Türkçede ` / ` kullanılırsa orada satır kırılır (`"AD (18) / UNVAN"`).
- **Seçenek:** `"İRKİLİR" veya "ÇEKER"` → ilki yazılır, ikincisi raporda alternatif olarak görünür.
- **Aynı yazı birden çok yerde:** `Silinecek (Hepsi): "..."` veya `(İkisi de)` → her geçtiği yere yazılır.
- **Tablo:** `"A | B | C"` → `"X | Y | Z"`; en az 3 hücre varsa her hücre ayrı yerleşir,
  aynı kalan hücreler (sayılar gibi) atlanır.

## 4. Stil notları

`Yazılacak` metninden sonraki parantez stil notudur. Araç bu kelimeleri tanır:

| Notta geçen | Etkisi |
|---|---|
| `kalın`, `dev`, `bağırış`, `sert` | kalın font |
| `dev`, `büyük`, `çok büyük` | büyük punto |
| `italik`, `zarif` | italik |
| `dikey` | dikey yazı |
| `köşeli`, `gotik`, `blok` | köşeli font |
| `beyaz dolgu` + `siyah` | beyaz harf, siyah kontur |
| `beyaz` + `kontur` | beyaz dış kontur |
| `eğim`, `yukarı` | eğik yazı ipucu |
| `ses efekti`, `sesi` | ses efekti türü |

Diğer kelimeler (ör. "titrek/ağlamaklı font", "sıcak turuncu ton") rapora not olarak geçer,
düzenleyicide elle uygulanabilir.

## 5. Dokunulmayacak yerler

Silinmemesi gereken yazılar için (araç bunları "eksik" saymaz, son kontrolde de uyarmaz):

```
* Orta Sol Panel - İki Yandaki Uzun Balonlar: "......" (Dokunma).
* Alt Sol Panel - Sol Alttaki Küçük Balon: "!" işaretine dokunma.
* Alt Paneller: Metin yok, dokunma.
  - (Not: Arka plandaki tabelaya dokunma)
  - Silinecek: "OK" -> Yazılacak: "OK" (Dokunma)
--- Sayfa 7 (Dosya: 008.jpg) ---
* Bu sayfada çevrilecek metin yok.
```

`Bu sayfada … metin yok` sayfayı tamamen metinsiz işaretler.

## Kontrol

Bir kılavuzun nasıl okunduğunu görmek için:

```
python kilavuz.py kilavuzlar/psycho_apart/bolum_01.txt
```

Her satırın türü (`bubble`, `box`, `sfx`…), konturu ve en altta toplam satır sayısı listelenir.
Burada görünmeyen bir satırı araç da göremez; genelde eksik tırnak ya da `- ` yerine başka bir
işaretle başlayan satırdan kaynaklanır.

## İpuçları

- Her yazı için ayrı bir `Silinecek/Yazılacak` çifti yaz; iki balonu tek satırda birleştirme.
- Konumu sırayla tarif et (üstten alta / sağdan sola); araç aynı sayfadaki benzer yazıları sıraya göre ayırır.
- Sayfa başlığındaki dosya adını klasördeki dosyayla karşılaştır; yanlış önek o sayfayı boş bırakır.
- Kılavuzu yapay zekâya (Gemini, ChatGPT vb.) hazırlatıyorsan örnek kılavuzlardan birini ona örnek olarak ver.
