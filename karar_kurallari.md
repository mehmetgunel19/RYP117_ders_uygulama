# Karar Kuralları

## Karar Aralıkları
| Spam skoru | Karar |
|---|---|
| %80 ve üzeri | Doğrudan spam klasörüne gönder |
| %40 ve üzeri, %80'den düşük | İnsan kontrolüne yönlendir |
| %40'tan düşük | Gelen kutusunda bırak |

## Kuralların Uygulanması
| E-posta | Spam skoru | Karar |
|---|---|---|
| A | %95 | Spam klasörü |
| B | %72 | İnsan kontrolü |
| C | %42 | İnsan kontrolü |
| D | %15 | Gelen kutusu |
| E | %83 | Spam klasörü |

## Eşikleri Neden Seçtim?
- **%80:** Önemli bir e-postanın yanlışlıkla spam klasörüne gitmemesi için otomatik eleme eşiğini yüksek tuttum.
- **%40–%80:** Bu aralıkta sistem yeterince emin değil, bu yüzden karar bir insana bırakılmalı.
- **%40 altı:** Spam olma ihtimali düşük görüldüğü için e-posta gelen kutusunda kalabilir. Yine de bazı spam'ler gözden kaçabilir.

İstisna: Şifre veya hesapla ilgili e-postalar, skoru %80 ve üzeri olsa bile insan kontrolüne yönlendirilir.
