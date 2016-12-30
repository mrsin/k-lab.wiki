1. Запустить Raspberry Pi
Войти в систему под именем robo (из терминала, либо удалённо по SSH).
2. В одном сеансе терминала выполнить команды:

    ```
    export ROS_IP=192.168.1.201    
    roscore
    ```
Вывод команды будет примерно такой (обратите внимание на строку **ROS_MASTER_URI**):

    ```
    robo@roboRpi:~$ roscore
    ... logging to /home/robo/.ros/log/5c3535b6-d0e8-11e5-a7a5-b827eb8dd641/roslaunch-roboRpi-2905.log
    Checking log directory for disk usage. This may take awhile.
    Press Ctrl-C to interrupt
    Done checking log file disk usage. Usage is <1GB.
    
    started roslaunch server http://192.168.1.201:44794/
    ros_comm version 1.12.6
    
    
    SUMMARY
    ========
    
    PARAMETERS
     * /rosdistro: kinetic
     * /rosversion: 1.12.6
    
    NODES
    
    auto-starting new master
    process[master]: started with pid [2916]
    ROS_MASTER_URI=http://192.168.1.201:11311/
    
    setting /run_id to 5c3535b6-d0e8-11e5-a7a5-b827eb8dd641
    process[rosout-1]: started with pid [2929]
    started core service [/rosout]
    ```
3. В другом сеансе терминала запускается драйвер стенда:
    
    ```
    export ROS_MASTER_URI=http://192.168.1.201:11311/
    export ROS_IP=192.168.1.201
    rosrun ros_aw_stand_driver stand_trans_layer port:=/dev/ttyAMA0
    ```
Здесь `ROS_MASTER_URI` указывается тот, который присутствует в выводе команды `roscore`.  
`ROS_IP` указывается тот же, что и в п.2.
Аргумент `port` указывает на порт, через который производится связь с контроллером STM32F407. В данном случае указывается порт /dev/ttyAMA0, который указывает на встроенный UART.
4. Далее необходимо настроить связь компьютера с Raspberry Pi. Для этого компьютер подключается к Raspbery Pi по Ethernet. В свойствах адаптера необходимо установить статический адрес 192.168.1.200 и маску подсети 255.255.255.0.    
Проверить связь можно с помощью утилиты `ping`:    
На компьютере выполнить `ping 192.168.1.201`.    
На Raspberry Pi выполнить `ping 192.168.1.200`
5. В консоли Matlab необходимо настроить переменные сети ROS:
    
    ```
    setenv('ROS_IP','192.168.1.200')
    setenv('ROS_MASTER_URI','http://192.168.1.201:11311')
    ````
Затем выполняется подключение к сети ROS командой `rosinit`.
Проверить подключение можно, запросив список топиков командой `rostopic list`.    
Если в списке топиков присутствует `/encoder_status`, то связь установлена. Далее необходимо проверить связь с нодой /stand_trans_layer, для этого можно создать клиент сервиса /set_epos_current:

    ````
    eposclient = rossvcclient('/set_epos_current')
    req = rosmessage(eposclient)
    req.epos_current = 0
    resp = call(eposclient, req)
    ````