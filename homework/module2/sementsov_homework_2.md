# Домашнє завдання № 2. Транспортний рівень та служби мережі

Семенцов Нікіта

Усі команди я виконав у терміналі Ubuntu на віртуальній машині VirtualBox

## Завдання 1. Аналіз відкритих портів

```bash
ss -tuln
```

```text
Netid  State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port
udp    UNCONN  0       0       127.0.0.1:323       0.0.0.0:*
udp    UNCONN  0       0       0.0.0.0:5353        0.0.0.0:*
udp    UNCONN  0       0       127.0.0.54:53       0.0.0.0:*
udp    UNCONN  0       0       127.0.0.53%lo:53    0.0.0.0:*
udp    UNCONN  0       0       [::1]:323           [::]:*
udp    UNCONN  0       0       [::]:5353           [::]:*
tcp    LISTEN  0       4096    127.0.0.1:631       0.0.0.0:*
tcp    LISTEN  0       4096    127.0.0.54:53       0.0.0.0:*
tcp    LISTEN  0       4096    127.0.0.53%lo:53    0.0.0.0:*
tcp    LISTEN  0       4096    [::1]:631           [::]:*
```

У стовпчику `Local Address:Port` я подивився на числа після останньої двокрапки. Знайшов чотири різні номери портів

- TCP, порт 631 (служба друку), стан `LISTEN`
- TCP, порт 53 (DNS), стан `LISTEN`
- UDP, порт 53 (DNS), стан `UNCONN`
- UDP, порт 5353 (mDNS), стан `UNCONN`
- UDP, порт 323 (керування службою chrony), стан `UNCONN`

Порт 53 є в списку і для TCP, і для UDP. У TCP стан `LISTEN` означає, що служба чекає на нові з’єднання. У UDP стан `UNCONN` означає, що сокет може приймати дані без прив’язки до конкретного відправника

## Завдання 2. Аналіз процесів, що слухають порти

```bash
ss -tulpn
```

```text
Netid  State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
udp    UNCONN  0       0       127.0.0.1:323       0.0.0.0:*
udp    UNCONN  0       0       0.0.0.0:5353        0.0.0.0:*
udp    UNCONN  0       0       127.0.0.54:53       0.0.0.0:*
udp    UNCONN  0       0       127.0.0.53%lo:53    0.0.0.0:*
udp    UNCONN  0       0       [::1]:323           [::]:*
udp    UNCONN  0       0       [::]:5353           [::]:*
tcp    LISTEN  0       4096    127.0.0.1:631       0.0.0.0:*
tcp    LISTEN  0       4096    127.0.0.54:53       0.0.0.0:*
tcp    LISTEN  0       4096    127.0.0.53%lo:53    0.0.0.0:*
tcp    LISTEN  0       4096    [::1]:631           [::]:*
```

Спочатку стовпчик `Process` був порожній, тому я повторив команду через `sudo`

```bash
sudo ss -tulpn
```

```text
Netid  State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
udp    UNCONN  0       0       127.0.0.1:323       0.0.0.0:*          users:(("chronyd",pid=1472,fd=4))
udp    UNCONN  0       0       0.0.0.0:5353        0.0.0.0:*          users:(("avahi-daemon",pid=1385,fd=12))
udp    UNCONN  0       0       127.0.0.54:53       0.0.0.0:*          users:(("systemd-resolve",pid=9255,fd=19))
udp    UNCONN  0       0       127.0.0.53%lo:53    0.0.0.0:*          users:(("systemd-resolve",pid=9255,fd=17))
udp    UNCONN  0       0       [::1]:323           [::]:*             users:(("chronyd",pid=1472,fd=5))
udp    UNCONN  0       0       [::]:5353           [::]:*             users:(("avahi-daemon",pid=1385,fd=13))
tcp    LISTEN  0       4096    127.0.0.1:631       0.0.0.0:*          users:(("cupsd",pid=1563,fd=7))
tcp    LISTEN  0       4096    127.0.0.54:53       0.0.0.0:*          users:(("systemd-resolve",pid=9255,fd=20))
tcp    LISTEN  0       4096    127.0.0.53%lo:53    0.0.0.0:*          users:(("systemd-resolve",pid=9255,fd=18))
tcp    LISTEN  0       4096    [::1]:631           [::]:*             users:(("cupsd",pid=1563,fd=6))
```

Тепер біля кожного порту видно назву процесу та його PID. Я вибрав три процеси

- `chronyd`, PID 1472, порт 323 (UDP)
- `avahi-daemon`, PID 1385, порт 5353 (UDP)
- `cupsd`, PID 1563, порт 631 (TCP)

Я помітив, що `cupsd` є у списку двічі. В обох рядках PID однаковий, бо це один процес. Він слухає порт 631 на двох локальних адресах, `127.0.0.1` для IPv4 і `::1` для IPv6

## Завдання 3. Перевірка TCP-з’єднання

```bash
nc -vz google.com 80
```

```text
Connection to google.com (142.251.98.138) 80 port [tcp/http] succeeded!
```

Я перевірив, чи можу підключитися до `google.com` через TCP на порт 80 (HTTP). У відповіді є `succeeded!`, отже з’єднання з адресою `142.251.98.138` на цьому порту встановлено

## Завдання 4. Порівняння TCP та UDP

Спочатку я перевірив порт 53 на сервері `8.8.8.8` через UDP

```bash
nc -u -vz 8.8.8.8 53
```

```text
Connection to 8.8.8.8 53 port [udp/domain] succeeded!
```

Потім прибрав параметр `-u` і перевірив той самий порт через TCP

```bash
nc -vz 8.8.8.8 53
```

```text
Connection to 8.8.8.8 53 port [tcp/domain] succeeded!
```

Обидві команди вивели `succeeded!`. У відповіді змінилася тільки назва протоколу в дужках

Для TCP цей результат означає, що сервер відповів і з’єднання встановилося. UDP працює без встановлення з’єднання, тому за повідомленням `nc` я не можу визначити, чи отримав сервер пакет і чи відповів на нього

## Завдання 5. DNS-резолвінг

```bash
nslookup github.com
```

```text
Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   github.com
Address: 140.82.121.4
```

Для перевірки я вибрав домен `github.com`. На момент запиту його IP-адреса була `140.82.121.4`

На мій запит відповів локальний DNS-сервер `127.0.0.53` на порту 53. Цю адресу я вже бачив у другому завданні, де порт 53 використовував процес `systemd-resolve` з PID 9255
