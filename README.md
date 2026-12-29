# CKA Exam Preparation Notes

I'm Gowshick, a Senior Platform Engineer, and I've cleared the CKA (Certified Kubernetes Administrator) exam.
This repo organises the exam topics folder by folder, for my own revision and practice and for anyone preparing.

Each folder has short notes, commands, YAML you can apply, common mistakes, and practice tasks with hidden answers.

## Folders

| Folder | Exam weight | Topics |
|---|---|---|
| [00-exam-basics](00-exam-basics/) | - | Format, kubectl speed, time management |
| [01-cluster-architecture](01-cluster-architecture/) | 25% | RBAC, kubeadm, upgrades, etcd, Helm, Kustomize, CRDs |
| [02-workloads-scheduling](02-workloads-scheduling/) | 15% | Deployments, ConfigMaps, Secrets, autoscaling, scheduling |
| [03-services-networking](03-services-networking/) | 20% | Services, NetworkPolicy, Ingress, Gateway API, CoreDNS |
| [04-storage](04-storage/) | 10% | PV, PVC, StorageClass, access modes, reclaim policies |
| [05-troubleshooting](05-troubleshooting/) | 30% | Pods, nodes, control plane, services, DNS |

Domains and weights follow the official CKA curriculum for Kubernetes v1.37, checked in December 2026.
Check the [CNCF curriculum](https://github.com/cncf/curriculum) for changes before your exam.

## How to use this repo

1. Read one folder's notes.
2. Apply the YAML on a practice cluster ([kind](https://kind.sigs.k8s.io/) or minikube; use kubeadm VMs for upgrades and etcd).
3. Try the practice tasks with a timer before opening the answers.
4. Record what went wrong in [practice-log.md](practice-log.md).

If you have limited time, start with troubleshooting and cluster architecture. Together they are 55% of the exam.

## Exam rules

The practice tasks here are original. This repo has **no real exam questions**, because the exam's confidentiality agreement doesn't allow sharing them. Please don't add any.

Found a mistake? Open an issue or a pull request.
