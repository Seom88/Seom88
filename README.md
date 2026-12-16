<div align="center">

# César Leonardo Figueroa Cruz

### Systems and Computing Engineer · DevOps / Kubernetes / IaC

Bogotá D.C., Colombia · Spanish (native) · English B1 (technical reading & writing)

Full-stack developer turned infrastructure engineer. I build production-shaped,
GitOps-driven Kubernetes platforms with Terraform, Ansible, ArgoCD and Cilium —
and I ship them, not just demo them.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/seom88)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Seom88)
[![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)](https://gitlab.com/Seom88)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:cesarfigue06@gmail.com)

</div>

---

## 🚀 Featured projects

### [GitOps platform on k3s / AlmaLinux](https://github.com/Seom88/gitops-platform)
A real daily-use cluster — not a demo: photos, files, dashboards and backups run on it.
ArgoCD App-of-Apps with sync-wave ordering, Cilium eBPF (kube-proxy replacement, Gateway API,
Hubble), default-deny `CiliumNetworkPolicy` across 11 charts, SOPS + age encrypted secrets in git,
CloudNativePG with Barman PITR, Velero backups to S3 (restore tested), Prometheus/Grafana/Loki/Alloy,
Longhorn, Tailscale-only ingress (no public ports), Trivy + secret scanning in CI. 26 ADRs documenting
the trade-offs — including designing Vault and deliberately pausing it for SOPS + age.

`Kubernetes` `ArgoCD` `Helm` `Cilium` `SOPS` `CloudNativePG` `Velero` `Prometheus` `Tailscale`

### [Immutable infrastructure & declarative K8s with Talos + Proxmox](https://github.com/Seom88/infra-terraform-talos)
Modular Terraform (provider-agnostic modules; Proxmox prod + Libvirt dev, 4 environments, 57 validation
blocks, S3 remote state) bootstrapping a Talos Linux HA cluster from a single `terraform apply` in ~8 minutes.
Cilium 1.20 via Helm + Gateway API, ArgoCD GitOps from day zero, GitHub Actions deploy/destroy pipeline.

`Terraform` `Talos Linux` `Proxmox VE` `Kubernetes` `GitHub Actions` `IaC`

### [Ansible-built k3s cluster with Cilium & GitOps](https://github.com/Seom88/infra-ansible-k3s)
One `ansible-playbook` run builds a production-shaped Kubernetes cluster from a clean AlmaLinux host:
k3s with encrypted secrets, kube-proxy-free Cilium, ArgoCD HA, Longhorn prerequisites, Tailscale edge,
per-role firewall ownership, pinned versions with honest idempotent re-runs, and ansible-lint CI.

`Ansible` `k3s` `Cilium` `ArgoCD` `Helm` `AlmaLinux`

### [PESV — Road Safety & Fleet Management Platform](https://app.investigaciongipia.com/)
Degree project (2025): full-stack web app for strategic road-safety plans and vehicle fleet management.
NestJS REST API (DI, JWT auth, Prisma migrations/seeds) + Next.js/React, Shadcn UI and Tailwind,
Dashboard with KPIs, inspections, maintenance, incidents and reports; Docker/Podman Dev Containers,
AI-assisted spec-driven development end to end. Validated positively by a road-safety expert trainer.
Published as a university monograph — see Education below.

`NestJS` `Next.js` `PostgreSQL` `Prisma` `Docker` `TypeScript`

---

## 🛠️ Tech stack

**Infrastructure & DevOps (current focus)**
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat&logo=argo&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-892CA0?style=flat&logo=podman&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat&logo=proxmox&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-FFB133?style=flat&logo=tailscale&logoColor=black)

**Backend & databases**
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)

**Frontend**
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

**Observability & security**
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Cilium](https://img.shields.io/badge/Cilium-FED102?style=flat&logo=cilium&logoColor=black)
![SOPS](https://img.shields.io/badge/SOPS-808080?style=flat)

---

## 💼 Experience snapshot

**Programador Fullstack — Grupo Neyron S.A.S** · Nov 2022 – Apr 2023 · Bogotá
ASP.NET Web API / C# / Entity Framework, 50+ REST endpoints, production deploys 2–3×/week.

- Resolved the period's only critical incident — a .NET 5 → 6 migration — with **zero disruption to 10,000+ users**
- Built logging/tracing/error handling that **cut critical-bug debug time 12×**
- Integrated electronic billing with SIIGO: **~10,000 invoices/month** with regulatory compliance
- Applied Clean Code/SOLID and the Unit of Work pattern to decouple EF from the domain

---

## 🎓 Education & certifications

- **Ingeniero de Sistemas y Computación** — Universidad de Cundinamarca, Fusagasugá (graduated March 2026)
  Thesis: *Prototipo de Sistema de Información para la Gestión de Flotas Vehiculares Enfocado a la Seguridad Vial en Colombia y México* (2025)
- **Tecnólogo en Desarrollo de Software** — Universidad de Cundinamarca, Soacha (2022)
- Flutter & Dart — Udemy (Fernando Herrera), 50.5 h · Git & GitHub — Platzi, 22 h · MongoDB — Platzi · LINQ — Platzi

## 🌍 Open source & talks

- Hardware support for ASUS FA617NT/FA617XT in `rog-aura`, keyboard-layout fixes for FA617NS/FA617XS — [asus-linux/asusctl MR #241](https://gitlab.com/asus-linux/asusctl/-/merge_requests/241)
- Speaker, *Tecnológico Nacional de México, Campus Querétaro* (2024) — “Creando impacto: cómo los ingenieros pueden mejorar la vida de las personas con discapacidad”
- PESV presentations at Universidad de Cundinamarca and Instituto Tecnológico de Milpa Alta (México)

---

<div align="center">

**Open to DevOps / Platform / Kubernetes opportunities.**
The fastest way to reach me is [LinkedIn](https://linkedin.com/in/seom88) or [email](mailto:cesarfigue06@gmail.com).

</div>
