# Sümeyye Çınar - Kişisel Portfolyo Sitesi

Bulut Bilişim Operatörlüğü, Siber Güvenlik, Adli Bilişim ve IoT yetkinlikleri temel alınarak hazırlanmış, tamamen statik (HTML5, CSS3, Vanilla JS) ve **Cloudflare Pages** ile %100 uyumlu modern portfolyo web sitesi.

## Dosya Yapısı
- `index.html`: Ana sayfa ve tüm bölümler (Hakkımda, Yetenekler, Projeler, Eğitim, İletişim)
- `css/style.css`: Koyu tema (Dark Mode), glassmorphism ve responsive tasarım stilleri
- `js/main.js`: Dinamik yazı efekti, mobil menü, proje filtreleme ve form etkileşimi
- `_headers`: Cloudflare Pages için güvenlik HTTP başlıkları
- `_redirects`: Cloudflare Pages yönlendirme kuralları

## Cloudflare Pages'e Nasıl Yüklenir?
1. ZIP dosyasını bilgisayarınızda bir klasöre çıkartın.
2. [Cloudflare Dashboard](https://dash.cloudflare.com/) hesabınıza giriş yapın ve **Workers & Pages** > **Create** > **Pages** > **Upload assets** yolunu izleyin.
3. Proje adını girin ve çıkarttığınız klasördeki dosyaları doğrudan sürükleyip bırakın (**Deploy site**).
4. İsterseniz dosyaları bir GitHub deposuna yükleyip Cloudflare Pages'e bağlayarak otomatik dağıtım (CI/CD) da yapabilirsiniz.
