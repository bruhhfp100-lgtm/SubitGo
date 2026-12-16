# Proyecto

<details>
<summary><strong>1. Índice</strong></summary>

## Índice

1. [Introducción](#2-introducción---qué-estamos-haciendo)
2. [Briefing de ideas](#3-briefing-de-ideas)
3. [Arquitectura del software](#4-arquitectura-del-software)
4. [Tecnologías a utilizar](#5-tecnologías-a-utilizar)
5. [Red](#6-red)
6. [Diagrama de la red](#7-diagrama-de-la-red)
7. [Mapa físico](#8-mapa-físico)
8. [Mapa lógico](#9-mapa-lógico)
9. [Web](#10-web)
10. [Diseño](#11-diseño)
11. [Mockup](#12-mockup)
12. [Mapa de navegabilidad](#13-mapa-de-navegabilidad)
13. [Base de datos](#14-base-de-datos)
14. [Servicios](#15-servicios-explicado-de-un-modo-sencillo-vinculado-al-diagrama-de-la-red)
15. [DNS](#16-dns)
16. [DHCP](#17-dhcp)
17. [Apache](#18-apache)
18. [Firewall](#19-firewall)
19. [Copias de seguridad](#20-copias-de-seguridad)
20. [Conclusiones](#21-conclusiones)
21. [Bibliografía](#22-bibliografía)
22. [Guías de usuario](#23-guías-de-usuario)

</details>

<details>
<summary><strong>2. Introducción - ¿Qué estamos haciendo?</strong></summary>

Aquí explicaremos de forma general en qué consiste el proyecto, cuáles son sus objetivos y qué problema queremos resolver.

</details>

<details>
<summary><strong>3. Briefing de ideas</strong></summary>

**Idea seleccionada**

SubitGo, una aplicación web para la gestión y organización de calendarios de negocios, incluyendo un asistente de llamadas IA, orientada inicialmente al sector de peluquerías y incluso restaurantes.

**Justificación**

Hemos seleccionado esta idea porque consideramos que cubre una necesidad real y extendida entre pequeños y medianos negocios: la gestión eficiente de citas y horarios. Muchos de estos negocios todavía dependen de agendas físicas o de métodos poco automatizados, lo que genera errores, solapamientos y pérdida de tiempo. Creemos que SubitGo puede convertirse en una herramienta de valor que facilite esta organización y mejore la productividad y la pérdida de tiempo al estar cogiendo llamadas mientras están trabajando en el negocio.

**Objetivos**

Nuestro objetivo principal es desarrollar un servicio capaz de dar soporte a peluquerías en la gestión de su calendario de citas, ofreciendo una herramienta sencilla, fiable y adaptada a sus necesidades diarias. A medio plazo, el proyecto busca sentar las bases de un producto escalable a otros tipos de negocios con necesidades similares.

**Público objetivo**

El proyecto va dirigido a negocios que necesiten soporte en la organización de su calendario y un staff personal el cual tenga que asistir en llamadas con clientes, con especial foco en el sector de peluquerías como caso de uso inicial.

**Módulos del ciclo relacionados**

- Servicios en Red
- Aplicaciones Web
- Seguridad Informática
- Sistemas Operativos en Red

**Materiales necesarios**

*Materiales físicos*

- PC que actúe como servidor, con capacidad suficiente para alojar la aplicación web y la base de datos.
- Equipo cliente (dispositivo) para acceder a la aplicación como usuario/negocio.
- Conexión a red/Internet para la comunicación cliente-servidor y el acceso a la API externa.

*Materiales lógicos*

- Sistema operativo de servidor (Linux, p. ej. Ubuntu Server).
- Servidor web/aplicación (p. ej. Apache o Nginx) para alojar el backend.
- Lenguaje y framework de desarrollo web (backend y frontend) para construir la aplicación.
- Sistema gestor de base de datos (p. ej. MySQL o PostgreSQL) para almacenar citas, usuarios y negocios.
- API de un modelo de inteligencia artificial, para funciones de asistencia/automatización dentro del servicio.
- Herramientas de control de versiones (Git/GitHub) para el desarrollo colaborativo y la documentación del proyecto.

**Recursos y bibliografía**

- [Koibox](https://koibox.cloud/) — plataforma de referencia del sector que ofrece un servicio similar, útil como punto de comparación funcional y de mercado.

</details>

<details>
<summary><strong>4. Arquitectura del software</strong></summary>

La arquitectura de SubitGo es **cliente-servidor**: el cliente (navegador) accede a la aplicación web servida por Apache, la lógica de negocio se ejecuta en PHP y los datos se guardan en MySQL.

### Funcionalidades

| ID | Prioridad | Objetivo | Funcionalidad | Fecha de entrega | Estado |
| :---: | :---: | --- | --- | :---: | :---: |
| ID01 | Alta | Permitir el acceso seguro a la aplicación. | Crear un sistema de registro, inicio y cierre de sesión de usuarios. | 11/12/2026 | Pendiente |
| ID02 | Alta | Gestionar la información de la peluquería. | Crear un apartado de perfil del negocio para modificar nombre, dirección, teléfono, correo y descripción. | 18/12/2026 | Pendiente |
| ID03 | Alta | Organizar las citas de la peluquería. | Crear un calendario donde se puedan visualizar las citas por día, semana y mes. | 15/01/2027 | Pendiente |
| ID04 | Alta | Facilitar la gestión de las reservas. | Permitir crear, modificar, cancelar y consultar citas. | 22/01/2027 | Pendiente |
| ID05 | Alta | Guardar la información de los clientes. | Crear una ficha individual de cada cliente con sus datos personales y de contacto. | 29/01/2027 | Pendiente |
| ID06 | Alta | Organizar la disponibilidad de la peluquería. | Configurar los horarios de apertura, descansos, días festivos y vacaciones. | 05/02/2027 | Pendiente |
| ID07 | Media | Gestionar los productos de la peluquería. | Crear un apartado de inventario para controlar productos, cantidades, precios y proveedores. | 12/02/2027 | Pendiente |
| ID08 | Media | Controlar las existencias. | Permitir establecer un stock mínimo y mostrar avisos cuando un producto esté por agotarse. | 19/02/2027 | Pendiente |
| ID09 | Media | Facilitar la gestión económica. | Crear y consultar facturas con número, cliente, fecha de emisión, vencimiento y concepto. | 26/02/2027 | Pendiente |
| ID10 | Media | Organizar los trabajadores. | Permitir registrar y gestionar los usuarios que trabajan en la peluquería. | 05/03/2027 | Pendiente |
| ID11 | Media | Proteger la información del negocio. | Crear un sistema de permisos para controlar el acceso a citas, facturación e inventario. | 12/03/2027 | Pendiente |
| ID12 | Baja | Facilitar la búsqueda de información. | Incorporar filtros para buscar citas y clientes por nombre, fecha o estado. | 19/03/2027 | Pendiente |
| ID13 | Baja | Mejorar la consulta de información. | Permitir consultar los datos de contacto de los clientes desde sus fichas. | 26/03/2027 | Pendiente |

### Fases del proyecto

- **Diciembre 2026:** Sistema de acceso y configuración inicial.
- **Enero 2027:** Calendario, citas y clientes.
- **Febrero 2027:** Horarios, inventario y facturación.
- **Marzo 2027:** Trabajadores, permisos y mejoras complementarias.

**Fecha de finalización prevista: 26 de marzo de 2027.**

</details>

<details>
<summary><strong>5. Tecnologías a utilizar</strong></summary>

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

</details>

<details>
<summary><strong>6. Red</strong></summary>

La infraestructura tiene tres redes internas más la WAN. Todas pasan por el firewall, que es la puerta de enlace de cada una.

| Red | Dirección | Puerta de enlace | Qué hay |
|-----|-----------|------------------|---------|
| WAN | 192.168.1.0/24 (adaptador puente) | 192.168.1.1 | Salida a Internet |
| DMZ | 172.16.10.0/24 | 172.16.10.1 | Servidor web |
| LAN | 10.10.20.0/24 | 10.10.20.1 | Pi-hole (DNS y DHCP) y clientes |
| DATOS | 10.10.30.0/24 | 10.10.30.1 | Base de datos y backup |

</details>

<details>
<summary><strong>7. Diagrama de la red</strong></summary>

![Diagrama de red](https://github.com/user-attachments/assets/fdc676aa-d046-46e4-9ac7-11c31b120dfe)

- DNS y DHCP: Ubuntu Server con Pi-hole (10.10.20.2).
- Web en la DMZ: Windows Server con Apache 2.4, HTML, PHP, JavaScript y CSS.
- Base de datos: Windows Server con MySQL y phpMyAdmin.
- Backup: Ubuntu Server.

El proyecto de Axoview está en [`diagrama-red-axoview.zip`](https://github.com/user-attachments/files/36407472/diagrama-red-axoview.zip).

</details>

<details>
<summary><strong>8. Mapa físico</strong></summary>

Aquí se mostrará la distribución física de los dispositivos y elementos de la red.

<!-- Ejemplo:
![Mapa físico](./img/mapa-fisico.png)
-->

</details>

<details>
<summary><strong>9. Mapa lógico</strong></summary>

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

### Tabla de enrutamiento del firewall

| Destino | Siguiente salto | Interfaz |
|---------|-----------------|----------|
| 0.0.0.0/0 | 192.168.1.1 | enp0s3 (WAN) |
| 172.16.10.0/24 | conectada | enp0s8 (DMZ) |
| 10.10.20.0/24 | conectada | enp0s9 (LAN) |
| 10.10.30.0/24 | conectada | enp0s10 (DATOS) |

Las redes internas salen a Internet con NAT por la WAN. La LAN puede ir a todas partes; DMZ y DATOS solo salen a Internet y al DNS (10.10.20.2, puerto 53).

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

</details>

<details>
<summary><strong>10. Web</strong></summary>

Aquí se explicará la parte web del proyecto.

</details>

<details>
<summary><strong>11. Diseño</strong></summary>
Para el diseño de SubitGO hemos elegido una tonalidad fría, con colores blancos y verdes, que transmiten profesionalidad, confianza y modernidad. La interfaz está diseñada para que los barberos puedan gestionar sus negocios de forma sencilla y rápida.

### Diseño asimétrico y distribución

Hemos utilizado un diseño asimétrico, ya que la interfaz no reparte el espacio de forma igual entre todas sus zonas. La barra lateral izquierda ocupa una parte pequeña de la pantalla, mientras que el área principal tiene más espacio para mostrar el contenido de cada apartado. De esta manera, podemos mantener la navegación siempre visible y aprovechar el espacio para consultar calendarios, clientes, estadísticas y facturas.

### Colores y contraste

El verde oscuro de la barra lateral contrasta con los fondos claros del área de trabajo. También utilizamos el verde turquesa para destacar los botones y las acciones principales. Esta combinación permite diferenciar la navegación del contenido y facilita la lectura de la información.

### Equilibrio y organización

La información se distribuye mediante tarjetas, tablas, listas y gráficos, agrupando los elementos que están relacionados entre sí. Por ejemplo, en la página de inicio se muestran primero los datos generales del negocio y después las próximas citas. Esto permite encontrar la información de forma más rápida y evita que la interfaz esté demasiado cargada.

### Consistencia visual

Todas las páginas mantienen una estructura similar, con la misma barra lateral, una paleta de colores común, botones con estilos parecidos y tarjetas con bordes redondeados. Así, el usuario puede moverse entre los diferentes apartados sin tener que aprender una distribución nueva en cada pantalla.

### Tipografía y legibilidad

Hemos elegido una tipografía sencilla y moderna, con textos oscuros sobre fondos claros. Los títulos destacan sobre las descripciones y los datos secundarios, creando una jerarquía que facilita la lectura y permite identificar rápidamente cada apartado.

Buscamos que SubitGO tenga una apariencia moderna y profesional, pero sobre todo que sea una herramienta intuitiva, organizada y práctica para el trabajo diario de una peluquería o centro de estética.

</details>

<details>
<summary><strong>12. Mockup</strong></summary>

Wireframe:
<img width="1259" height="775" alt="image" src="https://github.com/user-attachments/assets/1ce6b3df-e9cb-4e77-8c15-8e75eccc0b6a" />

Mockup definitivo:
<img width="1132" height="822" alt="image" src="https://github.com/user-attachments/assets/9fea5922-ef95-47d4-bcdb-76c58e9573c4" />
<img width="494" height="744" alt="image" src="https://github.com/user-attachments/assets/99eb75c0-d21a-429d-953c-ec2829be1e8b" />

<!-- Ejemplo:
![Mockup](./img/mockup.png)
-->

</details>

<details>
<summary><strong>13. Mapa de navegabilidad</strong></summary>

<img width="1195" height="796" alt="image" src="https://github.com/user-attachments/assets/fba86e96-2c3d-4ebe-a533-98190d4eac65" />

</details>

<details>
<summary><strong>14. Base de datos</strong></summary>

Aquí se explicará la estructura de la base de datos, sus tablas, relaciones y funcionamiento.

<!-- Ejemplo:
![Diagrama de base de datos](./img/base-datos.png)
-->

</details>

<details>
<summary><strong>15. Servicios explicado de un modo sencillo (vinculado al diagrama de la red)</strong></summary>

Aquí se explicarán de forma sencilla los diferentes servicios utilizados y su relación con el diagrama de red.

</details>

<details>
<summary><strong>16. DNS</strong></summary>

**¿Qué es?** El DNS traduce nombres a IPs, por ejemplo `web.subitgo.lan` → `172.16.10.10`. Funciona por el puerto 53. Si no conoce un nombre se lo pregunta a un DNS de Internet (en nuestro caso Cloudflare).

Hay varios tipos de servidor DNS:

- **Raíz:** sabe dónde están los dominios de primer nivel (.com, .es...).
- **TLD:** conoce los dominios de su terminación, por ejemplo todos los .com.
- **Autoritativo:** tiene los registros reales de un dominio. El nuestro lo es para `subitgo.lan`.
- **Recursivo:** recibe la pregunta del cliente y va consultando a los demás hasta tener la respuesta. Guarda en caché lo que ya ha resuelto.

**¿Por qué es necesario?** Para acceder a los servidores por nombre y no por IP, y para que los equipos puedan navegar. Si un servidor cambia de IP solo hay que cambiar el registro.

**Información oficial:** [docs.pi-hole.net](https://docs.pi-hole.net)

**Extras:** Pi-hole además bloquea dominios de publicidad para toda la red y guarda un registro de las consultas. Otras opciones serían BIND9 o el DNS de Windows Server.

La instalación está en el apartado 23 (Guías de usuario).

</details>

<details>
<summary><strong>17. DHCP</strong></summary>

**¿Qué es?** El DHCP da automáticamente a cada equipo su IP, máscara, puerta de enlace y DNS. Funciona por UDP 67/68 en cuatro pasos: Discover, Offer, Request y Ack (DORA).

**¿Por qué es necesario?** Así no hay que configurar cada cliente a mano ni hay IPs repetidas. Con las reservas un equipo recibe siempre la misma IP.

**Información oficial:** [docs.pi-hole.net](https://docs.pi-hole.net)

**Extras:** Solo puede haber un servidor DHCP por red. Lo hace el mismo Pi-hole que el DNS, así que cada cliente que coge IP queda registrado con su nombre en `subitgo.lan`.

La instalación está en el apartado 23 (Guías de usuario).

</details>

<details>
<summary><strong>18. Apache</strong></summary>

Aquí se explicará la instalación, configuración y funcionamiento del servidor Apache.

</details>

<details>
<summary><strong>19. Firewall</strong></summary>

Aquí se explicarán las reglas de firewall utilizadas y las medidas de seguridad aplicadas.

</details>

<details>
<summary><strong>20. Copias de seguridad</strong></summary>

Aquí se explicará el sistema de copias de seguridad, su frecuencia y los datos que se respaldan.

</details>

<details>
<summary><strong>21. Conclusiones</strong></summary>

Aquí se recogerán las conclusiones finales del proyecto, los objetivos alcanzados y posibles mejoras futuras.

</details>

<details>
<summary><strong>22. Bibliografía</strong></summary>

- Pi-hole. Documentación oficial. https://docs.pi-hole.net
- Ubuntu. Configuring networks (Netplan). https://ubuntu.com/server/docs/configuring-networks
- nftables wiki. https://wiki.nftables.org

</details>

<details>
<summary><strong>23. Guías de usuario</strong></summary>

### DNS (Pi-hole en Ubuntu Server)

**Detalles de la MV:** SRV-DNS, Ubuntu Server 24.04, 1 CPU, 2 GB de RAM, 20 GB de disco, red interna `intnet-lan`, IP 10.10.20.2/24.

![Datos de la MV](https://github.com/user-attachments/assets/885486d9-541a-4edc-8dfd-684c9b60a7ef)

**1. IP estática.** Desactivamos la red de cloud-init para que no la cambie al reiniciar y creamos `/etc/netplan/01-lan.yaml` con la IP, la puerta de enlace y de momento el DNS 1.1.1.1. Luego `sudo netplan apply`.

![Netplan](https://github.com/user-attachments/assets/89c112cb-1d67-4584-800c-4254ef76dd33)

**2. Liberar el puerto 53.** Ubuntu tiene systemd-resolved escuchando en el 53. Ponemos `DNSStubListener=no` en `/etc/systemd/resolved.conf` y reiniciamos el servicio.

![Puerto 53](https://github.com/user-attachments/assets/b14ff3f8-eff6-40e0-bd69-e20dc15db9ea)

**3. Instalar Pi-hole** con `curl -sSL https://install.pi-hole.net | sudo bash`. Confirmamos que la IP es estática, elegimos Cloudflare como DNS upstream y dejamos la lista de bloqueo y el registro de consultas activados.

![IP estática](https://github.com/user-attachments/assets/01c624bb-e96b-45e2-89aa-62e06eb57723)
![Upstream](https://github.com/user-attachments/assets/37b6837d-707b-4e39-81e0-7278b218794f)
![Fin de la instalación](https://github.com/user-attachments/assets/47f1a60d-19d0-4e27-a41f-a54186220aa7)

Después cambiamos la contraseña del panel con `sudo pihole setpassword` y comprobamos que FTL escucha en los puertos 53, 80 y 443.

![Estado de Pi-hole](https://github.com/user-attachments/assets/76b93ee4-b59c-49c4-8fca-0b661cd84f71)

**4. Configuración desde el panel** (`http://10.10.20.2/admin`, desde el cliente). En Settings → DNS, en modo Expert, marcamos **Permit all origins**, porque si no Pi-hole no contesta a la DMZ ni a DATOS.

![Panel](https://github.com/user-attachments/assets/0fde32b1-2e60-4ddf-b418-8345e51a5a8d)
![Permit all origins](https://github.com/user-attachments/assets/f5d30694-6e61-49f8-a703-4d38c970a08b)

**5. Dominio y registros.** Ponemos el dominio `subitgo.lan` y añadimos los registros A y CNAME de la tabla del mapa lógico. Lo hacemos por consola con `pihole-FTL --config` y se ven también en Local DNS Records.

![Registros por consola](https://github.com/user-attachments/assets/e19530a5-3f40-4052-a9e9-bcfe4c5c2d47)
![Registros en el panel](https://github.com/user-attachments/assets/400b6c87-e7fa-4c88-9f34-591a523de2ae)

Por último el servidor pasa a usarse a sí mismo como DNS (127.0.0.1 en el netplan).

![DNS local](https://github.com/user-attachments/assets/c93beea3-7403-4678-89bd-cf3b10a7941a)

**6. Prueba con el cliente.** Desde CLIENTE01 (DNS 10.10.20.2) resuelven los nombres internos, el alias `www`, la inversa de `bd` y los dominios de Internet. `doubleclick.net` devuelve 0.0.0.0 porque está bloqueado, y en el Query Log se ven las consultas del cliente.

![nslookup](https://github.com/user-attachments/assets/cd942379-f661-4bff-ab8c-b4cf2160645f)
![Bloqueo](https://github.com/user-attachments/assets/a3f87821-5423-4de5-bd10-a76229acb8d8)
![Query Log](https://github.com/user-attachments/assets/263c84a6-ce37-4a7c-837a-ad34642d4098)

**Incidencias**

| Problema | Solución |
|----------|----------|
| El puerto 53 estaba ocupado por systemd-resolved. | `DNSStubListener=no` y reiniciar systemd-resolved. |
| `sudo: unable to resolve host srv-dns` | El nombre del servidor no estaba en `/etc/hosts`. Lo añadimos con `127.0.1.1 srv-dns`. |
| `pihole status` avisaba de que no podía leer `pihole.toml` (Permission denied). | Hay que ejecutarlo con sudo. |
| La inversa de 10.10.20.2 devuelve `pi.hole` y no `dns.subitgo.lan`. | Es el nombre que Pi-hole se pone a sí mismo; las demás inversas salen bien. |

![Incidencia hosts](https://github.com/user-attachments/assets/9ddc6c5f-3e26-4123-8ff9-18f0694bfeb2)

### DHCP (Pi-hole en Ubuntu Server)

**Detalles de la MV:** la misma SRV-DNS. Rango 10.10.20.100 - 200, puerta de enlace 10.10.20.1, DNS 10.10.20.2, concesión de 24 h y reserva de CLIENTE01 en la 10.10.20.50. El cliente es un Ubuntu Desktop 24.04 en `intnet-lan`.

**1. Comprobar que no hay otro DHCP.** El firewall no tiene ningún servidor DHCP, así que Pi-hole es el único de la LAN.

![Firewall sin DHCP](https://github.com/user-attachments/assets/c9ae3beb-21be-42f6-9a78-c128a201efdb)

**2. Activar el DHCP** en Settings → DHCP con el rango, el router, la máscara y la concesión.

![DHCP en Pi-hole](https://github.com/user-attachments/assets/831fc163-3b77-454d-8533-f26ab4eda63f)

**3. Reserva.** En Static DHCP leases añadimos la MAC del cliente con su IP y nombre: `08:00:27:af:59:62,10.10.20.50,cliente01`.

![Reserva](https://github.com/user-attachments/assets/24dfcca2-e6df-4937-9a7a-e1e7f387edb0)

**4. Prueba con el cliente.** Cambiamos el netplan del cliente a `dhcp4: true` y aplicamos. Coge la 10.10.20.50 con ruta `proto dhcp`, DNS 10.10.20.2 y dominio `subitgo.lan`.

![Cliente por DHCP](https://github.com/user-attachments/assets/4a13700f-0ee3-44f8-bd9c-b183cfc631c2)

Con `nmcli` se ven los datos de la concesión: servidor 10.10.20.2, 86400 s (24 h), router y DNS. El nombre `cliente01.subitgo.lan` ya resuelve y hay salida a Internet.

![Concesión](https://github.com/user-attachments/assets/4c2e30dd-e637-4011-94b6-c936bdf3a498)

En el panel aparece la concesión activa y en el log del servidor los cuatro mensajes DORA.

![Concesiones activas](https://github.com/user-attachments/assets/490edf9e-cce2-4af6-9455-b94479c7ed72)
![Log DORA](https://github.com/user-attachments/assets/32a3d765-fff8-4fce-bc86-5f64bfbe5aba)

**Incidencias**

| Problema | Solución |
|----------|----------|
| `netplan apply` en el cliente daba `Error in network definition: expected mapping (check indentation)`. | El YAML se había guardado en una sola línea. Lo volvimos a escribir con su sangría. |
| Antes del DHCP el cliente necesitaba red para entrar al panel. | Le pusimos primero IP fija (10.10.20.50) y después lo pasamos a DHCP con la reserva. |

</details>
