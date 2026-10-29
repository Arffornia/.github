<a href="https://arffornia.github.io/docs/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Arffornia/docs/main/profile/banner.dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Arffornia/docs/main/profile/banner.light.svg">
    <img alt="Arffornia — progression that keeps every mod worth playing" src="https://raw.githubusercontent.com/Arffornia/docs/main/profile/banner.dark.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://arffornia.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-arffornia.github.io-e0703c?style=flat-square"></a>
  <img alt="Minecraft 1.21.1" src="https://img.shields.io/badge/Minecraft-1.21.1-4fd1c5?style=flat-square">
  <img alt="NeoForge 21.1" src="https://img.shields.io/badge/NeoForge-21.1-4fd1c5?style=flat-square">
  <img alt="Players: English and French" src="https://img.shields.io/badge/players-EN%20%C2%B7%20FR-8da0ab?style=flat-square">
  <a href="https://github.com/search?q=org%3AArffornia+label%3A%22good+first+issue%22+state%3Aopen&type=issues"><img alt="Good first issues" src="https://img.shields.io/badge/good%20first%20issues-open-0f8f86?style=flat-square"></a>
</p>

**Arffornia** is a modded Minecraft server with around 330 mods, held together by a progression
system inspired by *Satisfactory*. Milestones, a Space Elevator and dedicated machines gate the
strongest items, so no single mod trivialises the rest and every mod stays worth playing.

Everything around the server is built here, from scratch: the website and API, a custom
launcher, the mod itself, the proxy plugin, the libraries they share, and the Kubernetes
platform they run on.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Arffornia/docs/main/profile/stats.dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Arffornia/docs/main/profile/stats.light.svg">
  <img alt="Arffornia in numbers, updated daily" src="https://raw.githubusercontent.com/Arffornia/docs/main/profile/stats.dark.svg" width="100%">
</picture>

### The ecosystem

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Arffornia/docs/main/profile/ecosystem.dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Arffornia/docs/main/profile/ecosystem.light.svg">
  <img alt="The Arffornia ecosystem: Play (launcher, website, sign-in pages) and Game (mod, provisioning, votes) plug into Arffornia, built with the Toolkit (Nexus libraries, docs and Noodle, agent kit), and all of it runs on MaaS, Minecraft as a Service" src="https://raw.githubusercontent.com/Arffornia/docs/main/profile/ecosystem.dark.svg" width="100%">
</picture>

| Repository | What it does | Built with |
|---|---|---|
| [**Arffornia Website**](https://github.com/Arffornia/Arffornia_Website) | Accounts, shop, votes, progression editor, and the API everything else calls | Laravel · Postgres |
| [**Arffornia Launcher**](https://github.com/Arffornia/Arffornia_Launcher_V.5.2) | Microsoft login, Java and modpack install, shaders, one-click play | Electron · Vue |
| [**Arffornia Mod**](https://github.com/Arffornia/Arffornia_Mods) | Progression graph, Space Elevator, Crafter and the machines to come | NeoForge · Java 21 |
| [**Arffornia Proxy**](https://github.com/Arffornia/Arffornia_Proxy) | Votes: forwards votes from server lists to the website | Velocity |
| [**Arffornia Provisioning**](https://github.com/Arffornia/Arffornia_Provisioning) | The modpack definition and the updater that applies it to servers | TypeScript · Docker |
| [**Sign-in**](https://github.com/Arffornia/keycloak-theme-arffornia) | The Arffornia account pages (Keycloak theme) | Keycloak |
| **Nexus libraries**: [Mods](https://github.com/Arffornia/Nexus_Mods) · [Java](https://github.com/Arffornia/Nexus_Java) · [Logger](https://github.com/Arffornia/Nexus_Logger) · [Saver](https://github.com/Arffornia/Nexus_Saver) | Our own mod sync, Java install, logging and settings libraries, used by the launcher | TypeScript · npm |
| [**Arffornia Docs**](https://github.com/Arffornia/docs) + [**Noodle**](https://github.com/TheGostsniperfr/Noodle) | Architecture, decisions and the contribution guide, with diagrams as code | MkDocs · Noodle |
| [**Agent Kit**](https://github.com/Arffornia/agent-kit) | The AI agent harness the project is built with | |
| **MaaS**, Minecraft as a Service ([infra](https://github.com/TheGostsniperfr/infra)) | Provision a Minecraft server in a few clicks: NeoForge servers and the proxy, declared in Git | Kubernetes · Argo CD |

### How it fits together

<a href="https://arffornia.github.io/docs/architecture/runtime/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Arffornia/docs/main/docs/assets/diagrams/runtime.dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Arffornia/docs/main/docs/assets/diagrams/runtime.light.png">
    <img alt="Runtime architecture of Arffornia" src="https://raw.githubusercontent.com/Arffornia/docs/main/docs/assets/diagrams/runtime.dark.png" width="100%">
  </picture>
</a>

<sub>Generated from code with <a href="https://github.com/TheGostsniperfr/Noodle">Noodle</a>, our diagram-as-code tool. Click for the full architecture.</sub>

### How we build

One maintainer, a homelab, and a crew of AI agents. Work starts as an issue with clear
acceptance criteria; agents implement and test it, a human reviews it, plays it, and merges.
Every decision worth keeping is an [ADR](https://arffornia.github.io/docs/decisions/).

- **Play-tested, not just compiled**: GameTests for the mod, Playwright for the launcher and the website.
- **Our own building blocks**: libraries we know end to end, improved rather than replaced.
- **Bilingual by design**: code in English, everything players read in English and French.

### Get involved

[Read the docs](https://arffornia.github.io/docs/) ·
[Contribution guide](https://arffornia.github.io/docs/contributing/) ·
[Good first issues](https://github.com/search?q=org%3AArffornia+label%3A%22good+first+issue%22+state%3Aopen&type=issues) ·
[Roadmap board](https://github.com/orgs/Arffornia/projects/3) ·
[Report a vulnerability](https://github.com/Arffornia/.github/blob/main/SECURITY.md)
