# Homelab architecture

This is a functional overview of the private lab, updated on 2026-12-29 using source changes and the private issue tracker. Names below describe responsibilities, not actual machine names. Network addressing, domains, access policies and detailed service placement are intentionally omitted.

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

The private lab uses local PBS backups and encrypted offsite restic jobs. After a December capacity incident, PBS offsite retention was shortened. The operator recorded successful scheduled nightly runs on December 24–26 under the revised policy.

The recovery evidence includes a limited offsite guest recovery pilot and an accepted isolated Immich test. The Immich database was imported, and the operator verified login, metadata, sample photos and video using media restored from the same offsite snapshot. Full-library recovery time and full-host recovery remain unverified.

An isolated Proxmox and PBS lab is planned for testing complete recovery and disposable guest provisioning. The next steps in that roadmap are a Terraform and Ansible pilot and CI validation.

Device backups have a separate local storage/share configuration. That destination is not included in the offsite coverage described above. Backup implementation stays private; this portfolio keeps the outcome and known gaps.

See the [operational case studies](case-studies.md) for the recovery test and the NFS deployment checks.

## Public example boundaries

The NFS and Compose examples are separate. Compose uses local data below its dedicated deployment root. The private deployment checks the expected NFS mount before preparing directories for applications that use shared storage.

The simplified roles target Debian systems. They do not provision Proxmox guests, networking, Docker Engine, identity services or a recovery environment.
