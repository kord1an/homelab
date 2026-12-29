# Projects and current work

Snapshot reviewed on 2026-12-29 against the private issue tracker, merged changes and operator notes. The issue and PR numbers are retained as source references. For the checks behind the outcomes, see the [operational case studies](case-studies.md).

## Recent work

| Period | Project | Outcome and source |
| --- | --- | --- |
| Late December | Debian 13 guest templates | Refreshed the VM and LXC bases. The operator confirmed successful bootstrap and access after reboot on representative clones. Issue #169, PR #172. |
| Late December | Recovery and backup reliability | Accepted a database and sample-media restore for Immich. Adjusted PBS offsite retention following a capacity incident and recorded successful scheduled nightly runs. Issues #150 and #164, PR #171. |
| December | Guest upgrades and maintenance | Completed the scoped Debian 13 guest upgrade work. Refined the Ansible maintenance flow and added a security-only automatic update policy with no automatic reboot. Issue #121, PR #168. |
| November | Container image upgrades | Reviewed and pinned selected application images in the existing Ansible and Compose workflow. Issue #127, PR #163. |
| November | NFS readiness | Added mount checks before deployment and a Docker startup check for selected hosts. The operator verified refusal with the wrong expected export and recovery after correcting it. Issue #83, PR #159. |
| October | Shared file access | Moved the file access service into the Compose workflow and handled write permissions on shared data separately. Issue #132, PRs #131 and #154. |

The earlier [architecture and backup overview](architecture.md) covers the platform these changes build on, including the Compose migration and the PBS/restic design.

## Next steps

| Project | Status |
| --- | --- |
| Full-host recovery (#139) | Open. Exercise a complete recovery chain in isolation, including guest data, external storage and application checks. |
| Isolated lab and IaC (#173–#175) | Planned. Establish a separate Proxmox and PBS lab, then use Terraform and Ansible to provision and configure a disposable Debian guest. |
| Bootstrap identity selection (#179) | Open. Verify that a newly bootstrapped guest uses the intended automation identity in the lab. |
| CI and approved updates (#161, #162, #176, #177) | Planned. Add image update proposals, PR checks and lab validation. Pilot approved updates with suitable recovery prerequisites. |
| Shared storage access (#158, #167) | Open. Review which clients and services need storage access and tighten permissions based on observed use. |

## Public examples

The public repository includes simplified NFS, Compose, bootstrap and package update examples. They passed controller-side checks. Deployment acceptance on a disposable host is still pending.
