# cekcoz — Tahtada "çek, çöz"

> **Tahtadaki soruyu çerçevele, sanal kalem senin yerine çözsün.**

cekcoz, akıllı tahtada öğretmenin parmağıyla seçtiği sorudan yaklaşık bir dakikada Türkçe seslendirilmiş, adım adım bir çözüm videosu üretir. Bu depo tanıtım amaçlıdır; kaynak kod herkese açık değildir.

![Sanal kalem soruyu işaretler, işlemi sağ tarafa el yazısıyla yazar](img/video-kalem.png)

**▶ Örnek çözüm** (sesli tam video: [ornek-cozum.mp4](img/ornek-cozum.mp4))

[![Örnek çözüm videosu](img/ornek-cozum.gif)](img/ornek-cozum.mp4)

## Nasıl çalışır?

1. Öğretmen tahtadaki yüzen düğmeye dokunur ve soruyu parmağıyla çerçeveler.
2. Sunucu soruyu okur, çözer ve videoyu hazırlar. Ders bu sırada devam eder.
3. Düğme yeşile döner; dokununca video tam ekran oynar.

| Menü | Soru seçimi | Geçmiş videolar |
|---|---|---|
| ![Menü](img/tahta-menu.png) | ![Soru seçimi](img/tahta-soru-sec.png) | ![Geçmiş](img/tahta-gecmis.png) |

## Özellikler

- **Sanal kalem:** Verilenlerin altını çizer, şıkları eler, cevabı daire içine alır.
- **Doğrulama:** Matematik cevapları SymPy ile ayrıca kontrol edilir. Doğrulanamayan çözümde videoda "Doğrulanmadı" yazar.
- **Uydurmaz:** Okunamayan soru için çözüm üretmez.
- **Adım adım kontrol:** Önceki, tekrar ve dur düğmeleri video boyunca görünür.
- **Öğretmen geri bildirimi:** Her çözüm 👍 ya da 👎 ile işaretlenir.
- **Gizlilik:** Sunucuya yalnız öğretmenin seçtiği bölge gider.

| Çözüm adımı | Cevap ekranı |
|---|---|
| ![Adım](img/video-adim.png) | ![Cevap](img/video-cevap.png) |

## Son Güncellemeler

- **27 Aralık 2026:** Tahta istemcisi ve video üretimi için kararlılık ve güvenlik iyileştirmeleri.

## Geliştirici ve Okul

**Şehit Murat Ustaoğlu Anadolu Lisesi** — Kurşunlu / Çankırı  
Geliştirici: **Atakan Ünver** · [Diğer projeler](https://github.com/atakanunver/atakanunver)
