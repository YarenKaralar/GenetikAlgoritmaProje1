# Genetik Algoritma ile Etüt Saati Planlama Optimizasyonu

Bu proje, **Genetik Algoritma (GA)** kullanarak iki ders (Matematik ve Fen) için ayrılacak çalışma sürelerini optimize etmeyi amaçlamaktadır. Amaç, belirlenen kısıtlar altında başarı skorunu **maksimize etmektir**.

---

## Amaç Fonksiyonu

Amaç fonksiyonu, Matematik ve Fen derslerine ayrılan saatlere göre başarı skorunu hesaplar:

```
y = 4·x₁ + 5·x₂ − 0.5·x₁² − 0.2·x₂²
```

* **x₁** → Matematik çalışma süresi (saat)
* **x₂** → Fen çalışma süresi (saat)

Bu fonksiyon, derslere harcanan sürenin artmasıyla başarıyı artırırken, aşırı çalışma durumlarını cezalandırır.

---

## Değişkenler

| Değişken | Açıklama                 | Aralık |
| -------- | ------------------------ | ------ |
| x₁       | Matematik çalışma süresi | 0 – 10 |
| x₂       | Fen çalışma süresi       | 0 – 10 |

---

## Kısıtlar

Aşağıdaki kısıtlar **ceza yöntemi** kullanılarak uygulanmıştır:

1. **Toplam süre kısıtı**

   ```
   x₁ + x₂ ≤ 12
   ```

2. **Minimum Fen süresi**

   ```
   x₂ ≥ 2
   ```

3. **Tanım aralığı**

   ```
   0 ≤ x₁ ≤ 10 , 0 ≤ x₂ ≤ 10
   ```

Kısıt ihlali durumunda uygunluk değerinden ceza puanı düşülür.

---

## Kullanılan Yöntemler

Projede klasik bir **Genetik Algoritma** yapısı uygulanmıştır:

* **Popülasyon Tabanlı Arama**
* **Uygunluk (Fitness) Fonksiyonu**
* **Ceza Yöntemi (Penalty Method)**
* **Seçim Yöntemleri**

  * Rulet Tekerleği Seçimi
  * Rank (Sıralama) Tabanlı Seçim
* **Tek Noktalı Çaprazlama**
* **Rastgele Mutasyon**
* **Elitizm (En iyi bireyin korunması)**

---

## Kullanılan Kütüphaneler

| Kütüphane    | Amaç                                       |
| ------------ | ------------------------------------------ |
| `numpy`      | Sayısal hesaplamalar ve dizi işlemleri     |
| `random`     | Rastgele sayı üretimi                      |
| `matplotlib` | Nesillere göre skor grafiği çizimi         |
| `os`         | (İleride genişletme için dahil edilmiştir) |

---

## Kod Yapısı ve Fonksiyon Açıklamaları

### `amac_fonksiyonu(birey)`

Verilen birey için başarı skorunu hesaplar.

---

### `kisit_kontrol(birey)`

Bireyin kısıtları ihlal edip etmediğini kontrol eder ve ceza puanı üretir.

---

### `uygunluk_hesapla(birey)`

Amaç fonksiyonundan elde edilen skordan ceza puanını çıkararak **fitness** değerini hesaplar.

---

### `rulet_secimi(populasyon, uygunluklar, adet)`

Uygunluk değerlerine orantılı olarak birey seçimi yapar.

---

### `rank_temelli_secim(populasyon, uygunluklar, adet)`

Bireyleri uygunluklarına göre sıralar ve sıralamaya dayalı seçim yapar.

---

### `tek_noktali_caprazlama(p1, p2)`

İki ebeveyn arasında tek noktadan genetik bilgi değişimi yapar.

---

### `mutasyon_uygula(birey, ihtimal, buyukluk)`

Belirli bir olasılıkla gen değerl

## Çalıştırma

https://colab.research.google.com/drive/1B2flaFL63FwjFS6crHRLr27vLvkHfJ76?usp=sharing
linkine tıklayarak projenin kod bloklarını çalıştırabilirsiniz. Tüm blokları çalıştığında grafik ve sonuçlar gösterilir.
