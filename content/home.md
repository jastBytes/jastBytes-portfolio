+++
url="/"
+++
# Hi there

Hi, I’m Jan Steffen, a Senior Cloud Engineer based in Oberems, Hessen, Germany. I build and operate Kubernetes platforms — currently working on STACKIT's managed Kubernetes Engine (SKE) on top of Gardener, with a focus on secure, self-service infrastructure for customers.

## Professional experience

### Schwarz Digits [🌐](https://schwarz-digits.de/)

* since 03/2026 | Senior Cloud Engineer, SKE (STACKIT Kubernetes Engine) team
  * Build and operate STACKIT's managed Kubernetes Engine (SKE), developing customer-facing features and Kubernetes operators in Go on top of Gardener
  * Built the [Workload Identity](https://docs.stackit.cloud/products/runtime/kubernetes-engine/how-tos/workload-identity/) feature, letting workloads authenticate to STACKIT APIs via short-lived, automatically issued tokens instead of static secrets
  * Develop the [Kata Containers runtime extension](https://github.com/stackitcloud/gardener-extension-runtime-kata) for Gardener, enabling sandboxed, VM-isolated workloads on SKE — including admission-webhook validation of machine capabilities, govulncheck in CI and a decoupled release pipeline
  * Maintain the [STACKIT Pod Identity Webhook](https://github.com/stackitcloud/stackit-pod-identity-webhook) and contributed the related SKE changes to the [STACKIT Terraform provider](https://github.com/stackitcloud/terraform-provider-stackit)
  * Contribute upstream to [Gardener](https://github.com/gardener/gardener), the open-source project SKE is built on, e.g. container runtime labels on OperatingSystemConfig and shoot control plane namespaces

### BWI GmbH [🌐](https://www.bwi.de)

* 04/2023 - 02/2026 | Senior Cloud Engineer (internal title: Lead IT Architect)
  * Contributed to the [Open Defense Cloud](https://github.com/opendefensecloud), the Bundeswehr's open-source cloud platform for digital sovereignty
  * Worked on [ARC (Artifact Conduit)](https://github.com/opendefensecloud/artifact-conduit), a gateway for transferring software artifacts across security zones with automated policy compliance scanning
  * Built core parts of [Solution Arsenal (Solar)](https://github.com/opendefensecloud/solution-arsenal): the Discovery API and controller, OCM pipeline steps, Helm support and the Helm chart

### finleap connect GmbH [🌐](https://connect.finleap.com/)

* 09/2021 - 04/2023 | Cloud Tech Lead
  * Built [Monoskope](https://youtu.be/8FPXqjwSMdI?t=7339), a multi-cluster developer self-service platform
* 08/2020 - 09/2021 | Senior Cloud Engineer
* 06/2019 - 08/2020 | Platform Engineer

### AdVision digital GmbH [🌐](https://www.advision-digital.de/)

* 01/2017 - 06/2019 | Senior Software Engineer

### neveling.net GmbH [🌐](https://nevelingreply.de/)

* 09/2015 - 01/2017 | Software Engineer

### Freelancer

* 10/2010 - 09/2015 | Software Engineer

## AI-Assisted Development

I use AI coding agents daily, both at work and for my own projects, and care about running them safely:

* **[Claude Code](https://www.anthropic.com/claude-code)** — agentic development from planning to pull request, including repository guidance for agents (`AGENTS.md` / `CLAUDE.md`), reviews and CI fixes
* **[opencode](https://opencode.ai/)** — open-source terminal coding agent, used with different model providers
* **[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/)** — running coding agents in isolated containers so they can work autonomously without access to the host or real credentials, and writing custom mixins to extend sandbox environments with the tooling a project needs

[gtui](https://github.com/jastBytes/gardenctl-tui) is an example: most of its code was written by an AI agent, kept in check by tests, CI and review.

## Projects

* **[gtui (gardenctl-tui)](https://github.com/jastBytes/gardenctl-tui)** — A terminal UI for [Gardener](https://gardener.cloud/): browse gardens, projects, seeds and shoots, see shoot health at a glance and launch a shell, `k9s` or `kubectl` already targeted at the selected cluster. Installable via Homebrew (`brew install --cask jastbytes/tap/gtui`)
* **[hass-addons](https://github.com/jastBytes/hass-addons)** — Home Assistant add-ons: `mediola2mqtt`, a bridge for Mediola home-automation hardware, and `evcc_to_pdf`, a PDF report generator for EVCC EV-charging data
* **[immich-dlna-proxy](https://github.com/jastBytes/immich-dlna-proxy)** — A Go DLNA media server that exposes Immich photo albums and named people to smart TVs and other DLNA clients without a dedicated app
* **[Sonnenblume e.V. Oberems](https://github.com/jastBytes/sonnenblume-ev-website)** — Hugo website for a local non-profit association, with PR previews and a step-by-step guide so the board can edit content without technical background

## Open Source Contributions

* [Gardener](https://github.com/gardener/gardener) and several [STACKIT](https://github.com/stackitcloud) Gardener extensions and controllers
* [Home Assistant](https://github.com/home-assistant/core) and [PyViCare](https://github.com/openviess/PyViCare) — domestic hot water circulation schedule services and operation modes for the Viessmann ViCare integration, including documentation

## Education

* 2010 - 2015 | [Hamburg University of Applied Sciences](https://www.haw-hamburg.de/) - Master of Science - Computer Science
* 2007 - 2010 | [Technische Hochschule Mittelhessen](https://www.thm.de/) - Bachelor of Science - Computer Science

## Certifications

* [CKA: Certified Kubernetes Administrator](https://www.credly.com/badges/d8f8a602-844d-43b0-b7e5-c9c5243aaaea), The Linux Foundation - August 2020 (expired August 2023)

## Technologies / Tools / Worked with

* Kubernetes
* Gardener
* Kata Containers
* Docker / Docker Sandboxes
* Helm
* Terraform
* Ansible
* Prometheus
* Grafana
* Vault
* Gitlab CI/CD
* gRPC
* Git
* GitHub Actions
* Prow (Kubernetes CI/CD)
* Claude Code
* opencode

## Paradigms / Architectural Patterns

* Object-oriented programming
* Event Sourcing
* Microservices
* GitOps

## Programming Languages

* Go - 7 years of working experience
* C# - 9 years of working experience

## Other Profiles

* [The Linux Foundation](https://openprofile.dev/profile/jan.steffen)
* [Sessionize](https://sessionize.com/jast-bytes/)
* [GitHub](https://github.com/jastBytes)
* [Flickr](https://www.flickr.com/photos/iss0iss0/)
* [LinkedIn](https://de.linkedin.com/in/jastbytes)
