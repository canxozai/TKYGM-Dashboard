# Tersaneler ve Kıyı Yapıları İstatistikleri Dashboard

Bu proje, **T.C. Ulaştırma ve Altyapı Bakanlığı - Tersaneler ve Kıyı Yapıları Genel Müdürlüğü (TKYGM)** istatistik portalı ([tkygmistatistikleri.uab.gov.tr](https://tkygmistatistikleri.uab.gov.tr/)) için hazırlanmış modern, etkileşimli ve kurumsal temaya tam uyumlu bir canlı istatistik dashboard'udur.

---

## 🎯 İçerilen 9 Temel Metrik
1. **Toplam Tesis Sayısı (Grand Total Master Card)**
2. **Liman Tesisi Sayısı**
3. **Balıkçı Barınağı Sayısı**
4. **Yat Limanı / Yat Yanaşma Yeri / Marina Sayısı**
5. **Tersane Sayısı**
6. **Tekne İmal ve Çekek Yeri Sayısı**
7. **Yüzer Havuz Sayısı**
8. **Kuru Havuz Sayısı**
9. **Gemi Geri Dönüşüm Tesisi Sayısı**

---

## 📁 Proje Dosyaları

| Dosya Adı | Açıklama |
| :--- | :--- |
| **`index.html`** | Bağımsız (standalone) çalışan, tüm filtreleme, arama, dışa aktarma (CSV) ve canlı veri senkronizasyonuna sahip ana dashboard. |
| **`embed-snippet.html`** | Mevcut sitenizin anasayfa veya alt sayfasına doğrudan yapıştırabileceğiniz izole (scoped) HTML/CSS/JS gömme parçası. |
| **`README.md`** | Kullanım ve entegrasyon kılavuzu. |

---

## 🔄 Canlı Veri Çekme (Live Sync) Nasıl Çalışır?

Dashboard açıldığında veya sağ üstteki **"Anlık Veriyi Yenile"** butonuna basıldığında:
1. `fetch('/web-api/istatistikler?_t=' + Date.now())` isteği ile güncel veriyi sorgular.
2. Yeni sayılar sunucudan geldiğinde tüm sayaçlar sayma animasyonuyla (counter-up) güncellenir ve grafikler reaktif olarak yeniden çizilir.
3. Sunucuya erişilemeyen veya yerel test ortamlarında ise en güncel resmi veri tabanını (fallback cache) kesintisiz olarak görüntüler.

---

## 🚀 Siteye Entegrasyon Yöntemleri

### Yöntem 1: Doğrudan Sayfa İçine Gömme (Tavsiye Edilen)
`embed-snippet.html` dosyasının içeriğini kopyalayıp sitenizin anasayfasında istenen alana yapıştırabilirsiniz. Sınıf adları ve değişkenler sitenin diğer stillerine müdahale etmeyecek şekilde izole edilmiştir.

### Yöntem 2: iFrame ile Ekleme
```html
<iframe src="/dashboard/index.html" width="100%" height="950px" frameborder="0" style="border:none; overflow:hidden;"></iframe>
```

---

## 🎨 Tasarım Özellikleri
- **Kurumsal Renkler:** UAB Camgöbeği (`#00adef`), Koyu Denizcilik Laciverti (`#0b2545`), Turkuaz (`#30D5C8`).
- **Tipografi:** Google Fonts *Figtree* & *Poppins*.
- **Grafikler:** Chart.js ile interaktif Donut, Bar ve Line grafikleri.
- **Dışa Aktarma:** Tek tıkla Türkçe karakter destekli UTF-8 CSV indirme.
