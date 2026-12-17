# Subproject: ovn-kubernetes-mcp

- **Repository:** https://github.com/ovn-kubernetes/ovn-kubernetes-mcp
- **Maturity:** Experimental (see [maturity requirements](../maturity_requirements.md))
- **Joined:** Legacy lifecycle: [OKEP-5494](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/docs/okeps/okep-5494-ovn-kubernetes-mcp-server.md) (see [legacy subproject lifecycle](../README.md#legacy-subproject-lifecycle))
- **Maintainers:** [MAINTAINERS.md](https://github.com/ovn-kubernetes/ovn-kubernetes-mcp/blob/main/MAINTAINERS.md)
- **Governance:** [GOVERNANCE.md](https://github.com/ovn-kubernetes/ovn-kubernetes-mcp/blob/main/GOVERNANCE.md)
- **Design:** [OKEP-5494](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/docs/okeps/okep-5494-ovn-kubernetes-mcp-server.md)

## Summary

ovn-kubernetes-mcp is a Model Context Protocol (MCP) server that exposes
OVN-Kubernetes troubleshooting tools to AI assistants. It can debug a live
cluster through its kubeconfig, or analyze sosreports and must-gathers
offline without cluster access.

## Relationship to OVN-Kubernetes

It is a troubleshooting tool for OVN-Kubernetes users and operators. It
inspects OVN-Kubernetes clusters by querying Kubernetes resources, the OVN
Northbound and Southbound databases, and Open vSwitch on each node (for
example with `ovn-nbctl`, `ovn-sbctl`, `ovn-trace`, `ovs-vsctl` and
`ovs-ofctl`, run inside the OVN-Kubernetes pods), or by analyzing
sosreports and must-gathers offline. Its design was accepted as
OVN-Kubernetes enhancement proposal OKEP-5494.

## Adopters

| Project | Organization | Reference |
|---------|--------------|-----------|
| [OpenShift MCP Server](https://github.com/openshift/openshift-mcp-server) | Red Hat | Ships ovn-kubernetes-mcp as its OVN-Kubernetes toolset ([go.mod](https://github.com/openshift/openshift-mcp-server/blob/b42646925269ebe315b17c43f09340a720806275/go.mod#L23), [docs](https://github.com/openshift/openshift-mcp-server/blob/b42646925269ebe315b17c43f09340a720806275/docs/openshift/ovn-kubernetes.md)) |

## Maturity: Experimental

It meets the Experimental requirements.

**TODO to move to Incubating:**
- Add a `SECURITY.md` that routes reports to the OVN-Kubernetes security
  process.
- Then open a pull request to move this subproject to Incubating.

| Requirement (Experimental + Incubating) | Status |
|-------------|--------|
| Within the [subproject scope](../README.md#scope) | ✅ |
| Active maintainer or contributor (180 days) | ✅ |
| [Licensing requirements](../README.md#licensing) (Apache 2.0, DCO, third-party licenses) | ✅ |
| CNCF Code of Conduct | ✅ |
| README, CONTRIBUTING, MAINTAINERS.md with affiliations | ✅ |
| Used by OVN-Kubernetes or an organization | ✅ Red Hat (OpenShift MCP Server) |
| 2+ active maintainers (180 days) | ✅ |
| 3+ merged pull requests (12 months) | ✅ |
| SPDX license headers | ✅ |
| CI on every pull request (incl. [license headers](../README.md#licensing)) | ✅ |
| Usage and architecture documentation | ✅ |
| Documented user-facing interfaces (API, CLI, configuration) | ✅ [User guide](https://github.com/ovn-kubernetes/ovn-kubernetes-mcp/blob/main/docs/user-guide.md) and the list of tools in the README |
| SECURITY.md routing to OVN-Kubernetes | ❌ No `SECURITY.md` |
| GitHub permissions match maintainers | ✅ The `ovn-kubernetes-mcp` team matches `MAINTAINERS.md` |
