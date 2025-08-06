## Komplette Anleitung: TCP-Proxy für Remote Desktop Connection

---

## 📋 **Überblick der Architektur**

```
Internet → VPS (WireGuard Server) → TCP-Proxy → Heimnetzwerk (WG Client) → Windows VM
   ↓              ↓                      ↓              ↓                    ↓
[RDP Client] [WG Server +          [Port 3389]    [WG Client +        [Windows VM]
             TCP-Proxy]                            Router/Pi]          192.168.1.100:3389
```

**Warum TCP-Proxy statt Web-Guacamole?**

✅ Funktioniert mit allen nativen RDP-Clients (mstsc, Remmina, etc.)  
✅ Bessere Performance und geringere Latenz  
✅ Unterstützt alle RDP-Features (Dateienübertragung, Zwischenablage, etc.)  
✅ Keine zusätzliche Web-Software erforderlich  

---

# 🚀 **Teil 1: Server Setup mit wireguard_setup.sh**

## 1.1 Script herunterladen und ausführen

```bash
# Script herunterladen
wget https://raw.githubusercontent.com/CallMeTechie/wireguard.ai/main/wireguard_setup.sh
chmod +x wireguard_setup.sh

# Als root ausführen
sudo ./wireguard_setup.sh
```

## 1.2 WireGuard Server einrichten

**Menü-Navigation:**
```
Hauptmenü → Option 1 (WireGuard Server einrichten)
```

**Server-Konfiguration eingeben:**
```
VPN-Subnetz: 10.0.0.1/24          (Standard übernehmen)
WireGuard Port: 51820              (Standard übernehmen)
DNS-Server: 1.1.1.1               (Standard übernehmen)
```

**Ersten Client für Heimnetzwerk erstellen:**
```
Möchten Sie jetzt den ersten Client hinzufügen? → j

Client-Name: home-router
```

**✅ Ergebnis:** WireGuard Server läuft, erster Client "home-router" erstellt

## 1.3 TCP-Proxy für RDP einrichten

**Menü-Navigation:**
```
Hauptmenü → Option 4 (Multi-Service Reverse Proxy)
          → Option 2 (Service hinzufügen)  
          → Option 2 (TCP-Service)
```

**TCP-Service konfigurieren:**
```
Service-Name: rdp-windows-vm
Ziel-IP oder Hostname: 10.0.0.2          # WireGuard-IP des Heimnetzwerk-Clients
Ziel-Port: 3389
Lokaler Proxy-Port: 3389
```

**✅ Ergebnis:** TCP-Proxy läuft auf Server-Port 3389 → Heimnetzwerk-Client 10.0.0.2:3389

---

# 🏠 **Teil 2: Heimnetzwerk-Client einrichten**

## 2.1 System vorbereiten (Raspberry Pi empfohlen)

```bash
# System aktualisieren
sudo apt update && sudo apt upgrade -y

# WireGuard installieren
sudo apt install -y wireguard wireguard-tools socat

# IP-Forwarding aktivieren
echo 'net.ipv4.ip_forward=1' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## 2.2 WireGuard Client-Konfiguration

**Client-Config vom Server holen:**
```bash
# Auf dem Server die Client-Konfiguration anzeigen
sudo cat /etc/wireguard/clients/home-router.conf

# Konfiguration kopieren und auf Heimnetzwerk-Client einfügen
sudo nano /etc/wireguard/wg0.conf
```

**Beispiel-Konfiguration:**
```ini
[Interface]
# Name = home-router
PrivateKey = [PRIVATE_KEY_VOM_SERVER]
Address = 10.0.0.2/32
DNS = 1.1.1.1

[Peer]
PublicKey = [SERVER_PUBLIC_KEY]
PresharedKey = [PRESHARED_KEY]
Endpoint = [SERVER_IP]:51820
AllowedIPs = 0.0.0.0/0, ::/0
PersistentKeepalive = 25
```

**WireGuard starten:**
```bash
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0

# Verbindung testen
sudo wg show
ping 10.0.0.1
```

## 2.3 Port-Weiterleitung zur Windows VM

**Systemd-Service für RDP-Weiterleitung erstellen:**
```bash
sudo nano /etc/systemd/system/rdp-forward.service
```

**Service-Inhalt:**
```ini
[Unit]
Description=RDP Forward to Windows VM
After=network.target wg-quick@wg0.service
Wants=network.target

[Service]
Type=simple
ExecStart=/usr/bin/socat TCP4-LISTEN:3389,reuseaddr,fork TCP4:192.168.1.100:3389
Restart=always
RestartSec=5
User=nobody
Group=nogroup

[Install]
WantedBy=multi-user.target
```

**Service aktivieren:**
```bash
sudo systemctl daemon-reload
sudo systemctl enable rdp-forward.service
sudo systemctl start rdp-forward.service

# Status prüfen
sudo systemctl status rdp-forward.service
```

---

# 🖥️ **Teil 3: Windows VM konfigurieren**

## 3.1 Remote Desktop in Windows aktivieren

**Einstellungen → System:**
```
System → Info → Erweiterte Systemeinstellungen
→ Remote → ✅ Remotedesktop auf diesem Computer aktivieren
→ Erweiterte Einstellungen → ✅ Netzwerkauthentifizierung verwenden
```

**Windows Firewall:**
```
Windows Defender Firewall → Erweiterte Einstellungen
→ Eingehende Regeln → "Remotedesktop" alle aktivieren
```

**Benutzer berechtigen:**
```
Erweiterte Systemeinstellungen → Remote → Benutzer auswählen
→ Hinzufügen → [Gewünschten Benutzer hinzufügen]
```

## 3.2 Netzwerkkonfiguration

**Feste IP-Adresse setzen:**
```
Netzwerk- und Freigabecenter → Adaptereinstellungen ändern
→ Ethernet → Eigenschaften → IPv4-Eigenschaften

IP-Adresse: 192.168.1.100
Subnetzmaske: 255.255.255.0  
Gateway: 192.168.1.1
DNS: 192.168.1.1
```

**RDP-Port testen (lokal):**
```cmd
# Von anderem PC im Netzwerk
telnet 192.168.1.100 3389
```

---

# 📱 **Teil 4: Weitere Clients hinzufügen**

## 4.1 Laptop/Desktop-Clients erstellen

**Auf dem Server:**
```bash
sudo ./wireguard_setup.sh

# Menü-Navigation:
Hauptmenü → 3 (WireGuard verwalten)
         → 5 (Erweiterte Client-Verwaltung)  
         → 2 (Client hinzufügen)

Client-Name: laptop-windows
```

## 4.2 Windows-Client einrichten

**WireGuard für Windows installieren:**
1. Download: https://www.wireguard.com/install/
2. Installieren und starten

**Client-Config importieren:**
```bash
# Auf dem Server Config anzeigen
sudo cat /etc/wireguard/clients/laptop-windows.conf

# Oder QR-Code generieren
sudo qrencode -t ansiutf8 < /etc/wireguard/clients/laptop-windows.conf
```

**In WireGuard-App:**
```
Add Tunnel → Import from file/QR-Code
→ Konfiguration importieren
→ Activate
```

## 4.3 RDP-Verbindung herstellen

**Windows Remote Desktop Connection:**
```
Computer: [SERVER_IP]:3389
Benutzername: [Windows-VM-Benutzer]
Kennwort: [Windows-VM-Passwort]

→ Verbinden
```

**Andere RDP-Clients:**
- **macOS**: Microsoft Remote Desktop
- **Linux**: Remmina, xfreerdp
- **Android**: RD Client
- **iOS**: Microsoft Remote Desktop

---

# 🔧 **Teil 5: Script-basierte Verwaltung**

## 5.1 Service-Status überwachen

**Script-Menü verwenden:**
```bash
sudo ./wireguard_setup.sh

# Service-Status prüfen:
Hauptmenü → 4 (Multi-Service Reverse Proxy)
         → 1 (Proxy-Status anzeigen)
         
# TCP-Services auflisten:
         → 4 (Service-Liste anzeigen)
```

## 5.2 Clients verwalten

**Client-Übersicht:**
```bash
sudo ./wireguard_setup.sh

Hauptmenü → 3 (WireGuard verwalten)
         → 5 (Erweiterte Client-Verwaltung)
         → 1 (Alle Clients auflisten)
```

**Zeigt an:**
- Alle konfigurierten Clients
- IP-Adressen im VPN
- Online/Offline Status
- Public Keys (gekürzt)

## 5.3 Backup & Restore

**Backup erstellen:**
```bash
sudo ./wireguard_setup.sh

Hauptmenü → 3 (WireGuard verwalten)
         → 6 (Backup-Management)
         → 1 (Backup erstellen)
```

**Automatisches Backup:**
```bash
# Als Cron-Job einrichten
sudo crontab -e

# Täglich um 2:00 Uhr
0 2 * * * /path/to/wireguard_setup.sh --auto-backup
```

---

# 🔍 **Teil 6: Troubleshooting**

## 6.1 Verbindung testen

**Schritt-für-Schritt Diagnose:**

```bash
# 1. Server erreichbar?
ping [SERVER_IP]

# 2. WireGuard-Tunnel aktiv?
sudo wg show

# 3. Server über VPN erreichbar?
ping 10.0.0.1

# 4. Heimnetzwerk-Client erreichbar?  
ping 10.0.0.2

# 5. TCP-Proxy funktioniert?
telnet [SERVER_IP] 3389

# 6. Windows VM lokal erreichbar?
telnet 192.168.1.100 3389
```

## 6.2 Häufige Probleme

### **Problem: RDP-Verbindung schlägt fehl**
```bash
# Service-Status prüfen
sudo systemctl status tcp-proxy-rdp-windows-vm
sudo systemctl status rdp-forward

# Ports prüfen
sudo ss -tulpn | grep 3389

# Logs anschauen
sudo journalctl -u tcp-proxy-rdp-windows-vm -f
```

### **Problem: WireGuard-Verbindung bricht ab**
```bash
# MTU anpassen
sudo ip link set dev wg0 mtu 1420

# Oder in Config permanent:
echo "MTU = 1420" | sudo tee -a /etc/wireguard/wg0.conf
sudo systemctl restart wg-quick@wg0
```

### **Problem: Port 3389 bereits belegt**
```bash
# Anderen Port für TCP-Proxy verwenden
sudo ./wireguard_setup.sh

# Service bearbeiten → anderen lokalen Port wählen (z.B. 13389)
# Dann RDP-Client: [SERVER_IP]:13389
```

## 6.3 Script-Diagnose

**Test-Funktionen nutzen:**
```bash
sudo ./wireguard_setup.sh

# Proxy-Konfiguration testen:
Hauptmenü → 4 (Multi-Service Reverse Proxy)
         → 5 (Proxy-Konfiguration testen)

# WireGuard-Status:
Hauptmenü → 3 (WireGuard verwalten)
         → 1 (WireGuard-Status anzeigen)
```

---

# 🎯 **Teil 7: Zusammenfassung**

## 7.1 Was wurde eingerichtet?

### **Server (VPS):**
- ✅ WireGuard-Server auf Port 51820  
- ✅ TCP-Proxy für RDP auf Port 3389
- ✅ Client "home-router" für Heimnetzwerk

### **Heimnetzwerk:**
- ✅ WireGuard-Client (Raspberry Pi)
- ✅ Port-Weiterleitung: 3389 → Windows VM
- ✅ NAT-Routing für VPN-Verkehr

### **Windows VM:**  
- ✅ Remote Desktop aktiviert
- ✅ Feste IP: 192.168.1.100
- ✅ Firewall konfiguriert

### **Externe Clients:**
- ✅ WireGuard-Configs für Laptops/Smartphones
- ✅ RDP-Zugriff über [SERVER_IP]:3389

## 7.2 Verbindungsablauf

```mermaid
graph TD
    A[RDP Client] -->|WireGuard VPN| B[VPS Server]
    B -->|TCP-Proxy Port 3389| C[Heimnetzwerk Client 10.0.0.2]  
    C -->|Port-Weiterleitung| D[Windows VM 192.168.1.100:3389]
```

## 7.3 Vorteile dieser Lösung

**Sicherheit:**
- 🔒 Verschlüsselter WireGuard-Tunnel
- 🔒 Keine direkten Ports zum Internet
- 🔒 Authentifizierung über WG-Keys

**Performance:**  
- ⚡ Nativer RDP-Client (keine Web-Latenz)
- ⚡ Optimierte WireGuard-Performance
- ⚡ Direkte TCP-Verbindung

**Wartung:**
- 🛠️ Script-basierte Verwaltung
- 🛠️ Automatische Backups
- 🛠️ Einfache Client-Verwaltung

## 7.4 Nächste Schritte

**Sicherheit erhöhen:**
```bash
# Fail2ban installieren
sudo apt install fail2ban

# SSH-Key-Auth aktivieren  
sudo nano /etc/ssh/sshd_config
# PasswordAuthentication no

# Firewall-Regeln verfeinern
sudo ufw status verbose
```

**Monitoring einrichten:**
```bash
# vnStat für Traffic-Überwachung
sudo apt install vnstat
vnstat -i wg0

# Log-Rotation
sudo logrotate /etc/logrotate.conf
```

**Weitere Services hinzufügen:**
```bash
sudo ./wireguard_setup.sh

# Weitere TCP-Services (SSH, Database, etc.)
Hauptmenü → 4 → 2 → 2 (TCP-Service)

# Web-Services mit SSL
Hauptmenü → 4 → 2 → 1 (Web-Service)
```

---

## 🎉 **Fertig!** 

Sie können jetzt sicher von überall auf Ihre Windows VM zugreifen:

**Von Windows:** `mstsc` → `[SERVER-IP]:3389`  
**Von Mac:** Microsoft Remote Desktop → `[SERVER-IP]:3389`  
**Von Linux:** `remmina` oder `xfreerdp /v:[SERVER-IP]:3389`  
**Von Mobilgerät:** RD Client mit VPN-Verbindung

Die komplette Infrastruktur wird durch das `wireguard_setup.sh` Script verwaltet und kann jederzeit erweitert oder angepasst werden!
