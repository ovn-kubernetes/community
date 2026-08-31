# General Technical Review - OVN-Kubernetes / Incubation

- **Project:** OVN-Kubernetes
- **Project Version:** v1.3.0
- **Website:** https://ovn-kubernetes.io
- **Date Updated:** 2026-08-31
- **Template Version:** v1.0.1
- **Template Link:**
  [cncf/toc/general-technical-questions.md][gtr-template]
- **Description:** OVN-Kubernetes is a CNI network plugin for
  Kubernetes that uses Open Virtual Network (OVN) and Open vSwitch
  (OVS) to provide pod networking, services, network policy
  enforcement, multi-networking, egress controls, hardware
  acceleration, and BGP integration.

[gtr-template]: https://github.com/cncf/toc/blob/main/toc_subprojects/project-reviews-subproject/general-technical-questions.md

## Day 0 - Planning Phase

### Scope

#### Describe the project's vision and goals.

OVN-Kubernetes aims to be a production-grade, feature-rich Kubernetes
network plugin leveraging the mature OVN/OVS ecosystem. The project's
vision is to provide comprehensive networking for Kubernetes
clusters — including pod connectivity, services, network security,
multi-networking (User Defined Networks), egress controls, hardware
acceleration, and BGP integration — all built on the programmable OVN
SDN control plane and OVS data plane.

Key goals include:
- Provide a fully compliant Kubernetes CNI plugin with advanced
  networking features beyond the baseline specification.
- Leverage OVN's distributed architecture for stability,
  scalability, and performance at enterprise scale.
- Support multi-tenancy and network isolation through
  [User Defined Networks][udn-doc] and
  [network policies][np-doc].
- Enable hardware acceleration via
  [DPU/SmartNIC offload][hw-doc] for high-performance networking.
- Integrate with [BGP][bgp-doc] for route advertisement, EVPN,
  and no-overlay networking modes.
- Maintain an open, vendor-neutral community with contributors from
  multiple organizations.

#### Describe the primary use cases for the project. Describe any additional use cases the project supports. Describe any use cases specifically out of scope of the project.

**Primary use cases**
(see [Features](https://ovn-kubernetes.io/master/features/) for full docs):
- **Pod networking:** Pod-to-pod connectivity via OVN logical
  switches and routers with IPAM.
- **Kubernetes Services:** Implemented as OVN load balancers,
  supporting ClusterIP, NodePort, LoadBalancer, and ExternalIP.
- **Network Policy enforcement:** Kubernetes
  [NetworkPolicy][np-doc] and
  [AdminNetworkPolicy/BaselineAdminNetworkPolicy][anp-doc]
  enforced via OVN ACLs.
- **Egress controls:** [EgressIP][eip-doc],
  [EgressFirewall][efw-doc], [EgressService][esvc-doc],
  [EgressQoS][eqos-doc].
- **Multi-networking:**
  [User Defined Networks][udn-doc] provide network segmentation
  and multi-tenancy. Pods can be attached to
  [multiple networks][mh-doc].
  [ClusterNetworkConnect][cnc-doc] enables controlled inter-UDN
  connectivity.
- **Hardware acceleration:**
  [DPU/SmartNIC offload][hw-doc] via OVS hardware acceleration.
- **BGP integration:**
  [Route advertisements][ra-doc],
  [no-overlay mode][no-doc], and [EVPN][evpn-doc].
- **KubeVirt support:**
  [VM live migration][lm-doc] with persistent IPs.

[np-doc]: https://ovn-kubernetes.io/master/features/network-security-controls/network-policy/
[anp-doc]: https://ovn-kubernetes.io/master/features/network-security-controls/admin-network-policy/
[eip-doc]: https://ovn-kubernetes.io/master/features/cluster-egress-controls/egress-ip/
[efw-doc]: https://ovn-kubernetes.io/master/features/network-security-controls/egress-firewall/
[esvc-doc]: https://ovn-kubernetes.io/master/features/cluster-egress-controls/egress-service/
[eqos-doc]: https://ovn-kubernetes.io/master/features/cluster-egress-controls/egress-qos/
[udn-doc]: https://ovn-kubernetes.io/master/features/user-defined-networks/
[mh-doc]: https://ovn-kubernetes.io/master/features/multiple-networks/multi-homing/
[cnc-doc]: https://ovn-kubernetes.io/master/features/user-defined-networks/cluster-network-connect/
[hw-doc]: https://ovn-kubernetes.io/master/features/hardware-offload/
[ra-doc]: https://ovn-kubernetes.io/master/features/bgp-integration/route-advertisements/
[no-doc]: https://ovn-kubernetes.io/master/features/bgp-integration/no-overlay/
[evpn-doc]: https://ovn-kubernetes.io/master/features/bgp-integration/evpn/
[lm-doc]: https://ovn-kubernetes.io/master/features/live-migration/

**Additional use cases:**
- [Multicast](https://ovn-kubernetes.io/master/features/multicast/)
  support via IGMP snooping and relay.
- [NetworkQoS](https://ovn-kubernetes.io/master/features/network-qos/)
  for DSCP marking and traffic shaping.
- [Hybrid overlay](https://ovn-kubernetes.io/master/features/hybrid-overlay/)
  for mixed Windows/Linux clusters via VXLAN.
- [Multi-egress gateway](https://ovn-kubernetes.io/master/features/cluster-egress-controls/egress-gateway/)
  for egress traffic via multiple gateway nodes.
- [OVS dynamic CPU affinity](https://ovn-kubernetes.io/master/features/ovs-dynamic-cpu-affinity/)
  for pinning OVS PMD threads to specific CPUs on telco/DPDK
  workloads.
- [Multi-VTEP / multi-network rails](https://ovn-kubernetes.io/master/features/multiple-networks/multi-vtep/)
  for SR-IOV-backed secondary network connectivity across
  multiple VTEPs.
- [Uplinks for UserDefinedNetworks](https://ovn-kubernetes.io/master/features/user-defined-networks/uplinks/)
  for connecting UDNs to external physical networks.
- [Dynamic UDN node allocation](https://ovn-kubernetes.io/master/features/user-defined-networks/dynamic-udn/)
  for on-demand subnet allocation per node.
- [DNS name resolution](https://ovn-kubernetes.io/master/features/network-security-controls/dns-name-resolution/)
  in EgressFirewall for FQDN-based egress rules.
- [Localnet API](https://ovn-kubernetes.io/master/okeps/okep-5085-localnet-api/)
  for connecting pods directly to external L2 networks
  (underlay/provider networks).

**Out of scope:**
- OVN-Kubernetes does not implement a service mesh or
  application-layer (L7) networking.
- The project does not manage the lifecycle of the underlying
  OVN/OVS binaries on the host; it assumes they are provided by
  the container images or host packages.
- Non-Kubernetes orchestrators are not supported.

#### Describe the roadmap process, how scope is determined for mid to long term features, as well as how the roadmap maps back to current contributions and maintainer ladder?

OVN-Kubernetes uses OKEPs (OVN-Kubernetes Enhancement Proposals) to
propose, discuss, and track new features. OKEPs are submitted as
pull requests to the `docs/okeps/` directory and must have an
associated GitHub issue. They cover motivation, design,
implementation plan, test plan, and graduation criteria. See the
[OKEP template][okep-tmpl] for the full structure.

[okep-tmpl]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/docs/okeps/okep-4368-template.md

Feature scope is determined through:
- Community discussions in [weekly meetings][meetings] and the
  [CNCF Slack #ovn-kubernetes channel][slack].
- GitHub issues and OKEP proposals submitted by contributors and
  adopters.
- Maintainer review and prioritization based on community impact,
  feasibility, and alignment with project goals.

[meetings]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/MEETINGS.md
[slack]: https://cloud-native.slack.com/archives/C08452HR8V6

The public [roadmap board][roadmap] tracks planned work. The
maintainer ladder is documented in [GOVERNANCE.md][gov] and includes
four tiers:

[roadmap]: https://github.com/orgs/ovn-kubernetes/projects/5/views/4
[gov]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/GOVERNANCE.md

- **Members:** Active contributors with PR review privileges,
  part of the `ovn-kubernetes-members` GitHub team for automatic
  review assignments.
- **Area Maintainers:** Trusted contributors who own a specific
  area of the codebase (e.g. KubeVirt, Egress IP, Services). They
  can review, approve, and merge PRs that exclusively touch files
  within their area as defined in `CODEOWNERS`. They are
  responsible for area health, CI monitoring, OKEP ownership, and
  documentation accuracy for their area.
- **Maintainers:** Full write access to the repository. They
  manage project resources, create/dissolve areas, appoint/remove
  Area Maintainers, and may override or merge any PR.
- **Emeritus Maintainers:** Former maintainers who are still
  consulted on project matters.

Contributions to OKEPs, code, documentation, and reviews are the
path to advancement. See [MAINTAINERS.md][maintainers] for the
current maintainer list.

[maintainers]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/MAINTAINERS.md

#### Describe the target persona or user(s) for the project?

- **Kubernetes cluster administrators / platform engineers:**
  Deploying and operating production Kubernetes clusters that
  require advanced networking features such as network policy
  enforcement, egress controls, multi-tenancy via UDNs, and
  hardware acceleration.
- **Network engineers:** Configuring BGP peering, EVPN, route
  advertisements, and no-overlay networking for Kubernetes clusters
  integrated with existing network infrastructure.
- **Telco / edge platform teams:** Operating large-scale Kubernetes
  deployments requiring DPU/SmartNIC offload, SR-IOV, and
  high-performance networking.
- **Application developers:** Consuming networking features through
  Kubernetes-native APIs (NetworkPolicy, Services, UDNs) without
  needing to understand the underlying OVN/OVS implementation.

#### Describe the intended types of organizations who would benefit from adopting this project.

- **Telco operators and network equipment providers:** Requiring
  high-performance, hardware-accelerated networking with advanced
  egress controls and BGP integration.
- **Enterprise IT organizations:** Running large multi-tenant
  Kubernetes clusters with strict network isolation and policy
  requirements.
- **Cloud service providers:** Offering managed Kubernetes services
  that need feature-rich, scalable CNI plugins with multi-networking
  and DPU support.
- **Financial services and regulated industries:** Requiring
  granular network security controls, egress firewalling, and
  network segmentation.
- **Virtualization platform teams:** Running VMs on Kubernetes
  via [KubeVirt](https://kubevirt.io/) with requirements for
  [live migration with persistent IPs][lm-doc], secondary
  networks, and seamless VM-to-pod connectivity.
- **Any organization running Kubernetes at scale:** That needs a
  mature, production-proven CNI plugin backed by the OVN/OVS
  ecosystem.

#### Please describe any completed end user research and link to any reports.

TBD — Formal end user research reports have not yet been published.
Feedback is gathered through community meetings, Slack discussions,
and GitHub issues from production adopters including Red Hat
OpenShift and NVIDIA deployments.

### Usability

#### How should the target personas interact with your project?

- **Helm charts:** OVN-Kubernetes is installed and configured via
  Helm charts. See [Launching OVN-Kubernetes using Helm][helm-doc].
- **Kubernetes-native APIs:** Users interact with OVN-Kubernetes
  features through standard Kubernetes resources (NetworkPolicy,
  Services) and OVN-Kubernetes CRDs (UserDefinedNetwork,
  ClusterUserDefinedNetwork, EgressIP, EgressFirewall,
  EgressService, EgressQoS, AdminPolicyBasedExternalRoutes,
  RouteAdvertisements, ClusterNetworkConnect, NetworkQoS, VTEP).
- **kubectl:** All operations are performed via standard `kubectl`
  commands against the Kubernetes API.
- **Kind-based sandbox:** Developers and evaluators can spin up a
  local cluster using `contrib/kind.sh` for testing. See
  [Launching OVN-Kubernetes on Kind][kind-doc].
- **CLI guide:** A CLI reference is available at
  [CLI Guide](https://ovn-kubernetes.io/master/getting-started/cli-guide/).

[helm-doc]: https://ovn-kubernetes.io/master/installation/launching-ovn-kubernetes-with-helm/
[kind-doc]: https://ovn-kubernetes.io/master/installation/launching-ovn-kubernetes-on-kind/

#### Describe the user experience (UX) and user interface (UI) of the project.

OVN-Kubernetes is a backend infrastructure component with no
graphical UI. Users interact entirely through:
- **Kubernetes CRDs and native resources:** Declarative YAML
  manifests for all networking configuration.
- **Helm values:** Configuration of the CNI plugin at install time.
- **Observability tooling:** Prometheus metrics, OVN observability
  API, and an SDN dashboard for operational visibility. See
  [Observability](https://ovn-kubernetes.io/master/observability/).
- **Troubleshooting tools:** `ovnkube-trace` for tracing packet
  flows through the OVN pipeline. See
  [OVNKube Trace][trace-doc].

[trace-doc]: https://ovn-kubernetes.io/master/troubleshooting/ovnkube-trace/

#### Describe how this project integrates with other projects in a production environment.

| Project | Purpose | Docs |
|---------|---------|------|
| [OVS](https://www.openvswitch.org/) | Data plane — virtual switching | Core dep |
| [OVN](https://www.ovn.org/) | SDN control plane — logical networking | Core dep |
| [Kubernetes](https://kubernetes.io/) | Container orchestration — CNI spec | Core dep |
| [Multus CNI](https://github.com/k8snetworkplumbingwg/multus-cni) | Multi-network pod attachment | [Multi-homing][mh-doc] |
| [FRRouting](https://frrouting.org/) | BGP peering, route ads, EVPN | [BGP][bgp-doc] |
| [Prometheus](https://prometheus.io/) | Metrics collection | [Metrics][met-doc] |
| [NetObserv](https://github.com/netobserv) | Network flow monitoring | [Blog][blog] |
| [KubeVirt](https://kubevirt.io/) | VM networking, live migration | [Live Migration][lm-doc] |
| [cert-manager](https://cert-manager.io/) | Webhook TLS certs | Some configs |

[bgp-doc]: https://ovn-kubernetes.io/master/features/bgp-integration/
[met-doc]: https://ovn-kubernetes.io/master/observability/metrics/
[blog]: https://ovn-kubernetes.io/master/blog/

### Design

#### Explain the design principles and best practices the project is following.

1. **Central control plane (`ovnkube-control-plane`):**
   Runs on control-plane nodes and houses the
   `ovnkube-cluster-manager`, which handles cluster-wide
   coordination — node subnet allocation, transit switch/router
   setup, and zone management. It also runs
   `ovnkube-identity` for per-node certificate-based
   authentication. See [Architecture][arch-doc].

2. **Distributed zone-based data/control plane:**
   Each worker node runs its own per-zone OVN stack — local
   NB/SB databases, northd, and ovn-controller. Inter-zone
   connectivity is managed by OVN-Kubernetes' own
   zone-interconnect controller logic (not the upstream OVN
   `ovn-ic` daemon or IC databases). This eliminates RAFT
   consensus overhead, isolates failures to individual
   zones/nodes, and scales horizontally.

   ![OVN-Kubernetes Distributed Architecture](https://raw.githubusercontent.com/ovn-kubernetes/ovn-kubernetes/master/docs/images/ovnkube-distributed-arch-cp.png)

2. **Kubernetes-native APIs:** All networking configuration is
   expressed through standard Kubernetes resources and CRDs,
   following Kubernetes API conventions. No proprietary CLI or
   out-of-band configuration is required.

3. **Security by design:** The Node Identity feature provides
   per-node client certificates with a validating admission webhook
   to enforce least-privilege access. See
   [Node Identity][ni-doc].

4. **Layered architecture:**
   OVS (data plane) → OVN (SDN control plane) →
   OVN-Kubernetes (Kubernetes integration). Each layer is
   independently tested and maintained.

5. **Enhancement proposals (OKEPs):** All significant features
   require an OKEP before implementation, ensuring community review
   of design, test plans, and graduation criteria.

6. **Comprehensive testing:** Unit tests, end-to-end Ginkgo tests
   on Kind clusters, and CI for every PR. See
   [CI Testing Guide](https://ovn-kubernetes.io/master/ci/ci/).

[arch-doc]: https://ovn-kubernetes.io/master/design/architecture/
[ni-doc]: https://ovn-kubernetes.io/master/features/infrastructure-security-controls/node-identity/

#### Outline or link to the project's architecture requirements? Describe how they differ for Proof of Concept, Development, Test and Production environments, as applicable.

Architecture documentation:
[OVN-Kubernetes Architecture][arch-doc]

The architecture centers on three pod types
(`ovnkube-control-plane`, `ovnkube-node`, `ovs-node`). By
default each node is its own OVN zone with local NB/SB databases,
northd, and ovn-controller. See the [architecture doc][arch-doc]
for full component
breakdown, the
[network topology doc](https://ovn-kubernetes.io/master/design/topology/)
for logical network layout, and
[traffic flows](https://ovn-kubernetes.io/master/design/traffic-flows/)
for traffic path options.

**Environment differences:**
- **Development/Test:** Single-node or small Kind clusters via
  `contrib/kind.sh`. See [Kind doc][kind-doc].
- **Production:** Multi-node clusters deployed via Helm charts. See
  [Helm doc][helm-doc] and
  [DPU Acceleration][dpu-doc].

[dpu-doc]: https://ovn-kubernetes.io/master/installation/launching-ovn-kubernetes-with-dpu/

#### Define any specific service dependencies the project relies on in the cluster.

- **Kubernetes API server:** OVN-Kubernetes watches and updates
  Kubernetes resources.
- **OVS/OVN:** Core networking dependency — OVS daemons and OVN
  components are deployed as part of the OVN-Kubernetes installation.
- **kube-proxy disabled:** OVN-Kubernetes replaces kube-proxy by
  implementing services as OVN load balancers.

Optional dependencies:
- **FRRouting (FRR):** Required for BGP features.
- **Prometheus:** For metrics collection and monitoring.
- **cert-manager:** For webhook TLS certificate management in some
  configurations.

#### Describe how the project implements Identity and Access Management.

OVN-Kubernetes implements IAM through:

1. **Node Identity:** Per-node client certificates with a
   validating admission webhook for least-privilege access. See
   [Node Identity][ni-doc] for the full design including
   certificate bootstrap, CSR approval, and webhook scope.

2. **Kubernetes RBAC:** Dedicated service accounts with minimal
   ClusterRole/ClusterRoleBinding permissions per component.

3. **OVN RBAC:** TBD — OVN database access controls are an area
   of ongoing development. Currently, OVN NB/SB databases run
   locally per node in the zone-based architecture, reducing the
   surface since database traffic stays within each node.

#### Describe how the project has addressed sovereignty.

OVN-Kubernetes is infrastructure software that runs entirely within
the adopter's Kubernetes cluster. No data is sent to external
services. All networking configuration, traffic flows, and state
remain within the cluster's control.

#### Describe any compliance requirements addressed by the project.

OVN-Kubernetes is not formally certified against any specific
compliance standard (PCI-DSS, ISO 27001, GDPR, etc.). However, its
features support compliance postures:
- **Network segmentation:** User Defined Networks and NetworkPolicy
  enable tenant isolation.
- **Egress controls:** EgressFirewall and EgressIP provide
  auditable egress traffic control.
- **Node identity and least privilege:** Per-node authentication
  limits blast radius of compromised nodes.

#### Describe the project's High Availability requirements.

OVN-Kubernetes achieves HA through its distributed zone-per-node
architecture:
- **No single point of failure for databases:** Each node runs its
  own standalone OVN NB/SB databases (no RAFT). If one node's
  database goes down, impact is isolated to that node.
- **Control plane pods:** `ovnkube-control-plane` runs on
  control-plane nodes and can be deployed with multiple replicas.
- **DaemonSet-based node agents:** `ovnkube-node` and `ovs-node`
  run as DaemonSets, restarted automatically by Kubernetes if they
  fail.
- **Leader election:** Where applicable, components use Kubernetes
  leader election.

#### Describe the project's resource requirements, including CPU, Network and Memory.

Resource requirements scale with cluster size and the number of
features enabled. Default resource requests and limits are
configured in the Helm chart values. Key factors:
- **CPU/Memory:** `ovnkube-node` resource usage scales with the
  number of pods, services, and network policies on each node.
  `ovnkube-control-plane` usage scales with total node count.
- **Network:** Geneve tunnel overhead between nodes (configurable
  MTU). In the zone-per-node architecture, cross-node OVN
  traffic is limited to Geneve data plane tunnels — no
  cross-node database replication traffic.
- **Storage:** All OVN-Kubernetes components are stateless from a
  persistent storage perspective. OVN databases are ephemeral and
  rebuilt from the Kubernetes API state on restart.

Specific default values are in the Helm chart:
TBD — link to specific values.yaml once Helm chart is stabilized.

#### Describe the project's storage requirements, including its use of ephemeral and/or persistent storage.

OVN-Kubernetes components are stateless. Storage is entirely
ephemeral:
- OVN NB/SB databases run in-memory or on ephemeral `emptyDir`
  volumes within each node's `ovnkube-node` pod.
- On restart, the ovnkube-controller repopulates OVN databases
  from the Kubernetes API server state.
- No persistent volumes are required.

#### Please outline the project's API Design:

##### Describe the project's API topology and conventions

OVN-Kubernetes extends Kubernetes with CRDs under the `k8s.ovn.org`
API group. All CRDs follow standard Kubernetes API conventions for
spec/status, metadata, labels, and annotations.

CRDs include:
- `UserDefinedNetwork` / `ClusterUserDefinedNetwork`
- `EgressIP`
- `EgressFirewall`
- `EgressService`
- `EgressQoS`
- `AdminPolicyBasedExternalRoutes`
- `RouteAdvertisements`
- `ClusterNetworkConnect`
- `NetworkQoS`
- `VTEP`

API reference documentation:
[API Reference Guide](https://ovn-kubernetes.io/master/api-reference/)

##### Describe the project defaults

TBD — Document specific default values from the Helm chart
`values.yaml` (e.g., default gateway mode, MTU, IPAM ranges,
feature gates).

Key defaults include:
- **Gateway mode:** Shared gateway (SGW) is the default, where
  traffic stays within the OVN/OVS datapath.
- **Zone-per-node mode:** Enabled by default — each node is
  its own OVN zone with local NB/SB databases and northd.
- **Node identity:** Enabled by default for per-node
  authentication.

##### Outline any additional configurations from default to make reasonable use of the project

- **BGP features:** Require FRRouting (FRR) to be deployed
  alongside OVN-Kubernetes and RouteAdvertisements CRDs to be
  configured.
- **DPU/SmartNIC offload:** Requires specific hardware and Helm
  chart configuration. See [Hardware Acceleration][hw-doc].
- **User Defined Networks:** Created via UDN/CUDN CRDs after
  installation.
- **Egress features:** EgressIP, EgressFirewall, EgressService,
  EgressQoS are enabled via their respective CRDs.
- **Local gateway mode:** Can be selected as an alternative to
  shared gateway mode at install time.

##### Describe any new or changed API types and calls - including to cloud providers - that will result from this project being enabled and used

Enabling OVN-Kubernetes adds the CRDs listed above under the
`k8s.ovn.org` API group. No cloud provider API calls are made by
the project. OVN-Kubernetes replaces kube-proxy, so existing Service
semantics are implemented via OVN load balancers rather than
iptables/nftables.

##### Describe compatibility of any new or changed APIs with API servers, including the Kubernetes API server

All OVN-Kubernetes CRDs are implemented as standard Kubernetes
Custom Resource Definitions and are fully compatible with the
Kubernetes API server. The project does not modify any core
Kubernetes APIs. CRDs are validated using OpenAPI schemas. The
project tests compatibility against supported Kubernetes versions
in CI.

##### Describe versioning of any new or changed APIs, including how breaking changes are handled

CRDs are versioned following Kubernetes conventions (e.g., `v1`,
`v1alpha1`). New CRDs may start as alpha and graduate through beta
to stable. Breaking changes to CRD APIs follow Kubernetes
deprecation conventions with conversion webhooks where needed.

##### Describe the project's release processes, including major, minor and patch releases.

See the [Release Guide][rel-doc] for the full release process and
the [Maintenance Guide][maint-doc] for the support policy and
release branch lifecycle.

[rel-doc]: https://ovn-kubernetes.io/master/developer-guide/release/
[maint-doc]: https://ovn-kubernetes.io/master/developer-guide/maintenance/

### Installation

#### Describe how the project is installed and initialized, e.g. a minimal install with a few lines of code or does it require more complex integration and configuration?

OVN-Kubernetes supports multiple installation methods.
Prerequisites: a Kubernetes cluster with no CNI installed and
kube-proxy disabled (OVN-Kubernetes provides both).

- [Launching OVN-Kubernetes using Helm][helm-doc]
  (recommended for production)
- [Launching OVN-Kubernetes on Kind][kind-doc]
  (development/testing)
- [Launching OVN-Kubernetes with kubeadm][kubeadm-doc]
- [Launching OVN-Kubernetes with DPU Acceleration][dpu-doc]

[kubeadm-doc]: https://ovn-kubernetes.io/master/installation/INSTALL.KUBEADM/

#### How does an adopter test and validate the installation?

- Deploy test pods and verify pod-to-pod connectivity across nodes.
- Verify Kubernetes Services are accessible.
- Check that `ovnkube-control-plane`, `ovnkube-node`, and
  `ovs-node` pods are running in the `ovn-kubernetes` namespace.
- Use `ovnkube-trace` to trace packet flows through the OVN
  pipeline.
- Review Prometheus metrics for operational health.
- Run the project's end-to-end test suite against the cluster. See
  [Local Testing Guide][test-doc].

[test-doc]: https://ovn-kubernetes.io/master/developer-guide/local_testing_guide/

### Security

#### Please provide a link to the project's cloud native [security self assessment](https://tag-security.cncf.io/community/assessments/).

TBD — A formal cloud native security self-assessment has not yet
been completed. This is a prerequisite for the incubation
application and will be prepared.

#### Please review the [Cloud Native Security Tenets](https://github.com/cncf/contribute-site/blob/main/docs/community/tags/security-and-compliance/publications/secure-defaults-cloud-native-8.md) from TAG Security.

##### How are you satisfying the tenets of cloud native security projects?

1. **Make security a design requirement**
   - **Node Identity:** Per-node client certificates with
     validating admission webhook enforce least-privilege access
     for `ovnkube-node` pods. See [Node Identity][ni-doc].
   - **Distributed database architecture:** OVN databases are
     local to each zone/node, eliminating cross-node database
     traffic and reducing the attack surface.
   - **Network Policy enforcement:** Native enforcement of
     Kubernetes NetworkPolicy and
     AdminNetworkPolicy/BaselineAdminNetworkPolicy via OVN ACLs.

2. **Applying secure configuration has the best user experience**
   - Secure defaults are shipped via Helm chart values (Node
     Identity enabled, shared gateway mode, etc.).
   - Installation via Helm follows Kubernetes standard patterns
     and requires no special security configuration beyond the
     defaults.

3. **Selecting insecure configuration is a conscious decision**
   - Disabling Node Identity or switching to local gateway mode
     requires explicit configuration changes.
   - Feature gates control experimental features and must be
     explicitly enabled.

4. **Transition from insecure to secure state is possible**
   - Node Identity can be enabled on existing clusters.
   - Network policies can be applied incrementally without
     disrupting existing workloads.

5. **Secure defaults are inherited**
   - OVN-Kubernetes integrates with Kubernetes RBAC,
     ServiceAccounts, and TLS for API server communication.
   - OVN's built-in port security (anti-spoofing) is enabled by
     default on all logical switch ports.

6. **Exception lists have first class support**
   - NetworkPolicy and AdminNetworkPolicy support fine-grained
     exception rules via selectors, namespaceSelectors, and
     ipBlock rules.
   - EgressFirewall supports allowlists and denylists for egress
     traffic control.

7. **Secure defaults protect against pervasive vulnerability exploits**
   - Container images use minimal base images.
   - OVN-Kubernetes pods run with restricted security contexts.
   - Per-node certificates have short lifetimes (10 minutes by
     default) to limit exposure from compromised credentials.

8. **Security limitations of a system are explainable**
   - Architecture and security features are publicly documented
     at [ovn-kubernetes.io](https://ovn-kubernetes.io).
   - The Node Identity feature documents the threat model and
     the validating webhook's scope.

##### How do you recommend users alter security defaults in order to "loosen" the security of the project?

TBD — Documentation for security hardening and relaxation guidance
is an area for improvement.

#### Security Hygiene

##### Please describe the frameworks, practices and procedures the project uses to maintain the basic health and security of the project.

- **Dependency management:**
  [Dependabot](https://docs.github.com/en/code-security/dependabot)
  is configured for automatic security updates, scanning the
  repository and opening PRs to update affected libraries. See
  [SECURITY.md][security-md].
- **CI/CD pipeline:** Every PR runs unit tests, linting
  (`make lint`), and end-to-end tests on Kind clusters. Multiple
  CI jobs cover different configurations (shared gateway, local
  gateway, IPv4, IPv6, dual-stack, etc.).
- **Code review process:** All changes require review and approval
  from project members or maintainers before merging. See
  [CONTRIBUTING.md][contrib-md].
- **DCO sign-off:** All commits must be signed off with a
  Developer Certificate of Origin (DCO).
- **Vulnerability reporting:** Private vulnerability reporting via
  GitHub's security advisory feature. The project endeavors to
  respond within 48 hours and patch severe vulnerabilities within
  48 hours of acceptance. See [SECURITY.md][security-md].

[security-md]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/SECURITY.md
[contrib-md]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/CONTRIBUTING.md

##### Describe how the project has evaluated which features will be a security risk to users if they are not maintained by the project?

The Node Identity feature was specifically designed to address the
security risk of shared service accounts across all `ovnkube-node`
pods. By providing per-node authentication and authorization, the
blast radius of a compromised node is limited.

Network policy enforcement is considered security-critical and is
extensively tested in CI with dedicated test suites for
NetworkPolicy, AdminNetworkPolicy, and
BaselineAdminNetworkPolicy.

#### Cloud Native Threat Modeling

##### Explain the least minimal privileges required by the project and reasons for additional privileges.

OVN-Kubernetes requires cluster-wide read access to core Kubernetes
resources (nodes, pods, namespaces, services, endpoints, network
policies) and its own CRDs, write access to pod/status and
node/status annotations, CSR creation for Node Identity bootstrap,
local OVS/OVN database access, and host networking with NET_ADMIN
capabilities for CNI operations.

The Node Identity feature restricts `ovnkube-node` write access to
only the node it runs on. See [Node Identity][ni-doc] for the full
privilege model.

##### Describe how the project is handling certificate rotation and mitigates any issues with certificates.

The Node Identity feature implements automatic certificate rotation
with short-lived certificates (10 minutes default) and automatic
renewal. See [Node Identity][ni-doc] for the full certificate
bootstrap and rotation design.

##### Describe how the project is following and implementing [secure software supply chain best practices](https://project.linuxfoundation.org/hubfs/CNCF_SSCP_v1.pdf)

- **Automated CI/CD:** All PRs are validated through automated
  unit tests, linting, and E2E tests.
- **DCO enforcement:** All commits require Developer Certificate
  of Origin sign-off.
- **Dependabot:** Automated dependency vulnerability scanning and
  update PRs.
- **Container images:** Published to public registries.
  TBD — SBOM generation and SLSA provenance attestation are areas
  for improvement.
- **Code review:** All changes require peer review before merging.
  AI-generated contributions must be disclosed per the
  [AI Guidelines][ai-guide].

[ai-guide]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/CONTRIBUTING.md#ai-guidelines

## Day 1 - Installation and Deployment Phase

### Project Installation and Configuration

#### Describe what project installation and configuration look like.

See the installation methods listed in
[Day 0 — Installation](#describe-how-the-project-is-installed-and-initialized-eg-a-minimal-install-with-a-few-lines-of-code-or-does-it-require-more-complex-integration-and-configuration).
Configuration options are documented in the
[Configuration Guide][config-doc].

[config-doc]: https://ovn-kubernetes.io/master/getting-started/configuration/

### Project Enablement and Rollback

#### How can this project be enabled or disabled in a live cluster? Please describe any downtime required of the control plane or nodes.

OVN-Kubernetes is the cluster's CNI plugin and cannot be trivially
enabled or disabled in a live cluster without networking disruption.
As the CNI:
- **Enabling:** Requires installation before workloads are
  deployed, or migration from another CNI (which requires node
  draining and pod recreation).
- **Disabling/removal:** Removing the CNI plugin disrupts all pod
  networking. Pods must be recreated with an alternative CNI.

Individual features (EgressIP, EgressFirewall, UDNs, etc.) can be
enabled or disabled independently via their respective CRDs without
cluster downtime.

#### Describe how enabling the project changes any default behavior of the cluster or running workloads.

OVN-Kubernetes replaces the default Kubernetes networking:
- **Pod networking:** Pods receive IP addresses from
  OVN-Kubernetes IPAM instead of the default CNI.
- **Services:** Implemented via OVN load balancers instead of
  kube-proxy iptables/nftables rules. kube-proxy must be disabled.
- **Network policy:** Enforced via OVN ACLs rather than the
  default NetworkPolicy implementation (if any).

#### Describe how the project tests enablement and disablement.

- Installation and basic functionality are tested in CI via Kind
  cluster creation (`contrib/kind.sh`) followed by E2E test suites.
- Feature-specific enablement/disablement is tested through E2E
  tests that create and delete the relevant CRDs.
- The E2E test suite covers multiple configurations: shared
  gateway, local gateway, IPv4, IPv6, dual-stack, multi-node zones,
  and more.

#### How does the project clean up any resources created, including CRDs?

- **Helm uninstall:** `helm uninstall` removes OVN-Kubernetes
  deployments, daemonsets, services, and RBAC resources.
- **CRD cleanup:** CRDs and their instances are removed as part
  of the uninstall process. Finalizers on CRD instances ensure
  proper cleanup of OVN resources before deletion.
- **OVS cleanup:** OVS bridges and flows created by OVN-Kubernetes
  remain on nodes until the OVS daemons are stopped or the bridges
  are manually removed.

### Rollout, Upgrade and Rollback Planning

#### How does the project intend to provide and maintain compatibility with infrastructure and orchestration management tools like Kubernetes and with what frequency?

OVN-Kubernetes maintains compatibility with supported Kubernetes
versions and tests against multiple versions in CI. Compatibility
is maintained through:
- Regular dependency updates to track upstream Kubernetes API
  changes.
- CI testing against multiple Kubernetes versions via Kind clusters.
- The [Release Guide][rel-doc] documents the release cadence
  (three major releases/year), support window (two active
  major releases at any time), and backport process.
- The [Maintenance Guide][maint-doc] documents ongoing
  project health responsibilities (issue triage, CI flake
  triage, contributor management).

#### Describe how the project handles rollback procedures.

TBD — Formal rollback procedures are not yet documented. In
practice:
- Helm-based deployments can be rolled back using `helm rollback`.
- OVN-Kubernetes is designed to reconcile state from the Kubernetes
  API, so rolling back to a previous version should converge to the
  correct state.
- Testing of upgrade->downgrade->upgrade paths is an area for
  improvement.

#### How can a rollout or rollback fail? Describe any impact to already running workloads.

- **CRD schema changes:** Upgrading to a version with incompatible
  CRD changes could fail if conversion webhooks are not available.
- **OVN database schema changes:** Changes in OVN database schemas
  between versions could cause transient issues during upgrade.
- **Impact on running workloads:** Existing pod connectivity is
  maintained by OVS flows during OVN-Kubernetes component restarts.
  New pods may not receive IP addresses during the upgrade window.
  Services may have brief disruption during ovnkube-node restarts.

#### Describe any specific metrics that should inform a rollback.

- `ovnkube_master_network_programming_duration_seconds` —
  Significant increase in configuration duration may indicate
  upgrade issues.
- Pod creation failures or networking errors in `ovnkube-node`
  logs.
- OVN database connection errors visible in component logs and
  metrics.

#### Explain how upgrades and rollbacks were tested and how the upgrade->downgrade->upgrade path was tested.

TBD — Systematic upgrade/downgrade testing is an area for
improvement. Currently, CI tests each version independently.
Upgrade path testing is done in downstream distributions (e.g.,
OpenShift).

#### Explain how the project informs users of deprecations and removals of features and APIs.

- Deprecations are announced in release notes and documented in
  OKEPs.
- CRD API changes follow Kubernetes conventions with
  alpha/beta/stable versioning.
- Breaking changes are communicated through the
  [developer mailing list][ml], community meetings, and release
  documentation.

[ml]: https://groups.google.com/g/ovn-kubernetes

#### Explain how the project permits utilization of alpha and beta capabilities as part of a rollout.

OVN-Kubernetes uses feature gates to control experimental features.
Alpha features are disabled by default and require explicit opt-in.
Beta features may be enabled by default. CRD APIs may start as
alpha versions (e.g., `v1alpha1`) and graduate through the standard
Kubernetes API lifecycle.

## Day 2 - Day-to-Day Operations Phase

### Scalability/Reliability

#### Describe how the project increases the size or count of existing API objects.

OVN-Kubernetes creates and manages the following objects that scale
with cluster size:
- OVN logical switches and ports scale with the number of pods and
  nodes.
- OVN load balancers scale with the number of Kubernetes services
  and endpoints.
- OVN ACLs scale with the number of network policies and their
  rules.
- CRD instances (EgressIP, EgressFirewall, UDN, etc.) scale with
  user configuration.

In the zone-per-node architecture, each node's local OVN
database only contains objects relevant to that node, so
database size scales with per-node pod/service count rather
than total cluster size.

#### Describe how the project defines Service Level Objectives (SLOs) and Service Level Indicators (SLIs).

TBD — Formal SLOs and SLIs have not yet been defined for
OVN-Kubernetes. Key metrics that could serve as SLIs include:
- `ovnkube_master_network_programming_duration_seconds` — Time to
  apply network configuration.
- `ovnkube_master_network_programming_ovn_duration_seconds` — Time
  for OVN to process configuration.
- Pod creation latency (time from pod creation to network
  readiness).

Defining formal SLOs is an area for improvement.

#### Describe any operations that will increase in time covered by existing SLIs/SLOs.

As cluster size grows, network programming duration increases due
to more objects being reconciled. In the zone-per-node
architecture, this scaling is mitigated by per-node database
isolation — each node only processes its own pods' networking.

#### Describe the increase in resource usage in any components as a result of enabling this project, to include CPU, Memory, Storage, Throughput.

- **CPU:** `ovnkube-node` CPU usage increases with the number of
  pods, services, and network policies on each node.
  `ovn-controller` uses CPU to compile logical flows into OpenFlow
  rules.
- **Memory:** OVN NB/SB databases consume memory proportional to
  the number of logical entities on each node.
- **Storage:** Ephemeral only — no persistent storage impact.
- **Throughput:** OVN-Kubernetes replaces kube-proxy, so Kubernetes
  API read/write load from kube-proxy is replaced by
  ovnkube-controller API watches.

#### Describe which conditions enabling / using this project would result in resource exhaustion of some node resources (PIDs, sockets, inodes, etc.)

- **Very large number of network policies** with many rules could
  lead to high OVN ACL counts and increased `ovn-controller` CPU
  usage.
- **Very high pod churn** could increase OVN database transaction
  rates and ovnkube-controller CPU/memory usage.
- **Large number of services/endpoints** increases OVN load
  balancer configuration size.

#### Describe the load testing that has been performed on the project and the results.

TBD — Formal published load testing results specific to the
upstream project are not yet available. Large-scale testing has
been performed in downstream distributions (e.g., Red Hat OpenShift
cluster scaling tests). Publishing upstream load testing results is
an area for improvement.

#### Describe the recommended limits of users, requests, system resources, etc. and how they were obtained.

TBD — Formal recommended limits have not yet been published
upstream. This information is available for downstream distributions
and should be upstreamed.

#### Describe which resilience pattern the project uses and how, including the circuit breaker pattern.

- **Reconciliation loop:** OVN-Kubernetes uses the
  controller-runtime reconciler pattern. Controllers continuously
  reconcile desired state (Kubernetes API) with actual state (OVN
  databases). Failed reconciliations are retried with exponential
  backoff.
- **Per-node isolation:** The zone-per-node architecture isolates
  failures to individual nodes. A database crash on one node
  does not affect other nodes.
- **DaemonSet restart:** Kubernetes automatically restarts failed
  `ovnkube-node` and `ovs-node` pods.
- **Retry with backoff:** Failed OVN database operations and
  Kubernetes API calls use retry logic with configurable backoff.

### Observability Requirements

#### Describe the signals the project is using or producing, including logs, metrics, profiles and traces. Please include supported formats, recommended configurations and data storage.

- **Metrics:** Prometheus-compatible metrics. See
  [Metrics][met-doc] for the full list and descriptions.
- **Logs:** Structured logging with configurable levels. See
  [Logging](https://ovn-kubernetes.io/master/troubleshooting/logging/).
- **OVN Observability API:** Dedicated API for tracing and
  inspecting OVN logical flows. See
  [OVN Observability][ovn-obs-doc].
- **Profiles:** TBD — Runtime profiling endpoints are not
  currently documented.
- **Traces:** TBD — Distributed tracing (e.g., OpenTelemetry) is
  not currently integrated.

[ovn-obs-doc]: https://ovn-kubernetes.io/master/observability/ovn-observability/

#### Describe how the project captures audit logging.

OVN-Kubernetes relies on Kubernetes audit logging for API-level
audit trails. Changes to CRDs and other Kubernetes resources are
captured by the Kubernetes API server's audit logging mechanism.

OVN-level audit logging (logging of ACL hits) is available via
OVN's built-in ACL logging feature, configurable per network
policy.

#### Describe any dashboards the project uses or implements as well as any dashboard requirements.

- **SDN Dashboard:** OVN-Kubernetes provides an SDN dashboard for
  operational visibility into the networking state. See
  [SDN Dashboard][sdn-doc].
- **Prometheus/Grafana:** Metrics can be visualized using standard
  Prometheus/Grafana dashboards. TBD — Pre-built Grafana dashboard
  definitions are not yet provided upstream.

[sdn-doc]: https://ovn-kubernetes.io/master/observability/sdn-dashboard/

#### Describe how the project surfaces project resource requirements for adopters to monitor cloud and infrastructure costs, e.g. FinOps

OVN-Kubernetes does not currently implement dedicated FinOps
capabilities. Standard Kubernetes resource metrics (CPU, memory
requests/limits) for OVN-Kubernetes pods can be monitored via
Prometheus and used with external cost management tools.

#### Which parameters is the project covering to ensure the health of the application/service and its workloads?

- Liveness and readiness probes on all OVN-Kubernetes pods.
- Prometheus metrics for network programming duration, database
  connectivity, and error counts.
- OVN database health metrics.
- OVS interface statistics (errors, drops, resets).

#### How can an operator determine if the project is in use by workloads?

- Check for the `ovn-kubernetes` namespace and running
  `ovnkube-*` and `ovs-*` pods.
- Inspect pod annotations set by OVN-Kubernetes
  (e.g., `k8s.ovn.org/pod-networks`).
- Check node annotations
  (e.g., `k8s.ovn.org/node-subnets`,
  `k8s.ovn.org/l3-gateway-config`).
- Query OVN-Kubernetes CRD instances.

#### How can someone using this project know that it is working for their instance?

- Verify all `ovnkube-*` and `ovs-*` pods are in `Running` state.
- Deploy test pods and verify cross-node pod-to-pod connectivity.
- Verify Services are reachable.
- Use `ovnkube-trace` to trace packet flows through the OVN
  pipeline.
- Check Prometheus metrics for error-free operation.

#### Describe the SLOs (Service Level Objectives) for this project.

TBD — Formal SLOs have not yet been defined. See the
Scalability/Reliability section above.

#### What are the SLIs (Service Level Indicators) an operator can use to determine the health of the service?

- `ovnkube_master_network_programming_duration_seconds` — Network
  configuration application time.
- `ovnkube_master_network_programming_ovn_duration_seconds` — OVN
  processing time.
- `ovn_controller_southbound_database_connected` — OVN controller
  database connectivity.
- `ovnkube_resource_retry_failures_total` — Failed resource
  reconciliation retries.
- `ovs_vswitchd_interface_rx_errors_total` /
  `ovs_vswitchd_interface_tx_errors_total` — OVS interface errors.

### Dependencies

#### Describe the specific running services the project depends on in the cluster.

- **Kubernetes API server:** Core dependency for watching and
  updating cluster state.
- **OVS daemons:** Deployed as part of OVN-Kubernetes (ovs-node
  DaemonSet).
- **OVN components (NBDB, SBDB, northd, ovn-controller):**
  Deployed as part of OVN-Kubernetes (ovnkube-node DaemonSet).

Optional:
- **FRRouting (FRR):** For BGP features.
- **Prometheus:** For metrics collection.

#### Describe the project's dependency lifecycle policy.

- **Go dependencies:** Managed via `go.mod` and `go.sum`. Updated
  regularly via Dependabot PRs.
- **OVN/OVS versions:** OVN-Kubernetes tracks OVN/OVS releases and
  bundles specific versions in its container images.
- **Kubernetes client libraries:** Updated to track supported
  Kubernetes versions.
- **Security patches:** Dependabot automatically opens PRs for
  vulnerable dependencies. Critical vulnerabilities are patched
  promptly per the [security policy][security-md].

#### How does the project incorporate and consider source composition analysis as part of its development and security hygiene? Describe how this source composition analysis (SCA) is tracked.

- **Dependabot:** Automated dependency scanning and update PRs for
  Go modules and GitHub Actions.
- **Go vulnerability checking:** `go vet` and related tooling run
  as part of `make lint`.
- **SBOM generation:** TBD — SBOM generation for container images
  and release artifacts is an area for improvement.

#### Describe how the project implements changes based on source composition analysis (SCA) and the timescale.

Dependency updates from Dependabot are reviewed and merged as part
of normal development workflow. Critical security updates are
prioritized and patched promptly. Non-critical updates are batched
with regular releases.

### Troubleshooting

#### How does this project recover if a key component or feature becomes unavailable? e.g Kubernetes API server, etcd, database, leader node, etc.

- **Kubernetes API server unavailability:** Controllers pause
  reconciliation. Existing OVS flows remain active (existing pod
  connectivity preserved). Controllers resume and converge on API
  server recovery.
- **OVN database crash (node-local):** Only the affected node
  is impacted. ovnkube-node restarts and
  repopulates from Kubernetes state. Other nodes are unaffected.
- **OVS daemon crash:** Kubernetes restarts the ovs-node pod. OVS
  recovers its datapath state.
- **ovnkube-control-plane unavailability:** Per-node IPAM and CNI
  continue independently. Cluster-wide operations (subnet
  allocation for new nodes) are delayed until recovery.

See [Troubleshooting](https://ovn-kubernetes.io/master/troubleshooting/)
and [Debugging](https://ovn-kubernetes.io/master/troubleshooting/debugging/)
for operational guidance.

#### Describe the known failure modes.

- **OVN database corruption:** Rare, but can occur. Recovery is
  automatic — ovnkube-controller repopulates the database from
  Kubernetes state on restart.
- **Geneve tunnel failures:** Network connectivity between nodes
  may be lost if the underlay network between nodes is disrupted.
  OVN-Kubernetes monitors tunnel health.
- **High pod churn:** Rapid creation/deletion of many pods can
  cause temporary backlog in OVN database updates and increased
  network programming latency.
- **Webhook failures:** If the Node Identity webhook is
  unavailable, pod and node status updates may be rejected. The
  webhook is configured with appropriate failure policies.

### Compliance

#### What steps does the project take to ensure that all third-party code and components have correct and complete attribution and license notices?

- The project is licensed under Apache License 2.0.
- Third-party Go dependencies are vendored under
  `go-controller/vendor/` with their original license files
  preserved.
- The `LICENSES/` directory contains third-party license
  information.
- `go.mod` and `go.sum` provide a complete dependency manifest.

#### Describe how the project ensures alignment with CNCF [recommendations](https://github.com/cncf/foundation/blob/main/policies-guidance/recommendations-for-attribution.md) for attribution notices.

##### How are notices managed for third-party code incorporated directly into the project's source files?

Third-party code is primarily kept in the
`go-controller/vendor/` directory with upstream license files
preserved. Project-owned source files use the Apache 2.0 license
header.

##### How are notices retained for unmodified third-party components included within the project's repository?

Vendored dependencies under `go-controller/vendor/` retain their
original LICENSE, NOTICE, and attribution files as provided by
upstream sources.

##### How are notices for all dependencies obtained at build time included in the project's distributed build artifacts (e.g. compiled binaries, container images)?

TBD — Systematic inclusion of third-party notices in distributed
artifacts and SBOM generation for container images is an area for
improvement.

### Security

#### Security Hygiene

##### How is the project executing access control?

- **Kubernetes RBAC:** Dedicated service accounts and ClusterRoles
  with minimal permissions for each OVN-Kubernetes component.
- **Node Identity:** Per-node client certificates with validating
  admission webhook restricting write access to node-local
  resources. See [Node Identity][ni-doc].
- **OVN port security:** Anti-spoofing rules (MAC and IP) enabled
  by default on all OVN logical switch ports.

#### Cloud Native Threat Modeling

##### How does the project ensure its security reporting and response team is representative of its community diversity (organizational and individual)?

The Security Response Team is appointed by the Maintainer Council,
which includes maintainers from multiple organizations (currently
Red Hat and NVIDIA). The [Governance][gov] document specifies that
the Maintainers will review Security Response Team membership at
least once a year.

##### How does the project invite and rotate security reporting team members?

Per the [Governance][gov], the Maintainers appoint the Security
Response Team, which may consist of the Maintainer Council
themselves or a delegated team of at least two contributors.
Membership is reviewed at least annually.
