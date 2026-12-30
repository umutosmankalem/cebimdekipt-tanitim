<p align="center">
  <a href="https://cebimdekipt.com"><img src="gorseller/kapak.jpg" alt="CebimdekiPT: Tabağın da antrenmanın da cebinde" width="820"></a>
</p>

# CebimdekiPT

Türkçe beslenme ve antrenman takip uygulaması. Yediğini ev ölçüsüyle yazarsın, kalorisini ve proteinini görürsün. Sonra programını açar, setlerini işaretlersin.

**Durum:** Android sürümü test aşamasında, yakında Google Play'de. &nbsp;·&nbsp; **[cebimdekipt.com](https://cebimdekipt.com)**

> Bu depo uygulamanın tanıtımıdır. Kaynak kodu kapalıdır, burada yer almaz.

## Ekranlar

<img src="gorseller/ekranlar.png" alt="Dört ekran: günlük özet, lahmacun porsiyonu, antrenman defteri ve boks programı">

## Neler yapıyor?

**Beslenme**
- Türk yemekleri ve ev ölçüleri: kase, kaşık, dilim, adet
- Barkod okuma, kendi gıdanı ekleme, su ve kilo takibi
- Kişiye göre kalori ve makro hedefi

**Antrenman**
- 147 hareket, 14 hazır program; boks, yüzme, koşu ve futbola özel olanlar dahil
- Set defteri, dinlenme sayacı, rekorlar, kendi programını yazma

**Her yerde**
- İnternetsiz çalışır, bağlanınca eşitlenir
- Reklam yok; verini indirebilir ya da hesabınla birlikte silebilirsin

**Hazırlanan Premium özellikler:** cümleyle yemek ekleme, yapay zekâyla kişiye özel program, ağırlık önerisi, öğün planı.

## Site

<p align="center">
  <a href="https://cebimdekipt.com"><img src="gorseller/site.webp" alt="Sitede yemekler tabağa ekleniyor, gün saat saat ilerliyor, bara plaka takılıyor" width="300"></a>
</p>

Sitedeki tabak, halter ve programlar dokununca çalışır. Gösterdikleri yemek ve program verisi uygulamanınkiyle aynıdır.

## Nasıl yapıldı?

| Bölüm | Teknoloji |
|---|---|
| Uygulama | React Native, Expo, TypeScript |
| Telefondaki veri | SQLite, önce çevrimdışı çalışan eşitleme |
| Sunucu | Supabase: PostgreSQL (satır düzeyinde erişim kuralları), Deno fonksiyonları |
| Site | Kütüphanesiz HTML, CSS, JavaScript; Cloudflare |
| Kalite | 7.000'den fazla otomatik test, her değişiklikte GitHub Actions |

Yapay zekâ destekli geliştirme araçlarıyla geliştiriliyor.

---

**CebimdekiPT is a Turkish nutrition and workout tracker**, built offline-first with React Native, Expo and Supabase. The Android version is in testing and coming soon to Google Play. This is a showcase repository; the source code is private.

© 2026 osy.CO · Tüm hakları saklıdır · [destek@cebimdekipt.com](mailto:destek@cebimdekipt.com)

<sub>Tıbbi bir cihaz değildir, teşhis veya tedavi sunmaz.</sub>
