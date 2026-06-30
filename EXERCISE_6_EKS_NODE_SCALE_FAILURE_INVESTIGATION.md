# Exercise 6 – EKS Node Scale Failure Investigation

# Overview

This case study examines a production incident where an application running on Amazon EKS is unable to scale during periods of high traffic. Although the Horizontal Pod Autoscaler (HPA) correctly detects increased resource usage and requests additional replicas, the Kubernetes cluster cannot schedule the new pods because there are not enough CPU resources available on the worker nodes.

Normally, this situation should be handled automatically by the **Cluster Autoscaler**, which adds new worker nodes whenever the existing nodes run out of capacity. In this incident, however, no new nodes are created. As a result, the application remains under-provisioned, pending pods continue to accumulate, and users may begin experiencing slow response times or request failures.

The objective of this exercise is to investigate the scaling failure, determine whether the issue lies with the Horizontal Pod Autoscaler, the worker nodes, or the Cluster Autoscaler, identify the root cause, restore automatic scaling, and implement measures to prevent similar incidents in the future.

---

# Incident Details

## Horizontal Pod Autoscaler (HPA)

```text
Desired Replicas : 15

Current Replicas : 5
```

The HPA has correctly determined that the application requires fifteen replicas based on current workload.

However, only five replicas are running.

---

## Pending Pods

```text
0/3 nodes available:

Insufficient CPU
```

Kubernetes attempted to schedule the remaining pods but failed because all worker nodes have exhausted their available CPU resources.

---

## Cluster Autoscaler Logs

```text
No node group config found
```

Instead of adding new worker nodes, the Cluster Autoscaler reports that it cannot find a valid node group configuration.

---

# Current Architecture

```
Client Requests

        │

        ▼

Application Deployment

        │

        ▼

Horizontal Pod Autoscaler

        │

        ▼

Kubernetes Scheduler

        │

        ▼

Amazon EKS Worker Nodes

        │

        ▼

Cluster Autoscaler

        │

        ▼

EC2 Auto Scaling Group / Managed Node Group
```

Under normal conditions, increasing application load causes the HPA to create additional pod replicas. If the existing worker nodes do not have sufficient resources, the Cluster Autoscaler automatically launches new EC2 instances, allowing Kubernetes to schedule the pending pods.

In this incident, that final step never occurs.

---

# Objective of the Investigation

The investigation focuses on answering three questions.

- Is the Horizontal Pod Autoscaler working correctly?
- Is there a problem with the worker nodes?
- Is the Cluster Autoscaler responsible for the failure?

---

# Understanding Kubernetes Scaling

Kubernetes uses two different scaling mechanisms.

### Horizontal Pod Autoscaler (HPA)

The HPA increases or decreases the number of application pods based on metrics such as CPU or memory utilization.

Example

```
Current Replicas

5

↓

CPU Usage Increases

↓

Desired Replicas

15
```

The HPA only creates additional pods.

It does **not** create new worker nodes.

---

### Cluster Autoscaler

The Cluster Autoscaler monitors pending pods.

If Kubernetes cannot schedule pods because of insufficient resources, the Cluster Autoscaler increases the size of the worker node group.

Example

```
Pending Pods

↓

Cluster Autoscaler

↓

New EC2 Nodes

↓

Pods Scheduled
```

---

# Expected Scaling Flow

When everything is configured correctly, the scaling process works as follows.

```
Traffic increases

↓

CPU utilization increases

↓

HPA requests more replicas

↓

New pods created

↓

Scheduler detects insufficient CPU

↓

Cluster Autoscaler launches new worker nodes

↓

Pods scheduled successfully

↓

Application scales normally
```

---

# What Actually Happened

The first part of the process completed successfully.

```
Traffic increases

↓

CPU utilization increases

↓

HPA requests 15 replicas

↓

New pods created
```

However, Kubernetes could not place the new pods on any worker node.

```
Scheduler

↓

Insufficient CPU

↓

Pods remain Pending
```

The Cluster Autoscaler should now create additional worker nodes.

Instead, it reports

```
No node group config found
```

As a result

```
No new nodes

↓

Pending pods remain unscheduled

↓

Application capacity never increases
```

---

# How This Incident Can Be Simulated

The scenario can be reproduced in a test EKS cluster.

---

## Step 1

Create an EKS cluster with a small Managed Node Group.

Example

```
3 worker nodes
```

Each node has limited CPU capacity.

---

## Step 2

Deploy an application.

Configure

- CPU requests
- CPU limits
- Horizontal Pod Autoscaler

Example

```
Minimum Replicas

5

Maximum Replicas

20
```

---

## Step 3

Generate high traffic.

CPU utilization increases.

The HPA increases the desired replica count.

Example

```
Desired Replicas

15
```

---

## Step 4

The worker nodes quickly run out of CPU resources.

Run

```bash
kubectl get pods
```

Several pods remain in the

```
Pending
```

state.

---

## Step 5

Now intentionally misconfigure the Cluster Autoscaler.

Examples include

- remove required IAM permissions
- remove Auto Scaling Group tags
- deploy with incorrect node group configuration
- point the autoscaler to a non-existent node group

---

## Step 6

Observe the autoscaler logs.

```text
No node group config found
```

No additional worker nodes are created.

The incident has now been reproduced successfully.

---

# Investigation Process

The investigation should begin with the Horizontal Pod Autoscaler.

Run

```bash
kubectl get hpa
```

The output shows

```
Desired Replicas

15

Current Replicas

5
```

This indicates that the HPA has correctly calculated the required number of replicas.

The HPA itself is functioning normally.

---

The next step is to inspect the pending pods.

Run

```bash
kubectl describe pod <pending-pod>
```

Scheduler events show

```
Insufficient CPU
```

This confirms that Kubernetes wants to schedule the pods but no worker node has enough available resources.

---

The final step is to inspect the Cluster Autoscaler logs.

Run

```bash
kubectl logs deployment/cluster-autoscaler -n kube-system
```

The logs report

```
No node group config found
```

This indicates that the autoscaler cannot identify a scalable worker node group.

---

# HPA Investigation

The Horizontal Pod Autoscaler should be checked first.

Verify

```bash
kubectl describe hpa
```

Things to confirm

- Current CPU utilization
- Target CPU utilization
- Desired replica count
- Scaling events

In this incident

```
Desired Replicas

15
```

The HPA is behaving exactly as expected.

There is no indication that the HPA configuration is incorrect.

---

# Worker Node Investigation

The worker nodes should now be examined.

Run

```bash
kubectl top nodes
```

Expected observation

```
CPU utilization

Nearly 100%
```

Run

```bash
kubectl describe node
```

Scheduler events confirm

```
Insufficient CPU
```

The nodes are healthy.

The problem is simply that they have reached their resource limits.

---

# Cluster Autoscaler Investigation

The Cluster Autoscaler is responsible for creating additional worker nodes.

The log message

```
No node group config found
```

suggests that it cannot discover a scalable node group.

Possible causes include

---

## 1. Missing Auto Scaling Group Tags

Managed Node Groups or Auto Scaling Groups must contain the required Cluster Autoscaler tags.

Without these tags, the autoscaler ignores the node group.

---

## 2. Incorrect Cluster Name

The autoscaler may be configured with the wrong cluster name.

It therefore searches for node groups belonging to another cluster.

---

## 3. Missing IAM Permissions

The autoscaler requires permissions such as

- Auto Scaling Describe
- Auto Scaling Update
- Auto Scaling SetDesiredCapacity

Without these permissions, scaling cannot occur.

---

## 4. Incorrect Node Group Configuration

The autoscaler may reference a node group that no longer exists.

---

## 5. Autoscaler Deployment Misconfiguration

The deployment arguments may specify incorrect discovery settings.

---

# Root Cause

Based on the available evidence, the Horizontal Pod Autoscaler is operating correctly.

The worker nodes are functioning normally but have exhausted their available CPU resources.

The actual failure occurs within the Cluster Autoscaler.

Because it cannot discover a valid node group configuration, it never launches additional worker nodes.

Without new nodes, Kubernetes cannot schedule the pending pods, preventing the application from scaling beyond five replicas.

---

# Resolution

The issue can be resolved by correcting the Cluster Autoscaler configuration.

---

## Fix 1

Verify that the Managed Node Group or Auto Scaling Group exists and is configured correctly.

---

## Fix 2

Ensure the required Cluster Autoscaler discovery tags are present on the node group.

Example tags include

```
k8s.io/cluster-autoscaler/enabled

true
```

and

```
k8s.io/cluster-autoscaler/<cluster-name>

owned
```

---

## Fix 3

Verify the Cluster Autoscaler deployment arguments.

Ensure the cluster name matches the actual EKS cluster.

---

## Fix 4

Verify IAM permissions.

The Cluster Autoscaler IAM Role should have permission to

- describe Auto Scaling Groups
- modify desired capacity
- terminate instances when required

---

## Fix 5

Restart the Cluster Autoscaler.

```bash
kubectl rollout restart deployment cluster-autoscaler -n kube-system
```

---

## Fix 6

Generate load again.

The autoscaler should now create additional worker nodes automatically.

Once the new nodes join the cluster, Kubernetes schedules the pending pods and the application reaches the desired replica count.

---

# Verification

After applying the fixes, verify each component.

Check the HPA.

```bash
kubectl get hpa
```

Desired and current replicas should eventually match.

---

Check the worker nodes.

```bash
kubectl get nodes
```

New nodes should appear.

---

Check pending pods.

```bash
kubectl get pods
```

Previously pending pods should transition to

```
Running
```

---

Inspect Cluster Autoscaler logs.

```bash
kubectl logs deployment/cluster-autoscaler -n kube-system
```

Successful node scale-up events should be visible.

---

Verify the application.

Run

```bash
kubectl get deployment
```

The deployment should eventually report

```
Desired Replicas

15

Available Replicas

15
```

---

# Preventive Measures

To reduce the likelihood of similar incidents, the following best practices should be adopted.

### 1. Enable Proper Node Group Discovery

Ensure all Managed Node Groups or Auto Scaling Groups contain the required Cluster Autoscaler discovery tags.

---

### 2. Validate Autoscaler Configuration

Review the Cluster Autoscaler deployment whenever a new EKS cluster or node group is created to ensure the correct cluster name and discovery settings are used.

---

### 3. Grant Appropriate IAM Permissions

Assign only the required AWS permissions while ensuring the autoscaler can discover and scale node groups successfully.

---

### 4. Monitor Pending Pods

Configure alerts whenever pods remain in the `Pending` state for longer than an acceptable threshold.

---

### 5. Monitor Autoscaler Logs

Create CloudWatch or Prometheus alerts for Cluster Autoscaler errors such as

```
No node group config found
```

---

### 6. Perform Regular Scaling Tests

Periodically simulate increased traffic in a non-production environment to verify that both the HPA and Cluster Autoscaler respond correctly.

---

### 7. Configure Resource Requests Carefully

Avoid setting CPU requests unnecessarily high, as this can prevent efficient scheduling and lead to resource fragmentation.

---

### 8. Maintain Infrastructure as Code

Manage EKS node groups, IAM roles, and Cluster Autoscaler configuration using Infrastructure as Code tools to reduce configuration drift.

---

### 9. Review Cluster Capacity Regularly

Monitor node utilization trends and ensure that the cluster always has sufficient capacity to handle expected traffic spikes.

---

# Lessons Learned

This incident demonstrates that successful application scaling depends on multiple Kubernetes components working together.

The Horizontal Pod Autoscaler correctly detected increased demand and requested additional replicas. Kubernetes also attempted to schedule the new pods. The failure occurred only because the Cluster Autoscaler could not discover a valid node group and therefore never provisioned additional worker nodes.

The investigation highlights the importance of monitoring every stage of the scaling process rather than assuming that the HPA alone is responsible for application scalability.

---

# Conclusion

This case study demonstrates how application scaling in Amazon EKS depends on both pod-level and infrastructure-level autoscaling.

The Horizontal Pod Autoscaler successfully identified increased workload and requested additional replicas, while Kubernetes correctly reported insufficient CPU resources on the existing worker nodes. The actual root cause was a misconfigured Cluster Autoscaler that could not identify a valid node group, preventing new worker nodes from being created.

By validating HPA behavior, examining node resource availability, reviewing Cluster Autoscaler logs, and correcting node group discovery and IAM configuration, the scaling process can be restored successfully. Continuous monitoring, regular scaling tests, proper node group tagging, and well-maintained autoscaler configuration help ensure that production workloads continue to scale reliably during periods of increased demand.