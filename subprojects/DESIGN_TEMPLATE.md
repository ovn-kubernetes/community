# Design: <Project Name>

This is the template for a subproject's design document. Copy it to
`subprojects/<issue-number>-<project-name>/DESIGN.md`, next to the
application (`README.md`). It is based on the
[OVN-Kubernetes Enhancement Proposal (OKEP) template](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/docs/okeps/okep-4368-template.md),
adapted to describe a whole subproject.

A design document is required for every new subproject, whether started
from scratch or donated (see the [process](README.md)). For a donated
project that already has architecture documentation, a section may link to
it instead of repeating it. It is reviewed together with the application.
Diagrams are welcome. Fill in every section, and if a section does not
apply, say why.

## Problem statement

What problem does the subproject solve, and for whom? Why is a new
subproject the right way to solve it, rather than a change to OVN-Kubernetes
or to an existing subproject?

## Goals

- ...

## Non-goals

What the subproject will deliberately not do, especially things a reader
might expect it to do.

- ...

## User stories / use cases

Who uses the subproject (for example cluster administrators, operators,
developers or CI), and what do they do with it?

- As a ..., I want to ..., so that ...

## Architecture

### Overview

A high-level description of how the subproject works, with a diagram if
possible.

### Components

Each component (binary, controller, library, plugin, container image and so
on): what it does, where it runs, and how it communicates with the others.

### Interaction with OVN-Kubernetes and Kubernetes

How the subproject uses or is used by OVN-Kubernetes, and which Kubernetes
resources and APIs it reads or writes. Include:
- which OVN-Kubernetes APIs, CRDs, metrics, logs, databases or code it
  depends on, and how stable those interfaces are;
- whether OVN-Kubernetes or its CI will depend on it.

### Deployment

How the subproject is installed and run (for example a Go module, a CLI, a
container image, a Helm chart or a DaemonSet), and the environments it
supports.

## API and interface details

The APIs, CRDs, command-line interfaces, configuration files or library
interfaces the subproject provides. For each, describe its versioning, and
how breaking changes will be handled. CRDs must follow the
[Kubernetes API change guidelines](https://kubernetes.io/docs/concepts/overview/kubernetes-api/#api-changes).

## Implementation details

Language, main libraries and frameworks, repository layout, and any
important implementation choices.

## Security considerations

- **Privileges:** what permissions the subproject needs when it runs
  (Kubernetes RBAC, Linux capabilities, host access), and why.
- **Data handling:** what data it reads, stores or sends (for example
  cluster state, logs or credentials), where that data goes, and how it is
  protected.
- **Trust boundaries:** who can use or configure it, how they are
  authenticated and authorized, and what an attacker could do if a
  component were compromised.
- **External services:** any external services it connects to, such as
  cloud APIs or AI services, and what is sent to them.

## Dependencies

Third-party dependencies and their licenses, which must meet the
[licensing requirements](README.md#licensing), and any infrastructure the
subproject relies on.

## Testing details

Unit, integration and end-to-end tests: what they cover and how they run in
CI. For subprojects used by OVN-Kubernetes CI, how changes are tested
against OVN-Kubernetes.

## Documentation details

What user and developer documentation will exist, and where.

## Release and version compatibility

- How the subproject is released and versioned.
- Which OVN-Kubernetes (and Kubernetes) versions it supports, and how it
  handles version skew with OVN-Kubernetes.
- Backwards compatibility for its users across releases.

## Upgrades

- **Upgrading the subproject:** how users upgrade from one release to the
  next, whether they can skip releases, and whether running workloads or
  clusters are affected during the upgrade.
- **State and data migration:** any state the subproject stores (for
  example CRDs, configuration, databases or annotations), how it is migrated
  between versions, and how CRD storage versions are handled.
- **Rollback:** whether downgrading is supported, and if not, how a failed
  upgrade is recovered.
- **OVN-Kubernetes upgrades:** how the subproject behaves while
  OVN-Kubernetes itself is upgraded, including mixed versions of
  OVN-Kubernetes components during a rollout. OVN-Kubernetes supports
  upgrades from release N to N+1 in a fixed component order and does not
  support rollback (see the
  [OVN-Kubernetes upgrade design](https://ovn-kubernetes.io/master/design/upgrades/)).
  Subprojects that OVN-Kubernetes depends on, or that run alongside it in a
  cluster, must not break that model.
- **Testing:** how upgrades are tested, for example an upgrade job in CI.

## Risks, known limitations and mitigations

## Alternatives considered

Other approaches that were considered, and why they were not chosen.

## References

Links to related OKEPs, issues, mailing list threads and prior art.
