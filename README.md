# COMPOSE → CLUSTER

### 34 contenedores. Un solo disco. 1.8 GB en swap. Y un clúster de Kubernetes que llevaba un mes corriendo sin que nadie supiera qué tenía adentro.

[![ABRIR LA BITÁCORA](https://img.shields.io/badge/%E2%96%B6%20ABRIR%20LA%20BIT%C3%81CORA-ff8a1f?style=for-the-badge&logo=githubpages&logoColor=black)](https://ldgnu.github.io/compose-to-cluster/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-k3s-3fe0d0?style=for-the-badge&logo=kubernetes&logoColor=black)](https://ldgnu.github.io/compose-to-cluster/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ed?style=for-the-badge&logo=docker&logoColor=white)](https://ldgnu.github.io/compose-to-cluster/)

[![Vista del sitio](https://image.thum.io/get/width/1200/crop/720/https://ldgnu.github.io/compose-to-cluster/)](https://ldgnu.github.io/compose-to-cluster/)

![Demo: un Pod eliminado es recreado por el ReplicaSet](docs/evidencia/demo.gif)

<sub>DEMO · un Pod eliminado, recreado por el ReplicaSet en segundos. Sin intervención humana.</sub>

---

## El problema

Administro un homelab con **34 servicios** —gestor de contraseñas, notas, RSS, mensajería,
monitoreo y ocho aplicaciones propias— sobre un servidor ARM de 2 vCPU. Todo en Docker Compose,
con la configuración repartida en tres árboles distintos y sin una sola prueba de restore.

La decisión no fue "migrar a Kubernetes porque sí". Fue auditar primero, medir después, y mover
solo lo que se beneficia.

## Los números

| Antes | Después |
|---|---|
| 110 GB de disco usado | **87 GB** (23 GB recuperados) |
| 7.1 GB de RAM con 1.8 GB en swap | **1.2 GB liberados**, sin tocar datos |
| Componentes del clúster con **236 reinicios** | **0 reinicios** en un clúster limpio |
| Backup nunca restaurado | **Restore verificado**, con runbook escrito |
| 3 fuentes de verdad para los compose | Una sola, versionada |

## Qué hay en la bitácora

- **Auditoría completa** de 34 servicios: imágenes, volúmenes, redes, dependencias y riesgos,
  sin exponer un solo secreto.
- **Clasificación con criterio**: migrar, mantener, reemplazar, eliminar o investigar. Con el
  motivo técnico de cada una.
- **ADRs**: por qué single-node, por qué el backup va antes que el clúster.
- **Cinco incidentes reales** y la regla que dejó cada uno: el mount que tapó un binario, la probe
  que miraba el puerto equivocado, el OOMKilled, las dos réplicas de un stateful, la primera
  descarga de 690 MB.
- **Runbook de restore** probado de punta a punta.
- **Compose vs Kubernetes**, concepto por concepto.

## Stack

Docker · Docker Compose · Kubernetes (k3s) · containerd · Linux (Ubuntu ARM64, Debian x86_64) ·
redes de contenedores · SQLite · Prometheus · Cloudflare Tunnel · Tailscale

## Estado

| Fase | Qué hice | Estado |
|---|---|---|
| 0 | Auditar la infraestructura | Completada |
| 0.5 | Verificar backup y restore | Completada |
| 1 | Limpiar el host | Completada |
| 2 | Clúster k3s single-node | Completada |
| 3 | Primeros servicios (DNS, Home Assistant) | **En curso** |
| 4 | Servicios sin estado | Pendiente |
| 5 | Servicios con datos | Pendiente |
| 6 | El gestor de contraseñas, último | Pendiente |

## Honestidad

Esto es un **homelab**, no producción. Un solo nodo, sin alta disponibilidad, con un disco
mecánico. Lo que muestra no es escala: es criterio, medición y la costumbre de probar que las
cosas funcionan antes de confiar en ellas.

## Documentación

Toda la bitácora está en [`docs/`](docs/), y la versión visual en
**[ldgnu.github.io/compose-to-cluster](https://ldgnu.github.io/compose-to-cluster/)**.

## Licencia

Documentación bajo CC BY 4.0. El código de ejemplo, MIT.
