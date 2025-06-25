# Установка

Установить планируемые для запуска майнеры.
В полётном листе этого майнера в поле "Доп. параметры конфигурации" внести параметры по аналогии с указанными:

## Простой вариант

-INIT_1 killall -I -w lolminer<br>
-INIT_2 killall -I -w apoolminer<br>
-INIT_3 nohup nvidia-smi dmon -s e -d 15<br>
-A_1 killall -I -w lolminer<br>
-A_2 cd /hive/miners/custom/apoolminer_hiveos<br>
-A_3 nohup apoolminer --algo qubic --account %WAL% --cpu-off --cpu-off-slave --gpu-off-slave --pool %POOL% --worker %WORKER_NAME% --mode 0<br>
-B_1 killall -I -w apoolminer<br>
-B_2 cd /hive/miners/lolminer/1.96<br>
-B_3 nohup lolMiner.exe --coin ZEL --pool ru.flux.herominers.com:1200 --user t1MhX3hzrVfhBYDb6KQUvDm4XLx5U52fAW7.%WORKER_NAME% --watchdog off<br>

### Пояснение
* INIT_#<br>
 команды запускаемые один раз при запуске
* A_#<br>
 команды запускаемые когда активен кубик
* B_# <br>
 команды запускаемые в простое кубика
* killall -I -w<br>
 закрытие ожидающего майнера (обязательный параметр)
* nohup nvidia-smi dmon -s e -d 15<br>
 вывод ошибок
* cd /hive/miners/custom/каталог_майнера<br>
 переход в каталог (обязательный параметр для майнеров)

### Пример полётного листа

![image](https://github.com/user-attachments/assets/c8560e0f-a4a5-4023-b174-97f11e62534f)

## Полный вариант

-INIT_1 killall -I -w xmrig

-INIT_2 killall -I -w rigel

-INIT_3 killall -I -w apoolminer

-INIT_4 nohup nvidia-smi dmon -s e -d 15

-A_3060 nvtool -i 0 --setcoreoffset 150 --setclocks 1807 --setmemoffset 900 --setpl 140

-A_2070 nvtool -i 1 --setcoreoffset 150 --setclocks 1300 --setmemoffset 1000 --setpl 105

-A_1 killall -I -w apoolminer

-A_2 killall -I -w rigel

-A_3 cd /hive/miners/custom/apoolminer_hiveos

-A_4 nohup apoolminer --algo qubic --account %WAL% --cpu-off --cpu-off-slave --gpu-off-slave --pool %POOL% --worker %WORKER_NAME% --mode 1 --rest --port 5001 

-A_CPU cd /hive/miners/xmrig-new/xmrig/6.22.3

-A_CPU nohup xmrig --donate-level 1 -o ru.salvium.herominers.com:1230 -a rx/0 -u 

SaLvs7gjaqvPtYgApb8q28UKnmTMzwU5Y9sEWpLXBZ9UAYu5DoJ5xEhX42hWv4pmn1TWRE56vYphVH9kEdRzUn8xGWucTfM2BBX.%WORKER_NAME% -t 1 --keepalive

-B_3060 nvtool -i 0 --setcoreoffset 150 --setclocks 1807 --setmemoffset 900 --setpl 140

-B_2070 nvtool -i 1 --setcoreoffset 150 --setclocks 1300 --setmemoffset 1000 --setpl 105

-B_1 killall -I -w xmrig

-B_2 killall -I -w apoolminer

-B_3 cd /hive/miners/rigel/1.22.1

-B_4 nohup rigel -d 0 -a octopus -o stratum+tcp://ru.conflux.herominers.com:1170 -u cfx:aambypeg4pc01smwkzneuvuef27jev4ua2rg9g89x8.%WORKER_NAME% --no-watchdog --no-tui --dag-reset-mclock off --fan-control _

-B_5 nohup rigel -a quai -d 1 -o stratum+tcp://ru.quai.herominers.com:1185 -u 0x0061276a6D57B214D6DBF6790dAaf3126de36822.%WORKER_NAME% --no-watchdog --no-tui --dag-reset-mclock off --fan-control _

-B_CPU cd /hive/miners/custom/apoolminer_hiveos

-B_CPU nohup apoolminer --algo qubic_xmr --account %WAL% --thread-slave 1 --gpu-off --gpu-off-slave --pool %POOL% --worker %WORKER_NAME%