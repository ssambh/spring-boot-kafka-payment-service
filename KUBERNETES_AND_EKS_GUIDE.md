# Kubernetes & Amazon EKS — Complete Architecture Guide (TFS Perspective)

This guide explains how **Kubernetes (K8s)** works under the hood, how its components fit together for a Java/Spring Boot microservices team, and how **Amazon EKS** runs Kubernetes inside **AWS** at an enterprise like Toyota Financial Services (TFS).

## Scope Guide (What a Backend Engineer Actually Needs)

| Tag | Meaning |
|---|---|
| ✅ **Core BE** | You use, configure, or debug this on the job. Know it well for interviews. |
| 🟡 **Good to know** | Platform/DevOps owns the setup, but knowing how it works makes you great at system design and triage. |
| ❌ **Beyond scope** | Owned by DevOps / Cloud Infrastructure teams. High-level awareness is plenty. |

---

## 0. Start Here: What Is Kubernetes? (Beginner's Glossary) — ✅ Core BE

If you have **never heard of Kubernetes before**, read this section first so every term in the rest of the guide makes immediate sense.

### What is Kubernetes in plain English?
First, remember **Docker**: Docker packages your Spring Boot app (code + Java runtime + libraries) into a self-contained box called a **Container** so it runs the exact same way everywhere.

Now imagine you are Toyota Financial Services and you need to run **500 containers** across **50 servers**, 24/7, with zero downtime. You can't start and restart them by hand.

**Kubernetes** (often shortened to **K8s** — the letter `K`, 8 letters `ubernete`, and `s`) is an **automated cluster manager (orchestrator)** for containers. You tell Kubernetes *"keep 3 copies of `payment-service` running at all times,"* and Kubernetes automatically places them on servers, routes traffic to them, scales them up when traffic spikes, and replaces them if they crash.

### How the Pieces Fit Inside Each Other

```mermaid
flowchart TD
    subgraph Cluster ["Kubernetes Cluster (The Entire Fleet of Servers)"]
        CP["Control Plane (The Brain: decides what runs where)"]
        subgraph Node1 ["Worker Node 1 (An EC2 Server)"]
            subgraph Pod1 ["Pod (Smallest K8s Unit - Gets 1 IP)"]
                C1["Container (Your Running payment-service App)"]
            end
        end
        subgraph Node2 ["Worker Node 2 (Another EC2 Server)"]
            subgraph Pod2 ["Pod"]
                C2["Container (2nd Copy of payment-service)"]
            end
        end
        CP -.->|"Manages & Schedules"| Node1
        CP -.->|"Manages & Schedules"| Node2
    end
```

### Plain-English Glossary of Every Term Used in This Guide

| Term | Plain-English Meaning | Everyday Analogy |
|---|---|---|
| **Image** | A packaged, read-only blueprint of your app (code + Java + OS libs) built by Docker and stored in a registry (like AWS ECR). | A recipe |
| **Container** | A live, running instance of a Docker Image. | A cooked meal made from the recipe |
| **Cluster** | The complete Kubernetes system: the Brain (Control Plane) plus all the servers (Worker Nodes) working together as one unit. | An entire shipping port |
| **Control Plane** | The "Brain" of Kubernetes. It doesn't run your business apps; it decides which server gets which container and fixes crashes. | The Air Traffic Control Tower |
| **Worker Node (Node)** | A physical or cloud server (an **EC2** machine in AWS) that provides CPU and RAM to actually run your containers. | A cargo ship carrying containers |
| **Pod** | The **smallest unit** Kubernetes creates and manages. Usually a lightweight wrapper around **1 running container** of your app, giving it an IP address and shared storage. | A lunchbox holding the meal, with a delivery address sticker |
| **Deployment** | A rule you give Kubernetes saying *"run 3 replicas of `payment-service:v2` and upgrade them smoothly with zero downtime."* | A restaurant manager ensuring 3 chefs are always on shift |
| **ReplicaSet** | The helper created by a Deployment whose only job is keeping the exact count of Pods alive (e.g., if 1 dies, create a new one). | The shift attendance tracker |
| **Service** | A **single permanent DNS name and internal IP** (like `http://payment-service`) that spreads traffic across Pods whose IPs keep changing. | A company's main phone number forwarding to available agents |
| **Ingress** | An HTTP traffic router at the edge of the cluster that sends `/payments` to `payment-service` and `/loans` to `loan-service`. | A building lobby receptionist directing visitors to the right floor |
| **Namespace** | A virtual folder inside a cluster used to separate teams or environments (e.g., `payments-dev` vs `payments-prod`). | Separate office suites inside one building |
| **ConfigMap** | Key-value non-sensitive settings (like URLs or log levels) injected into Pods so you don't hardcode them in your app. | A settings sheet taped to the wall |
| **Secret** | Like a ConfigMap, but meant for sensitive values (DB passwords, API keys) — typically synced from AWS Secrets Manager. | A locked safe for passwords |
| **Manifest (YAML)** | A text file written in YAML where you describe your Desired State (how many Pods, which image, CPU/RAM limits, probes). | The blueprint / work order you hand to Kubernetes |
| **`kubectl`** | The command-line tool engineers run on their laptop or CI pipeline to talk to Kubernetes (`kubectl get pods`, `kubectl logs`). | The remote control for the cluster |
| **Health Probes** | Automatic HTTP checks Kubernetes pings on your app (e.g., `/actuator/health`) to know if it started up, is ready for traffic, or froze. | Checking a patient's pulse |
| **HPA (Autoscaler)** | *Horizontal Pod Autoscaler* — automatically adds more Pods when traffic/CPU spikes and removes them when traffic drops. | Opening extra checkout lanes during a rush |
| **Amazon EKS** | *Elastic Kubernetes Service* — AWS's managed Kubernetes where AWS runs and maintains the Control Plane for you inside AWS. | Renting a fully staffed control tower instead of building one |

---

## 1. Why Kubernetes Exists & Core Philosophy — ✅ Core BE

Running 3 Docker containers on your laptop with `docker-compose` is easy. Running **500+ microservice containers across 50 servers** in production creates hard problems:
*   What if a server loses power at 3 AM? Who moves its containers to a healthy server?
*   How do you deploy a new version of `payment-service` with **zero downtime**?
*   How do you automatically scale from 3 containers to 30 during peak loan-payment days (1st of the month)?
*   How does `loan-service` find `payment-service` when container IP addresses keep changing?

**Kubernetes** solves all of this using one central principle: **Declarative Desired State**.

### The Thermostat Analogy (Reconciliation Loop)
You do **not** tell Kubernetes step-by-step commands like *"start container 1 on Server A, then start container 2 on Server B."*
Instead, you hand Kubernetes a YAML file saying:
> *"Desired State: Always keep **3 healthy copies** of `payment-service:v2.1` running."*

Kubernetes runs an endless **Reconciliation Loop** (just like a thermostat set to 72°F): it constantly checks the **Actual State** against the **Desired State** and automatically fixes any difference.

```mermaid
flowchart LR
    Desired["Desired State in etcd (3 payment-service Pods)"] --> Compare{"Compare Actual vs Desired"}
    Actual["Actual State on Worker Nodes (Only 2 Pods Alive)"] --> Compare
    Compare -->|"Match (3 == 3)"| Wait["Do Nothing - Keep Watching"]
    Compare -->|"Mismatch (2 != 3)"| Act["Controller Creates 1 New Pod"]
    Act --> Actual
```

If a Pod crashes, or an entire server dies, Kubernetes detects `2 != 3` and spins up a replacement Pod within seconds — **self-healing without waking up an engineer**.

---

## 2. Kubernetes Internal Architecture — 🟡 Good to know

A Kubernetes **Cluster** is split into two halves:
1.  **The Control Plane (The Brain):** Makes global decisions (scheduling, scaling, healing) and stores cluster state.
2.  **Worker Nodes (The Muscle):** The servers (EC2 machines in AWS) where your actual Docker containers run.

```mermaid
flowchart TD
    Dev["Backend Engineer / CI-CD Pipeline (kubectl)"] -->|"HTTPS REST API"| API

    subgraph ControlPlane ["Control Plane (The Brain)"]
        API["kube-apiserver (Front Door)"]
        ETCD[("etcd (Key-Value Cluster Database)")]
        Sched["kube-scheduler (Picks Best Node)"]
        KCM["kube-controller-manager (Reconciliation Loops)"]
        CCM["cloud-controller-manager (Talks to AWS APIs)"]

        API <--> ETCD
        API <--> Sched
        API <--> KCM
        API <--> CCM
    end

    subgraph Node1 ["Worker Node 1 (EC2 Server)"]
        K1["kubelet (Node Agent)"]
        KP1["kube-proxy (Network Rules)"]
        CR1["containerd (Container Runtime)"]
        P1["Pod: payment-service-1"]
        P2["Pod: loan-service-1"]

        K1 --> CR1
        CR1 --> P1
        CR1 --> P2
    end

    subgraph Node2 ["Worker Node 2 (EC2 Server)"]
        K2["kubelet (Node Agent)"]
        KP2["kube-proxy (Network Rules)"]
        CR2["containerd (Container Runtime)"]
        P3["Pod: payment-service-2"]
        P4["Pod: payment-service-3"]

        K2 --> CR2
        CR2 --> P3
        CR2 --> P4
    end

    API <--> K1
    API <--> K2
    API -.-> KP1
    API -.-> KP2
```

### 2.1 Control Plane Components (The Brain)

| Component | Job | Real-World Analogy |
|---|---|---|
| **`kube-apiserver`** | The **only** front door to the cluster. Every `kubectl` command, controller check, and node heartbeat talks exclusively to the API Server. Handles authentication and validation. | Air Traffic Control Tower |
| **`etcd`** | A distributed, consistent key-value database that stores the entire cluster state (every Deployment, Pod, Service, ConfigMap). **Only** the API Server talks directly to `etcd`. | The Cluster's Permanent Memory |
| **`kube-scheduler`** | Watches for newly created Pods that have no Node assigned. Evaluates CPU/RAM availability, affinity rules, and Availability Zones, then assigns the Pod to the best Worker Node. | The Seating Host at a Restaurant |
| **`kube-controller-manager`** | Runs dozens of background control loops (Deployment controller, Node controller, Endpoint controller) that continuously push Actual State toward Desired State. | The Floor Managers |
| **`cloud-controller-manager`** | Connects Kubernetes to cloud-specific APIs (e.g., asking AWS to provision an ALB Load Balancer or attach an EBS disk). | The AWS Liaison |

### 2.2 Worker Node Components (The Muscle)

| Component | Job |
|---|---|
| **`kubelet`** | An agent running on every Worker Node. It listens to the API Server for Pod assignments, tells the container runtime to start/stop containers, runs health checks, and reports Pod status back to the Control Plane. |
| **Container Runtime (`containerd`)** | The low-level engine that pulls Docker images from a registry (like AWS ECR) and actually runs the containers. *(Kubernetes no longer uses the Docker Engine directly, though standard Docker images work identically.)* |
| **`kube-proxy`** | Maintains network rules (`iptables` / `IPVS`) on each node so traffic sent to a Kubernetes **Service** gets routed to healthy Pod IPs across the cluster. |

---

## 3. Step-by-Step: What Happens When You Deploy `payment-service`? — ✅ Core BE

When your CI/CD pipeline runs `kubectl apply -f deployment.yaml` asking for 3 replicas of `payment-service`, here is the exact chain reaction:

```mermaid
sequenceDiagram
    autonumber
    actor CICD as CI/CD Pipeline
    participant API as kube-apiserver
    participant ETCD as etcd Database
    participant CM as Controller Manager
    participant Sched as kube-scheduler
    participant Kubelet as Worker Node kubelet
    participant ECR as Amazon ECR (Image Registry)

    CICD->>API: Apply Deployment (replicas: 3, image: payment-service:v2)
    API->>API: Authenticate & Validate YAML
    API->>ETCD: Save Desired State (Deployment)
    API-->>CICD: 200 OK (Deployment accepted)

    CM->>API: Watch detects new Deployment
    CM->>API: Create ReplicaSet & 3 Pending Pod records
    API->>ETCD: Save 3 Pending Pods (nodeName = empty)

    Sched->>API: Watch detects unassigned Pods
    Sched->>Sched: Score Worker Nodes by free CPU, RAM, and AZ spread
    Sched->>API: Bind Pod-1 to Node-1, Pod-2 & Pod-3 to Node-2
    API->>ETCD: Update Pod node assignments

    Kubelet->>API: Watch detects Pod-1 assigned to my Node
    Kubelet->>ECR: Pull Docker image payment-service:v2
    ECR-->>Kubelet: Image layers downloaded
    Kubelet->>Kubelet: containerd starts Spring Boot JVM container
    Kubelet->>Kubelet: Poll /actuator/health/readiness -> 200 UP
    Kubelet->>API: Update Pod-1 status = Running and Ready
```

Notice how **nothing calls another component directly** — every component watches and updates the `kube-apiserver` (an event-driven design, just like Kafka!).

---

## 4. Core Kubernetes Building Blocks — ✅ Core BE

These are the Kubernetes objects you will actually see in your team's Git repositories and debug every week.

```mermaid
flowchart TD
    subgraph NS ["Namespace: tfs-payments-prod"]
        Ing["Ingress (HTTP Routing Rules)"] --> Svc["Service: payment-service (Stable DNS & Internal Load Balancer)"]
        Svc --> P1["Pod 1: Spring Boot + Log Sidecar"]
        Svc --> P2["Pod 2: Spring Boot + Log Sidecar"]
        Svc --> P3["Pod 3: Spring Boot + Log Sidecar"]

        Dep["Deployment (Desired Replicas = 3)"] --> RS["ReplicaSet (Current Version v2)"]
        RS --> P1
        RS --> P2
        RS --> P3

        CM["ConfigMap (Non-Sensitive Config)"] -.->|"Env Vars"| P1
        Sec["Secret (DB URL / Credentials Ref)"] -.->|"Env Vars / Volume"| P1
    end
```

### 4.1 Pod
*   The **smallest deployable unit** in Kubernetes.
*   Usually wraps **1 main container** (your Spring Boot app), plus optional **sidecar containers** (e.g., a Fluent Bit log shipper or an Istio/Envoy security proxy).
*   All containers inside a Pod share the same **IP address**, **localhost**, and **storage volumes**.
*   **Ephemeral:** Pods are disposable. Never save local files or user sessions inside a Pod.

### 4.2 Deployment & ReplicaSet (Zero-Downtime Rolling Updates)
You never create standalone Pods in production. You create a **Deployment**, which manages a **ReplicaSet**, which keeps `N` Pods alive.

When you release `v2.0` over `v1.0`, the Deployment performs a **Rolling Update** automatically:

```mermaid
flowchart LR
    S1["Step 1: 3 Pods on v1"] --> S2["Step 2: Spin up 1 Pod on v2 and wait for Readiness UP"]
    S2 --> S3["Step 3: Terminate 1 Pod on v1 (2 v1 + 1 v2)"]
    S3 --> S4["Step 4: Repeat until all 3 Pods are on v2"]
```

*   If `v2.0` fails its `/actuator/health/readiness` check (e.g., a bug crashes Spring Boot on startup), Kubernetes **pauses the rollout** automatically — your `v1.0` Pods stay alive and customers see **zero downtime**.
*   Instant rollback: `kubectl rollout undo deployment/payment-service`.

### 4.3 Service & Internal DNS (CoreDNS)
Because Pod IPs change every time a Pod restarts, other services never hardcode Pod IPs. A **Service** gives a group of Pods (matched by labels like `app: payment-service`) **one stable virtual IP and DNS name**.
*   **`ClusterIP` (Default, most common):** Internal-only IP inside the cluster. `loan-service` calls `http://payment-service.tfs-payments-prod.svc.cluster.local` (or simply `http://payment-service` in the same namespace).
*   **`NodePort`:** Opens a static port on every Worker Node (rarely used directly in production).
*   **`LoadBalancer`:** Asks AWS to create a cloud Load Balancer pointing to the Service.

### 4.4 Ingress
A `LoadBalancer` Service creates one AWS Load Balancer per microservice — expensive if you have 50 microservices. **Ingress** lets **one single AWS Application Load Balancer (ALB)** route traffic to many internal Services based on URL path or hostname:
*   `api.tfs.com/v1/payments/*` -> `payment-service`
*   `api.tfs.com/v1/loans/*` -> `loan-service`

### 4.5 ConfigMaps & Secrets
Never hardcode environment-specific values inside your Docker image — the **same** Docker image moves from `dev` -> `qa` -> `prod`.
*   **`ConfigMap`:** Non-sensitive config (Kafka bootstrap URL, log level, feature flags), injected as environment variables or mounted files.
*   **`Secret`:** Sensitive values (API keys, DB passwords). *(Note: Standard K8s Secrets are only Base64-encoded by default, so TFS integrates with **AWS Secrets Manager** instead of committing Secrets to Git.)*

### 4.6 Namespaces
Virtual folders inside one cluster to isolate teams or environments (e.g., `payments-prod`, `loans-prod`, `monitoring`), each with its own RBAC permissions and CPU/memory quotas.

### 4.7 What a Real Spring Boot `deployment.yaml` Looks Like — ✅ Core BE

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
  namespace: tfs-payments-prod
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0         # Never drop below 3 healthy pods during deploy
      maxSurge: 1               # Spin up 1 extra pod at a time
  selector:
    matchLabels:
      app: payment-service
  template:
    metadata:
      labels:
        app: payment-service
    spec:
      serviceAccountName: payment-service-sa   # Links to AWS IAM Role (IRSA)
      containers:
        - name: payment-service
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/payment-service:1.4.2
          ports:
            - containerPort: 8081
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "prod"
            - name: JAVA_TOOL_OPTIONS
              value: "-XX:MaxRAMPercentage=75.0"   # Prevent JVM OOMKilled!
          envFrom:
            - configMapRef:
                name: payment-service-config
          resources:
            requests:            # Guaranteed minimum (used by Scheduler)
              cpu: "500m"        # 0.5 CPU core
              memory: "512Mi"
            limits:              # Hard ceiling
              cpu: "1000m"       # 1 full CPU core (throttled above this)
              memory: "1024Mi"   # Killed with OOMKilled above this!
          startupProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8081
            failureThreshold: 30
            periodSeconds: 5     # Up to 150s for Spring Boot JVM to boot
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8081
            periodSeconds: 10    # Fail -> remove Pod from Service traffic
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8081
            periodSeconds: 15    # Fail -> restart the Pod container
```

---

## 5. Health Probes, Resource Limits & Auto-Scaling — ✅ Core BE

### 5.1 The 3 Health Probes (Mapped to Spring Boot Actuator)
Spring Boot 2.3+ exposes Kubernetes-ready health endpoints when you set `management.endpoint.health.probes.enabled=true`:

| Probe | Question Kubernetes Asks | Action When It Fails | Spring Boot Endpoint |
|---|---|---|---|
| **Startup Probe** | *"Has the JVM finished booting?"* | Waits (disables liveness/readiness until ready; restarts if timeout exceeded) | `/actuator/health/liveness` |
| **Readiness Probe** | *"Can this Pod accept HTTP traffic right now?"* | **Removes Pod from Load Balancer / Service** (does NOT restart it) | `/actuator/health/readiness` |
| **Liveness Probe** | *"Is this app frozen / deadlocked?"* | **Kills and restarts the container** | `/actuator/health/liveness` |

> **Interview tip:** Never make your **Liveness** probe check external dependencies like PostgreSQL or Kafka! If RDS has a 5-second blip and your liveness probe fails, Kubernetes will restart *every single Pod in your company at the same time* (a "restart storm"). Put dependency checks on **Readiness**, not Liveness.

### 5.2 Requests vs Limits (and the JVM Memory Trap)
*   **`requests`:** What the `kube-scheduler` reserves when choosing a Worker Node.
*   **`limits`:** The strict ceiling enforced by Linux cgroups.
    *   Exceed **CPU limit** -> Your app gets **throttled** (slow responses, high latency).
    *   Exceed **Memory limit** -> Linux kernel immediately assassinates the container (**`OOMKilled`**, exit code `137`).
*   **Java/Spring Boot Tip:** A JVM needs memory for both **Heap** and **Non-Heap** (Metaspace, thread stacks, GC overhead). Setting `-XX:MaxRAMPercentage=75.0` keeps the Heap at 75% of the Pod's memory limit, leaving 25% headroom so the JVM doesn't get `OOMKilled`.

### 5.3 Two-Tier Auto-Scaling (HPA + Karpenter/Cluster Autoscaler)

Scaling happens at **two separate levels**:

```mermaid
flowchart TD
    Traffic["1st of Month Traffic Spike"] --> HPA["HPA - Horizontal Pod Autoscaler (Watches CPU > 70% or Kafka Lag)"]
    HPA -->|"Scale Deployment: 3 -> 15 Pods"| Pods["12 New Pods Created"]
    Pods --> Check{"Room on Existing EC2 Nodes?"}
    Check -->|"Yes"| Run["Pods Scheduled Immediately"]
    Check -->|"No - Pods Stuck Pending"| Karp["Karpenter / Cluster Autoscaler (Node Level)"]
    Karp -->|"Calls AWS EC2 API"| EC2["Launches New EC2 Worker Nodes"]
    EC2 --> Run
```

1.  **HPA (Horizontal Pod Autoscaler) — ✅ Core BE:** Scales the **number of Pods** up/down based on CPU, memory, or custom metrics (like Kafka consumer lag using **KEDA**).
2.  **Cluster Autoscaler / Karpenter — 🟡 Good to know:** Scales the **number of EC2 Worker Nodes** when Pods are stuck in `Pending` because all current nodes are full.

---

## 6. How Amazon EKS Works in AWS (TFS Enterprise Architecture) — ✅ / 🟡

Running raw Kubernetes yourself is brutal — if `etcd` corrupts or the Control Plane goes down across Availability Zones, your entire company stops.

**Amazon EKS (Elastic Kubernetes Service)** is AWS's **managed Kubernetes**.

### 6.1 The EKS Shared Responsibility Split

| Layer | Who Owns It? | What It Includes |
|---|---|---|
| **Control Plane (`kube-apiserver`, `etcd`, Scheduler, Controllers)** | **AWS** | Runs across **3 Availability Zones**, auto-heals, auto-scales, backs up `etcd`, patches security vulnerabilities. You never see or SSH into Control Plane servers. |
| **Worker Nodes, VPC Networking, Add-ons, Cluster Upgrades** | **TFS Platform / DevOps Team** (❌) | Provisioning Managed Node Groups or Karpenter, configuring VPC subnets/Security Groups, installing ALB Controller & monitoring agents. |
| **Application Manifests, Dockerfiles, Probes, JVM Tuning, Logs** | **Backend Engineers (YOU)** (✅) | Writing/maintaining `deployment.yaml` / Helm charts, setting CPU/RAM limits, Actuator probes, consuming secrets, debugging Pods. |

### 6.2 Full TFS Production Architecture on Amazon EKS

```mermaid
flowchart TD
    User["Toyota Mobile App / Web"] --> R53["Amazon Route 53 (DNS)"]
    R53 --> WAF["AWS WAF + API Gateway"]
    WAF --> ALB["AWS Application Load Balancer (Public Subnets)"]

    subgraph AWS_Control ["AWS-Managed Account (Hidden from TFS)"]
        CP["EKS Control Plane (Multi-AZ API Server + etcd)"]
    end

    subgraph VPC ["TFS AWS VPC (Private Subnets across Multiple AZs)"]
        subgraph AZ1 ["Availability Zone us-east-1a"]
            subgraph N1 ["EC2 Worker Node 1"]
                P1["Pod: payment-service (VPC IP 10.0.1.12)"]
                L1["Pod: loan-service (VPC IP 10.0.1.18)"]
            end
        end

        subgraph AZ2 ["Availability Zone us-east-1b"]
            subgraph N2 ["EC2 Worker Node 2"]
                P2["Pod: payment-service (VPC IP 10.0.2.45)"]
                L2["Pod: loan-service (VPC IP 10.0.2.51)"]
            end
        end

        ALBCon["AWS Load Balancer Controller"]
        RDS[("Amazon RDS PostgreSQL (Multi-AZ)")]
        MSK{{"Amazon MSK (Kafka)"}}
        Redis[("Amazon ElastiCache (Redis)")]
    end

    ALB -->|"Direct to Pod IPs"| P1
    ALB -->|"Direct to Pod IPs"| P2
    CP <-->|"Control Traffic"| N1
    CP <-->|"Control Traffic"| N2
    ALBCon -.->|"Reconciles Ingress to ALB"| ALB

    P1 --> RDS
    P2 --> RDS
    P1 -->|"Publish Event"| MSK
    MSK -->|"Consume Event"| L1
    MSK -->|"Consume Event"| L2
    P1 --> Redis

    P1 -->|"Via IRSA IAM Role"| S3["Amazon S3 (Receipts)"]
    P1 -->|"Via Secrets CSI / ESO"| SM["AWS Secrets Manager"]
    N1 -.->|"Pull Images"| ECR["Amazon ECR"]
    N1 -.->|"Logs & Metrics"| CW["CloudWatch / Datadog"]
```

### 6.3 Compute Options on EKS — 🟡 Good to know

When EKS runs your Pods, the compute underneath comes from one of three options:

| Option | How It Works | When TFS Uses It |
|---|---|---|
| **EKS Managed Node Groups (EC2)** | AWS creates and manages EC2 Auto Scaling Groups for you (standard worker nodes). | Most common for steady Spring Boot microservices. |
| **Karpenter (on EC2)** | Modern open-source AWS autoscaler that picks the exact right EC2 instance type (including Spot/Graviton) in seconds when Pods need capacity. | Increasingly the enterprise default for cost + fast scaling. |
| **AWS Fargate (Serverless Pods)** | Zero EC2 nodes to manage — AWS spins up an isolated micro-VM per Pod automatically. | Batch jobs, isolated workloads, or teams that want zero EC2 management. |

*(AWS also offers **EKS Auto Mode**, where AWS automates node provisioning, storage, and load balancing even further.)*

### 6.4 How EKS Networking Works (Amazon VPC CNI) — 🟡 Good to know

In standard Kubernetes, Pods get fake "overlay" IPs that the outside network doesn't understand.
In **EKS**, the **Amazon VPC CNI plugin** gives every single Pod a **real, native IP address from your AWS VPC subnet** (e.g., `10.0.1.12`).

**Why this matters to you as a BE engineer:**
1.  Your Pod talks directly to **RDS, MSK, and ElastiCache** with zero network translation overhead.
2.  The **AWS ALB** routes traffic straight to your Pod's VPC IP (faster than hopping through `kube-proxy`).
3.  You can attach **AWS Security Groups** directly to Pods (e.g., *"only `payment-service` Pods can connect to Payment RDS port 5432"*).

### 6.5 How EKS Security Works: IAM Roles for Pods (IRSA / EKS Pod Identity) — ✅ Core BE

How does `payment-service` upload a PDF receipt to **Amazon S3** or read a DB password from **AWS Secrets Manager** *without* storing AWS access keys in code?

```mermaid
sequenceDiagram
    autonumber
    participant Pod as payment-service Pod
    participant SA as K8s ServiceAccount (payment-service-sa)
    participant STS as AWS STS (Security Token Service)
    participant S3 as Amazon S3 (tfs-receipts)

    Note over Pod,SA: DevOps links ServiceAccount to IAM Role (tfs-payment-role)
    Pod->>Pod: AWS SDK v2 starts up (Default Credentials Provider)
    Pod->>STS: Exchange Pod Identity / OIDC token for temporary AWS credentials
    STS->>STS: Verify ServiceAccount -> IAM Role mapping
    STS-->>Pod: Short-lived credentials (auto-rotated every hour)
    Pod->>S3: PutObject (receipt-123.pdf) signed with temporary credentials
    S3-->>Pod: 200 OK
```

*   **IRSA (IAM Roles for Service Accounts)** and the newer **EKS Pod Identity** both solve this cleanly.
*   Each microservice gets its **own** least-privilege IAM Role: `payment-service` can write to `tfs-receipts`, while `loan-service` cannot — even if both Pods run on the exact same EC2 server!
*   **Your job:** Use the standard **AWS SDK v2** default credentials chain and never put `AWS_ACCESS_KEY_ID` in code or `application.properties`.

### 6.6 How Ingress Works in EKS (AWS Load Balancer Controller) — 🟡 Good to know
Inside EKS runs a system Pod called the **AWS Load Balancer Controller**. Whenever your team deploys a Kubernetes `Ingress` YAML, this controller calls AWS APIs to automatically create/update a real **AWS Application Load Balancer (ALB)**, configure HTTPS certificates (from AWS ACM), and register your Pod IPs as targets.

### 6.7 How Secrets Reach Your Pods in EKS — ✅ Core BE
Instead of committing passwords to Git as Kubernetes Secrets, enterprises use **External Secrets Operator (ESO)** or the **Secrets Store CSI Driver**:
1.  DevOps/Security stores `DB_PASSWORD` in **AWS Secrets Manager**.
2.  The ESO/CSI integration inside EKS automatically pulls the secret using the Pod's IAM Role and mounts it as a file or environment variable inside the Pod.
3.  Spring Boot simply reads `${DB_PASSWORD}` from environment variables.

### 6.8 End-to-End CI/CD Deployment Flow to EKS — ✅ Core BE

```mermaid
flowchart LR
    Git["1. Developer Pushes Code to GitHub"] --> CI["2. CI Pipeline (Build JAR + Unit Tests)"]
    CI --> Docker["3. Build Docker Image"]
    Docker --> ECR["4. Push Image to Amazon ECR"]
    ECR --> CD["5. GitOps / CD (ArgoCD or Helm)"]
    CD --> EKS["6. Rolling Update on Amazon EKS"]
```

Most modern EKS shops package YAML files with **Helm** (templated YAML for dev/qa/prod) and deploy them with **ArgoCD** (GitOps: ArgoCD watches a Git repo of manifests and automatically syncs EKS to match Git).

---

## 7. Backend Engineer's Day-to-Day `kubectl` & Triage Playbook — ✅ Core BE

### Essential `kubectl` Commands

```bash
# List all pods in your namespace
kubectl get pods -n tfs-payments-prod

# Stream live Spring Boot logs from a pod
kubectl logs -f payment-service-7d9f8b-abc12 -n tfs-payments-prod

# See logs from the PREVIOUS crashed container (crucial for CrashLoopBackOff!)
kubectl logs --previous payment-service-7d9f8b-abc12 -n tfs-payments-prod

# Inspect events, OOMKilled reason, failed probes, and image pull errors
kubectl describe pod payment-service-7d9f8b-abc12 -n tfs-payments-prod

# Check deployment rollout progress or undo a bad release
kubectl rollout status deployment/payment-service -n tfs-payments-prod
kubectl rollout undo deployment/payment-service -n tfs-payments-prod

# Check CPU and memory usage of pods
kubectl top pods -n tfs-payments-prod

# Forward a remote pod port to your laptop for local debugging (usually dev/qa only)
kubectl port-forward svc/payment-service 8081:8081 -n tfs-payments-dev
```

### Production Triage Matrix

| Symptom / Status | What It Means | First Thing to Check |
|---|---|---|
| **`CrashLoopBackOff`** | App starts, throws an exception, dies, and K8s keeps restarting it with increasing backoff. | `kubectl logs --previous <pod>` — usually missing env var, bad DB URL, or Flyway migration failure. |
| **`OOMKilled` (Exit Code 137)** | Container exceeded its `memory.limits`. | `kubectl describe pod` -> check `Last State: OOMKilled`. Verify `-XX:MaxRAMPercentage=75.0`, inspect heap dump for leaks, or raise memory limit. |
| **`ImagePullBackOff`** | Worker Node cannot download the image from ECR. | Typo in image tag, image wasn't pushed to ECR, or Node IAM role lacks `ecr:GetDownloadUrlForLayer`. |
| **`Pending`** | Scheduler cannot find a Node with enough free CPU/RAM (or subnet ran out of VPC IPs). | `kubectl describe pod` -> look at `Events` (`Insufficient cpu` / `Insufficient memory`). Check Karpenter / Cluster Autoscaler. |
| **Pod `Running` but `0/1 Ready`** | App booted, but **Readiness Probe** (`/actuator/health/readiness`) is returning 503. | `kubectl describe pod` and app logs — often RDS or Kafka connection failed at startup, or Security Group blocks the port. |
| **502 / 503 errors during deploys** | Pod shut down while ALB was still sending requests to it. | Enable Spring Boot `server.shutdown=graceful` + add a K8s `preStop` sleep (e.g., 10s) so the ALB finishes draining connections first. |
| **`AccessDeniedException` to S3 / Secrets Manager** | Pod's IRSA / Pod Identity IAM Role is missing a permission. | Check `serviceAccountName` in `deployment.yaml` and ask DevOps to add the missing IAM action to the role. |

---

## 8. Quick Interview Summary — ✅ Core BE

1.  **Kubernetes** is a declarative orchestration system: you declare desired state (YAML), and control loops continuously reconcile actual state to match it.
2.  **Control Plane** (`apiserver`, `etcd`, `scheduler`, `controller-manager`) is the brain; **Worker Nodes** (`kubelet`, `containerd`, `kube-proxy`) run your **Pods**.
3.  **Deployments** handle zero-downtime rolling updates; **Services** give ephemeral Pods a stable DNS name; **Ingress** routes external HTTP traffic via a single ALB.
4.  **Probes + Limits** protect production: Readiness controls traffic routing, Liveness restarts deadlocked containers, and `-XX:MaxRAMPercentage=75.0` prevents JVM `OOMKilled`.
5.  **Amazon EKS** lets AWS run the Multi-AZ Control Plane while TFS runs Worker Nodes (EC2/Karpenter/Fargate) inside its private VPC, with native VPC Pod IPs (**VPC CNI**), automatic ALBs (**AWS Load Balancer Controller**), and keyless AWS permissions (**IRSA / Pod Identity**).
