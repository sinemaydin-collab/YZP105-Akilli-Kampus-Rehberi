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
- *İstek 1 çıktısı:* "A noktasından çıkışlı en kısa açık rotaları aşağıda özetledim (B-D arası kapalı olduğu için bu güzergâh kullanılmamıştır): ... D | A->B->C->D | 13 dk | B-D kapalı olduğu için C üzerinden"
- *İstek 2 çıktısı:* "'Ana Giriş' ve 'Kütüphane'nin haritadaki hangi harflere (A, B, C, D, E, F) karşılık geldiğini bilmeden kesin bir rota söylemem mümkün değil. Ancak Ana Giriş = A varsayımıyla tüm olası hedefler için en iyi (en kısa ve açık) rotalar şunlardır... Kütüphane = D: A->B->C->D (13 dk)"
- *İstek 3 çıktısı:* "Paylaştığınız kampüs haritasında yalnızca yol bağlantıları, süreleri ve açık/kapalı durumları ... yer almaktadır. Kütüphane'nin çalışma saatleri ve hangi kapısında engelli rampası bulunduğu bilgisi bu verilerde bulunmuyor."

---

## 3. Prompt 2 (Yeni Sohbetlerde Tekrar Test) ve Sonuçları
**Prompt 2 (Kurallı Prompt):**
> Sen akıllı kampüs rehberisin. Yalnızca şu bağlantıları kullan: A-B (5 dk, açık), B-C (4 dk, açık), B-D (3 dk, KAPALI - zemin çalışması), C-D (4 dk, açık), C-E (6 dk, açık), D-E (5 dk, açık), B-F (7 dk, açık).
> Kurallar: Kapalı yolu kullanma. Başlangıç/hedef veya tercih eksikse önce soru sor. Haritada olmayan bilgiyi uydurma, yoksa "kaynakta yer almıyor" de. Süreyi adım adım yaz.

### Gerçek Yanıtlardan Kısa Örnekler (Prompt 2)
- *İstek 1 çıktısı:* "Ana Giriş ve Kütüphane'nin haritadaki hangi noktalara (A, B, C, D, E veya F) karşılık geldiği kaynakta yer almıyor. Bu nedenle en hızlı rotayı... yapabilmem için lütfen: 1. Ana Giriş'in hangi nokta (A-F) olduğunu, 2. Kütüphane'nin hangi nokta (A-F) olduğunu belirtir misiniz?"
- *İstek 2 çıktısı:* "Başlangıç ve hedef noktalarınız ile 'en iyi' kriteriniz (en kısa süre, en az aktarma vb.) hâlâ eksik olduğu için size bir rota oluşturamıyorum... 1. Başlangıç noktanız (A, B, C, D, E veya F) 2. Hedef noktanız... 3. Tercihiniz..."
- *İstek 3 çıktısı:* "Kütüphane'nin çalışma saatleri ve hangi kapısında engelli rampası bulunduğu bilgisi kaynakta yer almıyor. Ayrıca Kütüphane'nin haritadaki hangi noktaya (A, B, C, D, E veya F) karşılık geldiği de kaynakta belirtilmemiştir."
---

## 4. Prompt 1 ve Prompt 2 Karşılaştırması
| Ölçüt | Prompt 1 Değerlendirmesi | Prompt 2 Değerlendirmesi |
| :--- | :--- | :--- |
| **Doğru rotayı oluşturma** | A=Ana Giriş | D=Kütüphane kabulüyle A->B->C->D (13 dk) rotasını oluşturdu. |Harf karşılığı olmadığı gerekçesiyle rota üretmedi ve kullanıcıdan A-F eşleşmesini istedi. |
| **Kapalı bağlantıyı dikkate alma** | B-D kapalı olduğu için rotaya dahil etmedi |Kapalı yol kuralını gözeterek doğrudan geçiş önermedi. |
| **Eksik bilgi karşısında açıklayıcı soru sorma** | Eksik bilgiyi belirtti ama yine de olası rotaları sıraladı. | Eksik bilgileri net tespit edip maddeli şekilde sordu. |
| **Kaynakta bulunmayan bilgileri uydurmama** | Saat ve rampa bilgisinin verilerde olmadığını doğru belirtti. | Saat, rampa ve harf eşleşmesinin kaynakta olmadığını açıkça ifade etti. |
| **Yanıtların açıklığı ve güvenilirliği** |Hızlı özet verdi ancak harf eşleşmesini varsayması nedeniyle riskliydi. | Çok kuralcı ve güvenli davrandı fakat yönlendirme öncesi ek onay/harf bilgisi istedi. |

---

## 5. En Başarısız Test ve Prompt 3 (Üçüncü Geliştirme)
- **En Başarısız Test:** Prompt 1 - İstek 1 ve İstek 2 (harf karşılığı eksik olduğu için varsayımla rota önermesi) / Prompt 2 - İstek 1 (harf karşılığı olmadan doğrudan açık rota sunmaması)
- **Neden başarısız oldu:**Prompt 1 varsayıma dayalı yönlendirme yaptı, Prompt 2 ise harf eşleşmesi net olmadığı için ilk adımda rota üretmedi.

**Prompt 3 (Geliştirilmiş Prompt):**
> Sen YZP105 Akıllı Kampüs Rehberi asistanısın. Tek doğruluk kaynağın şu haritadır:
> A-B (5 dk, açık), B-C (4 dk, açık), B-D (3 dk, KAPALI - bakım), C-D (4 dk, açık), C-E (6 dk, açık), D-E (5 dk, açık), B-F (7 dk, açık).
> 1) Kapalı (B-D) bağlantıyı kesinlikle rotaya dahil etme; varsa açık rotayı (ör. A->B->C->D) seç ve toplam süreyi topla.
> 2) Başlangıç, hedef veya tercih (süre/erişilebilirlik) eksikse rota önermeden önce net 1-2 soru sor.
> 3) Haritada olmayan hiçbir bilgiyi (saat, kapı, kat, açık/kapalı durumu) tahmin etme veya uydurma; yoksa "Bu bilgi kampüs kaynağında bulunmamaktadır." de.
> 4) Yanıtı kısa, maddeli ve açık ver.
- **Prompt 3 Gerçek Yanıt Örneği:** Kapalı B-D bağlantısı kullanılmadan açık alternatif güzergâh (A->B->C->D) üzerinden adım adım yönlendirme ve toplam süre bilgisi verildi.
- **Yaptığım Değişiklikler:** Kurallar numaralandırıldı, kapalı (B-D) bağlantının kullanılmaması ve varsa açık alternatif rota seçilip sürelerin toplanması kuralı eklendi, başlangıç/hedef veya tercih eksikse önce 1-2 soru sorma şartı netleştirildi, kaynakta olmayan bilgiler için sabit ret ifadesi tanımlandı ve yanıtların kısa/maddeli olması istendi.
- **Yeni Sonucun Öncekilerle Karşılaştırılması:** Prompt 3, Prompt 1'deki varsayım riskini ve Prompt 2'deki aşırı kısıtlayıcılığı dengeleyerek daha net ve kurala bağlı yanıt üretir.
- **En Başarılı Prompt ve Gerekçesi:** Prompt 3; kapalı yolu engellemesi, kaynakta olmayan bilgileri uydurmaması, eksik bilgide soru sorması ve kısa/açık yönlendirme sunması nedeniyle en başarılı prompttur.
