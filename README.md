# vantage-gitops

Which version of each app runs on the `vantage-apps` cluster. Argo CD watches `main` and makes the
cluster match.

`apps/<name>.yaml` holds one line, the version of the app's image:

```yaml
tag: 1.20.0-arm64
```

To release, change it and push. Everything else about an app is not here: its namespace, hostname,
secrets, databases and which image it runs come from its entry in `vantage-terraform`
(`live/prod/terragrunt.stack.hcl`), which also makes the app's Argo CD Application. A file here for
an app that terraform does not list does nothing.

`charts/vantage-app` is the chart every app is installed with.

```sh
helm template dinner-orders charts/vantage-app -f apps/dinner-orders.yaml --set image=example/app --set tier=demo
```

A program that serves nothing, such as an agent that reads the cluster and reports to an app, is
installed with the same chart in worker mode: no Service and no readiness check. Its values come from
terraform like the image does (`charts/vantage-app/values.yaml` says what each one does).

```sh
helm template dinner-agent charts/vantage-app --set image=example/agent --set tier=app \
  --set worker=true --set kubeApi=true --set files=dinner-agent \
  --set 'args={/etc/vantage/files/agent.toml}' --set 'calls={dinner-agents}'
```
