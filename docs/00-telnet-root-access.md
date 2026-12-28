# Sblocco AT, accesso root via Telnet e successiva disattivazione

Questa guida raccoglie la procedura preliminare per ottenere l'accesso `root` sul **Netgear MR5200** tramite sblocco dei comandi AT (`RDENABLE` e Telnet) e i passaggi per **disattivare Telnet mantenendo attivo `RDENABLE`** una volta configurato Dropbear SSH.

> **Nota sugli indirizzi IP:** nei comandi sotto è indicato `192.168.20.254` (IP LAN usato negli esempi del repository); su firmware appena resettato l'IP predefinito è normalmente `192.168.1.1`.

## Distinzione tra porta `5510` e porta `23`

Su `NTGX55_12.04.17.00` le due porte hanno ruoli distinti (verificato su dispositivo):

| Porta TCP | Processo | Ruolo | Accesso predefinito |
| :--- | :--- | :--- | :--- |
| **`5510`** | `nc` → `/dev/smd7` | **Canale comandi AT** (non accetta comandi shell Linux) | Solo USB (`rndis0`); bloccata su `eth+` e `wlan+` da `iptables` (`physdev`) |
| **`23`** | `telnetd` | **Shell `root`** (solo quando Telnet è abilitato) | Attiva finché non si disabilitano `TELEN` e `TELNETENABLE` |

---

## Prerequisiti

* Router collegato al PC via **USB (`rndis0`)**.
* Client `telnet` (o terminale TCP/seriale) per raggiungere la porta AT `5510`.
* Copia locale dello script esterno **`sierrakeygen.py`** (con Python installato sul PC). Non includere script di terze parti o output di sblocco personali nel repository pubblico.

---

## Fase 1 — Sblocco AT e attivazione di `RDENABLE` e Telnet

Collegati via USB alla porta AT `5510`:

```sh
telnet 192.168.1.1 5510
```

*(Usa `192.168.20.254` se hai già personalizzato la subnet LAN.)*

Esegui i comandi in sequenza:

1. **Leggi il codice di sfida `OPENMEP` (15 caratteri):**
   ```text
   AT!OPENMEP?
   ```
   Annota esattamente i **15 caratteri** restituiti dal router.

2. **Genera il comando AT di sblocco sul PC:**
   Sostituisci `XXXXXXXXXXXXXXX` con il codice di 15 caratteri letto al passo 1:
   ```sh
   python ./sierrakeygen.py -m XXXXXXXXXXXXXXX -d SDX55
   ```
   *(Su alcuni sistemi potrebbe essere necessario `python3` al posto di `python`.)*

3. **Invia lo sblocco al router:**
   Incolla nella sessione AT `5510` esattamente il comando AT stampato in uscita da `sierrakeygen.py`.
   *Verifica:* il router deve rispondere `OK`.

4. **Abilita Telnet e `RDENABLE`:**
   Questi comandi vengono accettati solo dopo lo sblocco dei passi 1–3:
   ```text
   AT!TELEN=1
   AT!CUSTOM="RDENABLE", 1
   AT!CUSTOM="TELNETENABLE", 1
   ```
   *Verifica:* controlla con `AT!TELEN?` e `AT!CUSTOM?` che `TELEN`, `RDENABLE` e `TELNETENABLE` risultino tutti abilitati (`1`). *(Nota: la sintassi/documentazione di `AT!COMMAND` non è ancora stata verificata in questo repository.)*

5. **Imposta una password `CND` personalizzata e sblocca la sessione:**
   Nell'esempio seguente viene usata `"snapdrag"` come segnaposto; scegli una password personale robusta e non pubblicarla:
   ```text
   AT!SETCND="snapdrag"
   AT!ENTERCND="snapdrag"
   ```
   *(Se il router richiede autenticazione prima di accettare `AT!SETCND`, esegui prima `AT!ENTERCND` con la password corrente.)*
   *Verifica:* entrambi i comandi devono rispondere `OK`.

6. **Riavvia il router** per rendere effettive le impostazioni `AT!CUSTOM` / Telnet (es. spegnimento/accensione o `AT!RESET` via porta `5510`).

---

## Fase 2 — Accesso root via Telnet (e apertura temporanea di `5510` su Wi-Fi, opzionale)

Dopo il riavvio, collegati via USB alla **porta `23`** (default di `telnet`) per ottenere la shell `root`:

```sh
telnet 192.168.1.1
```

### Se vuoi usare la porta AT `5510` anche via Wi-Fi (temporaneo fino al reboot)

Per impostazione predefinita `iptables` scarta il traffico verso la porta `5510` proveniente da `wlan+` e `eth+`. Se hai bisogno di inviare comandi AT via Wi-Fi senza cavo USB, esegui **dalla shell `root` via USB** (non dentro la porta AT `5510`):

```sh
iptables -I INPUT -p tcp -m tcp --dport 5510 -j ACCEPT
```

* La regola vive solo in RAM: dopo ogni `reboot` sparisce e ripristina l'isolamento della porta `5510` su USB.
* Per aprire una shell `root` via Telnet (porta `23`), questa regola su `5510` non è necessaria una volta che `telnetd` è attivo.
* Una volta completata l'installazione di Dropbear (`docs/01-dropbear-build-ssh.md`), **non** mantenere aperta la porta `5510` via Wi-Fi.

---

## Fase 3 — Disattivazione di Telnet mantenendo attivo `RDENABLE`

> **Prerequisito obbligatorio:** prima di procedere, assicurati di avere già installato e testato **Dropbear SSH** con almeno una chiave funzionante (meglio due: PC + cellulare) come descritto in [`docs/01-dropbear-build-ssh.md`](01-dropbear-build-ssh.md).

Collegati al canale AT **`5510`** via USB (`telnet 192.168.20.254 5510`) oppure usa `atcli` dalla sessione SSH sul router.

1. **Sblocca la sessione AT (se necessario):**
   ```text
   AT!ENTERCND="LA_TUA_PASSWORD_CND"
   ```
   Se il modem rifiuta i comandi successivi dopo un riavvio, ripeti prima la sequenza `AT!OPENMEP?` → `sierrakeygen.py` → comando AT di sblocco della Fase 1.

2. **Disabilita soltanto Telnet lasciando invariato `RDENABLE`:**
   ```text
   AT!TELEN=0
   AT!CUSTOM="TELNETENABLE", 0
   ```
   **Non** impostare `AT!CUSTOM="RDENABLE", 0`: così facendo `RDENABLE` rimane attivo (`1`) mentre i flag che espongono Telnet vengono spenti.
   *Nota sintassi:* se il firmware non accetta lo spazio dopo la virgola, usa `AT!CUSTOM="TELNETENABLE",0`.

3. **Verifica lo stato dei flag prima di riavviare:**
   ```text
   AT!TELEN?
   AT!CUSTOM?
   ```
   *Verifica:* `AT!TELEN?` deve restituire `0`; in `AT!CUSTOM?` **deve risultare assente o `0` la voce `TELNETENABLE`**, mentre **`RDENABLE` deve continuare a comparire abilitata (`1`)**.

4. **Riavvia il dispositivo:**
   Da sessione SSH esegui `sync && reboot` (in alternativa, da canale AT `5510` usa `AT!RESET`). Il riavvio chiude definitivamente `telnetd` ed elimina anche eventuali regole `iptables` temporanee aggiunte in RAM per la porta `5510`.

5. **Verifica post-reboot (da SSH e dal PC):**
   ```sh
   ps | grep telnetd | grep -v grep
   netstat -tunap | grep ':23\b'
   iptables -S INPUT | grep 5510
   ```
   Dal PC verifica infine che la porta `23` rifiuti la connessione:
   ```sh
   telnet 192.168.20.254
   ```
   *Verifica:* `ps` e `netstat` devono restituire un output vuoto; `iptables -S INPUT | grep 5510` deve mostrare di nuovo solo le regole di `DROP` su `eth+` e `wlan+`; `telnet` deve rispondere `Connection refused`. Puoi anche ricontrollare `AT!CUSTOM?` per confermare che `RDENABLE` sia rimasto attivo (`1`).
