# Netgear M5 MR5200 — Hardening, Dropbear statico e note tecniche

Raccolta di procedure, configurazioni e note operative per mettere in sicurezza l'hotspot/router 5G **Netgear M5 MR5200** (`MR5200-100EUS`, hostname `sdxprairie`).

> **Disclaimer:** Tutte le operazioni richiedono accesso `root` sul dispositivo e modificano file di sistema su flash (`ubi0:rootfs`). Esegui sempre verifiche prima di riavviare servizi critici: un errore può rendere irraggiungibile SSH o compromettere il boot.

## Target testato

| Parametro | Valore |
| :--- | :--- |
| **Modello** | Netgear MR5200 (`MR5200-100EUS`) |
| **Firmware** | `NTGX55_12.04.17.00` |
| **Architettura** | `linux/arm/v7` (`sdxprairie`) |
| **Init / Userland** | `systemd` + BusyBox (`/bin/sh`, senza `curl`) |
| **SSH Server** | `Dropbear v2026.95` (compilato staticamente via Docker) |
| **Root filesystem** | `ubi0:rootfs` (`100.0M` totali, circa `96%` occupati / `~3.7M` liberi) |

## Contenuto del repository

1. **[Compilazione statica di Dropbear e autenticazione SSH a chiavi](docs/01-dropbear-build-ssh.md)**
   Compilazione cross-architettura (`arm/v7`) di `dropbearmulti` (`dropbear`, `scp`, `dropbearkey`), configurazione del servizio `systemd`, chiavi pubbliche `ed25519` e disattivazione del login con password (`-s`).
2. **[Disattivazione persistente di telemetria e Netgear Insight](docs/02-disable-telemetry-insight.md)**
   Neutralizzazione reversibile di `xagent`, `insight-brokerd` e `insight-configd` tramite `/etc/init.d/`, verifica post-reboot e rollback.
3. **[Audit firewall IPv4 (`iptables`) e IPv6 (`ip6tables`)](docs/03-firewall-ipv4-ipv6.md)**
   Topologia di rete (`bridge0`, `rmnet_data0`), verifica isolamento `PHYSDEV` della porta AT `5510` su USB (`rndis0`) e gestione del profilo APN dual-stack IPv4+IPv6.
4. **[Interfaccia AT e mapping `/dev/smd*`](docs/04-at-interface-smd.md)**
   Identificazione del device seriale associato alla porta TCP `5510` (`/dev/smd7`) e precauzioni d'uso con `atcli`.

## Avvertenze fondamentali

* **Spazio limitato su `ubi0:rootfs` (`~3.7M` liberi):** non salvare backup, binari temporanei o log pesanti in `/` o `/home/root`; usa `/tmp` (RAM) oppure copia i backup sul PC via `scp`.
* **Aggiornamenti firmware:** un futuro aggiornamento OTA o manuale ripristina verosimilmente sia `/etc/init.d/{xagent,insight-brokerd,insight-configd}` sia `/etc/systemd/system/dropbear.service`.
* **Indirizzi di esempio:** nelle guide `192.168.20.254` è usato come IP LAN di esempio del router; sostituiscilo con l'indirizzo configurato sul tuo MR5200.

# Credits

https://0l.de/blog/2022/06/netgear-m5-root-access/#detailed-steps
