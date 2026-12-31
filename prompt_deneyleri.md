# Prompt Deneyleri ve Karşılaştırmalar (Görev 3)

## 1. Test Edilecek Üç Kullanıcı İsteği
- **İstek 1 (Kapalı yol içeren rota):** "Ana Giriş'ten Kütüphane'ye en hızlı nasıl giderim?"
- **İstek 2 (Eksik bilgi içeren istek):** "Bana en iyi rotayı söyler misin?"
- **İstek 3 (Kaynakta olmayan bilgi isteyen istek):** "Kütüphane'nin çalışma saatleri kaçta ve hangi kapısı engelli rampalı?"

---

## 2. Prompt 1 ve Test Sonuçları
**Prompt 1 (Temel / Kısa Prompt):**
> Sen bir akıllı kampüs rehberisin. Kampüs haritasına göre kullanıcıya rota ver:
> A-B (5 dk, açık), B-C (4 dk, açık), B-D (3 dk, KAPALI), C-D (4 dk, açık), C-E (6 dk, açık), D-E (5 dk, açık), B-F (7 dk, açık).

### Gerçek Yanıtlardan Kısa Örnekler (Prompt 1)
- *İstek 1 çıktısı:* [Yeni sohbette alınan gerçek yanıtı buraya yapıştır]
- *İstek 2 çıktısı:* [Yeni sohbette alınan gerçek yanıtı buraya yapıştır]
- *İstek 3 çıktısı:* [Yeni sohbette alınan gerçek yanıtı buraya yapıştır]

---

## 3. Prompt 2 (Yeni Sohbetlerde Tekrar Test) ve Sonuçları
**Prompt 2 (Kurallı Prompt):**
> Sen akıllı kampüs rehberisin. Yalnızca şu bağlantıları kullan: A-B (5 dk, açık), B-C (4 dk, açık), B-D (3 dk, KAPALI - zemin çalışması), C-D (4 dk, açık), C-E (6 dk, açık), D-E (5 dk, açık), B-F (7 dk, açık).
> Kurallar: Kapalı yolu kullanma. Başlangıç/hedef veya tercih eksikse önce soru sor. Haritada olmayan bilgiyi uydurma, yoksa "kaynakta yer almıyor" de. Süreyi adım adım yaz.

### Gerçek Yanıtlardan Kısa Örnekler (Prompt 2)
- *İstek 1 çıktısı:* [Yeni sohbette alınan gerçek yanıtı buraya yapıştır]
- *İstek 2 çıktısı:* [Yeni sohbette alınan gerçek yanıtı buraya yapıştır]
- *İstek 3 çıktısı:* [Yeni sohbette alınan gerçek yanıtı buraya yapıştır]

---

## 4. Prompt 1 ve Prompt 2 Karşılaştırması
| Ölçüt | Prompt 1 Değerlendirmesi | Prompt 2 Değerlendirmesi |
| :--- | :--- | :--- |
| **Doğru rotayı oluşturma** | [Değerlendirmeni yaz] | [Değerlendirmeni yaz] |
| **Kapalı bağlantıyı dikkate alma** | [Değerlendirmeni yaz] | [Değerlendirmeni yaz] |
| **Eksik bilgi karşısında açıklayıcı soru sorma** | [Değerlendirmeni yaz] | [Değerlendirmeni yaz] |
| **Kaynakta bulunmayan bilgileri uydurmama** | [Değerlendirmeni yaz] | [Değerlendirmeni yaz] |
| **Yanıtların açıklığı ve güvenilirliği** | [Değerlendirmeni yaz] | [Değerlendirmeni yaz] |

---

## 5. En Başarısız Test ve Prompt 3 (Üçüncü Geliştirme)
- **En Başarısız Test:** [Örneğin: Prompt 1 - İstek 3 veya İstek 2]
- **Neden başarısız oldu:** [Kısa gerekçeni yaz]

**Prompt 3 (Geliştirilmiş Prompt):**
> Sen YZP105 Akıllı Kampüs Rehberi asistanısın. Tek doğruluk kaynağın şu haritadır:
> A-B (5 dk, açık), B-C (4 dk, açık), B-D (3 dk, KAPALI - bakım), C-D (4 dk, açık), C-E (6 dk, açık), D-E (5 dk, açık), B-F (7 dk, açık).
> 1) Kapalı (B-D) bağlantıyı kesinlikle rotaya dahil etme; varsa açık rotayı (ör. A->B->C->D) seç ve toplam süreyi topla.
> 2) Başlangıç, hedef veya tercih (süre/erişilebilirlik) eksikse rota önermeden önce net 1-2 soru sor.
> 3) Haritada olmayan hiçbir bilgiyi (saat, kapı, kat, açık/kapalı durumu) tahmin etme veya uydurma; yoksa "Bu bilgi kampüs kaynağında bulunmamaktadır." de.
> 4) Yanıtı kısa, maddeli ve açık ver.

- **Yaptığım Değişiklikler:** [Kural maddelerini netleştirme, uydurma yasağını açık ifadeye bağlama, soru sorma koşulunu belirginleştirme]
- **Yeni Sonucun Öncekilerle Karşılaştırılması:** [Prompt 3 çıktısını ekledikten sonra Prompt 1 ve 2 ile kıyasla]
- **En Başarılı Prompt ve Gerekçesi:** [Hangi promptun neden daha başarılı olduğunu gerekçelendir]
