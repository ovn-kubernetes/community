# OVN-Kubernetes Subprojects

This directory contains the list of OVN-Kubernetes subprojects, the criteria
for their maturity levels, and the processes for creating, adding, promoting,
deprecating and archiving subprojects. It is modeled on the
[Kubeflow subproject process](https://github.com/kubeflow/community/tree/master/subprojects).

- The current subprojects and their maturity levels are listed in
  [PROJECTS.md](PROJECTS.md).
- The criteria for each maturity level are defined in
  [maturity_requirements.md](maturity_requirements.md).
- Each subproject has its own directory here, with a `README.md` describing
  it, and a `DESIGN.md` for subprojects that went through this process.
  Legacy subprojects link to their existing design documentation instead.
- New applications use [TEMPLATE.md](TEMPLATE.md) for the application and
  [DESIGN_TEMPLATE.md](DESIGN_TEMPLATE.md) for the design document.

> **Subproject maturity levels are not CNCF maturity levels.** The levels
> in this directory (Experimental, Incubating, Graduated and so on) describe
> the maturity of each subproject within OVN-Kubernetes, and are decided by
> the OVN-Kubernetes Maintainers. They are separate from the
> [CNCF maturity levels](https://www.cncf.io/projects/) (Sandbox,
> Incubating and Graduated), which the CNCF Technical Oversight Committee
> assigns to OVN-Kubernetes as a whole. Subprojects do not have their own
> CNCF level: they are part of the OVN-Kubernetes CNCF project and share its
> CNCF status.

## What is a subproject

A subproject is a repository in the
[ovn-kubernetes GitHub organization](https://github.com/ovn-kubernetes) that
is developed under OVN-Kubernetes governance and is within the
[scope](#scope) below. Repositories that only hold organization metadata
(`community`, `.project`, `.github`) are not subprojects.

## Scope

Every subproject must be part of the OVN-Kubernetes ecosystem:

- It is related to **Kubernetes networking**, and
- it **builds on, or is directly related to, OVN-Kubernetes**. For example:
  - a library that OVN-Kubernetes uses, such as an OVSDB client;
  - tooling for OVN-Kubernetes users, operators or developers, such as
    observability tools, command-line tools, web consoles or dashboards,
    and troubleshooting or simulation tools;
  - test infrastructure for OVN-Kubernetes, such as traffic flow test
    suites;
  - an integration that extends OVN-Kubernetes or connects it to other
    networking systems.

Projects that do not meet both conditions, for example general-purpose tools
that are unrelated to Kubernetes networking or to OVN-Kubernetes, are not
eligible to become subprojects, however useful they are. A subproject that
drifts out of scope may be
[deprecated and archived](#deprecating-and-archiving-a-subproject).

## Governance

- Subprojects follow the
  [OVN-Kubernetes governance](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/GOVERNANCE.md),
  the [CNCF Code of Conduct](https://github.com/cncf/foundation/blob/main/code-of-conduct.md)
  and the
  [OVN-Kubernetes security policy](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/SECURITY.md).
  A subproject may have its own `GOVERNANCE.md` for day-to-day matters, as
  long as it does not conflict with the OVN-Kubernetes governance.
- Each subproject has its own maintainers, listed in its `MAINTAINERS.md`
  file with their affiliation. They decide day-to-day
  matters for the subproject, such as reviews, merges, releases and roadmap.
- The OVN-Kubernetes Maintainers have oversight of all subprojects. They
  decide on creating, accepting, promoting, deprecating and archiving
  subprojects, and resolve disputes that subproject maintainers cannot
  resolve. These decisions follow the
  [OVN-Kubernetes voting rules](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/GOVERNANCE.md#voting): they are normally made by lazy consensus of the
  OVN-Kubernetes Maintainers, with a vote when needed, after a comment
  period of at least one week.

## Licensing

All subprojects must meet these licensing requirements (SPDX source file
headers from the Incubating level), which follow the
[CNCF intellectual property policy](https://github.com/cncf/foundation/blob/main/charter.md#11-ip-policy):

- **Project license:** the subproject is licensed under
  [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), with a
  `LICENSE` file in the repository. Code donated to the organization must
  already be under Apache 2.0, or be relicensed to it.
- **Source file headers (from Incubating):** source files carry the SPDX
  license header used across OVN-Kubernetes:
  ```
  SPDX-FileCopyrightText: Copyright The OVN-Kubernetes Contributors
  SPDX-License-Identifier: Apache-2.0
  ```
  The copyright line may name OVN-Kubernetes, the subproject, or both: any
  of `Copyright The OVN-Kubernetes Contributors`,
  `Copyright The <Subproject> Contributors` or
  `Copyright The OVN-Kubernetes <Subproject> Contributors` is accepted, used
  consistently within a repository.
  Existing copyright notices from original authors (for example in donated
  code) must be kept; the SPDX header is added alongside them. A CI check
  enforces the header on every pull request. Experimental subprojects are
  encouraged to add the headers early.
- **Contributions:** all commits carry a Developer Certificate of Origin
  (DCO) sign-off.
- **Third-party dependencies:** dependencies must follow the
  [CNCF Allowed Third-Party License Policy](https://github.com/cncf/foundation/blob/main/policies-guidance/allowed-third-party-license-policy.md).
  Dependencies under Apache 2.0 need no further review. Dependencies under
  the licenses on the CNCF allowlist (such as MIT, BSD and ISC) are allowed
  if they are kept unmodified in a designated third-party folder (for
  example `vendor/`) or fetched at build time, and are widely used outside
  the CNCF. Any other license needs an exception approved by the CNCF
  Governing Board before the dependency is added.
- **Attribution:** third-party license and notice files are kept with the
  code they apply to, and should be included in distributed artifacts such
  as container images.
- **Copyright and trademarks:** for donated projects, the copyright holders
  agree to the move, and trademark and logo assets are transferred to the
  Linux Foundation, as the CNCF charter requires.

## Process to create a new subproject

A new subproject can also be started from scratch in the organization, rather
than donated. Because there is no existing code, adoption or release history
yet, the proposal is lighter than a donation application, and the new
subproject starts at the **Experimental** level, whose requirements a new
repository can meet from the start. It then grows into the higher levels.

1. Open a GitHub issue in this repository describing the proposed
   subproject.
2. The proposal must have a **sponsor** among the OVN-Kubernetes Maintainers
   or Area Maintainers (who may be the proposer), and at least one initial
   maintainer.
3. Open a pull request in this repository that adds
   `subprojects/<issue-number>-<project-name>/README.md`, using
   [TEMPLATE.md](TEMPLATE.md). Fill in only the sections marked
   **(all projects)**. The other sections apply to donated projects. Add the
   project to [PROJECTS.md](PROJECTS.md) with the status **Proposed**.
   - Include the subproject's design in the same directory, as
     `subprojects/<issue-number>-<project-name>/DESIGN.md`, written from
     [DESIGN_TEMPLATE.md](DESIGN_TEMPLATE.md). It covers the architecture,
     how the subproject interacts with OVN-Kubernetes and Kubernetes, its
     APIs, security considerations, testing, version compatibility and
     upgrades. The
     design is reviewed together with the proposal.
4. Announce the proposal on the
   [developer mailing list](https://groups.google.com/g/ovn-kubernetes), in
   the [#ovn-kubernetes Slack channel](https://cloud-native.slack.com/archives/C08452HR8V6)
   and at a community meeting, and allow at least one week for comments.
5. The OVN-Kubernetes Maintainers decide, following the
   [OVN-Kubernetes voting rules](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/GOVERNANCE.md#voting). If the proposal is accepted:
   - a repository is created for the subproject in the organization;
   - a tracking issue is opened in that repository with the
     [repository setup](#repository-setup) checklist (maintainers file,
     permissions, contributing guide, Code of Conduct, security policy,
     licensing and CI), and the subproject maintainers work through it;
   - the subproject is listed as **Experimental**.

## Process to become a subproject

Projects outside the organization can apply to become an OVN-Kubernetes
subproject, for example by donating an existing repository. Each application
lives in its own directory, `subprojects/<issue-number>-<project-name>/`,
where `<issue-number>` is the GitHub issue created in step 1. The directory
contains a `README.md`, which is a filled-in copy of [TEMPLATE.md](TEMPLATE.md),
and a `DESIGN.md`, written from [DESIGN_TEMPLATE.md](DESIGN_TEMPLATE.md).

Acceptance is at the discretion of the OVN-Kubernetes Maintainers and is not
guaranteed.

1. Open a GitHub issue in this repository describing the proposal.
2. Find a **sponsor** among the OVN-Kubernetes Maintainers or Area
   Maintainers, who confirms that the project is within the
   [scope](#scope).
3. Present the project, ideally with a demo, at an OVN-Kubernetes community
   meeting.
4. Open a pull request in this repository that:
   - adds `subprojects/<issue-number>-<project-name>/README.md`, a filled-in
     copy of [TEMPLATE.md](TEMPLATE.md). The application must describe how
     the project was developed, including any significant use of AI tools,
     and how its maintainers review and own the code;
   - adds a `DESIGN.md` in the same directory, written from
     [DESIGN_TEMPLATE.md](DESIGN_TEMPLATE.md). If the project already has
     architecture documentation, `DESIGN.md` may link to it for the
     sections it covers, instead of repeating it;
   - adds the project to [PROJECTS.md](PROJECTS.md) with the status
     **Proposed**.
5. Announce the proposal on the
   [developer mailing list](https://groups.google.com/g/ovn-kubernetes), in
   the [#ovn-kubernetes Slack channel](https://cloud-native.slack.com/archives/C08452HR8V6)
   and at a community meeting, and allow at least one week for comments.
6. The OVN-Kubernetes Maintainers decide, following the
   [OVN-Kubernetes voting rules](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/GOVERNANCE.md#voting). The pull request is merged if the
   proposal is accepted, with the project listed as **Experimental** (or
   another level if it already meets that level's requirements), or closed
   if it is not.
7. After acceptance, the repository is transferred to, or created in, the
   organization. A tracking issue is opened in it with the
   [repository setup](#repository-setup) checklist (maintainers file,
   permissions, contributing guide, Code of Conduct, security policy,
   licensing and CI), and the subproject maintainers work through it.

## Legacy subproject lifecycle

Before this process existed, people who wanted to donate a project to the
OVN-Kubernetes organization presented it at a community meeting. It was
accepted by consensus on the
[developer mailing list](https://groups.google.com/g/ovn-kubernetes), or
through an OVN-Kubernetes Enhancement Proposal (OKEP).

The existing subprojects joined this way, so their directories are named
`<project-name>/`, without an issue number:

| Subproject | How it joined |
|------------|---------------|
| [libovsdb](libovsdb/README.md) | Maintained alongside OVN-Kubernetes in the earlier `ovn-org` organization, and moved with it to the `ovn-kubernetes` organization. |
| [kubernetes-traffic-flow-tests](kubernetes-traffic-flow-tests/README.md) | Proposed on the developer mailing list in December 2024 and moved into the organization after no objections were raised ([thread](https://groups.google.com/g/ovn-kubernetes/c/Bh95QWVBaJ0)). |
| [ovn-kubernetes-mcp](ovn-kubernetes-mcp/README.md) | Accepted through [OKEP-5494](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/docs/okeps/okep-5494-ovn-kubernetes-mcp-server.md). |
| [dpu-simulator](dpu-simulator/README.md) | Donated from a maintainer's personal repository, accepted by consensus on the developer mailing list ([thread](https://groups.google.com/g/ovn-kubernetes/c/M7aaiddx-dU)). |

From now on, new subprojects follow the
[process to become a subproject](#process-to-become-a-subproject) or the
[process to create a new subproject](#process-to-create-a-new-subproject).

## Repository setup

After a project is accepted, open a tracking issue in the subproject's
repository with the following checklist. Items not marked otherwise are
required from the Experimental level.

### Repository compliance

- [ ] `MAINTAINERS.md` lists the maintainers with their GitHub handle and
      affiliation
- [ ] (required from Incubating) GitHub permissions match the maintainers:
      only the listed maintainers (and the OVN-Kubernetes Maintainers, for
      oversight) can approve and merge, through a GitHub team,
      collaborators, `CODEOWNERS` or branch protection
- [ ] `CONTRIBUTING.md` describes how to contribute
- [ ] `CODE_OF_CONDUCT.md` references the
      [CNCF Code of Conduct](https://github.com/cncf/foundation/blob/main/code-of-conduct.md)
- [ ] (required from Incubating) `SECURITY.md` routes vulnerability
      reports to the OVN-Kubernetes security process
- [ ] `GOVERNANCE.md`, if present, follows the OVN-Kubernetes governance
- [ ] Apache 2.0 `LICENSE`, DCO sign-off and third-party dependency
      licenses meet the [licensing requirements](#licensing)
- [ ] (required from Incubating) SPDX license headers on source files

### CI and code quality

- [ ] (required from Incubating) GitHub Actions run on every pull request:
      build, tests, lint and license header check
- [ ] The full test suite passes in the new location
- [ ] (recommended for Graduated) Security and dependency scanning are
      enabled
- [ ] (required for Graduated) The repository is included in the
      OVN-Kubernetes FOSSA license scan

### References and communication

- [ ] [PROJECTS.md](PROJECTS.md) and the subproject's directory here are up
      to date
- [ ] Links, installation instructions and container images point to the new
      location
- [ ] The move is announced on the mailing list, in Slack and at a
      community meeting

## Changing maturity level

Subproject maintainers request a change of maturity level by opening a pull
request that updates [PROJECTS.md](PROJECTS.md) and the subproject's
`README.md`, explaining how the subproject meets the requirements in
[maturity_requirements.md](maturity_requirements.md). The OVN-Kubernetes
Maintainers decide, following the [OVN-Kubernetes voting rules](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/GOVERNANCE.md#voting).

If a subproject stops meeting the requirements for its level, the
OVN-Kubernetes Maintainers review it, and may move it to a lower level or to
**Deprecated** if the gaps are not resolved within 180 days.

## Deprecating and archiving a subproject

A subproject may be deprecated when it is superseded, out of scope, or no
longer maintained, for example when it has had no maintainer activity for 180
days or has fewer active maintainers than its level requires.

A subproject that OVN-Kubernetes depends on (as a dependency or in its CI)
is not deprecated or archived without a transition plan, such as finding
new maintainers, replacing the dependency, or bringing the code into
OVN-Kubernetes.

1. Anyone may propose deprecating a subproject by opening a pull request that
   changes its status to **Deprecated** in [PROJECTS.md](PROJECTS.md) and its
   `README.md`, explaining why. For a subproject that OVN-Kubernetes depends
   on, the pull request includes the transition plan.
2. The subproject maintainers are given at least two weeks to respond, then
   the OVN-Kubernetes Maintainers decide, following the
   [OVN-Kubernetes voting rules](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/GOVERNANCE.md#voting).
3. Once deprecated, the subproject states in its `README.md` that it is
   deprecated and when it will be archived. Users get at least six months,
   or two OVN-Kubernetes releases (whichever is later), before archiving.
   Only critical security fixes are expected during this time.
4. After that period, the OVN-Kubernetes Maintainers archive the repository
   on GitHub (read-only), and its status changes to **Archived**.

## Changes to this process

Changes to this process, the template or the maturity requirements may be
proposed by any community member through a pull request to this
repository. The pull request is announced on the
[developer mailing list](https://groups.google.com/g/ovn-kubernetes), in the
[#ovn-kubernetes Slack channel](https://cloud-native.slack.com/archives/C08452HR8V6) and at an OVN-Kubernetes community meeting. Changes are open for comments for at
least one week, then decided by the OVN-Kubernetes Maintainers following the
[OVN-Kubernetes voting rules](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/GOVERNANCE.md#voting).
