# vantage-gitops

What runs on the `vantage-apps` cluster. Argo CD watches `main` and makes the cluster match.

`apps/values.yaml` lists the apps, demos and real ones, each with the image it runs. To deploy or
upgrade an app, change its image and push. Its namespace, hostname and secrets are not here: they
come from the app's entry in `vantage-terraform` (`gke-apps.tf`).

```sh
helm template apps apps --namespace argocd
```

The cluster itself, Argo CD and the key it reads this repository with are in `vantage-terraform`.
