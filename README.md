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

</details>

<details>
<summary><strong>6. Red</strong></summary>

</details>

<details>
<summary><strong>7. Diagrama de la red</strong></summary>

Aquí se incluirá el diagrama de la red.

<img width="891" height="755" alt="image" src="https://github.com/user-attachments/assets/a2751657-97c7-41af-8575-5c79f80e179b" />

- Para el DHCP y DNS, usamos un UbuntuServer con Pihole.
- Para el Servidor WEB en DMZ, usamos un WindowsServer con Apache 2.4; para la página usamos HTML, PHP, JavaScript y CSS.
- Para el backup usamos un UbuntuServer.
- Para la Base de Datos usamos un WindowsServer, con MySQL y PHPmyadmin.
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

Aquí se mostrará la estructura lógica de la red, incluyendo subredes, VLAN, direcciones IP, etc.

<!-- Ejemplo:
![Mapa lógico](./img/mapa-logico.png)
-->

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

Aquí se explicará la configuración y funcionamiento del servicio DNS.

</details>

<details>
<summary><strong>17. DHCP</strong></summary>

Aquí se explicará la configuración y funcionamiento del servicio DHCP.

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

Aquí se incluirán las fuentes, documentación y recursos utilizados durante el desarrollo del proyecto.

</details>

<details>
<summary><strong>23. Guías de usuario</strong></summary>

Aquí se incluirán las instrucciones necesarias para que un usuario pueda utilizar y configurar el proyecto.

</details>
