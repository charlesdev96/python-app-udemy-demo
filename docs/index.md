# python-app

A small Python (Flask) service that returns the current time and the name of the pod that served the request.

## Endpoints

| Method | Path              | Returns                                          |
|--------|-------------------|--------------------------------------------------|
| GET    | `/api/v1/info`    | Time, pod hostname, a message and `deployed_on`  |
| GET    | `/api/v1/healthz` | `{"status": "up"}`, used by Kubernetes probes    |

Example response from `/api/v1/info`:

```json
{
  "time": "10:15:42AM  on December 23, 2026",
  "hostname": "python-app-6b4b48dd5d-wh99k",
  "message": "You are doing great, little human! <3",
  "deployed_on": "kubernetes"
}
```

## Tech stack

- **App:** Python 3.10, Flask, listening on port 5000
- **Container image:** `ogonnaya1996/python-app`, tagged with the short commit id
- **Deployment:** Helm chart in `charts/python-app`, deployed by Argo CD to the `development` namespace
- **CI/CD:** GitHub Actions. The image is built on GitHub, then a self-hosted runner in the cluster updates the chart and syncs Argo CD.

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python src/app.py
```

Then open <http://localhost:5000/api/v1/info>.

## Run with Docker

```bash
docker build -t python-app:v1 .
docker run -p 5000:5000 python-app:v1
```

## Deployment

Pushing to `main` triggers the pipeline:

1. Build and push the image `ogonnaya1996/python-app:<commit-id>`.
2. Update `image.tag` in `charts/python-app/values.yaml`.
3. Sync the `python-app` application in Argo CD.

Check the running app:

```bash
kubectl get pods,svc,ingress -n development
curl http://localhost/api/v1/info
```

## Ownership

| Field     | Value          |
|-----------|----------------|
| Owner     | `development`  |
| Lifecycle | `experimental` |
| Repo      | [charlesdev96/python-app-udemy-demo](https://github.com/charlesdev96/python-app-udemy-demo) |
