# Interfaccia comandi AT e mapping `/dev/smd*`

Sul Netgear MR5200 la porta TCP `5510` espone i comandi AT del modem tramite un'istanza di `nc` (Netcat) collegata direttamente a un device seriale Qualcomm SMD.

## Identificazione del canale AT (`/dev/smd7`)

Senza dipendere da `lsof` o `fuser`, si risale al canale direttamente tramite `/proc`:

```sh
netstat -tulnp | grep 5510
# Esempio: tcp 0 0 192.168.20.254:5510 0.0.0.0:* LISTEN <PID>/nc

tr '\0' ' ' < /proc/<PID>/cmdline; echo
# Output: nc -l 192.168.20.254:5510

ls -l /proc/<PID>/fd/
```

Output osservato sul dispositivo:

```text
lr-x------ 1 root root 64 ... 0 -> /dev/smd7
l-wx------ 1 root root 64 ... 1 -> /dev/smd7
lrwx------ 1 root root 64 ... 2 -> /dev/null
lrwx------ 1 root root 64 ... 3 -> socket:[...]
```

Il processo `nc` collega bidirezionalmente `192.168.20.254:5510` a **`/dev/smd7`** (`fd 0` in lettura, `fd 1` in scrittura).

## Nodi `/dev/smd*` presenti sul sistema

| Device | Permessi | Owner:Group | Major,Minor | Ruolo |
| :--- | :--- | :--- | :--- | :--- |
| `/dev/smd7` | `crw-------` | `radio:radio` | `239, 4` | **Canale AT** collegato a TCP `5510` (`nc`) |
| `/dev/smd8` | `crw-rw-r--` | `radio:radio` | `239, 5` | Altro canale modem (non testare alla cieca) |
| `/dev/smd11` | `crw-------` | `root:root` | `239, 6` | Altro canale modem |
| `/dev/smd21` | `crw-------` | `root:root` | `239, 7` | Altro canale modem |
| `/dev/smd22` | `crw-------` | `root:root` | `239, 8` | Altro canale modem |
| `/dev/smdcntl0` | `crw-r-----` | `radio:radio` | `239, 1` | Canale controllo Qualcomm |
| `/dev/smdcntl1` | `crw-r-----` | `radio:radio` | `239, 2` | Canale controllo Qualcomm |
| `/dev/smdcntl8` | `crw-------` | `radio:radio` | `239, 3` | Canale controllo Qualcomm |

Per verificare in sola lettura quali altri processi tengono aperti i nodi SMD:

```sh
ls -l /proc/[0-9]*/fd/* 2>/dev/null | grep '/dev/smd'
```

## Precauzioni d'uso

* **Non accedere direttamente a `/dev/smd7` finché `nc` è attivo:** leggere o scrivere con `cat` / `printf` su `/dev/smd7` in parallelo a `nc` crea contesa sullo stesso canale seriale, troncando o perdendo le risposte AT.
* **Non inviare comandi AT alla cieca sugli altri `/dev/smd*`:** molti trasportano canali binari o di controllo modem e possono far cadere la connessione dati o bloccare il dispositivo fino al riavvio.
* **Modalità consigliate per inviare comandi AT:**
  * da PC collegato via USB (`rndis0`): `telnet 192.168.20.254 5510` (es. `ATI`);
  * da shell SSH sul router: `atcli <COMANDO>` (es. `atcli at+cfun=0` / `atcli at+cfun=1`).
