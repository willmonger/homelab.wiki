There are currently 2x sites within my homelab environment. Only active equipment is listed below.

Site A:
- Pfsense router (Parts from old computer)
  - Case: RackChoice 2U Rackmount Server Chassis
  - Motherboard: Asus Maximus XIII
  - CPU: i7-6700k
  - CPU FAN: Noctua NH-L9i
  - RAM: 2x16GB = 32GB Corsair Vengeance
  - Storage: 2TB Samsung 870 Evo
  - NIC: H!Fiber 10Gb SFP+ PCI-E Network Card NIC
- MikroTik CRS309-1G-8S+in (Aggregation Switch) 
- Mikrotik CRS328-24P-4S+RM (PoE Switch)
- Unifi 7 Pro
- Raspberry Pi 5 (Home Assistant)
  - SONOFF Zigbee 3.0 USB Dongle
- Proxmox server
  - Case: SilverStone Technology RM43-320-RS 4U
  - Motherboard: Supermicro X11DPH-T Intel C622
  - CPU: 2x INTEL XEON PROCESSOR GOLD 6152 (44 cores 88 threads)
  - CPU FAN: 2x Noctua NH-D9 DX-3647 4U
  - RAM: 8x32GB = 256GB Crucial PC4-21300 2666MHz RDIMM
  - Storage: 
    - 10x 4TB Crucial MX500 (RAIDZ2 ZFS Pool)
      - Used for media.
    - 4x 4TB Samsung 870 EVO (RAIDz1 ZFS Pool)
      - Used for LXC and VM storage.
    - 1x 8TB Western Digital Easystore (PBS Backup)
  - PSU: Seasonic Focus GX-1000
  - Controllers: Lsi Logic 179356 Controller & LSI Broadcom SAS 9300-8i

Site B:
- Pfsense router
  - Dell XPS 8700 Workstation
- MikroTik CRS310-8G+2S+in
- Cisco Business CBS350-8FP-E-2G
- 2x Unifi 6 Long Range
- Lenovo y50 (Proxmox server)
- Unifi Cloudkey Gen 2
- Unifi G4 Instant
- Unifi G4 Doorbell