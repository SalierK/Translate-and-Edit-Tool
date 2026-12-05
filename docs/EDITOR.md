# TR Dizgi Editörü — tam kılavuz

Katmanlı, GPU hızlandırmalı manga/webtoon düzenleyicisi. Bütün bölümü tek uzun şerit olarak açar; her sayfanın
temizliği, metinleri, balonları, efektleri ve AI düzeltmeleri ayrı katmanlardadır. Kaydettiğinde klasik dizgi
aracının dosyalarını günceller, ayrıca bütün katmanları `.tdz` projesi olarak saklar.

Sürüm 0.3.0 için yazılmıştır; 0.3.1'deki yenilikler [sürüm notlarında](../surum-notlari/0.3.1.md). Kurulum: [KURULUM.md](../KURULUM.md). Hızlı tanıtım: [README.md](../README.md).
v0.3.0'daki araç ayrıntıları (şartname Bölüm II: Taşı / Yama / Metin Kutusu durum makineleri ve diğer araçlara
taşınan benzer davranışlar) [6.1](#61-taşı-aracı-v-ayrıntıları), [6.2](#62-yama-aracı-j),
[6.3](#63-diğer-araçların-ayrıntıları) ve [7](#7-metin) bölümlerindedir.

## İçindekiler

1. [Açmak](#1-açmak)
2. [Ekran düzeni](#2-ekran-düzeni)
3. [Gezinme ve görünüm](#3-gezinme-ve-görünüm)
4. [Sayfa katmanları ve kaydetme mantığı](#4-sayfa-katmanları-ve-kaydetme-mantığı)
5. [Katmanlar paneli](#5-katmanlar-paneli)
6. [Araçlar (tek tek)](#6-araçlar)
7. [Metin](#7-metin)
8. [Dönüştürme, çoklu seçim, hizalama](#8-dönüştürme-çoklu-seçim-hizalama)
9. [Katman efektleri (fx)](#9-katman-efektleri-fx)
10. [Seçimler](#10-seçimler)
11. [Ayar katmanları](#11-ayar-katmanları)
12. [Filtreler](#12-filtreler)
13. [Balon / şekil katmanları](#13-balon--şekil-katmanları)
14. [Yapay zekâ](#14-yapay-zekâ)
15. [Üretken dolgu (FLUX)](#üretken-dolgu-flux)
16. [Otomasyon](#16-otomasyon)
17. [Geçmiş ve anlık görüntüler](#17-geçmiş-ve-anlık-görüntüler)
18. [Dışa aktarma](#18-dışa-aktarma)
19. [Eklentiler](#19-eklentiler)
20. [Bütün kısayollar](#20-bütün-kısayollar)
21. [Bilinen sınırlar](#21-bilinen-sınırlar)

---

## 1. Açmak

| Yol | Ne açılır |
|---|---|
| Klasik araç › **✎ Düzenle** (Ctrl+E) | Seçili bölüm, seçili sayfada |
| Masaüstü › **TR Dizgi Editörü** | Başlangıç ekranı → *Bölüm klasörü aç* (Ctrl+O) ya da son açılanlar |
| `TR Dizgi.exe --editor --bolum="<klasör>" --sayfa=003.jpg` | Doğrudan o bölüm ve sayfa |

Bölüm klasörü, sayfa görselleri (`001.jpg …`) ile dizginin ürettiği `inpainted\`, `imgtrans_*.json`
dosyalarını içeren klasördür. `imgtrans` yoksa metinler `tr_metinler.json`'a yazılır.

Editör aynı anda tek pencere çalışır; ikinci açılış bölümü mevcut pencereye iletir. Kaydedilmemiş değişiklik
varken kapatmaya çalışırsan sorar.

## 2. Ekran düzeni

```
┌ Menü: Dosya · Düzen · Katman · Seç · Filtre · AI · Görünüm · Pencere · Yardım ─ bölüm — sayfa · N kaydedilmedi ┐
├ Seçenek çubuğu: seçili aracın ayarları ─────────────────────────────────────────────── araç ipucu ────────────┤
│Araç│Sayfa  │                                                                    │ Gezgin                       │
│çubu│şeridi │                       TUVAL (bütün bölüm tek şerit)                │ Özellikler (metin/şekil/fx…) │
│ğu  │(küçük │   cetveller · kılavuzlar · tutamaçlar · seçim karıncaları           │ Katmanlar                    │
│    │resim) │                                                                    │ Geçmiş / anlık görüntüler    │
├ Durum çubuğu: mesajlar · imleç koordinatı · yakınlaştırma · yüklü sayfa sayısı ─────────────────────────────────┤
```

- **Tab** bütün panelleri gizler/gösterir, **F11** tam ekran, **F12** geliştirici araçları.
- **Paneller taşınabilir (Photoshop gibi):** panel başlığından tutup sürükle — kenar çubuğunda yer değiştirir, sol/sağ
  çubuğa geçer (mor çizgi bırakılacak yeri gösterir); tuvalin üstüne bırakılırsa **yüzen pencere** olur (başlığından
  taşınır, sağ alt köşesinden boyutlanır, ✕ ile kapanır; kenar çubuğuna sürükleyince yeniden yerleşir). Sayfa şeridi de
  **Sayfalar** paneli olarak taşınabilir. Kenar çubuğunun genişliği iç kenarından sürüklenir. Başlığa sağ tık: ayrı pencere
  yap · sağa/sola yerleştir · kapat. **Pencere** menüsü panelleri açar/kapatır, **Çalışma alanını sıfırla** ilk düzene
  döndürür. Düzen hatırlanır.
- Sayı alanları Photoshop'taki gibi **etiketinden sürüklenerek** değişir (Shift: 10 kat, Alt: 1/10).
- Sol sayfa şeridinde sarı nokta = kaydedilmemiş sayfa.

## 3. Gezinme ve görünüm

| İş | Nasıl |
|---|---|
| Kaydır | Tekerlek (dikey), Shift+tekerlek (yatay), **Space** basılı + sürükle, orta tuş, **H** El aracı |
| Yakınlaştır | **Alt/Ctrl+tekerlek** (imlecin olduğu yere), **Z** aracı (tık: yakın, Alt+tık: uzak, yatay sürükle: kademesiz), Ctrl++ / Ctrl+- |
| Sığdır | **Ctrl+0** genişliğe, **Ctrl+Shift+0** sayfaya, **Ctrl+1** %100 |
| Kuşbakışı | **H basılı tut + tıkla**: uzaklaşır, çerçeveyi gideceğin yere bırak |
| Görünümü döndür | **R** + sürükle (Shift: 15°), *Görünüm › 90° döndür*; **Esc** sıfırlar. Belge değişmez |
| Ayna | *Görünüm › Yatay ayna* (çizim dengesini kontrol için; belge değişmez) |
| Sayfalar arası | **PgUp/PgDn**, **Home/End**, sayfa şeridine tık, Gezgin'e tık/sürükle |
| Önce/Sonra | **O** basılı: RAW (orijinal); **Shift+O**: sürüklenebilir ayırıcı |
| Cetvel, kılavuz, ızgara | **Ctrl+R**, **Ctrl+;**, **Ctrl+'**; kılavuz: cetvelden sürükle, silmek için cetvele geri sürükle |
| Sayfa sınırları | *Görünüm › Sayfa sınırları* |

Teknik not: Sayfalar 1024 px'lik döşemeler halinde GPU'da tutulur; yalnız görünen ve yakın sayfalar yüklenir
(en fazla ~18 sayfa bellekte, 6 sayfa GPU'da). 76 sayfalık bir bölümde kare süresi ~13-15 ms'dir.

## 4. Sayfa katmanları ve kaydetme mantığı

Bir sayfa açıldığında katmanlar şöyle kurulur:

| Katman | İçerik | Varsayılan kilit |
|---|---|---|
| **RAW (orijinal)** | Sayfanın orijinali | Piksel + konum kilitli |
| **Temizlik** | `inpainted\<sayfa>.png` (yoksa orijinalin kopyası) | Konum kilitli |
| **Metinler** (grup) | `imgtrans`'taki her Türkçe metin ayrı metin katmanı | — |

Sonradan eklediğin raster katmanlar, ayar katmanları, balonlar, AI sonuçları bunların arasına girer.

**Ctrl+S** değişen her sayfa için şunları yazar:

| Hedef | Ne yazılır |
|---|---|
| `inpainted\<sayfa>.png` | **Metin katmanları hariç** bütün görünür katmanların birleşimi |
| `TR_Onizleme\<sayfa>.jpg` | Ekranda gördüğünün tamamı (kalite 93) |
| `imgtrans_*.json` | Görünür metin katmanları (metin, font, punto, renk, kontur, açı, kutu) — BT ve dizgiyle uyumlu |
| `tdz_proje\<sayfa>.tdz` | Bütün katmanlar: pikseller, maskeler, efektler, şekiller, ayarlar, gizli katmanlar |
| `duzenleme_yedek\` | İlk kayıttan önce özgün `inpainted` ve `imgtrans` (bir kez) |

Sayfa tekrar açıldığında `.tdz` varsa katmanlar oradan gelir. **Dizgi sayfayı sonradan yeniden işlediyse**
(`inpainted` dosyası değişmişse) eski `.tdz` kullanılmaz ve tuvalde uyarı çıkar.

## 5. Katmanlar paneli

- **Göz**: göster/gizle. **Küçük resim**: tık = katmanı seç (boyama hedefi). **Maske küçük resmi**: tık = maskeye
  boya, **Shift+tık** = maskeyi aç/kapat.
- **Çift tık**: yeniden adlandır. **Sürükle-bırak**: sırala; grubun ortasına bırakırsan gruba girer.
- **Shift/Ctrl+tık**: çoklu seçim.
- Üst kısım: **karışım modu** (27 Photoshop modu + gruplarda *Pass Through*), **Opaklık**, **Dolgu**
  (efektler varken yalnız içeriğe uygulanır), **kilitler**: ▦ saydam pikseller, ✎ pikseller, ✥ konum, 🔒 hepsi.
- Alt düğmeler: ↳ kırpma maskesi, maske ekle (Alt: gizleyen maske), yeni grup, yeni katman, çoğalt, yukarı, aşağı, sil.
- Katman menüsü: maskeyi uygula/sil, aşağı birleştir (Ctrl+E), en öne/arkaya, efektleri kopyala/yapıştır,
  yeni ayar katmanı.
- **Kırpma maskesi** (Ctrl+Alt+G): katman yalnız altındaki katmanın dolu olduğu yerde görünür (ton/ışık vermek için).
- Seçim varken **maske ekle** → maske seçimden oluşur.

## 6. Araçlar

| Simge | Araç | Tuş | Ne yapar | Seçenek çubuğu |
|---|---|---|---|---|
| ✥ | **Taşı** | V | İmleç altındaki en üst katmanı seçip taşır (metin, balon, **raster: dolu piksel**; boş piksel alttakine geçer). Boş alanda sürükle: kesikli kutuyla katman seçimi | Otomatik seç (Katman/Grup), Dönüştürme denetimleri, Akıllı kılavuz, hizala/dağıt, *Dönüştür* |
| ⬚ | **Seçim çerçevesi** | M | Dikdörtgen/elips/tek satır/tek sütun seçim | Biçim, yumuşatma |
| ➰ | **Kement** | L | Serbest, çokgen ya da **manyetik** (kenara yapışan) seçim | Mod, yumuşatma |
| ✨ | **Sihirli değnek** | W | Benzer renkli alanı seç; **Balon seç**: balonun içine tek tık, kenardan paylı temiz seçim | Tolerans, kenar yumuşatma, bitişik, tüm katmanlar, balon seç + pay |
| 🖌 | **Fırça** | B | Seçili katmana/maskeye boya; kalem basıncı; **dengeleyici** | Boyut, sertlik, opaklık, akış, yumuşatma |
| ⌫ | **Silgi** | E | Silgi / **arka plan silgisi** (ilk tıklanan renge yakınları siler) / **sihirli silgi** (tıklanan alanı siler) | Tür, tolerans, boyut… |
| 🪣 | **Kova / Gradyan** | G | Benzer alanı doldur (**boşluk kapatma**: açık uçlu balon/panel kenarından taşmaz) / gradyan. Boyanabilir katman seçili değilse (hiç seçim yok, metin, RAW) **doğrudan sayfaya**: Temizlik'in üstündeki **Rötuş** katmanına, sayfanın görünen hâlinden örnekleyerek | Tolerans, bitişik, tüm katmanlar, boşluk kapat, tür, opaklık |
| ⊕ | **Damga** | S | Alt+tık kaynak, sonra boya; fırça dairesinde **kaynak önizlemesi** | Boyut, sertlik, opaklık, tüm katmanlardan örnekle, **hizalı** |
| ⧉ | **Yama** | J | Alanı çevir, seçimin içinden sürükle: temiz doku **Poisson** ile kaynaştırılır (bkz. 6.2) | Motor, Kaynak/Hedef, Difüzyon 1–7, Saydam, Kenar, Ton faz kilidi, Tüm katmanlar, Yeni katmana |
| 🩹 | **Nokta onarma** | J | Boyadığın yer AI (LaMa) ile doldurulur, ayrı katmana. **J** iki aracı sırayla değiştirir | Boyut, AI aç/kapat |
| 🕘 | **Geçmiş fırçası** | Y | Boyadığın yere RAW sayfanın özgün piksellerini geri getirir (bölgesel geri dönüş) | Boyut, sertlik, opaklık… |
| 💬 | **Balon temizle** | K | Kapalı balona tıkla: içi (yazılar dahil) balon rengiyle dolar | — |
| 💧 | **Damlalık** | I | Renk al (Alt: arka renk) | Örnek boyutu (nokta, 3×3 … 31×31 ortalama), tüm katmanlar / geçerli katman |
| T | **Metin** | T | Tık: **nokta metin**; sürükle: **alan metin kutusu**; metne tık: düzenle (bkz. 7) | Font, punto, satır aralığı, Nokta↔Alan, Dengele, Yüksekliği uydur |
| 🗨 | **Balon / şekil** | U | Sürükleyerek balon çiz | Balon türü |
| ✋ | **El** | H | Kaydır | %100, sığdır |
| 🔍 | **Yakınlaştır** | Z | Yakınlaştır | — |
| ↻ | **Görünümü döndür** | R | Görünümü döndür | Açı, sıfırla |

Genel kurallar (Photoshop'la aynı):
- **Space** her araçta geçici El; **Ctrl** geçici Taşı; fırça/kova'da **Alt** geçici damlalık.
- **Yaylı araç**: bir araç tuşunu basılı tutup kullanınca, bırakınca önceki araca döner.
- **[ ]** fırça boyutu, **Shift+[ ]** sertlik, **1…0** opaklık (%10…%100), **Shift+tık** düz çizgi.
- **X** ön/arka renk değiştir, **D** siyah/beyaz.
- Fırça, kova, gradyan ve filtreler **seçim varsa seçime kırpılır**.
- Opaklık vuruş başına sınırlıdır: üst üste geçince opaklığın üstüne çıkmaz (Photoshop gibi).
- Kilitli katmana boyanmaz; saydam piksel kilidinde fırça yalnız dolu piksellere boyar.
- **Alt + sağ tuşla sürükle** (fırça, silgi, damga, onarma, geçmiş fırçası): yatay boyut, dikey sertlik;
  kırmızı önizleme imlecin olduğu yerde durur (Photoshop gibi).
- **İmleç** bağlama göre değişir: tutamakta yön okları, köşe dışında kavisli döndürme oku, kutu dışında taşıma oku,
  Taşı'da Alt basılıyken kopyalama işareti.
- Sürüklerken imlecin yanında **ipucu balonu**: Δx/Δy, açı, ölçek yüzdesi ya da kutu boyutu.

### 6.1 Taşı aracı (V) ayrıntıları

| Etkileşim | Davranış |
|---|---|
| Tık (Otomatik seç açık) | İmleç altındaki **en üst** katmanı seçer. Raster katmanda piksel saydamsa (alfa ≤ 10) alttaki katmana geçer. Kilitli (RAW, Temizlik) katmanlar seçilmez |
| **Ctrl+tık** | Otomatik seçi o an için tersine çevirir (kapalıyken tıklanan katmanı yakalar; açıkken seçili katmanı nereden tutarsan tut taşır) |
| **Sağ tık** | İmleç altındaki tüm katmanları listeler (en üstteki ilk); birine tıklamak onu seçer. Diğer araçlarda aynı liste sağ-tık menüsünde *Buradaki katmanlar* alt menüsündedir |
| Otomatik seç hedefi **Grup** | Katmanın en üstteki kullanıcı grubu seçilip taşınır |
| Boş alanda sürükle | Kesikli kutu; değdiği kilitsiz katmanlar seçilir (**Shift**: seçime ekler). Boşa tık seçimi bırakır |
| Sürükle | Seçili katman(lar) taşınır; **akıllı kılavuzlar**: taşınan seçimin sol/orta/sağ ve üst/orta/alt çizgileri sayfa kenarına ve ortasına, kılavuz çizgilerine, diğer katmanların kenar ve merkezlerine (balon merkezleri dahil) 6 ekran pikselinden mıknatıslanır; pembe çizgi gösterilir |
| Sürüklerken **Ctrl** | Mıknatıs geçici kapalı (1–2 px ince ayar) |
| **Shift**+sürükle | Yatay/dikey eksene kilit |
| **Alt**+sürükle | Seçili katmanlar (metin, raster, balon, grup) çoğaltılıp kopya taşınır; tek geri alma adımı |
| **Oklar / Shift+ok** | 1 / 10 px; 400 ms içindeki ardışık basışlar **tek** geçmiş kaydıdır |
| **Ctrl** basılı + başka katmanın üstüne gel | Seçili katmanla arasındaki mesafe pembe ölçü çizgileriyle (px) |
| *Dönüştürme denetimleri* | Seçili raster/balon katmanında 8 tutamaç sürekli görünür; tutamaçtan sürüklemek dönüştürmeyi başlatır |

### 6.2 Yama aracı (J)

Photoshop'un Patch aracı. Kaynak bölgenin **yüksek frekanslı dokusu** (çizgi, nokta, kumlanma) hedefin
**düşük frekanslı ışığına/rengine** matematiksel olarak kaynaştırılır.

1. **Kement çiz** (Shift ekle, Alt çıkar, Shift+Alt kesişim) — ya da önceden herhangi bir seçim yap.
2. İmleç seçimin içine girince taşıma okuna döner. **Seçimin içinden sürükle**: yamanın nereden/nereye geleceği
   canlı önizlenir (Shift: eksen kilidi, ipucu balonunda Δx/Δy).
3. Bırakınca kaynaştırılır; sonuç ayrı **"Yama"** katmanına yazılır (tahribatsız). **Seçim aktif kalır**: beğenmezsen
   Ctrl+Z yapıp hemen başka yöne sürükle.

| Ayar | Anlamı |
|---|---|
| **Kaynak** (varsayılan) | Hasarlı/SFX'li alanı seç, temiz dokunun üstüne sürükle: temiz doku seçili alana çekilir |
| **Hedef** | Temiz dokuyu seç, hasarlı alanın üstüne sürükle: seçili doku oraya damgalanır |
| **Normal (Poisson)** | Seçim içinde kaynağın gradyanı korunur, sınırda hedefe sabitlenir (Δf = div ∇g). Yalnız seçimin çevresi + 8 px çözülür (300×100 px yama ≈ 0,25 sn) |
| **Difüzyon 1–7** | 1: kaynağın tonu korunur, düzeltme yalnız kenarda (keskin s/b çizgiler); 7: tam yumuşak geçiş (webtoon gradyanları). Varsayılan 4 |
| **Saydam** | Karışık gradyan: alttaki çizgiler silinmeden doku eklenir |
| **İçeriğe duyarlı (LaMa dikiş)** | Poisson sonucu + dikişin ±2 px şeridi LaMa ile kaynaştırılır |
| **Kenar** | Çıktının kenar yumuşatması (0–4 px) |
| **Ton faz kilidi** | Seçimin dışındaki 16 px şeritte hedef ile kaynak arasında ±4 px **NCC** araması; ekran tonu noktaları hizalanır, çiftlenme/moiré olmaz |
| **Tüm katmanlar** | Görünen birleşimden (metinler hariç) örnekler; kapalıysa yalnız seçili raster katmandan |
| **Yeni katmana** | Kapalıysa sonuç seçili raster katmanına yazılır |

Siyah-beyaz bölgede tek kanal çözülür (griye kayma olmaz). Ölçüm (gradyan + ekran tonu zemin üzerinde 200×90 px
"BAM!" silme): dikişte ortalama fark Poisson + faz kilidi 1,3, faz kilidi kapalı 11,9, düz kopyalama 6,8.

### 6.3 Diğer araçların ayrıntıları

| Araç | Ek davranış |
|---|---|
| Seçim çerçevesi | Sürüklemeye başladıktan sonra **Shift** kare, **Alt** merkezden; **Space** basılıyken kutu kaydırılır. *Tek satır / tek sütun*: tıklanan satırı/sütunu 1 px seçer |
| Kement | **Manyetik**: çizdiğin yol 8 px içindeki en güçlü kenara yapışır. Çokgende **Backspace/Delete** son noktayı siler |
| Sihirli değnek | **Kenar yumuşatma**: yeni seçimin kenarı 1 px yumuşar. **Balon seç**: boşlukları (3 px) kapatarak balonun içini doldurur, sonra kenardan *Pay* kadar içeri çeker |
| Fırça | **Yumuşatma %0–100**: imleç ipe bağlı gibi gecikmeli izlenir (titreşimsiz çizgi); darbe sonunda imlece yetişir |
| Silgi | *Arka plan silgisi*: darbenin başladığı renge *tolerans* kadar yakın pikseller silinir (çizgiye dokunmadan zemin silmek). *Sihirli silgi*: tıklanan bitişik alanı tek seferde siler |
| Kova | **Boşluk kapat (px)**: çizgiler o kadar kalınlaştırılıp doldurulur, sonra dolgu çizgiye kadar geri büyütülür — açık uçlu balonlardan taşmaz |
| Damga | Fırça dairesinde kaynağın **hayalet önizlemesi**. *Hizalı* kapalıyken her darbe kaynak noktasından yeniden başlar |
| Damlalık | Örnek boyutu (nokta … 31×31 ortalama), *geçerli katman* seçilirse yalnız seçili raster |
| Balon / şekil | Sürüklerken Shift kare/daire, Alt merkezden, Space kaydır |

## 7. Metin

Metinler dizgiyle **birebir aynı çizicide** (`yerlesim.py`) çizilir; editörde gördüğün `TR_Onizleme` ile aynıdır.

### Metin aracı (T) — Photoshop nokta/alan metni gibi
- **Boş yere tıkla** → **nokta metin** (SFX, başlık): kutu metni izler, kesikli sarı çerçeve. Tutamaçları puntoyu ölçekler.
- **Boş yerde sürükle** → **alan metin kutusu** (paragraf): çizdiğin kutu (Shift kare, Alt merkezden, Space kaydır);
  metin hemen kutuya sığdırılır. Seçenek çubuğunda **Nokta → Alan / Alan → Nokta** dönüştürür.
- **Metne tıkla**: seçer ve **düzenleme kipine** girer (kalın sarı çerçeve). **Taşımaz** (taşımak için Ctrl ya da V).
- **Shift+tık**: metnin üstünde bile yeni metin açar.
- **Tuvalde yazma (imleç)**: düzenleme kipinde yazdığın doğrudan kutuya gider; yanıp sönen imleç ve mavi seçim
  çizicinin kendi harf konumlarıyla gösterilir (döndürülmüş metinde de). Kutunun içine **tıkla** = imleci oraya koy,
  **sürükle** = harf seç, **çift tık** = kelime, **üçlü tık** = tümü. Ok tuşları, Home/End, Ctrl+A/C/V/X, Enter (yeni satır)
  ve Türkçe klavye çalışır; **Ctrl+Z** editör geçmişini kullanır. Yeni metinde yer tutucu "METİN" seçili gelir, yazınca değişir.
  Sağ paneldeki yazı alanı da aynı metni düzenler.
- **Fontlar**: araç fontları (`fontlar/` klasörü) ve **bilgisayarda kurulu tüm fontlar** (Windows + kullanıcı fontları)
  otomatik listelenir (ilk taramadan sonra önbellekten, ~0,01 sn). Font düğmesine tıkla: arama kutusu, her ad kendi
  fontuyla görünür, ↑/↓ + Enter ile seçilir.
  - **★ Favoriler**: satırdaki ☆'a tıkla; favoriler listenin en üstünde ve seçenek çubuğunda tek tıklık düğmeler olarak
    durur (en fazla 8). Sağ tık › Araç › Yazı tipi menüsünde de üstte; oradan da favoriye eklenip çıkarılabilir.
  - **+ Font ekle…**: .ttf / .otf / .ttc seç; araç `fontlar/` klasörüne kopyalanır, hemen kullanılır (dizgi de görür).
    Bozuk dosya reddedilir. **↻ Yeniden tara**: editör açıkken yeni kurulan fontları bulur.
- Düzenleme kipinde **kutunun dışı**: imleç taşıma okuna döner; sürüklersen metin taşınır (Shift eksen kilidi),
  **tıklarsan düzenleme biter** (bir sonraki tık yeni metin açar). **Ctrl+Enter** ya da **Esc** de bitirir.
- Seçili metnin **sarı kutusu** (W×H) 8 tutamaçlıdır; metin döndürülmüş olsa da çalışır:

| Tutamak / bölge | Sürükle | Alt | Ctrl | Ek |
|---|---|---|---|---|
| Sol / sağ kenar | Yalnız genişlik → canlı yeniden sarma | Merkezden simetrik | — | Harfler ezilmez |
| Üst / alt kenar | Yalnız yükseklik | Merkezden simetrik | — | **Alt kenara çift tık**: yükseklik metne uyar |
| 4 köşe | Genişlik + yükseklik → canlı yeniden sarma (punto sabit) | Merkezden | **Kutu + punto birlikte ölçeklenir** | |
| Köşe dışı (8–24 px) | Merkez etrafında döndür | — | — | **Shift** 15°, ipucunda açı |
| Kırmızı **+** | Tıkla: kutu, metin seçtiğin puntoda sığana kadar aşağı uzar | | | |

- Kenar/köşe sürüklemek (Photoshop alan metni gibi) **puntoyu değiştirmez**: yalnız kutu büyür/küçülür ve satırlar
  Türkçe hecelemeyle yeni genişliğe göre yeniden akar. Metin kutuya sığmazsa kırmızı **+** çıkar (tıkla: kutu uzar).
  Yazıyı büyütüp küçültmek için **Taşı aracının** köşe tutamaçlarını ya da metin aracında **Ctrl+köşe**yi kullan;
  puntoyu kutuya otomatik uydurmak istersen panelde **Kutuya sığdır**.
- Kısayollar (metin aracında, yazı kutusu dışında): **Alt+↑/↓** satır aralığı ±0,05; **Ctrl+Shift+> / <** punto ±2.

### Taşı aracı (V) ile metin
- Tıkla-sürükle taşır; pembe **akıllı kılavuzlar** sayfa ortasına, kılavuz çizgilerine ve diğer metinlerin
  merkezlerine mıknatıslar. **Shift** yatay/dikey kilitler. **Oklar** 1 px, **Shift+ok** 10 px.
- Köşe tutamaçları **orantılı ölçekler** (punto büyür/küçülür), köşe dışından **döndürür** (Shift: 15°).
- **Alt+sürükle** kopyasını taşır.

### Özellikler paneli (metin seçiliyken)
| Alan | Not |
|---|---|
| Yazı kutusu | Satırları Enter ile böl |
| Eksik glif uyarısı | Seçili fontta olmayan karakterler (ör. Anime Ace'te "—") |
| Hazır ayar | *Diyalog, Bağırma, Düşünce, Anlatı kutusu, SFX* + **＋** ile kendi ayarını kaydet (font, punto, renk, kontur, satır aralığı, efektler) |
| ⤢ Kutuya sığdır | Puntoyu ve satırları kutuya göre ayarlar (dizgiyle aynı kural; biraz büyütebilir de) |
| ◇ Dengeli satır | Satırları kutu genişliğinde dengeli (elmas) böler |
| Kutu G / Y | Kutunun genişliği / yüksekliği |
| Font, Boyut, Satır | Satır = satır aralığı çarpanı |
| Dolgu, Kontur, Kontur kalınlığı | Kontur, dizgideki gibi puntoya oranla (%) |
| Açı, X, Y | Açı derece; X/Y metnin merkezi |
| AA · ↔ Ortala · ⇄ Renk | Türkçe büyük harf (i→İ), sayfada yatay ortala, dolgu↔kontur renklerini değiştir |
| fx Efektler | Ek konturlar, gölge, ışıma… (bölüm 9) |

## 8. Dönüştürme, çoklu seçim, hizalama

- **Ctrl+T** (Serbest dönüştür) seçili katman(lar) için: raster, metin, balon, gruplar.
  - Köşe: orantılı ölçek (**Shift** serbest), **Alt** merkezden; kenar: tek eksen; **Ctrl+kenar**: eğ.
  - Köşe dışı: döndür (**Shift** 15°); ortadaki ⊕ pivot sürüklenebilir; **Alt+tık** bir tutamağa: pivot o
    referans noktasına (9 nokta: 8 tutamak + merkez).
  - **Ctrl+köşe**: serbest bozma (Distort) — tek köşe bağımsız. **Ctrl+Alt+Shift+köşe**: perspektif — aynı kenardaki
    komşu köşe ters yönde. Dörtgenden homografi çözülür, 24×24 üçgen ağla çizilir. *Yalnız raster katmanlarda.*
  - **Bükme (Warp)**: seçenek çubuğundan Kavis, Kemer, Şişkin, Bayrak, Dalga, Yükselen, Burgu ve *Bükme %*
    (−100…100); bükme ağı tuvalde çizilir. Bozma ile birlikte kullanılabilir. *Yalnız raster katmanlarda.*
  - **Enter** uygula, **Esc** vazgeç. Seçenek çubuğunda *Uygula / Vazgeç*.
  - Metinler dönüştürülünce punto ve açı olarak saklanır (bulanıklaşmaz, yeniden çizilir).
- **Çoklu seçim**: Katmanlar'da Shift/Ctrl+tık, tuvalde Shift+tık; **Ctrl+Alt+A** sayfadaki bütün metinler.
- **Hizala** (Taşı aracının çubuğu): sol/orta/sağ/üst/orta/alt. Tek katman sayfaya, çoklu seçim seçimin sınırına göre.
- **Dağıt**: 3+ katmanı yatay/dikey eşit aralıkla.

## 9. Katman efektleri (fx)

Özellikler › **fx Efektler › + Ekle**. Raster, metin ve balon katmanlarında çalışır; üst üste sınırsız eklenebilir.

| Efekt | Ayarlar | Not |
|---|---|---|
| **Kontur** | Renk, kalınlık, konum (dışta/ortada/içte), opaklık | Kesin mesafe dönüşümüyle; köşeler yuvarlak. Birden çok dış kontur = SFX'teki çift kontur |
| **Gölge** | Renk, boyut, açı, mesafe, opaklık | |
| **İç gölge** | aynı | İçeriğe kırpılı |
| **Dış ışıma** | Renk, boyut, yayılma, opaklık | |
| **Renk kaplama** | Renk, opaklık | |

- Efektler varken **Dolgu** yalnız içeriği saydamlaştırır (efektler kalır) — "içi boş konturlu yazı" için Dolgu %0.
- ⧉ kopyala / 📋 seçili katmanlara yapıştır.
- PSD'ye Photoshop efekti olarak yazılır; `.tdz`'de saklanır.

## 10. Seçimler

| İş | Nasıl |
|---|---|
| Yeni / ekle / çıkar / kesişim | tık-sürükle / **Shift** / **Alt** / **Shift+Alt** |
| Kare/daire, merkezden, kaydır | Sürüklerken **Shift** / **Alt** / **Space** |
| Tek satır / tek sütun | Seçim çerçevesinin biçimi |
| Çokgen kement | Tık tık; ilk noktaya tıkla ya da **Enter** ile kapat, **Backspace** son nokta, **Esc** vazgeç |
| Manyetik kement | Kement modu *Manyetik*: yol kenarlara yapışır |
| Balon seç | Sihirli değnek › *Balon seç* + *Pay* |
| Renk aralığı | *Seç › Renk aralığı*: mürekkep (koyu çizgiler), zemin (açık), ön renk |
| Kenarlık / pürüzsüzleştir | *Seç* menüsü |
| Seçim çizgilerini gizle | **Ctrl+H** |
| Tümü / kaldır / yeniden seç / ters | **Ctrl+A** / **Ctrl+D** / **Ctrl+Shift+D** / **Ctrl+Shift+I** |
| Yumuşat / genişlet / daralt | **Shift+F6** / *Seç* menüsü |
| Quick Mask | **Q**: kırmızı örtü; beyaz fırça seçime ekler, siyah/silgi çıkarır; Q ile çık |
| Seçimden katman | **Ctrl+J** |
| Doldur / sil | **Alt+Backspace** ön renk, **Ctrl+Backspace** arka renk, **Delete** seçili pikselleri sil |
| İçeriğe duyarlı dolgu | **Shift+F5** (LaMa, ayrı katman) |
| Üretken dolgu | **Ctrl+Shift+F** (FLUX, istemli) |

Seçim sayfaya özeldir; başka sayfada seçim yapınca eskisi bırakılır.

## 11. Ayar katmanları

*Katman › Yeni ayar katmanı*. Altındaki bütün katmanlara uygulanır; yalnız bir katmana uygulamak için ayar
katmanını onun üstüne koyup **Ctrl+Alt+G** (kırpma). Seçim varken oluşturulursa maskesi seçim olur.

| Ayar | Parametreler |
|---|---|
| Seviyeler (Levels) | Giriş siyah, gama, giriş beyaz, çıkış siyah, çıkış beyaz |
| Eğriler (Curves) | Eğri düzenleyici: tık nokta ekle/sürükle, çift tık sil |
| Parlaklık/Kontrast | Parlaklık −150…150, kontrast −50…100 |
| Ton/Doygunluk | Ton ±180°, doygunluk ±100, açıklık ±100 |
| Siyah-Beyaz | — |
| Eşik (Threshold) | Eşik 1…255 |
| Posterize | Seviye 2…255 |
| Ters çevir | — |

## 12. Filtreler

*Filtre* menüsü; seçili raster katmana (seçim varsa yalnız seçime) uygulanır. Pencerede **canlı önizleme** vardır;
*Uygula* geçmişe yazar, *Vazgeç* geri alır. Hesaplama yerel servisteki OpenCV ile yapılır.

| Grup | Filtre | Parametreler | Kullanım |
|---|---|---|---|
| Bulanıklaştır | Gauss | Yarıçap | Genel yumuşatma |
| | Hareket bulanıklığı | Açı, mesafe | Hız efekti |
| | Yüzey bulanıklığı | Yarıçap, eşik | Kenarı koruyarak düzleştirme |
| Keskinleştir | Keskinlik maskesi | Miktar, yarıçap, eşik | Yumuşak raw'ı netleştirme |
| | Yüksek geçiren | Yarıçap | Detay katmanı |
| Gürültü | Gürültü azalt | Güç | JPEG/tarama gürültüsü |
| | Medyan, Toz ve çizik | Yarıçap (+eşik) | Nokta lekeler |
| | Gürültü ekle | Miktar | Doku eşleme |
| Raw restorasyon | **Sararmayı gider / kağıdı beyazlat** | Güç, beyaz noktası | Sararmış tarama |
| | **De-Screen / Moiré (FFT)** | Kesim, çizgi koruma | Tarama rasteri/moiré |
| | **Çizgiyi çıkar** | Eşik, yumuşaklık | Lineart'ı saydam katmana ayırma |
| | Otomatik seviye | Kırpma | Siyah/beyaz noktası |
| Eklenti | Screentone (örnek) | Nokta aralığı, açı | Gri tonu nokta desenine |

## 13. Balon / şekil katmanları

**U** aracıyla sürükle (Shift: kare/daire). Yeni balonlar **Metinler grubunun altına** eklenir (yazı üstte kalır).

| Tür | Kullanım |
|---|---|
| Oval balon | Normal konuşma |
| Anlatı kutusu | Dikdörtgen |
| Yuvarlak kutu | Köşe yarıçapı ayarlı |
| Düşünce balonu | Bulut kenarlı |
| Bağırma balonu | Dikenli kenarlı |

Özellikler: dolgu ve kontur (aç/kapat + renk), kalınlık, köşe, genişlik/yükseklik, **kuyruk** (aç → sarı ucu
tuvalde sürükle, kuyruk eni). Balonlar efekt alır, Taşı ve Ctrl+T ile taşınır/ölçeklenir; PSD'ye raster olarak gider.

## 14. Yapay zekâ

| Özellik | Yer | Model | Sonuç |
|---|---|---|---|
| **Nokta onarma** | J aracı | LaMa (yoksa OpenCV) | Boyadığın yer dolar, "AI onarım" katmanına |
| **İçeriğe duyarlı dolgu** | Shift+F5 | LaMa | Seçim dolar, ayrı katman |
| **Balon temizle** | K aracı | Görüntü işleme | Kapalı balonun içi balon rengiyle, "Balon temizliği" katmanına. Açık balonda taşmamak için reddeder |
| **Qwen: kalan yazıyı bul** | AI menüsü | Qwen3-VL (Ollama) | Temizlenmiş sayfada unutulan yazılar seçime çevrilir |
| **Qwen: bul ve AI ile sil** | AI menüsü | Qwen3-VL + LaMa | Bulunanlar silinir, ayrı katman |
| **Qwen: sayfa kontrolü** | AI menüsü | Qwen3-VL | Çevrilmemiş yazı, taşma, çakışma, okunmazlık, temizlik izi listesi; *Göster* ile yere gider |
| **Üretken dolgu** | Ctrl+Shift+F | FLUX 3 Image Klein | Aşağıda |

Notlar:
- Qwen uzun webtoon sayfalarını üst üste binen pencerelerle tarar; pencere başına ~10 sn. Sonuçları öneri olarak gör.
- Bütün AI sonuçları **ayrı katmanlardadır**: beğenmezsen gizle, sil ya da maskele.

## Üretken dolgu (FLUX)

**Seç → AI › Üretken dolgu (Ctrl+Shift+F) → istem → Üret → varyasyonlardan birine tıkla.**

1. **Seçim** (M/L/W): değiştirilecek alanı hedefe yakın seç (yazının çevresi, SFX'in kendisi…).
2. **İstem**: hazır istemlerden birini seç ya da İngilizce yaz:
   - *Seçimdeki yazıyı sil* · *Balonu boşalt* · *SFX'i sil, çizimi tamamla* · *Arka planı tamamla* · *Çizgiyi onar* · *Serbest*
3. **Varyasyon** sayısı 1-4. **Önce LaMa ile temizle** (yazı/SFX/arka plan istemlerinde varsayılan açık; *Çizgiyi onar* ve *Serbest*'te kapalı). **Üret**.
4. Küçük resimlerden birine tıkla → "AI üretim" katmanına konur. Başka birine tıklamak katmanı değiştirir
   (geri alınabilir). Fareyle üstüne gelince **sapma** değeri görünür (düşük = sahneye sadık).

Arka planda olanlar:
- **Önce LaMa ile temizle** açıksa seçim (3 px genişletilerek) LaMa ile temizlenir ve model yazıyı hiç görmez;
  isteme "temizlenmiş bulanık yamayı çevreye uydurarak yeniden çiz" eki gelir. Model seçim maskesini almadığı için
  bu olmadan neyin yazı olduğuna kendisi karar verir: düz yazıda sorun olmaz, çizime gömülü SFX'te ya silmez ya da
  arkadaki karakterleri yeniden çizer. (Ölçüm: SFX seçiminde koyu mürekkep %13,2 → eski yöntem %13–14, yeni %1,5.)
- Seçimin çevresi (yarı boyu kadar, en fazla 384 px pay) en fazla ~1 MP'lik bir görüntüye ölçeklenip modele gönderilir.
- Her isteme "başka hiçbir şeyi değiştirme, kompozisyon piksel piksel aynı kalsın" eki eklenir.
- Her sonucun **seçim dışındaki değişimi ölçülür**; sahneyi baştan çizen sonuçlar elenir ve yerine yenisi üretilir
  (en fazla adet×2+2 deneme). Sonuçlar en sadıktan başlayarak sıralanır.
- Sonuç seçime kırpılır, kenarı 1,5 px yumuşatılır, tonu seçimin hemen dışındaki piksellere eşitlenir.
- ComfyUI ilk üretimde başlatılır (~20 sn), sonra varyasyon başına ~2-3 sn; editör kapanınca kapatılır.

İpuçları:
- İstem kısa ve hedefli olsun: "Erase only the lettering…" gibi. "Bütün yazıları sil" gibi genel istemler sahneyi
  yeniden çizdirmeye daha yatkındır (editör bunları eler ama deneme sayısı artar).
- Model **Türkçe harf yazamaz**: SFX/tabela çevirisinde önce yazıyı FLUX ile sil, Türkçeyi metin aracıyla koy.
- Seçim ne kadar küçükse model o kadar yüksek çözünürlükte çalışır.

### Sayfayı AI ile düzenle (bütün sayfa)

**AI › Sayfayı AI ile düzenle (Ctrl+Alt+F)** ya da tuvalde sağ tık. Seçim gerekmez: açık sayfanın **tamamı** istemle
birlikte FLUX'a gider, sonuç ayrı **"AI sayfa: …"** katmanına konur (sayfa bozulmaz; Ctrl+Z ya da katmanı sil).

- Hazır istemler: *Bütün yazıları sil* · *Balonları boşalt* · *Renklendir* · *Netleştir / kaliteyi artır* · *Arka planı temizle* · *Serbest*
  (kendi istemin; İngilizce en iyi sonucu verir).
- **Dilim dilim (tam çözünürlük)**: sayfa üst üste binen şeritlerle (≈ genişlik × 1,5) gönderilir, birleşim yerleri
  yumuşak geçişle harmanlanır. Uzun webtoon sayfası için önerilir (800×3461 sayfa: 4 dilim, ilk çalıştırmada model
  yüklemesiyle ~3 dk). Dilimler ayrı işlendiği için "renklendir" gibi bütün sayfayı ilgilendiren isteklerde dilimler
  arasında ton farkı olabilir.
- **Tek parça**: bütün sayfa ~1 MP'ye küçültülüp bir kerede gönderilir — hızlı (~10 sn) ve sayfa bütünlüğü iyi, ama
  uzun sayfada çözünürlük çok düşer; model istenenden fazlasını da değiştirebilir.
- **Metin katmanlarını da gönder** kapalıyken metinler modele gitmez ve sonucun üstünde düzenlenebilir kalır; açıksa
  sonuç katmanı en üste konur.
- Sonuçtan sonra **Önceyi göster / Sonucu göster** ile karşılaştır; **İptal** o anki dilim bitince durdurur.
- AI pencereleri (Üretken dolgu, Sayfayı AI ile düzenle) ve filtre önizlemesi **tuvali kilitlemez**: pencere açıkken
  tekerlekle yakınlaştırıp sayfada gezerek sonucu onaylamadan inceleyebilirsin; pencereyi başlığından sürükleyerek kenara al.

## Ek araçlar (Photoshop'tan)

| Araç | Nerede | Ne yapar |
|---|---|---|
| **Bul ve değiştir** | Düzen › Bul ve değiştir · **Ctrl+F** | Bütün bölümün (ya da bu sayfanın) metinlerinde arar. Satır sonu ve heceleme tiresiyle bölünmüş kelimeleri de bulur ("webtoonlar neden" → `WEBTOONLAR
NEDEN`), Türkçe büyük/küçük harf doğru (İ/i, I/ı). Büyük/küçük harf, tam kelime; **Büyük harfe uydur** açıkken BÜYÜK HARF metne yazılan da büyük harfe çevrilir. Sonuç listesine tıkla → o sayfaya gider, eşleşme seçili düzenleme açılır. Değiştir / Tümünü değiştir alan metnini kutuya yeniden akıtır; her metin ayrı geri alınır. İlk arama sayfaları bir kez okur (76 sayfa ~5 sn), sonrakiler anında. |
| **Not aracı** | Araç çubuğu · **N** · Düzen › Notlar (**Ctrl+Alt+N**) | Sayfaya yapışkan not bırak (çevirmen/editör/redaktör). Boş yere tık: yeni not; nota tık: aç, sürükle: taşı. "Çözüldü" işareti, Sil. Notlar listesinde bütün bölümün notları; tıkla → sayfaya gider. Bölüm klasöründe `tr_notlar.json` (ekip paylaşabilir); dışa aktarıma girmez. Görünüm › Notları göster. |
| **Renk örnekleri** | Sağ panel | Kayıtlı renkler + son kullanılan 12 renk. Tık: ön renk (metin seçiliyse metnin rengi de olur), Ctrl+tık: arka renk, Alt+tık: örneği sil, ＋: ön rengi ekle, ↺: varsayılanlar. |
| **Katman araması** | Katmanlar paneli üstü | Ada ya da metin içeriğine göre ara, türe göre süz (Metin/Piksel/Şekil/Ayar/Grup); kapalı grupların içine de bakar. Esc temizler. |

## Dizgi akışı araçları (InDesign / TyperTools benzeri)

- **Stil damlalığı** — Damlalık aracında *Örnek: metin stili*: metne tıkla → görünüşü (font, punto, renk, kontur, aralık, ölçek, bükme) alınır; Alt+tık ya da *Seçili metinlere uygula* başka metne uygular. Metnin kendisi değişmez.
- **Balona tıkla → metin kutusu** — Metin aracında balonun içine **Alt+tık**: balon sınırı bulunur, içine oturan alan metni açılır. Oval balonda satırlar balon şeklinde kırılır, dikdörtgen kutuda düz.
- **Metin stilleri (bölüm geneli)** — sağ sütunda *Metin stilleri*: ＋ seçili metinden stil yapar (Konuşma, Bağırma, Düşünce, Anlatıcı, Fısıltı, SFX). Stile tıklamak seçili metinlere uygular ve bağlar; ⟳ stili güncelleyince bölümdeki bağlı bütün metinler değişir. `<bölüm>/tr_metin_stilleri.json`'a yazılır.
- **Aralık + yatay/dikey ölçek, satır şekli, bükme** — Özellikler panelinde *Aralık* (tracking), *Yatay % / Dikey %*, *Satırlar: dikdörtgen / balon şekli (oval)* ve tahribatsız *Bükme* (kavis, kemer, şişkin, bayrak, dalga, yükselen, burgu). Varsayılanlar dizgiyle piksel piksel aynıdır. PSD'ye Photoshop'un tracking/ölçek alanları ve kendi metin bükmesi (Warp Text) olarak gider; metin düzenlenebilir kalır.
- **Çeviri akışı** — sağ sütunda *Çeviri akışı*: 📄 ile `.txt`/`.docx` aç ya da 📋 ile panodan yükle. "Sayfa 3", "#3", "003.jpg" satırları sayfaları ayırır; "1." / "2)" / "-" numaraları atılır. *▶ Tıkla-yerleştir* açıkken metin aracıyla balonlara sırayla tıkla: her tık sıradaki satırı balona oturtup kutuya sığdırır. `(düşünce)`, `[anlatıcı]`, `{SFX}` / `SFX:`, `<fısıltı>`, `!!` bağırma → bölümde o adda stil varsa uygulanır. Her yerleştirme tek Ctrl+Z; geri alınan satır yeniden sıraya girer. Listede satıra tıklamak sırayı değiştirir, sağ tık "yeniden yerleştirilecek" sayar.
- **Degrade / desen kaplama (fx)** — Efektler'e *Degrade kaplama* (iki renk, açı) ve *Desen kaplama* (nokta tonu, çizgi, çapraz tarama, kareli; hücre boyu, açı). PSD'de degrade Photoshop **Gradient Overlay** olarak, desen ise metnin üstüne **kırpılmış "Desen" katmanı** olarak gelir.
- **FLUX dilim ton eşitleme** — Sayfayı AI ile düzenle dilim modunda dilimler arasındaki ton farkı örtüşme bandından ölçülüp eşitlenir (dikiş yeri görünmez).

### Dosya açma
- **Dosya › CBZ / ZIP arşivi aç…** — arşiv yanındaki aynı adlı klasöre çıkarılır (alt klasörler düzleşir) ve bölüm olarak açılır. Klasör zaten varsa yeniden çıkarılmaz.
- **Dosya › PSD içe aktar (açık sayfaya katman olarak)…** — PSD'nin katmanları "PSD: ad" grubu olarak Metinler'in altına eklenir: resimler raster, metinler düzenlenebilir metin (font PostScript adından eşlenir; punto, renk, satır aralığı, açı, tracking, ölçek, bükme, dış kontur), gruplar grup, katman maskeleri maske. Ayar katmanları ve diğer efektler atlanır. Tek Ctrl+Z ile geri alınır.
- **Dosya › Bölüm metinlerini .txt olarak dışa ver** — bütün sayfaların metinleri okuma sırasıyla (yukarıdan aşağı, aynı hizada soldan sağa), "Sayfa N (dosya.jpg)" başlıklarıyla yazılır; stilli metinler parantezle işaretlenir ((düşünce), [anlatıcı], {SFX}, <fısıltı>). Redaksiyon için; düzeltilmiş dosya Çeviri akışına geri yüklenebilir (sayfalar dosya adından eşlenir).

### Bölüm tutarlılık denetimi (AI menüsü)
Kaydedilmiş hali tarayan servis denetimine (glif, taşma, kenar, aykırı punto) ek olarak açık halden: **boş metin** (PSD'de ⚠ olur), **küçük punto** (< 12 px), **çevrilmemiş?** (İngilizce sık kelimeler; yüklenmemiş sayfalarda metin özetinden), **stil sapması** (stile bağlı metnin fontu/rengi/konturu stilden farklı), **üst üste** (aynı sayfada %30'dan fazla örtüşen metinler). Her satırda *Git*.

## 16. Otomasyon

| Özellik | Yer | Açıklama |
|---|---|---|
| **Bölüm tutarlılık denetimi** | AI menüsü | Kaydedilmiş metinleri tarar: eksik glif, kutudan taşma, sayfa kenarı, aynı fontta aykırı punto. *Git* ve *Sığdır* düğmeleri |
| **Toplu işlem** | AI menüsü | Filtre zincirini (ör. sararmayı gider → oto seviye) sayfa aralığındaki **Temizlik** katmanlarına uygular; durdurulabilir, geri alınabilir |
| **Sayfadaki metinleri sığdır** | AI menüsü | Görünür bütün metinler kutularına |
| **Kısayol yöneticisi** | Düzen menüsü | Araç tuşlarını değiştir; kalıcı |
| **Eklentiler** | Düzen › Eklentiler | Bölüm 19 |

## 17. Geçmiş ve anlık görüntüler

- Bütün bölüm için tek geçmiş (300 adım / 1,5 GB); her kayıt hangi sayfada olduğunu gösterir.
- **Ctrl+Z** geri, **Ctrl+Shift+Z** / **Ctrl+Y** yinele; Geçmiş paneline tıklayınca o adıma gider.
- Kaydırıcı sürüklemeleri ve art arda aynı alan değişiklikleri tek kayıtta birleşir.
- 📷 **Anlık görüntü**: aktif sayfanın bütün katmanlarının kopyası; tıklayınca o hale dönülür (o da geri alınabilir).
- Fırça kayıtları yalnız değişen 256 px'lik kareleri saklar.

## 18. Dışa aktarma

| Menü | Çıktı |
|---|---|
| Dosya › Kaydet (Ctrl+S) | Bölüm 4'teki dosyalar |
| Dosya › Bütün yüklü sayfaları kaydet | Değişmemiş olanlar dahil |
| Dosya › Sayfayı dışa aktar | PNG / JPEG / WEBP / TIFF; JPEG/WEBP'te kalite ve **hedef KB** (kalite otomatik düşürülür) |
| **Dosya › Dışa aktar… (Ctrl+Shift+E)** | **Bütün çıktılar tek pencerede**: PSD (katmanlı) · JPG · PNG · WEBP · TIFF · Webtoon dilimleri; **Bu sayfa / Bütün sayfalar / Aralık** (ör. `3-7, 10, 12-`); JPG/WEBP kalite ve hedef KB, ölçek %, **metinsiz** (yalnız temizlenmiş sayfa); PSD için Photoshop güncelleme seçeneği; klasör seçilebilir (varsayılan `TR_Disa\` ya da `PSD_TR\`), dosya adı = sayfa adı; ayarlar hatırlanır; İptal |
| Dosya › Sayfayı / Bölümü PSD olarak dışa aktar | `PSD_TR\<sayfa>.psd`: katman ağacı, maskeler, kırpma, modlar, opaklık/dolgu, **düzenlenebilir metin katmanları** (PostScript font adlarıyla, efektler Photoshop efekti olarak), ayar katmanları Photoshop ayar katmanı olarak, balonlar raster |
| Dosya › Webtoon dilimleyerek dışa aktar | `TR_Dilimler\001.jpg…`: bütün bölüm alt alta, hedef yükseklik ±%25 içinde **en sade satırdan** kesilir, **hiçbir metin bölünmez**; kaynak kaydedilmiş `TR_Onizleme` |

PSD notları:
- Metinler Photoshop'a **paragraf (kutu) metni** olarak gider: kutu editördeki kutu kadardır, kenarlarından tutulup
  boyutlanır, yazı değişince kutunun içinde kendiliğinden yeniden akar. Alan metinlerinde editörün satır kırılımları
  yumuşaktır (Photoshop yeniden sarar); nokta metinlerinde (SFX) elle bölünmüş satırlar korunur. Boş metin katmanı
  boş katman olarak yazılır.
- Dışa aktarılan metin katmanlarında Photoshop'un kendi çizim verisi yoktur; Photoshop onları güncellemeden ⚠ gösterir.
  **Dosya › PSD sonrası Photoshop'ta metinleri güncelle** açıkken (varsayılan) ve Photoshop kuruluysa editör dışa
  aktarımdan sonra her PSD'yi arka planda Photoshop'ta açar, metin katmanlarını yeniden çizdirir, kaydedip kapatır.
  Photoshop'ta zaten açık olan PSD'ye dokunulmaz; Photoshop bir dosyada kendi hata penceresini açarsa adım 90 sn sonra
  durur. Kapalıysa PSD'yi açarken Photoshop'un sorduğu **Güncelle**'ye basın.
- Photoshop metinleri kendi motoruyla çizer; satır aralığı ve konumda çok küçük farklar olabilir.

## 19. Eklentiler

Klasörler: `editor\eklentiler\` (paketle gelenler) ve `%APPDATA%\tr-dizgi-editor\eklentiler\` (senin eklediklerin).
Açılışta yüklenir; durum: *Düzen › Eklentiler*.

```js
// benim_eklentim.js — ES modülü
export default function (api) {
  // Filtre menüsüne (önizlemeli) filtre ekler; uygula ImageData alır ve döndürür
  api.filtreEkle({
    id: 'ters', ad: 'Ters çevir (eklenti)',
    param: [['guc', 'Güç %', 0, 100, 100, 1]],          // [anahtar, ad, min, max, varsayılan, adım]
    uygula(d, p) {
      for (let i = 0; i < d.data.length; i += 4)
        for (let c = 0; c < 3; c++) d.data[i + c] += (255 - 2 * d.data[i + c]) * p.guc / 100;
      return d;
    },
  });
  // AI menüsüne komut ekler; api.ed editör nesnesidir
  api.komutEkle({ ad: 'Sayfanın metinlerini say', calistir(ed) { ed.durum(`${ed.aktif?.metinKatmanlari().length ?? 0} metin`); } });
}
```

Örnek: `editor\eklentiler\ornek_eklenti.js` (screentone filtresi, büyük harf komutu).

## 20. Bütün kısayollar

Uygulama içinde **F1** de gösterir.

| Grup | Kısayol | İş |
|---|---|---|
| Araçlar | V · M · L · W · B · E · G · S · J · Y · K · I · T · U · H · Z · R | Taşı · Seçim · Kement · Sihirli değnek · Fırça · Silgi · Kova · Damga · Yama ↔ Nokta onarma · Geçmiş fırçası · Balon temizle · Damlalık · Metin · Balon · El · Yakınlaştır · Döndür |
| Geçici | Space / Ctrl / Alt | El / Taşı / Damlalık (fırçada) |
| Fırça | [ ] · Shift+[ ] · 1…0 · Shift+tık · Alt+sağ sürükle | Boyut · Sertlik · Opaklık · Düz çizgi · Tuvalde boyut/sertlik |
| Renk | X · D | Değiştir · Siyah/beyaz |
| Görünüm | Alt/Ctrl+tekerlek · Ctrl+0 · Ctrl+Shift+0 · Ctrl+1 · Ctrl++/- · Esc | Yakınlaştır · Genişliğe · Sayfaya · %100 · Adım · Döndürmeyi sıfırla |
| | H basılı+tık · O · Shift+O · \ | Kuşbakışı · RAW · Önce/Sonra ayırıcı · Maske önizlemesi |
| | Ctrl+R · Ctrl+; · Ctrl+' · Tab · F11 | Cetvel · Kılavuz · Izgara · Panelleri gizle · Tam ekran |
| Sayfa | PgUp/PgDn · Home/End | Önceki/sonraki · İlk/son |
| Dosya | Ctrl+O · Ctrl+S | Aç · Kaydet |
| Geçmiş | Ctrl+Z · Ctrl+Shift+Z / Ctrl+Y | Geri · Yinele |
| Katman | Ctrl+Shift+N · Ctrl+J · Ctrl+G · Ctrl+Shift+G · Ctrl+Alt+G · Ctrl+E · Ctrl+[ ] · Ctrl+Shift+[ ] · Delete | Yeni · Çoğalt (seçim varsa seçimden) · Grupla · Çöz · Kırpma · Aşağı birleştir · Sıra · En uca · Sil |
| Dönüştür | Ctrl+T · Enter · Esc · Shift / Alt / Ctrl+kenar | Başlat · Uygula · Vazgeç · Serbest / Merkezden / Eğ |
| | Ctrl+köşe · Ctrl+Alt+Shift+köşe · Alt+tık tutamak | Serbest bozma · Perspektif · Pivotu oraya al |
| Taşıma | Oklar · Shift+ok · Alt+sürükle · Shift+tık | 1 px · 10 px · Kopyala · Çoklu seçim |
| | Ctrl+tık · sürüklerken Ctrl · Ctrl+üzerine gel · boşta sürükle | Otomatik seçi çevir · Mıknatıssız · Mesafe ölç · Kutuyla katman seç |
| Seçim | Ctrl+A · Ctrl+D · Ctrl+Shift+D · Ctrl+Shift+I · Q · Shift+F6 · Ctrl+H | Tümü · Kaldır · Yeniden · Ters · Quick Mask · Yumuşat · Çizgileri gizle |
| | Sürüklerken Shift / Alt / Space · Backspace (çokgen) | Kare · Merkezden · Kaydır · Son noktayı sil |
| | Alt+Backspace · Ctrl+Backspace · Delete | Ön renkle · Arka renkle doldur · Seçili pikselleri sil |
| Metin | Ctrl+Alt+A | Sayfadaki bütün metinleri seç |
| | tık · sürükle · Shift+tık · Ctrl+köşe · köşe dışı | Nokta metin · Alan metin · Üstüne yeni metin · Kutu+punto ölçek · Döndür |
| | Alt+↑/↓ · Ctrl+Shift+> / < · Ctrl+Enter / Esc · alt kenara çift tık | Satır aralığı · Punto ±2 · Onayla · Yüksekliği uydur |
| AI | Shift+F5 · Ctrl+Shift+F | İçeriğe duyarlı dolgu · Üretken dolgu |
| Yardım | F1 · F12 | Kısayollar · Geliştirici araçları |

## 21. Bilinen sınırlar

- Serbest bozma, perspektif ve bükme yalnız raster katmanlarda (metin ve balon katmanları afin dönüşür).
  Özel ağ (3×3–5×5 nokta sürükleme) ve Puppet Warp yok; hazır bükmeler var.
- Yol üzerinde metin, şekle göre metin, harf aralığı/kerning, hizalama (sola/sağa) ayarı yok — metin çizimi
  dizgiyle birebir aynı kalsın diye (çizici dizginin `yerlesim.py`'si). Bu yüzden Alt+←/→ (tracking) ve
  Ctrl+Shift+L/C/R yok.
- Kalem (Pen) aracı, Liquify, akıllı nesne, Dodge/Burn/Smudge yok.
- PSD **içe** aktarma, CBZ açma yok (dışa aktarma var).
- Balon temizleme yalnız kapalı balonlarda çalışır.
- Tutarlılık denetçisi kaydedilmiş hali tarar.
- Üretken dolgu Türkçe harf yazamaz; maske almaz (editör LaMa ön temizlemesi ve sonucu seçime kırparak bunu telafi eder). Ön temizlemeli dolguda ekran tonu noktaları bazen düz griye yakın çıkar.
