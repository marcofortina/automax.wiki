# Container and orchestration plugins

Automax includes container and orchestration plugin families for common operator workflows around Docker, Podman, Kubernetes and Helm.

## Docker and Podman

Container plugins run on the selected target through the normal Automax remote execution path. Each plugin accepts a `backend` parameter:

```yaml
backend: docker
```

or:

```yaml
backend: podman
```

Supported groups:

- `container.image.*` for image pull, existence checks and removal;
- `container.container.*` for run, exec, inspect, logs, stop and removal;
- `container.compose.*` for compose up, down and config checks.

Destructive operations such as image removal, container removal and compose down require explicit confirmation in the job:

```yaml
confirm: true
```

## Kubernetes

Kubernetes plugins are controller-side. They use the local `kubectl` command and the operator-provided kubeconfig/context.

Supported groups:

- `kubernetes.context.check`;
- `kubernetes.namespace.exists`;
- `kubernetes.apply`;
- `kubernetes.delete`;
- `kubernetes.rollout.status`;
- `kubernetes.resource.get`;
- `kubernetes.logs`.

Use explicit `context`, `namespace` and `kubeconfig` values where possible so review packs and rendered commands are clear.

## Helm

Helm plugins are controller-side. They use the local `helm` command and the operator-provided kubeconfig/context.

Supported groups:

- `helm.repo.add` and `helm.repo.update`;
- `helm.dependency.build`;
- `helm.template` and `helm.lint`;
- `helm.upgrade`, `helm.rollback`, `helm.uninstall` and `helm.status`.

Rollback and uninstall require explicit confirmation:

```yaml
confirm: true
```

Prefer checked values files over inline secret values. Keep sensitive chart values outside rendered commands and review attachments.
