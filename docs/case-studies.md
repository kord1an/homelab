# Operational case studies

These examples describe changes in the private homelab and the checks recorded during rollout. The public Ansible examples remain small enough to run and review separately.

## Keeping Compose deployments off the wrong filesystem

Applications use both local configuration and shared NFS data. If a mount is missing, a valid-looking directory can still point to the guest's local disk. A deployment that writes there can run with incomplete data or fill that disk.

The deployment preflight compares the exact mount point, filesystem type, expected export and read/write mode against the mount table before it prepares application directories. Compose bind mounts also disable automatic creation of missing host paths. A systemd pre-start check covers Docker daemon restarts on selected hosts, where container restart policies can otherwise start applications outside Ansible.

The operator reported that a deliberately incorrect expected export blocked deployment without changes, and later blocked Docker startup in a controlled test. Restoring the correct expectation let Docker start and services recover. This exercised the rejection path and recovery from that configuration mismatch. A mount-table check alone cannot show whether a mounted share is still responsive. Full host boot and NAS outage tests remain open. (Issue #83, PR #159.)

## Checking recovery beyond a successful backup

Local PBS covers guest backups. Separate restic jobs copy selected recovery data offsite. Application data on NFS has its own backup scope, so recovering a guest and recovering its external data are separate steps.

After scheduled jobs reported failures during a capacity incident, the PBS offsite retention policy was shortened. The operator ran maintenance and checked retained recovery points. Three consecutive scheduled nightly runs then completed successfully. (Issue #164, PR #171.)

For Immich, the operator imported the offsite SQL dump into an isolated test instance, verified login and metadata, and opened representative photos and video restored from the same recovery point. The test established that the application could use the recovered database and sampled media. Restoring the whole library, measuring its recovery time and rebuilding a complete application host with external dependencies remain separate tests. (Issues #150 and #139.)

## Refreshing the Debian guest baseline

The Debian 13 work covered upgrades for selected existing guests and separate templates for new VMs and LXCs. Representative clones were bootstrapped and checked after reboot. The VM clone also had security-only automatic updates enabled, with automatic reboot disabled. The rollout runbook records the distinction between checks on the representative clones and preparation of additional template copies.

The next exercise is to provision a disposable Debian guest in a separate lab and repeat the bootstrap and application checks there before tying them into CI. (Issues #121, #169 and #175, PRs #168 and #172.)
