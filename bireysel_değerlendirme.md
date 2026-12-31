# Bireysel Değerlendirme Soruları (Görev 4)

## 1. Tabela tanıma işlemi için hangi makine öğrenmesi türü kullanılabilir?
Tabela tanıma işlemi, etiketlenmiş tabela görselleri (örneğin Kütüphane, Yemekhane, Mühendislik Fakültesi veya Kapalı Yol uyarısı) üzerinden modelin sınıflandırma ve nesne tespiti yapmasını gerektirdiği için ağırlıklı olarak **denetimli öğrenme (supervised learning)** ile gerçekleştirilir.

## 2. CNN ve aktarımlı öğrenme bu sistemde nasıl kullanılabilir?
Evrişimsel Sinir Ağları (**CNN**), kamera görüntülerindeki kenar, doku, yazı ve şekil özelliklerini katman katman çıkararak tabelaları tanımada kullanılır. Kampüste sınırlı sayıda tabela görseli bulunabileceği için büyük veri setleriyle önceden eğitilmiş bir CNN modelinin alt katmanları korunup son katmanları kampüs tabelalarına göre uyarlanabilir; bu yaklaşıma **aktarımlı öğrenme (transfer learning)** denir ve hem eğitim süresini hem de veri ihtiyacını azaltır.

## 3. 1966 yılında geliştirilen ELIZA ile günümüzdeki büyük dil modelleri arasındaki temel fark nedir?
ELIZA, önceden yazılmış kalıp eşleştirme ve kural tabanlı dönüşüm şablonlarıyla çalışan erken dönem bir sohbet programıdır; metni derinlemesine anlamaz, yalnızca verilen kalıplara göre yanıt üretir. Günümüzdeki büyük dil modelleri (LLM) ise geniş metin verilerinden istatistiksel bağlam ve dikkat mekanizmalarıyla öğrenir; çok adımlı akıl yürütme, özetleme, soru yanıtlama ve farklı üsluplarda metin üretme gibi çok daha esnek görevleri yerine getirebilir.

## 4. Kampüs rehberinde hangi durumlarda kural tabanlı sistemler tercih edilebilir?
Kapalı yolların kesin engellenmesi, acil durum yönlendirmeleri, erişilebilirlik kuralları veya sabit çalışma saatleri gibi **kesin, değiştirilmesi istenmeyen ve hataya toleransı düşük kurallarda** kural tabanlı sistemler tercih edilir. Kural tabanlı mantık, modelin olasılıksal tahmin yapmasından kaynaklanabilecek sürpriz hataları önler ve denetlenebilir kararlar üretir.

## 5. Yapay zekânın yanlış yönlendirme yapması nasıl önlenebilir?
Sistemin yalnızca doğrulanmış kampüs haritasını ve güncel kapalı yol kayıtlarını kaynak alması sağlanmalı, kaynakta olmayan bilgiler için uydurma yerine açıkça bilgi bulunmadığını belirtmesi kurala bağlanmalıdır. Ayrıca eksik başlangıç/hedef durumlarında rota üretmeden önce netleştirici soru sorulması, kapalı yolların sistemde kapalı işaretlenmesi ve kritik durumlarda insan kontrolü eklenmesi yanlış yönlendirmeyi azaltır.

## 6. Kullanıcıların kişisel verilerini korumak için hangi önlemler alınmalıdır?
Kullanıcıların anlık konum geçmişi veya arama kayıtları gereksiz yere kalıcı saklanmamalı, mümkünse anonim veya geçici oturum verileri kullanılmalıdır. Veri aktarımı şifreli yapılmalı, erişim yetkileri sınırlandırılmalı, açık bilgilendirme metinleri sunulmalı ve saklama süreleri minimumda tutulmalıdır.

## 7. Deneylerde karşılaştığınız en önemli hata nedir?
İlk promptta haritada açıkça tanımlanmamış "Ana Giriş" ve "Kütüphane" isimlerinin varsayımla A ve D harfleriyle eşleştirilip rota üretilmesi, ikinci promptta ise harf karşılığı net olmadığı için ilk adımda doğrudan yönlendirme yapılamaması deneylerde karşılaşılan en önemli durum/hata olmuştur.

## 8. Sistem hangi durumlarda insan kontrolüne ihtiyaç duyar?
Acil durum veya tahliye yönlendirmelerinde, yeni açılan veya kapanan yolların sahadaki gerçek durumunun teyidinde, tabela tanımanın düşük güven skoru verdiği belirsiz görüntülerde ve sistemin çelişkili ya da kaynak dışı yanıt ürettiği durumlarda **insan kontrolü** gereklidir.
