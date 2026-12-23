# Argo CD on the hipal-main EKS cluster

These commands target the existing EKS cluster `hipal-main` in `ap-south-1`.
Argo CD runs in the `argocd` namespace. The install section is for a fresh
cluster; if `kubectl -n argocd get deployment argocd-server` succeeds, skip it.

## 1. Connect kubectl to the cluster

```bash
aws eks update-kubeconfig --region ap-south-1 --name hipal-main
kubectl config current-context
kubectl get nodes
```

Confirm the context identifies `hipal-main` before installing anything.

## 2. Install Argo CD (fresh cluster only)

Use a pinned Argo CD release so rerunning these commands does not silently
upgrade to a newer release. This is the standard, single-cluster installation.

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
kubectl -n argocd rollout status deployment/argocd-server --timeout=180s
kubectl -n argocd get pods,services
```

If the namespace already exists but Argo CD is not installed, skip only the
`kubectl create namespace argocd` command.

## 3. Expose the existing installation at argocd.tempa.space

The working Certificate and Ingress manifests are in the sibling
[`k8s-gitops`](../../k8s-gitops/argocd) repository. They require cert-manager,
the `letsencrypt-route53-prod` ClusterIssuer, the F5 NGINX Ingress Controller,
and the Route 53 `argocd` alias to the existing NGINX load balancer.

From this repository's root:

```bash
cd ../k8s-gitops
kubectl apply -f argocd/certificate.yaml
kubectl apply -f argocd/ingress.yaml
kubectl -n argocd get certificate argocd-tempa-space-tls
kubectl -n argocd get ingress argocd-server
```

The Ingress uses the `argocd-server` HTTPS Service port and
`nginx.org/ssl-services` so Argo CD does not redirect back to the same URL.
Open <https://argocd.tempa.space/> after the certificate reports `READY=True`.

## 4. Check the GitOps application

```bash
kubectl -n argocd get application hipal-main-app
kubectl -n argocd get application hipal-main-app \
  -o jsonpath='{.spec.syncPolicy.automated}{"\n"}'
```

The application uses the `environments/production` path in `k8s-gitops`.
Automatic sync is configured on the Application in Argo CD, not by reinstalling
Argo CD.

Sources: [Argo CD installation](https://argo-cd.readthedocs.io/en/stable/getting_started/),
[Argo CD v3.6.7 release](https://github.com/argoproj/argo-cd/releases/tag/v3.6.7).
