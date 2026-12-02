# Yusufhan Deveci — Portfolio

Cloudflare Pages için sıfır derleme (zero-build) gereksinimiyle hazırlanmış, TR/EN çift dilli, karanlık temalı kişisel portföy sitesi.

## Dosya Yapısı
- `index.html` — Ana portföy sayfası
- `styles.css` — Minimalist karanlık tema stilleri
- `script.js` — TR/EN dil geçişi, kaydırma animasyonları ve iletişim etkileşimleri
- `404.html` — Cloudflare Pages özel 404 hata sayfası
- `_headers` — Cloudflare Pages güvenlik ve önbellekleme (Cache-Control) başlıkları
- `robots.txt` — Arama motoru indeksleme yapılandırması
- `assets/favicon.svg` — Vektörel site ikonu

## Cloudflare Pages'a Yayınlama

### Yöntem 1: Doğrudan Yükleme (Direct Upload)
1. Cloudflare Dashboard -> **Workers & Pages** -> **Create** -> **Pages** -> **Upload assets** yolunu izleyin.
2. Proje adını girin ve bu klasörü (ZIP içindeki dosyaları) sürükleyip bırakın.
3. **Deploy site** butonuna tıklayın.

### Yöntem 2: GitHub Üzerinden Otomatik Yayınlama
1. Dosyaları bir GitHub deposuna yükleyin.
2. Cloudflare Pages -> **Connect to Git** seçip deponuzu bağlayın.
3. **Framework preset:** `None` | **Build command:** *(boş bırakın)* | **Build output directory:** `/`
4. **Save and Deploy** butonuna tıklayın.

## Özelleştirme Notları
- `index.html` ve `script.js` içindeki `iletisim@yusufhandeveci.com` adresini kendi aktif e-posta adresinizle güncelleyebilirsiniz.
- İletişim formunu sunucusuz (serverless) doğrudan e-posta gönderecek şekilde kullanmak isterseniz Formspree veya Cloudflare Pages Functions entegre edebilirsiniz.
