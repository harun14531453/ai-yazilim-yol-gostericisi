# 🎨 UI Tasarım Kalite Kapısı (unslop Uyarlaması)

> **Atıf / Credit:** Bu dosya, Damir Sokolovsky ([@heydamir](https://x.com/heydamir)) tarafından yazılan **unslop** çalışmasının ilkelerinden uyarlanmıştır. Lisans: **CC BY 4.0**. Kaynak: https://github.com/heydamir/unslop/tree/main/skills/unslop
> Birebir kopya değildir; bizim "sade Türkçe + otonom + kanıtlı teslim" sistemimize göre sadeleştirilmiştir. Atıf kaldırılamaz.

---

## 🎯 Ne zaman devreye girer?

- **Web / arayüz işleri** (React, Tailwind, HTML, CSS): zorunlu.
- **Android / masaüstü arayüzleri:** ilkeler (boşluk, renk, tipografi, ikon, hareket) uygulanır; kod örnekleri platforma göre yorumlanır.
- **Backend / CLI / kütüphane:** ilgisi yok → `KONTROL_LISTESI.md`'de **N/A** işaretlenir.

## ⚖️ Otonom Mod Uyum Kuralı (önemli)

Kaynak çalışma, yönü kullanıcıya gösterip **cevabını beklemeyi** ister. **Biz beklemeyiz** (`ORCHESTRATOR.md` soru yasağı üstündür).

AI arayüzü değiştirmeden önce kendi yönünü belirler ve rapora **5 satır** yazar:

1. **Ürün:** Ne yapar, kim için? (1 cümle)
2. **Karakter:** 2-3 somut kelime (`sakin, kesin, biraz sıcak` gibi). `modern, temiz, premium, sleek` yasaktır.
3. **Dünya:** Ürünün doğal olarak ait olduğu yer/malzeme (not defteri, ölçü aleti, harita vb.).
4. **Anlar:** Renk ve detayın yoğunlaşacağı 1-2 nokta (grafik, nesne, görsel).
5. **İmza:** Sadece bu ürüne ait küçük bir tekrar eden detay.

Sonra **soru sormadan devam eder**; yönü raporda kanıt olarak bırakır.

---

## 🔄 Dokuz Geçiş (sırayla, bütün ekrana)

| # | Geçiş | Uygulanacak kurallar |
|---|---|---|
| 1 | **Boşluk** | Her şey 4px ızgarada. Aynı öğe aynı boyutta. Grup içi boşluk < gruplar arası boşluk. İkonlar/labeller/sayılar hizalı. `mt-[13px]` gibi tek seferlik değerler kaldırılır. |
| 2 | **Renk** | Tek nötr rampa, 3 metin rolü (ana/ikincil/sessiz), chrome'da **tek** vurgu rengi. Metin-vurgu kontrastı en az 4.5:1. Renk gradyanı, glow, renkli gölge, arka plan blob'u yok. Borderlar %6-10 opaklıkta ince çizgi. |
| 3 | **İkon** | Emoji ikon veya etiket süsü yok → tek set (varsa projenin, yoksa lucide). 16-18px, 1.5 stroke, metin rengi, sabit kutu genişliği. |
| 4 | **Metin** | Ünlem yok, selamlama başlığı yok, `supercharge/seamless/magic/AI-powered` gibi hype yok. Kısa etiketler. Doğrulanamayan iddia (`10x faster`, `10.000+ ekip`) kaldırılır veya kullanıcı onayı olmadan yazılmaz. Sahte veri gerçek gibi görünür. |
| 5 | **Tipografi** | 1 ana font + en fazla 1 yardımcı. Ağırlık 400/500/600. Sentence case; büyük harf + geniş harf aralığı yasak. Sayılar `tabular-nums`. İtalik yok, küçük yazıda negatif harf aralığı yok. |
| 6 | **Düzen** | Bölüm sırası korunur. Uygulama ekranı doldurur; sidebar 240-280px, içerik 1440-1600px ile sınırlı. Tek ana eylem + en fazla bir ikincil. Mobilde okuma sırası, sıkıştırılmış masaüstü değil. |
| 7 | **Detay** | İç radius = dış radius − padding (en az 4). Sayaçlar/meta sessiz metin. Grafiklerde tek vurgu, anlamlı veri. Tablo başlık/değer/seçim/focus durumları birbirinden ayırt edilebilir. |
| 8 | **Görseller** | Dekoratif dolgu (blob, orb, glow ızgara, holografik nesne) yok. Gerçek ürün önizlemesi veya ürün dünyasından bir nesne. Görsel aracı varsa sahne üretilir; yoksa kodla kurulur, eksik için doğru boyutlu alan bırakılır ve rapora yazılır. |
| 9 | **Hareket** | Sebepsiz döngü/bounce/parallax yok. `transition-colors` gibi isimli geçişler. Tek easing, az sayıda süre. Yüklemede en fazla bir giriş animasyonu. `width/height/top/left` animasyonu yok. |

---

## 🧪 Kanıt Standardı

1. Mümkünse ekranı aç, **önce görüntüsünü** al.
2. Dokuz geçişi uygula.
3. **Sonra görüntüsünü** al; önce/sonra karşılaştır.
4. En fazla **3 render turu** yap; her turun çıktısını rapora koy.
5. Kontrol listesini işaretle: aynı öğeler aynı boyutta mı? Tek vurgu rengi mi? Emoji kaldı mı? Kontrast yeterli mi?

> Kanıt olmadan "tasarımı düzelttim" demek yasaktır (bkz. `QUALITY_AND_SECURITY.md`).

## 🎬 Opsiyonel: Hikâye Videosu

Kaynak çalışmadaki 10 saniyelik "kendini düzelten ekran" videosu **varsayılan olarak yapılmaz**. İstenirse:
- Playwright + ffmpeg gerekir → `KURULUM_REHBERI.md` kuralları uygulanır; **izinsiz kurulum yok**.
- Araçlar yoksa *"video yapılamadı, eksik: Playwright/ffmpeg"* denir; sessizce geçilmez.
- Videoda `unslop by @heydamir` kredisi bulunur (CC BY 4.0 şartı).

---

## ⛔ Yasaklar

- Ürün adını değiştirmek, özellik/uydurma veri eklemek.
- Bölüm sırasını değiştirmek (kullanıcı açıkça istemedikçe).
- Kaldırılan süsü başka bir trendle değiştirmek (glass, grain, neon, bento).
- Her ürüne aynı görünümü vermek; yön üründen gelir, alışkanlıktan değil.
- Atıfı silmek.

---
*Bu modül, "çalışan kod" ile "iyi tasarlanmış arayüz" arasındaki boşluğu kapatır; disiplin ve kanıt kuralları aynen geçerlidir.*
