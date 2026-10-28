# Inventory and repository structure

The private inventory maps hosts to responsibilities, shared configuration and host-specific values. This public inventory illustrates that structure with fictional SSH aliases. It does not reproduce the private host list, addresses, domains or service placement.

```text
ansible/
  inventory/example/
    hosts.yml                 # Responsibility groups and fictional aliases
    group_vars/               # Shared role inputs, disabled by default
  playbooks/                  # NFS server, NFS client, Docker, bootstrap, updates
  roles/
    nfs_server/
    nfs_client/
    docker_compose/           # Shared tasks, separate application templates
docs/                        # Architecture, inventory, projects and usage
```

| Group | Purpose | Default behavior |
| --- | --- | --- |
| `nfs_servers` | Storage service | Empty export list |
| `nfs_clients` | Hosts consuming shared storage | Empty mount list |
| `docker_hosts` | Application hosts | No enabled services |
| `critical` | Explicit boundary for routine updates | Excluded by an update assertion |
| `lab_hosts` | Disposable or learning workloads | Descriptive group only |
| `bootstrap_targets` | Existing hosts/accounts selected for SSH setup | Empty group |
| `safe_to_update` | Hosts explicitly approved for package updates | Empty group |

A host can belong to more than one responsibility group. This does not imply that every group is deployed on a separate machine. Adding a host to `safe_to_update` is an operator decision; it is not inferred from a service label.

Use an ignored `ansible/inventory/private/` directory for an operational inventory. Resolve hosts through private SSH configuration or private `ansible_host` values. Keep domain names, addresses and access material there. Group defaults belong in `group_vars`; use `host_vars` only for values that actually differ by host.

The default `ansible.cfg` points to the fictional example. Inspect it locally with `ansible-inventory --graph`. Use an explicit private inventory and a single-host limit for any agreed infrastructure operation.
