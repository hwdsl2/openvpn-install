[English](README.md) | [简体中文](README-zh.md) | [繁體中文](README-zh-Hant.md) | [Русский](README-ru.md) | [Беларуская](README-be.md) | [Video en Español](https://www.youtube.com/watch?v=99qtaJU2E2k)

# Скрыпт аўтаматычнага ўсталявання сервера OpenVPN

[![Build Status](https://github.com/hwdsl2/openvpn-install/actions/workflows/main.yml/badge.svg)](https://github.com/hwdsl2/openvpn-install/actions/workflows/main.yml) [![GitHub Stars](https://raw.githubusercontent.com/hwdsl2/badges/main/img/github-stars-openvpn-install.svg)](https://github.com/hwdsl2/openvpn-install/stargazers) [![License: MIT](docs/images/license.svg)](https://opensource.org/licenses/MIT)

Скрыпт усталявання сервера OpenVPN для Ubuntu, Debian, AlmaLinux, Rocky Linux, CentOS, Fedora, openSUSE, Amazon Linux і Raspberry Pi OS.

Гэты скрыпт дазволіць вам наладзіць уласны VPN-сервер усяго за некалькі хвілін, нават калі вы раней не карысталіся OpenVPN. [OpenVPN](https://openvpn.net/community-resources/reference-manual-for-openvpn-2-6/) — гэта надзейны і вельмі гнуткі VPN-пратакол з адкрытым зыходным кодам.

**Магчымасці:**

- Цалкам аўтаматычнае ўсталяванне сервера OpenVPN, без удзелу карыстальніка
- Падтрымка інтэрактыўнага ўсталявання з уласнымі параметрамі
- Стварэнне VPN-профіляў для аўтаматычнай налады прылад з Windows, macOS, iOS і Android
- Падтрымка кіравання карыстальнікамі і сертыфікатамі OpenVPN
- Аптымізацыя налад `sysctl` для павышэння прадукцыйнасці VPN
- Падтрымка двайнога стэка IPv4 і IPv6 для VPN-кліентаў

**Таксама даступна:**

- **Кнігі:** [Build Your Own VPN Server](docs/vpn-book.md) · [The Self-Hosted AI Builder’s Guide (цяпер $0.99)](https://books2read.com/aiguide?store=amazon)
- **Docker VPN:** [WireGuard](https://github.com/hwdsl2/docker-wireguard), [OpenVPN](https://github.com/hwdsl2/docker-openvpn), [IPsec VPN](https://github.com/hwdsl2/docker-ipsec-vpn-server), [Headscale](https://github.com/hwdsl2/docker-headscale)
- **ШІ:** [Self-Hosted AI Stack](https://github.com/hwdsl2/self-hosted-ai-stack) для лакальных LLM, чата, RAG, галасавых функцый і інструментаў ШІ

## Усталяванне

Спачатку спампуйце скрыпт на свой Linux-сервер\*:

```bash
wget -O openvpn.sh https://get.vpnsetup.net/ovpn
```

\* Хмарны сервер, віртуальны прыватны сервер (VPS) або выдзелены сервер.

**Варыянт 1:** Аўтаматычнае ўсталяванне OpenVPN з прадвызначанымі параметрамі.

```bash
sudo bash openvpn.sh --auto
```

<details>
<summary>
Паглядзець, як працуе скрыпт (запіс тэрмінала).
</summary>

**Заўвага:** Гэты запіс зроблены толькі для дэманстрацыі.

<p align="center"><img src="docs/images/demo1.svg"></p>
</details>

**Парада:** Пры жаданні на той жа сервер можна ўсталяваць таксама [WireGuard](https://github.com/hwdsl2/wireguard-install), [IPsec VPN](https://github.com/hwdsl2/setup-ipsec-vpn) і/або [Headscale](https://github.com/hwdsl2/headscale-install).

Для сервераў са знешнім брандмаўэрам (напрыклад, [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html)/[GCE](https://cloud.google.com/firewall/docs/firewalls)) адкрыйце для VPN порт UDP 1194.

**Варыянт 2:** Інтэрактыўнае ўсталяванне з уласнымі параметрамі.

```bash
sudo bash openvpn.sh
```

Можна змяніць наступныя параметры: DNS-імя VPN-сервера, пратакол (TCP/UDP) і порт, DNS-сервер для VPN-кліентаў і імя першага кліента.

Для сервераў са знешнім брандмаўэрам адкрыйце для VPN выбраны порт TCP або UDP.

<details>
<summary>
Націсніце тут, калі не ўдаецца спампаваць скрыпт.
</summary>

Спампаваць можна таксама з дапамогай `curl`:

```bash
curl -fL -o openvpn.sh https://get.vpnsetup.net/ovpn
```

Потым выконвайце інструкцыі вышэй, каб усталяваць.

Альтэрнатыўныя URL для ўсталявання:

```bash
https://github.com/hwdsl2/openvpn-install/raw/master/openvpn-install.sh
https://gitlab.com/hwdsl2/openvpn-install/-/raw/master/openvpn-install.sh
```

Калі спампаваць не ўдаецца, адкрыйце [openvpn-install.sh](openvpn-install.sh) і націсніце кнопку `Raw` справа. Націсніце `Ctrl/Cmd+A`, каб вылучыць усё, `Ctrl/Cmd+C`, каб скапіяваць, а потым устаўце тэкст у свой любімы рэдактар.
</details>
<details>
<summary>
Для дасведчаных: аўтаматычнае ўсталяванне з уласнымі параметрамі.
</summary>

Дасведчаныя карыстальнікі могуць аўтаматычна ўсталяваць OpenVPN з уласнымі параметрамі, задаўшы параметры каманднага радка пры запуску скрыпта. Падрабязней гл. наступны раздзел «Паглядзець даведку па выкарыстанні скрыпта OpenVPN».

Акрамя таго, скрыпту ўсталявання можна перадаць уваходныя даныя праз Bash «here document». Гэтым спосабам можна таксама перадаваць уваходныя даныя для кіравання карыстальнікамі пасля ўсталявання.

Спачатку ўсталюйце OpenVPN інтэрактыўна з уласнымі параметрамі і запішыце ўсё, што вы ўводзілі ў скрыпт.

```bash
sudo bash openvpn.sh
```

Калі трэба выдаліць OpenVPN, запусціце скрыпт яшчэ раз і выберыце адпаведны варыянт.

Потым складзіце з вашых адказаў уласную каманду ўсталявання. Прыклад:

```bash
sudo bash openvpn.sh <<ANSWERS
n
1
1194
2
client
y
ANSWERS
```

**Заўвага:** У будучых версіях скрыпта параметры ўсталявання могуць змяніцца.
</details>
<details>
<summary>
Паглядзець даведку па выкарыстанні скрыпта OpenVPN.
</summary>

```
Usage: bash openvpn.sh [options]

Options:

  --addclient [client name]      add a new client
  --exportclient [client name]   export configuration for an existing client
  --listclients                  list the names of existing clients
  --revokeclient [client name]   revoke an existing client
  --uninstall                    remove OpenVPN and delete all configuration
  -y, --yes                      assume "yes" as answer to prompts when revoking a client or removing OpenVPN
  -h, --help                     show this help message and exit

Install options (optional):

  --auto                         auto install OpenVPN using default or custom options
  --listenaddr [IPv4 address]    IPv4 address that OpenVPN should listen on for requests
  --serveraddr [DNS name or IP]  server address, must be a fully qualified domain name (FQDN) or an IPv4 address
  --proto [TCP or UDP]           protocol for OpenVPN (TCP or UDP, default: UDP)
  --port [number]                port for OpenVPN (1-65535, default: 1194)
  --clientname [client name]     name for the first OpenVPN client (default: client)
  --dns1 [DNS server IP]         primary DNS server for clients (default: Google Public DNS)
  --dns2 [DNS server IP]         secondary DNS server for clients

To customize options, you may also run this script without arguments.
```
</details>

## Супольнасць

- 📬 [Атрымлівайце навіны праекта і бясплатныя кіраўніцтвы па разгортванні](https://selfhostedstack.beehiiv.com/subscribe?utm_campaign=vpn) (1–2 лісты на месяц)
- 💬 Далучайцеся да супольнасці [r/selfhostedstack](https://www.reddit.com/r/selfhostedstack/), каб удзельнічаць у абмеркаваннях
- ⭐ Пастаўце зорку рэпазіторыю, калі ён вам карысны — так іншыя хутчэй яго знойдуць

## Далейшыя крокі

Пасля ўсталявання можна зноў запусціць скрыпт, каб кіраваць карыстальнікамі або выдаліць OpenVPN.

Наладзьце свой камп’ютар або іншую прыладу на выкарыстанне VPN. Глядзіце:

**[Налада кліентаў OpenVPN](docs/clients-be.md)**

**Прачытайце [📘 кнігу пра VPN](docs/vpn-book.md), каб атрымаць доступ да [дадатковых матэрыялаў](https://ko-fi.com/post/Support-this-project-and-get-access-to-supporter-o-O5O7FVF8J).**

Карыстайцеся ўласным VPN з задавальненнем! :sparkles::tada::rocket::sparkles:

## Падзякі

Гэты скрыпт заснаваны на выдатнай працы [Nyr і ўдзельнікаў праекта](https://github.com/Nyr/openvpn-install), з паляпшэннямі і зменамі для сумяшчальнасці з праектам [Setup IPsec VPN](https://github.com/hwdsl2/setup-ipsec-vpn).

<details>
<summary>
Спіс паляпшэнняў у параўнанні з Nyr/openvpn-install.
</summary>

- Палепшана сумяшчальнасць з Setup IPsec VPN
- Павышана надзейнасць скрыпта, палепшаны ўвод і вывад
- Падтрымка аўтаматычнага ўсталявання з прадвызначанымі або ўласнымі параметрамі
- Падтрымка DNS-імя ў якасці адраса сервера
- Дададзена падтрымка openSUSE Linux
- Дададзена падтрымка Amazon Linux 2023
- Падтрымка экспарту канфігурацыі для існага VPN-кліента
- Магчымасць паказаць спіс існых VPN-кліентаў
- Падтрымка ўласных DNS-сервераў для VPN-кліентаў
- Падтрымка параметраў каманднага радка для кіравання VPN-кліентамі
- Аптымізацыя налад `sysctl` для павышэння прадукцыйнасці VPN
- Палепшана стварэнне файлаў канфігурацыі кліента пры выкарыстанні `sudo`

...і шмат іншага!
</details>

## Ліцэнзія

MIT
