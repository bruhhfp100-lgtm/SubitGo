# Red

La infraestructura tiene tres redes internas más la WAN. Todas pasan por el firewall, que es la puerta de enlace de cada una.

| Red | Dirección | Puerta de enlace | Qué hay |
|-----|-----------|------------------|---------|
| WAN | 192.168.1.0/24 (adaptador puente) | 192.168.1.1 | Salida a Internet |
| DMZ | 172.16.10.0/24 | 172.16.10.1 | Servidor web |
| LAN | 10.10.20.0/24 | 10.10.20.1 | Pi-hole (DNS y DHCP) y clientes |
| DATOS | 10.10.30.0/24 | 10.10.30.1 | Base de datos y backup |

<hr>

# Diagrama de la red

![Diagrama de red](https://github.com/user-attachments/assets/fdc676aa-d046-46e4-9ac7-11c31b120dfe)

- DNS y DHCP: Ubuntu Server con Pi-hole (10.10.20.2).
- Web en la DMZ: Windows Server con Apache 2.4, HTML, PHP, JavaScript y CSS.
- Base de datos: Windows Server con MySQL y phpMyAdmin.
- Backup: Ubuntu Server.

El proyecto de Axoview está en [`diagrama-red-axoview.zip`](https://github.com/user-attachments/files/36407472/diagrama-red-axoview.zip).
