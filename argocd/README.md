# Deploy the frontend with Argo CD

The Argo CD Application reads `argocd/frontend` from Git. Its Deployment
uses the existing private ECR image with no environment variables. The
Service keeps port `31922` on the EKS workers. The Application targets the
existing `frontend` resources in the `default` namespace.

## Publish the manifests

Run these commands from the `devops-complete` Git repository. The Application
currently tracks `dev` on this checkout's GitHub origin. If you use a fork
or another branch, update `repoURL` and `targetRevision` in
`frontend-application.yaml` and push to that repository and branch.
For a private repository, give Argo CD read access before syncing.

```sh
git add argocd
git commit -m "Add Argo CD frontend application"
git push origin dev
```

## Install Argo CD and register the application

Use the kubeconfig context for `devops-training`. Run the first two commands
for a fresh Argo CD installation.

```sh
kubectl create namespace argocd
kubectl apply --server-side --namespace argocd \
  --filename https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl --namespace argocd rollout status deployment/argocd-server --timeout=5m
kubectl apply --filename argocd/frontend-application.yaml
```

## Sync and verify

Get the initial password for the `admin` user and start a local port forward.

```sh
kubectl --namespace argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 --decode
kubectl --namespace argocd port-forward service/argocd-server 8080:443
```

Open [the Argo CD UI](https://localhost:8080), sign in as `admin`, open
`frontend`, and select **Sync**. Check for **Synced** and **Healthy**.
The frontend is reachable on port `31922` at the current public IP of
an EKS worker.

For later releases, push a new image to ECR, change the image reference
in `frontend/deployment.yaml` in this folder, commit and push, and sync
again. [Argo CD getting started guide](https://argo-cd.readthedocs.io/en/stable/getting_started/)
