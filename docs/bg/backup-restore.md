# Резервни копия и възстановяване

> Навигация: [Назад: Поддръжка](maintenance-upgrades.md) | [Индекс](../../README.md#reading-order-document-index) | Следва: [Отстраняване на проблеми](troubleshooting.md) | EN: [Backup & Restore](../en/backup-restore.md)

## 1. Компоненти за защита
- База данни (схема `ojs`)
- Директория с файлове (`/var/ojs-files`)
- Публични файлове (`public/`)
- Конфигурация: `config.inc.php`
- Собствени плъгини и теми

## 2. Примерен скрипт за архивиране
`/usr/local/sbin/backup_ojs.sh` (примерен):
```bash
#!/usr/bin/env bash
set -euo pipefail
TS=$(date +%F-%H%M)
BACKUP_ROOT=/var/backups/ojs
mkdir -p "$BACKUP_ROOT"

# Database
mysqldump --single-transaction --quick --routines ojs > "$BACKUP_ROOT/db-$TS.sql"

# Files
sudo tar -czf "$BACKUP_ROOT/files-$TS.tgz" /var/ojs-files
sudo tar -czf "$BACKUP_ROOT/public-$TS.tgz" -C /var/www/ojs public

# Config & meta
cp /var/www/ojs/config.inc.php "$BACKUP_ROOT/config-$TS.inc.php"

# Prune (keep 30 daily)
find "$BACKUP_ROOT" -type f -mtime +30 -delete
```

Cron:
```bash
sudo chmod 750 /usr/local/sbin/backup_ojs.sh
sudo crontab -e
0 2 * * * /usr/local/sbin/backup_ojs.sh >> /var/log/backup_ojs.log 2>&1
```

## 3. Синхронизация към външна локация
Използвайте rclone или rsync през SSH към вторична локация (с шифриране, ако политиката го изисква).

## 4. Процедура по възстановяване (при авария)
1. Подгответе чиста машина.
2. Инсталирайте стека (следвайте ръководството за инсталация).
3. Създайте празна база данни.
4. Импортирайте последния SQL дъмп:
```bash
mysql ojs < db-YYYY-MM-DD-HHMM.sql
```
5. Възстановете файловете:
```bash
tar -xzf files-YYYY-MM-DD-HHMM.tgz -C /
tar -xzf public-YYYY-MM-DD-HHMM.tgz -C /var/www/ojs
```
6. Поставете `config.inc.php`.
7. Коригирайте собствеността и правата.
8. Тествайте приложението.

## 5. Проверка
Ежемесечно: симулирайте възстановяване в тестова (staging) среда; проверете входа в системата и примерна статия.

---
> Назад: [Поддръжка](maintenance-upgrades.md) | Следва: [Отстраняване на проблеми](troubleshooting.md) | Индекс: [Document Index](../../README.md#reading-order-document-index) | EN: [Backup & Restore](../en/backup-restore.md)
