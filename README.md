# Настройка каскада VPS и панелей LucX-UI (RU → Зарубежные серверы)

Пошаговое руководство по развёртыванию каскадной архитектуры на **Ubuntu 26.04** и [**LucX-UI**](https://github.com/AlexeyLCP/lucx-ui) (`v3.12.0+`): от первичной настройки VPS и автоматического обслуживания до конфигурации выходных и входных панелей, единого Cover (Masking 443), маршрутизации RU-трафика через [`ru-clean-geodata`](https://github.com/Aitamij/ru-clean-geodata), балансировщика `BurstObservatory` и защиты от сканеров (**Scanner Guard**).

> Все личные домены, IP-адреса, имена пользователей и нестандартные порты заменены на плейсхолдеры (`<RU_DOMAIN>`, `<FOREIGN_DOMAIN>`, `<IP_RU>`, `<IP_FOREIGN>`, `<SSH_PORT>`, `<PANEL_PORT>` и т.д.) — подставьте свои значения.

## Содержание

- **Часть 1 — Подготовка VPS**
  - [0. Серверы, домены и DNS](#0-серверы-домены-и-dns)
  - [1. Подключение и обновление ОС (Ubuntu 26.04)](#1-подключение-и-обновление-ос-ubuntu-2604)
  - [2. SSH-ключ, отдельный пользователь и защита SSH](#2-ssh-ключ-отдельный-пользователь-и-защита-ssh)
  - [3. Тюнинг сети (`sysctl`) и ограничение логов](#3-тюнинг-сети-sysctl-и-ограничение-логов)
  - [4. Установка LucX-UI, Fail2ban и Firewall (UFW)](#4-установка-lucx-ui-fail2ban-и-firewall-ufw)
  - [5. Сайт-заглушка для Cover](#5-сайт-заглушка-для-cover)
  - [6. Автоматическое обслуживание VPS](#6-автоматическое-обслуживание-vps)
- **Часть 2 — Настройка панелей каскада**
  - [7. Архитектура каскада](#7-архитектура-каскада)
  - [8. Настройка выходного зарубежного VPS](#8-настройка-выходного-зарубежного-vps)
  - [9. Настройка входного RU VPS (исходящие, входящие, клиенты, Masking)](#9-настройка-входного-ru-vps)
  - [10. Geodata (`ru-clean-geodata`), маршрутизация и балансировщик](#10-geodata-ru-clean-geodata-маршрутизация-и-балансировщик)
  - [11. Защита от сканеров (Scanner Guard)](#11-защита-от-сканеров-scanner-guard)
  - [12. Подписки и выдача клиентам](#12-подписки-и-выдача-клиентам)
  - [13. Проверка каскада](#13-проверка-каскада)

---

# Часть 1. Подготовка VPS

## 0. Серверы, домены и DNS

В схеме используется один или несколько входных серверов в РФ (`<RU_DOMAIN>`, IP `<IP_RU>`) и один или несколько выходных зарубежных серверов (`<FOREIGN_DOMAIN>` / `<FOREIGN_1_DOMAIN>` … `<FOREIGN_N_DOMAIN>`, IP `<IP_FOREIGN>` / `<IP_FOREIGN_N>`).

Если своего домена нет, можно зарегистрировать бесплатный поддомен на [freedns.afraid.org](https://freedns.afraid.org/domain/registry/) (тип `A`, в `Destination` — IPv4 сервера).

Создайте DNS-записи (**DNS only**, без CDN/проксирования; `AAAA` добавляйте только если IPv6 реально настроен):

| Тип | Имя | Значение | Назначение |
| --- | --- | --- | --- |
| `A` | `<RU_DOMAIN>` | `<IP_RU>` | Входной RU-сервер: панель, Cover, NaiveProxy, Hysteria2, VLESS XHTTP |
| `A` | `<FOREIGN_DOMAIN>` *(и др. выходы)* | `<IP_FOREIGN>` | Выходной зарубежный сервер |
| `A` | `<X_RU_DOMAIN>` / `<X_FOREIGN_DOMAIN>` *(опционально)* | `<IP_RU>` / `<IP_FOREIGN>` | Только если выносите VLESS XHTTP на отдельный домен/Cover (например, через CDN) |
| `A` | `<DNS_NS_DOMAIN>` *(если нужен MasterDnsVPN)* | `<IP_RU>` | Имя DNS-сервера для делегирования (например, `d.example.com`) |
| `NS` | `<DNS_TUNNEL_DOMAIN>` *(если нужен MasterDnsVPN)* | `<DNS_NS_DOMAIN>.` | Делегирование короткого поддомена туннеля (например, `n.example.com`) на RU-сервер |

> [!TIP]
> **Один Cover на всё:** в LucX-UI `VLESS XHTTP` (по секретному пути `<XHTTP_PATH>`) и все `NaiveProxy` могут работать за **одним** Cover-доменом. Второй домен требуется только при разделении (например, если XHTTP идёт через Cloudflare).

Проверка DNS:

```bash
dig +short A <RU_DOMAIN> <FOREIGN_DOMAIN>

# Если настраивали MasterDnsVPN:
dig +short A <DNS_NS_DOMAIN>
dig +short NS <ROOT_DOMAIN>
dig @<AUTHORITATIVE_NS> <DNS_TUNNEL_DOMAIN> NS +norecurse
```

### Проверка IP и подсети перед настройкой

Перед тем как тратить время на установку на новый VPS, проверьте выданный IP-адрес:

- **«Соседи» по подсети `/24` ([bgp.he.net](https://bgp.he.net)):**
  1. Откройте https://bgp.he.net и вставьте IPv4 вашего VPS в поиск.
  2. Замените последний октет на `0` (`*.*.*.0`) и откройте диапазон `*.*.*.0/24` → вкладка **`Cert`**.
  3. Если в той же `/24`-подсети висит множество однотипных VPN-доменов, есть повышенный риск блокировки всего диапазона — лучше сразу запросить у хостера другой IP.
- **Чистота выходного IP ([scamalytics.com](https://scamalytics.com)):** актуально для **зарубежных** выходных VPS — помогает заранее понять, будут ли платёжные, банковские и AI-сервисы выдавать капчи или блокировать этот IP.

---

## 1. Подключение и обновление ОС (Ubuntu 26.04)

```bash
ssh root@<VPS_IP>
```

### Вариант A: Ubuntu 26.04 уже установлена

```bash
apt update && apt full-upgrade -y
apt autoremove --purge -y
reboot
```

### Вариант B: обновление с Ubuntu 24.04 до 26.04

```bash
apt update && apt full-upgrade -y
apt autoremove --purge -y
do-release-upgrade
```

> [!IMPORTANT]
> После `do-release-upgrade` **не перезагружайтесь сразу**, если у хостера сеть настроена через `/etc/network/interfaces` со строкой `dns-nameservers` — перенесите DNS в `systemd-resolved`, иначе после перезагрузки пропадёт разрешение имён:

```bash
grep -n 'dns-nameservers' /etc/network/interfaces || true
nano /etc/network/interfaces   # сохраните адреса DNS и удалите строку dns-nameservers

mkdir -p /etc/systemd/resolved.conf.d
cat > /etc/systemd/resolved.conf.d/dns.conf <<'EOF'
[Resolve]
DNS=<ISP_DNS_1> <ISP_DNS_2> 77.88.8.8
EOF

systemctl restart systemd-resolved
getent ahostsv4 github.com
reboot
```

### Базовые пакеты, имя хоста, время и оптимизация малого диска (после ребута)

```bash
apt update
apt install -y curl ca-certificates unzip openssl ufw dnsutils socat sqlite3

# Задаём осмысленный hostname (домен текущего VPS), чтобы не путать серверы в SSH и логах
hostnamectl set-hostname <VPS_DOMAIN>
grep -q '127.0.1.1' /etc/hosts && sed -i 's/^127\.0\.1\.1.*/127.0.1.1 <VPS_DOMAIN>/' /etc/hosts || echo '127.0.1.1 <VPS_DOMAIN>' >> /etc/hosts

# Точное время критично для Xray, TLS, WireGuard/AWG и 2FA
timedatectl set-ntp true
timedatectl set-timezone Europe/Moscow   # укажите свой часовой пояс для ночного окна обновлений
timedatectl status
```

> [!TIP]
> **Для VPS с диском 10–15 ГБ:** можно безопасно убрать ~700 МБ ненужных на виртуальном KVM-сервере прошивок GPU/Wi-Fi (`linux-firmware`), `snapd` (если не используется) и `kdump-tools`, и запретить их возврат через `Recommends`:
>
> ```bash
> apt install -y --no-install-recommends linux-firmware-minimal
> apt purge -y linux-firmware firmware-sof-signed snapd kdump-tools 2>/dev/null || true
> apt purge -y $(dpkg -l 'linux-firmware-*' 2>/dev/null | awk '/^ii/ && $2!="linux-firmware-minimal" && $2!="linux-firmware-misc"{print $2}') 2>/dev/null || true
> apt autoremove --purge -y && apt clean
>
> cat > /etc/apt/preferences.d/99-no-extra-firmware <<'EOF'
> Package: linux-firmware linux-firmware-amd-* linux-firmware-broadcom-* linux-firmware-intel-* linux-firmware-marvell-* linux-firmware-mediatek* linux-firmware-mellanox-* linux-firmware-netronome* linux-firmware-nvidia-* linux-firmware-qlogic* linux-firmware-qualcomm-* linux-firmware-realtek* firmware-sof-signed
> Pin: release *
> Pin-Priority: -1
> EOF
> ```

---

## 2. SSH-ключ, отдельный пользователь и защита SSH

### 2.1. Создание SSH-ключа на Windows (локальный ПК)

```powershell
cd $HOME\.ssh
ssh-keygen -t ed25519 -f <SSH_KEY> -C "vps-key"
Get-Content $HOME\.ssh\<SSH_KEY>.pub
```

### 2.2. Создание пользователя `<SSH_USER>` с правами `sudo` на VPS (от `root`)

```bash
useradd -m -G sudo -s /bin/bash <SSH_USER>
passwd <SSH_USER>

# Проверка прав sudo (должно вывести (ALL : ALL) ALL)
su - <SSH_USER> -c "sudo -l"

install -d -m 700 -o <SSH_USER> -g <SSH_USER> /home/<SSH_USER>/.ssh
cat > /home/<SSH_USER>/.ssh/authorized_keys <<'EOF'
ssh-ed25519 AAAA...СОДЕРЖИМОЕ_<SSH_KEY>.pub... vps-key
EOF
chown <SSH_USER>:<SSH_USER> /home/<SSH_USER>/.ssh/authorized_keys
chmod 600 /home/<SSH_USER>/.ssh/authorized_keys
```

> [!IMPORTANT]
> Перед отключением пароля проверьте вход по ключу во втором окне терминала:
> ```powershell
> ssh <SSH_USER>@<VPS_IP> -i C:\Users\<USER>\.ssh\<SSH_KEY>
> ```

### 2.3. Смена порта SSH, отключение `root` и входа по паролю

На Ubuntu 24.04/26.04 используйте приоритетный drop-in `00-hardening.conf` (перекрывает `50-cloud-init.conf`) и переключите `ssh.socket` на `ssh.service`, чтобы гарантированно применился `<SSH_PORT>`:

```bash
cat > /etc/ssh/sshd_config.d/00-hardening.conf <<'EOF'
Port <SSH_PORT>
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no
PubkeyAuthentication yes
EOF

sshd -t
systemctl disable --now ssh.socket 2>/dev/null || true
systemctl enable --now ssh.service
systemctl restart ssh.service
ss -tlnp | grep sshd
```

> [!WARNING]
> **Не закрывайте текущую сессию**, пока не проверите вход на `<SSH_PORT>` в новом окне (если у хостера включён внешний firewall в панели управления, заранее откройте `<SSH_PORT>/tcp`):
> ```powershell
> ssh <SSH_USER>@<VPS_IP> -p <SSH_PORT> -i C:\Users\<USER>\.ssh\<SSH_KEY>
> sudo -i
> ```

---

## 3. Тюнинг сети (`sysctl`) и ограничение логов

### 3.1. BBR + `fq`

```bash
modprobe tcp_bbr 2>/dev/null || true
cat > /etc/sysctl.d/99-bbr.conf <<'EOF'
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
EOF
sysctl --system >/dev/null
sysctl net.ipv4.tcp_congestion_control net.core.default_qdisc
```

### 3.2. Опционально: параметры TCP под профиль Windows

```bash
cat > /etc/sysctl.d/99-tcp-windows.conf <<'EOF'
net.ipv4.ip_default_ttl = 128
net.ipv4.tcp_timestamps = 0
net.ipv4.tcp_sack = 1
net.ipv4.tcp_window_scaling = 1
EOF
sysctl --system >/dev/null
sysctl net.ipv4.ip_default_ttl
```

> [!NOTE]
> `tcp_timestamps = 0` отключает PAWS и точный расчёт RTT. Если заметите просадки на BBR, эту строку можно убрать.

### 3.3. Лимит `journald` и отключение тройного дублирования логов `x-ui` в `rsyslog`

> [!NOTE]
> Используется drop-in `/etc/systemd/journald.conf.d/99-size.conf` (он не затирается при обновлении `systemd`). Для 10 ГБ диска оптимально `150M`, для дисков 20+ ГБ можно указать `512M`.

```bash
mkdir -p /etc/systemd/journald.conf.d
cat > /etc/systemd/journald.conf.d/99-size.conf <<'EOF'
[Journal]
SystemMaxUse=150M
RuntimeMaxUse=30M
MaxRetentionSec=14day
EOF
systemctl restart systemd-journald

# Не дублировать логи x-ui в /var/log/syslog и /var/log/kern.log (они остаются в journalctl -u x-ui)
if [[ -d /etc/rsyslog.d ]]; then
cat > /etc/rsyslog.d/10-drop-xui.conf <<'EOF'
if ($programname contains "x-ui" or $syslogtag contains "x-ui") then stop
EOF
rsyslogd -N1 && systemctl restart rsyslog
fi
```

---

## 4. Установка LucX-UI, Fail2ban и Firewall (UFW)

Устанавливайте сначала на **выходные зарубежные VPS**, затем на **входные RU VPS**.

### 4.1. Установка панели LucX-UI

```bash
bash <(curl -fL https://raw.githubusercontent.com/AlexeyLCP/lucx-ui/main/install.sh)
```

Рекомендуемые ответы установщику:
1. Отдельные сильные логин/пароль для каждого сервера.
2. База данных: `SQLite`.
3. Порт панели: случайный нестандартный `<PANEL_PORT>`.
4. Секретный путь (`webBasePath`): длинный случайный путь — сохраните.
5. SSL: **Let's Encrypt for Domain** (не IP-сертификат).
6. Домен: `<RU_DOMAIN>` на RU-сервере, `<FOREIGN_DOMAIN>` на зарубежном сервере.
7. Порт ACME: loopback `29380` (стандартный для LucX; внешний `TCP/80` пересылается автоматически на время проверки).
8. Reload command: стандартный.

<details>
<summary>Пошаговые вопросы установщика install.sh и рекомендуемые ответы</summary>

1. **Выбор базы данных (`Database Selection`):** `1) SQLite` → `Enter` *(PostgreSQL нужен только при 500+ клиентах / множестве нод)*.
2. **Порт панели (`Would you like to customize the Panel Port settings? [y/N]`):** введите `y` и задайте нестандартный `<PANEL_PORT>` *(или нажмите `Enter` для случайного порта)*.
3. **Настройка SSL (`Choose SSL certificate setup method`):** введите **`1`** (`Let's Encrypt for Domain`) → `Enter`.
4. **Домен (`Please enter your domain name`):** введите `<RU_DOMAIN>` (на RU VPS) или `<FOREIGN_DOMAIN>` (на зарубежном VPS) → `Enter`.
5. **Локальный порт ACME (`Loopback port for acme.sh (default 29380, not 80)`):** `Enter` (оставить `29380`).
6. **Изменить `--reloadcmd` (`Would you like to modify --reloadcmd for ACME? (y/n)`):** **`n`** → `Enter`.
7. **Применить сертификат для панели (`Would you like to set this certificate for the panel? (y/n)`):** **`y`** → `Enter`.
8. **Установка Fail2ban (`Install Fail2ban and enable IP Limit? [Default n]`):** можно сразу ввести **`y`** → `Enter` (либо активировать позже через меню `x-ui` → `22 → 1`, см. раздел 4.2).
9. После сообщения **`Panel Installation Complete!`** сохраните выданный URL панели, логин, пароль и `webBasePath`.

</details>

> [!WARNING]
> **Обязательная ранняя проверка (без VPN!):** сразу после установки откройте выданный URL панели в браузере **из обычного интернета без VPN**. Если форма входа в панель не открывается (таймаут / сброс), IP-адрес сервера уже заблокирован провайдером — дальнейшая настройка бессмысленна до смены IP у хостера.

Проверка:

```bash
systemctl is-active x-ui
/usr/local/x-ui/x-ui -v
x-ui settings
```

> [!NOTE]
> **Где лежат файлы выпущенного сертификата:**
> - Приватный ключ: `/root/cert/<ДОМЕН>/privkey.pem`
> - Полная цепочка: `/root/cert/<ДОМЕН>/fullchain.pem`

*(Если используете отдельный 2-й домен для XHTTP, выпустите сертификат через `x-ui` → **20. SSL Certificate Management** → **1. Get SSL (Domain)**, порт ACME `29380`, и откажитесь от замены сертификата панели.)*

### 4.2. Активация Fail2ban через меню `x-ui`

```bash
x-ui
```

1. Выберите **`22` (IP Limit Management)** → **`1` (Install Fail2ban and configure IP Limit)**.
2. Подтвердите (`y`) и оставьте **параметры по умолчанию**.
3. Проверьте: `systemctl is-active fail2ban`.

### 4.3. Активация Firewall (UFW) и открытие портов

> [!WARNING]
> **Если включаете Firewall через меню `x-ui` (`23 → 1. Install Firewall`):** этот пункт открывает только порт `22` (`ssh`) и сразу включает UFW. Текущая SSH-сессия не оборвётся, но **не закрывайте её**, пока сразу же через **`23 → 3 (Open Ports)`** не откроете свой `<SSH_PORT>`, а затем остальные порты!  
> В качестве альтернативы можно применить команды `ufw` ниже (после этого управлять портами также можно через `x-ui` → **23**).

#### Таблица портов

| Порты | Протокол | Где открывать | Назначение |
| --- | --- | --- | --- |
| `<SSH_PORT>` | TCP | Все VPS | SSH |
| `<PANEL_PORT>` | TCP | Все VPS | Панель LucX-UI |
| `80` *(+ опц. резерв HTTP)* | TCP | Все VPS | HTTP / ACME Let's Encrypt |
| `443` | TCP + UDP | Все VPS | Cover / SNI gateway (TCP) + Hysteria2 (UDP) |
| `<RESERVE_PORT_1>`, `<RESERVE_PORT_2>` | TCP + UDP | Все VPS | Резервные порты (например, Hysteria2 при блокировке UDP/443) |
| `<MIERU1_PORT_1>`…`<MIERU1_PORT_N>` | TCP + UDP | **RU:** по 1 на каждый зарубежный выход<br>**Зарубежные:** 1 порт (`<MIERU1_PORT>`) | Mieru (одиночный порт) |
| `<MIERU3_RANGE_1>`…`<MIERU3_RANGE_N>` | TCP + UDP | **RU:** по 1 диапазону из 3 портов на каждый выход<br>**Зарубежные:** 1 диапазон (`<MIERU3_START>:<MIERU3_END>`) | Mieru (диапазон из 3 портов) |
| `53` | UDP | **Только RU** | MasterDnsVPN *(если используется)* |
| `<QWDTT_PORT>` *(+ `<QWDTT_RAW_PORT>` при Raw)* | UDP | **Только RU** | qWDTT *(если используется)* |

#### Пример команд UFW для RU-сервера

```bash
ufw default deny incoming
ufw default allow outgoing

# SSH и панель (открываем первыми!)
ufw allow <SSH_PORT>/tcp comment 'SSH'
ufw allow <PANEL_PORT>/tcp comment 'LucX-UI panel'

# HTTP / Cover / Hysteria2 / резервы
ufw allow 80/tcp comment 'ACME HTTP'
ufw allow 443/tcp comment 'Cover / SNI gateway'
ufw allow 443/udp comment 'Hysteria2'
ufw allow <RESERVE_PORT_1>/tcp comment 'Reserve 1 TCP'
ufw allow <RESERVE_PORT_1>/udp comment 'Hysteria2 reserve UDP'
ufw allow <RESERVE_PORT_2>/tcp comment 'Reserve 2 TCP'
ufw allow <RESERVE_PORT_2>/udp comment 'Reserve 2 UDP'

# Опционально: MasterDnsVPN и qWDTT
ufw allow 53/udp comment 'MasterDnsVPN'
ufw allow <QWDTT_PORT>/udp comment 'qWDTT'

# Mieru: одиночные порты (по одному на зарубежный сервер) и диапазоны по 3 порта
ufw allow <MIERU1_PORT_FIRST>:<MIERU1_PORT_LAST>/tcp comment 'Mieru 1-port TCP'
ufw allow <MIERU1_PORT_FIRST>:<MIERU1_PORT_LAST>/udp comment 'Mieru 1-port UDP'
for r in <MIERU3_RANGE_1> <MIERU3_RANGE_2> <MIERU3_RANGE_3>; do
    ufw allow "${r}/tcp" comment "Mieru 3-port ${r} TCP"
    ufw allow "${r}/udp" comment "Mieru 3-port ${r} UDP"
done

ufw --force enable
ufw status numbered
```

#### Пример команд UFW для зарубежного сервера

```bash
ufw default deny incoming
ufw default allow outgoing

ufw allow <SSH_PORT>/tcp comment 'SSH'
ufw allow <PANEL_PORT>/tcp comment 'LucX-UI panel'
ufw allow 80/tcp comment 'ACME HTTP'
ufw allow 443/tcp comment 'Cover / SNI gateway'
ufw allow 443/udp comment 'Hysteria2'
ufw allow <RESERVE_PORT_1>/tcp comment 'Reserve 1 TCP'
ufw allow <RESERVE_PORT_1>/udp comment 'Hysteria2 reserve UDP'
ufw allow <RESERVE_PORT_2>/tcp comment 'Reserve 2 TCP'
ufw allow <RESERVE_PORT_2>/udp comment 'Reserve 2 UDP'

# Mieru: 1 одиночный порт + 1 диапазон из 3 портов
ufw allow <MIERU1_PORT>/tcp comment 'Mieru 1-port TCP'
ufw allow <MIERU1_PORT>/udp comment 'Mieru 1-port UDP'
ufw allow <MIERU3_START>:<MIERU3_END>/tcp comment 'Mieru 3-port TCP'
ufw allow <MIERU3_START>:<MIERU3_END>/udp comment 'Mieru 3-port UDP'

ufw --force enable
ufw status numbered
```

> [!NOTE]
> При использовании мастера **Masking** в панели опцию *«Закрыть лишние порты (UFW)»* можно оставить выключенной, если UFW уже настроен вручную. Если у хостера есть внешний firewall, откройте те же порты и там.

---

## 5. Сайт-заглушка для Cover

Для реалистичного прикрытия можно использовать:
- **Вариант 1 (простой):** встроенный ZIP/каталог сайта в настройках Cover в панели LucX-UI (`/var/www/cover-site/index.html`).
- **Вариант 2 (продвинутый — локальный HTTP-бэкенд на `127.0.0.1:8080`):** собственный статический портал с API-заглушкой, запущенный через встроенный бинарник Caddy панели `/usr/local/x-ui/bin/caddy-naive-linux-amd64` (или `arm64`) — устанавливается **после** LucX-UI.

Перенос архива сайта-заглушки с Windows на VPS:

```powershell
scp -P <SSH_PORT> -i C:\Users\<USER>\.ssh\<SSH_KEY> <PATH_TO_PORTAL_ZIP> <SSH_USER>@<VPS_IP>:/home/<SSH_USER>
```

Распаковка и установка на VPS (пример с собственным установщиком):

```bash
cd /home/<SSH_USER>
unzip -o /home/<SSH_USER>/<PORTAL_ZIP> -d /home/<SSH_USER>/portal-site
cd /home/<SSH_USER>/portal-site
sudo bash install.sh <VARIANT>
rm -f /home/<SSH_USER>/<PORTAL_ZIP>

# Проверка локального HTTP-бэкенда:
curl -i http://127.0.0.1:8080/
```

Позже в настройках **Cover** укажите **Site source: Upstream → `http://127.0.0.1:8080`** (либо `dir`/`zip` для Варианта 1).

<details>
<summary>Промпт для ИИ: генерация реалистичного сайта-заглушки с имитацией backend</summary>

Если готового сайта-заглушки нет, вы можете сгенерировать собственный проект в любой современной ИИ-модели (ChatGPT, Claude, Gemini, Codex) — с локальным HTTP-бэкендом на `127.0.0.1:8080`, который отвечает правдоподобными HTTP-кодами и JSON на разные типы запросов (подходит для Варианта 2 за `Cover → Upstream`):

```text
Создай самодостаточный проект приватного веб-портала (например, корпоративное облачное хранилище или внутренний сервис команды) для запуска за reverse-proxy на 127.0.0.1:8080 на Ubuntu/Debian.

Требования к фронтенду:
- Страницы: главная (/), форма входа (/login), справка (/help), политика конфиденциальности (/privacy), стилизованная страница ошибки 404.html, а также robots.txt, sitemap.xml и SVG-фавикон.
- Только чистый HTML, общий внешний CSS и same-origin JavaScript. Никаких внешних CDN, сторонних шрифтов, аналитики, фреймов, service workers и никаких упоминаний VPN, прокси или Telegram.
- Современный аккуратный интерфейс, все ссылки рабочие.

Требования к имитации backend и обработке HTTP-запросов:
- Локальный сервер (конфигурация Caddyfile с `auto_https off` и `bind 127.0.0.1` на порту 8080, либо лёгкий однофайловый сервис на Python/Go/Node) + systemd-юнит и простой скрипт установки `install.sh`.
- Форма входа (/login) отправляет `POST /api/auth/login` (JSON) и при вводе любых учётных данных сервер возвращает HTTP 401 (`{"error":"user_not_found","message":"Пользователь не найден"}`), а интерфейс корректно отображает эту ошибку пользователю. На любые методы кроме POST для `/api/auth/login` возвращать HTTP 405 с заголовком `Allow: POST`.
- Защищённые API-маршруты (например, `/api/v1/me`) возвращают HTTP 401 JSON (`Cache-Control: no-store`).
- Несуществующие маршруты `/api/*` возвращают HTTP 404 JSON.
- Эндпоинт `/healthz` возвращает HTTP 200 JSON (`{"status":"ok"}`).
- Защищённые веб-разделы (например, `/files`, `/workspace`) возвращают редирект 302 на `/login`.
- Скрытые dotfiles (`/.env`, `/.git/...`) и любые несуществующие страницы отдают стилизованную `404.html` с реальным HTTP-статусом 404.
- Неподдерживаемые HTTP-методы (PUT, DELETE, POST и т.д.) на обычных страницах возвращают HTTP 405 (`Allow: GET, HEAD`).
- Заголовки безопасности (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, строгий `Content-Security-Policy`) и сжатие `zstd`/`gzip`.

Опционально добавь выбор из нескольких нейтральных тем/брендов через параметр `install.sh`, чтобы на каждом сервере каскада сайт-заглушка выглядел уникально. Упакуй готовый проект в ZIP-архив.
```

</details>

---

## 6. Автоматическое обслуживание VPS

Скрипт настраивает на каждом VPS:
- **BBR + `fq`** и лимит **`journald`** (`150M`, 14 дней);
- **`unattended-upgrades`** — ежедневные security-обновления Ubuntu **без** внезапных ребутов среди недели;
- **`vps-daily-maintenance.timer` (04:00 ежедневно)**: горячий бэкап SQLite БД (`/etc/x-ui/x-ui.db` через `sqlite3 .backup`, хранение 14 дней) + проверка новой стабильной версии LucX-UI и обновление **только при выходе новой версии** (с таймаутами/ретраями `curl` через `$CURL_HOME/.curlrc` и `TimeoutStartSec=15min`);
- **`vps-weekly-upgrade.timer` (по субботам)**: `apt full-upgrade` + `autoremove --purge` + проверка `dkms autoinstall` для `amneziawg` + перезагрузка **только при необходимости** (`/var/run/reboot-required` или `/etc/x-ui/.awg-reboot-needed`).

> [!IMPORTANT]
> Разведите субботнее время ребута между зарубежными (`Sat *-*-* 04:30:00`) и RU-серверами (`Sat *-*-* 05:30:00`), чтобы каскад не перезагружался одновременно.

```bash
sudo bash <<'SETUP_EOF'
set -euo pipefail

export DEBIAN_FRONTEND=noninteractive
export NEEDRESTART_MODE=a

# На RU-серверах сместите на +1 час (например, "Sat *-*-* 05:30:00")
WEEKLY_SCHEDULE="Sat *-*-* 04:30:00"

CUR_CC="$(sysctl -n net.ipv4.tcp_congestion_control 2>/dev/null || true)"
CUR_QDISC="$(sysctl -n net.core.default_qdisc 2>/dev/null || true)"
if [[ "$CUR_CC" != "bbr" || "$CUR_QDISC" != "fq" ]]; then
    modprobe tcp_bbr 2>/dev/null || true
    if sysctl -n net.ipv4.tcp_available_congestion_control 2>/dev/null | grep -qw bbr; then
        cat > /etc/sysctl.d/99-bbr.conf <<'EOF'
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
EOF
        sysctl --system >/dev/null
    fi
fi

mkdir -p /etc/systemd/journald.conf.d
cat > /etc/systemd/journald.conf.d/99-size.conf <<'EOF'
[Journal]
SystemMaxUse=150M
RuntimeMaxUse=30M
MaxRetentionSec=14day
EOF
systemctl restart systemd-journald
journalctl --vacuum-size=150M >/dev/null 2>&1 || true

apt-get -o DPkg::Lock::Timeout=300 update -qq
apt-get -o DPkg::Lock::Timeout=300 install -y -qq unattended-upgrades sqlite3 curl

cat > /etc/apt/apt.conf.d/20auto-upgrades <<'EOF'
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
APT::Periodic::AutocleanInterval "7";
EOF

cat > /etc/apt/apt.conf.d/51unattended-upgrades-local <<'EOF'
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "false";
EOF

systemctl enable --now apt-daily.timer apt-daily-upgrade.timer

mkdir -p /var/backups/x-ui
chmod 700 /var/backups/x-ui

cat > /usr/local/sbin/vps-daily-maintenance.sh <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail

export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

CURL_CFG_DIR="$(mktemp -d /tmp/vps-curl.XXXXXX)"
trap 'rm -rf "$CURL_CFG_DIR"' EXIT
cat > "${CURL_CFG_DIR}/.curlrc" <<'CURLRC'
connect-timeout = 20
speed-time = 60
speed-limit = 2048
max-time = 480
retry = 3
retry-delay = 5
CURLRC
export CURL_HOME="$CURL_CFG_DIR"

log() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"; }

DB_PATH="/etc/x-ui/x-ui.db"
BACKUP_DIR="/var/backups/x-ui"
if [[ -f "$DB_PATH" ]]; then
    mkdir -p "$BACKUP_DIR"
    chmod 700 "$BACKUP_DIR"
    BACKUP_FILE="${BACKUP_DIR}/x-ui-$(date +%F).db"
    TMP_FILE="${BACKUP_FILE}.tmp"
    rm -f "$TMP_FILE"
    sqlite3 "$DB_PATH" ".timeout 10000" ".backup '${TMP_FILE}'"
    chmod 600 "$TMP_FILE"
    mv -f "$TMP_FILE" "$BACKUP_FILE"
    find "$BACKUP_DIR" -maxdepth 1 -type f -name 'x-ui-*.db' -mtime +14 -delete
    log "Бэкап БД создан: ${BACKUP_FILE} ($(du -h "$BACKUP_FILE" | awk '{print $1}'))"
fi

XUI_BIN="/usr/local/x-ui/x-ui"
if [[ -x "$XUI_BIN" ]]; then
    CURRENT_VER="$("$XUI_BIN" -v | head -n1 | tr -d '[:space:]')"
    CURRENT_VER="${CURRENT_VER#v}"

    LATEST_URL="$(curl -fsSL -o /dev/null -w '%{url_effective}' \
        "https://github.com/AlexeyLCP/lucx-ui/releases/latest" || true)"
    LATEST_TAG="${LATEST_URL##*/}"
    LATEST_VER="${LATEST_TAG#v}"

    if [[ -z "$LATEST_VER" || "$LATEST_TAG" == "latest" ]]; then
        log "WARN: не удалось получить последний релиз LucX-UI — пропуск."
    elif [[ "$CURRENT_VER" == "$LATEST_VER" ]]; then
        log "LucX-UI актуален (${CURRENT_VER}) — обновление не требуется."
    else
        log "Обновление LucX-UI: ${CURRENT_VER} -> ${LATEST_VER}..."
        bash <(curl -fsSL "https://raw.githubusercontent.com/AlexeyLCP/lucx-ui/main/update.sh")
        log "LucX-UI обновлён до ${LATEST_VER}."
    fi
fi
SCRIPT
chmod 750 /usr/local/sbin/vps-daily-maintenance.sh

cat > /etc/systemd/system/vps-daily-maintenance.service <<'UNIT'
[Unit]
Description=Daily LucX-UI DB backup and version-checked panel update
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/vps-daily-maintenance.sh
TimeoutStartSec=15min
Nice=10
IOSchedulingClass=best-effort
IOSchedulingPriority=7
UNIT

cat > /etc/systemd/system/vps-daily-maintenance.timer <<'UNIT'
[Unit]
Description=Run daily LucX-UI DB backup and update check

[Timer]
OnCalendar=*-*-* 04:00:00
RandomizedDelaySec=15m
Persistent=true

[Install]
WantedBy=timers.target
UNIT

cat > /usr/local/sbin/vps-weekly-upgrade.sh <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail

export DEBIAN_FRONTEND=noninteractive
export NEEDRESTART_MODE=a
export NEEDRESTART_SUSPEND=1
export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

log() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"; }

log "=== Weekly APT full-upgrade ==="
apt-get -o DPkg::Lock::Timeout=300 update -qq
apt-get -o DPkg::Lock::Timeout=300 full-upgrade -y \
    -o Dpkg::Options::="--force-confdef" \
    -o Dpkg::Options::="--force-confold"
apt-get -o DPkg::Lock::Timeout=300 autoremove --purge -y
apt-get -o DPkg::Lock::Timeout=300 autoclean -y

if [[ -f /var/run/reboot-required || -f /etc/x-ui/.awg-reboot-needed ]]; then
    if command -v dkms >/dev/null 2>&1 && dkms status amneziawg 2>/dev/null | grep -q amneziawg; then
        dkms autoinstall 2>&1 || true
    fi
    log "Требуется перезагрузка — ребут через 1 минуту."
    /sbin/shutdown -r +1 "Weekly maintenance reboot after system/kernel update"
else
    log "Перезагрузка не требуется."
fi
SCRIPT
chmod 750 /usr/local/sbin/vps-weekly-upgrade.sh

cat > /etc/systemd/system/vps-weekly-upgrade.service <<'UNIT'
[Unit]
Description=Weekly Saturday APT full-upgrade and conditional reboot
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/vps-weekly-upgrade.sh
TimeoutStartSec=30min
Nice=10
IOSchedulingClass=best-effort
IOSchedulingPriority=7
CPUQuota=70%
UNIT

cat > /etc/systemd/system/vps-weekly-upgrade.timer <<UNIT
[Unit]
Description=Run weekly APT full-upgrade every Saturday

[Timer]
OnCalendar=${WEEKLY_SCHEDULE}
RandomizedDelaySec=15m
Persistent=true

[Install]
WantedBy=timers.target
UNIT

systemctl daemon-reload
systemctl enable --now vps-daily-maintenance.timer vps-weekly-upgrade.timer
echo "=== Автообслуживание настроено! ==="
SETUP_EOF
```

Проверка:

```bash
sysctl net.ipv4.tcp_congestion_control net.core.default_qdisc
journalctl --disk-usage
systemctl is-active x-ui fail2ban
ufw status numbered
systemctl list-timers vps-daily-maintenance.timer vps-weekly-upgrade.timer apt-daily-upgrade.timer

# Безопасный ручной тест ежедневной службы (без блокировки D-Bus):
sudo systemctl start --no-block vps-daily-maintenance.service
journalctl -u vps-daily-maintenance.service -f
```

---

# Часть 2. Настройка панелей каскада

## 7. Архитектура каскада

```mermaid
flowchart LR
    C["Клиент (Телефон / ПК)"] -- "VLESS XHTTP / HY2 / Naive / Mieru1-3" --> RU["RU-сервер (<RU_DOMAIN>)"]
    C -- "Обходные: qWDTT / olcRTC / MasterDNS" --> RU
    RU -- "RU без блокировок\n(ru-clean-geodata)" --> DIR["Direct (РФ напрямую)"]
    RU -- "Мосты по странам (NL / DE / FI / SE):\nVLESS XHTTP, HY2, Naive, Mieru1-3" --> EXT["Зарубежный VPS\n(<FOREIGN_DOMAIN> и др.)"]
    RU -- "Трафик от qWDTT / olcRTC / MasterDNS:\nбалансировщик vless-auto (VLESS XHTTP / HY2)" --> EXT
    EXT --> NET["Мировой интернет"]
```

- **Один `Cover` на сервер** одновременно обслуживает сайт-заглушку, все `NaiveProxy` (`CONNECT`) и `VLESS XHTTP` (по пути `<XHTTP_PATH>` через `h2c`).
- На **RU-сервере**:
  - `VLESS XHTTP` и `Hysteria2` — по **1 входящему**, разведение по зарубежным серверам идёт **по `Email` клиента (`user`)** в правилах маршрутизации.
  - `NaiveProxy`, `Mieru1`, `Mieru3` — отдельные входящие на каждый зарубежный выход с включённой опцией **«Маршрут через Xray» → нужный Sidecar Outbound** (все `Naive` прячутся за один `Cover` на `:443`).
  - Обходные протоколы (`qWDTT`, `olcRTC`, `MasterDnsVPN`) работают только на плече **Клиент → RU**, а с RU уходят в зарубеж через балансировщик **`vless-auto`** (`leastLoad` + `BurstObservatory`).
  - Незаблокированные российские сайты и IP идут напрямую с RU по [`Aitamij/ru-clean-geodata`](https://github.com/Aitamij/ru-clean-geodata).

---

## 8. Настройка выходного зарубежного VPS

Повторите на каждом зарубежном сервере, подставляя его домен `<FOREIGN_DOMAIN>`.

### 8.1. Базовые настройки и маршрутизация

- **Сертификаты панели и подписок:** `/root/cert/<FOREIGN_DOMAIN>/fullchain.pem` и `/root/cert/<FOREIGN_DOMAIN>/privkey.pem`.
- **Xray → Маршрутизация:** `domainStrategy: "AsIs"`, правила: `api → api`, `geoip:private → blocked`, `bittorrent → blocked`, остальное `direct`.

### 8.2. Входящие подключения (6 штук)

1. **`Cover`** — порт `443`, `Hostname: <FOREIGN_DOMAIN>`, `Site source: Upstream → http://127.0.0.1:8080` (или `dir`/`zip`), `Routes`:
   ```text
   <XHTTP_PATH> 127.0.0.1:<XHTTP_LOCAL_PORT>
   ```
   *(Если загружаете сайт-заглушку как ZIP прямо в `Cover`, сначала сохраните новый инбаунд, а затем откройте его на редактирование → вкладка `Протокол` → `ZIP` — загрузка архива корректно работает только после первого сохранения инбаунда.)*
2. **`VLESS XHTTP`** — `Listen: 127.0.0.1`, `Port: <XHTTP_LOCAL_PORT>`, `Transport: xhttp`, `Mode: auto`, `Path: <XHTTP_PATH>`, `Host: <FOREIGN_DOMAIN>`, `xPaddingBytes: 100-1000`, `XMUX: maxConnections=6, hMaxRequestTimes=600-900, hMaxReusableSecs=1800-3000`, `Security: none`.
   - Клиенты: по одному сервисному клиенту на каждый RU-сервер (например, `RU1`, `RU2`, `flow` пустой).
   - **Вкладка Hosts (External Proxy):** `Address: <FOREIGN_DOMAIN>`, `Port: 443`, `Security: tls`, `SNI: <FOREIGN_DOMAIN>`, `Host: <FOREIGN_DOMAIN>`, `Path: <XHTTP_PATH>`, `ALPN: h2, http/1.1`, `Fingerprint: firefox`.
3. **`Hysteria2`** — `Port: 443` *(UDP, либо `<RESERVE_PORT_1>`)*, `Security: tls`, `SNI: <FOREIGN_DOMAIN>`, `ALPN: h3`, `FinalMask (UDP): salamander` + пароль + `packetSize: 512-1200`, `udpIdleTimeout: 60`. Клиенты: `RU1`, `RU2`.
4. **`NaiveProxy`** — временный порт `<NAIVE_TMP_PORT>`, `Domain: <FOREIGN_DOMAIN>`, `Auto TLS: выкл.` (сертификат `<FOREIGN_DOMAIN>`), `EnableH3: выкл.`, `Probe resistance: вкл.`, `Behind cover: выкл.` (выставится через Masking), `Route through Xray: выкл.`. Клиенты: `RU1`, `RU2`.
5. **`Mieru1`** — порт `<MIERU1_PORT>`, `portBindings`: `TCP` + `UDP` на `<MIERU1_PORT>`, `MTU: 1400`, `Route through Xray: выкл.`. Клиенты: `RU1`, `RU2`.
6. **`Mieru3`** — порт `<MIERU3_START>`, `portBindings`: `TCP` + `UDP` на `portRange: "<MIERU3_START>-<MIERU3_END>"`, `MTU: 1400`, `Route through Xray: выкл.`. Клиенты: `RU1`, `RU2`.

### 8.3. Маскировка 443 (`Masking`) на зарубежном VPS

1. Откройте **Маскировка (`/panel/masking`)**, создайте `SNI gateway`, укажите `PublicHost: <FOREIGN_DOMAIN>`.
2. В **«За 443»** выберите **Cover** (`<FOREIGN_DOMAIN>`).
3. В **«Снаружи»** отметьте **«Спрятать [Naive] за `<FOREIGN_DOMAIN>`:443»**.
4. Опцию UFW оставьте выключенной (порты уже открыты вручную); *«Спрятать панель на 443»* — по желанию.
5. Нажмите **Применить** и скопируйте клиентские ссылки всех 5 протоколов для импорта на RU-сервер.

> [!WARNING]
> **Важные ограничения `Masking`:**
> - **Перед сменой IP сервера у хостера** обязательно откройте `Masking` и нажмите **«Вернуть» (Revert)** — при включённой маскировке IP сервера фиксируется в конфигурации панели, и без отката панель/шлюз сломаются.
> - **«Спрятать панель на 443»** меняет URL подписок: ранее выданные ссылки подписок с портом панели перестанут работать — включайте этот режим **до** раздачи подписок пользователям.

---

## 9. Настройка входного RU VPS

### 9.1. Исходящие подключения (Outbounds) с RU → зарубежные VPS

Создаются **до** входящих (на примере выходов `NL`, `DE`, `FI`, `SE`):

- **Sidecar outbounds** (**Xray → Sidecar outbounds** → импорт полной ссылки → «Разобрать и заполнить»):
  - для каждого зарубежного сервера: `<TAG> Naive`, `<TAG> Mieru1`, `<TAG> Mieru3`.
- **Обычные Xray Outbounds** (**Настройки Xray → Outbounds → `+ Исходящие` → вкладка `JSON`** → вставьте полную ссылку `vless://` / `hysteria2://` → нажмите **`Import`** → задайте тег → **Создать** → **обязательно нажмите `Сохранить`** на странице Outbounds, и так же — после любых правок в **Маршрутизации**):
  - для каждого зарубежного сервера: `<TAG> VLESS XHTTP`, `<TAG> Hysteria` (убедитесь, что `allowInsecure: false`, SNI/Host = домен выхода, ALPN `h2` / `h3`, пароль `salamander` совпадает).

Сохраните и перезапустите Xray.

### 9.2. Входящие подключения (Inbounds) на RU VPS

1. **`Cover`** — порт `443`, `Hostname: <RU_DOMAIN>`, `Site source: Upstream → http://127.0.0.1:8080`, `Routes`:
   ```text
   <XHTTP_PATH> 127.0.0.1:<XHTTP_LOCAL_PORT>
   ```
2. **`VLESS XHTTP`** — 1 инбаунд (`Listen: 127.0.0.1`, `Port: <XHTTP_LOCAL_PORT>`, `Path: <XHTTP_PATH>`, `Host: <RU_DOMAIN>`, `Security: none`) + вкладка **Hosts** (`<RU_DOMAIN>:443`, `TLS`, `SNI: <RU_DOMAIN>`, `Host: <RU_DOMAIN>`, `Path: <XHTTP_PATH>`, `ALPN: h2, http/1.1`, `Fingerprint: firefox`).
3. **`Hysteria2`** — 1 инбаунд (`443/udp`, `TLS`, `SNI: <RU_DOMAIN>`, `ALPN: h3`, `FinalMask: salamander`).
4. **`NaiveProxy`** — по одному инбаунду на каждый зарубежный выход (`NaiveNL`, `NaiveDE`, `NaiveFI`, `NaiveSE` …) на разных временных портах (`<NAIVE_TMP_PORT_1>`…), `Domain: <RU_DOMAIN>`, `Auto TLS: выкл.`, `EnableH3: выкл.`, **`Probe resistance: ВКЛ.`** *(обязательно при нескольких Naive за одним Cover)*, **`Route through Xray: ВКЛ.`** → соответствующий `<TAG> Naive`.
5. **`Mieru1` и `Mieru3`** — по одному инбаунду на каждый зарубежный выход со своим портом (`<MIERU1_PORT_1>`…) и диапазоном (`<MIERU3_RANGE_1>`…), `TCP + UDP`, `MTU: 1400`, **`Route through Xray: ВКЛ.`** → `<TAG> Mieru1` / `<TAG> Mieru3`.
6. **Обходные протоколы (через балансировщик `vless-auto`):**
   - **qWDTT:** `Listen: 0.0.0.0:<QWDTT_PORT>`, `WG port: <QWDTT_WG_PORT>`, `Raw: 0.0.0.0:<QWDTT_RAW_PORT>`, `Sub host: <IP_RU>:<QWDTT_PORT>`, `VK hashes`, `Route through Xray: ВКЛ.` → маршрутизируется в `vless-auto`.
   - **olcRTC:** отдельный инбаунд на каждую комнату провайдера (`telemost`, `mtslink`, `jitsi` и др.), свой 64-hex `crypto key`, `vp8channel`, `Via Xray: ВКЛ.` → `vless-auto`.
   - **MasterDnsVPN *(опционально, `53/udp`)*:** если `53/udp` занят `systemd-resolved`, сначала отключите stub listener:
     ```bash
     if test -s /run/systemd/resolve/resolv.conf; then
       cp -a /etc/resolv.conf /root/resolv.conf.before-masterdns
       mkdir -p /etc/systemd/resolved.conf.d
       printf '[Resolve]\nDNSStubListener=no\n' > /etc/systemd/resolved.conf.d/90-masterdns.conf
       ln -sfn /run/systemd/resolve/resolv.conf /etc/resolv.conf
       systemctl restart systemd-resolved
       ss -lnup 'sport = :53'
     fi
     ```
     В панели: `Port: 53`, `Tunnel domain: <DNS_TUNNEL_DOMAIN>`, `Shared secret` (`openssl rand -hex 16`), `ChaCha20`, `Via Xray: ВКЛ.` → `vless-auto`.

### 9.3. Маскировка 443 (`Masking`) на RU VPS

1. Откройте **Маскировка**, укажите `PublicHost: <RU_DOMAIN>`.
2. В **«За 443»** выберите **Cover** (`<RU_DOMAIN>`).
3. В **«Снаружи»** отметьте **«Спрятать за `<RU_DOMAIN>`:443»** для **всех** инбаундов `Naive`.
4. Рекомендуется включить **«Спрятать панель на 443»** сразу **до** раздачи подписок (панель и подписки будут работать по `:443` по секретным путям; уже выданные ранее ссылки с портом панели перестанут работать); опцию UFW оставьте выключенной.
5. Нажмите **Применить**. *(Перед сменой IP сервера у хостера не забудьте предварительно нажать **«Вернуть» (Revert)** в `Masking`.)*

### 9.4. Создание клиентов и сборка единой подписки (1 клиент-агрегатор)

В разделе **Клиенты** создайте по одному клиенту на каждый зарубежный выход (например, `NL`, `DE`, `FI`, `SE` — одинаковые значения в `Email` и `Комментарий`):

| Клиент (`Email` / `Комментарий`) | Роль | Привязанные входящие |
| --- | --- | --- |
| **`NL`** *(любой выбранный главным)* | **Главный клиент-агрегатор** | `vless xhttp`, `hysteria`, `NaiveNL`, `Mieru1NL`, `Mieru3NL` **+ все обходные протоколы** (`qwdtt`, `olcrtc-*`, `masterdns`) |
| **`DE`**, **`FI`**, **`SE`** *(остальные выходы)* | Страновые клиенты | `vless xhttp`, `hysteria`, `Naive<Страна>`, `Mieru1<Страна>`, `Mieru3<Страна>` |

**Объединение в одну подписку:**
1. Скопируйте URL подписки каждого из остальных страновых клиентов (`https://<RU_DOMAIN>/<SUB_PATH>/<subId>`).
2. Откройте редактирование **главного клиента (`NL`)** → **Внешние подписки** → **`+ Добавить внешнюю подписку`** и вставьте ссылки всех остальных клиентов (включите тумблер **Включить** на каждой).
3. Выдавайте на устройства **одну ссылку подписки главного клиента** — она автоматически соберёт все протоколы всех стран + обходные протоколы без дубликатов.

---

## 10. Geodata (`ru-clean-geodata`), маршрутизация и балансировщик

### 10.1. Добавление баз [`Aitamij/ru-clean-geodata`](https://github.com/Aitamij/ru-clean-geodata)

В **Настройки Xray → Geodata / Assets** добавьте 2 источника (автообновление `cron: "0 4 * * *"`):

```json
{
  "file": "geosite_RU_clean.dat",
  "url": "https://github.com/Aitamij/ru-clean-geodata/releases/latest/download/geosite_RU_clean.dat"
},
{
  "file": "geoip_RU_clean.dat",
  "url": "https://github.com/Aitamij/ru-clean-geodata/releases/latest/download/geoip_RU_clean.dat"
}
```

Нажмите **Обновить Geodata** (или `x-ui` → пункт **27**), чтобы файлы скачались в `/usr/local/x-ui/bin/`.

### 10.2. `BurstObservatory` и балансировщик `vless-auto`

В шаблоне Xray добавьте `burstObservatory` (проба несжимаемым файлом `probe-64k.bin`) и балансировщик `vless-auto` (`leastLoad`) с приоритетом выходов (веса `costs` с шагом 10⁴ задают строгий приоритет, `fallbackTag` — резервный выход):

```json
"burstObservatory": {
  "subjectSelector": ["SE VLESS XHTTP", "FI VLESS XHTTP", "DE VLESS XHTTP", "NL VLESS XHTTP"],
  "pingConfig": {
    "destination": "https://raw.githubusercontent.com/Aitamij/ru-clean-geodata/main/probe-64k.bin",
    "connectivity": "",
    "interval": "1m",
    "timeout": "5s",
    "sampling": 3,
    "httpMethod": "GET"
  }
}
```

```json
"domainStrategy": "IPIfNonMatch",
"balancers": [
  {
    "tag": "vless-auto",
    "selector": ["SE VLESS XHTTP", "FI VLESS XHTTP", "DE VLESS XHTTP", "NL VLESS XHTTP"],
    "fallbackTag": "SE Hysteria",
    "strategy": {
      "type": "leastLoad",
      "settings": {
        "expected": 1,
        "maxRTT": "3s",
        "tolerance": 0.1,
        "costs": [
          { "regexp": false, "match": "SE VLESS XHTTP", "value": 1 },
          { "regexp": false, "match": "FI VLESS XHTTP", "value": 10000 },
          { "regexp": false, "match": "DE VLESS XHTTP", "value": 100000000 },
          { "regexp": false, "match": "NL VLESS XHTTP", "value": 1000000000000 }
        ]
      }
    }
  }
]
```

### 10.3. Порядок правил маршрутизации (`routing.rules`) на RU

```json
"rules": [
  { "type": "field", "inboundTag": ["api"], "outboundTag": "api" },

  { "type": "field", "ip": ["geoip:private"], "outboundTag": "blocked" },
  { "type": "field", "domain": ["geosite:private"], "outboundTag": "blocked" },
  { "type": "field", "protocol": ["bittorrent"], "outboundTag": "blocked" },
  { "type": "field", "domain": ["ext:geosite_RU.dat:category-ads-all"], "outboundTag": "blocked" },

  { "type": "field", "domain": ["ext:geosite_RU_clean.dat:category-ru-no-block"], "outboundTag": "direct" },
  { "type": "field", "ip": ["ext:geoip_RU_clean.dat:ru-no-block"], "outboundTag": "direct" },

  { "type": "field", "inboundTag": ["<XHTTP_INBOUND_TAG>"], "user": ["NL"], "outboundTag": "NL VLESS XHTTP" },
  { "type": "field", "inboundTag": ["<XHTTP_INBOUND_TAG>"], "user": ["DE"], "outboundTag": "DE VLESS XHTTP" },
  { "type": "field", "inboundTag": ["<XHTTP_INBOUND_TAG>"], "user": ["FI"], "outboundTag": "FI VLESS XHTTP" },
  { "type": "field", "inboundTag": ["<XHTTP_INBOUND_TAG>"], "user": ["SE"], "outboundTag": "SE VLESS XHTTP" },

  { "type": "field", "inboundTag": ["<HY2_INBOUND_TAG>"],   "user": ["NL"], "outboundTag": "NL Hysteria" },
  { "type": "field", "inboundTag": ["<HY2_INBOUND_TAG>"],   "user": ["DE"], "outboundTag": "DE Hysteria" },
  { "type": "field", "inboundTag": ["<HY2_INBOUND_TAG>"],   "user": ["FI"], "outboundTag": "FI Hysteria" },
  { "type": "field", "inboundTag": ["<HY2_INBOUND_TAG>"],   "user": ["SE"], "outboundTag": "SE Hysteria" },

  { "type": "field", "inboundTag": ["<NAIVE_NL_TAG>"],  "outboundTag": "NL Naive" },
  { "type": "field", "inboundTag": ["<MIERU1_NL_TAG>"], "outboundTag": "NL Mieru1" },
  { "type": "field", "inboundTag": ["<MIERU3_NL_TAG>"], "outboundTag": "NL Mieru3" },

  { "type": "field", "inboundTag": ["<OLCRTC_TAG>", "<QWDTT_TAG>"], "balancerTag": "vless-auto" }
]
```

*(Аналогично добавляются строки `Naive`/`Mieru1`/`Mieru3` для остальных зарубежных серверов. Фактические теги `inboundTag` берите из списка входящих в вашей панели.)*

---

## 11. Защита от сканеров (Scanner Guard)

На **всех** VPS (RU и зарубежных) включите встроенный в LucX-UI (`v3.12.0-lucx.393+`) модуль **Scanner Guard**, блокирующий подсети сканеров на уровне ядра (`nftables` / `ipset + iptables`).

Рекомендуемые 6 списков (в `v3.12.0-lucx.393+` вшиты по умолчанию):

```text
https://raw.githubusercontent.com/shadow-netlab/traffic-guard-lists/refs/heads/main/public/government_networks.list
https://raw.githubusercontent.com/shadow-netlab/traffic-guard-lists/refs/heads/main/public/antiscanner.list
https://raw.githubusercontent.com/shadow-netlab/traffic-guard-lists/refs/heads/main/public/skipa.list
https://raw.githubusercontent.com/C24Be/AS_Network_List/main/blacklists/blacklist.txt
https://raw.githubusercontent.com/tread-lightly/CyberOK_Skipa_ips/main/lists/skipa_cidr.txt
https://raw.githubusercontent.com/Loorrr293/blocklist/main/blocklist.txt
```

Порядок настройки:
1. Убедитесь, что установлены `ipset` и `iptables` (`sudo apt-get install -y ipset iptables`).
2. Откройте **Scanner Guard** в меню панели и проверьте наличие всех 6 URL.
3. **Заполните Whitelist:**
   - на **зарубежных VPS** — добавьте `<IP_RU>/32` всех входных RU-серверов;
   - на **RU VPS** — добавьте `<IP_FOREIGN>/32` (и остальных выходов) + ваш админский IP (если статический).
4. Включите **Scanner Guard**, нажмите **Apply** и убедитесь, что статус активен и счётчик **Dropped connections** работает.

---

## 12. Подписки и выдача клиентам

- В **Настройки → Подписки** на RU-сервере:
  - **Включить подписки:** ON (`subPort: <SUB_PORT>`, `subPath: /<SUB_PATH>/`, сертификат `<RU_DOMAIN>`).
  - **Remark template:** `{{COMMENT}} {{INBOUND}}`.
  - **Сортировка:** `inbound-first`.
- Клиентам выдаётся **единая ссылка подписки главного клиента-агрегатора** с RU-сервера (`https://<RU_DOMAIN>/<SUB_PATH>/<subId>`).

---

## 13. Проверка каскада

На серверах:

```bash
systemctl is-active x-ui fail2ban
ss -lntup | grep -E ':443|:8080|:53'
curl -I https://<RU_DOMAIN>/
curl -I https://<FOREIGN_DOMAIN>/
journalctl -u x-ui -n 60 --no-pager
```

На клиентском устройстве:
- `https://api.ipify.org` через профили стран → показывает `<IP_FOREIGN>` (соответствующего зарубежного VPS);
- [`https://ipleak.net`](https://ipleak.net) → внешний IP соответствует зарубежному VPS, а в блоке DNS нет утечек DNS российского провайдера;
- [`https://test-ipv6.com`](https://test-ipv6.com) → проверка работы IPv6 через каскад *(если IPv6 отключён — убедитесь, что нет утечки реального IPv6 провайдера)*;
- незаблокированные российские сайты (банки, госсервисы) → открываются с `<IP_RU>` (`ru-clean-geodata → direct`);
- заблокированные сервисы → открываются через зарубежный VPS;
- `qWDTT` / `olcRTC` → выходят через приоритетный узел балансировщика `vless-auto`.
