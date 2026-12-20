# CNCF Project Focus Series

> Educational deep-dives into CNCF projects through hands-on learning and real-world application in Financial Services environments.

## 📚 About This Series

The CNCF Project Focus is a learning series where I explore Cloud Native Computing Foundation projects by building production-ready examples, documenting lessons learned, and sharing practical insights from implementing these technologies in FinTech contexts.

**Focus Areas:**
- Hands-on GitHub repositories with deployable examples
- Real-world use cases in Financial Services
- Governance and FinOps patterns
- Integration with existing toolchains (Kyverno, ArgoCD, etc.)

**Format:**
- LinkedIn carousel for quick overview
- GitHub repository with complete examples
- Medium article for deep technical dive

---

## Published Episodes

### Arc #1 — Disciplined Composition: Infrastructure Foundations

> How do you compose cloud-native infrastructure that is reliable, observable, and cost-efficient? This first arc explores three foundational CNCF projects that answer this question from complementary angles: compute, infrastructure and networking.

| Episode | Project | GitHub Repository | Carousel | Medium Article | Published | Focus |
|---------|---------|-------------------|----------|----------------|-----------|-------|
| **#1** | **Knative** | [knative](https://github.com/christian-dussol-cloud-native/knative) | [Carousel](https://github.com/christian-dussol-cloud-native/knative/blob/main/carousel/CNCF%20Project%20Focus%20%231%20-%20Knative.pdf) | [Medium Article](https://medium.com/@christian.dussol/knative-stop-paying-for-idle-kubernetes-pods-ac5e6ec350fa) | Dec 2025 | Serverless, Cost Optimization, Auto-scaling |
| **#2** | **Crossplane** | [crossplane](https://github.com/christian-dussol-cloud-native/crossplane) | [Carousel](https://github.com/christian-dussol-cloud-native/crossplane/blob/main/carousel/CNCF%20Project%20Focus%20%232%20-%20Crossplane.pdf) | [Medium Article](https://medium.com/@christian.dussol/from-terraform-to-crossplane-exploring-multi-cloud-infrastructure-management-7dd65f3a81c7) | Jan 2026 | Multi-cloud, IaC, Platform Engineering |
| **#3** | **Cilium** | [cilium](https://github.com/christian-dussol-cloud-native/cilium) | [Carousel](https://github.com/christian-dussol-cloud-native/cilium/blob/main/carousel/CNCF%20Project%20Focus%20%233%20-%20Cilium.pdf) | [Medium Article](https://medium.com/@christian.dussol/cilium-eliminating-the-hidden-network-overhead-in-kubernetes-cfa6ac10d084) | Jan 2026 | eBPF-based networking, security, and observability solution for Kubernetes |
| **Arc #1 Synthesis** | **Arc Closure** | — | [Carousel](carousels/CNCF%20Project%20Focus%20-%20ARC%231%20infrastructure%20foundations.pdf) | [Medium Article](https://medium.com/aws-in-plain-english/disciplined-composition-building-cloud-native-infrastructure-that-scales-b5de85ab5893) | Feb 2026 | Disciplined Composition — synthesizing Knative, Crossplane & Cilium |

### Arc #2 — Observability

> How do you make a distributed cloud-native system truly observable? This second arc explores CNCF projects that bring metrics, traces and logs into a coherent observability stack: from data collection to visualization and alerting.

| Episode | Project | GitHub Repository | Carousel | Medium Article | Published | Focus |
|---------|---------|-------------------|----------|----------------|-----------|-------|
| **#4** | **Prometheus** | [prometheus](https://github.com/christian-dussol-cloud-native/prometheus) | [Carousel](https://github.com/christian-dussol-cloud-native/prometheus/blob/main/carousel/CNCF%20Project%20Focus%20%234%20-%20Prometheus.pdf) | [Medium Article](https://medium.com/@christian.dussol/prometheus-not-just-monitoring-the-foundation-of-every-cost-decision-youll-make-50ae3c2c0beb) | Feb 2026 | Metrics collection, alerting and monitoring for cloud-native environments |
| **#5** | **OpenTelemetry** | [opentelemetry](https://github.com/christian-dussol-cloud-native/opentelemetry) | [Carousel](https://github.com/christian-dussol-cloud-native/opentelemetry/blob/main/carousel/CNCF%20Project%20Focus%20%235%20-%20OpenTelemetry.pdf) | [Medium Article](https://medium.com/@christian.dussol/opentelemetry-vendor-neutral-unified-observability-for-cloud-native-d8fccf4475e9) | Mar 2026 | Vendor-neutral observability framework for traces, metrics and logs |
| **#6** | **Istio** | [istio](https://github.com/christian-dussol-cloud-native/istio) | [Carousel](https://github.com/christian-dussol-cloud-native/istio/blob/main/carousel/CNCF%20Project%20Focus%20%236%20-%20Istio.pdf) | [Medium Article](https://aws.plainenglish.io/understanding-istio-a-hands-on-introduction-to-the-service-mesh-04b162b83480) | Oct 2026 | Service mesh: mTLS, identity-based authorization, traffic management and L7 metrics |

### Arc #3 — Cloud Native AI: Infrastructure

> How do you make an AI workload fit on hardware? This third arc explores CNCF projects that extend Kubernetes for Cloud Native AI, each one adding a primitive that Kubernetes absorbs: sharing the accelerator, feeding it with data, and deciding which jobs get in, and when.

| Episode | Project | GitHub Repository | Carousel | Medium Article | Published | Focus |
|---------|---------|-------------------|----------|----------------|-----------|-------|
| **#7** | **HAMi** | [hami](https://github.com/christian-dussol-cloud-native/hami) | [Carousel](https://github.com/christian-dussol-cloud-native/hami/blob/main/carousel/cncf-project-focus-07-hami.pdf) | [Medium Article](https://medium.com/@christian.dussol/understanding-hami-how-kubernetes-pods-share-a-gpu-825a879b6e30) | Dec 2026 | Accelerator sharing: GPU virtualization and sharing on Kubernetes |
| **#8** | **Fluid** | [fluid](https://github.com/christian-dussol-cloud-native/fluid) | [Carousel](https://github.com/christian-dussol-cloud-native/fluid/blob/main/carousel/cncf-project-focus-08-fluid.pdf) | [Medium Article](https://medium.com/@christian.dussol/understanding-fluid-how-kubernetes-pods-get-their-data-next-to-the-gpu-f91fb67222e9) | Dec 2026 | Feeding compute with data: dataset orchestration and caching on Kubernetes |
| **#9** | **Kueue and Volcano** | [kueue-volcano](https://github.com/christian-dussol-cloud-native/kueue-volcano) | [Carousel](https://github.com/christian-dussol-cloud-native/kueue-volcano/blob/main/carousel/cncf-project-focus-09-kueue-volcano.pdf) | [Medium Article](https://medium.com/@christian.dussol/understanding-kueue-and-volcano-how-a-distributed-job-gets-all-its-gpus-at-once-6d3b104a6de6) | Dec 2026 | Deciding who gets in: gang scheduling and batch admission on Kubernetes |

---

## 📋 Episode Details

### Episode #1: Knative - Serverless on Kubernetes

**Description:**  
Exploring Knative for serverless workloads with focus on cost optimization and auto-scaling patterns in Financial Services.

**Key Topics:**
- Serverless on Kubernetes
- Cost optimization strategies
- Auto-scaling configurations
- Cold start optimization

---

### Episode #2: Crossplane - Multi-Cloud Infrastructure Management

**Description:**  
From Terraform to Crossplane - exploring unified infrastructure management across multiple cloud providers with Kubernetes-native workflows.

**Key Topics:**
- Multi-cloud infrastructure management
- Comparison: Terraform vs Crossplane
- Provider, Managed Resource, Composition, XRD patterns
- FinTech governance with Kyverno integration

---

### Episode #3: Cilium - eBPF-Powered Kubernetes Networking

**Description:**
Exploring Cilium CNI for high-performance networking with focus on security policies, observability and cost optimization in Financial Services.

**Key Topics:**
- eBPF fundamentals and kernel-level networking
- NetworkPolicies: L3/L4/L7 security enforcement
- Hubble observability without agents
- Service mesh alternative (no sidecars)
- Kyverno integration for Policy-as-Code governance
- PCI-DSS compliant architecture patterns

---

### Arc #1 Synthesis: Disciplined Composition — Building Cloud-Native Infrastructure That Scales

**Description:**
This synthesis article closes the first arc of the series by drawing the connecting thread between Knative, Crossplane, and Cilium. Together, these three projects embody the principle of *disciplined composition*: building cloud-native infrastructure from focused, interoperable primitives rather than monolithic platforms.

**Key Themes:**
- How Knative, Crossplane and Cilium complement each other as infrastructure primitives
- The "disciplined composition" pattern: assembling capabilities without coupling concerns
- Lessons learned from applying these tools in FinTech/Financial Services contexts
- A framework for evaluating future CNCF projects through the same lens

**Medium Article:** [Disciplined Composition — Building Cloud-Native Infrastructure That Scales](https://medium.com/aws-in-plain-english/disciplined-composition-building-cloud-native-infrastructure-that-scales-b5de85ab5893)

---

### Episode #4: Prometheus - Cloud-Native Monitoring & Alerting

**Description:**
Exploring Prometheus for metrics collection and alerting in Kubernetes environments, with focus on observability patterns and operational excellence in Financial Services.

**Key Topics:**
- Pull-based metrics collection model
- PromQL query language fundamentals
- Alerting rules and Alertmanager integration
- Kubernetes-native service discovery
- FinTech observability patterns: SLIs, SLOs, and error budgets

---

### Episode #5: OpenTelemetry - Vendor-Neutral Observability

**Description:**
Exploring OpenTelemetry for distributed tracing, metrics and logs in Kubernetes environments. Covers the full collector pipeline, zero-code auto-instrumentation, sampling strategies for cost optimization, and Kyverno-based governance to enforce observability standards from day one.

**Key Topics:**
- OpenTelemetry Collector deployment and pipeline configuration (receivers, processors, exporters)
- Zero-code auto-instrumentation for Python and Java
- Distributed tracing across multi-service architectures
- Sampling strategies (head & tail) for cost optimization
- Kyverno integration for Policy-as-Code observability governance
- Integration with Jaeger (tracing), Prometheus (metrics) and Grafana (dashboards)

---

### Episode #6: Istio - Service Mesh in Ambient Mode

**Description:**
Exploring Istio in ambient mode on a local kind cluster, one carousel slide per lab step, in a market finance setting (a `trading` namespace and a `legacy-pricing` service you don't own). Covers mesh-wide mTLS, identity-based authorization, the waypoint proxy and the policy it breaks on purpose, traffic management with the Gateway API, and L7 metrics for services you cannot instrument.

**Key Topics:**
- Ambient mode: no sidecars, one ztunnel per node, a waypoint only where L7 is needed
- Mesh-wide mTLS with a STRICT `PeerAuthentication`
- Identity-based L4 authorization enforced by the destination ztunnel
- How a waypoint moves the enforcement point, and how to move the policy with it
- Weighted traffic split and request timeout with a Gateway API `HTTPRoute`
- L7 metrics in Prometheus for code you don't own, from metrics to SLIs

---

### Episode #7: HAMi - Accelerator Sharing

**Description:**
Opening the Cloud Native AI: Infrastructure arc with HAMi (Heterogeneous AI Computing Virtualization Middleware), the CNCF project that brings GPU virtualization and sharing to Kubernetes: what to do when a whole GPU is too big for a workload.

---

### Episode #8: Fluid - Feeding Compute with Data

**Description:**
Exploring Fluid, the CNCF project that orchestrates datasets and their caches on Kubernetes: once the accelerator is shared, how the workload running on it is fed with data.

---

### Episode #9: Kueue and Volcano - Deciding Who Gets In

**Description:**
Closing the Cloud Native AI: Infrastructure arc with gang scheduling: admit a job's pods all at once, or none of them, so that no half-started job holds GPUs it cannot use. Kueue, a Kubernetes subproject owned by SIG Scheduling, decides when a job may start. Volcano, a CNCF Incubating project, schedules a job's pods as one group. Since Kubernetes v1.37, kube-scheduler can also do it natively, in beta and off by default.

---

## Learning Philosophy

**Building beats consuming**
Each episode includes complete, deployable code rather than theoretical explanations. All examples are tested and production-ready.

**Context over hype**  
Honest comparisons with existing tools (Terraform, Istio, etc.) and clear guidance on when to use each technology based on real-world context.

**FinTech focus**  
Examples and patterns tailored for Financial Services requirements: compliance, governance, cost control, and regulatory considerations.

**Learning in Public**  
Documenting the learning journey authentically, including challenges, mistakes, and discoveries.

---

## 📬 Connect

**LinkedIn:** [Christian Dussol](https://www.linkedin.com/in/christiandussol/)
