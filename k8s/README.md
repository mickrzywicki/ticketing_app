# Kubernetes (local kind cluster)

`kind` and `kubectl` are pinned in `mise.toml` (`mise install`).

```bash
# once
kind create cluster --name helpdesk
cp k8s/secrets.env.example k8s/secrets.env   # then change the values

# deploy / update everything after a code or manifest change:
# build both images, load them into kind, apply k8s/, migrate, restart the app pods
mise run k8s:deploy
mise run k8s:build    # only build + load the images

# use it
kubectl -n helpdesk get pods
kubectl -n helpdesk logs deploy/core
kubectl -n helpdesk port-forward svc/core 8080:8000   # http://localhost:8080/api/docs/
kubectl -n helpdesk exec -it deploy/core -- python manage.py createsuperuser
```

Remove everything: `kind delete cluster --name helpdesk`.

The app images (`helpdesk-*:dev`) exist only on your machine, so the manifests use
`imagePullPolicy: Never`. A pod stuck in `ErrImageNeverPull` means the image was not
built or loaded: run `mise run k8s:build`.
