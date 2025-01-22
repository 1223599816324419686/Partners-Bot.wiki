### BETA v0.0.1 Update
Bu Sürümde Partners Botu Halka Açılmıştır. Gerekli Düzenlemeler Yapıldı.
* Datalar Sıfırlandı.
* Komutlar Senkronize Edildi.
* Bug İyileştirmeleri Devam Ediyor.

### BETA v0.1.2 Update
Bu Sürümde Büyük Sunucularda `/` Çıkmadığı İçin `p!` ve `/` Komutlarıyla Daha Rahat Yapabilirler.
prefixli yardım menüsü için: `p!yardım`

* Güncelleme Devam Ediyor..
* Prefixli Komutların Bug'ları Tespit Edilicek.
* Prefixli Komutların Çalışabilinirliği Test Edilicek.
* Doğru ve Hatasız Sonuçlanırsa Orjinal Botumuza Yükleyeceğiz.


## Beta v.0.2.2 Update

### Yapılan Değişiklikler:

- Büyük Sunucuşar İçin Prefix Ayarlandı İstiyen `/` veya `p!` Kullanabilir. Yardım İçin `p!yardım`
- Komut dizin yolu düzeltildi, `ENOENT` hatası çözüldü.
- `partner-bul` komutu prefixli sürüm için optimize edildi.
- Hatalı modül importları düzeltildi (`PartnerDurum2`, `partnerKategori` modülleri için doğru pathler ayarlandı).
- Kod temizliği ve optimizasyon yapıldı, gereksiz kod blokları kaldırıldı.
- Embed mesajlar güncellendi, kullanıcı deneyimi iyileştirmeleri yapıldı.

### Düzeltilen Hatalar:

- `partner-bul` komutunda karşılaşılan `TypeError` düzeltildi.
- `partner-bul` komutunda dizi içerisinde yanlış olarak kullanılan `async` anahtar kelimesi kaldırıldı.
- Komut dosyaları yüklenirken `scandir` hata mesajı çözüldü.

### Eklentiler:

- Yeni `partner-text` komutu eklendi, partner metninin düzenlenmesi ve görüntülenmesi sağlandı.
- Dinamik sayfalama için yeni sistem eklendi, kullanıcı arayüzü deneyimi geliştirildi.

### Bilinen Hatalar ve Gelecek Planlar:

- [ ] Çok dilli destek eksik, yakında eklenecek.
- [ ] Yüksek trafikte performans testleri planlanıyor.
- [ ] Yeni özellikler üzerinde çalışmalar devam etmektedir.
- [ ] Partner-bul Komutu Çalışması Düzeltilicek.

Ek Bilgi: Çoğu Prefix Komutlarıda Buglar Tespit Edilmiştir. Lütfen Bug Bulursanız https://discord.gg/zEjQDkF62w Ticket Açarak Bize Derhal Bildirin.

## Beta v.0.3.2 Update

### Yapılan Değişiklikler:

- `/partner-durum toggle` olarak değiştirildi `/partner-durum aç`
- Kod temizliği ve optimizasyon yapıldı, gereksiz kod blokları kaldırıldı.
- Embed mesajlar güncellendi, kullanıcı deneyimi iyileştirmeleri yapıldı.

### Eklentiler:

- Dinamik sayfalama için yeni sistem eklendi, kullanıcı arayüzü deneyimi geliştirildi.

### Bilinen Hatalar ve Gelecek Planlar:

- [ ] Çok dilli destek eksik, yakında eklenecek.
- [ ] Yüksek trafikte performans testleri planlanıyor.
- [ ] Yeni özellikler üzerinde çalışmalar devam etmektedir.
- [ ] Partner-bul Komutu Çalışması Düzeltilicek.
- [ ] Partner-ol Komutu Çalışması Düzeltilicek.

## Beta v.0.1.3 Update

### Yapılıcak Değişiklikler:

- Çoklu Dil Sistemi Eklenicek.
- Kod temizliği ve optimizasyon yapıldı, gereksiz kod blokları kaldırılıcak.

### Eklentiler:

- Dinamik sayfalama için optimize Edildi, kullanıcı arayüzü deneyimi geliştirildi.

### Son Durum:

- Beta Güncellemesi Ertelendi. 1 Saat Erteleme
- Ciddi Hatalara Yol Açabilir. Geliştirici Ekipleri İnceliyor.
- Bazı Komutlarda "Internal Server Error" veya "Server Error" Hatası Vermektedir. Geliştirici Ekipleri İnceleme Altına Aldı.
- Buga Girmiş veya Botu Ciddi Derecede Buga Sokacak Komutlar Tester(Test) Ekipleri Tarafından İnceliyor.
- Botlist Sistemi Gecikicek.

## Beta v.0.2.3 Update

### Yapılan Değişiklikler:

- **Çok Dilli Destek Eklendi:** Bot şimdi İngilizce ve Türkçe dillerini destekliyor, diğer dillerin eklenmesi planlanıyor.
- **Komutlar Güncellendi:** Tüm komutlar çok dilli desteği kapsayacak şekilde güncellendi. Kullanıcılar artık kendi dil tercihlerine göre bot ile etkileşimde bulunabilir.
- **Dinamik Yardım Komutu:** Yardım komutu, kullanıcının izinlerine ve dil ayarlarına bağlı olarak dinamik olarak güncelleniyor.
- **Komut İşleme Optimizasyonu:** Komut işleme mekanizması optimize edildi, performans ve ölçeklenebilirlik artırıldı.
- **Hata Ayıklama ve Optimizasyon:** Genel kod temizliği yapıldı, gereksiz kod parçaları kaldırıldı.

### Düzeltilen Hatalar:

- **Etkileşim Hataları Giderildi:** Kullanıcıların dil tercihlerinin yanlış işlenmesi sorunu çözüldü.
- **Metin Girişi Doğrulaması:** Modal gönderimlerinde metin girişi doğrulaması geliştirildi, hatalar minimize edildi.

### Düzeltilemeyen Hatalar:

- **Partner-ol.js**'deki yani `/partner-ol` Komutu Şuanlık Dil Desteği Gelememektedir. Geliştirici Ekiplerimiz Araştılıyor.

### Eklentiler:

- **Yeni Komutlar Eklendi:** Kullanıcıların bot metinlerini güncellemesine olanak tanıyan yeni komutlar eklendi.
- **Kullanıcı Arayüzü Geliştirildi:** Kullanıcı deneyimini artırmak için arayüz iyileştirmeleri yapıldı.

### Bilinen Hatalar ve Gelecek Planlar:

- **Çok Dilli Destek Genişletilecek:** Şu an için sınırlı diller desteklenmekte, gelecek güncellemelerde daha fazla dil desteği sağlanacak.(İsteğe Bağlı)
- **Performans İyileştirmeleri:** Yüksek trafikte performans testleri yapılacak ve gerekli optimizasyonlar uygulanacak.
- **Yeni Özellikler Eklenecek:** Botun işlevselliğini artıracak yeni özellikler üzerinde çalışmalar devam etmektedir.

## Beta v.0.2.5 Update

### Yapılan Değişiklikler:

- **Partner-Durum Komutu Güncellendi:** `partner-durum` komutu, kullanıcıların partnerlik durumlarını kontrol edebilmeleri ve değiştirebilmeleri için yeniden düzenlendi.
- **Etkileşim Yönetimi İyileştirildi:** Buton etkileşimleri için geliştirilmiş olay işleyicileri eklendi, "Unknown interaction" hatası azaltıldı.
- **Çok Dilli Destek Eklendi:** Bot şimdi İngilizce ve Türkçe dillerini destekliyor, diğer dillerin eklenmesi planlanıyor.
- **Komutlar Güncellendi:** Tüm komutlar çok dilli desteği kapsayacak şekilde güncellendi. Kullanıcılar artık kendi dil tercihlerine göre bot ile etkileşimde bulunabilir.
- **Dinamik Yardım Komutu:** Yardım komutu, kullanıcının izinlerine ve dil ayarlarına bağlı olarak dinamik olarak güncelleniyor.
- **Komut İşleme Optimizasyonu:** Komut işleme mekanizması optimize edildi, performans ve ölçeklenebilirlik artırıldı.
- **Hata Ayıklama ve Optimizasyon:** Genel kod temizliği yapıldı, gereksiz kod parçaları kaldırıldı.

### Düzeltilen Hatalar:

- **Etkileşim Hataları Giderildi:** Kullanıcıların dil tercihlerinin yanlış işlenmesi sorunu çözüldü.
- **Metin Girişi Doğrulaması:** Modal gönderimlerinde metin girişi doğrulaması geliştirildi, hatalar minimize edildi.

### Düzeltilemeyen Hatalar:

- **Partner-ol.js**'deki yani `/partner-ol` Komutu Şuanlık Dil Desteği Gelememektedir. Geliştirici Ekiplerimiz Araştırılıyor.

### Eklentiler:

- **Yeni Komutlar Eklendi:** Kullanıcıların bot metinlerini güncellemesine olanak tanıyan yeni komutlar eklendi.
- **Kullanıcı Arayüzü Geliştirildi:** Kullanıcı deneyimini artırmak için arayüz iyileştirmeleri yapıldı.

### Bilinen Hatalar ve Gelecek Planlar:

- **Çok Dilli Destek Genişletilecek:** Şu an için sınırlı diller desteklenmekte, gelecek güncellemelerde daha fazla dil desteği sağlanacak.
- **Performans İyileştirmeleri:** Yüksek trafikte performans testleri yapılacak ve gerekli optimizasyonlar uygulanacak.
- **Yeni Özellikler Eklenecek:** Botun işlevselliğini artıracak yeni özellikler üzerinde çalışmalar devam etmektedir.

## Beta v.0.2.5.1 Update

### Yapılan Değişiklikler:

- **Komut Sıralaması Değiştirildi:** Komutların sıralaması yeniden düzenlendi ve optimize edildi. Bu değişiklik ile kullanıcıların komutları daha kolay ve hızlı bulmaları amaçlandı.

### Başarısızlıklar ve Hatalar:

- **Dil Desteği Entegrasyonu Başarısız Oldu:** Dil desteği eklenirken bazı hatalarla karşılaşıldı. `partner-ol.js` ve `istatistik.js` komutlarında dil desteği uygulanamadı.
- **Komut Kaydı Hatası:** Komut isimlerinin benzersiz olması gerekliliği nedeniyle `Invalid Form Body` hatası alındı. Bu hata çözülmeye çalışıldı ancak başarılı olunamadı.
- **EmbedBuilder Hatası:** EmbedBuilder ile ilgili hatalar çözülemedi. `EmbedBuilder.addFields` fonksiyonunda bir alan adı veya değeri eksik olduğunda hata veriyor.
- **MaxListenersExceededWarning Hatası:** Botun çalıştırılması sırasında EventEmitter memory leak uyarısı alındı. Bu hata giderilemedi.

### Bilinen Hatalar ve Gelecek Planlar:

- **Performans İyileştirmeleri:** Yüksek trafikte performans testleri yapılacak ve gerekli optimizasyonlar uygulanacak.
- **Dil Desteği Genişletilecek:** Şu an için sınırlı diller desteklenmekte, gelecek güncellemelerde daha fazla dil desteği sağlanacak.
- **Yeni Özellikler Eklenecek:** Botun işlevselliğini artıracak yeni özellikler üzerinde çalışmalar devam etmektedir.

Bu sürümde karşılaşılan hatalar nedeniyle bazı özellikler devreye alınamadı ve hatalar giderilmeye çalışılıyor. Destek ve anlayışınız için teşekkür ederiz.

## Beta v.0.2.6 Update

### Yapılan Değişiklikler:

- **Maksimum Dinleyici Sayısı Artırıldı:** `MaxListenersExceededWarning` uyarısını önlemek için maksimum dinleyici sayısı 20'ye çıkarıldı.
- **Hata Yönetimi İyileştirildi:** Sunucu bilgisi alma işlemleri için gelişmiş hata yönetimi eklendi:
  - Hata kodu `10004` (Bilinmeyen Sunucu) olmadıkça yalnızca hataları günlüğe kaydeder.
  - Bazı sunucular alınamazsa bile botun çalışmaya devam etmesini sağlar.

### Düzeltilen Hatalar:

- **Seçim Menüsü Düzeltildi:** Kullanımdan kaldırılan `isSelectMenu()` fonksiyonu yerine `isStringSelectMenu()` fonksiyonu kullanıldı.
- **Etkileşim Hataları Giderildi:** `InteractionAlreadyReplied` hatası çözüldü:
  - Her etkileşim için yalnızca bir kez `interaction.reply` veya `interaction.followUp` çağrıldığından emin olmak için kontroller eklendi.
  - Etkileşimlerin birden fazla kez onaylanmamasını sağlamak için doğru hata yönetimi uygulandı.

### Eklentiler:

- **Hata Günlüğü Eklendi:** Sunucu bilgisi alma işlemlerindeki sorunları belirlemek için kapsamlı hata günlüğü eklendi.
- **Metin Ayarlamaları:** Daha iyi anlaşılırlık için küçük metin ayarlamaları ve çeviri iyileştirmeleri yapıldı.

### Bilinen Hatalar ve Gelecek Planlar:

- **Performans İyileştirmeleri:** Yüksek trafikte performans testleri yapılacak ve gerekli optimizasyonlar uygulanacak.
- **Yeni Özellikler Eklenecek:** Botun işlevselliğini artıracak yeni özellikler üzerinde çalışmalar devam etmektedir.

# Beta v0.3.0 Update COMİNG SOON!

## Yapılan Değişiklikler

### Partner Sistemi Yeniden Tasarlandı

- **Kurulum ve yönetim sistemi baştan sona yenilendi:**
  - Adım adım kurulum süreci eklendi.
  - Her adımda tekrar deneme seçeneği sunuldu.
  - İptal butonu ile kurulumu durdurma özelliği eklendi.
  - Kanal ve rol kontrolleri güçlendirildi.

## Düzeltilen Hatalar

- **Veri Kaydetme Sorunu Çözüldü:**
  - Partner sistemi ayarlarının kaydedilmemesi sorunu giderildi.
  - Dosya yönetim sistemi yeniden yazıldı.
  - Veri kaydetme ve okuma işlemleri iyileştirildi.
  - Hata yönetimi geliştirildi.
  - Debug logları eklendi.

## Eklentiler

- **Karakter Sınırı:** Partner metni için 1000 karakter sınırı getirildi.
- **Durum Göstergesi:** Ayarlar menüsüne partner sistemi durum göstergesi eklendi.
- **Detaylı Hata Bildirimi:** Kurulum sırasında daha açıklayıcı hata mesajları eklendi.

## Bilinen Hatalar ve Gelecek Planlar

### Partner Sistemi Geliştirmeleri

- Otomatik partner temizleme sistemi geliştirilecek.
- Partner istatistikleri eklenecek.
- Partner şablonları özelliği getirilecek.
- Partner kategorileri eklenecek.
- Otomatik partner bulma sistemi üzerinde çalışılacak.
- Partner rozetleri sistemi planlanıyor.
- Partner sıralaması özelliği eklenecek.
- Partner doğrulama sistemi geliştirilecek.
- Partner reklam sistemi üzerinde çalışılacak.

## Notlar

- Bu güncelleme ile partner sisteminin temelleri yeniden atıldı.
- Gelecek güncellemelerde yeni özellikler eklenmeye devam edecek.
- Kullanıcı geri bildirimleri doğrultusunda iyileştirmeler yapılacak.


