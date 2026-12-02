# Bilişim Kulübü Sunucu Kurulumu

**Hazırlayan:** Sevim Şeyma Saygıner
**Sunucu Portu:** 8064

## Yapılan Adımlar

* **Adım 0 (Depo Kurulumu):** GitHub üzerinde `bsat-kulup-sunucu` adıyla herkese açık bir depo oluşturdum, SSH anahtarımı tanımlayıp depoyu yerel ortamıma klonladım.
* **Adım 1 (Makine Analizi):** Sunucuyu kurmadan önce `free`, `df`, `nproc` ve `ip` komutlarıyla sistemin bellek, disk doluluğu, çekirdek sayısı ve ağ arayüzü bilgilerini inceleyip kaydettim.
* **Adım 2 (Kulüp Klasörü ve İzinler):** `kulup` grubunu oluşturup kullanıcımı gruba dahil ettim; `/srv/kulup` dizinini açarak grup üyelerinin yazabileceği, diğer kullanıcıların ise yalnızca okuyabileceği (`drwxrwxr-x`) şekilde yetkilendirdim.
* **Adım 3 (Nginx Web Sunucusu):** Nginx paketini kurdum, varsayılan yapılandırma dosyasında dinlenecek portu `8xxx` ve kök dizini `/srv/kulup` olarak güncelleyip servisi başlangıçta otomatik çalışacak şekilde ayarladım.
* **Adım 4 (Duyuru Betiği ve Cron):** `duyurular.txt` dosyasındaki satırları okuyup `/srv/kulup/index.html` sayfasını üreten `duyuru.sh` betiğini yazdım ve `cron` zamanlayıcısı ile her 5 dakikada bir otomatik çalışmasını sağladım.
* **Adım 5 (Ağ ve Port Kontrolü):** `ss` komutuyla sunucunun belirlenen TCP portunu dinlediğini, `curl` ve tarayıcı üzerinden ise `200 OK` yanıtıyla sayfanın sorunsuz yayınlandığını doğruladım.
* **Adım 6 (Sistem ve Erişim Günlükleri):** `journalctl` ile Nginx servis kayıtlarını ve `/var/log/nginx/access.log` dosyasından gelen HTTP isteklerinin erişim kayıtlarını inceledim.
* **Adım 7 (Yedekleme):** `/srv/kulup` klasörünü tarih damgalı sıkıştırılmış bir `.tar.gz` arşivi olarak `~/yedek` dizinine yedekledim ve arşiv içeriğini listeledim.

## Yapay Zekâ Kullanımı

Adımlardaki terminal komutlarının parametrelerini (örneğin `tar`, `ss` ve `cron` zamanlama sözdizimi) doğrulamak, SSH bağlantı hatasını çözmek ve aldığım komut çıktılarını 14. haftadaki kontrol sınavına yönelik yorumlamak amacıyla yapay zekâdan destek aldım.
