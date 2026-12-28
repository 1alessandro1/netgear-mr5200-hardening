# Audit firewall IPv4 (`iptables`) e IPv6 (`ip6tables`)

## 1. Topologia delle interfacce

Sul Netgear MR5200 (`NTGX55_12.04.17.00`) le interfacce locali sono raggruppate in `bridge0`:

| Interfaccia | Ruolo | Note |
| :--- | :--- | :--- |
| `bridge0` | Bridge LAN (`192.168.20.254/24`) | Aggrega `eth0`, `rndis0`, `wlan0`, `wlan1` |
| `eth0` | Porta Ethernet | Membro di `bridge0` |
| `rndis0` | Collegamento USB | Membro di `bridge0` (`169.254.3.1/24`) |
| `wlan0`, `wlan1` | Radio Wi-Fi 2.4 / 5 GHz | Membri di `bridge0` (`169.254.1.1/24`, `169.254.2.1/24`) |
| `rmnet_data0@rmnet_ipa0` | Interfaccia dati cellulare attiva | `rmnet_data1`–`rmnet_data5` in stato `DOWN` |

## 2. Porte in ascolto sul router

Servizi attivi osservati con `netstat -tulnp` dopo la disattivazione di Telnet e Insight:

| Proto | Indirizzo locale | Processo | Esposizione e protezione |
| :--- | :--- | :--- | :--- |
| TCP | `127.0.0.1:5037` | `adbd` | Solo loopback |
| TCP | `0.0.0.0:80` | `NetgearWebApp` | Bloccata su `rmnet+`/`rmnet_data0` (IPv4); Web UI e app locale |
| TCP | `0.0.0.0:22` | `dropbear` | Bloccata su `rmnet+` (IPv4); aperta in LAN/Wi-Fi (proteggere con `-s`) |
| TCP | `192.168.20.254:5510` | `nc` | Comandi AT (`/dev/smd7`); bloccata su `eth+` e `wlan+` via `physdev` |
| TCP | `192.168.20.254:7777` | `qmi_ip_multicl` | Rifiutata ovunque (`REJECT --reject-with tcp-reset`) |
| TCP/UDP | `127.0.0.1:53`, `192.168.20.254:53`, `fe80::...:53` | `dnsmasq` | DNS locale |
| UDP | `0.0.0.0:67`, `:::547` | `dnsmasq` | DHCPv4 e DHCPv6 (con APN dual-stack) |
| UDP | `0.0.0.0:137` | `swiapp` | NetBIOS/discovery |

---

## 3. Firewall IPv4 (`iptables`)

Le regole predefinite in `INPUT` (policy `ACCEPT`) includono:

```text
-A INPUT -p tcp -m tcp --dport 7777 -j REJECT --reject-with tcp-reset
-A INPUT -i rmnet_data0 -p tcp -m tcp --dport 80 -j DROP
-A INPUT -i rmnet+ -m state --state INVALID,NEW -j DROP
-A INPUT -p tcp -m tcp --dport 5511 -m physdev --physdev-in eth+ -j DROP
-A INPUT -p tcp -m tcp --dport 5511 -m physdev --physdev-in wlan+ -j DROP
-A INPUT -p tcp -m tcp --dport 5510 -m physdev --physdev-in eth+ -j DROP
-A INPUT -p tcp -m tcp --dport 5510 -m physdev --physdev-in wlan+ -j DROP
```

Seguono le regole `ACCEPT` per le porte UDP consentite (`53`, `67:68`, `80`, `123`, `135:139`, `1900`, `5351`) e un `-A INPUT -p udp -j DROP` finale.

### Verifica effettiva dell'isolamento della porta `5510` su USB

Le regole `physdev` funzionano solo se il traffico del bridge attraversa `iptables`:

```sh
cat /proc/sys/net/bridge/bridge-nf-call-iptables
# Atteso: 1

iptables -nvL INPUT
```

Con `bridge-nf-call-iptables = 1`, i tentativi verso `192.168.20.254:5510` da Wi-Fi (`wlan+`) o Ethernet (`eth+`) vengono scartati silenziosamente (`DROP`, incrementando il contatore `pkts`), lasciando `5510` raggiungibile solo via USB (`rndis0`).

---

## 4. Firewall IPv6 (`ip6tables`) con APN dual-stack (IPv4 + IPv6)

> **Attenzione — Lacuna di sicurezza osservata con IPv6 attivo:**
> Abilitando un profilo APN **IPv4 + IPv6** (es. seguito da `atcli at+cfun=0` e `atcli at+cfun=1`), l'interfaccia `rmnet_data0` riceve un indirizzo IPv6 globale pubblico (es. `2001:db8:abcd:1234::.../64`) e `ip -6 route` instrada l'intera `/64` su `bridge0`.
> Tuttavia, sul firmware `NTGX55_12.04.17.00`:
> * `ip6tables -S INPUT` ha policy `ACCEPT` e **non contiene** la regola `-i rmnet+ -m state --state INVALID,NEW -j DROP`;
> * `ip6tables -S FORWARD` ha policy `ACCEPT` e **non filtra** le nuove connessioni in ingresso da `rmnet+` verso i client LAN (`bridge0`);
> * il firmware modifica dinamicamente `ip6tables` quando il modem si riconnette (`at+cfun=0`/`1`).

### Audit rapido IPv6

```sh
ip -6 addr show rmnet_data0
ip -6 route
ip6tables -S INPUT
ip6tables -S FORWARD
```

### Regole temporanee proposte (solo in RAM, da testare)

Per proteggere subito sia il router (`INPUT`) sia i dispositivi collegati (`FORWARD`) senza interrompere Neighbor Discovery, Router Advertisement e Path MTU Discovery (ICMPv6 tipi `2`, `134`, `135`, `136`):

```sh
# Protezione INPUT su rmnet+
ip6tables -I INPUT 1 -i rmnet+ -m state --state INVALID,NEW -j DROP
ip6tables -I INPUT 1 -i rmnet+ -p ipv6-icmp --icmpv6-type 136 -j ACCEPT
ip6tables -I INPUT 1 -i rmnet+ -p ipv6-icmp --icmpv6-type 135 -j ACCEPT
ip6tables -I INPUT 1 -i rmnet+ -p ipv6-icmp --icmpv6-type 134 -j ACCEPT
ip6tables -I INPUT 1 -i rmnet+ -p ipv6-icmp --icmpv6-type 2 -j ACCEPT

# Protezione FORWARD su rmnet+ verso i client LAN
ip6tables -I FORWARD 1 -i rmnet+ -m state --state INVALID,NEW -j DROP
ip6tables -I FORWARD 1 -i rmnet+ -p ipv6-icmp --icmpv6-type 2 -j ACCEPT
```

Verifica l'ordine delle regole e la connettività (`curl` non è installato sul firmware):

```sh
ip6tables -nvL INPUT --line-numbers | head -n 10
ip6tables -nvL FORWARD --line-numbers | head -n 10
iptables -S INPUT | grep rmnet
ping6 -c 3 2606:4700:4700::1111
```

### Note operative su IPv6
* Le regole sopra sono **temporanee** (si azzerano al `reboot` o quando il modem riscrive le chain). Per renderle persistenti occorre prima individuare quale script o demone (`swiapp`/`netmgrd`) rigenera `ip6tables`:
  ```sh
  grep -rnE '1440|TCPMSS|physdev-in|rmnet\+' /etc /opt/netgear/etc 2>/dev/null
  ```
* Se IPv6 pubblico non è necessario, riportare l'APN a **solo IPv4** elimina completamente la superficie di esposizione IPv6 su `rmnet_data0` e `bridge0`.
