# TODO — nassistant

Agente de diagnóstico del homelab KSAFNV. Contexto completo en [`explicacion/`](explicacion/) y [`CLAUDE.md`](CLAUDE.md).

## Agente (core)
- [ ] Esqueleto FastAPI del agente diagnóstico.
- [ ] Tools read-only vía `tecnativa/docker-socket-proxy` (solo lectura, `tcp://socket-proxy:2375`, nunca `docker.sock` directo): `docker_ps`, `docker_logs`, `docker_inspect`, `read_compose`, `disk_usage`.
- [ ] Área de staging para propuestas human-in-the-loop (el agente propone, un humano aprueba/aplica).
- [ ] Integración Open WebUI + notificaciones por Telegram.
- [ ] Lógica de detección proactiva (avisar de problemas antes de que se noten) y de propuesta de mejoras basadas en el contexto acumulado.

## Integración con el homelab
- [ ] Definir el `docker-compose.yml` de nassistant siguiendo el patrón Traefik del stack (ver `explicacion/homelab-context.md`).
- [ ] Conectar con la config versionada del homelab (repo `homelab`, ver TODO del workspace) para `read_compose`.
- [ ] Vigilar los pendientes activos del homelab que el agente puede monitorizar (Sonarr dual-ES, Bazarr, Backrest, montaje de AdGuard/Uptime Kuma/Homepage/Paperless/Firefly — ver `explicacion/homelab-context.md`).

## Notas
- Constraint permanente: contenido multimedia en español o dual ES-EN, sin subtítulos (pareja no técnica usa Jellyfin/Immich).
- Repo privado.
