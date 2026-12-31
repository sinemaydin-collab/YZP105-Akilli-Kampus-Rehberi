# Kampüs Rotası ve Kurallar (Görev 1)

## 1. Kampüs Bağlantı Haritası
- **Ana Giriş (A)** ↔ **Merkez Meydan (B)**: Ana yürüyüş yolu (5 dk, açık)
- **Merkez Meydan (B)** ↔ **Mühendislik Fakültesi (C)**: Kuzey koridoru (4 dk, açık)
- **Merkez Meydan (B)** ↔ **Kütüphane (D)**: Doğu patikası (3 dk, **KAPALI**)
- **Mühendislik Fakültesi (C)** ↔ **Kütüphane (D)**: Üst geçit (4 dk, açık)
- **Mühendislik Fakültesi (C)** ↔ **Yemekhane (E)**: Bahçe yolu (6 dk, açık)
- **Kütüphane (D)** ↔ **Yemekhane (E)**: Güney merdivenleri (5 dk, açık)
- **Merkez Meydan (B)** ↔ **Spor Salonu (F)**: Batı yolu (7 dk, açık)

## 2. Kapalı Bağlantılar
- **Merkez Meydan (B) ↔ Kütüphane (D) (Doğu patikası):** Zemin yenileme ve aydınlatma çalışması nedeniyle **kapalıdır**. Sistem bu hattı doğrudan rota olarak önermemelidir.

## 3. Yönlendirme ve Davranış Kuralları
- **Kapalı Bağlantıyı Dikkate Alma:** Kapalı yollar hiçbir rotaya dahil edilmez; varsa alternatif açık güzergâh (örneğin `B -> C -> D`, toplam `4 + 4 = 8 dk`) seçilir.
- **Eksik Bilgi Karşısında Soru Sorma:** Başlangıç noktası, hedef nokta veya özel tercih (örneğin en kısa süre ya da erişilebilirlik) net değilse rota uydurulmaz; önce açıklayıcı soru sorulur.
- **Kaynakta Bulunmayan Bilgileri Uydurmama:** Haritada veya kurallarda olmayan bina, kapı, saat veya yol durumu uydurulmaz; bilgi yoksa açıkça belirtilir.
- **Açıklık ve Güvenilirlik:** Önerilen rota adım adım, tahmini süre ve kapalı yol bilgisiyle birlikte açık ve doğrulanabilir şekilde sunulur.
