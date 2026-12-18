# Домашнє завдання № 1. Основи комп’ютерних мереж

Семенцов Нiкiта

Усі команди я виконав в Ubuntu, яку запустив на Mac через VirtualBox

## Завдання 1. Дослідження мережі

```bash
ip a
```

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:b9:c8:ef brd ff:ff:ff:ff:ff:ff
    altname enx080027b9c8ef
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic noprefixroute enp0s8
       valid_lft 86324sec preferred_lft 86324sec
    inet6 fd17:625c:f037:2:a00:27ff:feb9:c8ef/64 scope global dynamic noprefixroute
       valid_lft 86326sec preferred_lft 14326sec
    inet6 fe80::a00:27ff:feb9:c8ef/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

Команда показала два інтерфейси. Через `lo` система звертається до самої себе. Для завдання я взяв дані з `enp0s8`, через який віртуальна машина підключена до мережі

- Інтерфейс: `enp0s8`
- Тип підключення: Ethernet (віртуальний адаптер VirtualBox у режимі NAT)
- MAC-адреса: `08:00:27:b9:c8:ef` (2-й рівень OSI, канальний)
- IP-адреса: `10.0.2.15` (3-й рівень OSI, мережевий)
- Маска підмережі: `255.255.255.0` або `/24` (3-й рівень OSI, мережевий)
- Адреса мережі: `10.0.2.0`
- Шлюз (gateway): `10.0.2.2` (знайшов у другому завданні)
- Широкомовна адреса (broadcast): `10.0.2.255`
- Адреси хостів: від `10.0.2.1` до `10.0.2.254`

Кількість адрес для хостів я порахував за маскою. При `/24` із 32 бітів на хости залишається 8. Виходить 2⁸ = 256 адрес. Відняв адресу мережі та широкомовну адресу й отримав 254 адреси для хостів

## Завдання 2. Дослідження маршрутизації

```bash
ip r
```

```text
default via 10.0.2.2 dev enp0s8 proto dhcp src 10.0.2.15 metric 100
10.0.2.0/24 dev enp0s8 proto kernel scope link src 10.0.2.15 metric 100
```

У першому рядку після `default via` я знайшов свій шлюз `10.0.2.2`. Через нього пакети йдуть за межі підмережі. З другого рядка видно, що до інших хостів у мережі `10.0.2.0/24` Ubuntu звертається напряму через `enp0s8`

Моя віртуальна машина отримала IP-адресу автоматично через DHCP. Я зробив такий висновок, бо в першому завданні біля адреси була позначка `dynamic`, а тут у маршруті за замовчуванням є `proto dhcp`

## Завдання 3. Знаходження публічної IP-адреси

```bash
curl ifconfig.io
```

```text
2a02:a317:e084:d600:9c99:f250:92d2:2baa
```

Адреси різні. У першому завданні я записав локальну IPv4-адресу `10.0.2.15`, а сайт показав публічну IPv6-адресу. Я порівняв її також з обома IPv6-адресами в результаті `ip a`
Збігів немає

У мене в VirtualBox увімкнено NAT. Коли Ubuntu виходить в інтернет через IPv4, VirtualBox підставляє замість адреси віртуальної машини адресу мого Mac. Так само домашній роутер за допомогою NAT дозволяє телефону й ноутбуку з різними локальними адресами виходити в інтернет через одну публічну IPv4-адресу. У моєму випадку `curl` повернув IPv6, тому публічної IPv4-адреси в цьому результаті нема