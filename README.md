# Otopark Otomasyonu

Nesne Tabanlı Programlama dersi projesi. Java Swing ile yazılmış, 16 slotluk (10 normal, 2 engelli, 4 elektrikli şarj) bir akıllı otopark kontrol uygulaması.

## Özellikler
- Araç tipleri: otomobil, motosiklet, minibüs, engelli aracı, elektrikli araç
- Araca uygun slotu otomatik seçme (şarj / engelli / normal)
- Araç tipine göre sabit tarife (ilk saat + ek saat)
- Timer ile saatlik otomasyon (3 saniye = 1 saat)
- Doluluk oranı, çıkış sayısı ve toplam kazanç göstergeleri
- Hata yönetimi: plaka doğrulama, özel `OtoparkDoluException`

## Tarife
| Araç tipi | İlk saat | Sonraki her saat |
|---|---|---|
| Otomobil | 100 TL | +25 TL |
| Minibüs | 150 TL | +50 TL |
| Motosiklet | 50 TL | +15 TL |
| Elektrikli araç | 120 TL | +30 TL |
| Engelli aracı | 50 TL | +10 TL |

## Çalıştırma
IntelliJ IDEA'da klasörü açın (JDK 8+) ve `src/Main.java` dosyasını çalıştırın.

## Paket yapısı
- `model`: Arac (abstract) ve alt sınıfları, Slot
- `servis`: OtoparkYoneticisi, OtoparkDoluException
- `arayuz`: AnaPencere, AracGirisDiyalog
- `bilesenler`, `Tasarımlar`: tema ve hazır tasarım sınıfları

## Not
Proje ders kapsamında geliştirilmiştir; kodun hazırlanmasında üretken yapay zekâ (Claude) kullanılmıştır, ayrıntılar proje raporunda belirtilmiştir.
