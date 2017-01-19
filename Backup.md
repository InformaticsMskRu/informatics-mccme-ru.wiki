## Хранение

Бэкапы хранятся на сервере с иноверками: `/backup`
Так же текущий дамп базы хранится на фронте в: `/backup/mysql`

## Логика

### rsync

Все копирование между фронтом и сервером инвокеров происходит rsync.
Конфиг rsync лежит: `/etc/rsyncd.conf`

Скрипты запускающие синхронизацию лежат в папке: `/var/backup_scripts` на сервере с инвокерами.
### Бекап базы

По крону в 1:30 запускается mysqldump на все наши базы. Дамп сохраняется в `/backup/mysql`.
Скрипт дампа базы лежит в `/var/informatics_scripts/backup_database.sh`.
Дальше по крону каждый день в 5:30 на сервере с инвокерами запускается скрипт(`/var/backup_scripts/bscript-database`) который делается. rsync дампа.

### Бекап pynformatics, moodlewww, moodledata, /home/judges

Здесь происходит простое копирование rsync, смотри конфиг rsync и `/var/backup_scripts`.