# Application Form: <Project Name>

This is the template for proposing a new OVN-Kubernetes subproject. It is
modeled on the
[Kubeflow subproject application form](https://github.com/kubeflow/community/blob/master/subprojects/TEMPLATE.md).

Copy this file to `subprojects/<issue-number>-<project-name>/README.md`, and
follow either:
- the [process to become a subproject](README.md#process-to-become-a-subproject),
  for an existing project that is donated: fill in **all sections**; or
- the [process to create a new subproject](README.md#process-to-create-a-new-subproject),
  for a project started from scratch: fill in only the sections marked
  **(all projects)**.

In both cases, add a `DESIGN.md` in the same directory, written from
[DESIGN_TEMPLATE.md](DESIGN_TEMPLATE.md).

Leave a field blank only if it does not apply, and briefly say why. The
OVN-Kubernetes Maintainers use the completed form as the main input for
their decision, so specific answers make the review easier.

## Proposal (all projects)

1. **Submitter name**
1. **Submitter's relationship to the project / title**
1. **Sponsor** (an OVN-Kubernetes Maintainer or Area Maintainer)
1. **Project name**
1. **Short description / functionality**
1. **Why is this project valuable to the OVN-Kubernetes community?**
1. **Why is it beneficial for this project to be part of OVN-Kubernetes?**
1. **Fit with the [subproject scope](README.md#scope):** how is the project
   related to Kubernetes networking, and how does it build on, or relate
   directly to, OVN-Kubernetes? Is it a library OVN-Kubernetes uses,
   tooling for users or operators, test infrastructure, or an integration?
   Will OVN-Kubernetes or its CI use it?
1. **Project scope:** what is in scope for the project, and what is out of
   scope?
1. **Design:** link to the design document, `DESIGN.md` in this directory,
   written from [DESIGN_TEMPLATE.md](DESIGN_TEMPLATE.md). Required for all
   projects. Donated projects with existing architecture documentation may
   link to it from `DESIGN.md` for the sections it covers.
1. **Vendor neutrality:** which organizations contribute or plan to
   contribute, and how decisions are made
1. **CI/CD infrastructure requirements:** what CI the project needs, and any
   infrastructure it depends on
1. **Security profile:** how security reports will be handled, and the
   privileges the project needs when it runs
1. **Authorization and isolation mechanisms** (if it runs in a cluster)
1. **Project roadmap**
1. **Other information**

## Maintainers (all projects)

| Name | GitHub | Affiliation |
|------|--------|-------------|
| | | |

## OVN-Kubernetes checklist (all projects)

1. **Overlap with existing OVN-Kubernetes components or subprojects**
   - [ ] Yes (please list them)
   - [ ] No

1. **Used by OVN-Kubernetes**
   - [ ] As a dependency
   - [ ] In CI
   - [ ] Planned
   - [ ] No

1. **Uses OVN-Kubernetes**
   - [ ] Depends on its code or APIs (for example its Go packages or CRDs)
   - [ ] Deploys, operates or tests it
   - [ ] Analyzes or troubleshoots it
   - [ ] Planned
   - [ ] No

   At least one of **Used by OVN-Kubernetes** or **Uses OVN-Kubernetes**
   must apply for the project to be within the
   [subproject scope](README.md#scope).

1. **Requested maturity level** (see
   [maturity_requirements.md](maturity_requirements.md)). Projects started
   from scratch begin at Experimental.
   - [ ] Experimental
   - [ ] Incubating
   - [ ] Graduated

## Existing project details (donated projects)

### CNCF short checklist

- [ ] All project metadata and resources are vendor-neutral
- [ ] Governance structure
- [ ] Contributing guide
- [ ] Public list of adopters

### Background

1. **Adoption:** known users and organizations
1. **License:** must be Apache 2.0, or relicensed to it (see
   [Licensing](README.md#licensing))
1. **Third-party licenses:** dependencies that are not under Apache 2.0,
   their licenses, and whether they meet the
   [CNCF Allowed Third-Party License Policy](https://github.com/cncf/foundation/blob/main/policies-guidance/allowed-third-party-license-policy.md)
1. **Current home:** current repository and organization, and whether it is
   part of another open source foundation (for example the Linux Foundation,
   Apache or CNCF)
1. **Copyright and trademark:** who holds the copyright and any trademarks,
   and confirmation that they agree to transfer the trademark and logo
   assets to the Linux Foundation, as the
   [CNCF charter](https://github.com/cncf/foundation/blob/main/charter.md#11-ip-policy)
   requires for projects added to the CNCF (see the
   [CNCF standards for incoming subprojects](https://contribute.cncf.io/projects/lifecycle/subprojects/#what-standards-does-an-incoming-subproject-need-to-meet))
1. **Governance structure**
1. **GitHub repository**
1. **Website**
1. **Installation documentation**
1. **Project documentation**
1. **First release date**
1. **Project meeting times and notes** (if any)

### Engineering and code quality

1. **Architecture documentation:** link to the project's existing
   architecture or design documentation, if any (`DESIGN.md` may link to
   it).
1. **AI-assisted development:** was the project written largely with AI
   tools, for example generated code with little human design or review
   ("vibe coded")? Roughly how much of the code is AI-generated?
1. **Code ownership:** how do the maintainers make sure they understand,
   review and can maintain all of the code, including any AI-generated
   parts? Can they explain its design and behavior?
1. **Testing:** what tests exist (unit, integration, end-to-end), what do
   they cover, and do they run in CI?
1. **AI guidelines:** does the project agree to follow the
   [OVN-Kubernetes AI Guidelines](https://github.com/ovn-kubernetes/ovn-kubernetes/blob/master/CONTRIBUTING.md#ai-guidelines)
   for future contributions, including disclosure of AI-assisted changes?

### Metrics

- Number of maintainers and their affiliations
- Number of releases in the last 12 months
- Number of merged pull requests in the last 12 months (not counting bots),
  and number of contributors
- Number of users or adopters
- Number of forks and stars
- Number of downloads (images, Go module or packages), if known

### Current state

1. **Repository files:** README, CONTRIBUTING, CODE_OF_CONDUCT,
   MAINTAINERS.md, SECURITY
   - [ ] All present
   - [ ] Some missing (please list them)

1. **DCO sign-off on all commits** (required at every level)
   - [ ] Yes
   - [ ] No (will be required from acceptance)

1. **SPDX license headers** (required from Incubating)
   - [ ] Yes
   - [ ] No (will be added after acceptance)

1. **CI on every pull request** (build, tests, lint, license headers)
   - [ ] Yes
   - [ ] No

1. **Release process**
   - [ ] Automated
   - [ ] Semi-automated
   - [ ] Not automated
   - [ ] No releases yet

1. **Installation documentation quality**
   - [ ] Good
   - [ ] Fair
   - [ ] Missing
