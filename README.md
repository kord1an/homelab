# Kordian's homelab

I build and maintain a personal homelab to learn how infrastructure works: how services depend on networking and storage, how to automate changes, and how to recover when something fails.

This repository is a small public view of that work, with selected Ansible examples and documentation. Host names are fictional. Domains, network addresses and access configuration stay private.

## What I work with

- Proxmox VE and Debian virtual machines and containers
- Docker Compose for self-hosted services
- Ansible for configuration and repeatable changes
- ZFS and NFS for storage
- Proxmox Backup Server and encrypted offsite backups with restic

## Where the lab stands

Application deployments have moved to dedicated Compose templates managed through Ansible. The infrastructure documentation and inventory have been reorganized to make host responsibilities and service dependencies easier to follow.

Local and offsite backups are configured, and automatic overnight restic runs have completed successfully. Selected recovery checks have been performed. Broader full-host and Immich application recovery tests are deliberately deferred.

## Current focus

- Understanding and simplifying the automation I use
- Keeping inventory, documentation and deployment configuration consistent

Open follow-ups include storage safety, monitoring, notification delivery and guest upgrades. Broader recovery testing remains deferred.

The [project summary](docs/projects.md) separates delivered work, open follow-ups and deferred tests.

## In this repository

The Ansible examples cover NFS server/client configuration, Uptime Kuma and Gotify, public SSH key setup for an existing account, and Debian package updates. They use generic inputs and are disabled by default. These simplified examples have passed local checks; deployment acceptance on a disposable host is still pending.

- [Architecture and dependencies](docs/architecture.md)
- [Inventory and repository structure](docs/inventory.md)
- [Ansible examples and usage](docs/operations.md)

## How I use AI

I use AI while building and learning. I plan what I want to achieve, and AI helps me turn those ideas into code, infrastructure configuration and deployment steps. Along the way, I work on understanding how the solutions work and how to maintain them.
