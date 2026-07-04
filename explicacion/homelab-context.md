# Homelab Context — KSAFNV

## Hardware
- **NAS**: UGreen DXP4800 Plus
- **CPU**: Intel N100 (QuickSync Gen 12, aceleración hardware disponible)
- **Discos**:
  - `/volume1` — SSD (configs Docker, datos Nextcloud)
  - `/volume2` — HDD 12TB (media: Peliculas, Series, Musica, Libros, Fotos)
  - `/volume3` — HDD 12TB (downloads activos)
  - SSD caché para volume2
- **Usuario**: `balam`, `uid=1000`, `gid=10 (admin)`
- **Red**: UCG Max con Wireguard VPN configurado

## Infraestructura Docker
- **Runtime**: Docker Compose v2, `name:` a nivel de proyecto
- **Reverse proxy**: Traefik v3.2 detrás de `tecnativa/docker-socket-proxy`
- **Red externa**: `proxy` (external: true en todos los composes)
- **DNS/Certs**: Cloudflare DNS challenge, certresolver `letsencrypt`
- **Dominio**: `*.ksafnv.es`
- **Socket proxy**: `tcp://socket-proxy:2375`
- **Config dinámica Traefik**: `./cfg/dynamic/` (para servicios con network_mode: host)

## Patrón de labels Traefik (estándar para todos los servicios)
```yaml
labels:
  - traefik.enable=true
  - traefik.http.services.NOMBRE.loadbalancer.server.port=PUERTO
  - traefik.http.routers.NOMBRE.entrypoints=web
  - traefik.http.routers.NOMBRE.rule=Host(`${NOMBRE_FQDN}`)
  - traefik.http.middlewares.NOMBRE-https-redirect.redirectscheme.scheme=websecure
  - traefik.http.routers.NOMBRE.middlewares=NOMBRE-https-redirect
  - traefik.http.routers.NOMBRE-secure.entrypoints=websecure
  - traefik.http.routers.NOMBRE-secure.rule=Host(`${NOMBRE_FQDN}`)
  - traefik.http.routers.NOMBRE-secure.tls=true
  - traefik.http.routers.NOMBRE-secure.tls.certresolver=letsencrypt
```

## Convenciones
- Variables de entorno via `.env` — Docker Compose carga automáticamente, NO usar `env_file:`
- FQDNs siempre como variables: `${SERVICIO_FQDN}`
- linuxserver.io containers: `PUID=1000`, `PGID=10` siempre explícitos
- Nextcloud usa `www-data` (uid/gid 33) para permisos de carpeta de datos
- Home Assistant usa `network_mode: host` + config dinámica de Traefik en `hassio.yml`
- `traefik.enable=false` en contenedores con `network_mode: host`

## Servicios desplegados

| Servicio | FQDN | Puerto | Stack |
|----------|------|--------|-------|
| Jellyfin | jellyfin.ksafnv.es | 8096 | media |
| Immich | fotos.ksafnv.es | 2283 | immich |
| Navidrome | navidrome.ksafnv.es | 4533 | media |
| Kavita | kavita.ksafnv.es | 5000 | media |
| Prowlarr | prowlarr.ksafnv.es | 9696 | mediarr |
| Radarr | radarr.ksafnv.es | 7878 | mediarr |
| Sonarr | sonarr.ksafnv.es | 8989 | mediarr |
| Bazarr | bazarr.ksafnv.es | 6767 | mediarr |
| Lidarr | lidarr.ksafnv.es | 8686 | mediarr |
| qBittorrent | dlr.ksafnv.es | 8090 | downloader |
| Gluetun | — | — | downloader |
| Nextcloud | drive.ksafnv.es | 80 | nextcloud |
| Vaultwarden | vault.ksafnv.es | 80 | vaultwarden |
| Home Assistant | hassio.ksafnv.es | 8123 | homeassistant |
| Backrest | backrest.ksafnv.es | 9898 | backrest |

## Rutas importantes
- `/volume2/Peliculas` — películas (Radarr, Jellyfin)
- `/volume2/Series` — series (Sonarr, Jellyfin)
- `/volume2/Musica` — música (Lidarr, Navidrome)
- `/volume2/Libros` — libros (Kavita)
- `/volume2/Fotos` — fotos (Immich External Library)
- `/volume3/Downloads` — descargas activas qBittorrent
- `/volume1/NextCloudData` — datos Nextcloud (chown 33:33)
- `./config` relativo — configs de cada servicio en SSD

## VPN
- **Proveedor**: Mullvad via Gluetun (Wireguard)
- **Servidor**: Spain (Netherlands como fallback)
- **Uso**: Solo qBittorrent pasa por Gluetun (`network_mode: "service:gluetun"`)
- **Labels Traefik**: van en Gluetun, no en qBittorrent
- **WEBUI_PORT**: 8090

## Lecciones aprendidas / Gotchas
- Gluetun necesita `WIREGUARD_ADDRESSES` real del config de Mullvad, no `10.64.0.1/32`
- Home Assistant con `network_mode: host` requiere fichero dinámico en Traefik y `traefik.enable=false`
- HA necesita en `configuration.yaml`: `http.use_x_forwarded_for: true` y `trusted_proxies: 172.0.0.0/8`
- Vaultwarden `ADMIN_TOKEN` con hash Argon2 debe ir entre comillas simples en `.env`
- Nextcloud datos necesitan `chown -R 33:33` y fichero `.ncdata` en la raíz
- linuxserver.io: `PUID/PGID` no se heredan, hay que declararlos explícitamente
- Traefik v3: `maxRequestBodySize` no soportado en middleware buffering — eliminado de Immich
- Middleware names deben coincidir exactamente — typos causan bad gateway
- `network_mode: host` en Docker impide usar red `proxy` — usar config dinámica de Traefik
- qBittorrent con Gluetun: conectar Radarr/Sonarr a host `gluetun`, no `qbittorrent`
- Immich: crear subcarpetas con fichero `.immich` antes de arrancar si se cambia UPLOAD_LOCATION

## Pendiente
- Sonarr — afinar búsqueda automática y dual ES
- Bazarr — conectar con Radarr/Sonarr y configurar proveedores de subtítulos
- Jellyfin — acceso remoto para madre (Smart TV)
- UCG Max — adoptar AP y switch pendientes
- Backrest — configurar repositorios y schedules
- Traefik — ya es v3.2, revisar todos los composes para aprovechar features v3
- Home Assistant + HACS — configurar
- AdGuard Home — montar
- Uptime Kuma — montar
- Homepage — dashboard
- Paperless-ngx — montar
- Firefly III — finanzas personales

## Contexto personal
- Pareja no técnica — priorizar UX bonita y simple
- Jellyfin para ella: contenido en español/dual, sin subtítulos
- Immich para fotos compartidas
- Vaultwarden para gestión de contraseñas de los dos
- Notificaciones Telegram cuando Radarr descarga
- Custom Format dual ES activo en Radarr
