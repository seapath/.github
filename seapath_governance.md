# Overview

The SEAPATH project is governed in a transparent, accessible way for the benefit of the community. All participation in the SEAPATH project is open and not bound to corporate affiliation. Participants are bound to the project's Code of Conduct.

### Project Owner

SEAPATH is part of the [LF Energy Foundation](https://www.lfenergy.org/), a project of The Linux Foundation that supports open source innovation projects within the energy and electricity sectors.

### Technical Charter

The Project's [Technical Charter][technical-charter] sets forth the responsibilities and procedures for technical contribution to, and oversight of, the SEAPATH Project.

[technical-charter]: https://github.com/lf-energy/foundation/blob/main/project_charters/seapath_charter.pdf

# Project roles

## Contributor

The contributor role is the starting role for anyone participating in the SEAPATH project and wishing to contribute code.

### Process for becoming a contributor

Review the Contribution Guidelines to ensure your contribution is in line with the project's coding and styling guidelines.
Submit your code as a PR with the appropriate DCO signoff.
Have your submission approved by the committer(s) and merged into the codebase.

## Committer

Committers are contributors who have made several valuable contributions to the project and are now relied upon to both write code directly to the repository and screen the contributions of others. In many cases, they are programmers, but it is also possible that they contribute in a different role. Typically, a committer will focus on a specific aspect of the project and bring a level of expertise and understanding that earns them the respect of the community and the project owner. A committer cannot validate his own contribution

The list of Committers and their repository assignments is maintained in [COMMITTERS.md](COMMITTERS.md).

### Process for becoming a committer

Show your experience with the codebase through contributions and engagement on the community channels.
To request to become a Committer, open a pull request adding your name and repository assignments to [COMMITTERS.md](COMMITTERS.md), and invite all existing Committers to vote on the request.
A majority of the existing Committers must approve the request before the pull request is merged. Ask whoever manages GitHub permissions to update the committers team on GitHub.

### Responsibilities

The project is split into several repositories. There is at least one Committer in charge of each repository. By "in charge", we mean:
-   best effort to review the pull request,
-   best effort to resolve issues,
-   building and publishing the releases, including writing the release notes and informing the community,

### When does a committer lose committer status

If a Committer is unable to perform their responsibilities, they must contact the TSC through [SEAPATH-TSC@lists.lfenergy.org](mailto:SEAPATH-TSC@lists.lfenergy.org) to arrange coverage by another Committer.

A Committer may resign and choose emeritus status. A Committer may also be removed by majority approval of the other existing Committers.

When a Committer resigns or is removed, update the active assignments in [COMMITTERS.md](COMMITTERS.md), arrange coverage of their responsibilities, and notify whoever manages GitHub permissions to update the committers team. Record emeritus status in COMMITTERS.md if the former Committer chooses to be listed.

### Annual review of Committers

At least once a year, the TSC will organize a vote of existing Committers on a proposal to confirm or update the Committer list and repository assignments. All existing Committers will be invited to participate. The TSC may organize additional votes when needed.

A proposal to confirm the current list or change assignments requires approval by a majority of the existing Committers. A failed confirmation does not by itself change anyone's status or assignments. Each admission or removal must be decided separately under the approval requirements above; a Committer does not vote on their own removal.

Record approved changes in [COMMITTERS.md](COMMITTERS.md) and update GitHub permissions as needed.

## Lead

The project committers will elect a lead (and optionally a co-lead) who will be the primary point of contact for the SEAPATH project and representative to the TAC upon becoming an Active stage project. The lead(s) will be responsible for the overall project health and direction, coordination of activities, and working with other projects and committees as needed for the continued growth of the project.

## Technical Steering Committee

The Technical Steering Committee (TSC) is composed of voting members elected by the active Committers as described in the project’s Technical Charter. The TSC is responsible for the technical direction of the project.

### TSC Chair

The TSC will hold a regular Chair election once per calendar year, preferably at its first meeting of the year. The election follows the [TSC voting rules](#conflict-resolution-and-voting).

The incumbent may be re-elected without a limit on the number of terms and continues to serve until resignation or replacement by the TSC, in accordance with the Technical Charter. The TSC may hold an additional election if the Chair resigns or the TSC decides to replace the Chair.

### Members
SEAPATH TSC voting members are:
- RTE: Bastien Desbos
- GE Vernova: David Macdonald
- Savoir-faire Linux: Eloi Bail
- Schneider Electric: Camille Bloch
- Welotec: Jan Hille

# Release Process

Project releases will occur on a scheduled basis as agreed to by the committers.

# Conflict resolution and voting

While the Project aims to operate as a consensus-based community, if any TSC decision requires a vote to move the Project forward, the voting members of the TSC will vote on a one vote per voting member basis.

A quorum for a TSC meeting requires at least 50% of all TSC voting members to be present. The TSC may meet without a quorum, but it cannot make decisions at that meeting.

Except for the cases below, a decision by vote at a meeting requires a majority of the voting members in attendance, provided a quorum is met. A decision by electronic vote without a meeting requires a majority of all TSC voting members.

As specified in the Technical Charter:
- A license exception requires a two-thirds vote of the entire TSC (section 7.c).
- An amendment to the Charter requires a two-thirds vote of the entire TSC and approval by LF Projects (section 8.a).

The preferred way to vote is to create a poll [here](https://lists.lfenergy.org/g/SEAPATH-tsc/addpoll).

### Decision procedures

| Decision | Process | Approval requirement | Source |
| --- | --- | --- | --- |
| Code contributions | Committer review | At least one eligible Committer approval and the other Code Review requirements. | [Code Review](CONTRIBUTING.md#code-review) |
| TSC decisions other than the exceptions below, when a vote is required | TSC vote | At a meeting with a quorum, a majority of TSC voting members in attendance; by electronic vote without a meeting, a majority of all TSC voting members. | [Technical Charter §3][technical-charter] |
| License exceptions | TSC vote | Two-thirds of the entire TSC. | [Technical Charter §7.c][technical-charter] |
| Charter amendments | TSC vote and LF Projects approval | Two-thirds of the entire TSC and approval by LF Projects. | [Technical Charter §8.a][technical-charter] |
| Adding a Committer | Vote of existing Committers | A majority of existing Committers. | [Technical Charter §2.c.iii][technical-charter] |
| Removing a Committer | Vote of the other existing Committers | A majority of the other existing Committers. | [Technical Charter §2.c.iii][technical-charter] |
| Confirming the current Committer list or changing assignments during a review | Vote of existing Committers | A majority of existing Committers. | Project procedure: [Annual review of Committers](#annual-review-of-committers) |

# Communication

This project, just like all of open source, is a global community. In addition to the Code of Conduct, the SEAPATH project will keep all communication on open channels (mailing list, slack).
