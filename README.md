# Süreç Takip Sistemi

> Hizmet veren işletmelerin müşteri, çalışan, iş süreci, talep ve ödeme takibini tek bir platformdan yönetmesini sağlayan, çok rollü web tabanlı yönetim sistemi.

> ℹ️ **Not:** Bu depo yalnızca projenin tanıtımı içindir. Kaynak kodlar gizlidir ve paylaşılmamaktadır.

<!-- Demo videosu: GitHub'da README'yi düzenlerken .mp4 dosyasını bu satırın altına sürükleyip bırakın; GitHub videoyu otomatik olarak gömer. -->

---

## Proje Hakkında

Süreç Takip Sistemi, işletmelerin günlük operasyonlarını dijitalleştirmeyi amaçlayan bir B2B / B2C platformudur. İşletmeciler işlerini ve iş aşamalarını planlayıp çalışanlara görev atayabilir; müşteriler ise kendi işlerinin hangi aşamada olduğunu şeffaf bir şekilde takip edebilir. Her işletmenin verisi diğerlerinden tamamen izole tutulur.

Sistem 4 kullanıcı rolü üzerine kuruludur:

| Rol | Ne yapar? |
|---|---|
| **Yönetici (Admin)** | İşletmeci hesaplarını, sistem ayarlarını, iletişim ve geri bildirim mesajlarını yönetir. |
| **İşletmeci** | Kendi işletmesinin işlerini, müşterilerini, çalışanlarını ve finansal takibini yürütür. |
| **Çalışan** | Kendisine atanan işleri ve aşamaları görür, durum günceller, saha fotoğrafı ekler. |
| **Müşteri** | Şifresiz, telefon numarası + SMS kodu (OTP) ile giriş yapar; işlerinin durumunu, fotoğraflarını ve ödemelerini izler, yeni talep oluşturur. |

---

## Öne Çıkan Özellikler

- **İş / Proje Yönetimi:** İş aşamalarının planlanması, görev atama, fotoğraflı dokümantasyon ve ödeme takibi
- **Müşteri ve Personel Yönetimi (CRM):** Müşteri profilleri, çalışan hesapları ve yetkileri
- **Talep Yönetimi:** Müşterilerin oluşturduğu taleplerin tekliflendirilmesi ve işe dönüştürülmesi
- **Finans:** Fatura ve ödeme durumları (Tahsil edildi / Beklemede / Gecikti), PDF fatura ve rapor çıktısı
- **SMS ile OTP Girişi:** Müşteriler için Netgsm entegrasyonu üzerinden tek kullanımlık, süreli doğrulama kodu
- **Bildirim Sistemi:** Yeni kayıt, mesaj, talep ve geciken ödemeler için bildirimler; zamanlanmış arka plan görevleri
- **Yönetici Paneli:** Sistem istatistikleri, işletmeci yönetimi, iletişim ve geri bildirim merkezi
- **Raporlama:** Rol bazlı dashboard'lar ve raporlar
- **Responsive Tasarım:** Masaüstü ve mobil uyumlu arayüz

---

## Kullanılan Teknolojiler

**Frontend**
- Next.js (App Router), React
- JavaScript, özel CSS tasarım sistemi
- Lucide React (ikonlar)
- jsPDF (PDF çıktıları)

**Backend**
- Node.js, Express.js (REST API)
- MongoDB, Mongoose
- JWT ve bcrypt (kimlik doğrulama ve şifreleme)
- Netgsm API (SMS / OTP)
- Multer (güvenli dosya ve fotoğraf yükleme)
- PDFKit (sunucu tarafında PDF üretimi)
- Nodemailer (e-posta bildirimleri)
- node-cron (zamanlanmış görevler)
- Swagger (API dokümantasyonu)

---

## Mimari

```text
Next.js (React) Arayüz  ──►  Express.js REST API  ──►  MongoDB
  • 4 ayrı rol paneli          • JWT + rol bazlı yetki      • 17 veri modeli
  • Landing page               • 16 route grubu             • İşletme bazlı veri izolasyonu
                               • Netgsm SMS, e-posta, PDF
```

- **Frontend:** Yönetici, işletmeci, çalışan ve müşteri için ayrı paneller; ortak bileşenler ve global state yönetimi
- **Backend:** Katmanlı yapı (routes → middleware → controllers → models); iş, aşama, görev, fatura, ödeme, fotoğraf, talep, bildirim ve rapor modülleri

---

## Güvenlik

- **Rol Bazlı Erişim Kontrolü (RBAC):** Hem API hem arayüz düzeyinde rol denetimi
- **Veri İzolasyonu (Multi-tenant):** İşletmeciler ve çalışanlar yalnızca kendi işletmelerine ait kayıtlara erişebilir
- **Güvenli Dosya Erişimi:** Yüklenen dosyalar herkese açık bir klasörden değil, kimlik doğrulamasından geçen bir uç nokta üzerinden sunulur
- **OTP Güvenliği:** Doğrulama kodları tek kullanımlık ve süre sınırlıdır
- **Şifreleme:** Kullanıcı şifreleri bcrypt ile hash'lenerek saklanır

---

## Geliştirici

**Bu proje bir ekip çalışmasıyla geliştirildi

