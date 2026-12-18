# OVN-Kubernetes Subproject Maturity Levels

This document defines the maturity levels of OVN-Kubernetes subprojects and
the requirements for each. It is modeled on the
[Kubeflow subproject maturity requirements](https://github.com/kubeflow/community/blob/master/subprojects/maturity_requirements.md).

> **Subproject maturity levels are not CNCF maturity levels.** The levels
> in this directory (Experimental, Incubating, Graduated and so on) describe
> the maturity of each subproject within OVN-Kubernetes, and are decided by
> the OVN-Kubernetes Maintainers. They are separate from the
> [CNCF maturity levels](https://www.cncf.io/projects/) (Sandbox,
> Incubating and Graduated), which the CNCF Technical Oversight Committee
> assigns to OVN-Kubernetes as a whole. Subprojects do not have their own
> CNCF level: they are part of the OVN-Kubernetes CNCF project and share its
> CNCF status.

A subproject moves to a new level by a decision of the OVN-Kubernetes
Maintainers: the subproject's maintainers show that it meets the
requirements below, and the OVN-Kubernetes Maintainers approve the move,
following the [OVN-Kubernetes voting rules](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/GOVERNANCE.md#voting) (see
[Changing maturity level](README.md#changing-maturity-level)).

A subproject's level reflects its overall status. Individual APIs or features
within a subproject may have their own stability levels, which the
subproject documents.

A maintainer or contributor is **active** if, in the last 180 days, they
reviewed, merged or authored a change, or handled an issue or security
report. Routine maintenance, such as Go version and dependency updates and
CVE fixes, counts: a stable subproject does not need new features to stay
active.

The Experimental, Incubating and Graduated requirements are cumulative. If a
subproject stops meeting the requirements for its level, the OVN-Kubernetes
Maintainers review it, and may move it to a lower level or to Deprecated if
the gaps are not resolved within 180 days.

## Proposed

An application has been opened as a pull request in this repository and has
not been decided yet.

## Experimental

Not all pieces are in place, and the subproject may not be ready for wide
adoption. Feedback from users is welcome. Experimental subprojects may change
significantly or be deprecated.

### Requirements

- Within the [subproject scope](README.md#scope): related to Kubernetes
  networking, and building on or directly related to OVN-Kubernetes.
- At least one maintainer or contributor active in the last 180 days.
- The basic repository requirements from the
  [repository setup](README.md#repository-setup) checklist: the
  [licensing requirements](README.md#licensing) (Apache 2.0 license, DCO
  sign-off and third-party licenses), the
  [CNCF Code of Conduct](https://github.com/cncf/foundation/blob/main/code-of-conduct.md),
  and the `README.md`, `CONTRIBUTING.md` and `MAINTAINERS.md` files.

## Incubating

The subproject is actively developed and usable, and is on track for
Graduation. APIs and configuration may still change between releases.

### Requirements

- All Experimental requirements.
- Used by OVN-Kubernetes itself (as a dependency or in its CI), or by at
  least one organization.
- At least two active maintainers.
- At least three merged pull requests in the last 12 months, not counting
  bots.
- SPDX license headers on source files, as described in the
  [licensing requirements](README.md#licensing).
- CI that runs on every pull request (build, tests, lint and license
  headers).
- Documentation that explains how to install or use it, and its
  architecture.
- A `SECURITY.md` that routes vulnerability reports to the OVN-Kubernetes
  security process.
- GitHub permissions that match the maintainer list: the people who can
  approve and merge are the listed maintainers, whether access is granted
  through a GitHub team, as repository collaborators, with `CODEOWNERS` or
  with branch protection. The OVN-Kubernetes Maintainers may also have
  access, for oversight.
- Documented user-facing interfaces: the entry point for end users, such as
  its API, CRDs, command-line interface, configuration format or library
  API. If it provides Kubernetes CRDs, they follow the
  [Kubernetes API change guidelines](https://kubernetes.io/docs/concepts/overview/kubernetes-api/#api-changes),
  including alpha, beta and v1 policies.

## Graduated

The subproject is stable and production ready. It has regular versioned
releases, keeps backwards compatibility between releases, and guarantees a
documented upgrade path from one release to the next. Breaking changes are
rare and follow a documented deprecation process.

A Graduated subproject may also be feature-complete and receive mostly
maintenance changes, such as dependency updates and bug or security fixes;
it stays Graduated as long as it meets the requirements.

### Requirements

- All Incubating requirements.
- Adopted by at least three organizations, directly or through
  OVN-Kubernetes.
- Maintainers from at least two organizations.
- Versioned releases with a documented release process, and a history of
  regular releases.
- A documented feature or API lifecycle, and a history of following it.
- A documented upgrade process: how users upgrade between releases, and the
  backwards compatibility rules the subproject follows (for a library, for
  example, which releases may contain breaking API changes).
- A history of following the OVN-Kubernetes security policy.
- The repository is included in the OVN-Kubernetes
  [FOSSA](https://app.fossa.com/projects/git%2Bgithub.com%2Fovn-kubernetes%2Fovn-kubernetes)
  license scan, with no unresolved license issues.
- Recommended: security and dependency scanning enabled in the repository.

## Deprecated

Development has stopped, and no new features are planned. Only critical
security issues are expected to be fixed. Users get at least six months, or
two OVN-Kubernetes releases (whichever is later), before the subproject is
archived. The subproject states in its `README.md` when it will be archived.
A subproject that OVN-Kubernetes depends on is deprecated only with a
transition plan (new maintainers, a replacement, or bringing the code into
OVN-Kubernetes). See
[Deprecating and archiving a subproject](README.md#deprecating-and-archiving-a-subproject).

## Archived

The subproject is discontinued and its repository is archived (read-only) on
GitHub. It receives no further updates or releases.

## Changes to the maturity levels

Changes to these levels and requirements follow
[Changes to this process](README.md#changes-to-this-process).
