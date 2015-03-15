#Linux | ClamAV Zararlı Kod (Virus) Tarayıcı Terminal Ekranı Kullanım Kodları

### ClamAV Kurulumu
sudo apt-get install clamav

### ClamAV veritabanı oluşturmak
sudo gedit /etc/apt/sources.list

### Metin editöründe en alt satıra eklenecek
deb http://ppa.launchpad.net/ubuntu-clamav/ppa/ubuntu hardy main

### Veritabanına eklenecek kelimeler
sudo apt-key adv --recv-keys --keyserver keyserver.ubuntu.com 0xf80220d0e695a455e651ac4d8ab767895adc2037 
sudo apt-get update
sudo apt-get upgrade

### Güncel Veritabanı kontrolü
sudo freshclam

### Tarama işlemleri için kodlar /ev demek belirtilen konumum taratmayı sağlar / tüm bağlı disk alanlarını --bell zararlı kod bulunduğunda zil sesi olarak uyarı verir. Sudo ile kullanılmasıda root yetkisi sağlar
sudo clamscan -r /ev
sudo clamscan -r /
clamscan -r --bell -i /

### Otomatik olarak çalışan clamav için clamav-daemon 
ps aux | grep clamd 
Ayrıca htop veya top komutları da ne kadar işlemci ve bellek kullandığını gösterir. 

### Zararlı virüs olarak işaretlenen dosyaları silmek için clamscan veya clamdscan komutuna --remove parametresini eklerseniz zararlı virüsleri bulup silecektir. 