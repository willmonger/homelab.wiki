Site A <---> Site B
- Wireguard site-to-site configuration through Pfsense
  - Gateway: 10.0.80.0/31
- pfBLockerNG
- Suricata 

Site A VLANS:
- Restricted (9) 10.0.9.0/24 (For testing purposes)
- Clients (10) 10.0.10.0/24
- Guest (20) 10.0.20.0/24
- Management (30) 10.0.30.0/24
- Servers (40) 10.0.40.0/24
- IoT (50) 10.0.50.0/24
- Printers (60) 10.0.60.0/24
- Torrent (70) 10.0.70.0/24

Site B VLANS:
- Clients (10) 10.1.10.0/24
- Guest (20) 10.1.20.0/24
- Management (30) 10.1.30.0/24
- Servers (40) 10.1.40.0/24
- IoT (50) 10.1.50.0/24
- Printers (60) 10.1.60.0/24