# Etapa 2 — Clúster on-prem

Segundo escenario del proyecto: un servidor propio en la LAN, en lugar del VPS en la nube.
Objetivo: correr servicios locales que necesitan estar cerca de la red, y aprender Kubernetes
con un nodo que no arrastra la deuda del servidor anterior.

## Hardware

| Recurso | Valor |
|---|---|
| CPU | 4 vCPU (x86_64) |
| RAM | 8 GB |
| Disco | 500 GB HDD, LVM, 427 GB libres |
| SO | Debian 13 |
| Red | LAN propia, acceso por SSH y Tailscale |

El disco mecánico es la limitación principal. k3s single-node usa SQLite para su estado, así que
el plano de control no sufre; las aplicaciones con escrituras pequeñas y constantes sí.

## Clúster

k3s v1.37.2, instalado con dos decisiones explícitas:

```
--disable traefik --write-kubeconfig-mode 644
```

Sin ingress controller incluido, y `kubectl` usable sin sudo. StorageClass `local-path` por
defecto.

## Servicios desplegados

### AdGuard Home (DNS local)

Namespace `infra`. Objetos:

- **PVC** de 1 Gi con `local-path`.
- **Deployment** con `strategy: Recreate` y probes HTTP.
- **Service LoadBalancer** para el puerto 53 (UDP y TCP), que `servicelb` publica en la IP del nodo.
- **Service NodePort** para la interfaz web.

Resultado: el DNS responde en la LAN y filtra publicidad.

### Home Assistant

Namespace `iot`. Objetos:

- **PVC** con `local-path`.
- **Deployment** con `strategy: Recreate`, `hostNetwork: true` y
  `dnsPolicy: ClusterFirstWithHostNet`.

`hostNetwork` no es opcional: las integraciones locales (WiZ, Broadlink) usan UDP y descubrimiento
por broadcast, que no cruza la red del clúster. Con la red del host, HA ve la LAN como cualquier
otro equipo y el descubrimiento funciona.

Consecuencia: HA no tiene Service ni Ingress. Se accede por la IP del nodo y el puerto 8123.

## Incidentes y qué enseñaron

**1. Un mount tapa el contenido del directorio.** El PVC se montó en el padre de la ruta donde
vive el binario de la aplicación. En Linux, montar sobre un directorio oculta lo que había dentro;
el contenedor arrancó sin su propio ejecutable. Solución: `subPath`, que monta solo el
subdirectorio necesario.

**2. `Running` no es `Ready`.** Una probe apuntaba a un puerto que la aplicación todavía no abría
durante su configuración inicial. El Pod estaba vivo pero nunca `Ready`, y el Service no tenía
endpoints: el servicio era inalcanzable aunque todo pareciera corriendo. La probe debe reflejar el
estado **operativo**, no el de instalación.

**3. OOMKilled por un límite bajo.** `limits.memory: 256Mi` con un consumo de 255Mi. El kernel
mata al proceso cuando el cgroup llega al techo. Se duplicó el límite y el servicio quedó estable.

**4. Escalar un servicio stateful.** Dos réplicas sobre un PVC `ReadWriteOnce` y una base SQLite
terminan en errores: el segundo proceso no puede escribir el mismo archivo. Los servicios con
estado no se replican sin rediseñar el almacenamiento.

**5. La primera descarga de una imagen grande tarda.** La imagen de Home Assistant pesa ~690 MB
comprimidos y tardó tres minutos en un HDD. El Pod queda en `ContainerCreating` con un evento
`Pulling`; no está roto, está descargando.

## Decisiones

- Un namespace por dominio (`infra`, `iot`) en lugar de uno por servicio.
- `hostNetwork` solo donde la red local lo exige, no por comodidad.
- `Recreate` para todo lo que monta un volumen `ReadWriteOnce`.
