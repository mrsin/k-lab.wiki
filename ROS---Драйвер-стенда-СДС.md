### Введение
В данной статье представлено руководство по подключению драйвера стенда системы динамической стабилизации.

### Установка ROS Kinetic
Установка ROS подробно описана в статье на [wiki.ros.org](http://wiki.ros.org/kinetic/Installation).

### Настройка рабочего пространства catkin
ROS Kinetic использует систему сборки catkin. Подробнее про настройку рабочего пространства можно прочитать в статье [Create a workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace) на wiki.ros.org.

### Установка драйвера
Предположим, что в домашнем каталоге пользователя присутствует директория `catkin_ws`, являющаяся настроенным рабочим пространством catkin.
````
cd ~/catkin_ws/src
git clone http://k-lab.arruinea.ru/aalotaki/ros-aw-msg-srv.git
git clone http://k-lab.arruinea.ru/aalotaki/ros-aw-stand-driver.git
cd ..
catkin_make
source devel/setup.bash
````
На данном этапе в catkin_ws находятся установленные исходные коды и исполняемые файлы драйвера. Запуск драйвера производится командой `rosrun ros_aw_stand_driver stand_trans_layer`

### Предоставляемые интерфейсы
Нода stand_trans_layer производит запись показаний энкодера на стенде в топик `/encoder_status`. В топике содержатся данные типа `std_msgs/Int16`.    
Нода предоставляет сервис установки силы тока на контроллере Epos `/set_epos_current`, принимающий значение типа `int16`.
