# Power BI Projelerim 

Power BI Desktop ile hazırladığım DAX ölçüleri ve dashboard çalışmaları. Her klasörde bir `.pbix` dosyası bulunur. Veriler dosyaların içine gömülüdür, Power BI Desktop ile doğrudan açılıp incelenebilir.

**Araçlar:** Power BI Desktop · DAX · Power Query · Veri modelleme

## 1. DAX Formülleri (Genel)
Temel ve orta seviye DAX fonksiyonlarını tek dosyada topladığım çalışma.
- **Dosya:** [dax-formulleri-genel.pbix](01-dax-genel/dax-formulleri-genel.pbix)
- Toplama ve sayma ölçüleri (`SUM`, `SUMX`, `COUNT`, `DISTINCTCOUNT`)
- Filtre bağlamını değiştiren ölçüler (`CALCULATE`, `FILTER`, `ALL`)
- Oran ve yüzde hesapları (`DIVIDE`)
- Hesaplanmış sütun ile ölçü (measure) farkının uygulamalı karşılaştırması

## 2. DAX Senaryoları
Gerçek iş durumlarına benzeyen farklı DAX senaryosunun çözümü.
- **Dosya:** [dax-5-senaryo.pbix](02-dax-senaryolari/dax-5-senaryo.pbix)
- Her senaryoda iş sorusunu önce tanımlayıp ardından ölçüyü yazdım
- Zaman zekâsı (yıl/ay bazlı karşılaştırma) ve koşullu hesaplamalar
- Tek ölçüyü farklı görsellerde yeniden kullanma

## 3. DAX ve Dashboard: Finansal Veri
Finansal veri seti üzerinde DAX ölçüleri ve özet dashboard.
- **Dosya:** [dax-dashboard-finansal.pbix](03-dax-dashboard-finansal/dax-dashboard-finansal.pbix)
- Gelir, maliyet ve kâr ölçüleri
- Dönemsel karşılaştırmalar ve kartlar, grafikler ile özet sayfa
- Dilimleyicilerle (slicer) filtrelenebilir rapor

## 4. DAX ve Dashboard: Üretim Verisi
Üretim veri seti üzerinde DAX ölçüleri ve özet dashboard.
- **Dosya:** [dax-dashboard-uretim.pbix](04-dax-dashboard-uretim/dax-dashboard-uretim.pbix)
- Üretim miktarı, hata/fire ve verimlilik ölçüleri
- Satır bazlı hesaplamalarda `SUMX` kullanımı
- Ürün ve zaman kırılımlı görseller

## 5. Üretim Analiz Dashboard
Üretim sürecini uçtan uca izleyen çok görselli dashboard.
- **Dosya:** [uretim-analiz-dashboard.pbix](05-uretim-analiz-dashboard/uretim-analiz-dashboard.pbix)
- Üretim, kalite ve verimlilik göstergeleri (KPI kartları)
- Zaman, ürün ve hat bazlı kırılımlar
- Dilimleyiciler ile etkileşimli filtreleme

![Üretim Analiz Dashboard](05-uretim-analiz-dashboard/images/dashboard-1.png)

## 6. İnsan Kaynakları Dashboard
Çalışan verilerini özetleyen İK dashboard'u.
- **Dosya:** [insan-kaynaklari-dashboard.pbix](06-insan-kaynaklari-dashboard/insan-kaynaklari-dashboard.pbix)
- Çalışan sayısı, departman ve pozisyon dağılımı
- Kıdem, yaş ve cinsiyet gibi demografik kırılımlar
- İşten ayrılma / devir oranı gibi İK metrikleri

![İnsan Kaynakları Dashboard](06-insan-kaynaklari-dashboard/images/dashboard-1.png)

## 7. Mağaza Analiz Dashboard
Mağaza bazlı satış ve performans takibi.
- **Dosya:** [magaza-analiz-dashboard.pbix](07-magaza-analiz-dashboard/magaza-analiz-dashboard.pbix)
- Satış, ciro ve kâr göstergeleri
- Mağaza, bölge ve ürün kategorisi karşılaştırmaları
- Zaman serisi grafikleriyle trend analizi

![Mağaza Analiz Dashboard](07-magaza-analiz-dashboard/images/dashboard-1.png)

## 8. Müşteri Memnuniyet Dashboard
Müşteri geri bildirimlerinin analizi.
- **Dosya:** [musteri-memnuniyet-dashboard.pbix](08-musteri-memnuniyet-dashboard/musteri-memnuniyet-dashboard.pbix)
- Memnuniyet puanı ortalamaları ve dağılımı
- Kanal, ürün veya dönem bazlı memnuniyet karşılaştırması
- Düşük puanlı alanları öne çıkaran görseller

---

## DAX Örnekleri

```DAX
Toplam Satış = SUM(Sales[Satış Miktarı])
Toplam Ciro = SUMX(Sales, Sales[Satış Miktarı] * Sales[Fiyat])
Kar Marjı % = DIVIDE([Toplam Kar], [Toplam Ciro])

## `SUM` tek bir kolonu toplar. `SUMX` satır satır hesaplama yapıp sonucu toplar, bu yüzden iki kolonun çarpımı gibi işlemlerde kullanılır.

---

## İletişim
Özlem Okumuş · # powerbi-projeler
Power BI Proje 
