# nassistant — CLAUDE.md

Agente de diagnóstico del homelab KSAFNV. Lee el estado real del NAS (contenedores, discos, logs), detecta problemas antes de que se noten, y **propone** mejoras para que Mario/Balam las apruebe — nunca actúa sobre el sistema por su cuenta.

## Fuente de verdad del homelab

El contexto completo del NAS que este agente monitoriza vive en [`explicacion/`](explicacion/):
- **[`explicacion/homelab-context.md`](explicacion/homelab-context.md)** — hardware, stack Docker, patrón de labels Traefik, servicios desplegados, rutas, VPN, gotchas y pendientes. **Leerlo entero antes de tocar nada relacionado con el homelab.**
- **[`explicacion/LEEME-PRIMERO.md`](explicacion/LEEME-PRIMERO.md)** — briefing de traspaso (origen: conversación previa en claude.ai) sobre la relación de trabajo y el arranque del proyecto.

No dupliques el contenido de esos ficheros aquí; son la referencia canónica. Este `CLAUDE.md` solo enmarca el agente.

## Arquitectura del agente (intención)

- **Stack**: Python/FastAPI. Interfaz vía Open WebUI y notificaciones por Telegram.
- **Frontera de seguridad (no negociable)**: todo acceso al daemon Docker pasa por `tecnativa/docker-socket-proxy` en modo **solo lectura** (`tcp://socket-proxy:2375`). Nunca montar `/var/run/docker.sock` directo.
- **Tools read-only**: `docker_ps`, `docker_logs`, `docker_inspect`, `read_compose`, `disk_usage`. El agente diagnostica y propone; los cambios los aplica un humano (human-in-the-loop), con área de staging para las propuestas.
- Encaja en la red externa `proxy` y el patrón Traefik del resto del stack (ver homelab-context).

## Homelab que monitoriza (resumen — detalle en explicacion/)

- **NAS**: UGreen DXP4800 Plus, Intel N100 (QuickSync Gen12). Usuario `balam` (uid=1000, gid=10).
- **Volúmenes**: `/volume1` SSD (configs Docker, Nextcloud) · `/volume2` HDD 12TB (media) · `/volume3` HDD 12TB (downloads).
- **Stack**: Docker Compose v2 · Traefik v3.2 tras docker-socket-proxy · red externa `proxy` · Cloudflare DNS challenge · dominio `*.ksafnv.es`.
- **Servicios** (15): Jellyfin, Immich, Navidrome, Kavita, Prowlarr, Radarr, Sonarr, Bazarr, Lidarr, qBittorrent (tras Gluetun/Mullvad), Nextcloud, Vaultwarden, Home Assistant, Backrest.
- **Pendientes activos que el agente puede vigilar/proponer**: afinar Sonarr dual-ES, conectar Bazarr, configurar Backrest (repos+schedules), y montar AdGuard Home / Uptime Kuma / Homepage / Paperless-ngx / Firefly III (ver lista completa en homelab-context "Pendiente").

## Constraint permanente (personal)

La pareja de Mario/Balam (no técnica) usa el sistema. Aplica siempre que se toque media:
- Contenido multimedia en **español o dual audio ES-EN**; **sin subtítulos**.
- Jellyfin (TV + móvil) e Immich (fotos) son las interfaces que ella usa — priorizar UX simple y estable ahí.

## Cómo trabajar aquí

- Ante un fallo, pedir/leer los **logs reales** antes de proponer soluciones — no diagnosticar por suposición (los gotchas de homelab-context muestran por qué: typos de middleware = 502 silencioso, PUID/PGID no heredados, etc.).
- Aplican las pautas de control del monorepo (ver `../../CLAUDE.md`): preguntar antes de acciones destructivas o sobre estado compartido, y ante ambigüedad de alcance.
- Este repo es **privado**.
