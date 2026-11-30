# devops-web

Aplicación web mínima (Flask) con dos pipelines: CI en GitHub Actions y CD en Jenkins.

## Ejecutar localmente

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pytest -q          # pruebas
ruff check .       # análisis estático
python app.py      # http://localhost:8080
```

Con Docker:

```bash
docker build -t devops-web .
docker run --rm -p 8080:8080 devops-web
```

## Flujo CI/CD

1. **CI (GitHub Actions)**: `.github/workflows/ci.yml` se ejecuta en cada `push` y `pull_request`.
   Stages: checkout → instalar dependencias → `ruff` → `pytest`.
2. **CD (Jenkins)**: `Jenkinsfile` define los stages: clonar repositorio → construir imagen Docker
   → publicar en Docker Hub. La imagen se etiqueta con el número de build (`BUILD_NUMBER`).
   No hay despliegue a producción.

## Requisitos para Jenkins

- Agente con Docker instalado y el usuario de Jenkins en el grupo `docker`.
- Credencial de tipo *Username with password* con id `dockerhub-creds` (usuario y token de Docker Hub).
  Nunca se guardan credenciales en el repositorio.
- Editar `REPO_URL` e `IMAGE` en el `Jenkinsfile`.

## Próximos pasos

- Despliegue en Kubernetes (manifiestos o Helm), escaneo de seguridad y monitoreo.
