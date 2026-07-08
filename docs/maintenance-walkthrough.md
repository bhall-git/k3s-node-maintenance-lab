# Kubernetes Node Maintenance Walkthrough

## Objective

Demonstrate how Kubernetes behaves during a planned node maintenance window using a single-node k3s cluster.

---

## Steps Performed

### 1. Deploy the application

```bash
kubectl apply -f manifests/deployment.yaml
```

Verified:

- Deployment
- ReplicaSet
- Pods

---

### 2. Expose the application

```bash
kubectl apply -f manifests/service.yaml
```

Verified the ClusterIP Service was created.

---

### 3. Simulate node maintenance

```bash
kubectl cordon tarbell
```

The node entered the `Ready,SchedulingDisabled` state.

---

### 4. Scale the Deployment

```bash
kubectl scale deployment web-demo --replicas=5
```

The additional Pods remained in the `Pending` state because the only node was unschedulable.

---

### 5. Review scheduler events

Using:

```bash
kubectl describe pod <pod-name>
```

The scheduler reported:

```
0/1 nodes are available:
1 node(s) were unschedulable.
```

---

### 6. Restore scheduling

```bash
kubectl uncordon tarbell
```

The pending Pods immediately transitioned to the Running state.

---

### 7. Demonstrate self-healing

Deleted one running Pod:

```bash
kubectl delete pod <pod-name>
```

The Deployment controller automatically created a replacement Pod.

---

## Outcome

This exercise demonstrated:

- Deployment reconciliation
- ReplicaSet management
- Scheduler decisions
- Node maintenance
- Self-healing
- Desired state management