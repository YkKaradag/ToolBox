# YK360 Toolbox

**Günlük işler için ücretsiz, hızlı ve gizlilik odaklı dijital araç kutusu.**

YK360 Toolbox; metin düzenleme, JSON biçimlendirme, URL dönüştürme, rastgele şifre üretme, QR kod oluşturma ve görsel sıkıştırma araçlarını tek bir arayüzde toplar.

## Özellikler

- **Metin araçları:** Büyük/küçük harf, başlık/cümle biçimi, boşluk temizleme, ters çevirme, karakter/kelime/satır sayacı.
- **Geliştirici araçları:** JSON doğrulama, biçimlendirme ve sıkıştırma; URL kodlama/çözme.
- **Üreticiler:** `crypto.getRandomValues()` kullanan rastgele şifre üretici; QR kod oluşturucu.
- **Görsel araçları:** JPG/PNG/WebP dosyalarını tarayıcıda WebP'ye dönüştürme, kalite ve genişlik ayarı.
- **PWA:** Destekleyen tarayıcılarda ana ekrana kurulabilir ve temel dosyaları çevrimdışı önbelleğe alır.
- **Gizlilik:** Metin, JSON ve görsel işleme işlemleri cihazda yapılır. QR kod özelliği, QR görselini üretmek için harici bir servise istek gönderir.

## Çalıştırma

Projede derleme adımı veya paket kurulumu yoktur.

1. Depoyu indirin veya klonlayın.
2. `index.html` dosyasını tarayıcıda açın.

Service Worker ve PWA özellikleri için projeyi HTTPS üzerinden yayınlayın veya yerel sunucu kullanın:

```bash
python -m http.server 8000
```

Ardından `http://localhost:8000` adresini açın.

## GitHub Pages ile yayınlama

1. Bu klasörü GitHub'da yeni bir depoya yükleyin.
2. **Settings → Pages** bölümüne girin.
3. **Deploy from a branch** seçin.
4. `main` dalını ve `/ (root)` klasörünü seçip kaydedin.

## Gizlilik notu

- Metin, JSON, URL ve görsel dönüştürme işlemleri tarayıcıda gerçekleşir.
- QR kod oluşturma özelliği, girilen içeriği `api.qrserver.com` servisine gönderir. Hassas veri içeren metinleri QR aracına girmeyin.
- Şifre oluşturucu tarayıcının kriptografik rastgele sayı üretecini kullanır. Üretilen şifreyi kaybetmemek için güvenli bir parola yöneticisine kaydedin.

## Yol haritası

- [ ] Araç favorileri ve son kullanılanlar
- [ ] QR üretimini tamamen çevrimdışı yapma
- [ ] Birim dönüştürücü
- [ ] Renk seçici ve HEX/RGB dönüştürücü
- [ ] Markdown önizleyici
- [ ] Dosya hash hesaplayıcı (SHA-256)
- [ ] Çoklu dil desteği
- [ ] Otomatik testler ve erişilebilirlik iyileştirmeleri

## Katkıda bulunma

Hata bildirimi ve özellik önerileri için GitHub Issues kullanabilirsiniz. Pull request göndermeden önce değişikliğin mevcut araçları bozmadığından emin olun.

## Lisans

MIT. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.
