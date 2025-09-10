# 🐧 Linux Komutları ve Notlarım

Bu döküman, **Linux Kullanıcıları Derneği**'nde gördüğüm derslerden kendi tuttuğum notların düzenlenmiş halidir.  
Terminal komutları, kullanıcı yönetimi, dosya işlemleri, süreç yönetimi, sıkıştırma, ağ araçları ve daha fazlasını içerir.  

---

## 📂 Dosya ve Dizin İşlemleri
```bash
ls -a             # Tüm dosyaları (gizli olanlar dahil) listeler
pwd               # Bulunduğun dizini gösterir
mkdir klasör      # Yeni klasör oluşturur
touch dosya.txt   # Boş dosya oluşturur
cp a.txt b.txt    # Dosya kopyalar
mv a.txt b.txt    # Dosya taşır veya yeniden adlandırır
rm dosya.txt      # Dosya siler
rm -r klasör      # Klasörü ve içindekileri siler
```

---

## 📖 Dosya Görüntüleme ve Düzenleme
```bash
cat dosya.txt         # Dosya içeriğini gösterir
tail -n 10 dosya.txt  # Son 10 satırı gösterir
sort dosya.txt        # Sıralama yapar
nano dosya.txt        # Dosyayı nano editör ile açar
vim dosya.txt         # Dosyayı vim editör ile açar
```

---

## 👤 Kullanıcı Yönetimi
```bash
whoami                  # Kullanıcı adını gösterir
passwd                  # Şifre değiştirme
su kullanici            # Kullanıcı değiştirme
useradd kullanici       # Yeni kullanıcı ekleme
userdel kullanici       # Kullanıcı silme
adduser kullanici       # Daha detaylı kullanıcı ekleme
deluser kullanici       # Daha detaylı kullanıcı silme
usermod -aG grup isim   # Kullanıcı özelliklerini değiştirme
groupadd grup           # Yeni grup ekleme
w                       # Sisteme bağlı kullanıcıları gösterir
```

---

## 🔑 Yetkiler ve Sahiplik
```bash
chmod 755 dosya.txt       # Dosya izinlerini değiştirme
chown ugur:grup dosya.txt # Sahipliği değiştirme
getfacl dosya.txt         # Dosya yetkilerini gösterme
setfacl -m u:ugur:rwx .   # Belirli kullanıcıya izin verme
```

---

## ⚙️ Sistem Yönetimi
```bash
date                       # Tarih gösterir
df -h                      # Disk durumu
free -h                    # RAM durumu
hostname                   # Bilgisayar adı
top / htop / btop          # Sistem izleme
ps aux                     # Çalışan işlemleri listeleme
kill PID                   # İşlem sonlandırma
kill -l                    # Tüm sinyalleri listeleme
systemctl status ssh       # Servis durumunu gösterme
systemctl start ssh        # Servisi başlatma
systemctl stop ssh         # Servisi durdurma
systemd-analyze            # Açılış süresi analizi
dmesg | head -n 50         # Çekirdek loglarını görüntüleme
```

---

## 🔎 Dosya Arama
```bash
find / -name "*.txt"            # txt uzantılı dosyaları bulur
find / -size +2M                # 2MB'dan büyük dosyaları bulur
find / -user ugur               # Belirli kullanıcıya ait dosyaları bulur
find / -perm 644                # İzinlere göre arama
find / -mtime -1 -type f        # Son 1 günde değişen dosyalar
```

---

## 🔍 Metin İşleme
```bash
grep root /etc/passwd     # "root" geçen satırları bulur
grep -i root /etc/passwd  # Büyük/küçük harf duyarsız arama
grep ^t dosya.txt         # t ile başlayan satırlar
grep bash$ dosya.txt      # bash ile biten satırlar

cut -d: -f1,3 /etc/passwd | tail -5   # Kullanıcı adları ve UID’leri
awk -F: '/kamp/{print $5}' /etc/passwd # "kamp" içeren kullanıcı açıklaması

sed -e '/roman/d' -e 's/root/yönetici/g' /etc/passwd
sed 's/$/ >>>/g' /etc/passwd   # Satır sonuna >>> ekler
```

---

## 🗜️ Sıkıştırma ve Arşivleme
```bash
tar -cvf dosya.tar klasör/   # Klasörü arşivle
tar -xvf dosya.tar           # Arşivi aç
gzip dosya.txt               # Dosyayı gzip ile sıkıştır
bzip2 dosya.txt              # Dosyayı bzip2 ile sıkıştır
xz dosya.txt                 # Dosyayı xz ile sıkıştır
```

---

## 🌐 Ağ Araçları
```bash
nslookup site.com      # Domain’in IP adresini öğrenme
scp dosya.txt user@ip:/path     # Dosya kopyalama
rsync dosya user@ip:/path       # Dosya senkronizasyonu
```

---

## ⏳ Görev Zamanlama
```bash
cron                    # Zamanlanmış görevler
crontab -e              # Görev ekleme
ctrl + R                # Terminal geçmişinde arama
history                 # Geçmiş komutlar
history | more          # Sayfa sayfa geçmiş görüntüleme
!!                      # Son komutu tekrar çalıştırma
```

---

## 💡 Ek Notlar
- `/etc/passwd` : Kullanıcı bilgileri
- `/etc/shadow` : Şifre hash bilgileri
- `/etc/group`  : Gruplar
- `echo $?`     : Son çalıştırılan komutun çıkış kodunu gösterir (0 = başarılı)
- GitHub Student Pack ile **DigitalOcean’da 200$ kredi** alınabiliyor 🚀

---

✍️ **Not:** Bu repo tamamen eğitim amaçlıdır. Eksik gördüğün yerleri kendine göre geliştirebilirsin.
