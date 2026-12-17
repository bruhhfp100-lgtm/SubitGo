# Mapa lógico

### Direccionamiento

| Equipo | Red | IP | Puerta de enlace | DNS |
|--------|-----|----|------------------|-----|
| FW (Ubuntu + nftables) | WAN / DMZ / LAN / DATOS | DHCP / 172.16.10.1 / 10.10.20.1 / 10.10.30.1 | 192.168.1.1 | — |
| SRV-DNS (Pi-hole) | LAN | 10.10.20.2 | 10.10.20.1 | 127.0.0.1 |
| SRV-WEB | DMZ | 172.16.10.10 | 172.16.10.1 | 10.10.20.2 |
| SRV-BD | DATOS | 10.10.30.10 | 10.10.30.1 | 10.10.20.2 |
| SRV-BACKUP | DATOS | 10.10.30.20 | 10.10.30.1 | 10.10.20.2 |
| CLIENTE01 | LAN | 10.10.20.50 (reserva DHCP) | 10.10.20.1 | 10.10.20.2 |
| Resto de clientes | LAN | 10.10.20.100 - 200 (DHCP) | 10.10.20.1 | 10.10.20.2 |

<hr>

### Tabla de enrutamiento del firewall

| Destino | Siguiente salto | Interfaz |
|---------|-----------------|----------|
| 0.0.0.0/0 | 192.168.1.1 | enp0s3 (WAN) |
| 172.16.10.0/24 | conectada | enp0s8 (DMZ) |
| 10.10.20.0/24 | conectada | enp0s9 (LAN) |
| 10.10.30.0/24 | conectada | enp0s10 (DATOS) |

Las redes internas salen a Internet con NAT por la WAN. La LAN puede ir a todas partes; DMZ y DATOS solo salen a Internet y al DNS (10.10.20.2, puerto 53).

<hr>

### Dominios (`subitgo.lan`)

| Nombre | Tipo | Apunta a |
|--------|------|----------|
| fw.subitgo.lan | A | 10.10.20.1 |
| dns.subitgo.lan | A | 10.10.20.2 |
| web.subitgo.lan | A | 172.16.10.10 |
| bd.subitgo.lan | A | 10.10.30.10 |
| backup.subitgo.lan | A | 10.10.30.20 |
| cliente01.subitgo.lan | A (lo crea el DHCP) | 10.10.20.50 |
| www / pihole / dhcp / phpmyadmin / mysql | CNAME | web / dns / dns / bd / bd |
