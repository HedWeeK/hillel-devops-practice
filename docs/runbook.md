# Runbook: сервіси shop на VM devops

<!-- Скопіюйте цей файл у docs/runbook.md і заповніть усі розділи реальними даними з вашої VM. -->

## Сервіси

| Сервіс | Юніт | Користувач / група | Де логи | Примітки |
|---|---|---|---|---|
| `nginx` | /usr/lib/systemd/system/nginx.service | master - root / worker - www-data  | logs: /var/log/nginx/access.log, error.log, <br> journald: <br> Dec 28 20:35:37 devops systemd[1]: Starting nginx.service - A high performance web server and a reverse proxy server... <br> Dec 28 20:35:37 devops systemd[1]: Started nginx.service - A high performance web server and a reverse proxy server. | конфіг сайту: `/etc/nginx/sites-available/shop` |
| `shop-status` | /etc/systemd/system/shop-status.service | shop / shopdev | ubuntu@devops:~/hillel-devops-practice$ journalctl -u shop-status -f <br> Dec 28 21:18:43 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:18:43Z, user=shop, pid=6559) <br> Dec 28 21:19:13 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:19:13Z, user=shop, pid=6559) <br> Dec 28 21:19:44 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:19:43Z, user=shop, pid=6559) <br> Dec 28 21:20:14 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:20:14Z, user=shop, pid=6559) <br> Dec 28 21:20:44 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:20:44Z, user=shop, pid=6559) <br> Dec 28 21:21:14 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:21:14Z, user=shop, pid=6559) <br> Dec 28 21:21:44 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:21:44Z, user=shop, pid=6559) Dec 28 21:22:14 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:22:14Z, user=shop, pid=6559) <br> Dec 28 21:22:44 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:22:44Z, user=shop, pid=6559) <br> Dec 28 21:23:14 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:23:14Z, user=shop, pid=6559) | скрипт `/usr/local/bin/shop-status` (оновлюємо вручну з репозиторію) |

## Алгоритм діагностики, коли сервіс не працює

TODO: запишіть своїми словами 6 кроків діагностики сервісу systemd (з розділу 4 конспекту).

## Інциденти

### Інцидент 1: процес убито (SIGKILL)

- **Симптом:** TODO
- **Діагностика (реальний вивід `systemctl status` / `journalctl`):**
  ```text
  TODO
  ```
- **Причина (хто підняв сервіс і чому):** TODO
- **Виправлення:** TODO

### Інцидент 2: опечатка в ExecStart (203/EXEC)

- **Симптом:** TODO
- **Діагностика (реальний вивід `systemctl status` / `journalctl` з `203/EXEC`):**
  ```text
  TODO
  ```
- **Причина:** TODO
- **Виправлення:** TODO

### Інцидент 3: втрата права запису в /srv/shop/www

- **Симптом (що бачить користувач сайту і `systemctl status`):** TODO
- **Діагностика (реальний вивід `journalctl`, `namei -l`, `sudo -u shop test -w`):**
  ```text
  TODO
  ```
- **Причина:** TODO
- **Виправлення та як не допустити знову:** TODO

<!-- Завдання з зірочкою (опційно): додайте нижче розділ ## Hardening shop-status
     із порівнянням systemd-analyze security shop-status до і після додаткових обмежень. -->
