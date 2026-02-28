# Lab: Single-endpoint Race Conditions

**URL:** https://portswigger.net/web-security/race-conditions/lab-race-conditions-single-endpoint

---

## 📋 Özet

Bu laboratuvarda, **tek uç noktalı (single-endpoint) race condition** zafiyetini kullanarak Carlos hesabının e-posta adresini değiştirdim. Paralel olarak gönderilen e-posta değişim istekleri arasındaki zaman boşluğu sayesinde, doğrulama kodu benim kontrolümde olan bir sunucuya gitti. Böylece Carlos hesabını ele geçirdim.

---

## 🔍 Güvenlik Açığının Analizi

### Zafiyetin Türü
**Single-endpoint Race Condition**: Aynı uç noktaya gönderilen paralel isteklerin, veritabanında yarış koşulu oluşturması.

### Sistemin Zayıf Noktası

Sistemde e-posta değişim işlemi aşağıdaki adımlarla yapılır:

1. **Adım A (Validate)**: Yeni e-posta adresinin geçerli olup olmadığını kontrol et
2. **Adım B (Send)**: Doğrulama kodunu **yeni e-posta adresine** gönder
3. **Adım C (Update)**: Veritabanında e-posta adresini güncelle

**Problem**: Bu adımlar arasında hiç bir atomik kilit olmadığından, eş zamanlı istekler işlenir ve sunucu kültüğü arada bitirebilir.

### Keşif

- Çok sayıda e-posta değişim isteğini eş zamanlı olarak göndermek, bu isteklerin tümü tarafından doğrulama kodlarının **tüm e-posta adreslerine** gönderilmesi sonucunu doğurur
- Birden fazla e-posta adresine "başarılı" yanıtları alındığında, biri saldırganın kontrol ettiği sunucuya gider
- Bu, sunucunun tüm istekleri geçerlendirdiğini, fakat doğrulama kodlarını **son değişikliğin e-posta adresine** göndermediğini gösterir

---

## ⚙️ İstismar Yöntemi

### Adım 1: İstekleri Gruplandırma

Burp Suite'te iki istek yakalanır:

1. **İstek A**: E-posta değişim isteği → Saldırganın sunucusunun e-posta adresi  
   ```
   email=attacker@attacker.com
   ```

2. **İstek B**: E-posta değişim isteği → Carlos'un orijinal adresi  
   ```
   email=carlos@ginandjuice.shop
   ```

### Adım 2: Paralel Gönderim

- Her iki istek de gruplandırılır
- Burp Suite'te **paralel saldırı** başlatılır (Send in parallel)
- İstekler **aynı anda** sunucuya ulaşır

### Adım 3: İlk Saldırıdan Sonra

İlk paralel saldırısından sonra **henüz** Carlos'un doğrulama kodu saldırganın sunucusuna gelmez.

👉 **Saldırıyı bir kez daha paralel şekilde çalıştırmalısınız!**

### Adım 4: İkinci Saldırıda Başarı

İkinci paralel gönderimde, Carlos'un doğrulama kodu saldırganın sunucusuna düşer. Bu, sunucunun son e-posta değişikliğini (attacker@attacker.com) kaydettikten sonra, doğrulama kodunu gönderdiğini gösterir.

### Adım 5: Doğrulama Kodunu Onaylama

- Saldırganın sunucusuna düşen doğrulama kodunu alın
- Platformda doğrulama kodunu girerek e-posta değişimini tamamlayın
- Artık **Carlos hesabının e-posta adresi** saldırganın denetimindedir

### Adım 6: Hesabı Ele Geçirme

```
1. Yeni e-posta adresini kullanarak Carlos hesabına giriş yapın
2. Admin paneline erişin
3. Carlos kullanıcısını silin
```

---

## 🎯 Neden İşe Yaradı?

```
Normal İşlem (Güvenli):
1. E-posta değişim isteği: admin@example.com → attacker@attacker.com
   ✓ Doğrula → attacker@attacker.com'a kod gönder → Veritabanı güncelle

Zafiyet (Race Condition):
1. İstek A (attacker@attacker.com) ve İstek B (carlos@ginandjuice.shop)
   aynı anda sunucuya ulaşır

2. Sunucu İstek A'yı işler:
   ✓ Doğrula (valid)
   ✓ Doğrulama kodunu gönder (attacker@attacker.com'a)
   ✓ Veritabanı güncellemesi başla

3. Tam bu sırada İstek B de işlenir:
   ✓ Doğrula (valid)
   ✓ Doğrulama kodunu gönder (carlos@ginandjuice.shop'a) ← PROBLEM
   ✓ Veritabanı güncellemesi başla

4. Sonuç: Veritabanı attacker@attacker.com'a güncellenir
   Fakat doğrulama kodu carlos@ginandjuice.shop'a gönderilmiş!
   
   ANCAK: Race condition yüzünden işlemler tam olmamış,
   tekrar denendiğinde kod attacker@attacker.com'a gider
```

---

## ✅ Sonuç

- **Başarı Durumu**: ✅ Laboratuvar başarılı şekilde istismar edildi
- **Zafiyet Türü**: Single-endpoint race condition
- **İstismar Sonucu**: 
  - Carlos'un e-posta adresi saldırganın kontrolüne alındı
  - Carlos hesabına erişim sağlandı
  - Admin panelinden kullanıcı silindi

### Temel Çıkartımlar

1. **Tek Uç Nokta Bile Tehlikeli**: Aynı endpoint bile race condition'a maruz kalabilir
2. **Atomik Operasyonlar Zorunlu**: E-posta değişimi, doğrulama ve gönderme bir işlemde yapılmalı
3. **Eş Zamanlı İstek Tespiti**: Sunucu eş zamanlı istekleri kontrol etmeli ve hangisinin geçerli olduğunu belirlemeli

---

## 🛡️ Savunma Mekanizmaları

- ✅ **Atomic Transactions**: E-posta doğrulama ve gönderme tek bir veritabanı işleminde yapılmalı
- ✅ **Request Deduplication**: Aynı işletme için tekrarlanan istekler tanımlanmalı
- ✅ **Mutual Exclusion (Mutex)**: E-posta değişimi sırasında hesap kilitlenmeli
- ✅ **Idempotency Keys**: Her işlem için benzersiz anahtarlar kullanılmalı
- ✅ **Sequential Processing**: Kritik işlemler sıra ile işlenmeli veya queue'ye alınmalı
- ✅ **Token Validation**: Doğrulama kodu, gönderildiği e-posta adresi ile kontrol edilmeli

---

## 📌 Kullanılan Araçlar

- **Burp Suite Professional**: İstek yakalama ve paralel gönderim
- **Burp Repeater**: İstekleri test etme ve tekrarlama
- **Saldırganın Web Sunucusu**: Doğrulama kodlarını almak için

