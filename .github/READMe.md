# CI/CD with GitHub Actions, a self-hosted runner and Argo CD

Every push to `main` builds a new Docker image of the app, updates the Helm chart to use it, and tells Argo CD to deploy it to the local Kubernetes cluster.

## How the pipeline works

```
git push (main)
   │
   ▼
┌──────────────────────── job: ci ── runs on GitHub (ubuntu-latest) ────────────────────────┐
│ 1. Shorten the commit id        e.g. 5210737… → 521073                                     │
│ 2. Log in to Docker Hub                                                                    │
│ 3. Build and push the image     ogonnaya1996/python-app:<commit-id>                        │
└────────────────────────────────────────────────────────────────────────────────────────────┘
   │  passes commit_id to the next job
   ▼
┌──────────────── job: cd ── runs on the self-hosted runner inside the cluster ──────────────┐
│ 4. Check out the repo                                                                      │
│ 5. Install yq and set image.tag = <commit-id> in charts/python-app/values.yaml             │
│ 6. Commit and push the updated values.yaml back to main                                    │
│ 7. Download the argocd CLI from the Argo CD server                                         │
│ 8. Log in to Argo CD and run `argocd app sync python-app`                                  │
└────────────────────────────────────────────────────────────────────────────────────────────┘
   │
   ▼
Argo CD deploys the chart to the `development` namespace with the new image
```

**Why the `cd` job needs a self-hosted runner:** it talks to Argo CD at `argocd-server.argocd`, an address that only exists inside the cluster. GitHub's own runners can't reach a cluster running on your laptop, but a runner running *in* the cluster can.

## Files

| File | Purpose |
|------|---------|
| `workflows/cicd.yaml` | The pipeline |
| `runnerdeployment.yaml` | Creates the self-hosted runner pod for this repository |

## Prerequisites

- Local Kubernetes cluster (Docker Desktop) with `kubectl` and `helm`
- Argo CD installed in the `argocd` namespace, with an Application called `python-app` pointing at this repo's `charts/python-app` (see `charts/argocd/READMe.md`)
- A Docker Hub account

## 1. Install cert-manager

The Actions Runner Controller (ARC) needs cert-manager for its webhook certificates:

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.8.2/cert-manager.yaml
kubectl get pods -n cert-manager        # wait until all 3 pods are Running
```

## 2. Create a GitHub token for the runner controller

ARC uses a Personal Access Token (classic) to register runners with your repo.

1. GitHub → your avatar → **Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic)**.
2. Select the **`repo`** scope (full control of private repositories).
3. Generate the token and copy it. You won't see it again.

Details: <https://github.com/actions/actions-runner-controller/blob/master/docs/quickstart.md>

## 3. Install the Actions Runner Controller

```bash
helm repo add actions-runner-controller https://actions-runner-controller.github.io/actions-runner-controller
helm repo update

helm upgrade --install actions-runner-controller actions-runner-controller/actions-runner-controller \
  --namespace actions-runner-system --create-namespace \
  --set=authSecret.create=true \
  --set=authSecret.github_token="<YOUR_GITHUB_TOKEN>" \
  --wait
```

Check it:

```bash
kubectl get pods -n actions-runner-system   # actions-runner-controller-… should be 2/2 Running
```

> Never commit the token. It's stored in the cluster as the Secret `controller-manager` in `actions-runner-system`.

## 4. Create the self-hosted runner

`runnerdeployment.yaml` tells ARC to run one runner for this repository:

```yaml
apiVersion: actions.summerwind.dev/v1alpha1
kind: RunnerDeployment
metadata:
  name: self-hosted-runner
  namespace: actions-runner-system
spec:
  replicas: 1
  template:
    spec:
      repository: charlesdev96/python-app-udemy-demo
```

```bash
kubectl apply -f .github/runnerdeployment.yaml
kubectl get pods -n actions-runner-system -w   # wait for self-hosted-runner-… to be 2/2 Running, then Ctrl+C
```

On GitHub, **Settings → Actions → Runners** should now show the runner as **Idle**.

The runner pod has two containers: `runner` (image `summerwind/actions-runner`, Ubuntu 24.04) and `docker` (Docker-in-Docker).

## 5. Add the repository secrets

GitHub → this repo → **Settings → Secrets and variables → Actions → New repository secret**:

| Secret | Value |
|--------|-------|
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | A Docker Hub access token (Docker Hub → Account settings → Personal access tokens, with Read & Write) |
| `ARGOCD_PASSWORD` | The Argo CD `admin` password |

To get the Argo CD password, decoded:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

## 6. Allow the workflow to push commits

The `cd` job commits the updated `values.yaml` back to the repo, so the workflow token needs write access:

GitHub → this repo → **Settings → Actions → General → Workflow permissions** → **Read and write permissions** → Save.

## 7. Run the pipeline

Push any change to `main`:

```bash
git add .
git commit -m "your change"
git push
```

Then watch it under the repo's **Actions** tab.

When it finishes:

```bash
git pull                                   # fetch the commit the pipeline made to values.yaml
kubectl get pods -n development            # new pod running
kubectl get deploy python-app -n development -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
```

The image tag should match the first 6 characters of your commit id.

> The commit the pipeline pushes doesn't start another run. GitHub never triggers workflows from pushes made with the built-in `GITHUB_TOKEN`, so there's no infinite loop.

## The argocd CLI on your own machine (optional)

Useful for checking what the pipeline did:

```bash
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64

argocd login argocd.test.com --insecure --grpc-web --username admin --password <password>
argocd app list
```

## Troubleshooting

| Problem | Cause and fix |
|---------|---------------|
| `pip: command not found` in *Modify values file* | The runner image has Python but no pip, and Ubuntu 24.04 blocks `pip install` system-wide anyway. The workflow installs yq with apt instead: `sudo apt-get update && sudo apt-get install -y yq`. |
| `cd` job stays *Queued* | No runner online. Check `kubectl get pods -n actions-runner-system` and **Settings → Actions → Runners**. |
| *Commit changes* fails with 403 | The workflow can't push. Enable **Read and write permissions** (step 6). |
| `git push` rejected locally after a pipeline run | The pipeline pushed a commit. Run `git pull` first. |
| `Error: unknown flag: --grpc` | The flag is `--grpc-web`. |
| `Argo CD server address unspecified` | Run `argocd login …` first, or pass `--server`. |
| Argo CD login fails in the pipeline | `ARGOCD_PASSWORD` was saved without decoding. Use the `base64 -d` command from step 5. |
| `values.yaml` lost all its comments | Expected: `yq -Y` rewrites the file and drops comments. |
| `kubectl: command not found` (available in `/snap/bin`) | `echo 'export PATH="$PATH:/snap/bin"' >> ~/.bashrc && source ~/.bashrc` |
