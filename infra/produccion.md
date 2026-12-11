# Preparación de producción: pro.grupo2 (A4)

Autor: Alex · Grupo 2 · Máquina: `pro.grupo2` (VM 221) · IP `192.168.195.12` · Usuario `alex`
Todavía sin la aplicación instalada. Todo se hace por SSH desde PowerShell (`ssh alex@192.168.195.12`).

## 0. Acceso por clave y red

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh alex@192.168.195.12 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys"
ssh alex@192.168.195.12
```

El clon tenía mal la puerta de enlace y sin DNS (`apt` fallaba con «Fallo temporal al resolver deb.debian.org»). Se corrigió igual que en dev:

```bash
sudo sed -i 's/gateway 192.168.195.1/gateway 192.168.200.1/' /etc/network/interfaces
sudo ip route replace default via 192.168.200.1 dev ens18 onlink
echo "nameserver 192.168.200.1" | sudo tee /etc/resolv.conf
ping -c 2 deb.debian.org
```

## 1. Usuario de servicio `tablon`

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin tablon
getent passwd tablon      # tablon:x:988:988::/home/tablon:/usr/sbin/nologin
ls -d /home/tablon        # No existe el fichero o el directorio
sudo su - tablon          # Actualmente esta cuenta no está disponible
```

Usuario de sistema, sin carpeta personal y sin intérprete: si alguien aprovecha un fallo de la aplicación, acaba en un usuario que no puede abrir sesión (mínimo privilegio).

## 2. Carpeta de la aplicación

```bash
sudo mkdir -p /opt/tablon && sudo chown -R tablon:tablon /opt/tablon
ls -ld /opt/tablon        # drwxr-xr-x 2 tablon tablon 4096 dic 11 16:57 /opt/tablon
```

## 3. Cortafuegos (ufw)

Primero se permite el 22 y solo al final se activa, para no cortar la propia sesión SSH.

```bash
sudo apt update && sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

Salida de `sudo ufw status verbose`:

```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
443/tcp                    ALLOW IN    Anywhere
22/tcp (v6)                ALLOW IN    Anywhere (v6)
80/tcp (v6)                ALLOW IN    Anywhere (v6)
443/tcp (v6)               ALLOW IN    Anywhere (v6)
```

## 4. Nginx con página de prueba

```bash
sudo apt install -y nginx
echo '<h1>pro.grupo2: Nginx funciona</h1>' | sudo tee /var/www/html/index.html
systemctl is-active nginx     # active
```

## 5. Comprobación desde dev.grupo2

```bash
alex@dev:~$ curl http://192.168.195.12
<h1>pro.grupo2: Nginx funciona</h1>

alex@dev:~$ curl --max-time 3 http://192.168.195.12:3000/api/version
curl: (28) Connection timed out after 3002 milliseconds
```

### Prueba de que es el cortafuegos quien lo bloquea

```bash
alex@pro:~$ sudo ufw disable
alex@dev:~$ curl --max-time 3 http://192.168.195.12:3000/api/version
curl: (7) Failed to connect to 192.168.195.12 port 3000 after 0 ms: Could not connect to server
alex@pro:~$ sudo ufw enable
alex@dev:~$ curl --max-time 3 http://192.168.195.12:3000/api/version
curl: (28) Connection timed out after 3002 milliseconds
```

- **Timeout**: ufw descarta el paquete y nadie contesta. Desde fuera ni siquiera se sabe si la máquina existe.
- **Connection refused / Could not connect**: sin cortafuegos, el sistema contesta al momento que en el 3000 no escucha nadie.

## Resumen de puertos

| Puerto | Qué hay | Desde fuera | Cómo se demuestra |
|---|---|---|---|
| 22 | SSH | Sí | Entro por SSH con mi clave |
| 80 | Nginx con la página de prueba | Sí | `curl http://192.168.195.12` desde dev |
| 443 | Reservado, sin certificado todavía | Abierto, sin servicio | `ufw status verbose` |
| 3000 | La API, a partir de la A5 | No | `curl --max-time 3` desde dev: timeout |
