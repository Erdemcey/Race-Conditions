# Lab: Limit Overrun Race Conditions

**URL:** https://portswigger.net/web-security/race-conditions/lab-race-conditions-limit-overrun

---

## 📋 Özet


Bu laboratuvarında, **race condition** zafiyeti kullanarak bir e-ticaret platformasında sınır aşma güvenlik açığını (limit overrun) başarıyla istismar ettim. Yetersiz bakiye olmasına rağmen, bir indirim kuponunu birden fazla kez kullanarak düşük fiyatla ürün satın almayı başardım.

---

## 🔍 Güvenlik Açığının Analizi

### Zafiyetin Türü
**Race Condition (Yarış Durumu)**: Uygulamanın aynı anda gelen çoklu istekleri kontrol etmeden işlemesi sonucu meydana gelen güvenlik açığı.

### Sorun Nedir?
1. **Kupon Kontrol Mekanizmasının Eksikliği**: Uygulama, bir kuponun daha önceden kullanılıp kullanılmadığını kontrol etmeden, birden fazla eş zamanlı isteği işlemektedir.

2. **Atomik İşlem Eksikliği**: Kupon doğrulama, bakiye kontrol ve işlem tamamlama adımları ayrı ayrı gerçekleştiği için, bu adımlar arasında yarış durumu oluşmaktadır.

3. **İlk Deneme (Session Silme) Başarısız Oldu**: 
   - Session silerek tekrar deneme yapmak, uygulamanın session bazlı kontrol mekanizması olmadığını gösterdi
   - Kupon çoklu kullanım koruması sunucu tarafında değil, istemci tarafında implement ediliyordu

4. **Keşif**: Kupon kullanma butonuna hızlı ardışık tıklamalar sonucu, kuponun birden fazla kez kullanıldığı tespit edildi. Bu, sunucunun eş zamanlı istekleri sırayla işlemediğini gösterdi.

---

## ⚙️ İstismar Yöntemi

### Teknik Adımlar

1. **İstek Yakalama**: Kupon kullanım isteği (POST) Burp Suite'in Repeater modülü ile yakalandı

2. **İstek Çoğaltma**: 
   - Aynı isteğin birden fazla kopyası oluşturuldu (10-20 adet)
   - Her kopya aynı kupon kodunu ve bakiye bilgilerini içeriyordu

3. **İstek Gruplandırma**: 
   - Tüm çoğaltılan istekler seçildi
   - Burp Suite'te "Intruder" modülüne taşındı

4. **Paralel Gönderim** (Kritik Adım):
   - "Send group in parallel" seçeneği kullanıldı
   - Tüm istekler **aynı anda** sunucuya gönderildi
   - Bu, sunucunun eş zamanlı kontrol mekanizmasını bypass etmeyi sağladı

### Neden İşe Yaradı?

```
Seri İşleme (Normal):
İstek 1 → Doğrula → Bakiye Kontrol → İşlem Başarılı → Kupon İşaretli
İstek 2 → Doğrula → Kupon Zaten Kullanılmış → RED

Paralel İşleme (Race Condition):
İstek 1 ──┐
İstek 2 ──┼─→ Sunucu aynı anda işler
İstek 3 ──┘    Her biri bağımsız olarak:
            ✓ Kupon doğru
            ✓ Bakiye yeterli
            ✓ İşlem tamamlandı
         
Sonuç: Kupon 3 kez işlenmiş!
```

---

## ✅ Sonuç

- **Başarı Durumu**: ✅ Laboratuvar tamamlandı
- **İstismar Başarısı**: Yetersiz bakiyemiz olmasına rağmen, indirim kuponunu çoklu kez kullandık
- **Satın Alma**: İstenilen ürün (ceket) normal fiyatının çok altında satın alındı

### Temel Çıkartımlar

1. **Eş Zamanlı İstekler Tehlikeli**: Paralel işleme kritik operasyonlarda kontrol eksikliklerine yol açabilir
2. **Sunucu Tarafı Validasyon Gerekli**: Tüm güvenlik kontrolleri sunucu tarafında ve atomik işlemler halinde yapılmalı
3. **Transaksiyonel Bütünlük**: Veritabanı transaksiyonları (ACID) kullanılmalı

---

## 🛡️ Savunma Mekanizmaları

Benzer açıkları önlemek için:

- ✅ Database lock/transaction kullanma
- ✅ Rate limiting ve request throttling
- ✅ Idempotent key implementation
- ✅ Distributed locking mekanizması
- ✅ Server-side state management
