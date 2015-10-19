Успешно скомпилил Hello World для STM32F429i-DISCO:

    #include "mbed/mbed.h"

    static void blinky(void) {
      static DigitalOut led(LED1);
      led = !led;
      printf("LED = %d \r\n",led.read());
    }

    void app_start(int, char**) {
      minar::Scheduler::postCallback(blinky).period(minar::milliseconds(1000));
    }

===========

Устанавливаем yotta и зависимости:
http://yottadocs.mbed.com/#installing

Билдим пример:
https://docs.mbed.com/docs/getting-started-mbed-os/en/latest/FirstProjectmbedOS/

Прошиваем командой OpenOCD (настройка см. выше):
openocd -f interface/stlink-v2.cfg -f board/stm32f4discovery.cfg -c "init" -c "reset init" -c "flash write_image erase build/stm32f429i-disco-gcc/source/blinky.bin 0x08000000 bin" -c "reset" -c "shutdown"

===========

Процесс установки под Debian 8:
apt-get install python-setuptools  cmake build-essential ninja-build python-dev libffi-dev libssl-dev
easy_install pip
pip install setuptools_scm

Пакет cryptography не обновлялся и я его скачал https://pypi.python.org/packages/source/c/cryptography/cryptography-1.0.2.tar.gz и поставил вручную:
python setup.py install

Для успешного билда пришлось доставить markupsafe:
pip install markupsafe

Остальное делал по инструкции по ссылкам выше:
mkdir blinky
cd blinky
yotta init
yotta target stm32f429i-disco-gcc
yotta install mbed-drivers
nano source/app.cpp
yotta build