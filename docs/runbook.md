# Runbook: сервіси shop на VM devops

<!-- Скопіюйте цей файл у docs/runbook.md і заповніть усі розділи реальними даними з вашої VM. -->

## Сервіси

| Сервіс | Юніт | Користувач / група | Де логи | Примітки |
|---|---|---|---|---|
| `nginx` | /usr/lib/systemd/system/nginx.service | master - root / worker - www-data  | logs: /var/log/nginx/access.log, error.log, <br> journald: <br> Dec 28 20:35:37 devops systemd[1]: Starting nginx.service - A high performance web server and a reverse proxy server... <br> Dec 28 20:35:37 devops systemd[1]: Started nginx.service - A high performance web server and a reverse proxy server. | конфіг сайту: `/etc/nginx/sites-available/shop` |
| `shop-status` | /etc/systemd/system/shop-status.service | shop / shopdev | ubuntu@devops:~/hillel-devops-practice$ journalctl -u shop-status -f <br> Dec 28 21:18:43 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:18:43Z, user=shop, pid=6559) <br> Dec 28 21:19:13 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:19:13Z, user=shop, pid=6559) <br> Dec 28 21:19:44 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:19:43Z, user=shop, pid=6559) <br> Dec 28 21:20:14 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:20:14Z, user=shop, pid=6559) <br> Dec 28 21:20:44 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:20:44Z, user=shop, pid=6559) <br> Dec 28 21:21:14 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:21:14Z, user=shop, pid=6559) <br> Dec 28 21:21:44 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:21:44Z, user=shop, pid=6559) Dec 28 21:22:14 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:22:14Z, user=shop, pid=6559) <br> Dec 28 21:22:44 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:22:44Z, user=shop, pid=6559) <br> Dec 28 21:23:14 devops shop-status[6559]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T19:23:14Z, user=shop, pid=6559) | скрипт `/usr/local/bin/shop-status` (оновлюємо вручну з репозиторію) |

## Алгоритм діагностики, коли сервіс не працює

1. Перевірка статуса та первинних логів через systemctl status, на цьому кроці можна побачити чи працює сервіс до 10 рядків логу journalctl та з яким статусом(кодом) було завершення, це допомагає оцінити чи не було це ручне завершення та в чому первинна помилка.
2. Перевірка журналу в детальному форматі через journalctl -u *service* -b, де ключ -u показує інформацію якого сервіса нам потрібно а ключ -b показує логи поточного старту сервісу (також можна ввести -b -1 щоб побачити логи попереднього завантаження та це працює і на збільшення -2 позаминулий раз), це потрібно щоб проаналізувати в чому була помилка та більш детально її локалізувати для подальшого усунення.
3. Перевірити вивід systemctl cat *service* для розуміння чи не проблема у файлі та чи не було щось змінено у самому файлі сервісу.
4. Перевірка запуску від імені сервісу sudo -u *serice-user* /usr/local/bin/... щоб побачити логи запуску та перед цим якщо у сервіса є можливість увімкнути режим дебагу для більшої кількості логів та кращої локалізації проблеми.
5. Перевірка прав доступу для сервісу через namei -l /path/to/service , ls -ld /path/to/service, для перевірки що проблема не з правами доступу сервіса до виконання, читання або запису (в залежності від файлу які саме права потрібні).
6. Перевірка синтаксису файла сервісу systemd-analyze verify *service-file*, потрібно щоб впевнитись у правильності синтаксису та виправити помилку (я б переніс цей шаг на 4 місце після systemctl cat *service*)

## Інциденти

### Інцидент 1: процес убито (SIGKILL)

- **Симптом:** status=9/KILL
- **Діагностика (реальний вивід `systemctl status` / `journalctl`):**
  ```text
  Systemctl status shop-status

  ● shop-status.service - shop status writer 
      Loaded: loaded (/etc/systemd/system/shop-status.service; enabled; preset: enabled)
      Active: active (running) since Tue 2026-12-29 01:48:33 EET; 13s ago
  Invocation: 4dadcb16516a44ddb0c830cd86cd5486
    Main PID: 12006 (bash)
        Tasks: 2 (limit: 3504)
      Memory: 1.7M (max: 64M, available: 62.2M, peak: 2.6M)
          CPU: 26ms<
      CGroup: /system.slice/shop-status.service
              ├─12006 bash /usr/local/bin/shop-status
              └─12013 sleep 30

  Dec 29 01:48:31 devops systemd[1]: shop-status.service: Consumed 7.186s CPU time over 4h 43min 48.190s wall clock time, 3M memory peak.
  Dec 29 01:48:33 devops systemd[1]: shop-status.service: Scheduled restart job, restart counter is at 1.
  Dec 29 01:48:33 devops systemd[1]: Started shop-status.service - shop status writer.
  Dec 29 01:48:33 devops shop-status[12006]: shop-status: старт (user=shop, pid=12006, root=/srv/shop/www, interval=30s)
  Dec 29 01:48:33 devops shop-status[12006]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T23:48:33Z, user=shop, pid=12006)

  Journalctl -u shop-status -f

  Dec 29 01:48:31 devops systemd[1]: shop-status.service: Sent signal SIGKILL to main process 6559 (bash) on client request.
  Dec 29 01:48:31 devops systemd[1]: shop-status.service: Killed unit cgroup '/system.slice/shop-status.service' with SIGKILL on client request.
  Dec 29 01:48:31 devops systemd[1]: shop-status.service: Main process exited, code=killed, status=9/KILL
  Dec 29 01:48:31 devops systemd[1]: shop-status.service: Failed with result 'signal'.
  Dec 29 01:48:31 devops systemd[1]: shop-status.service: Consumed 7.186s CPU time over 4h 43min 48.190s wall clock time, 3M memory peak.
  Dec 29 01:48:33 devops systemd[1]: shop-status.service: Scheduled restart job, restart counter is at 1.
  Dec 29 01:48:33 devops systemd[1]: Started shop-status.service - shop status writer.
  Dec 29 01:48:33 devops shop-status[12006]: shop-status: старт (user=shop, pid=12006, root=/srv/shop/www, interval=30s)
  Dec 29 01:48:33 devops shop-status[12006]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T23:48:33Z, user=shop, pid=12006)
  Dec 29 01:49:03 devops shop-status[12006]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T23:49:03Z, user=shop, pid=12006)
  Dec 29 01:49:33 devops shop-status[12006]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T23:49:33Z, user=shop, pid=12006)
  Dec 29 01:50:04 devops shop-status[12006]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T23:50:03Z, user=shop, pid=12006)
  Dec 29 01:50:34 devops shop-status[12006]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T23:50:34Z, user=shop, pid=12006)
  Dec 29 01:51:04 devops shop-status[12006]: shop-status: оновлено /srv/shop/www/status.json (2026-12-28T23:51:04Z, user=shop, pid=12006)

  ```
- **Причина (хто підняв сервіс і чому):** Піднято стандартними засобами systemd в systemctl cat shop-status пристуня строка Restart=on-failure, через яку systemd розуміє що якщо сервіс впав потрібно його запустити знову, якщо статус systemctl status був би не active після падіння то йдемо далі по алгоритму, наразі діагностика завершилась на кроці 3.
- **Виправлення:** Не потребує, засоби systemd відпрацювали коректно та відновили сервіс як і треба, інцедент був створено власноруч, якщо це була б проблема постійного падіння сервісу виправлення скоріш за все потребувало перевірки ресурсів серверу (диск або оперативна пам'ять) або перевірки помилок коду сервісу.

### Інцидент 2: опечатка в ExecStart (203/EXEC)

- **Симптом:** 203/EXEC
- **Діагностика (реальний вивід `systemctl status` / `journalctl` з `203/EXEC`):**
  ```text
  ● shop-status.service - shop status writer
      Loaded: loaded (/etc/systemd/system/shop-status.service; enabled; preset: enabled)
      Active: activating (auto-restart) (Result: exit-code) since Tue 2026-12-29 02:06:20 EET; 899ms ago
  Invocation: 932ac28bd34342bda1a7f812e3fb8953
      Process: 12469 ExecStart=/usr/local/bin/shop-statuss (code=exited, status=203/EXEC)
    Main PID: 12469 (code=exited, status=203/EXEC)
    Mem peak: 1.9M
          CPU: 12ms
  Dec 29 02:06:20 devops systemd[1]: Started shop-status.service - shop status writer.
  Dec 29 02:06:20 devops (shop-statuss)[12469]: shop-status.service: Unable to locate executable '/usr/local/bin/shop-statuss': No such file or directory
  Dec 29 02:06:20 devops (shop-statuss)[12469]: shop-status.service: Failed at step EXEC spawning /usr/local/bin/shop-statuss: No such file or directory
  Dec 29 02:06:20 devops systemd[1]: shop-status.service: Main process exited, code=exited, status=203/EXEC
  Dec 29 02:06:20 devops systemd[1]: shop-status.service: Failed with result 'exit-code'.

  ubuntu@devops:~/hillel-devops-practice$ ls /usr/local/bin/shop-statuss
  ls: cannot access '/usr/local/bin/shop-statuss': No such file or directory
  ubuntu@devops:~/hillel-devops-practice$ ls /usr/local/bin/shop-status
  /usr/local/bin/shop-status
  ```
- **Причина:** Не правильно відкорегований файл сервісу про що свідчить строка логу *Unable to locate executable '/usr/local/bin/shop-statuss': No such file or directory* ця строка коду також може свідчити про те що файли сервісу були перенесені або видалені, в данній ситуації просто опечатка тому що на прикінці є зайва s у шляху (перевірити шлях все одно варто, у мене такого шляху просто не має але є схожий без зайвої s)
- **Виправлення:** Повернути файл сервісу з репозіторію на Git, так як Git в даній ситуації єдине джерело правди

### Інцидент 3: втрата права запису в /srv/shop/www

- **Симптом (що бачить користувач сайту і `systemctl status`):** Користувач бачить ЗАСТАРІЛО (162 с тому) · user: shop · host: devops, systemctl показує status=1/FAILURE
- **Діагностика (реальний вивід `journalctl`, `namei -l`, `sudo -u shop test -w`):**
  ```text
  Dec 29 02:30:54 devops systemd[1]: shop-status.service: Main process exited, code=exited, status=1/FAILURE
  Dec 29 02:30:54 devops systemd[1]: shop-status.service: Failed with result 'exit-code'.
  Dec 29 02:30:57 devops systemd[1]: shop-status.service: Scheduled restart job, restart counter is at 38.
  Dec 29 02:30:57 devops systemd[1]: Started shop-status.service - shop status writer.
  Dec 29 02:30:57 devops shop-status[14622]: shop-status: старт (user=shop, pid=14622, root=/srv/shop/www, interval=30s)
  Dec 29 02:30:57 devops shop-status[14622]: shop-status: немає права запису в /srv/shop/www для користувача shop
  Dec 29 02:30:57 devops systemd[1]: shop-status.service: Main process exited, code=exited, status=1/FAILURE
  Dec 29 02:30:57 devops systemd[1]: shop-status.service: Failed with result 'exit-code'.
  Dec 29 02:30:59 devops systemd[1]: shop-status.service: Scheduled restart job, restart counter is at 39.
  Dec 29 02:30:59 devops systemd[1]: Started shop-status.service - shop status writer.
  Dec 29 02:30:59 devops shop-status[14629]: shop-status: старт (user=shop, pid=14629, root=/srv/shop/www, interval=30s)
  Dec 29 02:30:59 devops shop-status[14629]: shop-status: немає права запису в /srv/shop/www для користувача shop
  Dec 29 02:30:59 devops systemd[1]: shop-status.service: Main process exited, code=exited, status=1/FAILURE
  Dec 29 02:30:59 devops systemd[1]: shop-status.service: Failed with result 'exit-code'.
  ```
- **Причина:** Не має прав запису до файлу до шляху сервісу в /srv/shop/www для користувача shop
- **Виправлення та як не допустити знову:** Повернути правильні права доступу 2775 для директорії /srv/shop/www, щоб не допустити знову можна в файл shop-status.service додати строку ExecStartPre=+/bin/chmod 2755 /srv/shop/www що дозволить видавати права на директорію до старту сервісу або під час поломки.
