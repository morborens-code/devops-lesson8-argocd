# GitOps website

After pushing the files to Git, create the Argo CD Application:

```sh
kubectl apply -f ex5/application.yaml
```

Argo CD automatically syncs `ex5/site` into the `student-apps` namespace.
Once the application is healthy, view the site:

```sh
kubectl -n student-apps port-forward svc/my-website 8080:80
```

Open http://localhost:8080. To update the site, edit the `index.html` content
in `ex5/site/website.yaml`, then commit and push it to `main`. Argo CD syncs
the ConfigMap automatically; Kubernetes may take a short time to project the
updated content into the running container. The entire directory is mounted
instead of a `subPath` so updates are reflected without restarting the pod.
