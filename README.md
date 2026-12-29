# Krafted Studio — Anlık Sipariş Kayıt (PWA)

Bu paket, GitHub Pages üzerinden ücretsiz yayınlayıp iPhone'unun ana ekranına ekleyebileceğin tüm dosyaları içerir.

## İçerik
- `index.html` — Uygulamanın kendisi (tüm form, sipariş yönetimi, WhatsApp/kopyalama ve CSV/JSON yedekleme özellikleri)
- `manifest.json` — Ana ekran (PWA) yapılandırması
- `sw.js` — Çevrimdışı önbellekleme (Service Worker)
- `logo.png` — Arka planı temizlenmiş şeffaf Krafted logosu
- `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` — iPhone ve PWA uygulama ikonları

## Kurulum (GitHub Pages)
1. GitHub'da yeni bir **Public** depo oluştur (ör. `krafted-siparis`).
2. ZIP içindeki tüm dosyaları deponun ana dizinine yükle (**Add file → Upload files → Commit changes**).
3. **Settings → Pages** bölümüne gir, **Source** kısmından `Deploy from a branch`, branch olarak `main` ve klasör olarak `/ (root)` seçip **Save** de.
4. 1-2 dakika içinde sana verilen `https://<kullanici-adin>.github.io/krafted-siparis/` linkini iPhone'unda **Safari** ile aç.
5. Alt menüden **Paylaş → Ana Ekrana Ekle** diyerek Krafted Studio ikonuyla ana ekranına kaydet.
