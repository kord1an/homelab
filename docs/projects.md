# Projects and current work

Reviewed on 2026-10-28 against the private repository, recent merged changes and its live issue tracker. Issue numbers below are traceability references to that private tracker, not links to a public backlog. Descriptions omit private names and addressing. An open issue is not automatically work currently in progress; a closed issue alone is not runtime evidence.

## Delivered in the private lab

| Project | Recorded outcome | Evidence and limits |
| --- | --- | --- |
| Compose migration | Application definitions moved to dedicated templates with shared Ansible deployment tasks; legacy deployment paths retired | Operator acceptance for working services and unchanged repeat deployments is recorded in #101; #123 covers the later workload migration. The public role is a smaller adaptation, not that complete implementation. |
| Backup deployment | Local PBS and encrypted offsite restic protection, scheduled overnight runs, shared retention and maintenance | #122, #136, #138 and #149 record deployment acceptance. The operator also confirms successful overnight execution. Comprehensive recovery remains separate. |
| Infrastructure documentation | Current architecture and responsibilities documented; outdated inventory and upgrade instructions reviewed | #147 and #140, supported by current source documentation and inventory changes. Documentation is not a live health check. |

Separate device-backup storage/share configuration is also integrated in the private source (#144 and subsequent configuration changes). This records configuration work, not a claim that every device has passed restore acceptance.

## Current public work

Review the basic Ansible roles one at a time and keep the public examples aligned with the lab. Local lint, syntax and synthetic checks have passed; disposable-host acceptance of these simplified examples is still pending. The private lab's deployed services and the public examples have separate validation status.

## Open work in the private tracker

| Follow-up | Status recorded in the tracker |
| --- | --- |
| Safe application directory creation on NFS (#83) | Open implementation follow-up: confirm the intended mounted source before writing data directories |
| Monitoring and notifications (#10, #130) | Open: define useful metrics/alerts and evaluate notification delivery; no replacement mail provider is claimed |
| Core reproducibility and guest upgrades (#120, #121) | Planned: small host-by-host work, with migration and recovery checks before cutover |
| Full-host and Immich application recovery (#139, #150) | Deferred by owner decision. Existing targeted recovery evidence remains valid within its recorded scope |

This is a selected project summary, not a copy of every private issue. Status should be updated when new operator evidence or accepted implementation changes the outcome.
