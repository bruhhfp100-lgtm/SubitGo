# Arquitectura del sistema — SubitGo (cliente-servidor)

La arquitectura de SubitGo es **cliente-servidor**: el cliente (navegador) accede a la aplicación web servida por Apache, la lógica de negocio se ejecuta en PHP y los datos se guardan en MySQL.

### Tabla de componentes del sistema

| Componente de sistema | Tecnología o framework | Versión | Puerto | Descripción de uso o requisitos | Enlace a documentación |
| --- | --- | --- | --- | --- | --- |
| Hardware | Dell Optiplex 7480 AIO, 11th Gen Intel Core i7-11700, 16 GB RAM, NVMe 1 TB, Ethernet | Windows 11 | — | Equipo físico que aloja el servidor y el entorno de desarrollo. Requiere conexión Ethernet y alimentación estable. | [Dell Support](https://www.dell.com/support) |
| Sistema operativo | Propietario y libre | Windows Server / Ubuntu Server | — | Sistema operativo del servidor. Gestiona los servicios de red, usuarios, permisos y la ejecución del resto de componentes. | [Windows Server](https://learn.microsoft.com/es-es/windows-server/) |
| Interfaz de usuario (Frontend) | HTML, CSS, JavaScript | HTML5, CSS3, ES2023 | 80 / 443 | Parte visible de la aplicación en el navegador. Se sirve a través del servidor web y no necesita instalación en el cliente. | [MDN](https://developer.mozilla.org/es/) |
| Lógica de negocio (Backend) | PHP | 8.2 | 9000 (PHP-FPM) o integrado en el servidor web | Procesa las peticiones, aplica la lógica de la aplicación y se comunica con la base de datos. Requiere el módulo o intérprete de PHP y la extensión mysqli/PDO. | [PHP](https://www.php.net/manual/es/) |
| Servidor web | Apache | 2.4 | 80 (HTTP), 443 (HTTPS) | Recibe las peticiones de los clientes y sirve las páginas y la ejecución de PHP. Requiere abrir los puertos 80 y 443 en el firewall. | [Apache](https://httpd.apache.org/docs/2.4/es/) |
| Base de datos | MySQL | 8.0 | 3306 | Almacena los datos de la aplicación. Requiere usuario con contraseña y acceso restringido por firewall. | [MySQL](https://dev.mysql.com/doc/) |
| Sistema gestor de base de datos | MySQL Workbench | 8.0 | — (se conecta al 3306 de MySQL) | Herramienta gráfica para diseñar, administrar y consultar la base de datos. | [Workbench](https://dev.mysql.com/doc/workbench/en/) |
| Servicios de APIs | API de Meta, APIs de Google | Graph API v21.0 / Google APIs (según servicio) | 443 (HTTPS) | Servicios externos consumidos por el backend. Requieren claves de API o tokens OAuth y conexión a Internet. | [Graph API](https://developers.facebook.com/docs/graph-api) · [Google APIs](https://developers.google.com/apis-explorer) |
| Virtualización | Oracle VirtualBox | 7.x | — | Todas las máquinas del proyecto. La WAN va por adaptador puente y DMZ, LAN y DATOS por redes internas. | [VirtualBox](https://www.virtualbox.org/manual/) |
| Firewall / router | Ubuntu Server + nftables | 24.04 | — | Une las cuatro redes, hace NAT hacia Internet y filtra el tráfico entre ellas. | [nftables](https://wiki.nftables.org) |
| DNS y DHCP | Pi-hole | v6 | 53 (DNS), 67 (DHCP), 80 (panel) | Resuelve el dominio interno `subitgo.lan`, bloquea publicidad y reparte IPs en la LAN. | [Pi-hole](https://docs.pi-hole.net) |
| Copias de seguridad | Cobian Reflector | 2.7 | — | Copias programadas hacia el servidor de backup. | [Cobian](https://www.cobiansoft.com) |

<hr>

El esquema de la red está en [Diagrama de red](../Red/Diagrama_de_red.md).
