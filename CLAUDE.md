# osmanli-arsiv

Her zaman Türkçe yaz.

Tez bağlamı ve kişisel notlar `CLAUDE.local.md` dosyasında (git'e girmez).

Repo, SALT ziyaret raporu sitesidir ve kökten olduğu gibi yayınlanır; derleme adımı, `package.json` ya da paket yok. Canlı adres: https://osmanli-arsiv.vercel.app/

Eski React/Vite arşiv araştırma aracı `eski-uygulama` dalında saklanıyor. O dal yalnızca arşivdir: `main`'e geri birleştirme, istenmedikçe üzerinde çalışma.

## SALT rapor sitesi

Sayfa tek dosya: kökteki `index.html`. Fotoğraflar `img/` altında, arşiv haritasının verisi `arsiv.json`'da (`index.html` bunu göreli yolla `fetch` eder; yolları göreli tut).

### Yayın (Vercel)

- Ayarlar `vercel.json`'da: framework yok, kurulum ve derleme komutu boş, çıktı klasörü kök (`.`).
- Eski adres `/salt-2026-12/` (ve `/salt-2026-12/index.html`, `/salt-2026-12/img/...`) `vercel.json`'daki yönlendirmelerle köke gider; hash (`#defterler` gibi) tarayıcıda korunur. Danışmana gönderilen bağlantı bu adres; yönlendirmeleri silme.
- Site arama motorlarına kapalı: `index.html`'deki `<meta name="robots" content="noindex, nofollow">` ve `vercel.json`'da bütün yollar için `X-Robots-Tag: noindex, nofollow` başlığı. İkisini de kaldırma.
- `.vercelignore` Markdown notlarını yayından çıkarır. Köke yeni bir yardımcı dosya eklersen yayınlanmaması gerekiyorsa oraya da yaz.

- Her fotoğrafın iki sürümü var: `X.jpg` (büyük) ve `X_t.jpg` (küçük resim). Büyük sürümün uzun kenarı en çok 2400 px, küçüğün 520 px.
- Bazı sayfaların üçüncü bir keskin sürümü var: `X_b.jpg` (uzun kenarı 5000 px, kalite ~80). Görüntüleyici bunu yalnızca yakınlaştırınca yükler. Hangi sayfalarda olduğu script içindeki `BIG` kümesinde yazılı; yeni `_b` dosyası eklersen oraya da ekle.
- Görüntüleyici OpenSeadragon kullanır: `vendor/openseadragon/` (sürüm 6.1.1, lisansıyla). CDN kullanılmaz; kütüphane görüntüleyici ilk açılınca yüklenir. Sürüm yükseltirken dosyayı ve `LICENSE.txt`'yi birlikte değiştir.
- Dosya adları: `{kod}_{slug}.jpg`. Kod, defterin `kod` alanıdır; alan "—" ise defterin `id`'si kullanılır. Örnekler: `MGL025_s038.jpg`, `jds1_s001.jpg`, `smyrne_s019.jpg`.

### Sayfa yapısı

- Sayfalar `<section class="pg" id="..." data-t="başlık" data-k="kısa ad">` bloklarıdır. Yönlendirme `#id` ile yapılır.
- Sıra şöyle: `giris`, `soru`, `kaynak`, `literatur`, `arsiv`, `defterler`, `envanter`, `yonler`, `fotograflar`.
- Üstteki adım çizgisi, kapaktaki yol haritası ve "Önceki / Sonraki" kartları bu bloklardan otomatik üretilir. Yeni bir sayfa eklemek için yeni bir `section` yeterli. Yol haritasındaki özet metin için script içindeki `SUM` nesnesine de bir satır ekle.

### Veri

Veri, sondan bir önceki `<script>` bloğunda üç sabit olarak durur:

- `LEDGERS`: defterler. Her biri `{id, kod, t, kol, tarih, uri, notlar: [...]}`.
- `P`: fotoğraflar. Her biri `[defterId, slug, başlık, okuma notu]`.
- `TX`: transkripsiyonlar. `/*TX*/ … /*/TX*/` işaretleri arasında tek satırlık bir JSON'dur. Anahtar `"defterId/slug"` biçimindedir. Değer:
  ```
  {dil, tur, kontrol: false|true, p: [[özgün, türkçe], ...], tablo?: {...}}
  ```

Yeni fotoğraf eklerken üçünü birlikte güncelle: resim dosyaları, `P` satırı, `TX` girdisi.

Görüntüsü repoya konamayan sayfa (ör. SALT'ın çevrimiçi görüntüleri, kullanım izni netleşmeden): `P` satırına beşinci alan olarak `{salt: "SALT bağlantısı"}` ekle, resim dosyası koyma. Galeri, görüntüleyici ve film şeridi bu sayfalarda resim yerine "Görüntü yok" ve "SALT'ta aç" gösterir; fotoğraf sayacı bunları saymaz. Ziyarette görülmeyen defterin `LEDGERS` kaydına `inceleme: "..."` alanını yaz: galeride kartta görünür ve defter "Seçilen beş kayıt" tablosuna girmez. İzin gelince resmi ekleyip beşinci alanı kaldırman yeterli.

### Transkripsiyon kuralları

- Okunamayan ya da emin olunmayan yer: `[?]`.
- Metne eklenen açıklama: `[köşeli parantez]`.
- Atlanan kısım: `…`.
- Sayılar defterdeki gibi yazılır: binlik ayırıcı nokta, ondalık ayırıcı virgül.
- Fotoğrafta görmediğin bir rakamı ya da ismi asla tahmin edip yazma.
- `kontrol` alanını yalnızca kullanıcı bir sayfayı kontrol ettiğini söylerse `true` yap.
- El yazısı sayfalarda `tur` alanına "El yazısı, taslak okuma" yaz.

### Tasarım

- Krem/bej zemin, kil turuncusu vurgu.
- Yazı tipleri: Newsreader (başlıklar) ve Inter (metin).
- Renkler `:root` içindeki `light-dark()` değişkenleriyle tanımlı; koyu mod da bu değişkenlerden çalışır.
- Yeni bileşen eklerken mevcut sınıfları (`.box`, `.c`, `.tbl`, `.pill`, `.quote`) kullan; yeni renk ekleme.

### İş akışı

- Değişikliği yap ve tarayıcıda kontrol et: kökte `npx serve .`, sonra `http://localhost:3000/` (`fetch` yüzünden dosyayı doğrudan `file://` ile açma; arşiv haritası yüklenmez).
- Script hatası bütün sayfayı boşaltır. Değişiklikten sonra konsolu kontrol et.
- Commit mesajı Türkçe ve kısa olsun. `main` dalına push edince Vercel siteyi yayına alır.
- Büyük değişikliklerde (yeniden tasarım, veri biçimi değişikliği) önce ayrı bir dalda çalış ve Vercel önizlemesini ver; `main`'e birleştirmeyi kullanıcı söyleyecek. Küçük metin düzeltmelerini doğrudan `main`'e alabilirsin.
