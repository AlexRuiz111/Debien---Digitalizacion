# Despliegue manual de la versión 1.0.0 (A5)

Autor: Alex · Grupo 2 · De `dev.grupo2` (192.168.195.2) a `pro.grupo2` (192.168.195.12) · Dominio: `grupo2.aula.local`

En producción no hay código fuente ni Git: solo el artefacto `.tgz`. Cada orden indica en qué máquina se ejecuta.

Ficheros de configuración en este repositorio (copias de los de pro):
- [`tablon-api.service`](tablon-api.service) → `/etc/systemd/system/tablon-api.service`
- [`nginx-tablon.conf`](nginx-tablon.conf) → `/etc/nginx/sites-available/tablon`

## 1. Preparar pro para ejecutar la aplicación

Partimos de la A4: usuario `tablon`, `/opt/tablon`, ufw (22/80/443) y Nginx. Falta Node y PostgreSQL (sin npm ni Git: en pro no se construye).

**pro**
```bash
sudo apt install -y nodejs postgresql curl
node --version; psql --version        # v20.19.2 · PostgreSQL 17.12
sudo -u postgres createuser tablon --pwprompt      # contraseña distinta a la de dev
sudo -u postgres createdb tablon --owner=tablon
```

El `init.sql` no viaja en el artefacto: se copia una sola vez.

**dev**
```bash
scp ~/tablon-avisos/db/init.sql alex@192.168.195.12:/tmp/
```

**pro**
```bash
psql -h localhost -U tablon -d tablon -f /tmp/init.sql    # CREATE TABLE · INSERT 0 3
```

## 2. Construir el artefacto

**dev**
```bash
cd ~/tablon-avisos/api && npm ci --omit=dev
cd .. && mkdir -p ~/artefactos
tar czf ~/artefactos/tablon-1.0.0.tgz --exclude=api/.env api web
ls -lh ~/artefactos/tablon-1.0.0.tgz                 # 846K
tar tzf ~/artefactos/tablon-1.0.0.tgz | grep -c .    # 894 entradas
```

- `npm ci --omit=dev`: solo dependencias de producción, versiones exactas del `package-lock.json`.
- `--exclude=api/.env`: sin él, la contraseña de la base de datos de desarrollo viajaría a producción.

## 3. Copiar y desplegar en /opt/tablon

**dev**
```bash
scp ~/artefactos/tablon-1.0.0.tgz alex@192.168.195.12:/tmp/
```

**pro**
```bash
sudo tar xzf /tmp/tablon-1.0.0.tgz -C /opt/tablon
sudo chown -R tablon:tablon /opt/tablon     # al extraer con sudo todo queda de root
ls -l /opt/tablon                           # api y web: tablon tablon
```

### .env de producción

**pro**
```bash
sudo cp /opt/tablon/api/.env.example /opt/tablon/api/.env
sudo nano /opt/tablon/api/.env
sudo chown tablon:tablon /opt/tablon/api/.env && sudo chmod 600 /opt/tablon/api/.env
```

Claves que cambian (los valores secretos no se documentan):

| Clave | Valor en pro |
|---|---|
| `ENTORNO` | `produccion` |
| `APP_VERSION` | `1.0.0` (escrita a mano: no cambia sola al desplegar otra versión) |
| `DB_PASSWORD` | la de `tablon` en pro (no se sube) |
| Resto | igual que `.env.example` |

## 4. Servicio de systemd

**pro**
```bash
sudo nano /etc/systemd/system/tablon-api.service     # contenido: infra/tablon-api.service
sudo systemctl daemon-reload
sudo systemctl enable --now tablon-api
systemctl status tablon-api --no-pager               # enabled · active (running)
curl http://localhost:3000/api/version
# {"version":"1.0.0","commit":"sin-commit","entorno":"produccion","minClientVersion":"0.0.0"}
```

- `User=tablon`: nunca root.
- `EnvironmentFile`: lee el `.env` (sin comillas en los valores).
- `Restart=on-failure` + `RestartSec=5`: si el proceso muere, se levanta solo.
- `WantedBy=multi-user.target`: permite habilitarlo para que arranque con la máquina.

## 5. Nginx: cliente web y /api/

**pro**
```bash
sudo nano /etc/nginx/sites-available/tablon          # contenido: infra/nginx-tablon.conf
sudo ln -s /etc/nginx/sites-available/tablon /etc/nginx/sites-enabled/tablon
sudo rm /etc/nginx/sites-enabled/default             # la página de prueba de la A4
sudo nginx -t && sudo systemctl reload nginx
curl http://localhost/api/version                    # 1.0.0 · produccion
```

Nginx sirve los ficheros de `/opt/tablon/web` y pasa a `127.0.0.1:3000` todo lo que empieza por `/api/`. Por eso el 3000 no se abre en el cortafuegos.

## 6. config.js apuntando al dominio

**pro**
```bash
sudo sed -i 's#http://localhost:3000#http://grupo2.aula.local#' /opt/tablon/web/config.js
cat /opt/tablon/web/config.js        # API_URL: 'http://grupo2.aula.local'  (sin puerto)
```

El aula no tiene DNS para los grupos: el nombre se añade al fichero hosts de cada equipo que abre el tablón.

**dev**
```bash
echo '192.168.195.12 grupo2.aula.local' | sudo tee -a /etc/hosts
getent hosts grupo2.aula.local
curl -sS http://grupo2.aula.local/api/version        # 1.0.0 · produccion
```

**Mi equipo (Windows, PowerShell como administrador)**
```powershell
Add-Content -Path C:\Windows\System32\drivers\etc\hosts -Value "`r`n192.168.195.12 grupo2.aula.local"
ipconfig /flushdns; ping -n 1 grupo2.aula.local      # resuelve a 192.168.195.12
```

## 7. Reiniciar la máquina entera

**pro**
```bash
sudo reboot
# al volver, sin arrancar nada a mano:
systemctl is-enabled tablon-api nginx postgresql     # enabled ×3
systemctl is-active tablon-api nginx postgresql      # active ×3
curl -sS http://localhost/api/version                # 1.0.0 · produccion
sudo journalctl -u tablon-api -n 5 --no-pager
```

Registro tras el reinicio (`journalctl`):
```
17:31:54 Stopped tablon-api.service - API del tablon de avisos.
-- Boot --
17:32:22 Started tablon-api.service - API del tablon de avisos.
17:32:25 Base de datos disponible
17:32:25 API del tablon escuchando en el puerto 3000
17:32:25 Version 1.0.0 (sin-commit) en entorno produccion
```

## 8. Comprobación final

**dev**
```bash
curl --max-time 3 http://192.168.195.12:3000/api/version   # timed out: el 3000 sigue cerrado
curl -sS http://grupo2.aula.local/api/version              # 1.0.0 · produccion, a través de Nginx
```

Navegador de mi equipo en `http://grupo2.aula.local`: «API conectada», los 3 avisos y abajo `v1.0.0 · sin-commit · produccion`.

Capturas: `tablon1.png` y `tablon2.png`.

## Qué no se sube

- El `.tgz`: los artefactos se construyen, no se versionan (`*.tgz` en `.gitignore`).
- El `.env` de producción: arriba están las claves, no los valores secretos.
