# Post Quantum Türkiye — Web Sitesi

Bu proje, **postquantumturkiye.com** için hazırlanmış, [Astro](https://astro.build) ile geliştirilmiş, tamamen statik bir web sitesidir. Sunucu gerektirmez; `npm run build` komutuyla üretilen dosyalar herhangi bir statik barındırma servisine (Netlify, Vercel, Cloudflare Pages vb.) yüklenebilir.

Bu doküman, hiç web geliştirme deneyimi olmayan biri için adım adım yazılmıştır.

---

## 1. İçindekiler

- [Proje Yapısı](#2-proje-yapısı)
- [Bilgisayarında Çalıştırma (Geliştirme Sunucusu)](#3-bilgisayarında-çalıştırma-geliştirme-sunucusu)
- [Yeni Bir Blog Yazısı Ekleme](#4-yeni-bir-blog-yazısı-ekleme)
- [Diğer İçerikleri Güncelleme (NIST, Düzenlemeler, Uygulamalar, Raporlar)](#5-diğer-içerikleri-güncelleme)
- [Netlify'a Yayınlama (Deploy)](#6-netlifya-yayınlama-deploy)
- [Kendi Alan Adını Bağlama (postquantumturkiye.com)](#7-kendi-alan-adını-bağlama)
- [SEO ve Güvenlik Notları](#8-seo-ve-güvenlik-notları)

---

## 2. Proje Yapısı

```
postquantumturkiye/
├── src/
│   ├── components/      → Tekrar kullanılan parçalar (Header, Footer, Logo, vb.)
│   ├── data/             → Tüm içerikler burada (blog yazıları, raporlar, uygulamalar...)
│   ├── layouts/          → Sayfaların ortak iskeleti (SEO etiketleri burada)
│   ├── pages/            → Her dosya = bir web sayfası / URL
│   └── styles/           → Tasarım (renkler, yazı tipleri, animasyonlar)
├── public/               → Doğrudan kopyalanan dosyalar (favicon, robots.txt, görseller)
└── dist/                 → `npm run build` sonrası oluşan, yayına hazır site (bunu siz oluşturmazsınız)
```

**En sık değişiklik yapacağınız klasör: `src/data/`**

---

## 3. Bilgisayarında Çalıştırma (Geliştirme Sunucusu)

İçeriği değiştirip "canlıya almadan önce" tarayıcında görmek için:

1. [Node.js](https://nodejs.org) bilgisayarınızda kurulu olmalı (sürüm 22 veya üzeri).
2. Bu proje klasöründe bir terminal açın (`C:\projects\postquantumturkiye`).
3. İlk kez çalıştırıyorsanız, bağımlılıkları yükleyin:
   ```
   npm install
   ```
4. Geliştirme sunucusunu başlatın:
   ```
   npm run dev
   ```
5. Terminalde görünen adresi (örn. `http://localhost:4321`) tarayıcınızda açın.
6. Dosyalarda yaptığınız her değişiklik, kayıt ettiğiniz anda tarayıcıda otomatik olarak güncellenir.
7. Durdurmak için terminalde `Ctrl + C` tuşlarına basın.

---

## 4. Yeni Bir Blog Yazısı Ekleme

Tüm blog yazıları **tek bir dosyada** tutulur: [`src/data/blog.js`](src/data/blog.js)

Yeni bir yazı eklemek için, dosyanın en üstündeki `BLOG` listesine şu şablonla yeni bir nesne ekleyin (mevcut yazıların arasına, dizinin başına veya sonuna virgülle ayırarak ekleyebilirsiniz):

```js
{
  cat: 'Haberler',                          // Kategori: Genel Bakış, Algoritmalar, Geçiş & Göç, Güvenlik Analizi, Sektörel Uygulamalar, Haberler
  title: 'Yazınızın Başlığı',
  desc: 'Arama motorlarında ve kart görünümünde gözükecek kısa açıklama (1-2 cümle).',
  author: 'Yazar Adı',
  date: '20 Haz 2026',                      // Türkçe görünen tarih
  isoDate: '2026-06-20',                    // YYYY-AA-GG formatında, SEO için
  read: '6 dk',                             // Tahmini okuma süresi
  slug: 'yazininizin-url-uzantisi',         // Sadece küçük harf, tire ile ayrılmış kelimeler. Boşluk/Türkçe karakter KULLANMAYIN.
  body: [
    { h: 'Birinci Bölüm Başlığı' },
    { p: 'Bu bölümün metni buraya gelir. Birden fazla paragraf için yeni { p: "..." } satırları ekleyin.' },
    { h: 'İkinci Bölüm Başlığı' },
    { p: 'Devamı...' },
  ],
},
```

Önemli noktalar:

- `slug` alanı, yazının URL'sini belirler: `postquantumturkiye.com/blog/slug-buraya-gelir`. Bir kez yayınlandıktan sonra `slug` değiştirmeyin — değiştirirseniz eski link kırılır.
- `body` dizisinde `{ h: '...' }` bir **alt başlık**, `{ p: '...' }` bir **paragraf** oluşturur. Sırayla istediğiniz kadar ekleyebilirsiniz.
- Türkçe karakterlerde (ı, ş, ğ, ü, ö, ç) ve tırnak işaretlerinde dikkatli olun: metin içinde `'` (kesme işareti) kullanacaksanız önüne `\` koyun, örnek: `'Türkiye\'de'`.
- Yazıyı listeden silmek isterseniz, ilgili `{ ... }` bloğunu (en baştaki `{` ile en sondaki `},` dahil) tamamen silin.
- Kaydettiğinizde, hem ana sayfa hem `/blog` listesi hem de yazının kendi sayfası (`/blog/slug`) otomatik olarak güncellenir/oluşturulur. Yeni dosya oluşturmanıza gerek yoktur.

---

## 5. Diğer İçerikleri Güncelleme

Tüm içerik dosyaları `src/data/` klasöründedir. Hepsi aynı mantıkla çalışır: bir listedeki `{ ... }` bloklarını düzenleyin, ekleyin veya silin.

| Dosya | Sayfa | İçerik |
|---|---|---|
| `src/data/nist.js` | `/nist-standartlari` | FIPS 203/204/205/206, HQC standartları |
| `src/data/duzenlemeler.js` | `/duzenlemeler` | Ülkelere göre yasa/yönerge/tavsiye listeleri |
| `src/data/uygulamalar.js` | `/uygulamalar` | Öne çıkan ve tüm PQC uygulamaları |
| `src/data/raporlar.js` | `/raporlar` | İndirilebilir raporlar |
| `src/data/site.js` | Tüm site | Site adı, sosyal medya linkleri, üst menü, ticker (kayan haber) yazıları, istatistikler |

**Kayan haber şeridini (en üstteki siyah çubuk) güncellemek için:** `src/data/site.js` içindeki `TICKER_ITEMS` listesini düzenleyin.

**Sosyal medya linklerini güncellemek için:** `src/data/site.js` içindeki `SITE.social` nesnesini düzenleyin.

---

## 6. Netlify'a Yayınlama (Deploy)

[Netlify](https://netlify.com) ücretsiz bir hesapla statik siteleri kolayca yayınlamanızı sağlar.

### Adım 1 — Projeyi GitHub'a yükleyin

Eğer proje henüz GitHub'da değilse, Netlify'ın projeyi otomatik olarak yayınlayabilmesi için önce bir GitHub deposuna (repository) yüklenmesi gerekir.

### Adım 2 — Netlify'da yeni site oluşturun

1. [app.netlify.com](https://app.netlify.com) adresine girin, "Add new site" → "Import an existing project" seçin.
2. GitHub deponuzu seçin.
3. Ayarlar ekranında şunları girin:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
4. "Deploy" butonuna tıklayın. Birkaç dakika içinde site `xxxxx.netlify.app` adresinde yayında olacaktır.

Bundan sonra, her `git push` ile yaptığınız değişiklik otomatik olarak yeniden yayınlanır.

---

## 7. Kendi Alan Adını Bağlama

`postquantumturkiye.com` alan adını Netlify sitenize bağlamak için:

1. Netlify panelinde **Site settings → Domain management → Add a domain** bölümüne girin ve `postquantumturkiye.com` yazın.
2. Netlify size birkaç DNS kaydı (genellikle bir `A` kaydı ve `www` için bir `CNAME` kaydı) verecektir. Bu kayıtları, alan adını satın aldığınız yerin (örn. Natro, GoDaddy, Cloudflare) DNS ayarları panelinden ekleyin.
3. **CAA Kaydı (önerilir):** Alan adınız için sadece belirli sertifika otoritelerinin SSL sertifikası verebilmesini sağlamak amacıyla, DNS ayarlarınıza şu CAA kaydını da eklemenizi öneririz:
   ```
   Tip: CAA
   Ad: @
   Değer: 0 issue "letsencrypt.org"
   ```
   Netlify, SSL sertifikalarını otomatik olarak Let's Encrypt üzerinden sağlar — bu kayıt, başka hiçbir otoritenin sizin adınıza sertifika üretemeyeceğini garanti eder.
4. DNS kayıtları yayıldıktan sonra (birkaç dakika - birkaç saat sürebilir), Netlify panelinde **"Verify DNS configuration"** butonuna basın.
5. Netlify panelinde **"Force HTTPS"** (HTTPS'i zorunlu kıl) seçeneğini açın. Bu, `http://` ile gelen tüm ziyaretçileri otomatik olarak güvenli `https://` adresine yönlendirir.

---

## 8. SEO ve Güvenlik Notları

Bu site şu özelliklerle birlikte gelir, ek bir işlem yapmanıza gerek yoktur:

- **Site haritası (sitemap):** `npm run build` her çalıştığında `https://postquantumturkiye.com/sitemap-index.xml` otomatik olarak oluşturulur. Bu adresi [Google Search Console](https://search.google.com/search-console)'a ekleyerek Google'ın sitenizi daha hızlı taramasını sağlayabilirsiniz.
- **robots.txt:** `public/robots.txt` dosyası, arama motorlarına hangi sayfaları tarayabileceklerini ve site haritasının nerede olduğunu söyler.
- **Güvenlik başlıkları:** `public/_headers` dosyası, Netlify'a sitenin HTTPS zorunluluğu, içerik güvenlik politikası (CSP) gibi güvenlik ayarlarını otomatik olarak uygular.
- **Yapılandırılmış veri (JSON-LD):** Her sayfa, Google'ın içeriği daha iyi anlaması için arka planda yapılandırılmış veri (Organization, WebSite, TechArticle, FAQPage, SoftwareApplication) içerir. Bu, içerik bittiğinde Google'da "zengin sonuçlar" (rich results) olarak görünme şansını artırır.
- **Logo / Açık Grafik (OG) görselleri:** `public/img/pqt-logo.svg` ve `public/img/og-image.svg` dosyaları, sosyal medyada (WhatsApp, Twitter/X, LinkedIn) paylaşıldığında görünen önizleme görselleridir. Kendi logonuz hazır olduğunda bu dosyaları değiştirebilirsiniz (aynı dosya adlarını kullanmanız yeterlidir; `.png` veya `.jpg` kullanacaksanız `src/layouts/Layout.astro` ve `src/pages/blog/[slug].astro` içindeki dosya uzantılarını da güncelleyin).

---

## Hızlı Komut Özeti

| Komut | Ne yapar? |
|---|---|
| `npm install` | Gerekli paketleri indirir (sadece ilk kurulumda) |
| `npm run dev` | Bilgisayarınızda geliştirme sunucusunu başlatır |
| `npm run build` | Yayına hazır siteyi `dist/` klasörüne oluşturur |
| `npm run preview` | `dist/` klasöründeki yayına hazır siteyi yerel olarak test eder |
