# Домашнее задание к занятию "Резервное копирование" - Белов Михаил


### Задание 1

Команда резервного копирования директории:

```
rsync -ac --progress --exclude=".*" ~ /tmp/backup
```

![Backup home directory](./img/backup_home_directory.png)`


---

### Задание 2

Запись добавленная в cron с помощью crontab -e для ежедневного выполнения скрипта в 2:00: 

```
0 2 * * * /usr/local/bin/backup_home.sh
```

![Результат выполнения скрипта](./img/backup_script.png)
![Лог скрипта](./img/backup_script-2.png)
