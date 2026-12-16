# Bilişim Sistemleri Altyapı ve Teknolojileri - Kulüp Sunucusu

- **Ad Soyad:** İsmail Zahteroğulları
- **Yayın Portu:** 8001

## Yapılan Adımlar

- **Adım 0 (Depo Kurulumu):** GitHub üzerinde herkese açık `bsat-kulup-sunucu` deposunu oluşturdum, SSH anahtarımı tanımlayarak Ubuntu sanal makinesine klonladım ve `kanitlar/` dizinini açtım.
- **Adım 1 (Makineyi Tanıma):** Sunucunun bellek, kök disk doluluğu, işlemci çekirdeği sayısı ve ağ arayüzü/IP bilgilerini kontrol edip `kanitlar/1-makine.txt` dosyasına kaydettim.
- **Adım 2 (Kulüp Klasörü ve İzinler):** `kulup` grubunu oluşturup kendi kullanıcımı gruba ekledim; `/srv/kulup` dizininin sahipliğini `ubuntu:kulup` ve erişim izinlerini `775` (`drwxrwxr-x`) olarak ayarladım.
- **Adım 3 (Web Sunucusu - Nginx):** Nginx kurulumunu yaptım, varsayılan 80 portunu `8001` ve kök dizini `/srv/kulup` olacak şekilde düzenleyip servisi etkinleştirdim.
- **Adım 4 (Duyuru Betiği ve Cron):** `duyurular.txt` satırlarını sayarak güncel tarihle `/srv/kulup/index.html` sayfasını üreten `duyuru.sh` betiğini tamamladım ve her 5 dakikada bir çalışması için `cron` zamanlayıcısına ekledim.
- **Adım 5 (Ağdan Kontrol):** `ss` ile `8001` TCP portunun dinlendiğini, `curl -I` ile HTTP `200 OK` yanıtı döndüğünü ve tarayıcı üzerinden sayfanın açıldığını doğruladım.
- **Adım 6 (Günlükler):** `journalctl` ile Nginx servis günlüklerinin ve `tail` ile `/var/log/nginx/access.log` erişim kayıtlarının son 5 satırını inceleyip kanıt dosyasına aktardım.
- **Adım 7 (Yedekleme):** `~/yedek` dizini altına `/srv/kulup` klasörünün `kulup-YYYY-AA-GG.tar.gz` biçiminde sıkıştırılmış tarihli yedeğini aldım ve arşiv içeriğini açmadan listeledim.
- **Adım 8 (Belgelendirme ve Git):** Her adımı ayrı kayıtlar (commit) halinde GitHub'a gönderdim ve proje özetini bu `README.md` dosyasında topladım.

## Yapay Zekâ Kullanımı

Bu ödev sürecinde komutların ve parametrelerin ne işe yaradığını adım adım anlamak, karşılaştığım SSH bağlantı yönlendirmesi ve Nginx yapılandırma hatalarını teşhis etmek amacıyla yapay zekâdan rehberlik aldım. Önerilen tüm komutları inceleyerek bizzat çalıştırdım ve oluşan terminal çıktılarını kendim doğruladım.
