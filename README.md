# Taksi Ortamı ile Q-Öğrenme Eğitimi

## Proje Özeti
Bu proje, görsel bir haritadan üretilen özel 10x10 taksi ortamında tablo tabanlı Q-öğrenme (Q-learning) algoritmasıyla bir taksi ajanının yolcuyu alıp hedef noktaya bırakmayı öğrenmesini amaçlar. Ortam, OpenAI Gym arayüzüne uygun özel bir sınıf (`CustomTaxiEnv`) olarak yazılmış ve Google Colab üzerinde geliştirilmiştir.

## Harita ve Engeller
- Harita `taksi.png` görselinden alınır ve 500x500 piksele ölçeklenir; her hücre 50x50 pikseldir.
- Her hücrenin ortalama rengi hesaplanarak geçilemez alanlar otomatik olarak tespit edilir:
  - Kırmızıya yakın hücreler (geçilemez alanlar)
  - Kahverengiye yakın hücreler (tuğla duvarlar)
- Taksi bu hücrelere hareket edemez.

## Ortamın Yapısı (`CustomTaxiEnv`)
- **Izgara:** 10x10 hücre
- **Başlangıç:** Her bölümde taksi, yolcu ve hedef noktası geçilebilir hücrelere rastgele yerleştirilir.
- **Durum:** `(taksi_x, taksi_y, yolcu_x, yolcu_y, yolcu_taksideMi)`
- **Bölüm sonu:** Yolcunun hedef noktada bırakılması

### Aksiyonlar

| Aksiyon Kodu | Açıklama |
|---|---|
| 0 | Yukarı git |
| 1 | Aşağı git |
| 2 | Sola git |
| 3 | Sağa git |
| 4 | Yolcuyu al |
| 5 | Yolcuyu bırak |

### Ödül Sistemi

| Olay | Ödül |
|---|---|
| Yolcuyu bulunduğu hücrede alma | +10 |
| Yolcuyu hedef noktada bırakma | +20 |
| Yanlış yerde alma veya bırakma denemesi | -10 |
| Diğer her adım (engele çarpma dahil) | -1 |

### Görselleştirme
Ortam, Pillow ile harita görselinin üzerine katman eklenerek çizilir ve notebook içinde gösterilir:
- Yolcu taksiye binmemişse yolcu ikonu (`yolcu.png`) gösterilir.
- Yolcu taksideyse taksinin etrafına kırmızı çember, yolcunun alındığı hücreye kırmızı "X" çizilir.
- Hedef noktası yarı saydam yeşil kare olarak gösterilir.
- Taksi ikonu (`taksi_icon.png`) her zaman görünür.

## Yöntem: Q-Öğrenme
- Q-tablosu, görülen her durum için 6 aksiyonluk değer dizisi tutan bir sözlüktür.
- Aksiyonlar epsilon-greedy yöntemiyle seçilir; durum tabloda henüz yoksa rastgele aksiyon alınır.
- Her adımda Q-tablosu güncellenir:
  ```text
  Q(s, a) ← (1 - α) · Q(s, a) + α · [r + γ · max Q(s', a')]
  ```

| Parametre | Değer |
|---|---|
| α (öğrenme oranı) | 0,1 |
| γ (indirim faktörü) | 0,6 |
| ε (keşif oranı) | 0,1 |
| Bölüm sayısı | 500 |

- İlk 10 bölüm görselleştirilerek izlenir.
- Eğitilen Q-tablosu `q_table.pkl` olarak kaydedilir.

## Sonuçlar
Eğitilmiş Q-tablosu depoda `q_table.pkl` dosyası olarak yer almaktadır. Notebook'ta bölüm başına ödül veya başarı oranı gibi sayısal bir değerlendirme bulunmadığından sayısal sonuç raporlanmamıştır.

## Kurulum ve Çalıştırma
1. Gerekli kütüphaneleri kurun:
```bash
pip install numpy matplotlib pillow gym
```
2. `taksi.png`, `taksi_icon.png` ve `yolcu.png` dosyalarını Google Drive'da `MyDrive/taksi/` klasörüne yükleyin (notebook bu yolu kullanır; farklı bir konum için yollar düzenlenmelidir).
3. `taksi_simulasyon_kodu.ipynb` dosyasını Google Colab'da açın, Drive bağlantısını yapın ve hücreleri sırayla çalıştırın.

## Klasör Yapısı

```
├── taksi_simulasyon_kodu.ipynb   # Ortam, Q-öğrenme eğitimi ve görselleştirme
├── taksi.png                     # Harita görseli
├── taksi_icon.png                # Taksi ikonu
├── yolcu.png                     # Yolcu ikonu
├── q_table.pkl                   # Eğitilmiş Q-tablosu
└── README.md
```

## Kullanılan Teknolojiler
- Python
- OpenAI Gym (özel ortam tanımı)
- NumPy
- Pillow (harita analizi ve görselleştirme)
- Google Colab
