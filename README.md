# Bilişim Kulübü Sunucusu

Ad Soyad: Nurettin Sefa Dursun
Port: 8039

## Yaptıklarım

**Adım 1:** `free -h`, `df -h /`, `nproc` ve `ip -br a` ile belleği, kök dizinin diskini, çekirdek sayısını ve IP adresimi öğrendim.

**Adım 2:** `kulup` grubunu oluşturup kendimi ekledim. `/srv/kulup` klasörünü açıp sahibini ben, grubunu `kulup` yaptım ve `chmod 775` ile izin verdim: sahip ve grup okuyup yazar, diğerleri yalnızca okur.

**Adım 3:** Nginx'i kurdum. Ayar dosyasında portu 8039, kök klasörü `/srv/kulup` yaptım. `nginx -t` ile test edip servisi yeniden başlattım ve açılışta başlayacak şekilde etkinleştirdim.

**Adım 4:** `duyuru.sh`, `duyurular.txt` dosyasından duyuru sayısını ve zamanı alıp `/srv/kulup/index.html` sayfasını üretiyor. Betiği `crontab` ile her 5 dakikada bir tam yolla çalışacak şekilde ayarladım.

**Adım 5:** `ss -tln | grep 8039` ile Nginx'in portu dinlediğini, `curl -I` ile `200 OK` yanıtını gördüm. Sayfayı tarayıcıda da açtım.

**Adım 6:** `journalctl` ile Nginx servis günlüğüne, `access.log` ile gelen isteklerin IP, zaman, sayfa ve yanıt kodu bilgisine baktım.

**Adım 7:** `tar` ile `/srv/kulup` klasörünü tarihli bir `.tar.gz` arşivine yedekledim ve içeriğini açmadan listeledim.

## Yapay zekâ kullanımı

Yapay zekâyı SSH ve GitHub kurulumunu, hata mesajlarını ve komut çıktılarının anlamını öğrenmek için kullandım. Komutları kendi ortamımda çalıştırıp çıktıları kendim kontrol ettim.
