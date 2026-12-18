<div align="center">

# 🤖 Haritada Beş Noktaya Gezinme

### ROS 2 Humble | TurtleBot3 | Nav2 | Python

**`tb3_gezgin_py`**

TurtleBot3 robotunun SLAM ile oluşturulan harita üzerinde belirlenen beş farklı hedef noktaya sırasıyla otonom olarak ulaşmasını sağlayan ROS 2 projesi.

</div>

---

## 📌 Proje Hakkında

Bu proje kapsamında TurtleBot3 robotunun `turtlebot3_world` simülasyon ortamındaki haritası SLAM kullanılarak oluşturulmuştur. Elde edilen harita `map.pgm` ve `map.yaml` dosyaları olarak kaydedilmiştir.

Oluşturulan harita üzerinde robotun beş farklı noktaya sırasıyla gitmesini sağlamak amacıyla `tb3_gezgin_py` isimli bir ROS 2 Python paketi geliştirilmiştir.

Robotun hedef noktaları bir parametre dosyasından okunmakta ve gezinme işlemleri `nav2_simple_commander` kullanılarak gerçekleştirilmektedir.

## 🎯 Projenin Amaçları

- SLAM kullanarak TurtleBot3 simülasyon ortamının haritasını oluşturmak.
- Haritayı `map.pgm` ve `map.yaml` dosyaları olarak kaydetmek.
- `tb3_gezgin_py` ROS 2 Python paketini oluşturmak.
- `rclpy` ve `nav2_simple_commander` kütüphanelerini kullanmak.
- Robotun beş farklı hedef noktaya sırasıyla gitmesini sağlamak.
- Hedef noktaları parametre dosyasından okumak.
- Her hedefe ulaşma sonucunu terminal ekranına yazdırmak.

## 🛠️ Kullanılan Teknolojiler

| Teknoloji | Açıklama |
|---|---|
| Ubuntu 22.04 | İşletim sistemi |
| ROS 2 Humble | Robotik yazılım altyapısı |
| Python | Programlama dili |
| TurtleBot3 | Mobil robot simülasyonu |
| SLAM | Haritalandırma |
| Nav2 | Otonom navigasyon |
| rclpy | ROS 2 Python kütüphanesi |
| nav2_simple_commander | Robot navigasyon kontrolü |
| YAML | Parametre yönetimi |

## 📁 Proje Klasör Yapısı

```text
ros2_ws/
└── src/
    └── tb3_gezgin_py/
        │
        ├── tb3_gezgin_py/
        │   ├── __init__.py
        │   └── ...
        │
        ├── pictures/
        │   ├── hareket.png
        │   ├── hareket2.png
        │   ├── robot.png
        │   └── terminal.png
        │
        ├── map.pgm
        ├── map.yaml
        ├── package.xml
        ├── setup.py
        ├── setup.cfg
        └── README.md
```

## 🗺️ 1. Haritanın Oluşturulması

İlk aşamada TurtleBot3 simülasyon ortamı başlatılarak SLAM yardımıyla ortamın haritası çıkarılmıştır.

Oluşturulan harita `map` adıyla kaydedilerek aşağıdaki dosyalar elde edilmiştir:

- `map.pgm`
- `map.yaml`

Harita dosyaları proje klasörüne eklenmiştir.

## 📦 2. ROS 2 Paketinin Oluşturulması

Harita oluşturma işleminin ardından `tb3_gezgin_py` isimli ROS 2 Python paketi hazırlanmıştır.

Paket içerisinde robotun hedef noktalar arasında otonom olarak hareket etmesini sağlayan gezinme uygulaması geliştirilmiştir.

## 📍 3. Beş Noktaya Gezinme

Robotun ziyaret edeceği beş farklı hedef nokta parametre dosyasında tanımlanmıştır.

Uygulama çalıştırıldığında:

1. Parametre dosyasındaki hedef noktalar okunur.
2. İlk hedef noktası navigasyon sistemine gönderilir.
3. Robot hedefe doğru hareket eder.
4. Hedefe ulaşma sonucu kontrol edilir.
5. Aynı işlem diğer dört hedef için sırasıyla tekrarlanır.

Bu sayede robot, belirlenen beş noktayı sırasıyla ziyaret eder.

## 🖥️ 4. Proje Ekran Görüntüleri

Projenin gerçekleştirilmesi sırasında alınan ekran görüntüleri `pictures/` klasöründe bulunmaktadır.

### Robotun Harita Üzerindeki Hareketi

<p align="center">
  <img src="tb3_gezgin_py/pictures/hareket.png" width="85%" alt="Robotun harita üzerindeki hareketi">
</p>

### İkinci Hareket Görüntüsü

<p align="center">
  <img src="tb3_gezgin_py/pictures/hareket2.png" width="85%" alt="Robotun ikinci hareket görüntüsü">
</p>

### TurtleBot3 Robotu

<p align="center">
  <img src="tb3_gezgin_py/pictures/robot.png" width="45%" alt="TurtleBot3 robotu">
</p>

### Terminal Çıktısı

<p align="center">
  <img src="tb3_gezgin_py/pictures/terminal.png" width="85%" alt="Terminal çıktısı">
</p>

## ⭐ 5. Bonus Özelliği

Ödevin bonus kısmı kapsamında robotun her hedef noktaya ulaşma sonucu terminal ekranına yazdırılmaktadır.

Böylece beş farklı hedef için gezinme işleminin sonuçları takip edilebilmektedir.

## 📤 Teslim İçeriği

- `tb3_gezgin_py` ROS 2 paketi
- `map.pgm` ve `map.yaml` harita dosyaları
- Komutları içeren `README.md`
- RViz2 ekran görüntüsü
- GitHub depo bağlantısı

---

<div align="center">

**ROS 2 Humble ile Otonom Robot Gezinmesi**

</div>
