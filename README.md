# Kubernetes Node Maintenance Lab

> Simulating planned node maintenance with Kubernetes to understand scheduling, workload recovery, and self-healing using a single-node k3s cluster.

---

## Overview

This project demonstrates how Kubernetes behaves during a planned node maintenance window.

Using a single-node k3s cluster running on Ubuntu Server, I deployed a multi-replica NGINX application and explored how Kubernetes responds when a node is marked unschedulable.

During the lab I observed:

- How Deployments maintain the desired state
- How ReplicaSets create and manage Pods
- How the Kubernetes scheduler handles unschedulable nodes
- Why Pods enter the `Pending` state
- How Kubernetes automatically recovers from Pod failures

Although this lab uses a single-node cluster, the concepts are the same ones used during production maintenance windows and Kubernetes upgrades.

---

# Lab Environment

| Component | Value |
|-----------|-------|
| Kubernetes | k3s |
| Version | v1.36.2+k3s1 |
| Operating System | Ubuntu Server |
| Node Count | 1 |
| Ingress | Traefik |
| Metrics Server | Enabled |

---

# Architecture

```text
                    Deployment
                         │
                         ▼
                    ReplicaSet
                         │
        ┌──────────┬──────────┬──────────┐
        ▼          ▼          ▼
      Pod        Pod        Pod
           \      |      /
            \     |     /
             ─── Service ───
              ClusterIP
                  │
                  ▼
              tarbell
        (k3s Control Plane)
```

---

# Project Objectives

- Deploy a Kubernetes application
- Create a ClusterIP Service
- Explore Deployments and ReplicaSets
- Simulate planned node maintenance
- Observe Kubernetes scheduling decisions
- Review scheduler events
- Restore scheduling
- Demonstrate Kubernetes self-healing

---

# Maintenance Workflow

## 1. Deploy the application

A Deployment was created with three NGINX replicas.

```bash
kubectl apply -f manifests/deployment.yaml
```

---

## 2. Verify the Deployment

The Deployment, ReplicaSet, and Pods were confirmed to be healthy.

---

## 3. Simulate planned maintenance

The node was cordoned.

```bash
kubectl cordon tarbell
```

Existing Pods continued running while Kubernetes prevented new workloads from being scheduled.

---

## 4. Scale the Deployment

The Deployment was scaled from three replicas to five replicas.

```bash
kubectl scale deployment web-demo --replicas=5
```

The two new Pods remained in the **Pending** state because the only node in the cluster had been marked unschedulable.

---

## 5. Investigate scheduling

Using:

```bash
kubectl describe pod <pod-name>
```

Kubernetes reported:

> 0/1 nodes are available: 1 node(s) were unschedulable.

---

## 6. Restore scheduling

The maintenance window ended by uncordoning the node.

```bash
kubectl uncordon tarbell
```

The pending Pods were immediately scheduled and entered the Running state.

---

## 7. Demonstrate self-healing

One running Pod was manually deleted.

```bash
kubectl delete pod <pod-name>
```

The Deployment controller immediately created a replacement Pod to maintain the desired replica count.

---

# What I Learned

This project gave me a much better understanding of how Kubernetes handles planned maintenance.

One of the biggest takeaways was learning that `kubectl cordon` does **not** stop existing workloads. Instead, it prevents the scheduler from placing **new** Pods on the node while allowing running applications to continue operating.

When I increased the Deployment from three replicas to five replicas, Kubernetes created the additional Pod objects, but they remained in the `Pending` state because the only node in the cluster was unavailable for scheduling. Reviewing the `FailedScheduling` events helped me understand how the scheduler makes placement decisions.

Finally, deleting a running Pod demonstrated Kubernetes' reconciliation loop. Rather than restarting the deleted Pod, the Deployment controller created an entirely new Pod to restore the desired state of the application.

---

# Skills Demonstrated

- Kubernetes
- k3s
- Ubuntu Server
- Deployments
- ReplicaSets
- Services
- Pod Scheduling
- Cluster Networking
- Node Maintenance
- `kubectl cordon`
- `kubectl uncordon`
- Scheduler Events
- Self-Healing
- Desired State Reconciliation

---

# Future Improvements

- Expand to a multi-node cluster
- Demonstrate `kubectl drain`
- Configure PodDisruptionBudgets
- Add Prometheus and Grafana monitoring
- Simulate rolling Kubernetes upgrades

---

# Repository Structure

```text
.
├── docs
├── manifests
│   ├── deployment.yaml
│   └── service.yaml
├── screenshots
├── README.md
└── LICENSE
```

---

## Author

**Byron Hall**

Building hands-on Kubernetes and cloud infrastructure projects to strengthen my skills in Production Support, DevOps, and Cloud Operations.