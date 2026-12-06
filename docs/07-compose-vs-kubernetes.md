# Docker Compose vs Kubernetes

Traducción concepto por concepto, para leer Kubernetes con el modelo mental de Compose.

## Equivalencias

| Docker Compose | Kubernetes | Nota |
|---|---|---|
| `services:` | **Deployment** | No creás Pods sueltos: declarás el estado y el controlador los crea |
| `image: nginx:1.27` | `containers[].image` | Mismo formato; en K8s conviene tag o digest, nunca `latest` |
| `container_name: miapp` | (no se fija) | Los nombres los genera el controlador: `miapp-7d9f-abc` |
| `restart: unless-stopped` | (implícito) | El controlador siempre mantiene el estado deseado |
| `replicas` (en swarm) | `spec.replicas` | Cuántas copias del Pod |
| `ports: "3000:3000"` | **Service** NodePort / LoadBalancer | Publicar en el host es un objeto aparte |
| `expose: "3000"` | `containerPort` | Informativo; no publica nada |
| `volumes: ./data:/data` | **PVC** + `volumeMounts` | El PVC pide disco; el mount dice dónde |
| `environment:` | `env` / **ConfigMap** / **Secret** | Lo no sensible a ConfigMap; lo sensible a Secret |
| `healthcheck:` | `readinessProbe` + `livenessProbe` | Readiness = ¿le mando tráfico? Liveness = ¿lo reinicio? |
| `networks: proxy` | **Service** ClusterIP | Comunicación por nombre dentro del clúster |
| `depends_on:` | (no existe) | Se resuelve con probes y reintentos, no con orden de arranque |
| `docker compose up -d` | `kubectl apply -f` | `apply` es idempotente |
| `docker compose ps` | `kubectl get pods` | |
| `docker compose logs -f` | `kubectl logs -f` | |
| `docker compose down` | `kubectl delete -f` | |
| `.env` | `.env` + Secret | K8s no lee `.env` solo: hay que crear el Secret |

## El caso del volumen (el error que cometí)

Compose:

```yaml
volumes:
  - ./adguard/conf:/opt/adguardhome/conf
  - ./adguard/work:/opt/adguardhome/work
```

Dos montajes, cada uno sobre un **subdirectorio**. El resto del directorio `/opt/adguardhome`
—donde vive el binario de la imagen— queda intacto.

Mi versión en Kubernetes:

```yaml
volumeMounts:
  - name: data
    mountPath: /opt/adguardhome      # ← monta el PADRE
```

Equivale a `-v ./data:/opt/adguardhome`. En Linux, montar sobre un directorio **tapa** su
contenido. El binario desaparece y el contenedor no arranca:

```
exec: "/opt/adguardhome/AdGuardHome": no such file or directory
```

La forma correcta usa `subPath`, que monta un subdirectorio del volumen sin tapar el resto:

```yaml
volumeMounts:
  - name: data
    mountPath: /opt/adguardhome/conf
    subPath: conf
  - name: data
    mountPath: /opt/adguardhome/work
    subPath: work
```

## Regla mental

- **Compose describe contenedores.** Kubernetes describe el estado que querés y delega.
- Todo lo que en Compose es una línea (`ports`, `volumes`, `env`), en Kubernetes suele ser un
  **objeto aparte** con su propio ciclo de vida. Eso es lo que lo hace verboso y lo que lo hace
  potente.
