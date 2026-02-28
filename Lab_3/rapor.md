# Lab: Multi-endpoint Race Conditions

**URL:** https://portswigger.net/web-security/race-conditions/lab-race-conditions-multi-endpoint

---

## 📋 Özet

Bu laboratuvarda, **çok noktalı (multi-endpoint) race condition** zafiyetini kullanarak yetersiz bakiye ile pahalı bir eşyayı sepete ekleyip satın aldım. Sistem, sepetteki durum ile ödeme isteği arasında doğru zamanlama yapılmadığı için benim lehime çalıştı.

---

## 🔍 Güvenlik Açığının Analizi

### Zafiyetin Türü
**TOCTOU (Time-of-Check to Time-of-Use)**: Sepet kontrolü ile ödeme işlemi arasındaki zaman diliminde sepete yeni ürün eklenmesi.

### Sistemin Zayıf Noktası

- Sepet ve ödeme işlemleri farklı uç noktalar (/cart ve /cart/checkout) üzerinden yönetiliyor
- Ödeme isteği sırasında sunucu, sepetin anlık bir kopyasını (snapshot) almıyor
- Ağ gecikmesi (TCP bağlantısı, TLS el sıkışması) ve eş zamanlı paket gönderimi sayesinde, ödeme isteği devam ederken sepete pahalı bir ürün eklenebiliyor

### Gözlemler

- Sunucu, ilk bağlantı isteği (boş GET) ile yolunu açıp, sonraki paketleri neredeyse aynı anda teslim alabiliyor
- Bu durum, ödeme ve sepete ürün ekleme isteklerinin milisaniyeler içinde karışmasına yol açıyor

---

## ⚙️ İstismar Yöntemi

### Normal Akış (Hatalı Şekilde)
1. **Checkout (Ödeme)** butonuna basılır
2. Sunucu **Adım A (Check)**: Sepetteki toplam fiyatı ve kullanıcının bakiyesini kontrol eder
3. **Adım B (Wait)**: Veritabanına siparişi yazma işlemi başlar
4. **Adım C (Finalize)**: Sepet boşaltılır ve sipariş onaylanır

👉 Bu işlem aralığında sepete müdahale mümkün olmamalı fakat zafiyet yüzünden mümkün oldu.

### Saldırı Adımları
1. Burp Suite'te üç istek yakalanır:
   - Boş GET isteği (sunucu ile bağlantıyı ısıtmak için)
   - /cart/checkout isteği (hediye kartını satın alma onayı)
   - /cart isteği (ceket ekleme)

2. Sepete önce yalnızca hediye kartı ekleyip işlem adımları hazırlanır
3. Ceket ekleme isteğinde `product` değerini `1` olarak ayarlayın (pahalı ürün)
4. Üç istek de **gruplandırılır** ve Burp Suite’te **paralel saldırı** başlatılır
   - GET bağlantısı ilk, sepete ürün ekleme ve checkout istekleri aynı anda gönderilir

5. Aynı anda gönderilen istekler sırasıyla işlenir:
   - Checkout isteği Sepet A'yı görüp bakiyesi yeterli der (10$)
   - Ceket ekleme isteği henüz devam eden checkout işlemine rağmen sepeti günceller (1337$)

6. Sonuçta ödeme onaylanır ve ceket sepette olduğu halde işlem geçer

### TOCTOU Mantığı
```
Check (A): Sepet = [10$ hediye kartı]  → Yeterli
Use (B): Sepete ceket ekle (1337$)
Finalize (C): Ödeme onayla (sunucu hala A'ya göre karar veriyor)

>> Fiyat kontrolü ile fiili kullanım arasındaki boşluk istismar edildi
```

---

## ✅ Sonuç

- **Başarı Durumu**: ✅ Laboratuvar başarılı şekilde istismar edildi
- **Elde Edilen**: 1337$ değerindeki ceket, yalnızca 10$ bakiye ile satın alındı
- **Zafiyet Türü**: Multi-endpoint race condition (TOCTOU)

### Temel Çıkartımlar

1. **Snapshot alınmayan sepetler tehlikeli**: Ödeme yapmadan önce sepet durumu kilitlenmeli
2. **Paralel paket zamanlaması**: Ağ gecikmeleri manipüle edilebiliyor
3. **TOCTOU zafiyetleri**: Çoklu uç noktalar arasındaki kontrol ve kullanım arasındaki farkı hedef alır

---

## 🛡️ Savunma Mekanizmaları

- ✅ **Atomic Transactions**: Sepet ve ödeme adımları tek bir atomik işlemde yapılmalı
- ✅ **Locking/Versioning**: Sepet içeriklerinin sürüm numarası tutulmalı, kontrol anındaki sürümle ödeme anındaki sürüm karşılaştırılmalı
- ✅ **Server-side State Snapshots**: Ödeme başlatılırken sepet verisi güvenli bir şekilde dondurulmalı
- ✅ **Idempotency Keys**: Aynı işlemin tekrar tekrar tetiklenmesi engellenmeli
- ✅ **Network Timing Tests**: Sunucuda eş zamanlı istekleri tespit eden mekanizmalar kullanılmalı

---

## 📌 Kullanılan Araçlar

- **Burp Suite**: İsteği yakalama ve paralel gönderim
- **Manuel İnceleme**: F12 ile DOM ve cookie kontrolleri

