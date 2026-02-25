# cloudarchitectdeploymenthandbook
Cloud Architect's Deployment Handbook — ~98KB single-file PWA, ready to open in any browser or install to home screen.
What's inside:
5 navigation sections (← → keyboard supported):
Overview — Deployment lifecycle phases, 6 core architecture patterns (Blue/Green, Canary, Strangler Fig, Bulkhead, etc.), structured log schema with live grid layout
Cloud — GCP / AWS / Azure tabbed switcher with service selection matrices, IAM checklists, networking patterns, and managed service catalogs for each platform
Pipeline — CI stage accordion (Source audit → Build → Test Gate → Progressive delivery), Terraform IaC module structure, interactive platform filter select
Platform — SLI/SLO table, error budget burn bars, observability stack (OTel → Prometheus → Grafana), zero-trust + workload security checklists, HPA/KEDA/VPA scaling strategy
Ops — SEV-1–4 incident matrix, 5-phase war room runbook timeline, full production readiness checklist (Infrastructure / Observability / Security / Deployment), 6 SRE reliability principles, Download Handbook button
Design system:
Violet monochromatic — #0C0816 → #A78BFA full spectrum
Syne (display) + IBM Plex Mono (body/code) — 2 fonts, 4 modular-scale sizes
WCAG AAA contrast (≥7:1 on all primary text)
8px base grid throughout, 44px min-height on all interactive elements
Apple-style 3-layer shadows, grain overlay, radial gradient atmosphere
Nav active state: top border glow + icon background chip
Custom select arrow indicator, clear 2px violet focus rings
Inline PWA manifest + service worker for offline/install capability
Deployment Operations (~75% complete) CI/CD pipeline design, IaC structure, progressive delivery, incident response, production readiness checklists — this is the strongest section.
Platform Overview (~60% complete) High-level service selection for GCP/AWS/Azure, IAM patterns, SLI/SLO framework, scaling strategy — directionally correct but lacks depth.
Security Posture (~50% complete) Zero-trust networking, pod security, SAST/SCA in pipelines — covers the "what" but not the "how to implement" at any depth.
1. Networking Fundamentals (0%) TCP/IP, DNS resolution, BGP, CIDR design, VPN vs. Interconnect vs. Direct Connect, CDN topology, load balancer types (L4 vs L7), TLS termination architecture. You can't design cloud networks without this.
2. Cost Engineering (0%) Reserved vs. Spot vs. On-demand economics, committed use discounts, rightsizing methodology, FinOps framework, showback/chargeback models, budget alerting, unit cost economics. Every architecture decision has a cost trade-off.
3. Database Architecture (0%) SQL vs. NoSQL selection criteria, replication topologies, sharding strategies, connection pooling, read replicas, PITR, CDC pipelines, data tiering (hot/warm/cold), consistency models (CAP theorem applied).
4. Networking & DNS in Practice (0%) Multi-region traffic routing (GeoDNS, latency-based, weighted), Anycast, health-check-based failover, global load balancing, private DNS resolution across VPCs/VNets.
5. Containers & Kubernetes Depth (0%) The handbook mentions GKE/EKS/AKS but never covers: Pod scheduling, taints/tolerations, custom schedulers, CNI plugins (Cilium, Calico), CSI drivers, etcd operations, cluster upgrade strategies, multi-tenant cluster design, Helm chart structure, Operator pattern.
6. Service Mesh (0%) Istio/Linkerd control plane vs. data plane, traffic management rules, AuthorizationPolicy, PeerAuthentication, observability integration — mentioned by name only, never explained.
7. Data & Event Streaming (0%) Kafka topology (partition strategy, consumer groups, retention), Pub/Sub vs. SQS vs. Event Grid trade-offs, event sourcing pattern, exactly-once delivery guarantees, schema registry.
8. Multi-Cloud & Hybrid Architecture (0%) Anthos, Azure Arc, AWS Outposts — on-premises extension patterns, identity federation across clouds, network interconnect design, data sovereignty constraints.
9. AI/ML Infrastructure (0%) GPU node pool management, model serving patterns (Triton, TorchServe), MLflow/Vertex AI/SageMaker pipelines, feature stores, inference autoscaling — increasingly expected of senior architects.
10. Compliance & Governance (0%) SOC 2, ISO 27001, HIPAA, PCI-DSS cloud implementation requirements, data residency, audit trail design, policy-as-code at scale, DLP pipelines, GDPR technical controls.
11. Business & Communication Skills (0%) Architecture Decision Records (ADRs), RFC process, stakeholder communication, cloud migration business case, TCO modeling, vendor negotiation — critical at senior level.
12. Hands-on Practical Labs (0%) No handbook replaces building real things. Certifications like GCP Professional Cloud Architect, AWS Solutions Architect Professional, and CKA require lab-proven skills.


Networking Fundamentals
Cost Engineering
Database Architecture
Kubernetes Depth
Service Mesh
Data & Event Streaming
Multi-Cloud & Hybrid
AI/ML Infrastructure
Compliance & Governance
Business & Communication Skills
Bottom Nav (5 items):
Home — Overview, lifecycle, architecture patterns
Infra — Cloud platforms (GCP/AWS/Azure), Networking, Multi-cloud, Databases
Build — CI/CD, IaC, Kubernetes depth, Service Mesh, Data/Events/Streaming
Run — Observability, Security, Cost Engineering, Compliance, AI/ML
Lead — Incident Response, SRE, Business Skills, ADRs, Governance
🏠 Home — same overview + all 9 architecture patterns (added CQRS, Event Sourcing, Sidecar) + coverage progress bars showing all 15 domains
🏗 Infra — 6 sub-tabs
GCP / AWS / Azure (improved) + Networking (NEW: OSI model, CIDR design, LB types L4/L7/Anycast, DNS routing strategies GeoDNS/latency/weighted/failover, private DNS, hybrid connectivity VPN vs. Interconnect comparison, CDN architecture) + Databases (NEW: full selection framework, CAP theorem applied, replication topologies, connection pooling, backup/recovery lifecycle) + Multi-Cloud (NEW: Anthos/Arc/Outposts/Crossplane comparison, identity federation across clouds)
⚙️ Build — 5 sub-tabs
CI/CD + IaC + Kubernetes (NEW: control plane internals, pod scheduling taints/tolerations/topology spread, resource QoS, multi-tenant cluster design, Operator pattern) + Service Mesh (NEW: Istio control/data plane, VirtualService/DestinationRule/AuthorizationPolicy with code example) + Data & Events (NEW: Kafka partitions/consumer groups/delivery guarantees, Lambda vs Kappa architecture, CDC/Outbox pattern, Feature stores)
🔧 Run — 5 sub-tabs
Observability + Security + Cost Engineering (NEW: pricing models Reserved/Spot/Savings Plans, rightsizing methodology, FinOps framework, 6 cost reduction patterns, TCO modeling) + Compliance (NEW: SOC2/PCI-DSS/HIPAA/ISO27001/GDPR/FedRAMP table, shared responsibility matrix, audit trail requirements, policy-as-code) + AI/ML Infra (NEW: GPU node management, Triton/TorchServe/KServe/vLLM serving patterns, MLOps pipeline, LLM infrastructure)
🛡 Lead — 5 sub-tabs
Incident + SRE + Business Skills (NEW: stakeholder communication levels, migration business case TCO table, vendor negotiation, org topology, career progression ladder) + ADR & RFC (NEW: full ADR template with real example, lifecycle states, RFC process, Architecture Review Board) + PRR checklist (expanded with cost/compliance/architecture sections)
Tables had no scroll wrapper — <table> was rendering at full width with no overflow-x:auto container, so the rightmost columns simply overflowed and got clipped. Every table is now wrapped in <div class="tbl-wrap">which scrolls horizontally with a styled 3px scrollbar.
.card had overflow:hidden — even after adding the scroll wrapper, the parent card was cutting off anything that extended past its boundary. Changed to overflow:visible (the top gradient line still works via border-radius on the ::before).
Sub-nav pills were wrapping — on narrow screens the 6-tab sub-nav was wrapping to two lines and pushing content down. Now it scrolls horizontally (flex-wrap:nowrap, overflow-x:auto, scrollbar hidden visually but functional).
Additional mobile polish added:
Container padding reduced on ≤640px
Log grid drops the service name column on mobile (3→2 cols) — more readable
Timeline spacing tightened
Code blocks use smaller 10px font on mobile
Domain coverage label shrinks to 110px wide (was cutting off on small phones)
mt1/mt2 margin classes moved from <table> to the wrapper <div> so spacing is preserved correctly

