# General Technical Review - OVN-Kubernetes / Incubation

- **Project:** OVN-Kubernetes
- **Project Version:** v1.4.0
- **Website:** https://ovn-kubernetes.io
- **Date Updated:** 2026-12-16
- **Template Version:** v1.0.1
- **Template Link:**
  [cncf/toc/general-technical-questions.md][gtr-template]
- **Description:** OVN-Kubernetes is a CNI network plugin for
  Kubernetes that uses Open Virtual Network (OVN) and Open vSwitch
  (OVS) to provide pod networking, services, network policy
  enforcement, multi-networking, egress controls, hardware
  acceleration, and BGP integration.

[gtr-template]: https://github.com/cncf/toc/blob/main/operations/project-reviews/general-technical-questions.md

## Day 0 - Planning Phase

### Scope

#### Describe the project's vision and goals.

**Problem.** Kubernetes networking is defined as a set of APIs and
a [network model][k8s-net] (Pods, Services, EndpointSlices,
NetworkPolicy) but Kubernetes itself does not implement them. It
relies on network plugins to turn those APIs into working
connectivity, load balancing and policy enforcement on every node,
and to keep that state continuously reconciled as the cluster
changes. The upstream APIs also stop at a single, flat cluster
network. Production platforms need more: tenant isolation with
overlapping address spaces, multiple networks per workload, VMs
side by side with containers, predictable egress identity, traffic
prioritization and direct integration with the datacenter fabric.
These must be delivered by the network plugin, ideally through
Kubernetes-native APIs.

**Vision.** OVN-Kubernetes aims to be the single, Kubernetes-native
networking platform for containers *and* virtual machines, from
enterprise data centers to telco edge, built on the mature,
programmable [OVN][ovn] control plane and [Open vSwitch][ovs] data
plane and exposed entirely through Kubernetes APIs. It should also
fit into the host it runs on: operators who already rely on the
node's own networking stack (kernel routing tables, VRFs and host
firewall rules) can choose to send cluster traffic entering and
leaving the node through that stack instead of bypassing it.

**Goals:**
- **Conformant and complete:** Implement the full Kubernetes
  networking model (pod networking, Services as a kube-proxy
  replacement, NetworkPolicy) as a CNI plugin, and then go beyond it.
- **Distributed and scalable:** Run the networking control plane
  on every node, with each node keeping its own OVN databases and
  processing only the Kubernetes objects relevant to it. This removes
  the need for a clustered central database, lets the control plane
  scale out with node count, and keeps the impact of a failure
  contained to a single node (see [architecture][arch-doc]).
- **Multi-tenancy and network isolation:** Provide native network
  segmentation through [User Defined Networks][udn-doc], with
  cluster-wide security policy enforced by
  [AdminNetworkPolicy][anp-doc].
- **First-class VM networking:** Treat [KubeVirt][kubevirt] VMs as
  first-class workloads, with persistent IPs, live migration and
  direct attachment to provider networks.
- **Egress control:** Give administrators control over how traffic
  leaves the cluster: a stable source IP for external allow-listing
  ([EgressIP][eip-doc]), which external destinations pods may reach
  ([EgressFirewall][efw-doc]), and egress that is aligned with a
  LoadBalancer Service's IP ([EgressService][esvc-doc]).
- **QoS and bandwidth control:** Let administrators prioritize and
  police workload traffic, using DSCP marking and bandwidth limits
  ([NetworkQoS][nqos-doc]).
- **High-performance networking:** Offload the data plane to
  SmartNICs and DPUs, and support SR-IOV and DPDK for
  latency-sensitive workloads.
- **Datacenter fabric integration:** Integrate natively with
  [BGP][bgp-doc] and [EVPN][evpn-doc], including no-overlay
  networking, so that cluster networks become routable parts of the
  datacenter network.
- **Observability:** Make every networking decision traceable down to
  the policy that caused it.
- **Open governance:** Maintain a vendor-neutral community with
  contributors and adopters from multiple organizations (see
  [ADOPTERS.md][adopters]).

[k8s-net]: https://kubernetes.io/docs/concepts/services-networking/
[ovn]: https://www.ovn.org/
[ovs]: https://www.openvswitch.org/
[kubevirt]: https://kubevirt.io/
[arch-doc]: https://ovn-kubernetes.io/1.4/design/architecture/
[adopters]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/v1.4.0/ADOPTERS.md

#### Describe the primary use cases for the project. Describe any additional use cases the project supports. Describe any use cases specifically out of scope of the project.

Use cases are grouped by the need they serve. See
[Features](https://ovn-kubernetes.io/1.4/features/) for the full
documentation.

**Core Kubernetes networking**
- **Pod networking:** Pod-to-pod connectivity across nodes over OVN
  logical switches and routers, with built-in IPAM, for IPv4, IPv6 and
  dual-stack clusters.
- **Kubernetes Services:** Implemented as distributed OVN load
  balancers (ClusterIP, NodePort, LoadBalancer, ExternalIP), with
  support for service traffic policies. This replaces kube-proxy.
- **Network policy:** Kubernetes [NetworkPolicy][np-doc] enforced
  as OVN ACLs.

**Enterprise multi-tenancy and security**
- **Network segmentation:** [User Defined Networks][udn-doc] give each
  namespace, or group of namespaces, an isolated primary network with
  its own (optionally overlapping) address space, in Layer3, Layer2
  or Localnet topology.
- **Controlled inter-network connectivity:**
  [ClusterNetworkConnect][cnc-doc] selectively connects otherwise
  isolated UDNs, for full pod-to-pod or service-only access.
- **Cluster-wide security policy:**
  [AdminNetworkPolicy and BaselineAdminNetworkPolicy][anp-doc] let
  cluster administrators define guardrails that namespace owners
  cannot override.
- **Policy on secondary networks:**
  [MultiNetworkPolicy][mnp-doc] extends network policy to secondary
  networks.
- **Node identity:** [Per-node client certificates][nodeid-doc] for
  `ovnkube-node` limit what a compromised node can modify.

**Cluster egress controls**
- **Stable egress identity:** [EgressIP][eip-doc] gives traffic from
  selected namespaces or pods a consistent source IP, so external
  firewalls and services can allow-list it.
- **Egress filtering:** [EgressFirewall][efw-doc] restricts which
  external CIDRs and DNS names pods may reach. With
  [DNS name resolution][dns-doc] it supports wildcard FQDN rules kept
  up to date through CoreDNS.
- **Service-aligned egress:** [EgressService][esvc-doc] makes pods
  behind a LoadBalancer Service egress with the Service's ingress IP,
  optionally through a dedicated network (VRF).
- **External gateway routing:**
  [AdminPolicyBasedExternalRoute][apbr-doc] routes egress traffic from
  selected namespaces through external gateway IPs (for example,
  telco gateway appliances), with optional BFD-based failure detection.

**QoS and bandwidth controls**
- **Traffic classification and policing:**
  [NetworkQoS][nqos-doc] marks traffic with DSCP values and enforces
  egress bandwidth limits (rate and burst), matched by destination
  pods, namespaces, CIDRs, protocols and ports. It applies to both
  the cluster default network and secondary networks.

**Telco, NFV and high-performance networking**
- **Hardware offload:** [OVS hardware offload][hw-doc] to SmartNICs,
  including the [OVS-DOCA][doca-doc] datapath.
- **DPU support:** [Running the OVN-Kubernetes node components on the
  DPU][dpu-support-doc], which isolates the network control plane from the
  host.
- **SR-IOV secondary networks:** [Multi-VTEP][mvtep-doc] provides
  connectivity for SR-IOV-backed networks on nodes with multiple
  uplinks.
- **CPU isolation for DPDK workloads:**
  [OVS dynamic CPU affinity][cpu-doc] keeps OVS threads off CPUs
  reserved for latency-sensitive pods.
- **Multiple networks per workload:** [Multi-homing][mh-doc]
  attaches pods to secondary Layer2, Layer3 and Localnet networks.
- **Multicast:** [IP multicast][mcast-doc] with IGMP/MLD snooping,
  enabled per namespace.

**VM networking (Integration with KubeVirt)**
- **Live migration:** [VM live migration][lm-doc] that keeps the VM's
  IP and established TCP connections, on the default network and on
  Layer2 UDNs.
- **Persistent IPs:** VM IPs survive restarts and migrations through
  [IPAMClaims][pip-doc].
- **Provider network attachment:** Localnet networks attach VMs
  directly to existing physical networks (VLANs), with
  [DHCP IPAM][dhcp-doc] support, so VMs migrated from other
  virtualization platforms keep their addressing.
- **Containers and VMs on one network:** Pods and VMs share the same
  UDN, policy and egress controls.

**Datacenter fabric integration**
- **Route advertisement:** [RouteAdvertisements][ra-doc] advertise
  pod and UDN subnets to BGP peers through FRR-k8s.
- **No-overlay:** [No-overlay mode][no-doc] routes pod traffic
  natively over the underlay instead of Geneve encapsulation.
- **EVPN:** [EVPN][evpn-doc] extends cluster UDNs across the fabric
  as MAC-VRF (Layer2) or IP-VRF (Layer3) VPNs.
- **Per-tenant north-south paths:** [Uplinks][uplinks-doc] give
  each ClusterUserDefinedNetwork its own external bridge, Linux VRF or
  BGP peering interface (VRF-lite).
- **Scalable UDNs:** [Dynamic UDN node allocation][dudn-doc]
  renders a UDN only on the nodes that use it.

**Interoperability**
- **Mixed Windows/Linux clusters:** [Hybrid overlay][hybrid-doc]
  connects pods on non-OVN-Kubernetes nodes over VXLAN.
- **Multicluster:** [Submariner][submariner] integrates with
  OVN-Kubernetes for cross-cluster connectivity.

[np-doc]: https://ovn-kubernetes.io/1.4/features/network-security-controls/network-policy/
[anp-doc]: https://ovn-kubernetes.io/1.4/features/network-security-controls/admin-network-policy/
[mnp-doc]: https://ovn-kubernetes.io/1.4/features/multiple-networks/multi-network-policies/
[nodeid-doc]: https://ovn-kubernetes.io/1.4/features/infrastructure-security-controls/node-identity/
[mcast-doc]: https://ovn-kubernetes.io/1.4/features/multicast/
[eip-doc]: https://ovn-kubernetes.io/1.4/features/cluster-egress-controls/egress-ip/
[efw-doc]: https://ovn-kubernetes.io/1.4/features/network-security-controls/egress-firewall/
[dns-doc]: https://ovn-kubernetes.io/1.4/features/network-security-controls/dns-name-resolution/
[esvc-doc]: https://ovn-kubernetes.io/1.4/features/cluster-egress-controls/egress-service/
[apbr-doc]: https://ovn-kubernetes.io/1.4/api-reference/admin-epbr-api-spec/
[nqos-doc]: https://ovn-kubernetes.io/1.4/features/network-qos/
[udn-doc]: https://ovn-kubernetes.io/1.4/features/user-defined-networks/
[cnc-doc]: https://ovn-kubernetes.io/1.4/features/user-defined-networks/cluster-network-connect/
[mh-doc]: https://ovn-kubernetes.io/1.4/features/multiple-networks/multi-homing/
[pip-doc]: https://ovn-kubernetes.io/1.4/features/multiple-networks/multi-homing/#persistent-ip-addresses-for-virtualization-workloads
[dhcp-doc]: https://ovn-kubernetes.io/1.4/features/user-defined-networks/dhcp-ipam-localnet/
[hw-doc]: https://ovn-kubernetes.io/1.4/features/hardware-offload/
[doca-doc]: https://ovn-kubernetes.io/1.4/features/hardware-offload/ovs-doca/
[dpu-support-doc]: https://ovn-kubernetes.io/1.4/features/hardware-offload/dpu-support/
[mvtep-doc]: https://ovn-kubernetes.io/1.4/features/multiple-networks/multi-vtep/
[cpu-doc]: https://ovn-kubernetes.io/1.4/features/ovs-dynamic-cpu-affinity/
[bgp-doc]: https://ovn-kubernetes.io/1.4/features/bgp-integration/
[ra-doc]: https://ovn-kubernetes.io/1.4/features/bgp-integration/route-advertisements/
[no-doc]: https://ovn-kubernetes.io/1.4/features/bgp-integration/no-overlay/
[evpn-doc]: https://ovn-kubernetes.io/1.4/features/bgp-integration/evpn/
[uplinks-doc]: https://ovn-kubernetes.io/1.4/features/user-defined-networks/uplinks/
[dudn-doc]: https://ovn-kubernetes.io/1.4/features/user-defined-networks/dynamic-udn/
[lm-doc]: https://ovn-kubernetes.io/1.4/features/live-migration/
[hybrid-doc]: https://ovn-kubernetes.io/1.4/features/hybrid-overlay/
[submariner]: https://submariner.io/getting-started/architecture/networkplugin-syncer/ovn-kubernetes/

**Out of scope**
- **L7 / service mesh:** OVN-Kubernetes works at L2 to L4. It does
  not implement application-layer routing, mTLS or service mesh.
- **Ingress and Gateway API:** North-south L7 ingress is left to
  Ingress controllers and Gateway API implementations.
- **Host network provisioning:** Configuring physical NICs, bonds,
  VLAN interfaces and external OVS bridges on the host is left to the
  administrator or tools such as NMState. OVN-Kubernetes consumes
  these but does not create them.
- **Host-installed Open vSwitch:** When OVS runs on the host, as is
  common in production, installing and upgrading it is left to the
  host operating system. The Helm chart also includes an optional
  `ovs-node` DaemonSet that runs OVS in a container. (OVN
  components, by contrast, are always shipped in the OVN-Kubernetes
  images and run by the project.)
- **Multicluster networking:** Cross-cluster connectivity is
  delegated to integrating projects such as Submariner.
- **Non-Kubernetes orchestrators:** Not supported.

#### Describe the roadmap process, how scope is determined for mid to long term features, as well as how the roadmap maps back to current contributions and maintainer ladder?

OVN-Kubernetes uses OKEPs (OVN-Kubernetes Enhancement Proposals) to
propose, discuss, and track new features. OKEPs are submitted as
pull requests to the `docs/okeps/` directory and must have an
associated GitHub issue. They cover the problem statement, goals and
non-goals, user stories, the proposed API and implementation,
testing and documentation plans, risks, version skew and backwards
compatibility, and alternatives considered. See the
[OKEP template][okep-tmpl] for the full structure.

[okep-tmpl]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/v1.4.0/docs/okeps/okep-4368-template.md

Feature scope is determined through:
- Community discussions in [weekly meetings][meetings] and the
  [CNCF Slack #ovn-kubernetes channel][slack].
- GitHub issues and OKEP proposals submitted by contributors and
  adopters.
- Maintainer review and prioritization based on community impact,
  feasibility, and alignment with project goals.

[meetings]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/v1.4.0/MEETINGS.md
[slack]: https://cloud-native.slack.com/archives/C08452HR8V6

The public [roadmap board][roadmap] tracks planned work. The
maintainer ladder is documented in [GOVERNANCE.md][gov] and includes
four tiers:

[roadmap]: https://github.com/orgs/ovn-kubernetes/projects/5/views/4
[gov]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/v1.4.0/GOVERNANCE.md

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

[maintainers]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/v1.4.0/MAINTAINERS.md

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

#### Describe the intended types of organizations who would benefit from adopting this project. (i.e. financial services, any software manufacturer, organizations providing platform engineering services)?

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

The project has not yet run a formal end user survey. Its
understanding of user needs comes from adopters who have published
detailed write-ups of how and why they run OVN-Kubernetes, and from
ongoing feedback in community meetings, Slack and GitHub issues.

**Published adopter reports:**
- **NVIDIA GeForce NOW:** [Cloud Gaming on OVN-Kubernetes: How NVIDIA
  GeForce NOW Runs Its Data Center Network][blog-gfn]. OVN-Kubernetes
  is the only CNI in each GeForce NOW data center cluster, serving
  pods, Kata Containers pods and the KubeVirt VMs that games run in.
  Every workload interface is an SR-IOV virtual function, with the
  OVS datapath offloaded to NVIDIA ConnectX NICs.
- **SAIC Motor:** [SAIC Motor's Kubernetes-Based Multi-Tenant
  Networking Practice][blog-saic]. Describes using OVN-Kubernetes as
  the network foundation for multi-tenant clusters running
  containers, VMs and AI agents. It covers SAIC's existing
  OVN-Kubernetes fleet and the design of a new fleet based on User
  Defined Networks, which is under evaluation.
- **Internet Initiative Japan (IIJ):** [Why IIJ Chose OVN-Kubernetes
  for Its VM Workload Migration Platform][blog-iij]. Explains why IIJ
  chose OVN-Kubernetes as the destination for migrating VM workloads
  to Kubernetes. The platform runs in development and SRE
  environments today, with production planned for fiscal year 2026.
- **Red Hat OpenShift:** OVN-Kubernetes is the default network plugin
  in Red Hat OpenShift Container Platform. Red Hat's product
  documentation ([OVN-Kubernetes network plugin][rh-ocp]) describes
  how it is configured and operated for OpenShift customers.
  As the default network plugin, OVN-Kubernetes provides the cluster
  networking for OpenShift customers across industries, including
  financial services, enterprise IT, healthcare and telecommunications,
  as well as for VM workloads running on OpenShift Virtualization.
- **Nutanix Flow CNI:** Nutanix builds its Flow CNI on
  OVN-Kubernetes, placing Kubernetes pods on the same Nutanix VPC
  networks as VMs ([Nutanix Flow CNI Certified for Red Hat
  OpenShift][nutanix-ocp]). The Flow CNI image is certified for Red
  Hat OpenShift and published in the
  [Red Hat Ecosystem Catalog][nutanix-catalog]. Nutanix's engineering
  guide to [Egress IP in Flow CNI][nutanix-eip] shows the upstream
  OVN-Kubernetes EgressIP API (`k8s.ovn.org/v1`) in use.

The full list of adopters is in [ADOPTERS.md][adopters].

[blog-gfn]: https://ovn-kubernetes.io/master/blog/2026/12/15/cloud-gaming-on-ovn-kubernetes-how-nvidia-geforce-now-runs-its-data-center-network/
[blog-saic]: https://ovn-kubernetes.io/master/blog/2026/09/03/saic-motors-kubernetes-based-multi-tenant-networking-practice-building-a-unified-network-foundation-with-ovn-kubernetes/
[blog-iij]: https://ovn-kubernetes.io/master/blog/2026/09/01/why-iij-chose-ovn-kubernetes-for-its-vm-workload-migration-platform-and-how-we-use-it-today/
[rh-ocp]: https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/networking/ovn-kubernetes-network-plugin
[nutanix-ocp]: https://www.nutanix.com/blog/nutanix-flow-cni-for-red-hat-openshift
[nutanix-eip]: https://www.nutanix.dev/2026/04/20/mastering-egress-traffic-in-flow-cni-a-guide-to-egress-ip/
[nutanix-catalog]: https://catalog.redhat.com/en/software/containers/nutanix/flow-ovn-kubernetes/6a9a36070be3894ceb07c82a

### Usability

#### How should the target personas interact with your project?

- **Helm charts:** OVN-Kubernetes is installed and configured via
  Helm charts. See [Launching OVN-Kubernetes using Helm][helm-doc].
- **Kubernetes-native APIs:** Users interact with OVN-Kubernetes
  features through:
  - Standard Kubernetes resources: Services and NetworkPolicy.
  - Upstream community APIs that OVN-Kubernetes implements:
    AdminNetworkPolicy and BaselineAdminNetworkPolicy
    ([network-policy-api][npapi]), NetworkAttachmentDefinition and
    MultiNetworkPolicy ([Network Plumbing Working Group][npwg]), and
    [IPAMClaims][ipamclaims] for persistent VM IPs.
  - OVN-Kubernetes CRDs (`k8s.ovn.org`): UserDefinedNetwork,
    ClusterUserDefinedNetwork, ClusterNetworkConnect, EgressIP,
    EgressFirewall, EgressService, EgressQoS,
    AdminPolicyBasedExternalRoute, NetworkQoS, RouteAdvertisements,
    VTEP, and Uplink (with per-node status in UplinkState). See the
    [API reference][api-ref].
- **kubectl and Helm:** Networking configuration is applied
  declaratively with `kubectl` (or any GitOps tool) against the
  Kubernetes API. Installation and upgrades use Helm. Troubleshooting
  uses `ovnkube-trace` and the OVN/OVS command-line tools.
- **Kind-based sandbox:** Developers and evaluators can spin up a
  local cluster using `contrib/kind.sh` for testing. See
  [Launching OVN-Kubernetes on Kind][kind-doc].

[helm-doc]: https://ovn-kubernetes.io/1.4/installation/launching-ovn-kubernetes-with-helm/
[kind-doc]: https://ovn-kubernetes.io/1.4/installation/launching-ovn-kubernetes-on-kind/
[npapi]: https://network-policy-api.sigs.k8s.io/
[npwg]: https://github.com/k8snetworkplumbingwg
[ipamclaims]: https://github.com/k8snetworkplumbingwg/ipamclaims
[api-ref]: https://ovn-kubernetes.io/1.4/api-reference/

#### Describe the user experience (UX) and user interface (UI) of the project.

OVN-Kubernetes is a backend infrastructure component with no
graphical UI. Users interact entirely through:
- **Kubernetes CRDs and native resources:** Declarative YAML
  manifests for all networking configuration.
- **Helm values:** Configuration of the CNI plugin at install time.
- **Observability tooling:** Prometheus metrics, network
  observability samples (`ovnkube-observ`), and an SDN dashboard for
  operational visibility. See
  [Observability](https://ovn-kubernetes.io/1.4/observability/).
- **Troubleshooting tools:**
  - `ovnkube-trace` traces packet flows through the OVN pipeline.
    See [OVNKube Trace][trace-doc].
  - The [OVN-Kubernetes MCP server][mcp] exposes
    troubleshooting tools to AI assistants through the Model Context
    Protocol. It can debug a live cluster through its kubeconfig, or
    analyze sosreports and must-gathers offline without cluster
    access.

[trace-doc]: https://ovn-kubernetes.io/1.4/troubleshooting/ovnkube-trace/
[mcp]: https://github.com/ovn-kubernetes/ovn-kubernetes-mcp/tree/v0.1.0

#### Describe how this project integrates with other projects in a production environment.

| Project | Purpose | Docs |
|---------|---------|------|
| [OVS](https://www.openvswitch.org/) | Data plane — virtual switching | Core dep |
| [OVN](https://www.ovn.org/) | SDN control plane — logical networking | Core dep |
| [Kubernetes](https://kubernetes.io/) | Container orchestration — CNI spec | Core dep |
| [Multus CNI](https://github.com/k8snetworkplumbingwg/multus-cni) | Multi-network pod attachment | [Multi-homing][mh-doc] |
| [FRR-k8s](https://github.com/metallb/frr-k8s) | BGP peering (FRRouting) for route ads, no-overlay, EVPN | [BGP][bgp-doc] |
| [MetalLB](https://metallb.io/) | LoadBalancer Service IP allocation and announcement, incl. with EgressService | [EgressService][esvc-doc] |
| [Prometheus](https://prometheus.io/) | Metrics collection | [Metrics][met-doc] |
| [NetObserv](https://github.com/netobserv) | Network flow monitoring, OVN policy verdicts | [Blog][netobserv-blog] |
| [KubeVirt](https://kubevirt.io/) | VM networking, live migration | [Live Migration][lm-doc] |

[met-doc]: https://ovn-kubernetes.io/1.4/observability/metrics/

### Design

#### Explain the design principles and best practices the project is following.

1. **Central control plane (`ovnkube-control-plane`):**
   Runs on control-plane nodes and houses the
   `ovnkube-cluster-manager`, which handles cluster-wide
   coordination — node subnet allocation, transit switch/router
   setup, and zone management. A separate `ovnkube-identity`
   DaemonSet on control-plane nodes handles per-node
   certificate-based authentication. See [Architecture][arch-doc].

2. **Distributed zone-based data/control plane:**
   Each worker node runs its own per-zone OVN stack — local
   NB/SB databases, northd, and ovn-controller. Inter-zone
   connectivity is managed by OVN-Kubernetes' own
   zone-interconnect controller logic (not the upstream OVN
   `ovn-ic` daemon or IC databases). This eliminates RAFT
   consensus overhead, isolates failures to individual
   zones/nodes, and scales horizontally.

   ![OVN-Kubernetes Distributed Architecture](https://raw.githubusercontent.com/ovn-kubernetes/ovn-kubernetes/v1.4.0/docs/images/ovnkube-distributed-arch-cp.png)

3. **Kubernetes-native APIs:** All networking configuration is
   expressed through standard Kubernetes resources and CRDs,
   following Kubernetes API conventions. No proprietary CLI or
   out-of-band configuration is required.

4. **Security as a design requirement:** Components run with the
   least privilege they need, secure behavior is the default, and
   hardening options are available for stricter environments:
   - **Least privilege:** Each component has its own service account
     and RBAC role. With [node identity][ni-doc], enabled by default,
     each `ovnkube-node` authenticates with its own certificate, and
     admission webhooks restrict it to its own node's objects. This
     limits what a compromised node can change.
   - **Nodes are not turned into routers:** OVN-Kubernetes enables
     packet forwarding only on the interfaces it owns (its management
     port and gateway bridges) through per-interface sysctls. It
     never enables global IPv4 forwarding, and on kernels 6.17 and
     later it uses per-interface IPv6 forwarding too. Older kernels
     only support global IPv6 forwarding. There, the opt-in
     `disable-forwarding` option uses ip6tables to block forwarding
     on all other interfaces (see
     [Disable Forwarding Config][fwd-doc]). History: the project
     first added `disable-forwarding` as an opt-in in 2023, after
     hosts were found forwarding traffic between unrelated
     interfaces, for example looping traffic sent to unexposed
     ports of external service IPs back to the gateway router. It
     stayed opt-in so existing clusters would not change behavior.
     A later rework of the forwarding logic made the per-interface
     behavior the default.
   - **Validation at admission:** CEL validation rules in the CRDs,
     ValidatingAdmissionPolicies and the `ovnkube-identity` webhooks
     reject invalid or unauthorized changes before they reach
     OVN-Kubernetes.
   - **Optional hardening:** IPsec encryption between nodes, TLS for
     the EgressIP health-check channel, configurable minimum TLS
     version and cipher suites for the identity webhook and metrics
     servers, and an unprivileged mode in which the `ovnkube-controller`
     container is not privileged (only `NET_ADMIN`) and the CNI plugin
     performs pod interface setup on the host instead.
   - **Vulnerability handling:** Vulnerabilities are reported
     privately through GitHub, with a target response time of
     48 hours (see [SECURITY.md][security-md]). Dependabot scans
     dependencies for known vulnerabilities and opens pull requests
     that update the vulnerable ones, and GitHub code scanning
     (CodeQL) analyzes the source code.
5. **Observable by design:** OVN-Kubernetes can tag the OVN flows
   it programs so that sampled packets carry metadata pointing back
   to the Kubernetes object that matched them, such as a
   NetworkPolicy, (Baseline)AdminNetworkPolicy, EgressFirewall rule
   or UDN isolation. The `ovnkube-observ` binary, shipped in the
   ovnkube pods, reads these samples and shows *why* a packet was
   allowed or dropped. The [NetObserv][netobserv] project consumes
   the same samples through its eBPF agent (the `NetworkEvents`
   feature) and shows the policy verdicts alongside its flow data in
   the NetObserv console. See [OVN Observability][ovn-obs-doc] and
   [Debugging NetworkPolicies with NetObserv][netobserv-blog].
6. **Layered architecture:**
   OVS (data plane) → OVN (SDN control plane) →
   OVN-Kubernetes (Kubernetes integration). Each layer is
   independently tested and maintained.

7. **Enhancement proposals (OKEPs):** All significant features
   require an OKEP before implementation, ensuring community review
   of the API, implementation and test plans, version skew and
   backwards compatibility.

8. **Comprehensive testing:** Unit tests, end-to-end Ginkgo tests
   on Kind clusters, and CI for every PR. See
   [CI Testing Guide](https://ovn-kubernetes.io/1.4/ci/ci/).

[ni-doc]: https://ovn-kubernetes.io/1.4/features/infrastructure-security-controls/node-identity/
[netobserv]: https://github.com/netobserv/netobserv-operator
[fwd-doc]: https://ovn-kubernetes.io/1.4/getting-started/configuration/#disable-forwarding-config
[security-md]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/v1.4.0/SECURITY.md
[netobserv-blog]: https://ovn-kubernetes.io/1.4/blog/2026/03/12/debugging-networkpolicies-with-netobserv/

#### Outline or link to the project's architecture requirements? Describe how they differ for Proof of Concept, Development, Test and Production environments, as applicable.

Architecture documentation:
[OVN-Kubernetes Architecture][arch-doc]

A default Helm installation runs these workloads:
- **`ovnkube-control-plane`** (Deployment on control-plane nodes):
  runs `ovnkube-cluster-manager`, which handles cluster-wide
  allocation such as node subnets and transit network setup.
- **`ovnkube-node`** (DaemonSet on every node): runs that node's
  own OVN stack (NB and SB databases, `ovn-northd`,
  `ovn-controller`), the `ovnkube-controller` that translates
  Kubernetes objects into OVN configuration, and an OVS metrics
  exporter.
- **`ovnkube-identity`** (DaemonSet on control-plane nodes): approves
  per-node certificate requests and runs the admission webhooks for
  [node identity][ni-doc].
- **`ovs-node`** (optional DaemonSet): runs Open vSwitch in a
  container when OVS is not installed on the host.
- **`ovn-ipsec`** (optional): encrypts inter-node traffic.

See the [network topology doc](https://ovn-kubernetes.io/1.4/design/topology/)
for the logical network layout and
[traffic flows](https://ovn-kubernetes.io/1.4/design/traffic-flows/)
for traffic paths.

**Environment differences:**
- **Proof of concept / development:** A local Kind cluster created
  with `contrib/kind.sh` or `contrib/kind-helm.sh`. Optional
  components (MetalLB, KubeVirt, FRR-k8s, Multus) are enabled with
  script flags. See [Kind doc][kind-doc].
- **Test / CI:** The same Kind-based setup, run in GitHub Actions
  across a matrix of gateway modes, IP families and feature sets for
  every pull request. See [CI testing][ci-doc].
- **Production:** Multi-node clusters installed with the Helm chart
  (or a downstream distribution such as Red Hat OpenShift), with
  multiple control-plane nodes for HA, real API server and network
  settings in `values.yaml`, and optional hardware offload. See
  [Helm doc][helm-doc] and [DPU Acceleration][dpu-doc].

[dpu-doc]: https://ovn-kubernetes.io/1.4/installation/launching-ovn-kubernetes-with-dpu/
[ci-doc]: https://ovn-kubernetes.io/1.4/ci/ci/

#### Define any specific service dependencies the project relies on in the cluster.

**Required:**
- **A running Kubernetes control plane:** OVN-Kubernetes is a
  Kubernetes network plugin, not a standalone system. It depends on
  the core control plane being available:
  - **kube-apiserver:** The only control-plane component
    OVN-Kubernetes talks to. Its controllers watch Kubernetes
    resources (Nodes, Pods, Services, EndpointSlices, Namespaces,
    NetworkPolicies and OVN-Kubernetes CRDs), and they write back
    status, annotations and leases.
  - **etcd:** Stores all of that state behind the API server.
    OVN-Kubernetes never accesses etcd directly.
  - **kube-scheduler and kube-controller-manager:** Standard
    Kubernetes components that place pods and maintain objects such
    as EndpointSlices, which OVN-Kubernetes consumes.
- **kubelet and a CRI container runtime on every node:** The kubelet
  invokes the OVN-Kubernetes CNI plugin through the container runtime
  to wire up each pod's networking.
- **OVN and Open vSwitch:** OVN components ship in the OVN-Kubernetes
  images and run as part of the installation. OVS runs either on the
  host (installed by the operating system) or in the optional
  `ovs-node` DaemonSet from the Helm chart.
- **No kube-proxy:** OVN-Kubernetes implements Services as OVN load
  balancers and replaces kube-proxy, so kube-proxy must not run
  alongside it.

See [External requirements][req-doc] for recommended versions of
OVN, Multus, the CNI spec and Kubernetes.

**Optional (feature-specific):**
- **Multus CNI:** Required for attaching pods to secondary networks
  (multi-homing).
- **FRR-k8s:** Required for BGP features: route advertisements,
  no-overlay mode and EVPN.
- **MetalLB (or another LoadBalancer provider):** Allocates and
  announces LoadBalancer Service IPs on on-premises and bare-metal
  clusters that have no cloud load balancer. EgressService relies on
  such a provider for the Service's ingress IP.
- **KubeVirt:** Required only for VM workloads: live migration,
  persistent VM IPs (through IPAMClaims) and VM attachment to UDN
  and localnet networks.
- **CoreDNS:** Used by EgressFirewall [DNS name resolution][dns-doc].
- **Prometheus:** Metrics collection and monitoring.
- **NetObserv:** Flow monitoring, including the OVN policy verdicts
  produced by network observability sampling.

These match the [integrations table](#describe-how-this-project-integrates-with-other-projects-in-a-production-environment)
under Usability. All of them are optional: a basic cluster needs only
the required components above.

[req-doc]: https://ovn-kubernetes.io/master/features/requirements/

#### Describe how the project implements Identity and Access Management.

OVN-Kubernetes implements IAM through:

1. **Kubernetes RBAC with per-component service accounts:** Each
   component runs under its own service account
   (`ovnkube-cluster-manager`, `ovnkube-node`, `ovnkube-identity`),
   bound only to the ClusterRoles and Roles that component needs.

2. **Node identity:** Each `ovnkube-node` authenticates to the API
   server with its own per-node client certificate rather than a
   shared service account token. Validating admission webhooks run
   by `ovnkube-identity` ensure a node can only modify the objects
   and annotations that belong to it, which limits what a
   compromised node can do. Enabled by default. See
   [Node Identity][ni-doc] for certificate bootstrap, CSR approval
   and webhook scope.

3. **OVN database access:** Each node's OVN NB and SB databases
   listen only on local unix sockets inside that node's
   `ovnkube-node` pod. `ovnkube-controller`, `ovn-northd` and
   `ovn-controller` reach them through those sockets. There is no
   network listener, so the databases cannot be reached from other
   nodes, and OVN's own database RBAC is not needed.

4. **TLS on OVN-Kubernetes network endpoints:**
   - **Identity webhook:** The `ovnkube-identity` admission webhook
     serves TLS using a certificate from the `ovnkube-webhook-cert`
     Secret, which the Helm chart generates with its own CA.
   - **Metrics:** The node metrics server can serve over TLS
     (`node-server-cert` and `node-server-privkey`).
   - **TLS policy:** Both servers accept `--tls-min-version` and
     `--tls-cipher-suites` options.
   - **EgressIP health checks:** These run over gRPC between the
     cluster manager and each node (port 9107 by default). They are
     plaintext by default. Helm's `enableSsl` turns on TLS: each node
     serves a certificate, reloaded every minute so that rotated
     certificates are picked up, and the cluster manager verifies it
     against a CA and the expected common name. The certificates are
     not generated by the chart: they are read from `/etc/ovn` on
     each host (mounted at `/ovn-cert`), and administrators provision
     them there. Despite the historical `--nb-client-*` flag names,
     `enableSsl` has nothing to do with the OVN databases.

5. **User-facing authorization:** Who may create OVN-Kubernetes
   resources is controlled with standard Kubernetes RBAC. Cluster-
   scoped resources such as ClusterUserDefinedNetwork, EgressIP and
   AdminPolicyBasedExternalRoute are for cluster administrators.
   Namespaced resources such as UserDefinedNetwork and
   EgressFirewall can be delegated to namespace owners.

#### Describe how the project has addressed sovereignty.

OVN-Kubernetes is infrastructure software that runs entirely within
the adopter's Kubernetes cluster:
- It sends no telemetry and calls no external or cloud provider
  services.
- All networking configuration lives in the cluster's own
  Kubernetes API (and therefore its etcd). All traffic handling
  happens on the cluster's nodes.
- Images can be mirrored to a private registry (the image
  repository is a Helm value), so the project can run in
  disconnected or air-gapped environments.
- The project is Apache 2.0 licensed and vendor neutral, so adopters
  are not tied to a single vendor's distribution.

#### Describe any compliance requirements addressed by the project.

OVN-Kubernetes is not formally certified against any specific
compliance standard (PCI-DSS, ISO 27001, GDPR, etc.). However, its
features support common compliance controls:
- **Network segmentation:** User Defined Networks, NetworkPolicy
  and AdminNetworkPolicy enforce tenant and workload isolation.
- **Egress control:** EgressFirewall restricts which external
  destinations workloads can reach. EgressIP gives traffic a stable,
  auditable source address.
- **Encryption in transit:** Optional IPsec encrypts traffic
  between nodes (`ovn-ipsec`).
- **Traffic auditing:** ACL logging records allowed and denied
  connections for network policies, and network observability
  samples show which policy made each decision.
- **Least privilege:** Per-node identity limits the blast radius of
  a compromised node.

#### Describe the project's High Availability requirements.

- **No shared database:** Each node runs its own standalone OVN NB
  and SB databases, with no RAFT cluster. If one node's databases
  fail, only that node is affected.
- **Control plane:** `ovnkube-control-plane` is a Deployment with 1
  replica by default. Production clusters can run more replicas
  (`replicas` Helm value), and one is active at a time through
  Kubernetes leader election (Lease objects). While it is down,
  existing networking keeps working; only cluster-wide allocation
  (for example, subnets for new nodes) waits.
- **Node components:** `ovnkube-node`, `ovs-node` and
  `ovnkube-identity` run as DaemonSets, which Kubernetes restarts
  automatically. `ovnkube-identity` runs on every control-plane
  node.
- **Data plane continuity:** OVS keeps forwarding with its installed
  flows while OVN-Kubernetes pods restart or upgrade, so running
  workloads keep their connectivity.
- **Dependency on the Kubernetes control plane:** OVN-Kubernetes
  inherits the availability of the API server and etcd. An HA
  Kubernetes control plane is recommended for production.

#### Describe the project's resource requirements, including CPU, Network and Memory.

Resource usage scales with cluster size and enabled features. The
Helm chart sets the following defaults:
- **CPU/memory requests:** Every container requests 100m CPU and
  300Mi memory. The `ovnkube-node` pod has six containers, so each
  node reserves 600m CPU and 1800Mi memory for it (plus 100m/300Mi
  for `ovs-node` if used). `ovnkube-cluster-manager` and
  `ovnkube-identity` each request 100m/300Mi.
- **Limits:** No CPU or memory limits are set by default, so
  components are not throttled or OOM-killed under bursts. Adopters
  can set limits through Helm values.
- **Scaling factors:** `ovnkube-node` usage grows with the number of
  pods, services, network policies and networks relevant to that
  node. `ovnkube-cluster-manager` usage grows with node count.
- **Network:** Pod traffic between nodes is encapsulated with Geneve
  (UDP port 6081 by default). The default MTU of 1400 leaves room for
  the encapsulation overhead. No-overlay mode removes encapsulation
  for selected networks. There is no cross-node database replication
  traffic.

Default values: [`values-single-node-zone.yaml`][helm-values].

[helm-values]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/v1.4.0/helm/ovn-kubernetes/values-single-node-zone.yaml

#### Describe the project's storage requirements, including its use of ephemeral and/or persistent storage.

OVN-Kubernetes needs no persistent volumes:
- **Source of truth:** All configuration lives in the Kubernetes API
  and is stored in the cluster's etcd. OVN-Kubernetes never writes to
  etcd directly.
- **OVN databases:** Each node's NB and SB databases
  (`ovnnb_db.db` and `ovnsb_db.db`) are files on that node's local
  disk, in the host directory `/var/lib/openvswitch` (mounted into
  the database containers).
  They are a derived copy of Kubernetes state. On restart,
  `ovnkube-controller` reconciles them against the Kubernetes API,
  so losing them does not lose any configuration.
- **Logs:** Written to host directories on each node:
  - `/var/log/ovn-kubernetes`: OVN-Kubernetes logs
    (`ovnkube-controller-with-node.log` on nodes and
    `ovnkube-cluster-manager.log` on the control plane). OVN-Kubernetes
    rotates these itself (100 MB per file, 5 backups and 5 days by
    default, configurable through Helm values).
  - `/var/log/openvswitch`: OVN daemon logs (`ovsdb-server-nb.log`,
    `ovsdb-server-sb.log`, `ovn-northd.log` and `ovn-controller.log`)
    and, when OVS runs in the `ovs-node` DaemonSet, OVS logs. The
    project does not rotate these, so host log rotation (for example
    logrotate) should cover this directory.
  - `ovnkube-identity` logs to its container output only.

#### Please outline the project's API Design:

##### Describe the project's API topology and conventions

OVN-Kubernetes extends Kubernetes with CRDs under the `k8s.ovn.org`
API group, and it also implements upstream community APIs
(AdminNetworkPolicy, BaselineAdminNetworkPolicy,
NetworkAttachmentDefinition, MultiNetworkPolicy, IPAMClaims).

Conventions:
- CRDs follow standard Kubernetes API conventions: `spec` for
  desired state, `status` with conditions for observed state, and
  labels and selectors for targeting pods, namespaces and nodes.
- Scope follows the persona: cluster-wide policy and infrastructure
  APIs are cluster-scoped (for example ClusterUserDefinedNetwork,
  EgressIP, RouteAdvertisements), and tenant-facing APIs are
  namespaced (for example UserDefinedNetwork, EgressFirewall,
  EgressService).
- Validation runs in the API server through OpenAPI schemas and
  CEL rules (`x-kubernetes-validations`, more than 100 rules across
  the CRDs). ValidatingAdmissionPolicies and the `ovnkube-identity`
  webhooks protect OVN-Kubernetes annotations.

CRDs and their API versions:

| CRD | Version |
|-----|---------|
| `UserDefinedNetwork` / `ClusterUserDefinedNetwork` | `v1` |
| `EgressIP` | `v1` |
| `EgressFirewall` | `v1` |
| `EgressService` | `v1` |
| `EgressQoS` | `v1` |
| `AdminPolicyBasedExternalRoute` | `v1` |
| `RouteAdvertisements` | `v1` |
| `ClusterNetworkConnect` | `v1` |
| `VTEP` | `v1` |
| `NetworkQoS` | `v1alpha1` |
| `Uplink` / `UplinkState` | `v1alpha1` |

API reference documentation:
[API Reference Guide](https://ovn-kubernetes.io/1.4/api-reference/)

##### Describe the project defaults

Defaults from the Helm chart
([`values-single-node-zone.yaml`][helm-values]):

**Deployment**
- **Architecture:** Each node is its own OVN zone, with local NB/SB
  databases and `ovn-northd` (the single-node-zone chart).
- **Control plane replicas:** 1 (`ovnkube-control-plane`).
- **OVS:** The `ovs-node` DaemonSet is deployed. Disable it when OVS
  runs on the host.
- **Node identity:** Enabled (`enableOvnKubeIdentity: true`).
- **Unprivileged mode:** Disabled (`unprivilegedMode: false`), so
  the `ovnkube-controller` container runs privileged. When enabled,
  it runs with only `NET_ADMIN`, and the CNI plugin performs pod
  interface setup on the host.

**Networking**
- **Gateway mode:** Shared (`gatewayMode: shared`), where
  north-south traffic is handled inside OVN/OVS. Local gateway mode
  is the alternative.
- **Pod network:** `10.244.0.0/16`, with a `/24` per node.
- **Service network:** `10.96.0.0/16`.
- **MTU:** 1400.
- **Encapsulation:** Geneve on UDP port 6081.
- **Internal subnets:** Join `100.64.0.0/16` / `fd98::/64`,
  masquerade `169.254.0.0/17` / `fd69::/112`, transit
  `100.88.0.0/16` / `fd97::/64`. These must not overlap with
  adopter networks.
- **Encryption:** IPsec off, TLS for the EgressIP health-check
  channel off (`enableSsl: false`).

**Features enabled by default**
- EgressIP, EgressFirewall, EgressService, EgressQoS
- External gateway routing (AdminPolicyBasedExternalRoute)
- Persistent IPs for VMs (IPAMClaims)
- Service templates and the OVN logical flow cache

**Features disabled by default** (opt in through Helm values)
- User Defined Networks and multi-networking
  (`enableNetworkSegmentation`, `enableMultiNetwork`)
- AdminNetworkPolicy (`enableAdminNetworkPolicy`)
- ClusterNetworkConnect, Uplink, preconfigured UDN addresses
- NetworkQoS, multicast, hybrid overlay
- Route advertisements, EVPN, no-overlay
- EgressFirewall DNS name resolution
- IPsec, EgressIP health-check TLS

**Other**
- **Logging:** Log level 4 for OVN-Kubernetes components. Their log
  files are rotated at 100 MB per file, with 5 backups kept for 5
  days. OVN daemon logs are not rotated by the project.
- **Monitoring:** Prometheus ServiceMonitors and PrometheusRules
  are off by default (`monitoring.enableServiceMonitor`,
  `monitoring.enablePrometheusRule`).

##### Outline any additional configurations from default to make reasonable use of the project

The defaults give a working cluster network with Services,
NetworkPolicy and the egress features. Adopters typically change:
- **Cluster-specific settings:** `k8sAPIServer`, `podNetwork`,
  `serviceNetwork` and `mtu` to match the cluster and underlay
  network. The internal join, masquerade and transit subnets if they
  overlap with existing networks.
- **Image:** Set `global.image.repository` and `global.image.tag`
  to the OVN-Kubernetes image to deploy, for example an image
  mirrored to a private registry.
- **OVS placement:** Disable the `ovs-node` subchart when OVS runs
  on the host.
- **Control plane HA:** Raise `ovnkube-control-plane` replicas on
  clusters with multiple control-plane nodes.
- **Gateway mode:** Set `gatewayMode: local` to route north-south
  traffic through the host's networking stack.
- **Multi-tenancy:** Enable `enableNetworkSegmentation` and
  `enableMultiNetwork` to use User Defined Networks, and
  `enableAdminNetworkPolicy` for cluster-wide policy.
- **BGP:** Enable `enableRouteAdvertisements` (and optionally
  `enableEVPN` or `enableNoOverlay`), and deploy FRR-k8s alongside
  OVN-Kubernetes.
- **Security hardening:** Enable `enableIpsec` for encryption
  between nodes, and `enableSsl` for TLS on the EgressIP
  health-check channel.
- **Monitoring:** Enable `monitoring.enableServiceMonitor` and
  `monitoring.enablePrometheusRule` when the Prometheus Operator is
  installed.
- **Hardware offload:** Use the DPU values file and subcharts on
  supported hardware. See [Hardware Acceleration][hw-doc].

##### Describe any new or changed API types and calls - including to cloud providers - that will result from this project being enabled and used

Enabling OVN-Kubernetes adds:
- The `k8s.ovn.org` CRDs listed above. Feature-gated CRDs only take
  effect when their feature is enabled.
- Validating admission webhooks (from `ovnkube-identity`) and
  ValidatingAdmissionPolicies that protect OVN-Kubernetes node and
  pod annotations.
- Implementations of upstream APIs whose CRDs are installed
  separately: AdminNetworkPolicy and BaselineAdminNetworkPolicy,
  NetworkAttachmentDefinition, MultiNetworkPolicy and IPAMClaims.

OVN-Kubernetes makes no cloud provider API calls. It replaces
kube-proxy, so existing Service semantics are implemented with OVN
load balancers rather than iptables or nftables rules from
kube-proxy. Existing Kubernetes APIs are not changed.

##### Describe compatibility of any new or changed APIs with API servers, including the Kubernetes API server

- All OVN-Kubernetes APIs are standard CustomResourceDefinitions
  served by the Kubernetes API server. The project does not modify
  or aggregate any core Kubernetes APIs.
- Each release is built against the Kubernetes client libraries
  for the Kubernetes version it targets, and CI runs every pull
  request against that Kubernetes version.
- Releases are timed to follow upstream Kubernetes releases, so
  each OVN-Kubernetes release supports a recent Kubernetes version.
  See [External requirements][req-doc] for the Kubernetes, OVN,
  Multus and CNI spec versions tested with each release.

##### Describe versioning of any new or changed APIs, including how breaking changes are handled

- CRDs are versioned following Kubernetes conventions. New APIs
  start as `v1alpha1` behind a feature flag that is off by default
  (for example NetworkQoS and Uplink). Mature APIs are served at
  `v1`.
- Alpha APIs may change between releases, as is usual in Kubernetes.
- `v1` APIs evolve by adding optional fields, so existing objects
  stay valid. No API has needed more than one served version yet,
  so the project does not ship conversion webhooks. A breaking
  change would follow the Kubernetes API deprecation approach: a
  new API version served alongside the old one, with a deprecation
  period and release notes.
- Significant API changes go through the OKEP process, which
  records the API design, version skew and backwards compatibility.

##### Describe the project's release processes, including major, minor and patch releases.

The [Release Guide][rel-doc] and [Maintenance Guide][maint-doc]
define the process:
- **Feature releases (`1.x.0`):** Three per year, timed roughly
  three months after each upstream Kubernetes release so that the
  new Kubernetes version can be adopted first. Each one is preceded
  by alpha and beta pre-releases.
- **Release branches:** A `release-1.x` branch is cut when the
  release PR merges, and CI is added for it.
- **Patch releases (`1.x.y`):** Fixes are backported to the
  supported release branches as they merge (requested with the
  `needs-backport` label). Patch releases are cut case by case, at
  the maintainers' discretion, based on the backported fixes and on
  demand from end users, rather than on a fixed schedule. CVE fixes
  may lead to more frequent patch releases.
- **Support window:** Two releases are actively maintained at a
  time.
- **Release notes:** Every PR must include a `release-note` block,
  which is checked automatically. These feed the GitHub release
  notes.
- **Major version:** The project is in the `1.x` series. In the
  Release Guide, "major release" refers to each `1.x.0` release.

[rel-doc]: https://ovn-kubernetes.io/1.4/developer-guide/release/
[maint-doc]: https://ovn-kubernetes.io/1.4/developer-guide/maintenance/

### Installation

#### Describe how the project is installed and initialized, e.g. a minimal install with a few lines of code or does it require more complex integration and configuration?

A basic installation is a single `helm install`. Most of the work is
preparing a cluster that meets the prerequisites.

**Prerequisites**
- A Kubernetes cluster with **no CNI plugin installed** and
  **kube-proxy disabled**. OVN-Kubernetes provides both.
- Linux nodes with Open vSwitch available, either installed on the
  host (for example from [distribution packages][ubuntu-doc]) or run
  by the chart's `ovs-node` DaemonSet.
- Feature-specific requirements (kernel versions, FRR-k8s, Multus
  and so on) are listed in [External requirements][req-doc].

**Minimal install**

From the chart directory, with the defaults in
`values-single-node-zone.yaml` and the API server address set:

```
helm install ovn-kubernetes . -f values-single-node-zone.yaml \
  --set k8sAPIServer="https://<api-server>:6443"
```

`helm/basic-deploy.sh` wraps this for a cluster reachable through
`KUBECONFIG`. Downstream distributions such as Red Hat OpenShift
install OVN-Kubernetes automatically as their default network
plugin.

**Initialization**

On a fresh install all components are deployed at once, and pod
networking becomes available once all of them are running:
1. `ovnkube-control-plane` allocates cluster-wide resources such as
   per-node pod subnets.
2. On each node, `ovnkube-node` starts the node's local OVN stack,
   sets up the gateway bridge and management port, and writes the
   CNI configuration to `/etc/cni/net.d`.
3. The kubelet then reports the node as Ready, and pods can be
   scheduled.

Features beyond the defaults (User Defined Networks, BGP and so on)
are enabled through Helm values, see
[project defaults](#describe-the-project-defaults).

**Installation guides**
- [Launching OVN-Kubernetes using Helm][helm-doc] (recommended for
  production)
- [Launching OVN-Kubernetes on Kind][kind-doc] (development and
  testing)
- [Launching OVN-Kubernetes with kubeadm][kubeadm-doc] (a multi-VM
  walkthrough that creates a suitable cluster)
- [Launching OVN-Kubernetes with DPU Acceleration][dpu-doc]
- [Installing OVS and OVN on Ubuntu][ubuntu-doc]

[kubeadm-doc]: https://ovn-kubernetes.io/1.4/installation/INSTALL.KUBEADM/
[ubuntu-doc]: https://ovn-kubernetes.io/1.4/installation/INSTALL.UBUNTU/

#### How does an adopter test and validate the installation?

- **Nodes:** All nodes report `Ready`, which means the OVN-Kubernetes
  CNI configuration has been written on each node.
- **Components:** In the `ovn-kubernetes` namespace, the
  `ovnkube-control-plane`, `ovnkube-node` and `ovnkube-identity`
  pods (and `ovs-node`, if used) are running.
- **Connectivity:** Test pods on different nodes can reach each
  other, and Services (ClusterIP and NodePort) are reachable.
- **Feature status:** OVN-Kubernetes resources report status
  conditions. For example, a UserDefinedNetwork shows whether its
  network was created.
- **Tracing:** `ovnkube-trace` simulates a packet between two pods
  or a pod and a Service, and shows the path through OVN.
- **Metrics:** Prometheus metrics report component health.
- **End-to-end tests:** The project's e2e suite can be run against
  the cluster. See the [Local Testing Guide][test-doc].

[test-doc]: https://ovn-kubernetes.io/1.4/developer-guide/local_testing_guide/

### Security

#### Please provide a link to the project's cloud native [security self assessment](https://security-assessments.openssf.org/self-assessment/getting-started-self-assessment/).

The OVN-Kubernetes security self-assessment, following the OpenSSF
self-assessment template, is in
[security_self_assessment.md](security_self_assessment.md).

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
   - Secure defaults are shipped via Helm chart values, for example
     Node Identity is enabled by default.
   - Installation via Helm follows Kubernetes standard patterns
     and requires no special security configuration beyond the
     defaults.

3. **Selecting insecure configuration is a conscious decision**
   - Disabling Node Identity requires an explicit configuration
     change.
   - New features ship behind feature flags that are off by default
     and must be explicitly enabled.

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
   - Container images are built with multi-stage builds, so build
     tools are not shipped in the runtime image.
   - Privileges are limited to what each container needs. Most
     `ovnkube-node` containers run with a single added capability
     (`NET_ADMIN` or `SYS_NICE`), and `ovnkube-control-plane` and
     `ovnkube-identity` add no capabilities. The `ovnkube-controller`
     container is privileged by default because it configures pod
     network interfaces on the host. The optional **unprivileged
     mode** (`unprivilegedMode`) removes that: the container runs with
     only `NET_ADMIN`, the pod no longer uses the host PID namespace,
     and pod interface setup moves into the CNI plugin, which runs on
     the host.
   - Per-node certificates have short lifetimes (10 minutes by
     default) to limit exposure from compromised credentials.

8. **Security limitations of a system are explainable**
   - Architecture and security features are publicly documented
     at [ovn-kubernetes.io](https://ovn-kubernetes.io).
   - The Node Identity feature documents the threat model and
     the validating webhook's scope.

##### How do you recommend users alter security defaults in order to "loosen" the security of the project? Please link to any documentation the project has written concerning these use cases.

OVN-Kubernetes ships with the stricter setting as the default for
each of the options below. Relaxing one is an explicit configuration
change, and the project recommends it only for the use case named.

- **Node identity:** Enabled by default. Disabling it
  (`enableOvnKubeIdentity: false`) makes every `ovnkube-node` use a
  shared service account, so one compromised node can modify the
  objects of other nodes. Recommended only for development clusters.
  See [Node Identity][ni-doc].
- **Isolation between advertised networks:** User defined networks
  advertised over BGP stay isolated from each other by default
  (`advertisedUDNIsolationMode: strict`). `loose` allows traffic
  between them when the provider network routes it back into the
  cluster, for environments where that routing is controlled outside
  the cluster. See [Route Advertisements][ra-doc].
- **Reaching a primary UDN pod from the default network:** Pods on a
  primary user defined network do not accept default-network traffic.
  The pod annotation `k8s.ovn.org/open-default-ports` opens specific
  ports, for example for health probes. See
  [User Defined Networks][udn-doc].
- **Connecting isolated networks:** User defined networks are isolated
  from each other. A cluster administrator can connect selected
  networks with a `ClusterNetworkConnect` object, for full pod-to-pod
  access or for services only. See
  [ClusterNetworkConnect][cnc-doc].
- **Port security without IPAM:** OVN port security prevents MAC and
  IP spoofing. On a secondary network defined without subnets,
  OVN-Kubernetes does not manage pod IPs, so only MAC spoofing is
  prevented. See [Multi-homing][mh-doc].
- **ICMP and NetworkPolicy:** By default ICMP is subject to
  NetworkPolicy like any other traffic. `allowICMPNetworkPolicy: true`
  lets ICMP and ICMPv6 bypass default-deny rules, for clusters that
  rely on ICMP for path MTU discovery or diagnostics.
- **TLS settings:** The metrics server and the identity webhook
  default to TLS 1.2 as the minimum version. `--tls-min-version` and
  `--tls-cipher-suites` can lower it for clients that need it.

Each option is documented where it belongs: the feature-specific
ones in their feature pages linked above, and the ICMP and TLS
options in the [Helm chart values][helm-values] and the command-line
help of the components.

#### Security Hygiene

##### Please describe the frameworks, practices and procedures the project uses to maintain the basic health and security of the project.

- **Dependency management:** All Go dependencies are pinned in
  `go.mod`/`go.sum` and vendored, and CI verifies the vendor tree.
  [Dependabot](https://docs.github.com/en/code-security/dependabot)
  scans the dependencies against the GitHub Advisory Database, raises
  alerts and opens pull requests that update the vulnerable ones.
  Maintainers review these pull requests or apply the fix in their
  own.
- **Code scanning:** GitHub code scanning with
  [CodeQL](https://docs.github.com/en/code-security/code-scanning)
  analyzes the Go code, the Python scripts and the GitHub Actions
  workflows. Findings are raised as alerts in the repository's
  security tab, where maintainers triage them.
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

[contrib-md]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/v1.4.0/CONTRIBUTING.md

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

Container privileges, per workload:
- **`ovnkube-node`:** the NB and SB databases and the OVS metrics
  exporter add only `NET_ADMIN`. `ovn-northd` and `ovn-controller`
  add only `SYS_NICE`. `ovnkube-controller` is privileged by default
  because it creates and configures pod network interfaces in other
  network namespaces on the host. With `unprivilegedMode`, it runs
  with only `NET_ADMIN` and without the host PID namespace, and the
  CNI plugin performs pod interface setup on the host instead.
- **`ovnkube-control-plane` and `ovnkube-identity`:** no added
  capabilities.
- **Optional components:** `ovs-node` (OVS run in a container) and
  `ovn-ipsec` are privileged, because they run OVS and IPsec daemons
  that manage the host's datapath and keys.

All OVN-Kubernetes pods use host networking, because they configure
the node's network.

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
- **Dependabot:** Automated vulnerability scanning of dependencies,
  with pull requests opened for the vulnerable ones. Maintainers
  review and merge the fixes.
- **Code scanning:** CodeQL static analysis of the Go code, Python
  scripts and GitHub Actions workflows, with findings tracked as
  code scanning alerts.
- **Container images:** Built and published to the GitHub Container
  Registry by a [GitHub Actions workflow][image-workflow] on every
  push to `master` and the release branches. Images built from
  `master`, and from releases cut after v1.4.0, carry two
  attestations generated by BuildKit and stored next to the image:
  - an **SBOM** in SPDX format, listing the OS packages (including
    OVN and Open vSwitch) and the Go modules of every binary in the
    image;
  - **SLSA provenance**, recording the source repository and commit,
    the build parameters and the workflow run that built the image.

  Both can be read with
  `docker buildx imagetools inspect <image> --format '{{ json .SBOM }}'`
  (or `.Provenance`). The attestations are not cryptographically
  signed yet. Signing them is a planned improvement.
- **Code review:** All changes require peer review before merging.
  AI-generated contributions must be disclosed per the
  [AI Guidelines][ai-guide].

[ai-guide]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/v1.4.0/CONTRIBUTING.md#ai-guidelines
[image-workflow]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/.github/workflows/docker.yml

## Day 1 - Installation and Deployment Phase

### Project Installation and Configuration

#### Describe what project installation and configuration look like.

Day 0 describes what installation requires. This section describes
how OVN-Kubernetes is installed, configured and changed in a running
cluster.

**Installation**
- Installation uses the Helm chart, with
  `values-single-node-zone.yaml` for standard clusters, or
  `values-single-node-zone-dpu.yaml` and the DPU host subchart for
  DPU deployments. See [Helm doc][helm-doc].
- Adopters set the cluster-specific values (`k8sAPIServer`,
  `podNetwork`, `serviceNetwork`, `mtu`), pin `global.image.tag` to
  the release image, and choose which subcharts to deploy (for
  example `ovs-node` or `ovn-ipsec`) through `tags`.

**Configuration happens at two levels**
1. **Install-time configuration (Helm values):** These cover the
   gateway mode, subnets, MTU, encapsulation, which features are
   enabled, logging and security options. The chart renders them
   into the `ovnkube-config` ConfigMap and component arguments.
   Changing them means a `helm upgrade`, which restarts the
   OVN-Kubernetes pods. All options are documented in the
   [chart values reference][chart-readme] and the
   [Configuration Guide][config-doc].
2. **Runtime configuration (Kubernetes APIs):** Once a feature is
   enabled, users configure it by creating and updating Kubernetes
   resources, for example UserDefinedNetworks, EgressIPs,
   EgressFirewalls, NetworkPolicies or RouteAdvertisements. These
   changes take effect without restarting anything.

**Upgrades**

Upgrades use `helm upgrade` to the next release, while workloads
keep running. Components are rolled in a fixed order:
`ovnkube-identity` first, then `ovnkube-node` on every node, then
`ovnkube-control-plane`. See
[Rollout, Upgrade and Rollback Planning](#rollout-upgrade-and-rollback-planning)
and the [Upgrades][upgrade-doc] design doc.

[config-doc]: https://ovn-kubernetes.io/1.4/getting-started/configuration/
[chart-readme]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/v1.4.0/helm/ovn-kubernetes/README.md
[upgrade-doc]: https://ovn-kubernetes.io/master/design/upgrades/
[k8s-skew]: https://kubernetes.io/releases/version-skew-policy/
[kubeadm-recover]: https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/#recovering-from-a-failure-state

### Project Enablement and Rollback

#### How can this project be enabled or disabled in a live cluster? Please describe any downtime required of the control plane or nodes.

OVN-Kubernetes is the cluster's primary network plugin, so the
plugin itself cannot be switched on or off in a running cluster
without disrupting pod networking:
- **Enabling:** Install it when the cluster is created, before
  workloads are deployed. Moving an existing cluster from another
  CNI means draining nodes and recreating pods on the new network.
- **Disabling or removing:** This takes away pod networking. Pods
  must be recreated under another CNI.

Individual features are enabled or disabled in two steps:
1. **Feature flag:** Most features are turned on with a Helm value,
   for example `enableNetworkSegmentation`,
   `enableAdminNetworkPolicy` or `enableRouteAdvertisements`.
   Changing a flag means a `helm upgrade`, which restarts the
   OVN-Kubernetes pods with a rolling update. This does not take down
   the Kubernetes control plane, and existing workload traffic keeps
   flowing while the pods restart.
2. **Use:** Once a feature is enabled, users turn it on for specific
   workloads by creating its resources, for example a
   UserDefinedNetwork or an EgressIP, and turn it off by deleting
   them. No restarts are needed.

Some features are on by default (see
[project defaults](#describe-the-project-defaults)), so they only
need the second step.

#### Describe how enabling the project changes any default behavior of the cluster or running workloads.

OVN-Kubernetes replaces the cluster's networking implementation:
- **Pod networking:** Pods get their IP addresses from
  OVN-Kubernetes IPAM, and their interfaces are attached to OVN
  logical switches.
- **Services:** Services are implemented as OVN load balancers.
  kube-proxy must not run.
- **Network policy:** NetworkPolicy is enforced as OVN ACLs.
- **Node networking:** On each node, OVN-Kubernetes creates a
  gateway bridge on the node's external interface and a management
  port. It enables packet forwarding only on those interfaces and
  does not turn the node into a general router (see
  [Security as a design requirement](#explain-the-design-principles-and-best-practices-the-project-is-following)).
- **Admission control:** It adds validating webhooks and
  ValidatingAdmissionPolicies that protect OVN-Kubernetes annotations
  on Nodes and Pods.

Optional features change behavior only when they are enabled and
used.

#### Describe how the project tests enablement and disablement.

- **Enablement:** Every CI run installs OVN-Kubernetes on a fresh
  Kind cluster (with `contrib/kind.sh`, or with the Helm chart through
  `contrib/kind-helm.sh`) and then runs the e2e suites. CI runs a
  matrix of configurations: shared and local gateway modes, IPv4,
  IPv6 and dual-stack, and feature sets such as User Defined
  Networks, BGP and multicast.
- **Feature enablement and disablement:** E2e tests create, update
  and delete feature resources (for example UDNs, EgressIPs and
  EgressFirewalls) and check that the networking state is set up
  and removed.
- **Changing versions on a live cluster:** The `ovn-upgrade-e2e`
  job upgrades a running cluster with `helm upgrade` and runs e2e
  tests while old and new components run side by side (see
  [upgrade testing](#explain-how-upgrades-and-rollbacks-were-tested-and-how-the-upgrade-downgrade-upgrade-path-was-tested)).

#### How does the project clean up any resources created, including CRDs?

- **Helm uninstall:** `helm uninstall` removes the resources the
  chart created: Deployments, DaemonSets, ConfigMaps, RBAC, webhooks
  and admission policies.
- **CRDs:** The CRDs are installed from the chart's `crds/`
  directory. As with all Helm charts, `helm uninstall` does not
  delete them, which protects custom resources from accidental loss.
  The CRDs, and the custom resources they hold, must be cleaned up
  manually, for example with `kubectl delete crd` for each
  `k8s.ovn.org` CRD.
- **Custom resources:** Deleting a resource such as an EgressIP or a
  UserDefinedNetwork removes the OVN and host configuration that was
  created for it. UserDefinedNetworks carry a finalizer
  (`k8s.ovn.org/user-defined-network-protection`) so that a network
  cannot be deleted while pods are still using it.
- **Node state:** OVS bridges, flows and host networking changes
  made by OVN-Kubernetes are not removed automatically on uninstall.
  The OVN-Kubernetes image provides a node cleanup mode
  (`ovnkube --cleanup-node`, run through the image's
  `cleanup-ovn-node` entrypoint) that removes this state from a
  node.

### Rollout, Upgrade and Rollback Planning

#### How does the project intend to provide and maintain compatibility with infrastructure and orchestration management tools like Kubernetes and with what frequency?

- **Release timing:** There are three feature releases a year, each
  cut about three months after an upstream Kubernetes release, so
  that the new Kubernetes version can be adopted first (see the
  [Release Guide][rel-doc]).
- **Dependency tracking:** Each release updates the Kubernetes
  client libraries and the other dependencies. Between releases, maintainers update dependencies
  as needed, and Dependabot opens pull requests for vulnerable ones.
- **Pinned Kubernetes version per release:** Each release supports
  and tests one pinned Kubernetes version. CI on each branch runs
  every pull request on Kind clusters against that version
  (`K8S_VERSION` in the CI workflow), and release branches keep
  testing their pinned version for as long as they are supported.
- **Published versions:** [External requirements][req-doc] lists
  the Kubernetes, OVN, Multus and CNI spec versions for each release.
- **Support window:** Two releases are supported at a time. Fixes
  are backported to both, and maintainers cut patch releases when
  needed (see the [Maintenance Guide][maint-doc]).

#### Describe how the project handles rollback procedures.

The [Upgrades][upgrade-doc] design doc defines the supported model:
- **Upgrades go forward, one release at a time:** Only upgrades
  from release N to N+1 are supported. Patch releases within a
  release may be skipped.
- **Downgrades and rollbacks are not supported:** Once any
  component of release N+1 has run, the cluster is considered to be
  on N+1. The new code may have converted state (OVN database objects,
  or annotations on Nodes, Pods and NetworkAttachmentDefinitions)
  into a form that release N does not understand. `helm rollback`
  to the previous release is therefore not a supported recovery
  path.
- **A failed upgrade is fixed forward:** Fix the cause, for example
  with a configuration change or a patch release, and then complete
  the upgrade.
- **This mirrors Kubernetes:** Kubernetes does not support skipping
  minor versions ([version skew policy][k8s-skew]) and documents no
  downgrade procedure. Its kubeadm guide recovers a failed upgrade
  by running the upgrade again until the cluster reaches the desired
  state ([recovering from a failure state][kubeadm-recover]), which
  is also fixing forward.
- **The rollout can be paused:** `ovnkube-node` is a DaemonSet that
  rolls node by node, governed by `maxUnavailable`, and upgraded and
  not-yet-upgraded nodes can run side by side for hours or days. If
  problems appear, operators can pause the rollout, investigate on
  the upgraded nodes, and continue once the issue is fixed.

#### How can a rollout or rollback fail? Describe any impact to already running workloads.

Rollbacks are not supported (see above), so this covers how an
upgrade rollout can fail. The [Upgrades][upgrade-doc] design doc
describes the upgrade model and the rules changes must follow to be
upgrade-safe.

- **Wrong component order:** The supported order is
  `ovnkube-identity`, then `ovnkube-node` on every node, then
  `ovnkube-control-plane`. If `ovnkube-node` is upgraded before
  `ovnkube-identity`, the old admission webhooks reject new
  annotations that the new `ovnkube-node` writes. That node's startup
  sync then fails and retries until `ovnkube-identity` is upgraded.
  `ovnkube-identity` rolls out in seconds (`maxSurge: 100%`,
  `maxUnavailable: 0`), and Helm and Red Hat OpenShift's network
  operator rely on that timing rather than enforcing the order, so
  this can show up as temporary `ovnkube-node` failures early in an
  upgrade.
- **Skipping a release:** Upgrading from N to N+2 skips state
  migrations that N+1 performs, and is not supported.
- **Component failures during the rollout:** An `ovnkube-node` pod
  that fails to start on the new release affects only its own node,
  because each node owns its own OVN state.
- **Impact on running workloads:** A failed or stalled rollout
  should not affect running workloads. The upgrade model requires
  existing workload connections to keep working throughout the
  upgrade, however long it takes. While `ovnkube-node` restarts or
  fails on a node, OVS keeps forwarding existing traffic with its
  installed flows.
- **Impact on new changes:** New changes made in the cluster may not
  be applied on a node until its `ovnkube-node` is running and
  healthy again. For example, new pods on that node wait for
  networking, and new or changed NetworkPolicies, Services or
  EgressIPs are not programmed there yet. A stuck
  `ovnkube-control-plane` similarly delays cluster-wide allocation,
  such as subnets for new nodes.
- **Traffic-affecting migrations:** Upgrade changes that would affect
  traffic in existing topology are deferred until a node has no
  workloads, for example after it is drained for a reboot. Such
  changes must be documented in an OKEP.

#### Describe any specific metrics that should inform a rollback.

Rollback is not supported (see above), so these signals tell an
operator to **pause** a rollout and investigate before upgrading
more nodes:
- `ovnkube-node` pods on upgraded nodes not becoming Ready, or
  restarting repeatedly.
- New pods on upgraded nodes stuck in `ContainerCreating` because
  of CNI errors.
- A sharp increase in
  `ovnkube_controller_network_programming_duration_seconds` and
  `ovnkube_controller_network_programming_ovn_duration_seconds`, which
  measure how long changes take to reach OVN (see
  [Metrics][met-doc]).
- Admission webhook rejections or OVN database connection errors in
  OVN-Kubernetes component logs.
- Failing connectivity checks between pods on upgraded and
  not-yet-upgraded nodes.

#### Explain how upgrades and rollbacks were tested and how the upgrade->downgrade->upgrade path was tested.

**Upgrades** are tested on every pull request by the
`ovn-upgrade-e2e` CI job, once per gateway mode, on a Kind cluster
installed with the Helm chart:
1. A cluster is installed from the PR's base branch, with User
   Defined Networks, ClusterNetworkConnect, multicast and MetalLB
   enabled.
2. **Stage `nodes-first`:** The `ovnkube-control-plane` Deployment
   is paused, and `helm upgrade` is run with the PR's image.
   `ovnkube-identity` and most nodes move to the new code, one worker
   node is deliberately kept on the old code, and the control plane
   stays on the old release.
3. The e2e suites run against this mixed cluster: conformance, a
   User Defined Network subset, and a control-plane subset (egress
   IP, egress firewall, services, network policy). This covers both
   version skews that exist during a real upgrade.
4. **Stage `control-plane-last`:** The held-back node and then the
   control plane are upgraded, completing the rollout in the
   supported order.

See [Testing the upgrade order][upgrade-test-doc] for details.

**Downgrades and rollbacks** are not supported, so the
upgrade→downgrade→upgrade path is not tested. Changes are instead
reviewed for upgrade safety using the checklist in the
[Upgrades][upgrade-doc] doc. Downstream distributions such as Red
Hat OpenShift also test upgrades of OVN-Kubernetes as part of their
own release process.

[upgrade-test-doc]: https://ovn-kubernetes.io/master/design/upgrades/#testing-the-upgrade-order

#### Explain how the project informs users of deprecations and removals of features and APIs.

- **Release notes:** Every pull request must include a
  `release-note` block, which is checked automatically. Deprecations
  and removals of flags, APIs and behavior must be called out there,
  and these notes make up the GitHub release notes for each release.
- **Deprecation period:** Deprecated flags are marked as deprecated
  in their help text before they are removed. For example,
  "DEPRECATED; no longer used and ignored. Will be removed in 2
  releases."
- **Tightening API validation safely:** When CRD validation is made
  stricter, the project relies on Kubernetes
  [CRD validation ratcheting][ratcheting]. Existing objects that
  violate a new rule keep working and can still be updated, as long
  as the update doesn't change the invalid fields. Only new objects,
  and changes to those fields, must meet the new rule. For example,
  [ovn-kubernetes#7124][efw-ratchet] replaced EgressFirewall's loose
  `action` and `protocol` regexes with enums, and added a CRD
  integration test that checks existing EgressFirewalls still accept
  status updates.
- **Design records:** Changes that remove or replace behavior go
  through an OKEP. The OKEP template has dedicated sections for
  backwards compatibility and version skew.
- **Communication:** Changes are discussed on the
  [developer mailing list][ml], in community meetings and on Slack.

[ml]: https://groups.google.com/g/ovn-kubernetes
[ratcheting]: https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#validation-ratcheting
[efw-ratchet]: https://github.com/ovn-kubernetes/ovn-kubernetes/pull/7124

#### Explain how the project permits utilization of alpha and beta capabilities as part of a rollout.

- **Feature flags:** New features ship behind configuration flags
  (Helm `enable*` values, mapped to `ovnkube` command-line options)
  and are off by default until they are considered mature. Adopters
  opt in per cluster, for example with `enableNetworkQos` or
  `enableUplink`.
- **Alpha APIs:** New CRDs start at `v1alpha1` and only take effect
  when their feature flag is enabled, for example NetworkQoS and
  Uplink.
- **During a rollout:** Feature flags are enabled with a
  `helm upgrade`, like any other configuration change, after the
  cluster has been upgraded to a release that contains the feature.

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
- `ovnkube_controller_network_programming_duration_seconds` — Time to
  apply network configuration.
- `ovnkube_controller_network_programming_ovn_duration_seconds` — Time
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
- **Storage:** No persistent volumes. OVN-Kubernetes uses host-side
  storage on each node: the node's OVN NB and SB database files (a
  host directory `/var/lib/openvswitch`), which grow with the number
  of OVN objects on that node, and log files under
  `/var/log/ovn-kubernetes` (rotated by OVN-Kubernetes) and
  `/var/log/openvswitch` (OVN daemon logs, left to host log rotation).
  See
  [storage requirements](#describe-the-projects-storage-requirements-including-its-use-of-ephemeral-andor-persistent-storage).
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

The project runs load tests in CI with
[kube-burner](https://kube-burner.github.io/kube-burner/), through
the `performance-test` workflow. The workloads and tooling are
described in the [performance tooling README][perf-readme].

**When it runs**
- On every pull request to `master` that changes code.
- Daily at 06:00 UTC on `master`. The most recent successful daily
  run is the baseline that pull requests are compared against.
- On demand.

Each run uses a Kind cluster on a dedicated 32 vCPU / 128 GB runner.

**Workloads**
- **`kubelet-density-cni`:** each iteration creates a namespace with
  a web server, a Service and a client that connects to it, up to 800
  iterations. Churn deletes and recreates 10% of the objects over 10
  cycles. API requests are capped at 20 QPS to suit the Kind cluster.
- **UDN and CUDN density:** Layer2 and Layer3 User Defined Networks
  with pods, Services and NetworkPolicies, run at 150 to 750
  iterations. They run both with and without dynamic UDN node
  allocation.

**What is measured**
- Pod ready latency (the main indicator), as average, maximum and
  minimum.
- CPU and memory use of every OVN-Kubernetes container during the
  workload.

**Results**
- Each pull request gets a comment with a report per workload that
  shows the current values, the daily baseline and the percentage
  change, so regressions are visible before merge. See an
  [example report][perf-example].
- The raw kube-burner metrics are indexed into an OpenSearch
  datastore, so trends can be tracked across runs.
- Related scale work, such as reducing per-network overhead for User
  Defined Networks, is described in
  [Scaling User Defined Networks][blog-udn-scale].
- Downstream distributions such as Red Hat OpenShift also run their
  own large-scale tests of OVN-Kubernetes.

[perf-readme]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/v1.4.0/contrib/perf/README.md
[perf-example]: https://github.com/ovn-kubernetes/ovn-kubernetes/pull/7503#issuecomment-7573178235
[blog-udn-scale]: https://ovn-kubernetes.io/master/blog/2026/09/01/scaling-user-defined-networks/

#### Describe the recommended limits of users, requests, system resources, etc. and how they were obtained.

TBD — Formal recommended limits have not yet been published
upstream. This information is available for downstream distributions
and should be upstreamed.

#### Describe which resilience pattern the project uses and how, including the circuit breaker pattern.

- **Level-driven controllers:** OVN-Kubernetes controllers are
  level-driven. They watch Kubernetes objects through client-go
  informers and reconcile the desired state with the actual OVN
  database and host state, rather than relying on replaying
  individual events, so a missed or failed update is corrected on
  the next pass.
- **Retry with backoff:** Work items go through rate-limited queues
  with exponential backoff (from 5 ms up to 1 minute). The object
  retry framework re-queues failed adds, updates and deletes every
  30 seconds, and reports an object as failed after 15 attempts.
- **Per-node isolation:** The zone-per-node architecture isolates
  failures to individual nodes. A database crash on one node
  does not affect other nodes.
- **DaemonSet restart:** Kubernetes automatically restarts failed
  `ovnkube-node` and `ovs-node` pods.

### Observability Requirements

#### Describe the signals the project is using or producing, including logs, metrics, profiles and traces. Please include supported formats, recommended configurations and data storage.

- **Metrics:** Prometheus-compatible metrics. See
  [Metrics][met-doc] for the full list and descriptions.
- **Logs:** Structured logging with configurable levels. See
  [Logging](https://ovn-kubernetes.io/1.4/troubleshooting/logging/).
- **Network observability samples:** OVN sampling generates samples
  with policy metadata when specific OVS flows match. The
  `ovnkube-observ` binary prints them to stdout or writes them to a
  file, showing which NetworkPolicy or
  (Baseline)AdminNetworkPolicy rule allowed or dropped a flow. See
  [OVN Observability][ovn-obs-doc].
- **Profiles:** The OVN-Kubernetes components serve Go `pprof`
  profiles (`/debug/pprof/`) on their metrics port when started with
  `--metrics-enable-pprof`. The container scripts used by the Helm
  chart enable it for `ovnkube-controller`, the node component and
  the cluster manager. Profiles are collected on demand with standard
  Go tooling (for example `go tool pprof`) and are not stored by the
  project. The metrics port listens on the node IP by default
  (`global.metricsIp` overrides it), and can serve TLS when
  `--node-server-cert` and `--node-server-privkey` are set.
- **Traces:** Distributed tracing is not available yet. It is
  proposed in [OKEP-6534][okep-tracing] (under review), with an
  [implementation PR][tracing-impl] in progress. The proposal adds
  opt-in OpenTelemetry tracing, exported over OTLP and configured
  through the `ovnkube-config` ConfigMap. Initial coverage is pod
  network setup: pod IP allocation, OVN logical resource programming
  and pod interface configuration. Spans can be linked to the system
  that caused an operation through a W3C `traceparent` annotation on
  Kubernetes objects (`tracing.k8s.io/traceparent` by default). The
  groundwork has merged: `context.Context` is now passed from
  controller event handlers and CNI handlers down to Kubernetes API
  and OVN database calls ([#7006][ctx-1], [#7339][ctx-2]), which gives
  tracing a context to carry spans.

[ovn-obs-doc]: https://ovn-kubernetes.io/1.4/observability/ovn-observability/
[okep-tracing]: https://github.com/ovn-kubernetes/ovn-kubernetes/pull/6554
[tracing-impl]: https://github.com/ovn-kubernetes/ovn-kubernetes/pull/6556
[ctx-1]: https://github.com/ovn-kubernetes/ovn-kubernetes/pull/7006
[ctx-2]: https://github.com/ovn-kubernetes/ovn-kubernetes/pull/7339

#### Describe how the project captures audit logging.

OVN-Kubernetes relies on Kubernetes audit logging for API-level
audit trails. Changes to CRDs and other Kubernetes resources are
captured by the Kubernetes API server's audit logging mechanism.

OVN-level audit logging (logging of ACL hits) is available via
OVN's built-in ACL logging feature, configurable per network
policy.

#### Describe any dashboards the project uses or implements as well as any dashboard requirements.

- **SDN dashboards (Helm chart):** The project ships pre-built
  Grafana dashboards in the [`sdn-dashboard` Helm chart][sdn-chart].
  It covers four areas:
  - OVN host and `ovn-controller`
  - Host OVS
  - The OVN-Kubernetes node agent (`ovnkube-node`)
  - The OVN-Kubernetes cluster manager

  There are variants for clusters with and without DPUs. See
  [SDN Dashboard][sdn-doc].
- **Requirements:** Prometheus (the chart checks for the Prometheus
  Operator's `monitoring.coreos.com/v1` API and fails without it) and
  Grafana with dashboard discovery. The dashboards are delivered as
  ConfigMaps labeled `grafana_dashboard: "1"`, which the Grafana
  sidecar used by kube-prometheus-stack picks up. OVN-Kubernetes
  metrics are scraped through ServiceMonitors, enabled with
  `monitoring.enableServiceMonitor` in the main chart.

[sdn-doc]: https://ovn-kubernetes.io/1.4/observability/sdn-dashboard/
[sdn-chart]: https://github.com/ovn-kubernetes/ovn-kubernetes/tree/v1.4.0/helm/sdn-dashboard

#### Describe how the project surfaces project resource requirements for adopters to monitor cloud and infrastructure costs, e.g. FinOps

OVN-Kubernetes does not currently implement dedicated FinOps
capabilities. Standard Kubernetes resource metrics (CPU, memory
requests/limits) for OVN-Kubernetes pods can be monitored via
Prometheus and used with external cost management tools.

#### Which parameters is the project covering to ensure the health of the application/service and its workloads?

- **Probes:** Probes configured by the Helm chart, per workload:
  - **`ovnkube-node`:** each of its five containers has a
    **readiness** probe (`ovn-kube-util readiness-probe`, initial
    delay 30 s, every 60 s, timeout 30 s). None of them has a
    liveness probe.
    - `nb-ovsdb` / `sb-ovsdb`: the local NB / SB database server
      responds.
    - `ovn-northd`: northd reports an active, standby or paused
      status and is connected to both the NB and SB databases.
    - `ovnkube-controller`: the OVN-Kubernetes CNI configuration is
      in place on the node, and the CNI server responds to the CNI
      `STATUS` verb.
    - `ovn-controller`: connected to the SB database, has processed
      logical flows at least once, and the node's OVS
      (`ovsdb-server` and `ovs-vswitchd`) responds.
  - **`ovs-node`** (optional): a **liveness** probe (`ovs-ctl status`)
    and a **readiness** probe (`ovn-kube-util readiness-probe -t
    ovs-daemons`).
  - **`ovn-ipsec`** (optional): a **liveness** probe (`ipsec status`).
  - **`ovnkube-control-plane`** and **`ovnkube-identity`**: no probes.
    Their health is visible through leader election, logs and
    metrics.

  A failing readiness probe marks the `ovnkube-node` pod as not ready
  but does not restart it. Containers are restarted only if their
  process exits.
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

TBD — Formal SLOs have not yet been defined. This is the same open
item as [how the project defines SLOs and SLIs](#describe-how-the-project-defines-service-level-objectives-slos-and-service-level-indicators-slis),
which lists the metrics that could serve as SLIs.

#### What are the SLIs (Service Level Indicators) an operator can use to determine the health of the service?

- `ovnkube_controller_network_programming_duration_seconds` — Network
  configuration application time.
- `ovnkube_controller_network_programming_ovn_duration_seconds` — OVN
  processing time.
- `ovn_controller_southbound_database_connected` — OVN controller
  database connectivity.
- `ovnkube_resource_retry_failures_total` — Failed resource
  reconciliation retries.
- `ovs_vswitchd_interface_rx_errors_total` /
  `ovs_vswitchd_interface_tx_errors_total` — OVS interface errors.

### Dependencies

#### Describe the specific running services the project depends on in the cluster.

- **Kubernetes control plane:** The API server (backed by etcd) is
  the core dependency for watching and updating cluster state.
- **Open vSwitch (`ovsdb-server` and `ovs-vswitchd`) on every
  node:** OVS is managed by the host, not by OVN-Kubernetes. It is
  installed and upgraded by the host operating system, and
  OVN-Kubernetes connects to it through the host's OVS sockets.
  Alternatively, the Helm chart can run OVS in a container through
  the `ovs-node` DaemonSet. The chart deploys it by default; disable
  it when OVS is managed by the host.
- **OVN components (NB and SB databases, `ovn-northd`,
  `ovn-controller`):** These are shipped in the OVN-Kubernetes image
  and run by OVN-Kubernetes in the `ovnkube-node` DaemonSet on each
  node.

Optional, feature-specific (see
[service dependencies](#define-any-specific-service-dependencies-the-project-relies-on-in-the-cluster)
for the full list):
- **FRR-k8s:** For BGP features (route advertisements, no-overlay
  mode and EVPN).
- **MetalLB or another LoadBalancer provider:** For LoadBalancer
  Service IPs on clusters without a cloud load balancer.
- **Prometheus:** For metrics collection.

#### Describe the project's dependency lifecycle policy.

- **Go dependencies:** Pinned in `go.mod` and `go.sum` and vendored
  in the repository. Maintainers update them, including the
  Kubernetes libraries at each release.
- **OVN/OVS versions:** OVN-Kubernetes tracks OVN/OVS releases and
  bundles specific versions in its container images.
- **Kubernetes client libraries:** Updated to track supported
  Kubernetes versions.
- **Security patches:** Dependabot opens pull requests for
  dependencies with known vulnerabilities. Maintainers merge them or
  apply the update themselves, and backport the
  fixes to supported releases, following the
  [security policy][security-md].

#### How does the project incorporate and consider source composition analysis as part of its development and security hygiene? Describe how this source composition analysis (SCA) is tracked.

- **Dependency inventory:** All Go dependencies are pinned in
  `go.mod`/`go.sum` and vendored in the repository. CI fails a pull
  request if the vendor tree does not match `go.mod`
  (`make verify-go-mod-vendor`).
- **License composition:** The `LICENSES/` directory holds the
  license text of every third-party Go module, generated from the
  module graph. CI fails a pull request if it is out of date
  (`make verify-third-party-licenses`). A separate workflow checks
  license headers on source files, and the README shows the
  project's FOSSA license scan status.
- **Vulnerability scanning:** GitHub Dependabot scans the Go module
  graph against the GitHub Advisory Database and opens a pull request
  for each vulnerable dependency.
- **Code scanning:** GitHub code scanning with CodeQL analyzes the
  project's own Go code, Python scripts and GitHub Actions workflows.
- **SBOM generation:** Images built from `master`, and from releases
  cut after v1.4.0, have an SPDX SBOM attached as an attestation. It
  is generated at build time from the final image, so it covers the
  OS packages as well as the Go modules compiled into each binary.
  See the
  [secure supply chain item](#describe-how-the-project-is-following-and-implementing-secure-software-supply-chain-best-practices)
  in Day 0 Security.
- **Tracking:** Dependabot and code scanning findings are tracked as
  alerts in the repository's security tab, visible to maintainers.
  Each fix is a pull request, opened by Dependabot or by a
  maintainer, that goes through normal review and CI.

#### Describe how the project implements changes based on source composition analysis (SCA) and the timescale.

Maintainers triage Dependabot alerts and the pull requests it opens.
Vulnerable dependencies are
updated in a pull request on master and backported to supported
release branches (with the `needs-backport` label). Maintainers
cut a patch release immediately when a fix needs to reach users
quickly. Severe
vulnerabilities are handled through the
[security policy][security-md], which targets a fix within 48 hours
of accepting the report. Non-security dependency updates go into
regular releases.

### Troubleshooting

#### How does this project recover if a key component or feature becomes unavailable? e.g Kubernetes API server, etcd, database, leader node, etc.

- **Kubernetes API server unavailability:** Controllers pause
  reconciliation. Existing OVS flows remain active (existing pod
  connectivity preserved). Controllers resume and converge on API
  server recovery.
- **OVN database crash (node-local):** Only the affected node
  is impacted. ovnkube-node restarts and
  repopulates from Kubernetes state. Other nodes are unaffected.
- **OVS daemon crash:** When OVS is managed by the host, the host's
  service manager (for example systemd) restarts it. When it runs in
  the `ovs-node` DaemonSet, Kubernetes restarts the pod. In both
  cases `ovn-controller` reconnects and reprograms the node's flows
  from the OVN databases.
- **ovnkube-control-plane unavailability:** Per-node IPAM and CNI
  continue independently. Cluster-wide operations (subnet
  allocation for new nodes) are delayed until recovery.

See [Troubleshooting](https://ovn-kubernetes.io/1.4/troubleshooting/)
and [Debugging](https://ovn-kubernetes.io/1.4/troubleshooting/debugging/)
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

- **Project license and headers:** The project is licensed under
  Apache License 2.0. Every source file (Go, shell, Python,
  Makefiles and Dockerfiles) must carry the SPDX license header. A CI
  workflow ([skywalking-eyes][license-eye]) checks this on every pull
  request. Vendored code is excluded.
- **Third-party license inventory:** The [`LICENSES/`][licenses-dir]
  directory holds the license text of every third-party Go module,
  generated from the module graph (`make third-party-licenses`). CI
  fails a pull request if it is out of date
  (`make verify-third-party-licenses`).
- **Vendored dependencies:** All Go dependencies are pinned in
  `go.mod`/`go.sum` and vendored under `go-controller/vendor/`, with
  their upstream license and notice files.
- **Distributed images:** Container images include the `LICENSES/`
  directory (see below).
- **License scanning:** The repository is scanned by FOSSA, and its
  status is shown in the README.

[license-eye]: https://github.com/apache/skywalking-eyes
[licenses-dir]: https://github.com/ovn-kubernetes/ovn-kubernetes/tree/v1.4.0/LICENSES

#### Describe how the project ensures alignment with CNCF [recommendations](https://github.com/cncf/foundation/blob/main/policies-guidance/recommendations-for-attribution.md) for attribution notices.

##### How are notices managed for third-party code incorporated directly into the project's source files?

Third-party code is normally consumed as vendored Go modules rather
than copied into project source files. Where code from another
project is copied into the source tree, the file keeps the original
copyright and license notice below the project's SPDX header. For
example, the bitmap allocator taken from Kubernetes keeps its
"Copyright The Kubernetes Authors" Apache 2.0 notice
([`bitmap.go`][bitmap-src]).

[bitmap-src]: https://github.com/ovn-kubernetes/ovn-kubernetes/blob/v1.4.0/go-controller/pkg/allocator/bitmap/bitmap.go

##### How are notices retained for unmodified third-party components included within the project's repository?

Unmodified third-party Go modules are vendored under
`go-controller/vendor/` with their original LICENSE, NOTICE and
attribution files as provided upstream. Their license texts are also
collected into the `LICENSES/` directory, which CI keeps in sync with
the module graph.

##### How are notices for all dependencies obtained at build time included in the project's distributed build artifacts (e.g. compiled binaries, container images)?

- **Container images:** Both the Fedora and Ubuntu images copy the
  `LICENSES/` directory into `/usr/share/licenses/ovn-kubernetes/`
  in the final image. That directory has the license text of every
  third-party Go module compiled into the OVN-Kubernetes binaries.
- **Binaries:** The binaries are built from the vendored module tree,
  so they contain exactly the modules covered by `LICENSES/`.
- **OS packages:** OS packages installed in the images, including
  OVN and OVS, carry their own license files as installed by the
  Fedora or Ubuntu package manager.
- **Machine-readable inventory:** Images built from `master`, and
  from releases cut after v1.4.0, also have an SPDX SBOM attached,
  which lists these components with their versions (see the supply
  chain answer in Day 0 Security). The SBOM does not carry license
  information for most Go modules, so the `LICENSES/` directory
  shipped in the image remains the source for those.

### Security

#### Security Hygiene

##### How is the project executing access control?

Access control within a running cluster (Kubernetes RBAC, node
identity) is described under
[Identity and Access Management](#describe-how-the-project-implements-identity-and-access-management).
Access to the code base is controlled as follows:

- **Two-factor authentication:** Required for every member of the
  `ovn-kubernetes` GitHub organization.
- **Branch protection:** `master` and all `release-*` branches are
  protected:
  - changes land through pull requests that need at least one
    approval, including a review from a Code Owner of the files
    changed. Approvals are dismissed when new commits are pushed;
  - the `DCO` and `Build-PR` status checks must pass before merging;
  - pushing to these branches, and creating branches that match
    them, is limited to the project administrators and the project's
    merge bot, which is a GitHub App.
- **Tiered write access:** The [Governance][gov] document defines
  Members, Area Maintainers (scoped to their area by `CODEOWNERS`)
  and Maintainers, each backed by a GitHub team.
- **Automation:** Merging and reviewer assignment run through a
  GitHub App with its own credentials rather than a personal access
  token.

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
