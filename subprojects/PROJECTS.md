# OVN-Kubernetes Subprojects

The current OVN-Kubernetes subprojects and their maturity levels. See
[maturity_requirements.md](maturity_requirements.md) for what each level
means, and each subproject's directory for details.

> **Subproject maturity levels are not CNCF maturity levels.** The levels
> in this directory (Experimental, Incubating, Graduated and so on) describe
> the maturity of each subproject within OVN-Kubernetes, and are decided by
> the OVN-Kubernetes Maintainers. They are separate from the
> [CNCF maturity levels](https://www.cncf.io/projects/) (Sandbox,
> Incubating and Graduated), which the CNCF Technical Oversight Committee
> assigns to OVN-Kubernetes as a whole. Subprojects do not have their own
> CNCF level: they are part of the OVN-Kubernetes CNCF project and share its
> CNCF status.

| Subproject | Description | Repository | Maturity |
|------------|-------------|------------|----------|
| [libovsdb](libovsdb/README.md) | Go client library for the OVSDB protocol (RFC 7047), used by OVN-Kubernetes, Kube-OVN, Antrea and other projects to manage Open vSwitch and OVN | [ovn-kubernetes/libovsdb](https://github.com/ovn-kubernetes/libovsdb) | Experimental |
| [kubernetes-traffic-flow-tests](kubernetes-traffic-flow-tests/README.md) | Traffic flow test suite for clusters running OVN-Kubernetes | [ovn-kubernetes/kubernetes-traffic-flow-tests](https://github.com/ovn-kubernetes/kubernetes-traffic-flow-tests) | Experimental |
| [ovn-kubernetes-mcp](ovn-kubernetes-mcp/README.md) | Model Context Protocol server for troubleshooting OVN-Kubernetes, shipped in the OpenShift MCP Server | [ovn-kubernetes/ovn-kubernetes-mcp](https://github.com/ovn-kubernetes/ovn-kubernetes-mcp) | Experimental |
| [dpu-simulator](dpu-simulator/README.md) | Simulated DPU environments for developing and testing OVN-Kubernetes DPU support, used in OVN-Kubernetes CI | [ovn-kubernetes/dpu-simulator](https://github.com/ovn-kubernetes/dpu-simulator) | Experimental |

## Deprecated

None.

## Archived

None.
