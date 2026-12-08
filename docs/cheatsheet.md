# Cheatsheet — kubectl sin memorizar

## La gramática

```
kubectl VERBO RECURSO [NOMBRE] [flags]
```

**Verbos:** `get`, `describe`, `logs`, `apply`, `delete`, `edit`, `scale`, `exec`, `port-forward`, `rollout`, `top`.
**Recursos:** `pods` (`po`), `deploy`, `svc`, `pvc`, `pv`, `ingress` (`ing`), `ns`, `secret`, `cm` (configmap), `rs`, `jobs`.

No hay más. Todo lo demás son combinaciones de esas dos columnas.

## Los diez que cubren el 90 %

```bash
kubectl get pods -n <ns>                     # ¿qué hay corriendo?
kubectl get pods -o wide -n <ns>             # ...y en qué IP/nodo
kubectl describe pod <nombre> -n <ns>        # ¿por qué falla? (mirar Events al final)
kubectl logs deploy/<nombre> -n <ns>         # ¿qué dice la app?
kubectl logs deploy/<nombre> -n <ns> --previous  # el log del contenedor que murió
kubectl apply -f archivo.yaml                # crear o actualizar (idempotente)
kubectl delete -f archivo.yaml               # borrar lo del archivo
kubectl get pvc,svc,ingress -n <ns>          # el resto del mapa
kubectl edit deploy/<nombre> -n <ns>         # cambiar en caliente
kubectl exec -it <pod> -n <ns> -- sh         # entrar al contenedor
```

## Fijar el namespace (deja de repetir `-n`)

```bash
kubectl config set-context --current --namespace=learning
kubectl config view --minify -o jsonpath='{..namespace}'
```

## Autocompletado y alias

```bash
source <(kubectl completion bash)   # Tab completa recursos y nombres
alias k=kubectl
```

Para que quede permanente, agregar las dos líneas a `~/.bashrc`.

## Diagnóstico rápido

| Síntoma | Primer comando | Qué mirar |
|---|---|---|
| `Pending` | `describe pod` | Events; PVC sin bound; recursos insuficientes |
| `ContainerCreating` | `describe pod` | `Pulling` de imagen grande; volumen colgado |
| `CrashLoopBackOff` | `logs --previous` + `describe` | Exit code; 137 = OOM/SIGKILL; 1 = error de la app |
| `Running` pero `0/1` | `get endpoints` | Readiness probe fallando: el Service no tiene destinos |
| Service no responde | `get endpoints` | Lista vacía = selector no coincide o Pod no Ready |
| `ImagePullBackOff` | `describe pod` | Nombre de imagen, tag, credenciales del registry |

## Inspeccionar sin crear nada

```bash
kubectl apply --dry-run=client -f archivo.yaml   # valida sintaxis
kubectl diff -f archivo.yaml                      # qué cambiaría
kubectl explain deploy.spec.template.spec         # documentación del campo
```

## Escalar y reiniciar

```bash
kubectl scale deploy/<nombre> --replicas=2 -n <ns>
kubectl rollout restart deploy/<nombre> -n <ns>
kubectl rollout status deploy/<nombre> -n <ns>
kubectl rollout undo deploy/<nombre> -n <ns>
```

## Reglas del proyecto

- Lo que monta un PVC `ReadWriteOnce` va con `strategy: Recreate` y **una** réplica.
- `Running` no es `Ready`: el Service solo enruta a Pods Ready.
- Un probe debe reflejar el estado **operativo**, no el de instalación.
- Montar un volumen sobre un directorio **tapa** su contenido: usar `subPath`.
- Todo lo sensible va en un Secret, nunca en un ConfigMap ni en git.
