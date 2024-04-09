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

