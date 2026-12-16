# Medición del despliegue manual (A6)

Autor: Alex · Grupo 2 · Testigo en `dev.grupo2` contra `http://grupo2.aula.local/api/version` · Producción en `pro.grupo2`

Fecha: 11 de diciembre de 2026. Fichero del testigo: [`testigo.txt`](testigo.txt) (1454 líneas, una por segundo; las mediciones van de 17:51 a 18:01 y el resto es el testigo corriendo hasta que se paró).

## Resultado

| Operación | Duración total | Segundos sin servicio |
|---|---|---|
| 1 · Primer despliegue de la 1.1.0 | 59 s (17:51:12 → 17:52:11) | 9 s (502 de 17:51:49 a 17:51:57) |
| 2 · Vuelta atrás a la 1.0.0 | 34 s (17:57:04 → 17:57:38) | 10 s (502 de 17:57:22 a 17:57:31) |
| 3 · Segundo despliegue de la 1.1.0 | 41 s (18:00:08 → 18:00:49) | 9 s (502 de 18:00:22 a 18:00:30) |

- **Duración total**: desde la primera orden (`date +%T` en pro, antes del `scp`) hasta que el tablón se comprueba en el navegador con la versión correcta. La hora de comprobación sale del registro de Nginx (la recarga `GET /` del navegador), porque la hora de fin escrita a mano la tomé tarde en dos de las tres operaciones.
- **Segundos sin servicio**: líneas del testigo que no acaban en `200` dentro de cada operación. En las tres fueron `502`: Nginx contestaba, pero la API estaba parada entre el `stop` y el `start`.
- El segundo despliegue de la 1.1.0 tardó 18 s menos que el primero, pero el corte fue el mismo (9 s): lo que se acelera es teclear, no el hueco entre `stop` y `start`.

Número a guardar para la UD4: **unos 40-60 s por despliegue y 9-10 s sin servicio cada vez**.

## Cómo se midió

**dev** (`~/medicion/testigo.sh`, lanzado en una pestaña aparte antes de empezar y parado al final con Ctrl+C):
```bash
while true; do
  echo "$(date +%T) $(curl -s -o /dev/null -w '%{http_code}' http://grupo2.aula.local/api/version)"
  sleep 1
done | tee testigo.txt
```

Procedimiento de cada operación (el de la A5, cambiando la versión):

**pro** `date +%T` → **dev** `scp ~/artefactos/tablon-X.Y.Z.tgz alex@192.168.195.12:/tmp/` → **pro**:
```bash
sudo systemctl stop tablon-api
sudo tar xzf /tmp/tablon-X.Y.Z.tgz -C /opt/tablon --exclude=api/.env --exclude=web/config.js
sudo chown -R tablon:tablon /opt/tablon && sudo sed -i 's/^APP_VERSION=.*/APP_VERSION=X.Y.Z/' /opt/tablon/api/.env
sudo systemctl start tablon-api && sleep 3 && curl -s http://localhost/api/version
```
→ navegador en `http://grupo2.aula.local` con Ctrl+F5 (título y versión del pie).

Recuento de cortes (**dev**):
```bash
awk '$1>="17:51:12" && $1<="17:52:18" && $2!="200"' ~/medicion/testigo.txt
awk '$1>="17:57:04" && $2!="200"' ~/medicion/testigo.txt
awk '$1>="18:00:08" && $2!="200"' ~/medicion/testigo.txt
```

Horas de comprobación en el navegador (**pro**):
```bash
sudo grep '"GET / ' /var/log/nginx/access.log | awk '{print $4}' | tail -8
```

La 1.1.0 cambia el título de la cabecera (`Tablón de avisos del grupo 2`) y sube la versión con `npm version 1.1.0 --no-git-tag-version` (commit `9baf69d`).
```bash
sudo sed -i 's#<h1>.*</h1>#<h1>recuperacion</h1>#' /opt/tablon/web/index.html
```

## Problemas encontrados al desplegar a mano

1. **El paquete pisa la configuración de producción.** El `.tgz` lleva `web/config.js` con `localhost:3000`. Sin `--exclude=web/config.js` (y `--exclude=api/.env`) el tablón vuelve a apuntar a desarrollo. Lo vi antes de desplegar con `tar tzf`.
2. **La versión que anuncia `/api/version` no cambia sola.** Sale de `APP_VERSION` en el `.env`, escrito a mano: hay que tocarlo en cada despliegue y también al volver atrás. Si se olvida, el código es el viejo y el número sigue diciendo 1.1.0.
3. **Un 200 no demuestra que la versión sea la buena.** El testigo solo ve códigos HTTP. Tras cada operación hubo que comprobar `version` y `entorno` con `curl` y abrir el navegador.
4. **El paquete anterior había desaparecido de pro.** Estaba en `/tmp` y se borró al reiniciar en la A5: para volver a la 1.0.0 hubo que copiarlo otra vez desde dev. La única vuelta atrás es haber guardado `tablon-1.0.0.tgz` en dev.
5. **Me equivoqué de máquina.** El primer intento de vuelta atrás lo tecleé en la pestaña de dev en lugar de la de pro: todas las órdenes fallaron (no hay paquete en `/tmp`, ni usuario `tablon`, ni servicio) y hubo que repetirlo. Con tres pestañas abiertas es fácil confundirse.
6. **Corte de servicio garantizado.** Entre `stop` y `start` la API no existe: 9-10 s de `502` en cada operación, aunque los comandos sean cortos. La API además tarda unos segundos en conectar con PostgreSQL al arrancar.
7. **Medir a mano es poco fiable.** Las horas de fin con `date` las tomé tarde; tuve que reconstruirlas con el registro de Nginx.
8. **La caché del navegador engaña.** Sin Ctrl+F5 el navegador puede seguir mostrando la versión anterior del cliente web.
9. **`scp` pide la contraseña de pro en cada copia**, porque dev no tiene clave en pro: es tiempo añadido y un paso más donde equivocarse.
