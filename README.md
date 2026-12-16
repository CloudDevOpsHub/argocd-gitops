
# Argo CD GitOps

![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?logo=argo&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![GitOps](https://img.shields.io/badge/GitOps-FC6D26?logo=git&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?logo=yaml&logoColor=white)

## Overview

A GitOps configuration repository created to explore declarative Kubernetes deployments using Argo CD.

This repository contains Kubernetes deployment configurations and Argo CD resources for the Argo CD React Demo application.

It demonstrates the GitOps principle of maintaining the desired application state in Git, independently of the application source code.

## Related Repository

The application source code, Dockerfile, and CI workflows are maintained in:

[Argo CD React Demo](https://github.com/Piyush5527/argocd-react-demo)

## Why Separate Repositories?

This project follows a two-repository approach.

| Repository | Responsibility |
|---|---|
| argocd-react-demo | Application source code, containerization, and CI |
| argocd-gitops | Kubernetes deployment configurations and desired state |

Separating these responsibilities provides:

- Independent application and deployment configuration management.
- Clear separation between CI and CD.
- Version-controlled deployment configurations.
- Improved visibility into deployment changes.
- A Git history that can support deployment rollback.

## Architecture

```mermaid
flowchart LR
    subgraph CI[Continuous Integration]
        A[Application Repository] --> B[GitHub Actions]
        B --> C[Container Registry]
    end

    subgraph CD[GitOps Continuous Delivery]
        D[GitOps Repository] --> E[Argo CD]
        E -->|Reconcile| F[Kubernetes Cluster]
    end

    B -.->|Update desired image version| D
    C -->|Image pull| F
```

The diagram represents the intended CI/CD architecture.

Git stores the desired deployment configuration, while Argo CD compares it with the live Kubernetes state.

## Repository Structure

```text
argocd-gitops/
├── argocd/      # Argo CD configuration resources
├── k8s/         # Kubernetes deployment configurations
└── README.md
```

### argocd/

Contains configuration resources used to connect Argo CD with the GitOps deployment workflow.

### k8s/

Contains Kubernetes configuration files defining the desired application state.

## Prerequisites

- A running Kubernetes cluster
- kubectl configured to access the cluster
- Argo CD installed in the cluster
- Access to the container registry used by the application
- Git

For local experimentation, Kubernetes can be provided by Minikube, Kind, or Docker Desktop.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Piyush5527/argocd-gitops.git
cd argocd-gitops
```

### 2. Verify Kubernetes Connectivity

```bash
kubectl cluster-info
kubectl get nodes
```

### 3. Install Argo CD

If Argo CD is not already installed, follow the official installation guide:

[Argo CD Getting Started](https://argo-cd.readthedocs.io/en/stable/getting_started/)

### 4. Access the Argo CD Dashboard

For a standard installation in the `argocd` namespace:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open:

https://localhost:8080

### 5. Configure the Application

Review the resources inside the `argocd/` directory before applying them.

Ensure that the application configuration references:

- The correct Git repository URL.
- The intended Git branch or revision.
- The correct Kubernetes configuration path.
- The destination Kubernetes cluster.
- The intended destination namespace.
- The appropriate synchronization policy.

Create the application using the repository's Argo CD configuration or through the Argo CD dashboard.

### 6. Synchronize the Application

Argo CD compares the desired state in Git with the live Kubernetes resources.

If automated synchronization is enabled, Argo CD can initiate synchronization automatically.

Otherwise, initiate synchronization manually through the Argo CD dashboard.

## How the GitOps Workflow Works

### Step 1: Application Code Changes

A developer pushes changes to the application source repository.

### Step 2: Continuous Integration

The CI pipeline builds and publishes a new container image.

### Step 3: Update the Desired State

The deployment configuration in this repository is updated to reference the intended container image version.

For example:

```yaml
# Previous image version
image: example/react-demo:v1.0.0
```

```yaml
# Updated image version
image: example/react-demo:v1.1.0
```

These image references are illustrative examples.

### Step 4: Argo CD Detects the Difference

Argo CD monitors the configured Git repository and compares the desired application state with the live Kubernetes state.

If the states differ, the application may become OutOfSync.

### Step 5: Reconciliation

During synchronization, Argo CD applies the desired configuration to Kubernetes.

Kubernetes then manages the application rollout.

## Understanding Argo CD States

| State | Description |
|---|---|
| Synced | Live resources match the desired configuration |
| OutOfSync | Differences exist between desired and live resources |
| Healthy | Application resources satisfy their health checks |
| Progressing | Application resources are transitioning toward a healthy state |
| Degraded | One or more resources are unhealthy |

Synchronization status and health status are separate concepts.

## Verification

Use the following commands to inspect the deployed resources:

```bash
kubectl get deployments -A
kubectl get pods -A
kubectl get services -A
```

The Argo CD dashboard can also be used to inspect application health, synchronization status, and resource relationships.

## Troubleshooting

| Issue | What to check |
|---|---|
| Application OutOfSync | Git revision, manifests, and sync policy |
| ImagePullBackOff | Image reference and registry credentials |
| Pods not starting | Pod events, logs, and configuration |
| Application inaccessible | Service configuration and network access |
| Repository connection failure | Repository URL and authentication |

## Rollback

GitOps provides a version-controlled history of deployment configuration changes.

A previous application version can be restored by reverting the relevant configuration change in Git and synchronizing the application.

Ensure the previous container image is still available in the registry.

## Learning Objectives

- Understand declarative Kubernetes deployments.
- Explore GitOps and desired-state management.
- Understand Argo CD synchronization and reconciliation.
- Explore application health and deployment status.
- Understand separation of CI and CD responsibilities.
- Explore Git-based deployment rollback.

## References

- [Argo CD Documentation](https://argo-cd.readthedocs.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [OpenGitOps](https://opengitops.dev/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

## Author

**Piyush Jain**

Software Developer exploring cloud-native engineering,
GitOps, Kubernetes, and DevOps.

[GitHub Profile](https://github.com/Piyush5527)

---

This repository is part of my Argo CD learning series and is intended for educational and demonstration purposes.
