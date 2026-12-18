# Subproject: kubernetes-traffic-flow-tests

- **Repository:** https://github.com/ovn-kubernetes/kubernetes-traffic-flow-tests
- **Maturity:** Experimental (see [maturity requirements](../maturity_requirements.md))
- **Joined:** Legacy lifecycle: [mailing list thread](https://groups.google.com/g/ovn-kubernetes/c/Bh95QWVBaJ0) (December 2024) (see [legacy subproject lifecycle](../README.md#legacy-subproject-lifecycle))
- **Maintainers:** [MAINTAINERS.md](https://github.com/ovn-kubernetes/kubernetes-traffic-flow-tests/blob/main/MAINTAINERS.md)
- **Governance:** [GOVERNANCE.md](https://github.com/ovn-kubernetes/kubernetes-traffic-flow-tests/blob/main/GOVERNANCE.md)

## Summary

kubernetes-traffic-flow-tests (TFT) exercises and validates network traffic
paths on a Kubernetes cluster that uses OVN-Kubernetes, for example
pod-to-pod, pod-to-host, multi-network and SR-IOV offload scenarios. It
provides test scripts, YAML manifests and container images.

## Relationship to OVN-Kubernetes

OVN-Kubernetes CI runs traffic flow tests from this subproject, and the
dpu-simulator subproject also uses it to validate DPU offload.

## Adopters

| Project | Organization | Reference |
|---------|--------------|-----------|
| [OVN-Kubernetes](https://github.com/ovn-kubernetes/ovn-kubernetes) CI | OVN-Kubernetes | The DPU offload CI lanes run traffic flow tests through dpu-simulator ([workflow](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/2176eeb724e2852d0ea59ddc24cf4e5f32de9a52/.github/workflows/kind-dpu-offload.yml#L41-L46)) |
| [DPU Operator](https://github.com/openshift/dpu-operator) | Red Hat | Runs the traffic flow tests against DPU nodes as part of its end-to-end test task ([taskfile](https://github.com/openshift/dpu-operator/blob/846e1124583ccb197bc59f77203d707f96a01e4d/taskfile.yaml#L191), [script](https://github.com/openshift/dpu-operator/blob/846e1124583ccb197bc59f77203d707f96a01e4d/hack/traffic_flow_tests.sh)), with kubernetes-traffic-flow-tests included as a git submodule ([.gitmodules](https://github.com/openshift/dpu-operator/blob/846e1124583ccb197bc59f77203d707f96a01e4d/.gitmodules)) |

## Maturity: Experimental

It meets the Experimental requirements except third-party licenses.

**TODO to move to Incubating:**
- Replace `paramiko` (LGPL-2.1), or get a CNCF license exception for it
  (see the [licensing requirements](../README.md#licensing)).
- Add a `SECURITY.md` that routes reports to the OVN-Kubernetes security
  process.
- Add architecture documentation.
- Then open a pull request to move this subproject to Incubating.

| Requirement (Experimental + Incubating) | Status |
|-------------|--------|
| Within the [subproject scope](../README.md#scope) | ✅ |
| Active maintainer or contributor (180 days) | ✅ |
| [Licensing requirements](../README.md#licensing) (Apache 2.0, DCO, third-party licenses) | ⚠️ The runtime dependency `paramiko` is LGPL-2.1, which is not on the CNCF allowlist |
| CNCF Code of Conduct | ✅ |
| README, CONTRIBUTING, MAINTAINERS.md with affiliations | ✅ |
| Used by OVN-Kubernetes or an organization | ✅ OVN-Kubernetes CI, Red Hat (DPU Operator) |
| 2+ active maintainers (180 days) | ✅ |
| 3+ merged pull requests (12 months) | ✅ |
| SPDX license headers | ✅ |
| CI on every pull request (incl. [license headers](../README.md#licensing)) | ✅ |
| Usage and architecture documentation | ⚠️ Usage documentation, but no architecture documentation |
| Documented user-facing interfaces (API, CLI, configuration) | ✅ Configuration YAML fields in the [README](https://github.com/ovn-kubernetes/kubernetes-traffic-flow-tests#configuration-yaml-fields) |
| SECURITY.md routing to OVN-Kubernetes | ❌ No `SECURITY.md` |
| GitHub permissions match maintainers | ✅ Team, collaborators and `CODEOWNERS` match `MAINTAINERS.md` |
