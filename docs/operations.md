# Working with the examples

Read one playbook and its role before choosing a host. All examples target Debian systems with working SSH and privilege escalation. The public inventory is fictional. No infrastructure execution was performed while preparing this version.

## Local preparation

Install Ansible and the collections pinned in `ansible/requirements.yml`. Docker Engine and its Compose plugin are additional prerequisites for the application examples.

The examples have passed local lint, syntax and synthetic checks. They have not been deployed and accepted on a disposable host. Docker Compose configuration validation was skipped because the CLI/plugin was unavailable during those checks.

Inspect the example inventory without connecting to hosts:

```bash
ansible-inventory --graph
```

For deployment, prepare an ignored private inventory and select one disposable host first. Preview the change with:

```bash
ansible-playbook -i ansible/inventory/private/hosts.yml ansible/playbooks/nfs-client.yml --limit app-node --check --diff
```

Replace the alias with the one you selected. Check mode can help review a change, but does not establish working mounts, application health or recovery. Before a normal run, review the inputs and decide how to verify the service and recover from a failed change.

## NFS server and client

Set `nfs_server_exports` to explicit existing paths and clients. Paths are not created and their data permissions are not modified. The server manages `/etc/exports.d/portfolio.exports`; it leaves `/etc/exports` and other snippets in place. Check for conflicting existing exports before deployment. Defaults are read-only with root squashing; wildcard clients and `no_root_squash` are rejected.

For clients, set `nfs_client_server` and `nfs_client_mounts` with the NFSv4-visible source path and a mount point directly under `/mnt`. The client installs `nfs-common`, creates mount points and maintains `/etc/fstab`. It does not remove stale mounts, change export permissions or prepare application subdirectories. Confirm the exact mounted source after deployment.

Empty lists mean no action. Removing an item or clearing a list does **not** unexport or unmount an existing share; retire it explicitly in a separate reviewed operation.

## Docker Compose

Docker Engine and its Compose plugin must already exist. Enable `uptime-kuma` or `gotify` in `docker_compose_stacks`, supply a loopback `docker_compose_bind_address` and review the relevant image reference. Gotify deliberately has no default image reference. Uptime Kuma's pinned tag is carried from the earlier example; it is not a claim of a current or security-reviewed release.

Each application has its own Compose template. The role creates local data and definitions under `/opt/portfolio-compose`, then starts a separate Compose project. There is no Docker socket mount, reverse proxy, SSO or external storage in these templates. Use a private SSH tunnel for access, complete initial application setup and change default credentials before considering broader exposure.

The deployment root must be new or already marked as managed by this role. Do not use it for existing deployments or add an ownership marker to bypass the guard. This is a present-only example: removing a service from the list does not stop it, and the role does not delete old containers or data.

## Bootstrap and updates

`bootstrap.yml` adds public keys to an **existing** non-root account and installs a few administration packages. Set `bootstrap_user` and `bootstrap_public_keys` in private inventory, then explicitly populate `bootstrap_targets`. It preserves existing authorized keys and does not change accounts, sudo policy or SSH daemon settings. Initial login and sudo access must already work.

`upgrades.yml` applies available Debian package updates within the configured release to `safe_to_update`, one host at a time. Critical hosts are rejected. It reports reboot requirements; `upgrade_allow_reboot` defaults to false. It does not change release repositories, upgrade container images, create backups or validate application health. Choose a recovery point and workload checks before an operational run.
