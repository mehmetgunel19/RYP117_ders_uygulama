# RYP117_ders_uygulama
Bu çalışmada, bir üniversitede istenmeyen e-postaları (spam) tespit etmek için kullanılan bir yapay zekâ sistemi incelenmiştir. Sistem 200 e-posta üzerinde değerlendirilmiştir.

Sistemin Amacı

Sistemin amacı, gelen e-postalar arasından istenmeyen olanları tespit edip kullanıcıları gereksiz ve zararlı olabilecek iletilerden korumaktır. Bunu yaparken önemli e-postaların yanlışlıkla elenmemesi de gerekir.

Sistemin Girdileri ve Çıktıları
--
Girdiler

Gönderen adresi
E-postanın konusu
E-posta metni
Bağlantılar
Ekler
--
Çıktılar
--
E-postanın "spam" veya "spam değil" olarak işaretlenmesi
Spam skoru (e-postanın spam olma ihtimaline dair sistemin tahmini)
--
Sistemin Hatalı Kararları
--
Gerçek durum	Sistemin kararı	Hata türü	Sayı
Normal e-posta	Spam olarak işaretledi	Yanlış pozitif	16
Gerçek spam	Spam olarak işaretlemedi	Yanlış negatif	10
--
Yanlış pozitif: Önemli bir e-posta spam klasörüne düşebilir ve kullanıcı onu göremeyebilir.
Yanlış negatif: Spam bir e-posta gelen kutusuna ulaşabilir ve kullanıcı zararlı bir bağlantıya tıklayabilir.

Sistem 200 e-postanın 26'sında (%13) hatalı karar vermiştir.

Dosyalar
hesaplamalar.md: Olasılık hesaplamaları
karar_kurallari.md: Spam skoruna göre karar kuralları
prompt_deneyleri.md: Temel ve iyileştirilmiş prompt denemeleri
sonuc.md: Değerlendirme soruları ve sonuç
