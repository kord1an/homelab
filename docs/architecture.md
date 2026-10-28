# Homelab architecture

This is a functional overview of the private lab, reviewed against its current documentation and implementation on 2026-10-28. Names below describe responsibilities, not actual machine names. Network addressing, domains, access policies and detailed service placement are intentionally omitted.

Proxmox hosts run Debian virtual machines and containers. Docker Compose runs application services. ZFS provides storage, with selected datasets shared through NFS. Internal infrastructure includes DNS, reverse proxy and identity services; those integrations are not reproduced by the public examples.

```mermaid
flowchart TD
    Compute[Proxmox: VMs and containers] --> Apps[Debian application hosts: Docker Compose]
    Storage[ZFS storage] --> NFS[NFS shares]
    NFS --> Apps
    Compute --> LocalBackup[Local guest backups: PBS]
    LocalBackup --> Offsite[Encrypted offsite copies: restic]
    Storage --> Offsite
    Infrastructure[DNS, routing and identity] --> Apps
```

The diagram shows dependencies and protection layers, not network connections or an exhaustive coverage map. External NFS data needs its own backup scope; a guest backup does not automatically contain it.

## Backup status

The private lab has local PBS backups and encrypted offsite restic jobs, including source preparation, scheduling, retention and failure reporting. The operator reported successful automatic overnight runs; the private tracker also records an accepted complete nightly sequence. Maintenance deployment and an unchanged Ansible repeat are recorded separately.

Existing recovery evidence is bounded: selected file and database-dump checks, an offsite-to-guest recovery pilot, and a separate isolated application recovery test. Full-host recovery and the complete Immich database/media application restore remain consciously deferred. A successful upload, repository check or guest boot does not establish those results.

Device backups have a separate local storage/share configuration. That destination is not included in the offsite coverage described above. Backup implementation stays private; this portfolio keeps the outcome and known gaps.

## Public example boundaries

The NFS and Compose examples are separate. Compose uses local data below its dedicated deployment root; it does not place application data on NFS. Verifying the intended NFS source before creating application directories is an open private follow-up, not a feature claimed here.

The simplified roles target Debian systems. They do not provision Proxmox guests, networking, Docker Engine, identity services or a recovery environment.
