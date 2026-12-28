# Disattivazione persistente di telemetria e Netgear Insight

Sul firmware `NTGX55_12.04.17.00` i demoni cloud/telemetria Netgear (`xagent`, `insight-brokerd`, `insight-configd`) vengono gestiti tramite gli script in `/etc/init.d/` e fanno riferimento ai binari in `/opt/netgear/usr/bin/` e alle librerie in `/opt/netgear/usr/lib/`.

## Strategia scelta

Invece di cancellare i binari in `/opt/netgear/usr/bin/` o toccare `/opt/netgear/usr/lib/` (che potrebbero essere richiamati da altri componenti), si neutralizzano gli script in `/etc/init.d/` in modo che:
* qualunque azione diversa da `stop` (`start`, `start_wwan`, ecc.) esca subito con **`exit 0`** prima del loop `DX_READY` e dell'avvio dei demoni;
* l'azione `stop` continui a funzionare normalmente;
* la modifica sia completamente reversibile e sopravviva ai riavvii.

## 1. Neutralizzazione degli script `/etc/init.d/`

Esegui sul router:

```sh
sed -i 's@^test -f \$PROG || exit 0@case "$1" in stop) ;; *) exit 0 ;; esac # &@' /etc/init.d/xagent
sed -i 's@^test -f \$PROG || exit 0@case "$1" in stop) ;; *) exit 0 ;; esac # &@' /etc/init.d/insight-brokerd
sed -i 's@^test -f \$PROG || exit 0@case "$1" in stop) ;; *) exit 0 ;; esac # &@' /etc/init.d/insight-configd
```

Controlla la riga modificata (riga `23` in `xagent`, riga `19` in `insight-brokerd` e `insight-configd`) e verifica la sintassi di **ciascun** file separatamente:

```sh
grep -n 'exit 0' /etc/init.d/xagent /etc/init.d/insight-brokerd /etc/init.d/insight-configd
for s in xagent insight-brokerd insight-configd; do sh -n "/etc/init.d/$s" && echo "OK: $s"; done
```

> **Nota su `sh -n`:** non passare tutti e tre i file su un'unica riga (`sh -n file1 file2 file3`), perché la shell controlla solo il primo argomento e tratta gli altri come parametri posizionali.

Verifica in dry-run che gli script escano subito senza avviare nulla:

```sh
sh -x /etc/init.d/xagent start_wwan
sh -x /etc/init.d/insight-brokerd start
sh -x /etc/init.d/insight-configd start
```

Ogni comando deve terminare immediatamente con `+ exit 0`.

## 2. Riavvio e verifiche post-reboot

Salva su flash e riavvia il dispositivo (`sync && reboot`), quindi controlla lo stato dopo il boot:

```sh
ps | grep -E 'xagent|insight-|telnetd' | grep -v grep
ls -l /tmp/*xagent* /tmp/*insight* 2>/dev/null
netstat -tunap | grep -E ':443\b|:23\b'
systemctl is-active swiapp dropbear
/usr/bin/bsinfo -sn
```

### Risultati attesi (verificati su `NTGX55_12.04.17.00`)

| Controllo | Output atteso | Significato |
| :--- | :--- | :--- |
| `ps` (`xagent`, `insight-*`, `telnetd`) | Vuoto | Nessun demone cloud/Insight né Telnet in esecuzione. |
| `netstat` (`:443`, `:23`) | Vuoto | Nessuna connessione HTTPS verso il cloud Netgear e porta `23` chiusa. |
| `systemctl is-active swiapp dropbear` | `active` / `active` | Gestione base del router e SSH regolarmente attivi. |
| `/usr/bin/bsinfo -sn` | `0` | Stato di sistema integro. |
| `/tmp/xagent_control.log` | ~`208` byte, fisso | Comportamento normale (vedi sotto). |

### Nota su `/tmp/xagent_control.log`

Dopo il riavvio può comparire `/tmp/xagent_control.log` (~`208` byte) contenente due sole righe al boot:

```text
YYYY-MM-DD HH:MM:SS (PID):xagent_control.c:368	WARNING: Can't connect; errno=111 - Connection refused.
```

È del tutto normale: un helper locale prova due volte (a ~3 secondi di distanza) a contattare `xagent`, ottiene `Connection refused` perché il demone è spento e poi si ferma senza entrare in loop (la dimensione del file non cresce).

## 3. Rollback

Per ripristinare gli script allo stato originale:

```sh
for s in xagent insight-brokerd insight-configd; do
  sed -i 's@^case "\$1" in stop) ;; \*) exit 0 ;; esac # @@' "/etc/init.d/$s"
  sh -n "/etc/init.d/$s" && echo "OK: $s"
done
sync
```
