# Настройка Shadowsocks VPN на MikroTik RouterOS 7
## Прозрачное проксирование через контейнер с gost + shadowsocks-rust

---

## Содержание

1. [Требования](#требования)
2. [Архитектура решения](#архитектура-решения)
3. [Шаг 1 — Установка пакета Container](#шаг-1--установка-пакета-container)
4. [Шаг 2 — Включение контейнеров](#шаг-2--включение-контейнеров)
5. [Шаг 3 — Сетевой интерфейс для контейнера](#шаг-3--сетевой-интерфейс-для-контейнера)
6. [Шаг 4 — NAT для контейнера](#шаг-4--nat-для-контейнера)
7. [Шаг 5 — Подготовка конфигурационных файлов](#шаг-5--подготовка-конфигурационных-файлов)
8. [Шаг 6 — Скачивание бинарника gost](#шаг-6--скачивание-бинарника-gost)
9. [Шаг 7 — Создание и запуск контейнера](#шаг-7--создание-и-запуск-контейнера)
10. [Шаг 8 — DNS подмена доменов](#шаг-8--dns-подмена-доменов)
11. [Шаг 9 — Firewall правила](#шаг-9--firewall-правила)
12. [Шаг 10 — Добавление IP адресов сервисов](#шаг-10--добавление-ip-адресов-сервисов)
13. [Шаг 11 — Блокировка QUIC](#шаг-11--блокировка-quic)
14. [Шаг 12 — Автообновление DNS](#шаг-12--автообновление-dns)
15. [Проверка работы](#проверка-работы)
16. [Диагностика](#диагностика)

---

## Требования

| Параметр | Требование |
|---|---|
| RouterOS | 7.4 и выше |
| Архитектура | ARM, ARM64 или x86 (не MIPS) |
| RAM | минимум 256 MB свободно |
| Хранилище | минимум 200 MB свободно |
| Пакет | `container` установлен |

> **Проверить архитектуру роутера:**
> ```
> /system/resource/print
> # смотреть поле "architecture-name"
> ```

> **Проверить модель:** Инструкция проверена на **MikroTik L009UiGS** (ARM, RouterOS 7.20.8)

---

## Архитектура решения

```
Устройства в локальной сети
          │
          │  DNS запрос (instagram.com → 172.21.0.2)
          ▼
┌─────────────────────┐
│   MikroTik Router   │
│                     │
│  DNS static records │  ◄── возвращает IP контейнера
│  Firewall dstnat    │  ◄── перехватывает TCP:443
│  Address-list       │  ◄── зашитые IP сервисов
└──────────┬──────────┘
           │  TCP:443 → 172.21.0.2:12345
           ▼
┌─────────────────────────────────────┐
│         Docker Container            │
│                                     │
│  gost (SNI proxy, port 12345)       │  ◄── читает hostname из TLS SNI
│         │                           │
│         ▼                           │
│  sslocal (SOCKS5, port 1080)        │  ◄── shadowsocks-rust клиент
└──────────┬──────────────────────────┘
           │  зашифрованный трафик
           ▼
  Shadowsocks сервер
  (ваш VPN провайдер)
           │
           ▼
       Интернет
```

---

## Шаг 1 — Установка пакета Container

Скачайте **Extra packages** с [mikrotik.com/download](https://mikrotik.com/download) для вашей версии RouterOS и архитектуры.

Загрузите файл `container-7.x.x-arm.npk` на роутер через **Winbox → Files** (drag & drop).

Перезагрузите роутер:

```
/system reboot
```

Проверьте что пакет установлен:

```
/system package print
```

В выводе должна быть строка `container`.

---

## Шаг 2 — Включение контейнеров

### 2.1 Настройка директорий

```
/container/config set layer-dir=containers tmpdir=tmp
```

> Если есть внешний диск: `layer-dir=disk1/containers tmpdir=disk1/tmp`

### 2.2 Разрешение контейнеров в device-mode

```
/system/device-mode/update container=yes
```

> ⚠️ **Роутер попросит физически нажать кнопку Reset** в течение 5 минут для подтверждения. Нажмите кратко — не держите.

Проверьте результат:

```
/system/device-mode/print
# должно показать container: yes
```

### 2.3 Отключение проверки CRL сертификатов

Это необходимо для скачивания образов из Docker Hub:

```
/certificate/settings/set crl-use=no
```

Также импортируйте корневые сертификаты:

```
/tool/fetch url="https://curl.se/ca/cacert.pem" dst-path=cacert.pem
/certificate/import file-name=cacert.pem passphrase=""
```

Переключите реестр на Docker Hub:

```
/container/config set registry-url=https://registry-1.docker.io
```

Проверьте конфиг:

```
/container/config print
```

---

## Шаг 3 — Сетевой интерфейс для контейнера

```
/interface/veth/add name=veth-ss address=172.21.0.2/24 gateway=172.21.0.1

/interface/bridge/add name=bridge-ss

/interface/bridge/port add bridge=bridge-ss interface=veth-ss

/ip/address/add address=172.21.0.1/24 interface=bridge-ss
```

Проверьте:

```
/interface/veth/print
/ip/address/print
```

Ожидаемый вывод:
```
0  name="veth-ss" address=172.21.0.2/24 gateway=172.21.0.1
```

---

## Шаг 4 — NAT для контейнера

```
/ip/firewall/nat/add \
  chain=srcnat \
  src-address=172.21.0.0/24 \
  action=masquerade \
  comment="NAT for Shadowsocks container"
```

---

## Шаг 5 — Подготовка конфигурационных файлов

### 5.1 Создать папки

```
/file/add name="vpn-config" type=directory
/file/add name="vpn-bins" type=directory
```

### 5.2 Создать config.json

Замените значения на данные вашего VPN провайдера:

```
/file/add name="vpn-config/config.json" contents="{\"server\":\"ВАШ_СЕРВЕР\",\"server_port\":443,\"password\":\"ВАШ_ПАРОЛЬ\",\"method\":\"chacha20-ietf-poly1305\",\"local_address\":\"0.0.0.0\",\"local_port\":1080,\"mode\":\"tcp_and_udp\"}"
```

> **Поддерживаемые методы шифрования:** `chacha20-ietf-poly1305`, `aes-256-gcm`, `aes-128-gcm`

Проверьте что файл создался:

```
/file/print where name~"vpn-config"
```

---

## Шаг 6 — Скачивание бинарника gost

gost — это инструмент для SNI проксирования. Нам нужна версия для ARM.

### Вариант А — скачать на компьютере и загрузить через SCP

Скачайте с GitHub: `https://github.com/ginuerzh/gost/releases/download/v2.11.5/gost-linux-armv7-2.11.5.gz`

Распакуйте на компьютере, переименуйте файл в `gost` и загрузите через SCP:

```bash
scp gost admin@192.168.88.1/vpn-bins/gost
```

### Вариант Б — скачать внутри временного контейнера

Сначала создайте mount:

```
/container/mounts/add name=ss-bins src=vpn-bins dst=/usr/local/bin/extra
```

Создайте временный контейнер:

```
/container/add \
  remote-image=library/alpine:3.19 \
  interface=veth-ss \
  root-dir=vpn-temp \
  mounts=ss-bins \
  dns=8.8.8.8 \
  name=temp-downloader \
  cmd="sleep 3600"
```

Запустите и зайдите внутрь:

```
/container/start [find name=temp-downloader]
/container/shell [find name=temp-downloader]
```

Внутри контейнера:

```bash
apk add wget
wget -O /usr/local/bin/extra/gost \
  https://github.com/ginuerzh/gost/releases/download/v2.11.5/gost-linux-armv7-2.11.5.gz
exit
```

После скачивания удалите временный контейнер:

```
/container/stop [find name=temp-downloader]
/container/remove [find name=temp-downloader]
```

Проверьте что файл на месте:

```
/file/print where name~"vpn-bins"
```

---

## Шаг 7 — Создание и запуск контейнера

### 7.1 Создать mount для конфига

```
/container/mounts/add name=ss-config src=vpn-config dst=/etc/ss
```

Убедитесь что оба mount созданы:

```
/container/mounts/print
```

Ожидаемый вывод:
```
0  ss-config  vpn-config  /etc/ss              no
1  ss-bins    vpn-bins    /usr/local/bin/extra  no
```

### 7.2 Создать контейнер

```
/container/add \
  remote-image=library/alpine:3.19 \
  interface=veth-ss \
  root-dir=ss-client \
  mounts=ss-config,ss-bins \
  dns=8.8.8.8 \
  logging=yes \
  start-on-boot=yes \
  name=shadowsocks-client \
  cmd="sh -c 'apk add shadowsocks-rust && cp /usr/local/bin/extra/gost /tmp/gost && chmod +x /tmp/gost && sslocal -c /etc/ss/config.json & sleep 3 && /tmp/gost -L=sni://172.21.0.2:12345 -F=socks5://127.0.0.1:1080'"
```

Дождитесь скачивания образа:

```
/container/print
# ждите статус "S" (stopped — образ готов)
```

### 7.3 Запустить контейнер

```
/container/start 0
```

Подождите 30 секунд и проверьте логи:

```
/log/print where topics~"container"
```

Ожидаемый вывод:
```
shadowsocks-client: INFO  shadowsocks socks TCP listening on 0.0.0.0:1080
shadowsocks-client: INFO  shadowsocks socks5 UDP listening on 0.0.0.0:1080
shadowsocks-client: red://172.21.0.2:12345 on 172.21.0.2:12345
```

### 7.4 Проверить соединение с VPN сервером

```
/container/shell 0
```

Внутри контейнера:

```bash
apk add curl
curl --socks5 127.0.0.1:1080 https://ifconfig.me
# должен вернуть IP вашего VPN сервера
exit
```

---

## Шаг 8 — DNS подмена доменов

Роутер будет возвращать IP контейнера `172.21.0.2` на DNS запросы нужных доменов. Gost по SNI определит реальный хост и передаст трафик через Shadowsocks.

> ⚠️ **Важно:** На Android устройствах отключите **Private DNS** (Настройки → Сеть → Дополнительно → Private DNS → Выключено), иначе телефон будет использовать свой DNS минуя роутер.

```
/ip/dns/static/add name="claude.ai" address=172.21.0.2 ttl=1m
/ip/dns/static/add name="www.claude.ai" address=172.21.0.2 ttl=1m

/ip/dns/static/add name="*.instagram.com" address=172.21.0.2 ttl=1m
/ip/dns/static/add name="*.cdninstagram.com" address=172.21.0.2 ttl=1m

/ip/dns/static/add name="*.facebook.com" address=172.21.0.2 ttl=1m
/ip/dns/static/add name="*.fbcdn.net" address=172.21.0.2 ttl=1m

/ip/dns/static/add name="*.youtube.com" address=172.21.0.2 ttl=1m
/ip/dns/static/add name="youtu.be" address=172.21.0.2 ttl=1m
```

Добавьте другие нужные домены по аналогии.

---

## Шаг 9 — Firewall правила

### 9.1 Правило для перехвата HTTPS трафика через DNS подмену

```
/ip/firewall/nat/add \
  chain=dstnat \
  dst-address=172.21.0.2 \
  protocol=tcp \
  dst-port=443 \
  action=dst-nat \
  to-addresses=172.21.0.2 \
  to-ports=12345 \
  comment="Redirect DNS-spoofed domains to gost SNI"
```

### 9.2 Правило для перехвата трафика к зашитым IP

```
/ip/firewall/nat/add \
  chain=dstnat \
  dst-address-list=vpn-domains \
  protocol=tcp \
  dst-port=443 \
  action=dst-nat \
  to-addresses=172.21.0.2 \
  to-ports=12345 \
  comment="Redirect hardcoded IPs to gost SNI"
```

---

## Шаг 10 — Добавление IP адресов сервисов

Многие приложения используют зашитые IP адреса минуя DNS. Их нужно добавить в `address-list` вручную.

### Claude.ai

```
/ip/firewall/address-list/add list=vpn-domains address=160.79.104.10 comment="claude.ai"
/ip/firewall/address-list/add list=vpn-domains address=34.36.57.103 comment="claude.ai"
/ip/firewall/address-list/add list=vpn-domains address=104.16.174.226 comment="claude.ai"
/ip/firewall/address-list/add list=vpn-domains address=104.16.175.22 comment="claude.ai"
```

### Instagram / Facebook

```
/ip/firewall/address-list/add list=vpn-domains address=57.144.222.0/24 comment="facebook-hardcoded"
/ip/firewall/address-list/add list=vpn-domains address=57.144.244.0/24 comment="facebook-hardcoded"
/ip/firewall/address-list/add list=vpn-domains address=31.13.72.0/24 comment="facebook-hardcoded"
/ip/firewall/address-list/add list=vpn-domains address=31.13.84.0/24 comment="facebook-hardcoded"
```

### YouTube CDN (статика)

```
/ip/firewall/address-list/add list=vpn-domains address=74.125.205.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=142.251.1.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=64.233.161.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=64.233.163.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=64.233.164.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=108.177.14.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=142.250.150.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.221.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=142.250.186.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=142.250.74.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=142.250.181.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=172.217.16.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=142.250.184.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=142.250.185.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=216.58.206.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=216.58.212.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=74.125.160.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=74.125.162.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.1.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=74.125.104.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=74.125.99.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=74.125.153.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=74.125.108.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.10.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=172.217.133.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.220.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.6.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=74.125.163.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=74.125.8.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=74.125.13.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=74.125.11.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.19.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.18.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=64.233.184.198 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=74.125.71.198 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.217.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=172.217.132.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=209.85.226.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=74.125.3.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=209.85.165.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.24.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.140.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=172.217.131.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.7.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.53.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.141.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.57.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=74.125.155.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.191.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.56.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.143.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.50.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.219.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=216.239.38.223 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=216.239.34.223 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=216.239.36.223 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=216.239.32.223 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.165.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.15.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.160.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=172.253.130.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=216.58.211.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=216.58.207.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=173.194.16.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=172.217.21.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=172.217.19.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=142.251.142.0/24 comment="yt-cdn"
/ip/firewall/address-list/add list=vpn-domains address=142.251.38.0/24 comment="yt-cdn"
```

### YouTube Video CDN

```
/ip/firewall/address-list/add list=vpn-domains address=173.194.181.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=173.194.176.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=74.125.154.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=89.113.122.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=188.234.138.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=188.234.140.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=173.194.179.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=173.194.188.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=74.125.173.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=74.125.110.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=173.194.177.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=173.194.180.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=173.194.151.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=173.194.178.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=173.194.182.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=173.194.163.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=173.194.2.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=173.194.187.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=64.233.162.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=74.125.131.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=74.125.111.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=74.125.100.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=173.194.73.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=108.177.15.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=74.125.172.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=74.125.156.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=173.194.164.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=173.194.189.0/24 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=216.58.192.0/19 comment="yt-video"
/ip/firewall/address-list/add list=vpn-domains address=64.233.160.0/19 comment="yt-video"
```

### Telegram

```
/ip/firewall/address-list/add list=vpn-domains address=149.154.164.0/22 comment="telegram"
/ip/firewall/address-list/add list=vpn-domains address=149.154.160.0/20 comment="telegram"
/ip/firewall/address-list/add list=vpn-domains address=91.108.8.0/22 comment="telegram"
/ip/firewall/address-list/add list=vpn-domains address=91.108.56.0/22 comment="telegram"
/ip/firewall/address-list/add list=vpn-domains address=91.108.4.0/22 comment="telegram"
/ip/firewall/address-list/add list=vpn-domains address=95.161.64.0/20 comment="telegram"
/ip/firewall/address-list/add list=vpn-domains address=149.154.167.0/24 comment="telegram"
/ip/firewall/address-list/add list=vpn-domains address=91.108.16.0/22 comment="telegram"
/ip/firewall/address-list/add list=vpn-domains address=91.108.12.0/22 comment="telegram"
/ip/firewall/address-list/add list=vpn-domains address=91.105.192.0/23 comment="telegram"
/ip/firewall/address-list/add list=vpn-domains address=91.108.20.0/22 comment="telegram"
/ip/firewall/address-list/add list=vpn-domains address=185.76.151.0/24 comment="telegram"
```

### Docker Hub

```
/ip/firewall/address-list/add list=vpn-domains address=52.44.227.212 comment="docker-hub"
/ip/firewall/address-list/add list=vpn-domains address=54.156.140.159 comment="docker-hub"
/ip/firewall/address-list/add list=vpn-domains address=44.221.37.199 comment="docker-hub"
```

### Medium

```
/ip/firewall/address-list/add list=vpn-domains address=162.159.152.4 comment="medium"
/ip/firewall/address-list/add list=vpn-domains address=162.159.153.4 comment="medium"
```

---

## Шаг 11 — Блокировка QUIC

Некоторые приложения используют HTTP/3 (QUIC) по UDP порту 443, который SNI прокси не перехватывает. Блокируем QUIC чтобы приложения откатились на TCP:

```
/ip/firewall/filter/add \
  chain=forward \
  protocol=udp \
  dst-port=443 \
  action=drop \
  comment="Block QUIC to force TCP for proxy"
```

---

## Шаг 12 — Автообновление DNS

DNS записи с реальными IP периодически обновляются. Создадим планировщик для их обновления:

```
/system/script/add name=update-vpn-dns source={
/ip/firewall/address-list/remove [find list=vpn-domains dynamic]
/ip/firewall/address-list/add list=vpn-domains address=[/resolve claude.ai] comment="claude.ai"
/ip/firewall/address-list/add list=vpn-domains address=[/resolve www.instagram.com] comment="instagram.com"
/ip/firewall/address-list/add list=vpn-domains address=[/resolve instagram.com] comment="instagram.com"
/ip/firewall/address-list/add list=vpn-domains address=[/resolve www.facebook.com] comment="facebook.com"
/ip/firewall/address-list/add list=vpn-domains address=[/resolve facebook.com] comment="facebook.com"
/ip/firewall/address-list/add list=vpn-domains address=[/resolve m.facebook.com] comment="facebook.com"
/ip/firewall/address-list/add list=vpn-domains address=[/resolve www.youtube.com] comment="youtube.com"
/ip/firewall/address-list/add list=vpn-domains address=[/resolve youtube.com] comment="youtube.com"
}
```

```
/system/scheduler/add \
  name=vpn-dns-update \
  interval=30m \
  on-event=update-vpn-dns \
  start-time=startup \
  comment="Update VPN DNS records"
```

---

## Проверка работы

### Проверить статус контейнера

```
/container/print
# должен показать статус R (running)
```

### Проверить логи

```
/log/print where topics~"container"
```

Нормальный вывод:
```
shadowsocks-client: INFO  shadowsocks socks TCP listening on 0.0.0.0:1080
shadowsocks-client: red://172.21.0.2:12345 on 172.21.0.2:12345
shadowsocks-client: [sni] 192.168.88.X:XXXXX -> claude.ai:443
```

### Проверить прохождение трафика

```
/container/shell 0
curl --socks5 127.0.0.1:1080 https://ifconfig.me
# должен вернуть IP VPN сервера, а не ваш домашний IP
```

### Проверить DNS подмену

```
/resolve claude.ai
# должен вернуть 172.21.0.2
```

---

## Диагностика

### Контейнер не запускается

```
/log/print where topics~"container"
# смотреть текст ошибки
```

### Сайт не открывается

1. Проверьте DNS — телефон должен использовать DNS роутера (отключите Private DNS на Android)
2. Проверьте соединения с прямыми IP:
```
/ip/firewall/connection/print where src-address=192.168.88.ХХХ dst-port=443 dst-address!=172.21.0.2
```
Если есть соединения с `s` флагом без `d` — найденные IP нужно добавить в `address-list`

3. Проверьте логи контейнера при открытии сайта:
```
/log/print follow where topics~"container"
```

### Добавить новый сайт

1. Добавить DNS запись:
```
/ip/dns/static/add name="*.новый-сайт.com" address=172.21.0.2 ttl=1m
```

2. Сбросить DNS кэш и проверить IP:
```
/ip/dns/cache/flush
/resolve новый-сайт.com
```

3. Если сайт использует зашитые IP — найти их через connections и добавить в address-list:
```
/ip/firewall/address-list/add list=vpn-domains address=X.X.X.X comment="новый-сайт"
```

---

## Итоговая структура файлов на роутере

```
/
├── vpn-config/
│   └── config.json          # конфиг Shadowsocks
├── vpn-bins/
│   └── gost                 # бинарник gost для ARM
├── ss-client/               # root-dir контейнера
├── ss-client_work/          # рабочая папка контейнера
├── containers/              # слои Docker образов
└── tmp/                     # временные файлы
```

---

*Протестировано на MikroTik L009UiGS, RouterOS 7.20.8, архитектура ARM*
