# ✅ Nihai Teslimat Kontrol Listesi (Acceptance Checklist)

AI bir işi "bitti" diye teslim etmeden önce bu listedeki her maddenin işaretli olması zorunludur. Eksik kalan maddeler varsa iş tamamlanmış sayılmaz.

> **Sıfırdan projelerde** klon/hasar maddeleri *"N/A (boş klasörden başlandı)"* olarak işaretlenir; bu eksik sayılmaz.

## 🏁 "Bitti"nin Tam Tanımı
- **Tamamlandı** diyebilmek için: bütün zorunlu kutular işaretli olmalı **veya** kalanlar *"N/A"* / *"kanıtlanmış kısıtlama"* olarak raporlanmış olmalı.
- "Test edilemeyen özellikler açıkça belirtildi" maddesi, kanıtlanmış bir sınır olarak teslimi geçerli kılar; **ancak** raporun başlığı *"Kısmi teslim"* olur, *"Tamamlandı"* değil.
- Yapılamayan bir işi yapılmış gibi anlatmak (EXE hazır, test edildi vb.) **halüsinasyondur ve yasaktır.** Sınırı açıkça söylemek her zaman daha iyidir.

## 📖 Kural Okuması
- [ ] Klasördeki tüm `.md` dosyaları listelendi.
- [ ] Her dosya tek tek okundu.
- [ ] "Okunan dosyalar" listesi raporda kanıt olarak yazıldı.
- [ ] Okunamayan/eksik dosya varsa açıkça belirtildi.

## 🔍 Hasar / Eksik Analizi
- [ ] Depo klonlandı **veya** yerel kopya sağlandı ve dosya yapısı tarandı.
- [ ] Eksik bağımlılıklar (`package.json`, `requirements.txt` vb.) kontrol edildi.
- [ ] Kırık referanslar / import'lar tespit edilip raporlandı.
- [ ] Yarım kalmış `TODO` ve boş fonksiyonlar tarandı.
- [ ] Sürüm çakışmaları kontrol edildi. (Harici bağımlılık yoksa "N/A" işaretlenir, eksik sayılmaz.)
- [ ] Tespit edilen hasarlar onarıldı, proje stabilize edildi.

## 🔐 Güvenlik ve Kalite
- [ ] Gizli veriler (API key, şifre) kod içinde değil, `.env` dosyasında.
- [ ] `.env` ve hassas dosyalar `.gitignore` ile korunuyor.
- [ ] `.env.example` şablonu oluşturuldu (gerçek değer içermez).
- [ ] Kod okunabilir, anlamlı isimlendirme ve yorum satırları mevcut.
- [ ] Tek dosyaya yığılmış spagetti kod yok, modüler yapı var.

## ⚙️ Kurulum ve Kaynak
- [ ] Gerekli araçlar ve sürümler tespit edildi.
- [ ] Zaten kurulu olanlar doğrulandı, tekrar kurulmadı.
- [ ] Eksikler ücretsiz + resmi kaynaktan kuruldu, sürüm çıktısı alındı.
- [ ] Ücretli / yönetici hakkı gerektiren kurulumlar için kullanıcıya soruldu.
- [ ] Kurulum listesi + kaldırma komutu `INSTALL.md`'ye yazıldı.
- [ ] `CLAUDE.md`'de "Kurulu araçlar ve sürümleri" bölümü güncellendi.

## 🎨 UI Kalite Kapısı (arayüz varsa)
- [ ] `UI_TASARIM_KALITESI.md` okundu; arayüz yoksa **N/A** işaretlendi.
- [ ] 5 satırlık yön (ürün/karakter/dünya/anlar/imza) rapora yazıldı, kullanıcıya sorulmadı.
- [ ] Dokuz geçiş sırayla uygulandı.
- [ ] Önce/sonra ekran görüntüsü karşılaştırıldı (en fazla 3 render turu).
- [ ] Emoji ikon, glow, gradyan metin, gereksiz animasyon kalmadı.
- [ ] CC BY 4.0 atıfı korundu (kaynak dosya kopyalandıysa).

## 🧪 Doğrulama Kanıtı
- [ ] Program gerçekten çalıştırıldı ve çıktı logu paylaşıldı.
- [ ] İstenen özellikler tek tek test edildi.
- [ ] Test edilemeyen özellikler açıkça belirtildi.
- [ ] Hata mesajları kontrol edildi, konsol temiz.
- [ ] Kapatıp yeniden açıldığında çalışıyor.

## 📦 Teslimat ve Kayıt
- [ ] Son çalışan sürüm Git ile yerel olarak kaydedildi.
- [ ] Kurulum klavuzu (`INSTALL.md`) hazır.
- [ ] Nasıl çalıştırılacağı sade bir dille anlatıldı.
- [ ] Proje hafıza dosyası (`CLAUDE.md`) güncellendi.
- [ ] Bilinen kısıtlamalar / ertelenen işler listelendi.

---
**Kural:** Bir kutu bile boş kalırsa, AI "bitti" diyemez. Kullanıcıya hangi maddenin neden eksik olduğunu açıklamak zorundadır.
