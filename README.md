# istanbul-pano-veri

[İstanbul Pano](https://mono-design.com/istanbul.html) için her sabah otomatik güncellenen açık veri: haberler, kültür etkinlikleri, vizyondaki filmler ve Kadıköy çevresi nöbetçi eczaneler.

Veriyi Claude derliyor; her sabah web kaynaklarından toplayıp `istanbul-veri.json` dosyasını güncelliyor. Hava durumu bu dosyada yok, sayfa onu her açılışta Open-Meteo'dan canlı çekiyor.

## Dosya

`istanbul-veri.json` — sayfa açılışta bu adresten okur:
`https://raw.githubusercontent.com/onur-umut/istanbul-pano-veri/main/istanbul-veri.json`

| Alan | İçerik | Satır biçimi |
|---|---|---|
| `updated`, `updated_text` | Derleme zamanı (ISO ve okunur) | |
| `news` | Şehir haberleri | `[kategori, tarih, başlık, özet, https bağlantısı, kaynak]` |
| `culture.week` | Haftanın programı | `[üst satır, alt satır, başlık, mekân/açıklama, etiket]` |
| `culture.upcoming` | Yaklaşan büyük etkinlikler | `["YYYY-MM-DD", başlık, mekân/saat]` |
| `cinema.films` | Filmler | `[1 = bu hafta / 0 = önceki, ad, özgün ad/yönetmen, tür/oyuncular, salon/seans]` |
| `cinema.halls` | Salonlar | `[ad, adres, [seanslar], https bağlantısı]` |
| `pharmacies.districts` | İlçe → nöbetçi eczaneler | `[ad, adres, tel (rakam), tel (yazım), semt etiketi, 1 = Göztepe çevresi]` |
| `culture.lede`, `cinema.lede`, `pharmacies.lede` | Bölüm açıklamaları | metin |

Kaynaklar: Anadolu Ajansı, Hürriyet, Salt, Arter, Müze Gazhane, bilet siteleri, Beyazperde, İstanbul Eczacı Odası verisi (Gazete Vatan). Nöbet listeleri gün içinde değişebilir; gitmeden önce telefonla teyit edin.
