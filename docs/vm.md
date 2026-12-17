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
