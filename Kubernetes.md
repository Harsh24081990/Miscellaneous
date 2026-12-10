## **What is Kubernetes (K8s)?**

**Kubernetes (K8s)** is an open-source **container orchestration platform** used to automatically deploy, manage, scale, and monitor containerized applications.

In simple terms:

**Docker creates and runs containers, while Kubernetes manages those containers across multiple servers.**

### **1. Why do we need Kubernetes?**

Imagine your company has an application consisting of multiple services running in Docker containers.

Without Kubernetes, you may need to manually:

- Start and stop containers.
- Restart containers when they fail.
- Add more containers when traffic increases.
- Distribute application traffic across containers.
- Deploy new application versions.

**Kubernetes automates these activities.**

### **2. How Kubernetes works**

**Kubernetes Cluster**

Manages the complete environment

**Control Plane**

Schedules workloads, monitors health, and maintains the desired state

**Worker Node 1**

Pod 1

Container

Pod 2

Container

**Worker Node 2**

Pod 1

Container

Pod 2

Container

### **3. Important Kubernetes components**

| Component         | Explanation                                                              |
| ----------------- | ------------------------------------------------------------------------ |
| **Cluster**       | Group of machines managed by Kubernetes.                                 |
| **Node**          | A physical or virtual machine that runs workloads.                       |
| **Pod**           | Smallest deployable unit in Kubernetes; contains one or more containers. |
| **Control Plane** | Manages and controls the Kubernetes cluster.                             |
| **Deployment**    | Manages application replicas and updates.                                |
| **Service**       | Provides stable network access to Pods.                                  |

### **4. Kubernetes vs Docker**

| Docker                                                           | Kubernetes                                           |
| ---------------------------------------------------------------- | ---------------------------------------------------- |
| Packages applications into container images and runs containers. | Orchestrates containers across servers.              |
| Focuses on individual containers.                                | Focuses on managing distributed applications.        |
| Does not provide full cluster orchestration by itself.           | Provides scaling, recovery, and workload scheduling. |

### **5. Kubernetes in Azure and Databricks**

Since you work with Azure and Databricks, here's how Kubernetes relates to your environment.

**Azure:**

- Azure Kubernetes Service (AKS) is Microsoft's managed Kubernetes service.
- Companies use AKS to deploy APIs, microservices, and other containerized applications.

**Databricks:**

- Databricks manages the compute infrastructure used to execute Spark workloads.
- Kubernetes can be used to deploy and manage Apache Spark applications independently of Databricks.
- As a Databricks developer, you generally don't need to manage Kubernetes directly for normal notebook and Spark jobs.

### **6. Interview-ready definition**

> Kubernetes is an open-source container orchestration platform that automates deployment, scaling, load balancing, and self-healing of containerized applications across multiple machines.

**One-line notes:**

- **Docker:** Containerization.
- **Kubernetes:** Container orchestration.
- **AKS:** Azure's managed Kubernetes service.
- **Pod:** Smallest deployable unit in Kubernetes.
- **Node:** Machine that runs Pods.
- **Cluster:** Group of nodes managed by Kubernetes.

----------------------
# EXAMPLE Usages of K8 in Azure-Databricks project.

Suppose your ADF data pipeline also includes a custom Python API that processes incoming data.
You could deploy that API as a Docker container on Azure Kubernetes Service (AKS). ADF could then call the API through an HTTP endpoint.

In that scenario:
- AKS manages the custom API containers.
- ADF orchestrates the data pipeline.
- Databricks performs Spark transformations.
- Azure DevOps handles CI/CD deployment.

--------------------------
