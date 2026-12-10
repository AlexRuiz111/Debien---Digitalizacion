# Acceso a dev.grupo2 y entorno de desarrollo (A3)

Autor: Alex · Grupo 2 · Máquina: `dev.grupo2` (VM 220) · IP `192.168.195.2` · Usuario `alex`
Equipo cliente: Windows con PowerShell (no existe `ssh-copy-id`).

## 1. Par de claves en mi equipo (PowerShell)

```powershell
ssh-keygen -t ed25519 -C "alex@elcampico"
```

- Privada: `C:\Users\Usuario\.ssh\id_ed25519` (no sale nunca del equipo).
- Pública: `C:\Users\Usuario\.ssh\id_ed25519.pub` (la única que se copia).
- Huella: `SHA256:aruhoQMIGVFDVJtQ/3thvpZfccQc+QTPgKnUUGlVTNY`

## 2. Copiar la pública a dev (PowerShell)

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh alex@192.168.195.2 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

## 3. Entrar, revisar claves y permisos (en dev)

```powershell
ssh alex@192.168.195.2
```

```bash
chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys
wc -l ~/.ssh/authorized_keys
cut -d' ' -f3 ~/.ssh/authorized_keys
ls -ld ~/.ssh ~/.ssh/authorized_keys
ssh-keygen -lf ~/.ssh/authorized_keys
sed -i '1d' ~/.ssh/authorized_keys      # quitar una clave antigua que ya no servía
ssh-keygen -lf ~/.ssh/authorized_keys   # solo queda SHA256:aruhoQ...
```

## 4. Desactivar el acceso por contraseña

Con una **sesión de reserva abierta** en dev que no se cierra hasta comprobarlo:

```bash
sudo sed -i '57s/yes/no/' /etc/ssh/sshd_config      # línea 57: PasswordAuthentication no
sudo sshd -t && sudo systemctl restart ssh
sudo sshd -T | grep -i passwordauthentication      # passwordauthentication no
```

Comprobación desde otra ventana de PowerShell:

```powershell
ssh alex@192.168.195.2 "echo dentro"                 # responde: dentro
ssh -o PubkeyAuthentication=no alex@192.168.195.2    # Permission denied (publickey)
```

## 5. Instalar lo necesario (en dev)

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl nodejs npm postgresql openjdk-21-jdk maven
node --version; psql --version
```

Versiones del proyecto: Node `v20.19.2`, PostgreSQL `17.12 (Debian 17.12-0+deb13u1)`.

## 6. Clonar el proyecto

```bash
cd ~ && git clone https://github.com/esrora/tablon-avisos.git && cd tablon-avisos
```

## 7. Base de datos con datos de ejemplo

```bash
sudo -u postgres createuser tablon --pwprompt
sudo -u postgres createdb tablon --owner=tablon
psql -h localhost -U tablon -d tablon -f db/init.sql
psql -h localhost -U tablon -d tablon -c "SELECT count(*) FROM avisos;"   # 3
```

La contraseña del usuario `tablon` no aparece en este documento: solo está en `api/.env`.

## 8. Arrancar la API

```bash
cd api && cp .env.example .env && nano .env     # ajustar DB_PASSWORD
npm install
node --env-file=.env server.js
```

Salida: `Base de datos disponible` / `API del tablon escuchando en el puerto 3000`.

El `.env` no se sube: está en `.gitignore` del proyecto.

## 9. Comprobación desde el navegador de mi equipo

- http://192.168.195.2:3000/api/version → `{"version":"0.0.0-dev","commit":"sin-commit","entorno":"desarrollo","minClientVersion":"0.0.0"}`
- http://192.168.195.2:3000/api/avisos → los 3 avisos de ejemplo

Captura: `captura-api-version.png`.
