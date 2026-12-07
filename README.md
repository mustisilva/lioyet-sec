[README.md](https://github.com/user-attachments/files/35996362/README.md)
# Lioyet Sec

Yerel, **statik** güvenlik analiz aracı. Dosyaları, linkleri ve SMS/e-posta
metinlerini inceleyip risk işaretlerini gösterir.

> Gerçek bir antivirüsün yerini **tutmaz**. Yeşil sonuç "kesin güvenli" demek
> değildir; yalnızca tanımlı kalıplara rastlanmadığı anlamına gelir.

## Ne yapar?
- **Dosya/klasör tarama:** gerçek dosya türü, uzantı hileleri, PE yapısı, arşiv
  ve Office içeriği (makro, uzak şablon, DDE), gizlenmiş betikler, ClickFix
  sayfaları, entropi, hash, dosyadaki yazılar.
- **Link & mesaj analizi:** sahte site, marka/yazım taklidi, kargo ve e-Devlet
  SMS tuzakları.
- **Canlı koruma (opsiyonel):** seçtiğin klasöre inen yeni dosyaları tarar.
- **Karantina, güvenilir liste, HTML/TXT/JSON/CSV rapor, hash doğrulama,
  parola aracı.**

## Ne YAPMAZ? (gizlilik ve güven)
- Taradığı dosyaları **çalıştırmaz**, açmaz.
- Dosyaları, linkleri veya metinleri **hiçbir yere yüklemez**; kendi başına
  internete bağlanmaz.
- Tek ağ etkileşimi: "VirusTotal'da ara" düğmesi, onay sorduktan sonra yalnızca
  **SHA-256 değerini** tarayıcıda açar.
- Verilerini (geçmiş, ayarlar, karantina) yalnızca bilgisayarındaki
  `~/.lioyetsec` klasöründe tutar. Ayarlar → "Veri klasörünü aç".
- Başka program başlatmaz; tek istisna "Konumu aç" gibi düğmelerle işletim
  sisteminin dosya yöneticisini (Explorer/Finder) açmasıdır.
- Başlangıca kendini eklemez, sistem ayarlarını değiştirmez. Dosya taşıma
  yalnızca **senin onayınla** (karantina) veya senin açtığın otomatik karantina
  ayarıyla olur.

## Çalıştırma (kaynaktan, önerilen)
```
python lioyetsec.py
```
Python 3.9+ gerekir. Linux'ta: `sudo apt install python3-tk`.
Sürükle-bırak için (isteğe bağlı): `pip install tkinterdnd2`

## Exe derleme (Windows)
`lioyetsec.py` ile aynı klasördeki `build_exe.bat` dosyasını çalıştır. Betik temiz bir
sanal ortam kurar, PyInstaller'ı **klasör modunda ve UPX olmadan** çalıştırır,
zip paketini ve `SHA256SUMS.txt` dosyasını üretir.

## Doğrulama
İndirdiğin paketin hash'i aşağıdakiyle aynı olmalı
(Lioyet Sec içinde: Araçlar → Hash Doğrula, ya da PowerShell:
`Get-FileHash dosya.zip -Algorithm SHA256`).

```
<buraya SHA256SUMS.txt içeriğini yapıştır>
```

VirusTotal sonucu: `<buraya bağlantıyı yapıştır>`

## Neden bazı antivirüsler uyarabilir? (yanlış alarm)
- PyInstaller ile üretilen, **imzasız** exe'ler yapı olarak (paketlenmiş Python
  + ek veri/"overlay") zararlılara benzediği için makine öğrenmesi tabanlı
  motorlarca sık işaretlenir (adında `!ml`, "Static ML", "confidence" geçenler).
- Bu program zaten kötü amaçlı kalıp **listeleri** içerir (tarayabilmek için).
- Güvenmek istemeyen için: kaynak kod bu depoda, `python lioyetsec.py` ile
  doğrudan çalıştırılabilir ve kendi exe'ni derleyebilirsin.

Yanlış alarmları ilgili üreticilere "false positive" olarak bildirmek
herkesin işini kolaylaştırır.

## Lisans
MIT — bkz. `LICENSE`.
