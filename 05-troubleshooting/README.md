# 05: Troubleshooting (30%)

The largest domain. Use the same order every time: **get, describe, logs, events**, then go to the node.

```bash
k get pods -A -o wide
k describe pod <POD>
k logs <POD> -c <CONTAINER> --previous
k get events --sort-by=.lastTimestamp
```

## Pod status: what to check

| Status | Usual cause | First check |
|---|---|---|
| Pending | No node fits, a taint, or an unbound PVC | Events in `describe` |
| ImagePullBackOff | Wrong image or tag, or missing registry credentials | Events in `describe` |
| CrashLoopBackOff | App exits, wrong command, or missing config | `logs --previous` |
| CreateContainerConfigError | Missing ConfigMap or Secret | Events in `describe` |
| OOMKilled (exit 137) | Memory limit too low, or a leak | `describe`, Last State |
| Running but not Ready | Readiness probe failing | Events in `describe` |

## Node NotReady

```bash
k describe node <NODE>
# then on the node:
sudo systemctl status kubelet
sudo journalctl -u kubelet --no-pager | tail -50
sudo systemctl status containerd
df -h
sudo systemctl enable --now kubelet      # if it was stopped or disabled
```

## Control plane down

If `kubectl` doesn't work, go to the control plane node:

```bash
sudo crictl ps -a | grep -E 'apiserver|etcd|scheduler|controller'
sudo crictl logs <CONTAINER-ID>
sudo ls /etc/kubernetes/manifests
sudo journalctl -u kubelet --no-pager | tail -50
```

A typo in a static pod manifest is a common cause. Copy the file somewhere **outside** the manifests folder before editing it. The kubelet applies the saved change by itself.

## Service not reachable

Follow the traffic:

1. Is the pod Ready, and does the app answer on the pod IP?
2. Does the Service have endpoints?
3. Is `targetPort` right?
4. Does DNS resolve the name?
5. Is a NetworkPolicy blocking it?
6. Is kube-proxy, or its replacement, running?

## Resource usage

```bash
k top nodes
k top pods -A --sort-by=memory
k top pod <POD> --containers
```

These need metrics-server.

## Common mistakes

- Reading the current log instead of `--previous` after a crash.
- Fixing the pod instead of the Deployment that owns it.
- Starting the kubelet but not enabling it, so it fails again after a reboot.
- Not testing again after the fix.

## Practice

**Task 1.** Apply [broken.yaml](broken.yaml). It has **three faults**. Get two Ready pods and a working Service.

<details><summary>Hint</summary>

Check the image, the ConfigMap reference and the Service selector.
</details>

<details><summary>Answer</summary>

1. The image tag doesn't exist: `k set image deployment/shop nginx=nginx:1.27`
2. The ConfigMap is missing: `k create configmap shop-config --from-literal=MODE=practice`
3. The Service selector is wrong: `k set selector service shop app=shop`

Verify:

```bash
k rollout status deployment/shop
k get endpointslices -l kubernetes.io/service-name=shop
k run tmp --rm -it --restart=Never --image=busybox:1.36 -- wget -qO- -T 3 http://shop
```
</details>

**Task 2.** On a practice VM cluster, run `sudo systemctl disable --now kubelet` on a worker. Watch the node go NotReady, then find and fix it.

<details><summary>Answer</summary>

On the worker, `systemctl status kubelet` shows it stopped and disabled. Run `sudo systemctl enable --now kubelet`, then check with `k get nodes`.
</details>
