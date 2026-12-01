# Standortvernetzung mit Static Routing und DHCP

## Projektbeschreibung
In diesem Projekt habe ich in Cisco Packet Tracer eine einfache Standortvernetzung zwischen zwei getrennten Netzwerken (Verwaltung und IT) aufgebaut. 

Die beiden Netzwerke sind über zwei Router und ein Transfernetz miteinander verbunden. Damit die Computer aus beiden Bereichen miteinander kommunizieren können, habe ich statisches Routing (Static Routing) konfiguriert. Außerdem gibt es einen zentralen DHCP-Server im IT-Netzwerk, der über **DHCP-Relay (ip helper-address)** auch die Geräte im Verwaltungsnetzwerk automatisch mit IP-Adressen versorgt.

---

## Netzwerk-Topologie

![Netzwerk-Topologie](screenshots/topologie.png)

---

## Verwendete Geräte
* 2x Router: Cisco 2911 (R-VERWALTUNG, R-IT)
* 2x Switches: Cisco 2960 (SW-VERWALTUNG, SW-IT)
* 4x PCs: PC-VW-1, PC-VW-2, PC-IT-1, PC-IT-2
* 1x Server: SRV-DHCP (Zentraler DHCP-Server)

---

## IP-Adressplan

| Bereich / Netz | Netzwerkadresse | Gateway / Interface | Geräte |
| :--- | :--- | :--- | :--- |
| VERWALTUNG | 192.168.10.0/24 | 192.168.10.1 (R-VERWALTUNG, Gig0/0) | PC-VW-1, PC-VW-2 (via DHCP) |
| IT | 192.168.20.0/24 | 192.168.20.1 (R-IT, Gig0/0) | PC-IT-1, PC-IT-2 (via DHCP), SRV-DHCP (192.168.20.2) |
| Transfernetz | 192.168.30.0/24 | 192.168.30.2 (R-VERWALTUNG, Gig0/1) <br> 192.168.30.1 (R-IT, Gig0/1) | Verbindung zwischen beiden Routern |

---

## Wichtige Konfigurationen

### 1. Router R-VERWALTUNG
Hier wurden die Schnittstellen eingerichtet, die statische Route zum IT-Netzwerk gesetzt und der DHCP-Relay aktiviert:

interface g0/0
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.20.2
 no shutdown

interface g0/1
 ip address 192.168.30.2 255.255.255.0
 no shutdown

ip route 192.168.20.0 255.255.255.0 192.168.30.1
### 2. Router R-IT
Hier wurden die Schnittstellen eingerichtet und die statische Route zum Verwaltungsnetzwerk gesetzt:

interface g0/0
 ip address 192.168.20.1 255.255.255.0
 no shutdown

interface g0/1
 ip address 192.168.30.1 255.255.255.0
 no shutdown

ip route 192.168.10.0 255.255.255.0 192.168.30.2
### 3. Zentraler DHCP-Server (SRV-DHCP)
Der Server hat die feste IP-Adresse 192.168.20.2 (Default Gateway: 192.168.20.1) und verteilt IP-Adressen über zwei Pools:
* **verwaltungPool:** Start-IP 192.168.10.10, Subnet Mask 255.255.255.0, Gateway 192.168.10.1
* **serverPool (IT):** Start-IP 192.168.20.10, Subnet Mask 255.255.255.0, Gateway 192.168.20.1

![DHCP-Konfiguration](screenshots/dhcp-config.png)

---

## Tests und Ergebnisse

### Routing-Tabelle (show ip route)
Die statische Route (S) ist auf dem Router aktiv und zeigt auf den anderen Router (192.168.30.1):

![Routing-Tabelle](screenshots/routing-table.png)

### DHCP- und Ping-Test
Alle Clients erhalten automatisch eine richtige IP-Adresse aus ihrem jeweiligen Netzwerk. Der Ping-Test zwischen den beiden Standorten (z. B. von PC-VW-1 zum DHCP-Server und zu den IT-PCs) war erfolgreich:

![Ping-Test](screenshots/ping-test.png)

---

## Dateien im Repository
* cisco-standortvernetzung-static-routing.pkt – Cisco Packet Tracer Projektdatei
* images/ – Screenshots der Topologie, Konfiguration und Tests
