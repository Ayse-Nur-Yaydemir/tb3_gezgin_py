Haritada Beş Noktaya Gezinme (tb3_gezgin_py)

Bu proje, ROS 2 üzerinde TurtleBot3 robotunun harita üzerinde belirlenen beş farklı hedef noktaya sırayla gitmesini sağlar. Robotun konumlandırılması ve hedeflere otonom olarak ulaşması için rclpy ve nav2_simple_commander kullanılır.
Projenin Amacı

    turtlebot3_world ortamının haritasını SLAM kullanarak çıkarmak.
    Oluşturulan haritayı map.pgm ve map.yaml dosyaları olarak kaydetmek.
    tb3_gezgin_py adlı ROS 2 Python paketini oluşturmak.
    Beş hedef noktasını bir parametre dosyasından okumak.
    Robotu bu noktalara sırayla göndermek.
    Her hedefe ulaşıldığında sonucu terminale yazdırmak.

Kullanılan Teknolojiler

    Ubuntu 22.04
    ROS 2 Humble
    Python
    rclpy
    nav2_simple_commander
    TurtleBot3
    SLAM Toolbox
    Nav2

Proje Dosya Yapısı
tb3_gezgin_py/
├── tb3_gezgin_py/
│   ├── __init__.py
│   └── gezgin.py
├── config/
│   └── noktalar.yaml
├── pictures/
│   ├── hareket.png
│   ├── hareket2.png
│   ├── robot.png
│   └── terminal.png
├── map.pgm
├── map.yaml
├── package.xml
├── setup.py
├── setup.cfg
└── README.md

    Dosya ve klasya adları kendi paketinizde farklıysa bu bölümü mevcut yapınıza göre güncelleyin. map.pgm ve map.yaml dosyaları paket içerisinde teslim edilmelidir.

1. Haritanın Oluşturulması

Öncelikle TurtleBot3 modelini belirleyin ve simülasyon ortamını başlatın:
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py

Yeni bir terminal açarak SLAM Toolbox'ı çalıştırın:
ros2 launch slam_toolbox online_async_launch.py use_sim_time:=True

Robotu klavye teleop aracıyla ortamda gezdirerek haritanın oluşturulmasını sağlayın. Harita tamamlandığında başka bir terminalde haritayı kaydedin:
ros2 run nav2_map_server map_saver_cli -f ~/map

Bu komut sonucunda map.pgm ve map.yaml dosyaları oluşturulur. İki dosyayı da tb3_gezgin_py paketinin ana dizinine kopyalayın.
2. Paketin Oluşturulması ve Bağımlılıklar

Paket ament_python altyapısı kullanılarak oluşturulur. Gerekli ROS 2 paketlerinin kurulu olduğundan emin olun:
sudo apt update
sudo apt install ros-humble-navigation2 ros-humble-nav2-bringup \
ros-humble-turtlebot3 ros-humble-turtlebot3-simulations \
ros-humble-slam-toolbox

Çalışma alanının ana dizininde paketi oluşturmak için:
cd ~/ros2_ws/src
ros2 pkg create tb3_gezgin_py --build-type ament_python --dependencies rclpy

nav2_simple_commander bağımlılığını da paketinizin package.xml dosyasında belirtin.
3. Beş Hedef Noktanın Tanımlanması

Robotun gideceği beş hedef, Python koduna sabit olarak yazılmak yerine YAML parametre dosyasından okunur. config/noktalar.yaml dosyasında hedeflerin konum ve yönelim değerleri tanımlanır.

Örnek dosya biçimi:
gezgin:
  ros__parameters:
    noktalar:
      - [X1, Y1, YAW1]
      - [X2, Y2, YAW2]
      - [X3, Y3, YAW3]
      - [X4, Y4, YAW4]
      - [X5, Y5, YAW5]

X, Y ve YAW alanlarını kendi haritanızdaki beş hedefin gerçek değerleriyle doldurun. YAW, robotun hedefte bakacağı yönü radyan cinsinden belirtir. Parametre dosyasındaki düğüm adı (gezgin), Python düğümünüzün adıyla aynı olmalıdır.
4. Paketin Derlenmesi ve Çalıştırılması

Çalışma alanının ana dizinine dönün ve paketi derleyin:
cd ~/ros2_ws
colcon build --packages-select tb3_gezgin_py
source install/setup.bash

Simülasyon ve Nav2 çalışır durumdayken gezgin düğümünü parametre dosyasıyla başlatın:
ros2 run tb3_gezgin_py <çalıştırılabilir_dosya_adı> --ros-args --params-file src/tb3_gezgin_py/config/noktalar.yaml

<çalıştırılabilir_dosya_adı> alanına setup.py içerisindeki console_scripts bölümünde tanımlanan çalıştırılabilir adı yazın.
5. Çalışma Mantığı

    Düğüm, parametre dosyasından beş hedef noktanın koordinatlarını okur.
    Hedef noktalar sırayla nav2_simple_commander aracılığıyla Nav2 sistemine gönderilir.
    Robot mevcut hedefine ulaşana veya gezinme işlemi başarısız olana kadar sonuç takip edilir.
    Her hedef için gezinme sonucu terminale yazdırılır.
    Bir hedef tamamlandıktan sonra sıradaki hedefe geçilir.

Ekran Görüntüleri
Robotun hareketi

İkinci hareket görüntüsü

TurtleBot3 robotu

Terminal çıktısı

Teslim İçeriği

    tb3_gezgin_py ROS 2 Python paketi
    map.pgm ve map.yaml harita dosyaları
    Komutları ve çalışma adımlarını açıklayan README.md
    RViz2 / robot hareketi ve terminal ekran görüntüleri
    GitHub depo bağlantısı

Not

Harita dosyaları, parametre dosyası ve ekran görüntüleri GitHub deposuna eklenmelidir. Projenin başka bir bilgisayarda çalıştırılabilmesi için gerekli ROS 2 ve TurtleBot3 bağımlılıkları da kurulmuş olmalıdır
