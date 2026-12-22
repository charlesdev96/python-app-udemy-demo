# Deploying python-app with Helm

This folder holds a Helm chart that deploys the Flask app in `src/` to Kubernetes. The chart creates a Deployment, a Service and an nginx Ingress, so the app can be reached at `http://localhost/api/v1/info`.

These steps were tested on the Kubernetes cluster built into Docker Desktop.

## What gets deployed

| Resource   | Details                                                        |
|------------|----------------------------------------------------------------|
| Deployment | 1 replica of `ogonnaya1996/python-app:v1`, listening on port 5000 |
| Service    | `ClusterIP` on port 5000, forwarding to the pods               |
| Ingress    | Class `nginx`, routes `/` on any hostname to the Service       |
| Probes     | Liveness and readiness checks on `/api/v1/healthz`             |

The app's endpoints:

- `GET /api/v1/info` returns the time, the pod hostname and a message.
- `GET /api/v1/healthz` returns `{"status": "up"}`.

## Prerequisites

- A running Kubernetes cluster, with `kubectl` pointing at it:
  ```bash
  kubectl config current-context
  ```
- Helm installed:
  ```bash
  helm version
  ```
- The image pushed to Docker Hub. From the project root:
  ```bash
  docker build -t python-app:v1 .
  docker tag python-app:v1 ogonnaya1996/python-app:v1
  docker push ogonnaya1996/python-app:v1
  ```
- The ingress-nginx controller. You only need to install it once per cluster:
  ```bash
  kubectl apply -f https://raw.githubusercontent.com/ingress-nginx/ingress-nginx/controller-v1.12.0/deploy/static/provider/cloud/deploy.yaml
  kubectl get pods -n ingress-nginx      # wait until the controller is 1/1 Running
  kubectl get ingressclass               # should list "nginx"
  ```
- The `development` namespace:
  ```bash
  kubectl create namespace development
  ```

## How the chart was created

The chart was generated with `helm create` and then changed for this app:

```bash
cd charts
helm create python-app
rm -rf python-app/charts       # empty subchart folder, not needed
```

These values were changed in `python-app/values.yaml`:

```yaml
image:
  repository: ogonnaya1996/python-app
  tag: v1

service:
  type: ClusterIP
  port: 5000                    # Flask's port

ingress:
  enabled: true
  className: "nginx"
  hosts:
    - host: ""                  # empty host matches any hostname, including localhost
      paths:
        - path: /
          pathType: Prefix

livenessProbe:
  httpGet:
    path: /api/v1/healthz       # the app has no "/" route
    port: http
readinessProbe:
  httpGet:
    path: /api/v1/healthz
    port: http
```

## Install

Run this from inside the chart folder:

```bash
cd charts/python-app
helm install python-app -n development .
```

## Check that it works

```bash
helm list -n development
kubectl get pods,svc,ingress -n development
```

The pod should show `1/1 Running` with `0` restarts, and the Ingress should show class `nginx` and an address.

Then open <http://localhost/api/v1/info> in a browser, or run:

```bash
curl http://localhost/api/v1/info
```

## Update the release

After changing `values.yaml` or a template, roll out the change with `upgrade`. Running `install` again fails because the release already exists.

```bash
helm upgrade python-app -n development .
kubectl get pods -n development -w     # watch the new pod replace the old one
```

To see what Helm will produce without deploying anything:

```bash
helm template python-app . -n development
```

## Uninstall

```bash
helm uninstall python-app -n development
```

This removes the Deployment, Service and Ingress. The `development` namespace and the ingress-nginx controller stay.

## Troubleshooting

Problems hit while setting this up, and their fixes.

### `can't evaluate field host in type interface {}`

`ingress.hosts` in `values.yaml` must be a list. Commenting out `- host: ...` also removes the `-`, which turns `hosts` into a map and breaks the template. Keep the dash and use an empty host:

```yaml
hosts:
  - host: ""
    paths: ...
```

### `Service "python-app" ... exists and cannot be imported into the current release`

Resources with the same names already exist in the namespace, created earlier by `kubectl apply`. Helm won't take over resources it didn't create. Delete them first, then install:

```bash
kubectl delete -f ../../k8s/
helm install python-app -n development .
```

### Pod stays `0/1 Running` and keeps restarting (exit code 137)

```bash
kubectl describe pod <pod-name> -n development
```

If the events show `Liveness probe failed: HTTP probe failed with statuscode: 404`, the probes are checking a path the app doesn't serve. Point them at `/api/v1/healthz`, as shown above, and run `helm upgrade`. Exit code 137 means Kubernetes killed the container after the liveness probe failed; the app itself didn't crash.

### Browser shows `ERR_EMPTY_RESPONSE` or `ERR_CONNECTION_REFUSED`

- Check that the ingress controller is running: `kubectl get pods -n ingress-nginx`.
- Check that the Ingress has class `nginx`: `kubectl get ingress -n development`.
- Use `http://localhost/...` without a port. The Ingress listens on port 80.

### `helm install` prints `http:///` as the app URL

That's the chart's default `NOTES.txt`. With an empty host there's nothing to print. Use `http://localhost/api/v1/info`.

### `kubectl describe <pod-name>` fails with `doesn't have a resource type`

Include the resource type and the namespace:

```bash
kubectl describe pod <pod-name> -n development
```
