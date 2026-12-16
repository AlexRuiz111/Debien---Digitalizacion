# BITÁCORA

## Actividad 1: La lista de las siete carencias

## Punto de partida

1. **Usuario y contraseña de la base de datos**: Se conecta con el usuario "postgres" y tiene contraseña, aunque puede configurarse para no necesitarla.  
   *Consecuencia con usuarios reales*: En una situación real, esto puede dejar al servidor vulnerable a ciberataques al estar completamente abierto.

2. **Arranque de servicios**: Es necesario arrancar Apache y MySQL en XAMPP.  
   *Consecuencia con usuarios reales*: En una situación real, es muy inconveniente tener que arrancar el servidor manualmente cada vez que lo reiniciemos, ya que no arranca solo.

3. **Registro de errores**: Los errores se registran en el "error.log" de Apache, no en la consola interactiva.  
   *Consecuencia con usuarios reales*: Aunque esto no afecte a los usuarios directamente, no es práctico para trabajar en equipo y diagnosticar fallos persistentes de producción.

4. **Versiones del entorno**: Ambos tenemos PHP 8.2.12 y Node v24.15.0 (aunque podría ser una versión distinta).  
   *Consecuencia con usuarios reales*: En una situación real, el programa podría fallar o ser inutilizable para un usuario con versiones diferentes en su entorno ("en mi equipo funcionaba").

## Actividad 2: Las dos máquinas del grupo

## 1. Preparación de la máquina
- Se desplegó una máquina virtual mínima en Proxmox.
- Se ejecutó la actualización completa del sistema operativo y se instalaron las herramientas esenciales.
- Se otorgaron permisos de administración al usuario principal y se instaló `sudo`. La contraseña de "root" se dejó vacía.
- Tras las configuraciones iniciales, la máquina virtual se convirtió en una plantilla.

## 2. Clonación de la plantilla
- Se generaron dos clones completos de la plantilla: **dev.grupo2** como entorno de desarrollo y **pro.grupo2** como entorno de producción.

## 3. Configuración de red
- Se configuró la interfaz de red principal (`ens18`) de ambas máquinas virtuales editando el archivo `/etc/network/interfaces` para asignar direccionamiento estático dentro de la subred del aula.

**Comando ejecutado:**
```bash
sudo nano /etc/network/interfaces
```

**dev.grupo2:**
```text
allow-hotplug ens18
iface ens18 inet static
    address 192.168.1.49/24
    gateway 192.168.1.1
```

**pro.grupo2:**
```text
allow-hotplug ens18
iface ens18 inet static
    address 192.168.1.50/24
    gateway 192.168.1.1
```

## 4. Cambios y verificación
- Se aplicaron los cambios en la configuración de red ejecutando el comando:
```bash
sudo systemctl restart networking
```
- Se realizaron pruebas mediante el comando `ping` entre ambas máquinas y se verificó una comunicación exitosa (0% de pérdida).

## 5. Copia de seguridad
- Se generó una snapshot inicial en ambas máquinas desde la interfaz web de Proxmox, nombrada `recien-clonada`.


## A4 · Qué falló y cómo lo arreglé

| Problema | Causa | Solución |
|---|---|---|
| `apt install ufw` fallaba con «Fallo temporal al resolver deb.debian.org» | El clon `pro` tenía la puerta de enlace mal (`192.168.195.1`) y `/etc/resolv.conf` sin `nameserver`; `ping 8.8.8.8` daba *Destination Host Unreachable* | Comparé con dev (que sí funciona) y copié su configuración: `gateway 192.168.200.1` en `/etc/network/interfaces`, `ip route replace default via 192.168.200.1 dev ens18 onlink` para aplicarlo sin reiniciar la red, y `nameserver 192.168.200.1` en `/etc/resolv.conf` |
| Me asusté con «6.046 MB available» al instalar Nginx | En español el punto separa miles | Son 6 GB libres, no hacía falta hacer nada |
| `curl` desde pro daba «orden no encontrada» | Lancé la comprobación en la máquina equivocada; pro no tiene curl | La comprobación se hace desde dev, que es la idea: probar desde fuera |


## A5 · Qué falló y qué aprendí

| Problema | Causa | Solución |
|---|---|---|
| `scp` lanzado en pro en vez de en dev | Me confundí de pestaña | Los ficheros salen siempre de dev; en pro solo se recibe y se ejecuta |
| `journalctl -u tablon-api` decía «No entries» | Mi usuario no está en el grupo que puede leer el registro del sistema | `sudo journalctl -u tablon-api -n 5 --no-pager` |
| Añadí la línea de `grupo2.aula.local` también en el hosts de pro | Confusión de pestaña | No molesta; el nombre lo necesitan dev y mi equipo, que son los que preguntan |

Cosas a tener en cuenta (para la A6):
- La versión que enseña `/api/version` sale de `APP_VERSION` en el `.env`, escrita a mano: al desplegar otra versión no cambia sola.
- Al extraer con `sudo`, todo queda de root: sin `chown -R tablon:tablon` el servicio da «Permission denied».
- `config.js` llega en el artefacto con `localhost:3000`: hay que cambiarlo en cada despliegue o sobrescribirá el bueno.


## A6 · Qué falló y qué aprendí

| Problema | Causa | Solución |
|---|---|---|
| Lancé el testigo en la pestaña que usaba para dev | Solo tenía dos pestañas abiertas | Abrí una tercera con `+` y numeré las pestañas: 1ª pro, 2ª testigo, 3ª dev |
| La vuelta atrás falló entera la primera vez | Teclee `stop`, `tar`, `chown` y `start` en dev en vez de en pro | Repetirla en la pestaña de pro; mirar siempre el prompt (`alex@pro` / `alex@dev`) antes de pulsar Enter |
| La hora de fin no era real | Escribí `date +%T` después de mandar las capturas | Sacar la hora de comprobación del registro de Nginx (`/var/log/nginx/access.log`) |
| `/tmp/tablon-1.0.0.tgz` ya no estaba en pro | `/tmp` se vacía al reiniciar | Volver a copiarlo desde `~/artefactos` en dev |

Resultado: unos 40-60 s por despliegue y 9-10 s sin servicio en cada uno. Este es el número que se comparará en la UD4 con el despliegue automático.

