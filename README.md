# vantage-gitops

What runs on the `vantage-apps` cluster. Argo CD watches `main` and makes the cluster match.

`apps/values.yaml` lists the apps, each with the chart it is installed from and its version. To
deploy or upgrade an app, change its entry and push.

```sh
helm template apps apps --namespace argocd
```

The cluster itself, Argo CD and the key it reads this repository with are in `vantage-terraform`.
