# Model Analizi ve Hesaplamalar (Görev 2)

## 1. Rota Süresi Karşılaştırması ve Hesaplama
Kampüs haritamızda **Ana Giriş (A)** noktasından **Kütüphane (D)** noktasına gitmek için iki olası senaryo değerlendirilmiştir:

- **Kapalı Olan Doğrudan Rota:** `A -> B -> D`
  - `A -> B` = 5 dk
  - `B -> D` = 3 dk (**KAPALI** - zemin yenileme çalışması)
  - Normal şartlarda toplam süre: `5 + 3 = 8 dk` (ancak bu yol kapalı olduğu için kullanılamaz).

- **Önerilen Alternatif Açık Rota:** `A -> B -> C -> D`
  - `A -> B` = 5 dk
  - `B -> C` = 4 dk
  - `C -> D` = 4 dk
  - Toplam süre: `5 + 4 + 4 = 13 dk`

- **Zaman Farkı (Sapma):**
  - `13 dk - 8 dk = 5 dk` ek yürüme süresi oluşmaktadır.

**Değerlendirme:** Sistem en kısa mesafeyi değil, **geçilebilir (açık) en kısa rotayı** seçmelidir. Kapalı yolu dikkate almadan 8 dk demek hatalı yönlendirmeye yol açar.

## 2. Tabela Tanıma Modeli Değerlendirmesi (Örnek Karışıklık Matrisi)
Akıllı kampüs rehberinin kamera ile tabela tanıdığı varsayılan örnek bir test setinde **100 tabela görseli** değerlendirilmiştir:
- Doğru Pozitif (TP): 45
- Doğru Negatif (TN): 40
- Yanlış Pozitif (FP): 5
- Yanlış Negatif (FN): 10

### Metrik Hesaplamaları
- **Doğruluk (Accuracy):** `(TP + TN) / Toplam = (45 + 40) / 100 = %85`
- **Kesinlik (Precision):** `TP / (TP + FP) = 45 / (45 + 5) = %90`
- **Duyarlılık (Recall):** `TP / (TP + FN) = 45 / (45 + 10) = %81,8`

**Yorum:** Kesinlik yüksek olduğu için sistemin "bu tabela Kütüphane tabelasıdır" dediği durumların çoğu doğrudur. Ancak duyarlılık daha düşük olduğundan bazı tabelalar gözden kaçabilmektedir; bu yüzden düşük ışıklı veya açısı bozuk görüntülerde ek veri ve doğrulama gerekir.
