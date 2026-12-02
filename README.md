# 🧮 Menü Fiyat Hesaplayıcı

Kafe ve küçük restoranlar için reçete maliyetinden menü satış fiyatı hesaplayan, telefonda çalışan bir araç. Kurulum, hesap ya da internet gerektirmez.

▶️ **[Uygulamayı aç](https://bmihci.github.io/menu-fiyat-hesaplayici/)** · "Örnek verilerle dene" ile beş örnek ürünü (Latte, Cold Brew, Türk kahvesi, Brownie, Limonata) görebilirsin.

<p align="center">
  <img src="ekran-urun.png" width="31%" alt="Ürün listesi: önerilen fiyat ve kendi fiyatının maliyet oranı">
  <img src="ekran-sonuc.png" width="31%" alt="Sonuç: porsiyon maliyeti, KDV ve yuvarlama adımları">
  <img src="ekran-ayarlar.png" width="31%" alt="Hesap ayarları">
</p>

## Neler yapar?

- **Reçete maliyeti:** Her hammadde için alış miktarını, fiyatını ve porsiyonda kullanılan miktarı yazarsın; satır maliyeti kendiliğinden hesaplanır. Örneğin 1 litresi 45 ₺ olan sütten 180 ml kullanmak 8,10 ₺ eder. Gram/kilogram ve mililitre/litre dönüşümleri otomatik.
- **Fire ve ambalaj:** Fire payı (%) ve bardak, kapak gibi ambalaj maliyeti porsiyon maliyetine eklenir.
- **Önerilen fiyat:** İki yöntemden biri seçilir:
  - **Hedef maliyet oranı:** Porsiyon maliyetinin KDV hariç fiyata oranı (kafelerde genellikle %25-35).
  - **Maliyete kâr ekleme:** Maliyetin üzerine yüzde olarak kâr.
- **KDV ve yuvarlama:** KDV oranı değiştirilebilir (varsayılan %10). Menü fiyatı 1, 5 ya da 10 ₺'ye yukarı yuvarlanır.
- **Kendi fiyatını kontrol et:** Menüde kullandığın fiyatı yazınca o fiyatın kârı ve maliyet oranı görünür: %30'a kadar yeşil, %40'a kadar sarı, üstü kırmızı.
- **Adım adım hesap:** Hammaddelerden yuvarlanmış fiyata kadar her adım ekranda görünür.
- **Ürün listesi:** Ürünleri kaydet, kopyala, sil (silme geri alınabilir).
- **Excel'e aktarma ve yedek:** Tüm ürünlerin maliyet ve fiyatları CSV olarak iner; veriler tek dosyayla yedeklenip geri yüklenir.

## Telefonda uygulama gibi kullanma

Bağlantıyı telefonda açıp tarayıcı menüsünden **"Ana ekrana ekle"** de. Uygulama simgesiyle açılır ve internet olmadan da çalışır.

## Veriler nerede?

Tüm kayıtlar yalnızca kullanılan cihazın tarayıcısında saklanır, hiçbir sunucuya gönderilmez. Tarayıcı verileri silinirse kayıtlar da silinir; Veriler bölümünden yedek almak önerilir.

## Teknik

Tek dosya HTML, CSS ve JavaScript; bağımlılık yok. Veriler `localStorage`'da tutulur, service worker ile çevrimdışı çalışır.

```
index.html             Uygulamanın tamamı
sw.js                  Çevrimdışı çalışma
manifest.webmanifest   Ana ekrana ekleme
```

Kardeş uygulama: [Kafe Stok ve Kasa Defteri](https://github.com/BMihci/kafe-stok-kasa-defteri)

---

© 2026 Barış Mıhçı
