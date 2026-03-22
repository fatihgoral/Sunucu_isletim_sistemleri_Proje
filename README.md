# [cite_start]Sunucu İşletim Sistemleri - Web ve DNS Sunucusu Yapılandırması [cite: 4, 5, 6]

[cite_start]Bu proje, Debian tabanlı bir sunucu üzerinde Apache web sunucusu ve Bind9 DNS sunucusu kurulumunu, yapılandırmasını ve test süreçlerini içermektedir[cite: 31, 103, 288]. [cite_start]Proje kapsamında ana domain ve subdomain yönlendirmeleri yapılarak, sistemin ağ altyapısı uçtan uca çalışır hale getirilmiştir[cite: 6, 288].

## 🚀 Özellikler
* [cite_start]Debian tabanlı sunucu ağ yapılandırması ve arayüz kontrolleri[cite: 11, 12].
* [cite_start]Apache web sunucusu kurulumu ve VirtualHost entegrasyonu[cite: 31, 33].
* [cite_start]Bind9 ile yerel DNS sunucusu kurulumu ve Zone (Bölge) yapılandırması[cite: 103, 104].
* [cite_start]Ana domain (`fatihgoral.com`) ve Subdomain (`donanim.fatihgoral.com`) barındırma ve yönlendirme[cite: 68, 168].

## 🛠️ Kullanılan Teknolojiler
* [cite_start]**İşletim Sistemi:** Debian Linux [cite: 5, 12]
* [cite_start]**Web Sunucusu:** Apache2 [cite: 31]
* [cite_start]**DNS Sunucusu:** Bind9 [cite: 103]
* [cite_start]**Ağ ve Sorgu Araçları:** `iproute2` (ip link show), `dnsutils` (dig) [cite: 13, 215]

## ⚙️ Kurulum ve Yapılandırma Adımları

### 1. Ağ Ayarlarının Kontrolü ve Hazırlık
[cite_start]Sunucu kurulumunun ardından, sistemin ağ arayüzleri kontrol edilerek bağlantıya hazır olduğu doğrulanmıştır[cite: 12]. [cite_start]`ip link show` komutu ile loopback ve fiziksel ağ arayüzlerinin aktif durumu listelenmiştir[cite: 13, 14].

![Ağ Arayüzleri Kontrolü - Terminal](ss1.png)

### 2. Apache Web Sunucusu Kurulumu
[cite_start]Sistem paketleri güncellendikten sonra `apt install apache2` komutu ile Apache sunucusu kurulmuştur[cite: 62]. [cite_start]Ana domain için `/var/www/fatihgoral.com` dizini kök dizin olarak oluşturulmuş ve VirtualHost yapılandırması (`ServerName`, `DocumentRoot`) tamamlanmıştır[cite: 69, 86, 87].

![Ana Domain Web Arayüzü](ss2.png)

### 3. Bind9 DNS Sunucusu Yapılandırması
[cite_start]Alan adı çözümlemeleri için Bind9 paketi kurulmuştur[cite: 123]. [cite_start]`named.conf.local` dosyası üzerinden ana domain için zone tanımlaması yapılmış ve sistemin `resolv.conf` dosyasına sunucunun kendi IP adresi (`10.95.82.75`) nameserver olarak eklenmiştir[cite: 134, 142].

### 4. Subdomain Oluşturma ve Doğrulama
[cite_start]Ana domain altında `donanim.fatihgoral.com` subdomaini için ayrı bir web dizini (DocumentRoot) ve VirtualHost dosyası hazırlanmıştır[cite: 144, 174]. [cite_start]DNS zone dosyasında bu subdomain için gerekli 'A' kaydı tanımlanarak IP adresine yönlendirilmesi sağlanmıştır[cite: 212]. [cite_start]Son olarak, `dig` komutu ile DNS sorguları detaylı şekilde test edilmiştir[cite: 243, 271].

![DNS Çözümleme Testi - Terminal](ss3.png)

![Subdomain Web Arayüzü](ss4.png)

## 🛑 Karşılaşılan Sorunlar ve Çözümler
Geliştirme sürecinde karşılaşılan bazı temel sorunlar ve uygulanan çözüm adımları:
* [cite_start]**Erişim Problemleri:** Kurulum sırasında düzgün çalışmayan servisler kontrol edilip yeniden başlatılmış ve yapılandırma dosyaları gözden geçirilmiştir[cite: 279, 280].
* [cite_start]**Sentaks ve Yapılandırma Hataları:** Dosyalardaki eksik veya hatalı satırlar düzeltildikten sonra servisler (Apache/Bind9) yeniden yüklenmiştir[cite: 282, 283].
* [cite_start]**VirtualHost Etkinleştirme:** Apache kurulduktan sonra sitenin tarayıcıdan açılmaması sorunu, `sudo a2ensite` komutu kullanılarak site yapılandırmasının aktif edilmesi ve servisin yeniden başlatılmasıyla çözülmüştür[cite: 284, 285, 286].

## 👨‍💻 Geliştirici
[cite_start]**Muhammed Fatih Göral** [cite: 8]  
[cite_start]Bursa Teknik Üniversitesi - Bilgisayar Mühendisliği [cite: 1, 3]
