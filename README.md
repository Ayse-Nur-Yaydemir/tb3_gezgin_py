\<div align="center">

# 🤖 Haritada Beş Noktaya Gezinme

### ROS 2 Humble | TurtleBot3 | Nav2 | Python

\<img src="pictures/robot.png" width="300" alt="TurtleBot3 Robotu">

**`tb3_gezgin_py`**

*TurtleBot3 robotunun SLAM ile oluşturulan harita üzerinde belirlenen beş farklı hedef noktaya sırasıyla otonom olarak ulaşmasını sağlayan ROS 2 projesi.*

\<br>



\


\</div>

---

## 📌 Proje Hakkında

Bu proje kapsamında TurtleBot3 robotunun `turtlebot3_world` simülasyon ortamındaki haritası SLAM (Simultaneous Localization and Mapping) kullanılarak oluşturulmuştur.

Oluşturulan harita `map.pgm` ve `map.yaml` dosyaları olarak kaydedilmiştir.

Harita üzerinde robotun belirlenen beş farklı hedef noktaya sırasıyla otonom olarak ulaşmasını sağlamak amacıyla `tb3_gezgin_py` isimli ROS 2 Python paketi geliştirilmiştir.

Robotun ziyaret edeceği hedef noktalar YAML parametre dosyasından okunmaktadır. Navigasyon işlemleri ise `nav2_simple_commander` kütüphanesi kullanılarak gerçekleştirilmektedir.

Projenin temel amacı, TurtleBot3 robotunun oluşturulan harita üzerinde birden fazla hedef noktaya otonom şekilde ulaşmasını sağlamaktır.

## 🎯 Projenin Amaçları

- SLAM kullanarak TurtleBot3 simülasyon ortamının haritasını oluşturmak.
- Oluşturulan haritayı `map.pgm` ve `map.yaml` dosyaları olarak kaydetmek.
- ROS 2 Python paketi geliştirmek.
- `rclpy` ve `nav2_simple_commander` kütüphanelerini kullanmak.
- Robotun beş farklı hedef noktaya sırasıyla ulaşmasını sağlamak.
- Hedef noktaları YAML parametre dosyasından okumak.
- Navigasyon işlemlerinin sonuçlarını terminal üzerinden takip etmek.

## 🛠️ Kullanılan Teknolojiler

| Teknoloji             | Kullanım Amacı                      |
| --------------------- | ----------------------------------- |
| Ubuntu 22.04          | İşletim sistemi                     |
| ROS 2 Humble          | Robotik yazılım altyapısı           |
| Python                | Programlama dili                    |
| TurtleBot3            | Mobil robot simülasyonu             |
| Gazebo                | Simülasyon ortamı                   |
| SLAM                  | Haritalandırma                      |
| Nav2                  | Otonom navigasyon                   |
| RViz2                 | Harita ve robot görselleştirme      |
| rclpy                 | ROS 2 Python istemci kütüphanesi    |
| nav2_simple_commander | Navigasyon kontrolü                 |
| YAML                  | Hedef noktaların parametre yönetimi |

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

Projenin ilk aşamasında TurtleBot3 simülasyon ortamı başlatılmış ve SLAM kullanılarak ortamın haritası oluşturulmuştur.

Robotun simülasyon ortamında hareket etmesiyle çevrenin haritası çıkarılmış ve oluşturulan harita `map` adıyla kaydedilmiştir.

Haritalandırma sonucunda aşağıdaki dosyalar elde edilmiştir:

- **map.pgm:** Oluşturulan harita görüntüsü.
- **map.yaml:** Haritanın çözünürlük, başlangıç konumu ve görüntü dosyası gibi bilgilerini içeren yapılandırma dosyası.

Bu dosyalar navigasyon aşamasında kullanılmak üzere proje klasörüne eklenmiştir.

## 📦 2. ROS 2 Paketinin Oluşturulması

Haritalandırma işleminin ardından `tb3_gezgin_py` isimli ROS 2 Python paketi oluşturulmuştur.

Paket içerisinde robotun belirlenen hedef noktalar arasında otonom hareket etmesini sağlayan gezinme uygulaması geliştirilmiştir.

Uygulamada kullanılan temel kütüphaneler:

- `rclpy`
- `nav2_simple_commander`

Navigasyon işlemleri Nav2 altyapısı üzerinden yürütülmektedir.

## 📍 3. Beş Noktaya Otonom Gezinme

Robotun ziyaret edeceği beş farklı hedef nokta parametre dosyasında tanımlanmıştır.

Uygulamanın çalışma mantığı aşağıdaki adımlardan oluşmaktadır:

1. Navigasyon sistemi başlatılır.
2. Parametre dosyasındaki beş hedef noktası okunur.
3. İlk hedef noktası navigasyon sistemine gönderilir.
4. Robot belirlenen hedefe doğru hareket eder.
5. Hedefe ulaşma durumu kontrol edilir.
6. Sonraki hedef noktası sisteme gönderilir.
7. Beş hedefin tamamı için aynı işlem sırasıyla tekrarlanır.

Bu işlem sonucunda TurtleBot3 robotu, belirlenen beş farklı noktayı sırasıyla ziyaret eder.

## 🖥️ 4. Proje Ekran Görüntüleri

Projenin geliştirilmesi ve çalıştırılması sırasında alınan ekran görüntüleri `pictures/` klasöründe bulunmaktadır.

### 🤖 TurtleBot3 Robotu

Robotun simülasyon ortamındaki görünümü:

\<div align="center"> \<img src="pictures/robot.png" width="55%" alt="TurtleBot3 robot görünümü"> \</div>

### 🗺️ Robotun Harita Üzerindeki Hareketi

Robotun oluşturulan harita üzerinde hedef noktaya doğru gerçekleştirdiği navigasyon:

\<div align="center"> \<img src="pictures/hareket.png" width="90%" alt="Robotun harita üzerindeki ilk hareketi"> \</div>

### 📍 İkinci Hareket Görüntüsü

Robotun harita üzerindeki gezinme sürecinden başka bir görüntü:

\<div align="center"> \<img src="pictures/hareket2.png" width="90%" alt="Robotun harita üzerindeki ikinci hareketi"> \</div>

### 💻 Terminal Çıktısı

Navigasyon uygulamasının çalıştırılması ve hedef noktaların ulaşım sonuçlarına ait terminal görüntüsü:

\<div align="center">
\<img src="pictures/terminal.png" width="90%" alt="Beş hedef noktanın terminal çıktısı">
\</div>

## ⭐ 5. Bonus Özelliği

Ödevin bonus kısmı kapsamında her hedef noktaya ulaşma durumu terminal ekranına yazdırılmaktadır.

Böylece robotun beş farklı hedef için gerçekleştirdiği navigasyon işlemleri takip edilebilmektedir.

Bu özellik sayesinde:

- Hedef noktalar arasındaki gezinme süreci izlenebilir.
- Her hedefin ulaşım sonucu görüntülenebilir.
- Navigasyon işleminin başarılı veya başarısız olduğu takip edilebilir.

## 🚀 6. Projenin Çalıştırılması

Öncelikle ROS 2 çalışma ortamı etkinleştirilir:

```bash
source /opt/ros/humble/setup.bash
```

Çalışma alanına geçilir:

```bash
cd ~/ros2_ws
```

Paketler derlenir:

```bash
colcon build --packages-select tb3_gezgin_py
```

Derleme sonrasında çalışma alanı etkinleştirilir:

```bash
source install/setup.bash
```

> **Not:** TurtleBot3 simülasyonu, harita, Nav2 ve gerekli parametre dosyaları önceden hazırlanmış olmalıdır. Gezinme uygulamasını başlatmak için pakette tanımlanan çalıştırılabilir dosya kullanılmalıdır.

## 📤 7. Teslim İçeriği

Proje kapsamında aşağıdaki dosyalar ve çıktılar hazırlanmıştır:

- `tb3_gezgin_py` ROS 2 Python paketi
- `map.pgm` harita dosyası
- `map.yaml` harita yapılandırma dosyası
- Proje açıklamalarını içeren `README.md`
- Robotun hareketini gösteren ekran görüntüleri
- Terminal çıktı görüntüsü
- TurtleBot3 robot görüntüsü

---

\<div align="center">

### 🤖 ROS 2 Humble ile Otonom Robot Gezinmesi

**TurtleBot3 | SLAM | Nav2 | Python**

\</div>
