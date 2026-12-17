# DHCP

### ¿Qué es?

El DHCP da automáticamente a cada equipo su IP, máscara, puerta de enlace y DNS. Funciona por UDP 67/68 en cuatro pasos: Discover, Offer, Request y Ack (DORA).

### ¿Por qué es necesario?

Así no hay que configurar cada cliente a mano ni hay IPs repetidas. Con las reservas un equipo recibe siempre la misma IP.

### Información oficial

[docs.pi-hole.net](https://docs.pi-hole.net)

### Extras

Solo puede haber un servidor DHCP por red. Lo hace el mismo Pi-hole que el DNS, así que cada cliente que coge IP queda registrado con su nombre en `subitgo.lan`.

La instalación está más abajo, en la [guía de instalación](#guía-de-instalación).

<hr>

# Guía de instalación

Pi-hole en Ubuntu Server.

### Detalles de la MV

la misma SRV-DNS. Rango 10.10.20.100 - 200, puerta de enlace 10.10.20.1, DNS 10.10.20.2, concesión de 24 h y reserva de CLIENTE01 en la 10.10.20.50. El cliente es un Ubuntu Desktop 24.04 en `intnet-lan`.

### Pasos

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

<hr>

### Incidencias

| Problema | Solución |
|----------|----------|
| `netplan apply` en el cliente daba `Error in network definition: expected mapping (check indentation)`. | El YAML se había guardado en una sola línea. Lo volvimos a escribir con su sangría. |
| Antes del DHCP el cliente necesitaba red para entrar al panel. | Le pusimos primero IP fija (10.10.20.50) y después lo pasamos a DHCP con la reserva. |
