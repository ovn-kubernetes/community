# OVN-Kubernetes Security Self-Assessment

This self-assessment follows the
[OpenSSF security self-assessment template](https://github.com/ossf/security-assessments/blob/main/guidance/self-assessment/template/self-assessment.md).

## Table of contents

* [Metadata](#metadata)
  * [Security links](#security-links)
* [Overview](#overview)
  * [Background](#background)
  * [Actors](#actors)
  * [Actions](#actions)
  * [Goals](#goals)
  * [Non-goals](#non-goals)
* [Self-assessment use](#self-assessment-use)
* [Security functions and features](#security-functions-and-features)
* [Project compliance](#project-compliance)
* [Secure development practices](#secure-development-practices)
* [Security issue resolution](#security-issue-resolution)
* [Appendix](#appendix)

## Metadata

|||
| -- | -- |
| Assessment Stage | Incomplete (draft, pending review by the OVN-Kubernetes Maintainers) |
| Software | <https://github.com/ovn-kubernetes/ovn-kubernetes> |
| Security Provider | No. OVN-Kubernetes is a Kubernetes network plugin. It enforces network security policy, but its primary function is cluster networking. |
| Languages | Go (primary), shell scripts for container entrypoints, Python for test tooling |
| SBOM | Container images built from `master`, and from releases cut after v1.4.0, have an SPDX SBOM attached as an attestation (see [Development pipeline](#development-pipeline)). Go dependencies are pinned in [`go.mod`](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/v1.4.0/go-controller/go.mod) and vendored, and their licenses are listed in [`LICENSES/`](https://github.com/ovn-kubernetes/ovn-kubernetes/tree/v1.4.0/LICENSES). |

### Security links

| Doc | URL |
| -- | -- |
| Security policy (vulnerability reporting) | [SECURITY.md](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/SECURITY.md) |
| Security Response Team | [GOVERNANCE.md](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/GOVERNANCE.md#security-response-team) |
| Node identity (per-node credentials and admission webhooks) | [Node Identity](https://ovn-kubernetes.io/1.4/features/infrastructure-security-controls/node-identity/) |
| API reference (`k8s.ovn.org` CRDs) | [API Reference](https://ovn-kubernetes.io/1.4/api-reference/) |
| Default configuration | [Helm chart values](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/v1.4.0/helm/ovn-kubernetes/README.md) |
| Configuration options, including packet forwarding | [Configuration Guide](https://ovn-kubernetes.io/1.4/getting-started/configuration/) |
| Network policy features | [NetworkPolicy](https://ovn-kubernetes.io/1.4/features/network-security-controls/network-policy/), [AdminNetworkPolicy](https://ovn-kubernetes.io/1.4/features/network-security-controls/admin-network-policy/), [EgressFirewall](https://ovn-kubernetes.io/1.4/features/network-security-controls/egress-firewall/) |
| Network observability (which policy allowed or dropped a flow) | [OVN Observability](https://ovn-kubernetes.io/1.4/observability/ovn-observability/) |
| General Technical Review | [general_technical_review.md](general_technical_review.md) |
| OpenSSF Best Practices | [Project 10385](https://www.bestpractices.dev/projects/10385) |

## Overview

OVN-Kubernetes is a Kubernetes network plugin (CNI) that implements pod
networking, Services, network policy, multi-networking and egress controls for
containers and KubeVirt virtual machines, built on the OVN control plane and
Open vSwitch data plane.

### Background

Kubernetes defines networking APIs (Pods, Services, NetworkPolicy and others)
but relies on a network plugin to implement them on every node. A network
plugin has privileged access to each node's networking: it creates pod network
interfaces, programs the host's virtual switch, and enforces isolation between
workloads. A flaw in the plugin can therefore break isolation between tenants,
expose workloads to unwanted traffic, or let a compromised node affect others.

OVN-Kubernetes translates Kubernetes objects into OVN logical networking
(logical switches, routers, load balancers and ACLs). OVN compiles these into
OpenFlow rules that Open vSwitch applies on each node. OVN-Kubernetes also adds
its own Kubernetes APIs (CRDs under `k8s.ovn.org`) for features such as User
Defined Networks, EgressIP and EgressFirewall.

### Actors

| Actor | Role | Isolation |
|-------|------|-----------|
| **Kubernetes API server** (external) | Source of truth for all configuration. OVN-Kubernetes components watch it and write status and annotations. | Standard Kubernetes authentication and RBAC. Each OVN-Kubernetes component uses its own identity. |
| **`ovnkube-control-plane`** (cluster manager) | Allocates cluster-wide resources (node subnets, network IDs, transit networks) and publishes them as annotations. | Its own service account with only the RBAC it needs. Never talks to an OVN database. Runs without added Linux capabilities. |
| **`ovnkube-identity`** | Approves per-node certificate requests and runs validating admission webhooks that restrict what nodes can write. | Its own service account. Webhook served over TLS. Runs on control-plane nodes without added capabilities. |
| **`ovnkube-node`** (one per node) | Runs the node's local OVN stack (NB and SB databases, `ovn-northd`, `ovn-controller`), the `ovnkube-controller` that programs OVN from Kubernetes objects, and the CNI server. | Authenticates with a **per-node certificate**, and admission webhooks limit it to its own node's objects. Its OVN databases listen **only on local unix sockets**, so they cannot be reached from other nodes. Containers add only the capabilities they need (see [Security functions](#security-functions-and-features)). |
| **CNI plugin** (`ovn-k8s-cni-overlay`, on each host) | Invoked by the kubelet for pod network setup. Passes requests to the CNI server in `ovnkube-node` over a local unix socket. | Runs on the host, invoked only by the kubelet and container runtime. |
| **Open vSwitch** (on each node) | Data plane: switches and filters packets according to OpenFlow rules programmed by `ovn-controller`. | Usually managed by the host, or run by the optional `ovs-node` DaemonSet, which is privileged. Reached through local sockets on the node. |
| **Workloads** (pods and VMs) | Send and receive traffic. | Network policy, User Defined Network isolation and OVN port security (anti-spoofing of MAC and IP) are enforced in the data plane. Workloads have no access to the OVN databases or OVS. |

The main isolation boundaries are:
- **Between nodes:** each node has its own credentials and its own OVN
  databases, so a compromised node cannot change another node's OVN state or
  impersonate it to the API server.
- **Between workloads:** enforced in Open vSwitch, outside the workload's
  network namespace.
- **Between the control plane and nodes:** the cluster manager has no access
  to OVN databases. Nodes can only write the annotations and objects that the
  admission webhooks allow.

### Actions

**Pod network setup**
1. The kubelet invokes the CNI plugin on the node when a pod is created.
2. The CNI plugin forwards the request to the CNI server in `ovnkube-node` over
   a local unix socket.
3. `ovnkube-controller` allocates the pod's IP addresses and writes them to the
   pod's network annotation. The `ovnkube-identity` pod webhook validates the
   write: a node may only update pods scheduled on that node, the assigned
   addresses must belong to that node's subnet, and the annotation is rejected
   on host-networked pods.
4. `ovnkube-controller` creates the pod's OVN logical switch port with port
   security (allowed MAC and IP addresses) and the ACLs for applicable
   network policies.
5. The CNI server creates the pod's network interface, attaches it to Open
   vSwitch and returns the result to the kubelet.

**Node identity bootstrap**
1. On first start, `ovnkube-node` uses the host's kubeconfig to create a
   CertificateSigningRequest for the user `system:ovn-node:<nodeName>`, as the
   kubelet does for TLS bootstrapping.
2. The CSR controller in `ovnkube-identity` checks the request and approves
   or denies it. It checks that the node name in the request matches the node
   that sent it, that the group is `system:ovn-nodes`, and that the requested
   lifetime does not exceed the maximum allowed. The certificate is signed by the Kubernetes
   `kube-apiserver-client` signer.
3. `ovnkube-node` uses this certificate for all API server requests, and
   requests a new one before it expires (10 minutes by default).

**Node writes to the Kubernetes API**
1. `ovnkube-node` updates annotations on its own Node object (for example its
   gateway and network configuration).
2. The `ovnkube-identity` node webhook allows the request only if it comes
   from that node's identity, changes only annotations, and only changes keys
   on an allowlist. Other changes are rejected.

**Network policy enforcement**
1. A user creates or changes a NetworkPolicy, AdminNetworkPolicy or
   EgressFirewall. CRDs are validated by the API server (OpenAPI schemas and
   CEL rules).
2. `ovnkube-controller` on each node translates it into OVN ACLs in the node's
   local NB database.
3. `ovn-northd` and `ovn-controller` compile the ACLs into OpenFlow rules, which
   Open vSwitch enforces on each packet.

### Goals

- **Workload isolation:** traffic between workloads is allowed or denied as
  specified by Kubernetes NetworkPolicy, AdminNetworkPolicy and
  BaselineAdminNetworkPolicy, and MultiNetworkPolicy on secondary networks.
- **Tenant isolation:** workloads on different User Defined Networks cannot
  reach each other unless an administrator relaxes this explicitly (see
  [Security relevant](#security-relevant) settings and
  ClusterNetworkConnect).
- **Anti-spoofing:** a workload cannot send traffic with a MAC or IP address
  that was not assigned to it.
- **Egress control:** EgressFirewall rules restrict which external
  destinations workloads can reach, and EgressIP gives their traffic a
  predictable source address.
- **Node compromise containment:** a compromised node cannot modify other
  nodes' Kubernetes objects or OVN state.
- **Nodes are not routers:** packet forwarding is enabled only on the
  interfaces OVN-Kubernetes owns, so a node does not forward traffic between
  unrelated interfaces.

### Non-goals

- **Application-layer (L7) security:** OVN-Kubernetes works at L2 to L4. It
  does not inspect or authorize application protocols, and does not provide
  mTLS between workloads.
- **Encryption by default:** traffic between nodes is not encrypted unless
  IPsec is enabled.
- **Protecting a compromised node's own workloads:** an attacker with root on
  a node can affect the networking of pods on that node.
- **Protecting against cluster administrators:** users with cluster-admin
  rights can change any network policy or OVN-Kubernetes configuration.
- **Host security:** securing the node's operating system, Open vSwitch
  installation and physical network is the responsibility of the host
  operator.
- **Denial of service by authorized users:** OVN-Kubernetes does not limit how
  many network objects (policies, networks, Services) an authorized user can
  create. This is governed by Kubernetes RBAC and resource quotas.

## Self-assessment use

This self-assessment is created by the OVN-Kubernetes team to perform an
internal analysis of the project's security. It is not intended to provide a
security audit of OVN-Kubernetes, or function as an independent assessment or
attestation of OVN-Kubernetes's security health.

This document serves to provide OVN-Kubernetes users with an initial
understanding of OVN-Kubernetes's security, where to find existing security
documentation, OVN-Kubernetes plans for security, and general overview of
OVN-Kubernetes security practices, both for development of OVN-Kubernetes as
well as security of OVN-Kubernetes.

This document provides readers with an initial understanding of
OVN-Kubernetes to assist in a joint-assessment, necessary for projects under
incubation. Taken together, this document and the joint-assessment serve as a
cornerstone for if and when OVN-Kubernetes seeks graduation and is preparing
for a security audit.

## Security functions and features

### Critical

These are core design elements that are always in effect and not
configurable.

| Component | Importance |
|-----------|------------|
| **ACL-based policy enforcement** | NetworkPolicy, AdminNetworkPolicy, BaselineAdminNetworkPolicy, MultiNetworkPolicy and EgressFirewall are enforced as OVN ACLs in Open vSwitch, outside the workload. This is the main workload isolation mechanism. |
| **User Defined Network isolation** | Each User Defined Network has its own logical topology, so workloads on different networks are isolated at the network level. |
| **OVN port security** | Each workload's logical port only accepts traffic from its assigned MAC and IP addresses, which prevents spoofing. |
| **Local-only OVN databases** | Each node's OVN NB and SB databases listen only on local unix sockets, so there is no network-reachable database and no shared database across nodes. |
| **Per-component identities** | Each OVN-Kubernetes component runs under its own Kubernetes service account with only the RBAC it needs. |
| **Admission validation** | CRD OpenAPI schemas and CEL rules, ValidatingAdmissionPolicies, and the `ovnkube-identity` webhooks reject invalid or unauthorized changes to OVN-Kubernetes objects and annotations. |
| **Forwarding restricted to OVN-Kubernetes interfaces** | Packet forwarding is enabled per interface, only on the management port and gateway bridges, and global IPv4 forwarding is never enabled. |

### Security relevant

These are configurable and should be considered in deployment and threat
modeling.

| Setting | Default | Notes |
|---------|---------|-------|
| **Node identity** (`enableOvnKubeIdentity`) | Enabled | Per-node certificates and admission webhooks. Disabling it means nodes share broader credentials. |
| **Unprivileged mode** (`unprivilegedMode`) | Disabled | By default the `ovnkube-controller` container is privileged because it configures pod interfaces on the host. In unprivileged mode it runs with only `NET_ADMIN`, without the host PID namespace, and the CNI plugin performs interface setup on the host. Other `ovnkube-node` containers add only `NET_ADMIN` or `SYS_NICE` in either mode. |
| **IPsec** (`enableIpsec`) | Disabled | Encrypts traffic between nodes. Requires the privileged `ovn-ipsec` DaemonSet. |
| **Metrics and profiling endpoints** | pprof enabled, served on the node IP | The metrics ports (9410 on nodes, 9411 on the cluster manager) serve Prometheus metrics and Go `pprof` profiles over plain HTTP unless TLS is configured (`--node-server-cert`, `--node-server-privkey`). Operators should restrict access to these ports, or bind them to a specific address with `global.metricsIp`. |
| **TLS settings** | TLS 1.2 minimum | The identity webhook and metrics servers accept `--tls-min-version` and `--tls-cipher-suites`. |
| **Isolation between advertised networks** (`advertisedUDNIsolationMode`) | `strict` | User Defined Networks advertised over BGP stay isolated from each other. `loose` allows traffic between them when the provider network routes it back into the cluster. |
| **Default-network access to primary UDN pods** (`k8s.ovn.org/open-default-ports`) | Not set | Pods on a primary User Defined Network do not accept default-network traffic. This pod annotation opens specific ports, for example for health probes. |
| **Port security without IPAM** | MAC only | On a secondary network defined without subnets, OVN-Kubernetes does not manage pod IPs, so only MAC spoofing is prevented. |
| **ICMP and NetworkPolicy** (`allowICMPNetworkPolicy`) | Disabled | ICMP is subject to NetworkPolicy like any other traffic. When enabled, ICMP and ICMPv6 bypass default-deny rules. |
| **EgressIP health check TLS** (`enableSsl`) | Disabled | The gRPC health check between the cluster manager and nodes is plaintext unless enabled. Certificates are provisioned by the administrator. |
| **IPv6 forwarding on older kernels** (`disable-forwarding`) | Disabled | On kernels without per-interface IPv6 forwarding, global IPv6 forwarding is needed. This option blocks forwarding on other interfaces with ip6tables. |
| **Node certificate lifetime** (`cert-duration`) | 10 minutes | Short-lived node credentials limit exposure if a certificate is stolen. |
| **ACL logging** | Off | Enabled per namespace with the `k8s.ovn.org/acl-logging` annotation. Logs allowed and denied connections for network policies, with rate limiting. |
| **Identity webhook certificate** | Generated by the Helm chart | The `ovnkube-identity` webhook serving certificate is signed by a CA that the chart generates at install time. |

## Project compliance

OVN-Kubernetes does not claim compliance with specific security standards
such as PCI DSS, COBIT, ISO 27001 or GDPR, and has not been certified against
them. Its role is the network plugin of a Kubernetes cluster: it provides
connectivity and enforces network security within the cluster, but it is not
a standalone system that these standards apply to.

Compliance is assessed for an organization's whole platform: the Kubernetes
distribution, the nodes and their operating system, the physical network, and
the organization's own processes. OVN-Kubernetes is one part of that. Its
features can help implement controls that these standards commonly require:
- **Network segmentation and microsegmentation:** Standards such as
  PCI DSS require network security controls around sensitive systems, and
  segmentation is the usual way to isolate the cardholder data environment
  (CDE) and reduce the scope of an assessment. OVN-Kubernetes provides this
  at three levels:
  - **Cluster-wide guardrails with AdminNetworkPolicy and
    BaselineAdminNetworkPolicy:** cluster administrators define policies
    that namespace owners cannot override, for example denying traffic
    between tenants or into in-scope namespaces. Mastercard, which runs
    Red Hat OpenShift with OVN-Kubernetes, presented how it uses
    AdminNetworkPolicy to microsegment workloads at scale and meet PCI DSS
    requirements:
    [Microsegment Your Network Like Mastercard with AdminNetworkPolicy](https://www.youtube.com/watch?v=ptNWbJS7hiY)
    (KubeCon + CloudNativeCon North America 2024).
  - **Network-level isolation with User Defined Networks:** each tenant or
    application gets its own network, isolated by default, for both pods and
    KubeVirt virtual machines, without relying on writing correct policies.
    Goldman Sachs presented network isolation for pods and VMs with User
    Defined Networks, OVN-Kubernetes and KubeVirt, motivated by regulatory
    requirements such as the EU NIS2 Directive:
    [Mind Your Pod's Business: Network Isolation Workshop](https://www.youtube.com/watch?v=bFKls7IvzNE)
    (KubeCon + CloudNativeCon Europe 2025).
  - **Workload-level rules with NetworkPolicy:** namespace owners restrict
    traffic to and from their own workloads.
- **Egress control:** EgressFirewall to restrict outbound destinations, and
  EgressIP to give traffic a stable source address for external firewalls.
- **Encryption in transit:** optional IPsec between nodes.
- **Traffic auditing:** ACL logging and network observability, which record
  which policy allowed or denied a connection.

Whether these controls meet a given standard depends on how OVN-Kubernetes is
configured and used within the organization's infrastructure.

## Secure development practices

### Development pipeline

- **Contributor sign-off:** all commits require a Developer Certificate of
  Origin (DCO) sign-off, enforced for the organization by the DCO GitHub app.
- **Code review:** changes are reviewed and approved by maintainers or area
  maintainers (as defined in `CODEOWNERS`) before merging. Significant
  features require an OVN-Kubernetes Enhancement Proposal (OKEP) reviewed by
  the community. AI-assisted contributions must be disclosed.
- **Automated testing:** every pull request runs unit tests, linting, end-to-end
  tests on Kind clusters across a matrix of configurations, an upgrade test,
  and a performance test.
- **Supply chain checks:**
  - Go dependencies are pinned and vendored, and CI verifies the vendor tree.
  - GitHub Dependabot scans dependencies for known vulnerabilities and
    opens pull requests for vulnerable ones. Maintainers apply the fixes.
  - GitHub code scanning with CodeQL analyzes the Go code, the Python
    scripts and the GitHub Actions workflows. Maintainers triage the alerts.
  - License headers and third-party license files are checked in CI, and
    FOSSA scans licenses.
- **Container images:** built by GitHub Actions from the repository and
  published to the GitHub Container Registry. Images built from `master`, and
  from releases cut after v1.4.0, carry two attestations stored next to the
  image: an SBOM in SPDX format, and SLSA provenance that records the source
  commit and the workflow run that built the image. The attestations are not
  cryptographically signed yet.
- **Repository access:**
  - Two-factor authentication is required for every member of the
    `ovn-kubernetes` GitHub organization.
  - `master` and all `release-*` branches are protected. Changes land
    through pull requests that need at least one approval, including a
    review from a Code Owner, and approvals are dismissed when new commits
    are pushed. The `DCO` and `Build-PR` status checks must pass. Pushing to
    these branches is limited to the project administrators and the
    project's merge bot, which is a GitHub App.
  - Write access is tiered into Members, Area Maintainers and Maintainers,
    each backed by a GitHub team, as defined in the governance.

### Communication channels

- **Internal:** maintainers have a private Slack channel for internal matters
  that cannot be discussed in public, such as security reports and
  maintainer nominations. They also use the public community Slack channel,
  the developer mailing list and community meetings. Decisions, especially
  technical ones, are documented on GitHub in issues, pull requests and
  OKEPs.
- **Inbound:** users reach the team through GitHub issues, the
  [#ovn-kubernetes Slack channel](https://cloud-native.slack.com/archives/C08452HR8V6)
  on CNCF Slack, the
  [developer mailing list](https://groups.google.com/g/ovn-kubernetes) and
  [community meetings](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/MEETINGS.md).
  Security issues are reported privately (see
  [Security issue resolution](#security-issue-resolution)).
- **Outbound:** release notes on GitHub releases, the
  [project website and blog](https://ovn-kubernetes.io), the mailing list and
  Slack.

### Ecosystem

OVN-Kubernetes is a Kubernetes network plugin that implements the
[Container Network Interface](https://github.com/containernetworking/cni)
(CNI) to manage pod network interfaces, and implements Kubernetes Services and
network policy itself, so it replaces kube-proxy. It is designed for
Kubernetes clusters running containers and virtual machines.

OVN-Kubernetes extends Kubernetes networking beyond the core Kubernetes APIs:
- User Defined Networks for native multi-tenancy and network segmentation.
- AdminNetworkPolicy and BaselineAdminNetworkPolicy for cluster-wide
  security guardrails.
- Egress controls: EgressIP, EgressFirewall and EgressService.
- NetworkQoS for traffic prioritization and bandwidth limits.
- BGP integration: route advertisement, EVPN and no-overlay mode.
- VM networking for KubeVirt, with live migration and persistent IPs.
- Hardware offload to SmartNICs and DPUs.

These features are exposed as Kubernetes CRDs under the `k8s.ovn.org` API
group. See the [API reference](https://ovn-kubernetes.io/1.4/api-reference/).

For observability, it provides Prometheus metrics, Grafana dashboards,
network observability samples that show which policy allowed or dropped a
flow, `ovnkube-trace` to simulate packet paths, and an MCP server for
AI-assisted troubleshooting.

**Other CNI plugins**

Other Kubernetes CNI plugins in the CNCF landscape include
[Cilium](https://cilium.io/) (graduated), and
[Antrea](https://antrea.io/) and [Kube-OVN](https://www.kube-ovn.io/)
(sandbox). [Calico](https://www.tigera.io/project-calico/) and
[Flannel](https://github.com/flannel-io/flannel) are widely used CNI plugins
outside the CNCF. They use different data plane technologies: Cilium uses
eBPF, and Antrea and Kube-OVN, like OVN-Kubernetes, use Open vSwitch.
OVN-Kubernetes's distinguishing choices are the OVN control plane with a
separate database on each node, native multi-tenancy through User Defined
Networks, first-class support for KubeVirt virtual machines, and datacenter
fabric integration through BGP route advertisement, EVPN and no-overlay
mode.

**Integration with CNCF projects**

| Project | CNCF maturity | Integration |
|---------|---------------|-------------|
| [Kubernetes](https://kubernetes.io/) | Graduated | OVN-Kubernetes implements the Kubernetes networking model: pod networking, Services and NetworkPolicy. |
| [Container Network Interface](https://github.com/containernetworking/cni) | Incubating | OVN-Kubernetes is a CNI plugin, invoked by the kubelet through the container runtime. |
| [containerd](https://containerd.io/), [CRI-O](https://cri-o.io/) | Graduated | Works with any CRI container runtime that invokes CNI plugins. |
| [KubeVirt](https://kubevirt.io/) | Graduated | Networking for KubeVirt VMs: live migration with persistent IPs, and attachment to User Defined Networks and provider networks. |
| [Prometheus](https://prometheus.io/) | Graduated | Components expose Prometheus metrics. The Helm chart can create ServiceMonitors and PrometheusRules, and ships Grafana dashboards. |
| [Helm](https://helm.sh/) | Graduated | The supported installation method. |
| [CoreDNS](https://coredns.io/) | Graduated | EgressFirewall DNS name resolution integrates with CoreDNS. |
| [OpenTelemetry](https://opentelemetry.io/) | Graduated | Proposed for distributed tracing ([OKEP-6534](https://github.com/ovn-kubernetes/ovn-kubernetes/pull/6554), under review). |
| [MetalLB](https://metallb.io/) | Sandbox | Provides LoadBalancer Service IPs on clusters without a cloud load balancer, including for EgressService. [FRR-k8s](https://github.com/metallb/frr-k8s), from the MetalLB project, provides the BGP peering used for route advertisement, EVPN and no-overlay mode. |
| [Submariner](https://submariner.io/) | Sandbox | Multicluster connectivity for clusters running OVN-Kubernetes. |
| [kube-burner](https://kube-burner.github.io/kube-burner/) | Sandbox | Runs OVN-Kubernetes performance and scale tests in CI. |
| [KubeStellar](https://kubestellar.io/) | Sandbox | Provides a guided installation of OVN-Kubernetes in its console. |

**Other key dependencies and integrations (not CNCF projects)**
- [Open vSwitch](https://www.openvswitch.org/) and [OVN](https://www.ovn.org/)
  (Linux Foundation): the data plane and SDN control plane that
  OVN-Kubernetes is built on.
- [FRRouting (FRR)](https://frrouting.org/) (Linux Foundation): the routing
  suite used for the BGP and EVPN features, configured through FRR-k8s.
  OVN-Kubernetes is a consumer of FRR.
- [Multus](https://github.com/k8snetworkplumbingwg/multus-cni) and
  [MultiNetworkPolicy](https://github.com/k8snetworkplumbingwg/multi-networkpolicy)
  (Kubernetes Network Plumbing Working Group): attaching pods to secondary
  networks, and policy on those networks.
- [NetObserv](https://github.com/netobserv): network flow monitoring, which
  shows OVN-Kubernetes policy verdicts alongside flow data.
- [Kata Containers](https://katacontainers.io/): used together with
  OVN-Kubernetes by adopters such as NVIDIA GeForce NOW.

**Adoption and sponsorship**

Red Hat OpenShift ships OVN-Kubernetes as its default CNI, Nutanix builds its
Flow CNI on it, and NVIDIA runs it in production (including GeForce NOW),
among other [adopters](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/ADOPTERS.md).
Through these distributions, its users include many organizations that run
OpenShift or Nutanix, so a vulnerability in OVN-Kubernetes can affect a wide
range of clusters. Because it sits in the data path of every pod, it can
affect every workload in those clusters. Red Hat and NVIDIA sponsor much of
the development, and the current Maintainers are employed by these two
companies.

## Security issue resolution

The full process is documented in
[SECURITY.md](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/SECURITY.md).
This section summarizes it.

### Responsible disclosure process

- **Scope:** vulnerabilities in the OVN-Kubernetes code. Vulnerabilities in Go
  dependencies are fixed by updating the dependency through a regular pull
  request.
- **Reporting:** reporters use GitHub
  [private vulnerability reporting](https://github.com/ovn-kubernetes/ovn-kubernetes/security)
  ("Report a vulnerability" on the repository's Security tab). Only the
  reporter, the Maintainers and collaborators added to the advisory can see
  the report.
- **Coordinated disclosure:** the report, the fixes and the disclosure are
  handled privately between the reporter and the Maintainers. They are
  published together once fixes for all supported release branches are
  available, so no branch is fixed in public ahead of the others.

### Vulnerability response process

- **Responders:** the Security Response Team. As allowed by the
  [governance](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/GOVERNANCE.md#security-response-team),
  it currently consists of all OVN-Kubernetes Maintainers, listed in
  [MAINTAINERS.md](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/MAINTAINERS.md).
  The Maintainers review the team's membership at least once a year.
- **Response targets:** the team aims to respond within 48 hours of a report,
  and to patch severe vulnerabilities within 48 hours of accepting them.
- **Triage:** a report is either accepted as a draft advisory and worked on
  privately, or closed with an explanation. A low priority report may be
  moved to the public issue tracker, with the reporter's involvement.

### Incident response

1. **Triage:** accept the report as a draft advisory and record the affected
   versions, patched versions and severity.
2. **Fix privately:** develop the fix in a temporary private fork, with one
   pull request per target branch (`master` and each supported release
   branch).
3. **CVE:** request a CVE identifier through GitHub. It stays reserved until
   the advisory is published.
4. **Notify adopters:** privately notify adopters that ship OVN-Kubernetes,
   add them as collaborators on the advisory, and agree on a disclosure date
   that gives them time to prepare their own releases.
5. **Release:** merge the fixes for all branches at once, and cut a patch
   release from every supported release branch that received a fix.
6. **Disclose:** publish the advisory. It is submitted to the GitHub Advisory
   Database, which may notify dependent projects through Dependabot.

## Appendix

### Known issues over time

**Vulnerabilities in OVN-Kubernetes**

| CVE | Severity | Summary | Fix |
|-----|----------|---------|-----|
| [CVE-2022-0567](https://nvd.nist.gov/vuln/detail/CVE-2022-0567) | Important (Red Hat CVSS 8.2, NVD 9.1) | A system administrator or other privileged user could create an egress network policy that bypassed the ingress policies of other pods, making pods reachable that should not be. All network policy ACLs were evaluated in the OVN ingress pipeline, so with several policies on the same pod, the first matching rule won. Exploiting it required privileges to create network policies. | Fixed upstream by evaluating egress policy ACLs in the OVN egress pipeline ([#2881](https://github.com/ovn-kubernetes/ovn-kubernetes/pull/2881)). Shipped in Red Hat OpenShift 4.7 to 4.10 ([RHSA-2022:1154](https://access.redhat.com/errata/RHSA-2022:1154) and related advisories). |
| [CVE-2021-3499](https://nvd.nist.gov/vuln/detail/CVE-2021-3499) ([GHSA-57v4-m9jx-mh8r](https://github.com/advisories/GHSA-57v4-m9jx-mh8r)) | Medium (CVSS 5.6) | EgressFirewall did not reliably apply rules when there were multiple DNS rules. It affected versions up to 0.3.0. | Fixed in [ovn-org/ovn-kubernetes#2169](https://github.com/ovn-org/ovn-kubernetes/pull/2169). |

Both were handled before the project adopted its current security process and
GitHub private vulnerability reporting, and neither was published as a GitHub
security advisory by the project. CVE-2021-3499 is in the GitHub Advisory
Database but does not list a fixed version (see
[#3732](https://github.com/ovn-kubernetes/ovn-kubernetes/issues/3732)), and
CVE-2022-0567 is not in it. Under the current process, vulnerabilities are
published as GitHub security advisories with their patched versions.

**Vulnerabilities in OVN and OVS that affected OVN-Kubernetes**

OVN and Open vSwitch vulnerabilities are fixed by those projects, and
OVN-Kubernetes picks up the fixes by updating the OVN and OVS versions in its
images. Some needed changes in OVN-Kubernetes too. For example,
[CVE-2023-3153](https://nvd.nist.gov/vuln/detail/CVE-2023-3153): OVN did not
properly rate-limit service monitor traffic, which could allow a denial of
service. OVN-Kubernetes adopted the fix by configuring Control Plane
Protection (CoPP) for service monitor traffic
([#3879](https://github.com/ovn-kubernetes/ovn-kubernetes/pull/3879)).

**Vulnerabilities in dependencies**

Vulnerabilities in Go dependencies (for example
[CVE-2022-41723](https://nvd.nist.gov/vuln/detail/CVE-2022-41723) in
`golang.org/x/net`) are fixed by updating the dependency, usually through a
Dependabot pull request.

### OpenSSF Best Practices

The project is registered as
[project 10385](https://www.bestpractices.dev/projects/10385). Its current
status is shown by the OpenSSF Best Practices badge in the project
[README](https://github.com/ovn-kubernetes/ovn-kubernetes#readme).

### Case studies

- **NVIDIA GeForce NOW, hardware offload:** every workload interface in
  GeForce NOW's data center clusters is a hardware-offloaded SR-IOV virtual
  function on an NVIDIA ConnectX NIC in switchdev mode. The OVS data path,
  including the ACLs that implement network policy, SNAT and NetworkQoS
  marking, runs as hardware flows in the NIC rather than on the host CPU.
  OVN-Kubernetes is the only network plugin in each cluster, serving pods,
  Kata Containers pods and the KubeVirt virtual machines that games run in.
  ([blog](https://ovn-kubernetes.io/master/blog/2026/12/15/cloud-gaming-on-ovn-kubernetes-how-nvidia-geforce-now-runs-its-data-center-network/))
- **SAIC Motor:** uses OVN-Kubernetes as the network foundation for
  multi-tenant clusters running containers, VMs and AI agents, using User
  Defined Networks for tenant isolation.
  ([blog](https://ovn-kubernetes.io/master/blog/2026/09/03/saic-motors-kubernetes-based-multi-tenant-networking-practice-building-a-unified-network-foundation-with-ovn-kubernetes/))
- **Internet Initiative Japan:** chose OVN-Kubernetes as the destination for
  migrating VM workloads to Kubernetes.
  ([blog](https://ovn-kubernetes.io/master/blog/2026/09/01/why-iij-chose-ovn-kubernetes-for-its-vm-workload-migration-platform-and-how-we-use-it-today/))
- **Red Hat OpenShift, EVPN:** OpenShift uses OVN-Kubernetes to connect User
  Defined Networks directly to customers' existing EVPN-VXLAN datacenter
  fabrics, as MAC-VRFs or IP-VRFs. This lets virtual machines moving into
  OpenShift Virtualization keep their IP addresses and segmentation.
  ([Red Hat blog](https://www.redhat.com/en/blog/use-evpn-red-hat-openshift-422-integrate-production-networks-across-kubernetes-cluster-boundaries),
  [walkthrough](https://developers.redhat.com/articles/2026/09/03/extend-layer-2-networks-into-red-hat-openshift-virtualization-with-bgp-and-evpn))
- **Nutanix Flow CNI, EgressIP:** Nutanix builds Flow CNI on OVN-Kubernetes and
  uses the upstream EgressIP API (`k8s.ovn.org/v1`) to give selected
  workloads a stable source IP for external firewalls and services.
  ([Nutanix blog](https://www.nutanix.dev/2026/04/20/mastering-egress-traffic-in-flow-cni-a-guide-to-egress-ip/))

### Related projects / vendors

See [Ecosystem](#ecosystem) for how OVN-Kubernetes compares with other
Kubernetes CNI plugins.

Red Hat OpenShift ships OVN-Kubernetes as its default CNI, and Nutanix
builds its Flow CNI on OVN-Kubernetes.
