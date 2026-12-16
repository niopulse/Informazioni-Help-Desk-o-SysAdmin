# 🛠️ Help Desk & SysAdmin CLI Field Guide

Una guida pratica e un prontuario di riferimento per **Help Desk (1° e 2° livello)** e **System Administrator**. Contiene le procedure di diagnosi, la gestione delle risorse, le integrazioni con piattaforme ITSM (ServiceNow) e i comandi CLI fondamentali per ambienti **Windows** e **Linux**.

---

## 📌 Indice
- [Workflow ITSM & ServiceNow](#-workflow-itsm--servicenow)
- [Diagnostica di Rete e Connettività](#-diagnostica-di-rete-e-connettività)
- [Porte Aperte e Verifiche Servizi](#-porte-aperte-e-verifiche-servizi)
- [Gestione Processi e Risorse](#-gestione-processi-e-risorse)
- [Utility di Sistema, Log e Policy](#-utility-di-sistema-log-e-policy)
- [Informazioni di Sistema e Account](#-informazioni-di-sistema-e-account)
- [Scripting di Ripristino Rapido](#-scripting-di-ripristino-rapido)

---

## 📑 Workflow ITSM & ServiceNow

Un operatore Help Desk o SysAdmin interagisce con la piattaforma ITSM per gestire l'intero ciclo di vita delle richieste e dei problemi.

### Viste Principali in ServiceNow
- **Service Operations Workspace (SOW):** Interfaccia a schede ideale per Help Desk per la gestione simultanea di *Incident* e *Service Request*.
- **Platform Native UI (Classic UI):** Vista classica a navigazione laterale usata dai SysAdmin per accedere a *Change Management*, *CMDB*, tabelle di sistema e *System Logs*.

### Tipologie di Record
1. **Incident (INC):** Interruzione o riduzione della qualità di un servizio IT (es. stampante non raggiungibile, server down).
2. **Service Request (RITM):** Richiesta standard da parte di un utente (es. nuovo monitor, sblocco utenza, richiesta licenza).
3. **Change Request (CHG):** Modifica pianificata all'infrastruttura (es. manutenzione server, patch di sicurezza, aggiornamento firewall).
4. **Problem (PRB):** Indagine sulla causa radice di uno o più Incident ricorrenti.

---

## 🌐 Diagnostica di Rete e Connettività

Controlli di prima linea per isolare problemi di IP, risoluzione nomi DNS e percorsi di instradamento.

| Obiettivo | Windows (CMD / PowerShell) | Linux (Bash) | Spiegazione |
| :--- | :--- | :--- | :--- |
| **Configurazione IP** | `ipconfig /all` | `ip a` *(o `ifconfig`)* | Mostra schede di rete, indirizzi IPv4/IPv6, Gateway e server DNS. |
| **Svuotamento cache DNS** | `ipconfig /flushdns` | `sudo resolvectl flush-caches` | Pulisce la cache DNS locale se un hostname punta a un IP obsoleto. |
| **Rinnovo Lease DHCP** | `ipconfig /release`<br>`ipconfig /renew` | `sudo networkctl renew <interfaccia>` *(systemd-networkd)* | Rilascia l'IP corrente e ne richiede uno nuovo al server DHCP. Su sistemi con NetworkManager si riavvia la connessione da `nmcli`; `dhclient` è ormai poco presente. |
| **Test Raggiungibilità** | `ping 8.8.8.8` | `ping -c 4 8.8.8.8` | Invia pacchetti ICMP per verificare se un host risponde in rete. |
| **Risoluzione Nomi (DNS)**| `nslookup google.com` | `dig google.com` | Interroga il server DNS per verificare a quale IP corrisponde un dominio. |
| **Tracciamento Percorso** | `tracert 1.1.1.1` | `traceroute 1.1.1.1` | Identifica i router (hop) attraversati dai pacchetti prima di raggiungere la destinazione. |

---

## 🔌 Porte Aperte e Verifiche Servizi

Verifica se un servizio remoto o locale (es. RDP, SSH, HTTP) è attivo e raggiungibile attraverso il firewall.

### Windows (PowerShell)
```powershell
# Test di raggiungibilità di una porta specifica su un host remoto (es. RDP port 3389)
Test-NetConnection -ComputerName 192.168.1.50 -Port 3389

# Mostra tutte le connessioni attive e le porte in ascolto con il PID del processo
netstat -ano | findstr "LISTENING"
```

### Linux (Bash)
```bash
# Verifica se una porta remota è aperta (es. SSH port 22)
nc -zv 192.168.1.50 22

# Elenco completo delle porte TCP/UDP in ascolto con i relativi processi
sudo ss -tulpn
```

---

## ⚙️ Gestione Processi e Risorse

Isolamento e chiusura forzata dei processi bloccati che consumano CPU o memoria eccessiva.

### Windows
```cmd
:: Elenca tutti i processi attivi filtrando per nome
tasklist | findstr /i "outlook"

:: Chiusura forzata di un processo per nome
taskkill /IM outlook.exe /F

:: Chiusura forzata di un processo tramite Process ID (PID)
taskkill /PID 4321 /F
```

### Linux
```bash
# Monitoraggio risorse interattivo in tempo reale
top
# o versione avanzata: htop

# Trova il PID di un processo specifico (pgrep evita di catturare il grep stesso)
pgrep -a firefox

# Chiusura controllata tramite PID (SIGTERM): da provare sempre per prima
kill 4321

# Chiusura forzata (SIGKILL) solo se il processo non risponde
kill -9 4321

# Chiusura per nome processo (invia SIGTERM; con -9 diventa forzata)
killall firefox
```

---

## 🛡️ Utility di Sistema, Log e Policy

Gestione delle Group Policy in ambienti Active Directory, verifica dell'integrità del sistema e analisi dei log di errore.

### Windows
```cmd
:: Forza l'aggiornamento immediato delle Group Policy (GPO) dal Dominio
gpupdate /force

:: Genera un report dettagliato sulle policy applicate all'utente e alla macchina
gpresult /r

:: Riparazione dell'immagine di sistema e poi scansione dei file danneggiati
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow

:: Apertura rapida dell'interfaccia Event Viewer per la consultazione dei log
eventvwr
```

### Linux
```bash
# Lettura dei log di sistema in tempo reale (follow)
sudo journalctl -f

# Filtro log per uno specifico servizio (es. NetworkManager)
sudo journalctl -u NetworkManager -e

# Log dell'avvio corrente (-b -1 = avvio precedente, utile dopo un crash)
sudo journalctl -b
```

---

## 👤 Informazioni di Sistema e Account

Raccolta dati sulla macchina e sugli account utente per il triage di assistenza.

### Windows
```cmd
:: Mostra il nome dell'elaboratore
hostname

:: Utente correntemente connesso
whoami

:: Informazioni dettagliate sull'hardware, versione Windows e Hotfix/Patch installate
systeminfo

:: Controlla lo stato di un account nel Dominio Active Directory (es. bloccato/attivo; richiede PC unito al dominio)
net user m.rossi /domain
```

### Linux
```bash
# Info sul Kernel e sull'architettura
uname -a

# Dettagli del processore e risorse di memoria
lscpu
free -h

# Dettagli utente, UID, GID e gruppi di appartenenza
id $USER
```

---

## 🚀 Scripting di Ripristino Rapido

### Script `.bat` per Windows (Reset Rete Automatizzato)
Salvare come `reset_network.bat` ed eseguire come Amministratore per risolvere problemi comuni di connettività. Attenzione: durante il reset la connessione cade, quindi avvisa l'utente e chiudi eventuali VPN/sessioni remote prima di lanciarlo:

```cmd
@echo off
echo [*] Svuotamento della cache DNS...
ipconfig /flushdns
echo [*] Rilascio IP corrente...
ipconfig /release
echo [*] Richiesta nuovo IP via DHCP...
ipconfig /renew
echo [*] Ripristino completato!
pause
```

### Script `.sh` per Linux (Diagnosi Rapida di Rete)
Salvare come `net_diag.sh`, dare i permessi di esecuzione (`chmod +x net_diag.sh`) ed eseguire:

```bash
#!/bin/bash
echo "=== INTERFACCE DI RETE ==="
ip -br a
echo ""
echo "=== TABELLA DI ROUTING ==="
ip route
echo ""
echo "=== TEST CONNETTORE INTERNET (8.8.8.8) ==="
ping -c 3 8.8.8.8
```

---
*Prontuario rapido per Help Desk e System Administrator.*

---

## ✅ Checklist di Triage (prima di escalare)

1. **Chi e dove:** utente, macchina, sede/rete. Il problema è solo suo o di più utenti?
2. **Cosa e da quando:** sintomo preciso, messaggio di errore esatto, da quando succede e cosa è cambiato prima (aggiornamenti, spostamenti, nuove periferiche).
3. **Prove rapide:** riavvio dell'applicazione/macchina, cavo/Wi-Fi, altro utente o altra postazione per isolare se è la macchina o l'account.
4. **Impatto e urgenza:** quanti utenti fermi e quanto è critico il servizio: da qui nascono Impact, Urgency e quindi la Priority del ticket.
5. **Documenta:** scrivi nel ticket cosa hai provato e con che esito (Work Notes), così chi prende in carico dopo di te non ripete gli stessi test.

### Porte comuni da ricordare
| Porta | Servizio |
| :--- | :--- |
| 22 | SSH |
| 53 | DNS |
| 80 / 443 | HTTP / HTTPS |
| 389 / 636 | LDAP / LDAPS (Active Directory) |
| 445 | SMB (condivisioni Windows) |
| 3389 | RDP (Desktop Remoto) |

Ricorda: se `ping 8.8.8.8` risponde ma i siti non si aprono, la rete c'è e il problema è quasi certamente il DNS.
