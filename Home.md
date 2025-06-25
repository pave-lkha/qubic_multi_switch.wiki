# Установка

Установить планируемые для запуска майнеры.
В полётном листе этого майнера в поле "Доп. параметры конфигурации" внести параметры по аналогии с указанными:

## Простой вариант

-INIT_1 killall -I -w lolminer

-INIT_2 killall -I -w apoolminer

-INIT_3 nohup nvidia-smi dmon -s e -d 15

-A_1 killall -I -w lolminer

-A_2 cd /hive/miners/custom/apoolminer_hiveos

-A_3 nohup apoolminer --algo qubic --account %WAL% --cpu-off --cpu-off-slave --gpu-off-slave --pool %POOL% --worker %WORKER_NAME% --mode 0

-B_1 killall -I -w apoolminer

-B_2 cd /hive/miners/lolminer/1.96

-B_3 nohup lolMiner.exe --coin ZEL --pool ru.flux.herominers.com:1200 --user t1MhX3hzrVfhBYDb6KQUvDm4XLx5U52fAW7.%WORKER_NAME% --watchdog off

### Пояснение
* INIT_#
 команды запускаемые один раз при запуске
* A_#
 команды запускаемые когда активен кубик
* B_# 
 команды запускаемые в простое кубика
* killall -I -w
 закрытие ожидающего майнера (обязательный параметр)
* nohup nvidia-smi dmon -s e -d 15
 вывод ошибок
* cd /hive/miners/custom/каталог_майнера
 переход в каталог (обязательный параметр для майнеров)

### Пример полётного листа

![image](https://github.com/user-attachments/assets/c8560e0f-a4a5-4023-b174-97f11e62534f)
