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


A1.6 Actualización de versión, vuelta atrás y medición de disponibilidad
Objetivo: medir cuántos segundos se queda sin servicio la aplicación al desplegar a mano. Secuencia: 1.0.0 → 1.1.0 → 1.0.0 → 1.1.0.

1. Preparación de la versión 1.1.0, empaquetado y envío (dev-grupo7)
Elemento	Valor
Cambio visible	Cabecera de web/index.html: <h1>Tablón de avisos del aula</h1>
Número de versión	1.1.0 (npm version 1.1.0 --no-git-tag-version en api/package.json)
Commit	2df0a9f
Artefacto	~/artefactos/tablon-1.1.0.tgz (excluyendo api/.env)
Comandos ejecutados en dev-grupo7 para modificar el código, subir la versión, generar el artefacto y transferirlo a producción:

Modificar la cabecera en web/index.html:

cd ~/tablon-avisos/web
nano index.html
Se cambia el título del <h1> a Tablón de avisos del aula.

Incrementar la versión en api/package.json y registrar el commit:

cd ~/tablon-avisos/api && npm version 1.1.0 --no-git-tag-version && cd ..
git commit -am "Version 1.1.0: título de la cabecera"
Empaquetar el artefacto sin incluir el .env de desarrollo:

tar czf ~/artefactos/tablon-1.1.0.tgz --exclude=api/.env api web
Enviar el paquete a pro:

scp ~/artefactos/tablon-1.1.0.tgz grupo7@192.168.205.17:/tmp/
2. Testigo de disponibilidad (testigo.sh)
Se ejecuta en dev-grupo7 (~/medicion/testigo.sh) durante toda la prueba (938 s). Cada segundo consulta la API y anota hora y código HTTP; lo muestra en pantalla y lo guarda en testigo.txt mediante tee:

while true; do
  echo "$(date +%T) $(curl -s -o /dev/null -w '%{http_code}' http://grupo7.aula.local/api/version)"
  sleep 1
done | tee testigo.txt
Resultado: testigo.txt (entregado en infra/testigo.txt), una línea HH:MM:SS código por segundo.
Criterio de corte: cualquier código distinto de 200 (incluido 000, fallo de conexión).
3. Procedimiento de cada despliegue (pro-grupo7)
Comandos ejecutados en pro-grupo7 (192.168.205.17) para desplegar la versión 1.1.0 conservando .env y web/config.js:

Parar el servicio:

sudo systemctl stop tablon-api
Extraer el artefacto en /opt/tablon sin sobrescribir api/.env ni web/config.js:

sudo tar xzf /tmp/tablon-1.1.0.tgz -C /opt/tablon --exclude=api/.env --exclude=web/config.js
Restaurar el propietario recursivo a tablon:tablon:

sudo chown -R tablon:tablon /opt/tablon
Actualizar APP_VERSION en /opt/tablon/api/.env:

sudo sed -i 's|^APP_VERSION=.*|APP_VERSION=1.1.0|' /opt/tablon/api/.env
Arrancar de nuevo el servicio:

sudo systemctl start tablon-api
Comprobar la versión desplegada:

curl -s http://localhost/api/version
Para la vuelta atrás a 1.0.0 se repite exactamente este mismo bloque usando /tmp/tablon-1.0.0.tgz en el paso 2 y APP_VERSION=1.0.0 en el paso 4.

4. Resultados
Operación	Versión	Franja medida (testigo.txt)	Duración total	Segundos sin servicio
1. Primer despliegue	1.0.0 → 1.1.0	17:16:44 – 17:17:46	63 s	63 s
2. Vuelta atrás	1.1.0 → 1.0.0	17:19:15 – 17:19:29	15 s	15 s
3. Segundo despliegue	1.0.0 → 1.1.0	17:19:51 – 17:20:23	33 s	33 s
Total	—	—	111 s	111 s
Disponibilidad durante la medición: (938 − 111) / 938 ≈ 88,2 %.

Tabla completa y evidencias: infra/medicion.md.

5. Comparación: primer frente a segundo despliegue
El primer despliegue tuvo 63 s sin servicio y el segundo 33 s: 30 s menos (casi la mitad).
El procedimiento y el artefacto eran los mismos, así que la diferencia viene de la ejecución manual: la primera vez fuimos consultando la guía y ejecutando comando a comando, mientras que en el segundo despliegue ya conocíamos el orden exacto y encadenamos las órdenes.
La vuelta atrás (15 s) fue la más corta porque el artefacto tablon-1.0.0.tgz ya estaba transferido en /tmp de pro-grupo7 y reutilizamos los comandos del historial de terminal.
Conclusión: el corte depende del tiempo humano entre stop y start, no del tiempo técnico de arrancar la API.
6. Problemas encontrados al desplegar a mano
#	Problema	Consecuencia
1	La API se para antes de extraer y no vuelve hasta acabar todos los pasos	Corte inevitable de decenas de segundos
2	tar con sudo deja ficheros de root	Sin chown -R tablon:tablon la API no arranca o no lee los ficheros
3	APP_VERSION se edita a mano en .env	La versión mostrada puede no coincidir con el artefacto
4	Transferencia manual por scp a /tmp	Pasos repetidos y fáciles de equivocar (ruta, IP, artefacto)
5	No hay comprobación automática (health check)	Solo sabemos que volvió el servicio mirando testigo.txt o con curl
6	La vuelta atrás exige repetir todo el proceso	El rollback no es un solo paso
7. Propuesta razonada para reducir el corte
Qué lo provoca. La API está parada durante todo el bloque extraer → chown → editar .env → arrancar, y todo se hace a mano. El corte es el tiempo de esos pasos, no el de arrancar Node.

Propuesta: despliegue por versiones con enlace simbólico y script.

Preparar sin parar nada: extraer en /opt/tablon/releases/1.1.0 con permisos y .env listos (el .env y config.js compartidos viven fuera de las releases y se enlazan).

Enlace current: /opt/tablon/current apunta a la release activa; systemd y Nginx usan current.

Conmutar al instante. El corte se reduce al reinicio de la API (1–3 s):

ln -sfn /opt/tablon/releases/1.1.0 /opt/tablon/current
sudo systemctl restart tablon-api
Rollback en un paso: repetir el paso anterior apuntando a la release previa, que sigue en disco (sin scp ni extracción).

Script desplegar.sh con comprobación final (curl /api/version debe devolver la versión esperada) para eliminar el factor humano.

Mejora adicional: el front estático lo sirve Nginx y no necesita parar la API; con dos instancias (puertos 3000 y 3001) y un upstream en Nginx se podría llegar a corte cero (blue-green).

Resultado esperado: pasar de 33–63 s a unos pocos segundos, independientemente de quién ejecute el despliegue. Se validaría repitiendo la medición con testigo.sh.

Guía paso a paso de la actualización y la medición (A6.1 a A6.3)
A6.1 — Preparar la 1.1.0 y lanzar el testigo
Conectar por SSH a dev-grupo7:

ssh grupo7@192.168.205.7
Hacer un cambio visible en el cliente web. En ~/tablon-avisos de dev, localizar la línea del <h1>:

grep -n "<h1>" web/index.html
Modificarla con sed (añadir "del aula"):

sed -i 's|<h1>Tablón de avisos</h1>|<h1>Tablón de avisos del aula</h1>|' web/index.html
Comprobar el resultado:

grep -n "<h1>" web/index.html
Subir la versión y registrar el cambio en Git (--no-git-tag-version evita crear etiqueta):

cd api && npm version 1.1.0 --no-git-tag-version && cd ..
git commit -am "Version 1.1.0: título de la cabecera"
Construir tablon-1.1.0.tgz. Instalar dependencias de producción, volver a la raíz y empaquetar excluyendo api/.env (igual que en la A5):

cd api && npm ci --omit=dev && cd ..
tar czf ~/artefactos/tablon-1.1.0.tgz --exclude=api/.env api web
Comprobar que están ambos paquetes (1.0.0 y 1.1.0). El 1.0.0 es necesario para la vuelta atrás; si se borró, hay que reconstruirlo antes de medir:

ls -lh ~/artefactos
Crear testigo.sh en una carpeta aparte (~/medicion) en dev, para no tener que teclearlo tres veces:

mkdir -p ~/medicion && cd ~/medicion
nano testigo.sh
Contenido (guardar con Ctrl+O, Enter y salir con Ctrl+X):

while true; do
  echo "$(date +%T) $(curl -s -o /dev/null -w '%{http_code}' http://grupo7.aula.local/api/version)"
  sleep 1
done | tee testigo.txt
Comprobar la resolución del nombre del grupo (se añadió a /etc/hosts en la A5; sin eso el testigo marcaría 000):

getent hosts grupo7.aula.local
Poner en marcha el testigo y dejarlo corriendo en esa terminal durante toda la sesión:

bash testigo.sh
A6.2 — Los tres despliegues cronometrados (en pro)
Conectar por SSH a pro-grupo7:

ssh grupo7@192.168.205.17
Primer despliegue de la 1.1.0 (testigo y cronómetro ya en marcha en dev).

Antes, enviar el artefacto desde dev a pro:

scp ~/artefactos/tablon-1.1.0.tgz grupo7@192.168.205.17:/tmp/
Parar el servicio. Desde este instante empieza el corte y el testigo pasa de 200 a 502 (Nginx responde, pero detrás no hay nadie):

sudo systemctl stop tablon-api
Extraer sin pisar .env ni config.js. Sin esos --exclude volverías a tener la configuración de desarrollo:

sudo tar xzf /tmp/tablon-1.1.0.tgz -C /opt/tablon --exclude=api/.env --exclude=web/config.js
Corregir el propietario:

sudo chown -R tablon:tablon /opt/tablon
Actualizar APP_VERSION (el número que muestra /api/version está escrito a mano en el .env):

sudo sed -i 's|^APP_VERSION=.*|APP_VERSION=1.1.0|' /opt/tablon/api/.env
Arrancar el servicio. El testigo volverá a 200 unos segundos después, marcando el fin del corte; todo lo tardado entre stop y start es tiempo sin servicio:

sudo systemctl start tablon-api
Comprobar la respuesta de /api/version antes de abrir el navegador para ver el cambio y parar el cronómetro de este tramo:

curl -s http://localhost/api/version
Volver atrás a la 1.0.0. Copiar de nuevo tablon-1.0.0.tgz desde dev a /tmp de pro:

scp ~/artefactos/tablon-1.0.0.tgz grupo7@192.168.205.17:/tmp/
Con el cronómetro en marcha, parar el servicio:

sudo systemctl stop tablon-api
Extraer el paquete anterior sin pisar .env ni config.js:

sudo tar xzf /tmp/tablon-1.0.0.tgz -C /opt/tablon --exclude=api/.env --exclude=web/config.js
Ajustar el propietario:

sudo chown -R tablon:tablon /opt/tablon
Devolver APP_VERSION a 1.0.0 (si se olvida, el código es el viejo pero el número seguiría diciendo 1.1.0):

sudo sed -i 's|^APP_VERSION=.*|APP_VERSION=1.0.0|' /opt/tablon/api/.env
Arrancar el servicio:

sudo systemctl start tablon-api
Verificar:

curl -s http://localhost/api/version
Esto es posible porque se guardó tablon-1.0.0.tgz; sin él no hay vuelta atrás y habría que reconstruirlo desde el código.

Segundo despliegue de la 1.1.0 (con cronómetro). Debería salir más rápido, al tener ya práctica y el paquete listo.

sudo systemctl stop tablon-api
sudo tar xzf /tmp/tablon-1.1.0.tgz -C /opt/tablon --exclude=api/.env --exclude=web/config.js
Corregir el propietario y actualizar APP_VERSION en una misma línea:

sudo chown -R tablon:tablon /opt/tablon && sudo sed -i 's|^APP_VERSION=.*|APP_VERSION=1.1.0|' /opt/tablon/api/.env
Arrancar y comprobar encadenando ambos comandos:

sudo systemctl start tablon-api && curl -s http://localhost/api/version
A6.3 — Contar los segundos sin servicio (en dev)
Conectar por SSH a dev-grupo7:

ssh grupo7@192.168.205.7
Parar el testigo y contar las líneas totales. Pulsar Ctrl+C para detener testigo.sh; testigo.txt queda con una línea por cada segundo de la sesión:

wc -l testigo.txt
Resultado esperado: 938 testigo.txt.

Contar el total de segundos sin servicio. Se invierte la búsqueda con -v y se cuentan las líneas con -c:

grep -vc ' 200$' testigo.txt
Resultado esperado: 111 (las tres operaciones sumadas).

Separar los segundos sin servicio por operación. Se filtra por las franjas horarias anotadas y se cuentan las líneas con wc -l.

Primera operación (resultado esperado: 63):

awk '$1>="17:16:44" && $1<="17:17:46" && $2!="200"' testigo.txt | wc -l
Segunda operación, vuelta atrás (resultado esperado: 15):

awk '$1>="17:19:15" && $1<="17:19:29" && $2!="200"' testigo.txt | wc -l
Tercera operación (resultado esperado: 33):

awk '$1>="17:19:51" && $1<="17:20:23" && $2!="200"' testigo.txt | wc -l
