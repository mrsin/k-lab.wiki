В лаборатории робототехники КубГУ есть микроконтроллеры STM32F429I-Discovery, STM32F411RE-Nucleo. В основе мощный 32-битный ARM-процессор с математическим сопроцессором (STM32F4...) + отладчик JTAG (ST-LINK 2). Т.е. в отличие от, например, Arduino, можно ставить точки останова, пошагово отлаживать программу, смотреть состояние переменных, стек и т.д.

## Компилятор ##

Заходим на https://launchpad.net/gcc-arm-embedded и скачиваем компилятор под свою платформу. Это компилятор от разработчиков ядра ARM. Им можно скомпилировать программы под эти контроллеры. Каталог bin, где находится файл arm-none-eabi-gcc, нужно прописать в переменную окружения PATH.
В Ubuntu sudo apt-get install gcc-arm-none-eabi

## Библиотека и примеры ##

Теперь необходимо установить библиотеку, шаблоны проектов и примеры. В отличие Arduino, под STM32 есть несколько популярных вариантов низкоуровневых библиотек, которые работают на голом железе, библиотек с высоким уровнем абстракции, полноценных операционных систем.

Наиболее популярны библиотеки HAL, SPL и libopencm3. При разработке проекта под STM32 надо выбрать какую-то одну, смешивать их затруднительно и лишено смысла т.к. решают они одну задачу.

а) STM32CubeMX (http://www.st.com/stm32cube) -- это графический инструмент настройки и генерации шаблонов проектов, библиотека Hardware Abstraction Layer (HAL)  и примеры кода от разработчиков процессоров STM32 под все их процессоры и микроконтроллеры.

Сейчас HAL -- это наиболее активно поддерживаемая ST и сообществом библиотека для STM32, на ней легко переносить код на другие процессоры, в том числе еще не вышедшие, на ней основаны драйверы для Mbed OS от ARM для этих контроллеров, поэтому в лаборатории мы делаем упор на её изучение и использование.

Генератор проектов STM32CubeMX работает как отдельное приложение под Java. Чтобы его установить под Linux или MacOS надо переименовать установочный exe-файл в jar и выполнить:

    java -jar SetupSTM32CubeMX-4.11.0.jar

Также есть версия STM32CubeMX в виде плагина к Eclipse (http://www.st.com/web/en/catalog/tools/PF257931). Для ее установки нужно в Eclipse выбрать:

    Help > Install New Software...

Нажать кнопки Add..., затем Archive... и выбрать zip-архив с плагином.

STM32CubeMX умеет генерировать проекты для нескольких IDE: EWARM, MDK-ARM 4 и 5, TrueStudio и SW4STM32. Eclipse пока напрямую не поддерживается.

Чтобы скомпилировать проект и работать с ним в Eclipse через обычные Make-файлы необходимо сгенерировать проект для IDE SW4STM32 с помощью STM32CubeMX, а затем сгенерировать make-файл с помощью скрипта https://github.com/baoshi/CubeMX2Makefile. Для этого понадобится Python 2.7 и команда:

    CubeMX2Makefile.py путь_к_проекту_SW4STM32

Потом открыть сгенерированный файл и удалить кавычки в строчке с CDEFS. Например,

    C_DEFS = -D__weak="__attribute__\(\(weak\)\)" -D__packed="__attribute__\(\(__packed__\)\)" -DUSE_HAL_DRIVER -DSTM32F303xC

заменить на 

     C_DEFS = -D__weak=__attribute__\(\(weak\)\) -D__packed=__attribute__\(\(__packed__\)\) -DUSE_HAL_DRIVER -DSTM32F303xC

После этого скомпилировать проект можно командой make в каталоге проекта. Для Windows предварительно нужно будет установить GNU Make (http://gnuwin32.sourceforge.net/packages/make.htm) и GNU Core Utilites (http://gnuwin32.sourceforge.net/packages/coreutils.htm), под Ubuntu/Debian Linux достаточно установить пакет make.

Импортировать проект в Eclipse так:

    File > New > Makefile Project With Existing Code

Выбираем Cross GCC


б) ST Peripheral Library ака SPL. Предыдущая версия библиотеки от ST, производителем более не поддерживается, для новых процессоров выходить не будет и не рекомендуется для старта новых проектов. Библиотека более низкоуровневая и более зрелая, чем HAL. На нее написано массу литературы, примеров и кода. Отличить примеры на ней от примеров на HAL можно по префиксам HAL в именах некоторых функций, например, GPIO_Init() в SPL стал HAL_GPIO_Init() в HAL.

в) Библиотека libopencm3 (http://libopencm3.org/) и примеры (https://github.com/libopencm3/libopencm3). После установки компилируется командой make, а прошивается командой make flash. Импорт в Eclipse аналогично. Эта библиотека появилась как opensource-ответ (лицензия LGPL) на не совсем понятные условия лицензирования библиотек от ST и ARM. Сейчас, когда HAL и CMSIS выпущенны по лицензии BSD, это не очень актуально. Хотя качество библиотеки libopencm3, документация и примеры очень хороши. В отличие от двух предыдущих, библиотека работает не только на STM32, но и на других процессорах на ядре ARM Cortex M*. Это позволяет переносить код без особых изменеий на котроллеры разных производителей.


Не зависимо от библиотеки в результате компиляции вы должны получить бинарные файлы .hex или .bin для прошивки контроллера и .elf файл для отладки.

## STLINK2 ##

Это программатор и отладчик JTAG, встроенный в платы Discovery и Nucleo. Настраиваем работу с программаторм STLINK2 в своей ОС.

В Windows надо установить драйвер для STLINK2:

    http://www.st.com/web/catalog/tools/FM147/SC1887/PF258167
    или
    http://www.st.com/web/catalog/tools/FM147/SC1887/PF259459

В Linux настроить права на USB через UDEV. Для этого надо положить в /etc/udev/rules.d/ файл openocd-bin/share/openocd/contrib/99-openocd.rules, который идет в комплекте с openocd. Перезагрузить правила UDEV:

    udevadm control --reload-rules

После этого при подключении контроллера по USB команда dmesg должна показывать данные устройства, в том числе имя файла вида ttyACMX, а в случае Nucleo будет показывать подключение флешки для закачки прошивки.

## OpenOCD ##

Устанавливаем OpenOCD под свою платформу. Это программа для прошивки и отладки контроллера по JTAG:

http://openocd.org/

Желательно собрать свежую версию из исходников по инструкции на официальном сайте и прописать в путь. Но можно установить неофициальные бинарные пакеты. В Ubuntu sudo apt-get install openocd

Если все сделано правильно, то следующая команда должна соединяться с контроллером и выводить данные о нем:

    openocd -f interface/stlink-v2.cfg -f board/stm32f4discovery.cfg

Правильная команда для прошивки программы в контроллер:

    openocd -f interface/stlink-v2.cfg -f board/stm32f4discovery.cfg -c "init" -c "reset init" -c "flash write_image erase myblink.hex" -c "reset" -c "shutdown"

## Отладка в Eclipse ##

Скачиваем gdb-arm-none-eabi. В Ubuntu sudo apt-get install gdb-arm-none-eabi

Скачиваем сборку Eclipse для C/C++ и установливаем ее как обычно под свою ОС.

Импортируем код в новый проект:

    File > New... > Makefile Project with Existing Code

Устанавливаем дополнительный пакет GDB Hardware Debugging:

![](https://raw.githubusercontent.com/wiki/mrsin/k-lab/STM32-eclipse-debug/hardware_debugger.jpg)

и GNU ARM OpenOCD Debugging с репозитория http://gnuarmeclipse.sourceforge.net/updates

Добавляем новую конфигурацию отладки и настраиваем как на картинках.

Run > Debug configurations...

![](https://raw.githubusercontent.com/wiki/mrsin/k-lab/STM32-eclipse-debug/debug_configuration1.png)
![](https://raw.githubusercontent.com/wiki/mrsin/k-lab/STM32-eclipse-debug/debug_configuration2.png)

Теперь в консоли запускаем openocd:

    openocd -f interface/stlink-v2.cfg -f board/stm32f4discovery.cfg

А в Eclipse нажимаем на отладку. Если все ок, то Eclipse предложит перейти в перспективу отладки и остановит программу. Можно ставить точку останова в коде и возобновить работу программы.

![](https://raw.githubusercontent.com/wiki/mrsin/k-lab/STM32-eclipse-debug/debug_eclipse.png)

## Семихостинг ##

Выводит printf("Some Debug Data\r\n") в консоль OpenOCD с помощью JTAG, наличие \r\n в конце обязательно т.к. иначе данные где-то буферизуются и не выводятся на экран. Для этого в опции линкера в Make-файле надо добавить:

    -specs=nosys.specs -specs=nano.specs -specs=rdimon.specs -lc -lrdimon

Для корректного вывода float в printf/sprintf добавить ключ

    LDFLAGS += -u _printf_float

В Initialization Commands на вкладке Startup в параметрах конфигурации отладки OpenOCD в Eclipse добавить:

    monitor arm semihosting enable

## Дополнительные ссылки ##

Подробнее про настройку Eclipse

https://developer.mbed.org/cookbook/eclipse-for-building-and-debugging

## Отладка с помощью EmbSysRegView ##

Можно смотреть все регистры на паузе, заливка на плату автоматически, вывод в консоль жклипса
#TODO как сделать, чтобы работал printf

Устанавливаем плагины к eclipse с репозитория http://embsysregview.sourceforge.net/update:

  Embedded Systems Register View (SFR)
  EmbSysRegView Data

Создаем debug configuration в GDB OpenOCD Debugging