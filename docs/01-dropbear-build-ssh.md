# Compilazione statica di Dropbear `2026.95` e hardening SSH

Questa guida spiega come compilare un binario statico `dropbearmulti` (`arm/v7`) tramite Docker, configurare l'accesso con chiave pubblica `ed25519` su Netgear MR5200 e disabilitare l'autenticazione con password.

---

## 1. Compilazione di `dropbearmulti` con Docker

### Prerequisiti sull'host di compilazione
* Docker installato.
* Su host `x86_64` Linux, assicurati che l'emulazione `binfmt`/QEMU per `linux/arm/v7` sia attiva (es. `docker run --privileged --rm tonistiigi/binfmt --install arm` se non già configurata).

### Build ed estrazione del binario

Spostati nella cartella `dropbear/` ed esegui:

```sh
cd dropbear
docker build --platform linux/arm/v7 -t dropbear-static .
docker create --name temp-dropbear dropbear-static
docker cp temp-dropbear:/dropbear-2026.95/dropbearmulti ./dropbearmulti
docker rm temp-dropbear
```

Verifica architettura e collegamento statico del binario prodotto:

```sh
file ./dropbearmulti
ls -lh ./dropbearmulti
```

### Scelte di compilazione nel `Dockerfile`
* **`MULTI=1 STATIC=1`** con **`LDFLAGS="-static"`**: genera un unico eseguibile statico indipendente dalle librerie di sistema del router, contenente `dropbear`, `scp` e `dropbearkey`.
* **`-Os` + `strip dropbearmulti`**: riduce al minimo l'ingombro, essenziale su `ubi0:rootfs` dove lo spazio libero è attorno a `3.7M`.
* **`-DDROPBEAR_SVR_PASSWORD_AUTH=1`**: mantiene il supporto al login con password compilato nel binario durante la configurazione iniziale; la disattivazione avviene poi a runtime tramite il flag `-s` in `dropbear.service`.
* **`--disable-zlib --disable-syslog --disable-lastlog`**: riduce dipendenze e dimensione del binario.

---

## 2. Installazione sul MR5200

Prima di copiare file su flash, controlla lo spazio disponibile su `/`:

```sh
df -h /
```

Copia `dropbearmulti` sul dispositivo (ad esempio in `/usr/bin/dropbearmulti`), imposta i permessi di esecuzione, crea i symlink per gli applet e installa `dropbear.service` in `/etc/systemd/system/dropbear.service`:

```sh
chmod 755 /usr/bin/dropbearmulti
ln -sf /usr/bin/dropbearmulti /usr/bin/dropbear
ln -sf /usr/bin/dropbearmulti /usr/bin/scp
ln -sf /usr/bin/dropbearmulti /usr/bin/dropbearkey

systemctl daemon-reload
systemctl enable --now dropbear
```

Verifica versione e stato del servizio:

```sh
dropbear -V
systemctl is-active dropbear
systemctl cat dropbear
```

Output atteso: `Dropbear v2026.95` e stato `active`.

---

## 3. Configurazione dell'autenticazione tramite chiave pubblica

### Controlli preliminari sul router
Dropbear legge la home di `root` da `/etc/passwd` (non dalla sola variabile `$HOME`) e rifiuta le chiavi se i permessi delle directory sono troppo permissivi.

```sh
grep '^root:' /etc/passwd
# Atteso: root:x:0:0:root:/home/root:/bin/sh

df -h /home/root
# Atteso: ubi0:rootfs (persistente al riavvio, NON tmpfs)

ls -ld /home/root /etc/dropbear
```

> **Attenzione a `/etc/dropbear`:** sul firmware `NTGX55_12.04.17.00` la directory `/etc/dropbear` ha permessi `drwxrwxrwx`. **Non** posizionare `authorized_keys` in `/etc/dropbear`; usa `/home/root/.ssh/authorized_keys` (`/home/root` ha permessi `drwx------`).

### Aggiunta della prima chiave (es. cellulare)

1. Genera una chiave `ed25519` direttamente sul cellulare (in Termux: `ssh-keygen -t ed25519 -C "cellulare"` e `cat ~/.ssh/id_ed25519.pub`, oppure tramite app SSH come Termius, ConnectBot, JuiceSSH, Blink, iSH) e copia la sola riga **pubblica**.
2. Sul router crea `/home/root/.ssh/authorized_keys` con permessi rigorosi:

```sh
mkdir -p /home/root/.ssh
chmod 700 /home/root/.ssh
touch /home/root/.ssh/authorized_keys
chmod 600 /home/root/.ssh/authorized_keys
printf '%s\n' 'INCOLLA_QUI_LA_CHIAVE_PUBBLICA' >> /home/root/.ssh/authorized_keys
sync
wc -l /home/root/.ssh/authorized_keys
ls -la /home/root/.ssh
```

3. Testa l'accesso dal cellulare mantenendo aperta la sessione SSH dal PC.

### Aggiunta di una seconda chiave di backup (PC)

Prima di disabilitare le password, aggiungi sempre almeno una seconda chiave funzionante (PC + cellulare).

Dal PC verifica o genera una chiave `ed25519`:

```sh
ls -la ~/.ssh/*.pub
# Se assente:
ssh-keygen -t ed25519 -C "pc-admin"
```

Aggiungi la chiave pubblica del PC preservando quelle già presenti in `authorized_keys`:

```sh
cat ~/.ssh/id_ed25519.pub | ssh root@192.168.20.254 'umask 077; { cat /home/root/.ssh/authorized_keys; printf "\n"; cat; } | grep -v "^$" > /home/root/.ssh/authorized_keys.tmp && mv /home/root/.ssh/authorized_keys.tmp /home/root/.ssh/authorized_keys && chmod 600 /home/root/.ssh/authorized_keys && sync && wc -l /home/root/.ssh/authorized_keys && ls -la /home/root/.ssh/authorized_keys'
```

Verifica che il login dal PC avvenga **esclusivamente** tramite chiave (`BatchMode=yes` impedisce il fallback alla password):

```sh
ssh -o BatchMode=yes root@192.168.20.254 'echo OK_PC'
```

Ripeti la prova di accesso anche dal cellulare prima di proseguire.

---

## 4. Disattivazione del login con password (`-s`)

> **Avvertenze critiche:**
> * Non applicare `-s` finché non hai confermato il login con chiave sia dal PC (`BatchMode=yes`) sia dal cellulare.
> * Poiché `dropbear.service` non imposta `KillMode=process`, `systemctl restart dropbear` **chiude immediatamente la sessione SSH corrente**.

### Verifica del supporto `-s` (e test facoltativo su porta `2222`)

Sul router controlla che l'opzione `-s` sia presente:

```sh
dropbear -h 2>&1 | grep -E -- '^[[:space:]]*-[sg]'
```

Test facoltativo senza toccare la porta `22`:

```sh
dropbear -R -s -p 192.168.20.254:2222 -F
```

Da un secondo terminale sul PC verifica che la password venga rifiutata e la chiave accettata, poi interrompi il demone di prova con `Ctrl+C`:

```sh
ssh -p 2222 -o PubkeyAuthentication=no root@192.168.20.254
ssh -p 2222 -o BatchMode=yes root@192.168.20.254 'echo OK'
```

### Applicazione su `dropbear.service`

Salva il backup in `/tmp` (per non occupare spazio su `ubi0:rootfs`), aggiungi `-s` e riavvia il servizio:

```sh
cp /etc/systemd/system/dropbear.service /tmp/dropbear.service.orig
sed -i 's|^ExecStart=/usr/bin/dropbear -R -p 0.0.0.0:22$|ExecStart=/usr/bin/dropbear -R -s -p 0.0.0.0:22|' /etc/systemd/system/dropbear.service
systemctl cat dropbear
systemctl daemon-reload
sync
systemctl restart dropbear
```

### Verifica finale (dal PC e dal cellulare)

```sh
# Deve restituire: Permission denied (publickey)
ssh -o PubkeyAuthentication=no root@192.168.20.254

# Deve entrare senza password e mostrare -s nel processo attivo
ssh -o BatchMode=yes root@192.168.20.254 'ps | grep "[d]ropbear"'
```

### Rollback (riattivare le password)

```sh
sed -i 's|^ExecStart=/usr/bin/dropbear -R -s -p 0.0.0.0:22$|ExecStart=/usr/bin/dropbear -R -p 0.0.0.0:22|' /etc/systemd/system/dropbear.service
systemctl daemon-reload
sync
systemctl restart dropbear
```
