# Leyla ile Mecnun Bilgi Yarışması

*Leyla ile Mecnun* dizisinin 7 sezonundan ve karakterlerinden derlenmiş, **357 soruluk**, tekrar etmeyen bir soru-cevap oyunu.

**▶ Hemen oyna: https://zeynepkaya28.github.io/leyla-ile-mecnun-bilgi-yarismasi/**

Hayran yapımıdır, resmi değildir.

## Özellikler

- 1, 2 ve 3. sezonlardan, Exxen döneminden (4-7. sezon) ve karakterler/oyuncular hakkında sorular
- Her cevaptan sonra bölüm bilgisi ve ayrıntı notu
- Sorulan sorular tarayıcıda hatırlanır; havuz bitmeden aynı soru gelmez
- Tek kişilik ya da 2-4 kişilik sıralı mod
- Süresiz, 20 saniye ve 10 saniye seçenekleri (hızlı cevaba bonus puan)
- Yarı yarıya ve pas geç jokerleri, seri bonusu
- Ses efektleri (açılıp kapatılabilir)
- En iyi 5 skorluk rekor tablosu
- Karakter ve eşya simgeleri (Nurten'in kurabiyesi, Erdal Bakkal'ın çayı, Kamil'in topu, Arda'nın Eyfel Kulesi...)
- Klavye: 1-4 cevap, Enter sonraki soru

## Nasıl oynanır

En kolayı oyunu [tarayıcıda açmak](https://zeynepkaya28.github.io/leyla-ile-mecnun-bilgi-yarismasi/); telefonda da bilgisayarda da çalışır.

İstersen depoyu indirip `index.html` dosyasını tarayıcıda da açabilirsin. Kurulum gerekmez.

## Dosyalar

- `index.html`: Oyunun kendisi (tek dosya, sorular içinde)
- `kaynak/sorular.js`: Soru havuzu. Her satır şu biçimde: `[soru, doğru cevap, yanlış 1, yanlış 2, yanlış 3, bölüm, bilgi notu, grup]`
- `kaynak/sablon.html`: Oyunun şablonu. `/*SORULAR*/` yerine `sorular.js` içeriği konarak `index.html` üretilir.

`index.html` dosyasını yeniden üretmek için:

```bash
python3 -c "s=open('kaynak/sablon.html').read();open('index.html','w').write(s.replace('/*SORULAR*/',open('kaynak/sorular.js').read()))"
```

## Kaynaklar

Sorular TheTVDB bölüm özetlerinden, TVmaze oyuncu listesinden ve leylailemecnun.net karakter listesinden hazırlanmıştır. Bölüm adları ve sezon numaraları TheTVDB sıralamasını izler.
