# Subproject: libovsdb

- **Repository:** https://github.com/ovn-kubernetes/libovsdb
- **Maturity:** Experimental (see [maturity requirements](../maturity_requirements.md))
- **Joined:** Legacy lifecycle: moved with OVN-Kubernetes from the `ovn-org` organization (see [legacy subproject lifecycle](../README.md#legacy-subproject-lifecycle))
- **Maintainers:** [MAINTAINERS](https://github.com/ovn-kubernetes/libovsdb/blob/main/MAINTAINERS)
- **Governance:** [GOVERNANCE.md](https://github.com/ovn-kubernetes/libovsdb/blob/main/GOVERNANCE.md),
  which follows the OVN-Kubernetes governance

## Summary

libovsdb is a Go client library for the Open vSwitch Database (OVSDB)
management protocol ([RFC 7047](https://tools.ietf.org/html/rfc7047)), which
is used to configure Open vSwitch and OVN. It maps OVSDB tables to tagged Go
structs, provides a client with a local cache and typed operations, and
includes a model generator.

## Relationship to OVN-Kubernetes

OVN-Kubernetes uses libovsdb for all of its communication with the OVN
Northbound and Southbound databases and the OVS database. It is a direct Go
module dependency of OVN-Kubernetes (`github.com/ovn-kubernetes/libovsdb`).

## Adopters

Besides OVN-Kubernetes, libovsdb is a Go module dependency of other
networking projects that manage Open vSwitch or OVN:

| Project | Organization | Reference |
|---------|--------------|-----------|
| [Kube-OVN](https://github.com/kubeovn/kube-ovn) | CNCF sandbox project | [go.mod](https://github.com/kubeovn/kube-ovn/blob/d4c3fb75e26820bd12dd6c8fbc3ca8cc7ec49c34/go.mod#L37) |
| [Antrea](https://github.com/antrea-io/antrea) | CNCF sandbox project | [go.mod](https://github.com/antrea-io/antrea/blob/0b088638d332b987b1a065816cabb6834fafc1b7/go.mod#L43) |
| [Submariner](https://github.com/submariner-io/submariner) | CNCF sandbox project | [go.mod](https://github.com/submariner-io/submariner/blob/b0c6f3e646101f474adb840265b14ba6f625138d/go.mod#L14) (uses the earlier `github.com/ovn-org/libovsdb` module path) |
| [SR-IOV Network Operator](https://github.com/k8snetworkplumbingwg/sriov-network-operator) | Kubernetes Network Plumbing Working Group | [go.mod](https://github.com/k8snetworkplumbingwg/sriov-network-operator/blob/58ca57cdaf7014a24d71112aa807ff2284ccca65/go.mod#L31) |
| [NVIDIA DOCA Platform](https://github.com/nvidia/doca-platform) | NVIDIA | [go.mod](https://github.com/nvidia/doca-platform/blob/9f52da14a5176dcf94dcf6a61b408fe6e3084e3c/go.mod#L44) (uses the earlier `github.com/ovn-org/libovsdb` module path) |

## Maturity: Experimental

It meets the Experimental requirements, and already has enough adopters
for Graduated (Kube-OVN, Antrea, Submariner, the SR-IOV Network Operator
and NVIDIA's DOCA Platform), so it can move straight to Graduated.

**TODO to move to Graduated:**
- Add SPDX license headers (keeping the original copyright notices)
  and a license header check to CI.
- List maintainer affiliations in `MAINTAINERS`, with maintainers from at
  least two organizations.
- Add a `SECURITY.md` that routes reports to the OVN-Kubernetes security
  process.
- Make GitHub permissions match `MAINTAINERS` (`russellb` has write access
  but is not listed).
- Add architecture documentation.
- Document the release process.
- Document the API lifecycle.
- Document the upgrade and backwards compatibility rules: which releases
  may contain breaking API changes, and how they are announced.
- Then open a pull request to move this subproject to Graduated.

| Requirement (Experimental + Incubating + Graduated) | Status |
|-------------|--------|
| Within the [subproject scope](../README.md#scope) | ✅ |
| Active maintainer or contributor (180 days) | ✅ |
| [Licensing requirements](../README.md#licensing) (Apache 2.0, DCO, third-party licenses) | ✅ |
| CNCF Code of Conduct | ✅ |
| README, CONTRIBUTING, MAINTAINERS.md with affiliations | ⚠️ `MAINTAINERS` does not list affiliations |
| Used by OVN-Kubernetes or an organization | ✅ Go dependency of OVN-Kubernetes |
| 2+ active maintainers (180 days) | ✅ |
| 3+ merged pull requests (12 months) | ✅ |
| SPDX license headers | ⚠️ No SPDX license headers yet (original copyright notices are kept) |
| CI on every pull request (incl. [license headers](../README.md#licensing)) | ⚠️ No license header check |
| Usage and architecture documentation | ⚠️ Usage and API documentation, but no architecture documentation |
| Documented user-facing interfaces (API, CLI, configuration) | ✅ [API documentation](https://github.com/ovn-kubernetes/libovsdb/blob/main/docs/api.md) and Go package documentation |
| SECURITY.md routing to OVN-Kubernetes | ❌ No `SECURITY.md` |
| GitHub permissions match maintainers | ⚠️ `russellb` has write access but is not listed in `MAINTAINERS` |
| Adopted by 3+ organizations | ✅ Kube-OVN, Antrea, Submariner, SR-IOV Network Operator, NVIDIA DOCA Platform |
| Maintainers from 2+ organizations | ⚠️ Affiliations not listed yet |
| Versioned releases, documented release process, regular releases | ⚠️ Versioned releases (v0.7.0 to v0.9.1 since 2024), no documented release process |
| Documented feature or API lifecycle | ❌ |
| Documented upgrade process and backwards compatibility rules | ❌ |
| History of following the OVN-Kubernetes security policy | ❌ No `SECURITY.md` yet |
| Included in the OVN-Kubernetes FOSSA license scan | ✅ Has a FOSSA project |
