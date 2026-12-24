# Моя VM для Linux-ДЗ

| Що | Значення |
|---|---|
| Ім'я VM (hostname) | devops |
| Мій комп'ютер (ОС і процесор) | Windows 11 Pro та AMD Ryzen 5 5600 6-Core Processor |
| Гіпервізор і версія | Multipass 1.17.2 release |
| Драйвер / бекенд гіпервізора | вивід `multipass get local.driver` = hcs |
| Гостьова ОС | Ubuntu 26.04.1 LTS |
| Ядро (`uname -r`) | 7.0.0-48-generic |
| Архітектура (`uname -m`) | x86_64 |
| `systemd-detect-virt` | microsoft |
| vCPU / RAM / диск | 2 / 4 ГБ / 20 ГБ |
| Адреса VM | 10.97.0.254 |

## Як підключитися

```bash
ssh ubuntu@10.97.0.254
```

## Чому цей гіпервізор

Обрав основний варіант тому що з multipass ще не стикався стало цікаво як це працює, схоже на virsh

## Що побачив зсередини VM

`lsblk -d` показує sda - 20GB (основний диск) та sr0 - 54KB (rom диск потрібен для читання iso файлів)
`lspci | grep -i virtio` нічого не показує через архітектуру гіпервізора Host Compute System, яка працює через низкорывневому api на системі хоста

### Завдання з зірочкою
Знімок і відкат: multipass stop devops, multipass snapshot devops --name clean, multipass
start devops, зламайте щось безпечне (наприклад, видаліть ~/.bashrc ), знову multipass stop
devops, multipass restore devops.clean — переконайтесь, що файл повернувся; опишіть у docs/
vm.md.

### Рішення до завдання з зірочкою
1. Зупиняю VM

```
Name                    State             IPv4             Image               Zone
devops                  Stopped           --               Ubuntu 26.04 LTS    zone1
```

2. Вивід multipass snapshot devops --name clean

```
Snapshot taken: devops.clean
```

3. Запуск VM (multipass start devops), видаляю копію vm.md яку я скопіював у /home/ubuntu/vm.md

```
ubuntu@devops:~$ ls
devops2-cloud-init.yml  hillel-devops-practice  vm.md
ubuntu@devops:~$ rm vm.md
ubuntu@devops:~$ ls
devops2-cloud-init.yml  hillel-devops-practice
```

4. Зупинка VM та відновлення з снапшоту

```
PS C:\WINDOWS\system32> multipass list
Name                    State             IPv4             Image               Zone
devops                  Stopped           --               Ubuntu 26.04 LTS    zone1

PS C:\WINDOWS\system32> multipass restore devops.clean
Do you want to take a snapshot of devops before discarding its current state? (Yes/no): Yes
Snapshot taken: devops.snapshot2
Snapshot restored: devops.clean
```

5. Перевірка відновлення

```
ubuntu@devops:~$ ls
devops2-cloud-init.yml  hillel-devops-practice  vm.md
```

6. Відновлення відбулось як треба файл повернувся наповення ідентичне видаленому
