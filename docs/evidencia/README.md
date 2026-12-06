# Evidencia

Capturas del clúster real, para respaldar lo que dicen los documentos. Todas están sanitizadas:
sin IPs, sin dominios, sin nombres de usuario, sin credenciales.

## Qué capturar

| Archivo | Comando | Qué demuestra |
|---|---|---|
| `01-nodo-ready.png` | `kubectl get nodes -o wide` | El nodo está `Ready` con su versión |
| `02-dns-pods.png` | `kubectl -n infra get deploy,pods,pvc` | Deployment `1/1`, PVC `Bound` |
| `03-dns-services.png` | `kubectl -n infra get svc` | Service LoadBalancer con IP externa |
| `04-dns-query.png` | `dig @<node-ip> example.com +short` | El DNS resuelve |
| `05-ha-pods.png` | `kubectl -n iot get pods -o wide` | Pod `1/1` con IP del nodo (hostNetwork) |
| `06-ha-pvc.png` | `kubectl -n iot get pvc` | Volumen provisionado y `Bound` |
| `07-eventos.png` | `kubectl -n iot describe pod ... \| tail` | Probes y eventos del ciclo de vida |

## Qué ocultar antes de subir

- La columna `INTERNAL-IP` / `EXTERNAL-IP`: reemplazar por `<node-ip>` o recortar la captura.
- El nombre de host si es identificable: se puede dejar si es genérico.
- Cualquier línea con `password`, `token`, `secret` o una URL con credenciales.
- La barra del navegador con un dominio real, si se captura la UI.

## Regla

Si una captura necesita explicar un secreto para entenderse, no sirve como evidencia. Se elige
otra vista del mismo hecho.
