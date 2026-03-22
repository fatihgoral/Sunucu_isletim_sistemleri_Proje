# Sunucu İşletim Sistemleri - Web ve DNS Sunucusu Yapılandırması

Bu proje, Debian tabanlı bir sunucu üzerinde Apache web sunucusu ve Bind9 DNS sunucusu kurulumunu, yapılandırmasını ve test süreçlerini içermektedir. Proje kapsamında ana domain ve subdomain yönlendirmeleri yapılarak, sistemin ağ altyapısı uçtan uca çalışır hale getirilmiştir.

## 🚀 Özellikler
* Debian tabanlı sunucu ağ yapılandırması ve arayüz kontrolleri.
* Apache web sunucusu kurulumu ve VirtualHost entegrasyonu.
* Bind9 ile yerel DNS sunucusu kurulumu ve Zone (Bölge) yapılandırması.
* Ana domain (`fatihgoral.com`) ve Subdomain (`donanim.fatihgoral.com`) barındırma ve yönlendirme.

## 🛠️ Kullanılan Teknolojiler
* **İşletim Sistemi:** Debian Linux 
* **Web Sunucusu:** Apache2 
* **DNS Sunucusu:** Bind9 
* **Ağ ve Sorgu Araçları:** `iproute2` (ip link show), `dnsutils` (dig) 

## ⚙️ Kurulum ve Yapılandırma Adımları

### 1. Ağ Ayarlarının Kontrolü ve Hazırlık
Sunucu kurulumunun ardından, sistemin ağ arayüzleri kontrol edilerek bağlantıya hazır olduğu doğrulanmıştır. `ip link show` komutu ile loopback ve fiziksel ağ arayüzlerinin aktif durumu listelenmiştir.

![Ağ Arayüzleri Kontrolü - Terminal](ss1.png)

### 2. Apache Web Sunucusu Kurulumu
Sistem paketleri güncellendikten sonra `apt install apache2` komutu ile Apache sunucusu kurulmuştur. Ana domain için `/var/www/fatihgoral.com` dizini kök dizin olarak oluşturulmuş ve VirtualHost yapılandırması (`ServerName`, `DocumentRoot`) tamamlanmıştır.

![Ana Domain Web Arayüzü](ss2.png)

### 3. Bind9 DNS Sunucusu Yapılandırması
Alan adı çözümlemeleri için Bind9 paketi kurulmuştur. `named.conf.local` dosyası üzerinden ana domain için zone tanımlaması yapılmış ve sistemin `resolv.conf` dosyasına sunucunun kendi IP adresi (`10.95.82.75`) nameserver olarak eklenmiştir.

### 4. Subdomain Oluşturma ve Doğrulama
Ana domain altında `donanim.fatihgoral.com` subdomaini için ayrı bir web dizini (DocumentRoot) ve VirtualHost dosyası hazırlanmıştır. DNS zone dosyasında bu subdomain için gerekli 'A' kaydı tanımlanarak IP adresine yönlendirilmesi sağlanmıştır. Son olarak, `dig` komutu ile DNS sorguları detaylı şekilde test edilmiştir.

![DNS Çözümleme Testi - Terminal](ss3.png)

![Subdomain Web Arayüzü](ss4.png)

## 🛑 Karşılaşılan Sorunlar ve Çözümler
Geliştirme sürecinde karşılaşılan bazı temel sorunlar ve uygulanan çözüm adımları:
* **Erişim Problemleri:** Kurulum sırasında düzgün çalışmayan servisler kontrol edilip yeniden başlatılmış ve yapılandırma dosyaları gözden geçirilmiştir.
* **Sentaks ve Yapılandırma Hataları:** Dosyalardaki eksik veya hatalı satırlar düzeltildikten sonra servisler (Apache/Bind9) yeniden yüklenmiştir.
* **VirtualHost Etkinleştirme:** Apache kurulduktan sonra sitenin tarayıcıdan açılmaması sorunu, `sudo a2ensite` komutu kullanılarak site yapılandırmasının aktif edilmesi ve servisin yeniden başlatılmasıyla çözülmüştür.

## 👨‍💻 Geliştirici
**Muhammed Fatih Göral** Bursa Teknik Üniversitesi - Bilgisayar Mühendisliği
