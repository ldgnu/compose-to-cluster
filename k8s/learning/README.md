# Freelingo en Kubernetes

Cuatro servicios: Postgres, Redis, backend y frontend. Sin GPU, sin whisper y sin kokoro:
el audio va a Gemini (TTS) y a OpenAI (STT); el LLM, a DeepSeek.

## Orden de aplicación

```bash
kubectl apply -f 00-namespace.yaml

# El Secret se crea aparte, con valores propios (no se versiona):
kubectl create secret generic freelingo-secrets -n learning \
  --from-literal=POSTGRES_PASSWORD="$(openssl rand -hex 16)" \
  --from-literal=REDIS_PASSWORD="$(openssl rand -hex 16)" \
  --from-literal=SECRET_KEY="$(openssl rand -hex 32)" \
  --from-literal=DEEPSEEK_API_KEY="<tu-key-de-deepseek>" \
  --from-literal=GEMINI_API_KEY="<tu-key-de-gemini>" \
  --from-literal=OPENAI_API_KEY="<tu-key-de-openai>"

kubectl apply -f 01-configmap.yaml
kubectl apply -f 02-postgres.yaml
kubectl apply -f 03-redis.yaml
kubectl wait -n learning --for=condition=Available deploy/freelingo-postgres --timeout=180s
kubectl wait -n learning --for=condition=Available deploy/freelingo-redis --timeout=180s
kubectl apply -f 04-backend.yaml
kubectl apply -f 06-ingress.yaml
kubectl apply -f 05-frontend.yaml
```

## Acceso

Sin tocar el DNS local, agregar en `/etc/hosts` del equipo:

```
<ip-del-nodo> freelingo.home
```

Y abrir `http://freelingo.home`.

## Nota sobre el micrófono

El navegador exige HTTPS para dar acceso al micrófono. Sobre HTTP la aplicación abre y se puede
usar por texto, pero la conversación por voz no funciona. Para habilitarla hace falta un
certificado para `freelingo.home` (mkcert o self-signed) y `COOKIE_SECURE=true`.
