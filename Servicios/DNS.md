# DNS

### ¿Qué es?

El DNS traduce nombres a IPs, por ejemplo `web.subitgo.lan` → `172.16.10.10`. Funciona por el puerto 53. Si no conoce un nombre se lo pregunta a un DNS de Internet (en nuestro caso Cloudflare).

Hay varios tipos de servidor DNS:

- **Raíz:** sabe dónde están los dominios de primer nivel (.com, .es...).
- **TLD:** conoce los dominios de su terminación, por ejemplo todos los .com.
- **Autoritativo:** tiene los registros reales de un dominio. El nuestro lo es para `subitgo.lan`.
- **Recursivo:** recibe la pregunta del cliente y va consultando a los demás hasta tener la respuesta. Guarda en caché lo que ya ha resuelto.

### ¿Por qué es necesario?

Para acceder a los servidores por nombre y no por IP, y para que los equipos puedan navegar. Si un servidor cambia de IP solo hay que cambiar el registro.

### Información oficial

[docs.pi-hole.net](https://docs.pi-hole.net)

### Extras

Pi-hole además bloquea dominios de publicidad para toda la red y guarda un registro de las consultas. Otras opciones serían BIND9 o el DNS de Windows Server.

La instalación está más abajo, en la [guía de instalación](#guía-de-instalación).

<hr>

# Guía de instalación

Pi-hole en Ubuntu Server.

### Detalles de la MV

SRV-DNS, Ubuntu Server 24.04, 1 CPU, 2 GB de RAM, 20 GB de disco, red interna `intnet-lan`, IP 10.10.20.2/24.

![Datos de la MV](https://github.com/user-attachments/assets/885486d9-541a-4edc-8dfd-684c9b60a7ef)

### Pasos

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

**5. Dominio y registros.** Ponemos el dominio `subitgo.lan` y añadimos los registros A y CNAME de la tabla del [mapa lógico](../Red/Mapa_logico.md). Lo hacemos por consola con `pihole-FTL --config` y se ven también en Local DNS Records.

![Registros por consola](https://github.com/user-attachments/assets/e19530a5-3f40-4052-a9e9-bcfe4c5c2d47)
![Registros en el panel](https://github.com/user-attachments/assets/400b6c87-e7fa-4c88-9f34-591a523de2ae)

Por último el servidor pasa a usarse a sí mismo como DNS (127.0.0.1 en el netplan).

![DNS local](https://github.com/user-attachments/assets/c93beea3-7403-4678-89bd-cf3b10a7941a)

**6. Prueba con el cliente.** Desde CLIENTE01 (DNS 10.10.20.2) resuelven los nombres internos, el alias `www`, la inversa de `bd` y los dominios de Internet. `doubleclick.net` devuelve 0.0.0.0 porque está bloqueado, y en el Query Log se ven las consultas del cliente.

![nslookup](https://github.com/user-attachments/assets/cd942379-f661-4bff-ab8c-b4cf2160645f)
![Bloqueo](https://github.com/user-attachments/assets/a3f87821-5423-4de5-bd10-a76229acb8d8)
![Query Log](https://github.com/user-attachments/assets/263c84a6-ce37-4a7c-837a-ad34642d4098)

<hr>

### Incidencias

| Problema | Solución |
|----------|----------|
| El puerto 53 estaba ocupado por systemd-resolved. | `DNSStubListener=no` y reiniciar systemd-resolved. |
| `sudo: unable to resolve host srv-dns` | El nombre del servidor no estaba en `/etc/hosts`. Lo añadimos con `127.0.1.1 srv-dns`. |
| `pihole status` avisaba de que no podía leer `pihole.toml` (Permission denied). | Hay que ejecutarlo con sudo. |
| La inversa de 10.10.20.2 devuelve `pi.hole` y no `dns.subitgo.lan`. | Es el nombre que Pi-hole se pone a sí mismo; las demás inversas salen bien. |

![Incidencia hosts](https://github.com/user-attachments/assets/9ddc6c5f-3e26-4123-8ff9-18f0694bfeb2)
