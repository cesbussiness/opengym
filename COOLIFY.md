# Desplegar openGym v1.4.5 en Coolify

Este repo es un clon de [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) en el tag
`v1.4.5` (licencia AGPL-3.0), con un `docker-compose.coolify.yml` añadido para Coolify.

## Pasos

1. **Coolify → Projects → (tu proyecto) → + New → Private Repository (GitHub App)**
   (o *Public Repository* si el repo es público) y elige `cesbussiness/opengym`, rama `main`
   (o la rama donde esté este archivo).
2. **Build Pack:** `Docker Compose`.
   **Docker Compose Location:** `/docker-compose.coolify.yml`.
3. En el servicio **web**, en *Domains*, pon tu dominio **con el puerto 80**:
   `https://gym.tudominio.com:80`
   (el `:80` indica a Coolify el puerto interno del contenedor; la URL pública sigue siendo HTTPS).
   El servicio **api** no necesita dominio.
4. **Environment Variables** (obligatorias):

   | Variable | Valor |
   |---|---|
   | `RP_ID` | `gym.tudominio.com` (solo el host, sin `https://`) |
   | `ORIGIN` | `https://gym.tudominio.com` (sin barra final) |

   Opcionales: `RP_NAME`, `FIRST_USER_ADMIN` (por defecto `1`), `INVITE_ONLY`, `PASSWORD_LOGIN`,
   `DEFAULT_LANG` (p. ej. `es`), `ADMIN_UIDS`, `MEDIA_VIDEO_MAX_MB`, `VAPID_SUBJECT`.
   La lista completa y su explicación está en `.env.example`.
5. Apunta el DNS del dominio (registro A) a la IP del servidor de Coolify y pulsa **Deploy**.
6. Abre `https://gym.tudominio.com` y **crea tu perfil enseguida**: con `FIRST_USER_ADMIN=1` el
   primer perfil creado será el administrador.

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
