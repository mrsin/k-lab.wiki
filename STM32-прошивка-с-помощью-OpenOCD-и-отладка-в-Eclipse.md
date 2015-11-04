В лаборатории робототехники КубГУ есть микроконтроллеры STM32F429I-Discovery, STM32F411RE-Nucleo. В основе мощный 32-битный ARM-процессор с математическим сопроцессором (STM32F4...) + отладчик JTAG (ST-LINK 2). Т.е. в отличие от, например, Arduino, можно ставить точки останова, пошагово отлаживать программу, смотреть состояние переменных, стек и т.д.

1. Заходим на https://launchpad.net/gcc-arm-embedded и скачиваем компилятор под свою платформу. Это компилятор от разработчиков ядра ARM. Им можно скомпилировать программы под эти контроллеры, например, на базе библиотек, примеров и шаблонов из STM32F4 CubeMX (http://www.st.com/stm32cube) или libopencm3 (http://libopencm3.org/). В результате компиляции вы должны получить бинарные файлы .hex или .bin для прошивки контроллера и .elf файл для отладки.

2. Устанавливаем OpenOCD под свою платформу. Это программа для прошивки и отладки контроллера по JTAG:
http://openocd.sourceforge.net/

3. Настраиваем работу с программаторм STLINK2 в своей ОС.

В Windows надо установить драйвер для STLINK2:
    http://www.st.com/web/catalog/tools/FM147/SC1887/PF258167
    или
    http://www.st.com/web/catalog/tools/FM147/SC1887/PF259459

В Linux настроить права на USB через UDEV:
    cat /etc/udev/rules.d/49-stlinkv2.rules

    # stm32 discovery boards, with onboard st/linkv2
    # ie, STM32L, STM32F4.
    # STM32VL has st/linkv1, which is quite different

    SUBSYSTEM=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="3748", \
    MODE:="0666", \
    SYMLINK+="stlinkv2_%n"

    # If you share your linux system with other users, or just don't like the
    # idea of write permission for everybody, you can replace MODE:="0666" with
    # OWNER:="yourusername" to create the device owned by you, or with
    # GROUP:="somegroupname" and mange access using standard unix groups.

Перезагрузить правила UDEV
    udevadm control --reload-rules

Пример команды прошивки контроллера:
  openocd -f interface/stlink-v2.cfg -f board/stm32f4discovery.cfg -c "init" -c "reset init" -c "flash write_image erase myblink.hex" -c "reset" -c "shutdown"

3. Скачиваем сборку Eclipse для C/C++ и установливаем ее как обычно под свою ОС.

Импортируем код в новый проект:
    File > New... > Makefile Project with Existing Code

Устанавливаем дополнительный пакет GDB Hardware Debugging:


Run > Debug configurations...
GDB Hardware Debugging

openocd -f interface/stlink-v2.cfg -f board/stm32f4discovery.cfg -c "init"


https://developer.mbed.org/cookbook/eclipse-for-building-and-debugging