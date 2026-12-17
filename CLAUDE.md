# osmanli-arsiv

Her zaman Türkçe yaz.

Tez bağlamı ve kişisel notlar `CLAUDE.local.md` dosyasında (git'e girmez).

İki ayrı parça var:

- Kökteki React/Vite uygulaması (`src/`, `index.html`): arşiv araştırma aracı. SALT raporuyla ilgili işlerde buna dokunma.
- `public/salt-2026-12/`: SALT ziyaret raporu sitesi. Vite bu klasörü olduğu gibi yayınlar; derleme adımı yok. Canlı adres: https://osmanli-arsiv.vercel.app/salt-2026-12/index.html

## SALT rapor sitesi (`public/salt-2026-12/`)

Tek dosya: `index.html`. Fotoğraflar `img/` altında.

- Her fotoğrafın iki sürümü var: `X.jpg` (büyük) ve `X_t.jpg` (küçük resim).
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

- Değişikliği yap ve tarayıcıda kontrol et: `npm run dev`, sonra `http://localhost:5173/salt-2026-12/index.html`.
- Script hatası bütün sayfayı boşaltır. Değişiklikten sonra konsolu kontrol et.
- Commit mesajı Türkçe ve kısa olsun. `main` dalına push edince Vercel siteyi yayına alır.
- Büyük değişikliklerde (yeniden tasarım, veri biçimi değişikliği) önce ayrı bir dalda çalış ve Vercel önizlemesini ver; `main`'e birleştirmeyi kullanıcı söyleyecek. Küçük metin düzeltmelerini doğrudan `main`'e alabilirsin.
