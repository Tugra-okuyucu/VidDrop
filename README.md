# VidDrop
Gelişmiş Video & MP3 İndirici
Python, CustomTkinter ve yt-dlp kullanılarak geliştirilmiş, modern arayüzlü ve çoklu bağlantı destekli bir video ve ses indirme uygulamasıdır.
Özellikler
Çoklu İndirme: Her satıra bir link yazarak birden fazla videoyu sırayla indirebilme.
Kalite ve Format Seçenekleri:
Video - 1080p (MP4)
Video - 4K (MP4)
Sadece Ses - MP3 (192 kbps)
Tema Desteği: Tek tıkla Açık / Koyu tema geçişi.
Klasör Seçimi: İndirilen dosyaların kaydedileceği konumu belirleyebilme.
Donmayan Arayüz: İndirme işlemleri arka planda (`threading`) çalıştığı için arayüz yanıt vermeye devam eder.
Gereksinimler
Python 3.8 veya üzeri
FFmpeg (1080p/4K video-ses birleştirme ve MP3 dönüştürme işlemleri için sisteminizde kurulu ve `PATH`'e ekli olmalıdır.)
Kurulum ve Çalıştırma
1. Kaynak Koddan Çalıştırma
```bash
git clone [https://github.com/KULLANICI_ADIN/REPO_ADIN.git](https://github.com/KULLANICI_ADIN/REPO_ADIN.git)
cd REPO_ADIN
pip install -r requirements.txt
python video_indirici.py
