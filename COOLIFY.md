# Desplegar openGym v1.4.5 en Coolify

Este repo es un clon de [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) en el tag
`v1.4.5` (licencia AGPL-3.0), con un `docker-compose.coolify.yml` añadido para Coolify.

## Opción rápida: pegar el compose (sin código fuente)

Usa `docker-compose.coolify-images.yml` (o `docker-compose.coolify.txt`, que es lo mismo):
**+ New → Docker Compose Empty**, pega el contenido, pon el dominio del servicio **web** como en
el paso 3 de abajo y despliega. Usa las imágenes publicadas `ghcr.io/duartesantos8/opengym-*:1.4.5`.

`docker-compose.coolify.yml` en cambio **construye desde el código**, así que solo funciona
desplegando desde el repositorio (pasos siguientes); pegado suelto falla con
`lstat .../web: no such file or directory`.

## Pasos (desde el repositorio)

1. **Coolify → Projects → (tu proyecto) → + New → Private Repository (GitHub App)**
   (o *Public Repository* si el repo es público) y elige `cesbussiness/opengym`, rama `main`
   (o la rama donde esté este archivo).
2. **Build Pack:** `Docker Compose`.
   **Docker Compose Location:** `/docker-compose.coolify.yml`.
3. En el servicio **web**, en *Domains*, pon tu dominio **con el puerto 80**:
   `https://gym.cidtienda.com:80`
   (el `:80` indica a Coolify el puerto interno del contenedor; la URL pública sigue siendo HTTPS).
   El servicio **api** no necesita dominio.
4. **Environment Variables**: `RP_ID=gym.cidtienda.com` y `ORIGIN=https://gym.cidtienda.com`
   ya vienen por defecto en el compose; solo hay que tocarlas si cambias de dominio.

   Opcionales: `RP_NAME`, `FIRST_USER_ADMIN` (por defecto `1`), `PASSWORD_LOGIN`,
   `ADMIN_UIDS`, `MEDIA_VIDEO_MAX_MB`, `VAPID_SUBJECT`.
   La lista completa y su explicación está en `.env.example`.
5. En el DNS de `cidtienda.com`, crea un registro **A** `gym` → IP del servidor de Coolify (si usas Cloudflare, en modo *DNS only* hasta que Coolify emita el certificado) y pulsa **Deploy**.
6. Abre `https://gym.cidtienda.com` y **crea tu perfil enseguida**: con `FIRST_USER_ADMIN=1` el
   primer perfil creado será el administrador.

## Registro solo con invitación

El compose trae `INVITE_ONLY=1`: para crear un perfil hace falta un código de invitación del panel de
administración. **En una instalación vacía nadie puede registrarse**, así que la primera vez:

1. En Coolify, pon la variable `INVITE_ONLY=0` y despliega.
2. Crea tu perfil (será el administrador).
3. Borra la variable `INVITE_ONLY` (vuelve al `1` del compose) y redespliega.

Después genera los códigos en **Ajustes → Cuenta → Panel de administración**.

## Idioma

La app arranca en **español** (`DEFAULT_LANG=es`): pantallas de acceso, perfiles nuevos y los
nombres e instrucciones de los ejercicios. Cada usuario puede cambiarlo en
**Ajustes → Unidades e idioma → Idioma**. Los perfiles que ya hubieran elegido otro idioma lo conservan.

## Recursos

- **CPU / RAM**: 1 CPU y 512 MB en total, repartidos así: `api` 0,75 CPU / 384 MB y `web` 0,25 CPU / 128 MB (sin swap).
  Se definen en `docker-compose.coolify.yml` (`cpus`, `mem_limit`); para cambiarlos, edita ese archivo.
- **Disco (~1 GB)**: Docker no puede limitar el tamaño de un volumen en un servidor normal, así que el uso
  se acota con los límites de la propia app: `MEDIA_QUOTA_MB=150` (fotos/vídeos por perfil),
  `MEDIA_VIDEO_MAX_MB=50`, `AUDIT_MAX=2000` y logs de 30 MB como máximo por contenedor.
  Con 5 perfiles usando toda su cuota multimedia serían ~750 MB; si vas a tener más usuarios, baja
  `MEDIA_QUOTA_MB` (o `MEDIA_UPLOADS=0` para desactivar las subidas).

## Notas

- **Passkeys** solo funcionan por HTTPS y ligadas al dominio exacto: si `RP_ID`/`ORIGIN` no
  coinciden con el dominio configurado, el login falla.
- **Datos**: se guardan en el volumen `opengym-data` (`/data` en el contenedor api). Configura
  backups de ese volumen en Coolify (o `docker run --rm -v <volumen>:/data alpine tar czf - /data`).
- **Subida de vídeos**: Traefik corta las peticiones a los 60 s por defecto. Si subes vídeos
  grandes desde el móvil, sube `readTimeout` del entrypoint `https` en la configuración del proxy
  de Coolify (`--entrypoints.https.transport.respondingTimeouts.readTimeout=600s`).
- **AI Coach** (opcional): añade la variable `API_TARGET=coach` y redepliega.
- No pongas middlewares CORS en el proxy para esta app (ver `docs/SELF_HOSTING.md`).
- La primera build tarda varios minutos (el frontend incluye más de 5.600 animaciones de ejercicios).
