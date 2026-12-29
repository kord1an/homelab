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

Recent work covered Debian 13 guest upgrades and templates, pinning application images, and checking NFS mounts before deploying services that use shared storage. I also adjusted offsite backup retention after a capacity incident and tested recovery from an offsite Immich backup. I restored the database and verified a sample of photos and video in the application.

The [operational case studies](docs/case-studies.md) describe what I changed and how I checked it. The [project timeline](docs/projects.md) records the source issues and pull requests.

## Current focus

I'm planning a separate Proxmox and PBS lab to test full-host recovery and provision disposable guests. The roadmap starts with isolation, followed by a Terraform and Ansible pilot and CI checks.

## In this repository

The Ansible examples cover NFS server/client configuration, Uptime Kuma and Gotify, public SSH key setup for an existing account, and Debian package updates. They use generic inputs and are disabled by default. These simplified examples have passed local checks; deployment acceptance on a disposable host is still pending.

- [Architecture and dependencies](docs/architecture.md)
- [Inventory and repository structure](docs/inventory.md)
- [Ansible examples and usage](docs/operations.md)

## How I use AI

I use AI while building and learning. I plan what I want to achieve, and AI helps me turn those ideas into code, infrastructure configuration and deployment steps. Along the way, I work on understanding how the solutions work and how to maintain them.
