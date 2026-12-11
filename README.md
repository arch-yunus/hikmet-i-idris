# 🌌 HİKMET-İ İDRİS (The Wisdom of Idris)

![Banner](assets/banner.png)

**HİKMET-İ İDRİS**, insanlık tarihinin ilk muallimlerinden biri kabul edilen Hz. İdris’e (Enoş/Hermes) atfedilen kadim ilimlerin; modern astronomi, matematik ve felsefe düzleminde dijital bir izdüşümünü oluşturmayı amaçlayan kapsamlı bir dokümantasyon ve araştırma projesidir.

Bu repo, "Göklerin Sırrı" (Necm İlmi) ile "Yeryüzünün Düzeni" (Yazı ve Mimari) arasındaki kayıp köprüleri kurmayı hedefler.

---

## 📜 Proje Manifestosu

Geleneksel kaynaklarda Hz. İdris, insanlığın medeniyet yolculuğunda birçok "ilk"in başlatıcısıdır. Bu proje, aşağıdaki üç temel sütun üzerine inşa edilmiştir:

1.  **Gözlem ve Hesap (Necm):** Yıldızların rotalarını, zamanın döngülerini ve gök mekaniğini anlamak.
2.  **Kayıt ve Aktarım (Kalem):** Bilgiyi sembollere dökerek kalıcı hale getirmek.
3.  **Ölçü ve Biçim (Hikmet):** Mimari, terzilik ve şehircilikte göksel nizamı esas almak.

---

## 🗂️ Repository Yapısı ve Klasör Hiyerarşisi

### 1. [Astronomi-ve-Necm /](Astronomi-ve-Necm/) (Celestial Mechanics)
Bu bölüm, gök cisimlerinin hareketlerini ve kadim hesaplama yöntemlerini içerir.
*   **[Menzil-Analiz](Astronomi-ve-Necm/Menzil-Analiz/):** Ay'ın 28 menzili ve bu menzillerin mevsimsel etkileri.
*   **[Felekler-Kuramı](Astronomi-ve-Necm/Felekler-Kurami/):** Klasik 7 katlı gök modelinin (Yedi Seyyare) matematiksel modellemesi.
*   **Zic-Arşivi:** Tarihi yıldız cetvellerinin dijital veri setlerine (JSON/CSV) dönüştürülmüş halleri.

### 2. [Kalem-ve-Kelam /](Kalem-ve-Kelam/) (The Science of Script)
Yazının ve sembolizmin kökenlerine dair araştırmalar.
*   **[Hermetik-Sembolizm](Kalem-ve-Kelam/Hermetik-Sembolizm/):** İdrisî gelenekteki simge ve işaretlerin analizi.
*   **[Etimoloji-Dersleri](Kalem-ve-Kelam/Etimoloji-Dersleri/):** "İdris" (ders veren) isminin kökeni ve farklı dillerdeki (Enoch, Hermes, Thoth) karşılıkları.

### 3. [Mizan-ve-Mimari /](Mizan-ve-Mimari/) (Measure and Order)
Ölçü birimleri, haritacılık ve ilk şehirlerin planlama mantığı.
*   **[Ulu-Planlar](Mizan-ve-Mimari/Ulu-Planlar/):** Hz. İdris'e atfedilen şehir planlama ilkeleri.
*   **[Altın-Oran-Uygulamaları](Mizan-ve-Mimari/Altin-Oran-Uygulamalar/):** Doğadaki ve mimarideki kutsal geometrinin teknik incelemeleri.

---

## 📚 Kapsamlı Araştırma Notları

### Hz. İdris ve Necm İlmi Hakkında
Hz. İdris, tefsir ve tarih kaynaklarında (Taberi, İbn Kesir) gökyüzü ilmini bir vahiy disiplini olarak sistemleştiren ilk kişi olarak geçer. Necm İlmi, modern astrolojinin ötesinde bir "zaman okuma" sanatıdır. 

*   **İlk Gözlem:** Yıldızların yükseliş ve batışlarını hesaplayarak, ekim ve hasat zamanlarını belirleyen ilk takvimi oluşturmuştur.
*   **Yüksek Makam:** Kur'an-ı Kerim'de belirtilen *"Onu yüksek bir mekana yükselttik"* (Meryem, 57) ayeti, hem manevi mertebesini hem de gök katlarındaki derin bilgisini simgeler.

### Hermetik Geçişler
Proje, Hz. İdris figürünü sadece teolojik bir çerçevede değil, aynı zamanda medeniyetler arası bir "Bilgelik Arketipi" olarak inceler:
*   **Antik Mısır (Thoth):** Yazı, büyü ve zamanın tanrısı.
*   **Antik Yunan (Hermes):** Tanrıların habercisi, simya ve bilgeliğin koruyucusu.
*   **Sümer ve Babil:** Yıldız gözlemciliği ve matematiksel astronominin kökleri.

---

## 🛠️ Teknik Uygulama ve Veri Analizi

Bu repoda sadece teorik bilgi değil, aynı zamanda şu teknik araçlar geliştirilmektedir:

*   **Ephemeris Hesaplayıcı:** Belirli tarih aralıklarındaki gezegen konumlarını kadim terminoloji ile eşleştiren scriptler.
*   **Sembol Tanıma:** Antik yazma eserlerdeki astrolojik sembolleri sınıflandıran görüntü işleme modelleri (gelecek planı).

```python
# Örnek: Geleneksel Bir Menzil Hesaplama Mantığı
def menzil_hesapla(boylam):
    # 360 derecelik ekliptik dairenin 28 menzile bölünmesi
    menzil_derecesi = 360 / 28
    return int(boylam / menzil_derecesi)
```

---

## 🤝 Katkı Sağlama Rehberi

**HİKMET-İ İDRİS** projesine katkıda bulunmak isteyen araştırmacıların şu adımları izlemesi beklenir:
1.  **Kaynak Belirtme:** Eklenen tüm bilgiler muteber bir kaynağa (kitap, makale, yazma eser) dayandırılmalıdır.
2.  **Disiplinlerarası Yaklaşım:** Sadece dini değil, tarihsel ve bilimsel veriler de teşvik edilir.
3.  **Temiz Kod/Veri:** Veri setleri ve kodlar, projenin "düzen ve ölçü" ilkesine uygun şekilde standardize edilmelidir.

---

## 📄 Lisans

Bu proje, bilginin evrensel olduğu ve saklanmaması gerektiği inancıyla **Creative Commons Attribution 4.0 International (CC BY 4.0)** lisansı ile lisanslanmıştır.

> *"Göklerin ve yerin mülkü Allah'ındır. Hikmet ise O'nun dilediğine verdiği bir nurdur."*

---

**HİKMET-İ İDRİS** - *Kadim Bilginin Modern Arşivi.*

<!-- ARAT-DYNAMICS-BRAND -->
<p align="center">
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-SOFTWARE%20%26%20OPEN%20SOURCE-111827?style=for-the-badge" alt="Software & Open Source" />
  </a>
</p>

<p align="center">
  <strong>BUILDING WHAT COMES NEXT</strong><br/>
  <sub>Designed &amp; engineered by <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> · Bahattin Yunus ÇETİN</sub>
</p>
<!-- /ARAT-DYNAMICS-BRAND -->
