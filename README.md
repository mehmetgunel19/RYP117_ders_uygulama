# RYP117 Ders Uygulama: Yapay Zekâ ile Spam E-posta Tespiti

Bu çalışmada, bir üniversitede spam e-postaları tespit eden bir yapay zekâ sistemi 200 e-posta üzerinden incelenmiştir.

## Sistemin Amacı
İstenmeyen e-postaları tespit edip kullanıcıları gereksiz ve zararlı olabilecek iletilerden korumak.

## Girdiler ve Çıktılar
**Girdiler:**
- Gönderen adresi
- Konu
- E-posta metni
- Bağlantılar ve ekler

**Çıktılar:**
- "Spam" veya "spam değil" kararı
- Spam skoru

## Hatalı Kararlar
| Gerçek durum | Sistemin kararı | Hata türü | Sayı |
|---|---|---|---|
| Normal e-posta | Spam | Yanlış pozitif | 16 |
| Gerçek spam | Spam değil | Yanlış negatif | 10 |

Yanlış pozitifte önemli bir e-posta gözden kaçabilir. Yanlış negatifte ise zararlı bir e-posta gelen kutusuna ulaşabilir. Sistem 200 e-postanın 26'sında (%13) hata yapmıştır.

Normal bir e-posta acil ifadeler veya bağlantı içerdiğinde yanlışlıkla spam sayılabilir. Spam bir e-posta ise resmi bir duyuruya benzediğinde ya da yeni bir yöntem kullandığında gözden kaçabilir.

## Dosyalar
- [Hesaplamalar](hesaplamalar.md)
- [Karar kuralları](karar_kurallari.md)
- [Prompt deneyleri](prompt_deneyleri.md)
- [Sonuç](sonuc.md)
