# Argo CD on local Kubernetes

This folder holds the Helm values used to install [Argo CD](https://argo-cd.readthedocs.io/) on a local cluster (Docker Desktop) and expose its web UI at **https://argocd.test.com** through the nginx ingress controller.

Argo CD is installed **once per cluster**, in its own `argocd` namespace. From there it can deploy apps into any namespace, such as `development`.

## What `values-argo.yaml` sets

| Setting                                | Why                                                              |
|----------------------------------------|------------------------------------------------------------------|
| `redis-ha.enabled: false`              | Use a single Redis instead of a highly available cluster; enough for local use |
| `replicas: 1` for the controller, server, repo server and ApplicationSet controller | Keep resource use low on a laptop |
| `global.domain: argocd.test.com`       | Hostname used for the UI and the ingress                         |
| `certificate.enabled: true`            | Create a TLS certificate for that hostname                       |
| `server.ingress.enabled: true`         | Create an Ingress for the Argo CD server                         |
| `server.ingress.ingressClassName: nginx` | Handled by the ingress-nginx controller                        |
| `server.ingress.tls: true`             | Serve the UI over HTTPS                                          |
| `nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"` | The Argo CD server itself speaks HTTPS, so nginx must talk HTTPS to it |

## Prerequisites

- A running Kubernetes cluster, with `kubectl` and `helm` installed:
  ```bash
  kubectl config current-context
  helm version
  ```
- The ingress-nginx controller running:
  ```bash
  kubectl get pods -n ingress-nginx      # controller should be 1/1 Running
  kubectl get ingressclass               # should list "nginx"
  ```

## 1. Add the Argo Helm repository

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
```

## 2. Install or upgrade Argo CD

Run this from this folder (`charts/argocd`):

```bash
helm upgrade --install argocd argo/argo-cd -n argocd --create-namespace -f values-argo.yaml
```

`upgrade --install` installs Argo CD if it isn't there yet, and applies changes to `values-argo.yaml` if it is. Run the same command again whenever you change the values.

> **Use `-n argocd`, not your app's namespace.** Argo CD's CustomResourceDefinitions belong to the whole cluster and to only one Helm release. Installing a second copy in another namespace fails with
> `CustomResourceDefinition "applications.argoproj.io" ... cannot be imported into the current release`.

Check that everything is up:

```bash
kubectl get pods -n argocd             # all pods should be 1/1 Running
kubectl get ingress -n argocd          # host argocd.test.com, class nginx
```

## 3. Point argocd.test.com at your machine

`argocd.test.com` isn't a real domain, so add it to your **hosts file**, which maps a name to an IP on your machine only. On Docker Desktop the ingress is reachable on `127.0.0.1`.

**Windows (used by your browser):**

1. Open **Notepad as administrator** (right-click → *Run as administrator*).
2. Open `C:\Windows\System32\drivers\etc\hosts`. Set the file filter to **All Files** to see it.
3. Add this line at the end and save:
   ```
   127.0.0.1    argocd.test.com
   ```
4. In PowerShell or Command Prompt, run `ipconfig /flushdns`.

**WSL / Linux (used by `curl` and the `argocd` CLI):**

```bash
echo "127.0.0.1    argocd.test.com" | sudo tee -a /etc/hosts
```

Check it:

```bash
getent hosts argocd.test.com           # should print 127.0.0.1
```

## 4. Get the admin password

Argo CD creates a random password for the `admin` user during installation and stores it in a Kubernetes **Secret** called `argocd-initial-admin-secret`:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

What each part does:

- `kubectl -n argocd get secret argocd-initial-admin-secret` reads the Secret from the `argocd` namespace.
- `-o jsonpath="{.data.password}"` prints only the `password` field.
- `| base64 -d` decodes it. Kubernetes stores Secret values **base64-encoded**, so without this step you get an encoded string that **won't work** as the password.
- `; echo` adds a newline so the password doesn't run into your prompt.

With the `argocd` CLI installed, this does the same thing:

```bash
argocd admin initial-password -n argocd
```

## 5. Log in

### Web UI

1. Open **https://argocd.test.com**. Use `https://`, not `http://`.
2. The browser warns that the connection isn't private, because the certificate is self-signed. For local testing, click **Advanced → Proceed**.
3. Log in with username **`admin`** and the password from step 4.

### CLI (optional)

```bash
argocd login argocd.test.com --username admin --insecure --grpc-web
```

`--insecure` accepts the self-signed certificate, and `--grpc-web` is needed when going through nginx.

## 6. Change the password and remove the initial secret

After the first login, set your own password, then delete the initial secret. Argo CD doesn't need it anymore, and it shouldn't stay in the cluster in plain base64.

- **UI:** *User Info → Update Password*
- **CLI:** `argocd account update-password`

Then:

```bash
kubectl -n argocd delete secret argocd-initial-admin-secret
```

If you've lost the password and the initial secret is already gone, reset it by following the Argo CD FAQ: <https://argo-cd.readthedocs.io/en/stable/faq/#i-forgot-the-admin-password-how-do-i-reset-it>.

## Alternative: access without ingress

If the ingress or hosts file isn't set up, use a port-forward and keep the terminal open:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Then open **https://localhost:8080**.

## Uninstall

```bash
helm uninstall argocd -n argocd
```

Helm keeps Argo CD's CRDs on uninstall, so your Application definitions aren't deleted by accident. To remove them as well:

```bash
kubectl delete crd applications.argoproj.io applicationsets.argoproj.io appprojects.argoproj.io
```

## Troubleshooting

| Problem | Cause and fix |
|---------|---------------|
| `kubectl: command not found`, available in `/snap/bin` | `kubectl` is installed with snap but `/snap/bin` isn't in `PATH`. Run `echo 'export PATH="$PATH:/snap/bin"' >> ~/.bashrc && source ~/.bashrc`. |
| `CustomResourceDefinition ... cannot be imported into the current release` | Argo CD is already installed in another namespace. Install and upgrade only with `-n argocd`. |
| Login says the password is wrong | You probably copied the value without `| base64 -d`. Run the full command from step 4. |
| `argocd.test.com` doesn't load | Check the hosts entry with `ping argocd.test.com`, check the ingress with `kubectl get ingress -n argocd`, and make sure you're using `https://`. |
| A setting in `values-argo.yaml` is ignored | Each top-level key, such as `server:`, may appear **only once**. If it appears twice, the second block replaces the first. |
