# Subproject: dpu-simulator

- **Repository:** https://github.com/ovn-kubernetes/dpu-simulator
- **Maturity:** Experimental (see [maturity requirements](../maturity_requirements.md))
- **Joined:** Legacy lifecycle: [mailing list thread](https://groups.google.com/g/ovn-kubernetes/c/M7aaiddx-dU) (see [legacy subproject lifecycle](../README.md#legacy-subproject-lifecycle))
- **Maintainers:** [MAINTAINERS.md](https://github.com/ovn-kubernetes/dpu-simulator/blob/main/MAINTAINERS.md)
- **Governance:** [GOVERNANCE.md](https://github.com/ovn-kubernetes/dpu-simulator/blob/main/GOVERNANCE.md)

## Summary

dpu-simulator automates the deployment of simulated DPU environments, using
either VMs (libvirt) or containers (Kind), pre-configured with Kubernetes and
OVN-Kubernetes. It lets developers build and test DPU support without DPU
hardware. It currently supports OVN-Kubernetes DPU offload in an NVIDIA
BlueField 3-style setup, and aims to cover other DPUs over time.

## Relationship to OVN-Kubernetes

OVN-Kubernetes CI uses it to test DPU offload on Kind clusters: the DPU
offload lanes build dpu-simulator and use it to deploy OVN-Kubernetes in DPU
mode and run traffic flow tests
([workflow](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/2176eeb724e2852d0ea59ddc24cf4e5f32de9a52/.github/workflows/kind-dpu-offload.yml#L41-L46)).

## Adopters

| Project | Organization | Reference |
|---------|--------------|-----------|
| [OVN-Kubernetes](https://github.com/ovn-kubernetes/ovn-kubernetes) CI | OVN-Kubernetes | DPU offload CI lanes ([workflow](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/2176eeb724e2852d0ea59ddc24cf4e5f32de9a52/.github/workflows/kind-dpu-offload.yml#L41-L46)) |

## Maturity: Experimental

It meets the Experimental requirements.

**TODO to move to Incubating:**
- Add SPDX license headers and a license header check to CI.
- Get a second active maintainer.
- Add a `SECURITY.md` that routes reports to the OVN-Kubernetes security
  process.
- Make GitHub permissions match `MAINTAINERS.md` (`Venkat-Kunaparaju` has
  write access but is not listed).
- Then open a pull request to move this subproject to Incubating.

| Requirement (Experimental + Incubating) | Status |
|-------------|--------|
| Within the [subproject scope](../README.md#scope) | ✅ |
| Active maintainer or contributor (180 days) | ✅ |
| [Licensing requirements](../README.md#licensing) (Apache 2.0, DCO, third-party licenses) | ✅ |
| CNCF Code of Conduct | ✅ |
| README, CONTRIBUTING, MAINTAINERS.md with affiliations | ✅ |
| Used by OVN-Kubernetes or an organization | ✅ OVN-Kubernetes CI |
| 2+ active maintainers (180 days) | ❌ 1 active maintainer |
| 3+ merged pull requests (12 months) | ✅ |
| SPDX license headers | ⚠️ No SPDX license headers yet |
| CI on every pull request (incl. [license headers](../README.md#licensing)) | ⚠️ No license header check |
| Usage and architecture documentation | ✅ |
| Documented user-facing interfaces (API, CLI, configuration) | ✅ Configuration reference in the [README](https://github.com/ovn-kubernetes/dpu-simulator#configuration) |
| SECURITY.md routing to OVN-Kubernetes | ❌ No `SECURITY.md` |
| GitHub permissions match maintainers | ⚠️ `Venkat-Kunaparaju` has write access but is not listed in `MAINTAINERS.md` |
