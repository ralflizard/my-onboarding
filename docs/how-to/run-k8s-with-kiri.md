---
myst:
  html_meta:
    description: How-to install and interact with a local Kubernetes cluster using Kiri container runtime.
---

# How to run Kubernetes locally with Kiri

Kiri can run a Kubernetes (k8s) cluster locally with one node in one container with [k3s](https://k3s.io/).

Follow this guide learn how to install a local k8s cluster with Kiri and how to interact with it.

## Create or start the cluster. 

Kiri start command will either create a cluster if it doesn't exist or start it if it does and was stopped. Optionally you can add the `--use` flag to automatically switch `kubectl`'s current context to `kiri`'s.

```{terminal}
:user: author
:host: canonical
:dir: ~
:copy:

kiri k8s start --use
```

## Check the cluster status.

Kiri can provide useful information on the current status of the k8s cluster that is running.

```{terminal}
:user: author
:host: canonical
:dir: ~
:copy:

kiri k8s status
```

## Check `kubectl` interaction

`kubectl` is the official command-line tool for managing and interacting with k8s clusters. It can be used to manage your new kiri k8s cluster.

{guilabel}`Optional`Install `kubectl` if not available in your system.

```{terminal}
:user: author
:host: canonical
:dir: ~
:copy:

sudo snap install kubectl --classic
```

Now test it's connection to kiri k8s.

```{terminal}
:user: author
:host: canonical
:dir: ~
:copy:

kubectl get namespace
```

For more information on how to manage your kiri k8s cluster with kubectl see the official [kubectl reference documentation](https://kubernetes.io/docs/reference/kubectl/)

## Stop the cluster

Use the following command to shutdown the local cluster launched by kiri k8s.

```{terminal}
:user: author
:host: canonical
:dir: ~
:copy:

kiri k8s stop
```

To delete a stopped Kiri k8s cluster from your system, use the following command.

```{terminal}
:user: author
:host: canonical
:dir: ~
:copy:

kiri k8s delete
```
