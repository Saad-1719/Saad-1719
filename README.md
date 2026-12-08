<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Saad, Software Engineer: backend systems, business automation, native Linux tools" src="./assets/banner-dark.svg" width="100%">
</picture>

<p>
  <a href="https://www.saaadi.dev/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-saaadi.dev-0F766E?style=for-the-badge&labelColor=161B22"></a>
  <a href="https://www.linkedin.com/in/saaadi/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-saaadi-0F766E?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=161B22"></a>
  <a href="mailto:chsaad1171@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-chsaad1171-0F766E?style=for-the-badge&logo=gmail&logoColor=white&labelColor=161B22"></a>
  <a href="https://dev.to/saad_b9c2d26b377f"><img alt="dev.to" src="https://img.shields.io/badge/Writing-dev.to-0F766E?style=for-the-badge&logo=devdotto&logoColor=white&labelColor=161B22"></a>
</p>

I build backend services, business automation, and native Linux tools. At work that means production ERP systems on Frappe. Outside work, I build **[Knobu](https://github.com/Saad-1719/knobu)**, a PowerToys-style utility suite for Linux.

<img src="./assets/divider.svg" width="100%" alt="">

## Featured: Knobu

<table>
<tr>
<td>

**PowerToys for Ubuntu and Kubuntu.** A native GTK4 app that brings Windows-style power tools to Linux and works on both Wayland and X11.

<a href="https://github.com/Saad-1719/knobu/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/Saad-1719/knobu?style=flat-square&color=0F766E&labelColor=161B22"></a>
<a href="https://github.com/Saad-1719/knobu/releases"><img alt="Release" src="https://img.shields.io/github/v/release/Saad-1719/knobu?style=flat-square&color=0F766E&labelColor=161B22"></a>
<a href="https://github.com/Saad-1719/knobu/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/Saad-1719/knobu?style=flat-square&color=0F766E&labelColor=161B22"></a>

| Module | What it does |
|---|---|
| **Touchpad Gestures** | Three-finger slide to change volume, tap to mute or play/pause |
| **Keyboard Manager** | Remap keys and shortcuts in every app, e.g. CapsLock to Ctrl |
| **Color Picker** | `Super+Shift+C`, click any pixel, HEX/RGB/HSL copied |
| **Text Extractor** | `Super+Shift+T`, drag over on-screen text, copied via OCR |
| **Awake** | Keep the machine awake without changing power settings |

**[Source](https://github.com/Saad-1719/knobu)** &nbsp;·&nbsp; **[Download .deb](https://github.com/Saad-1719/knobu/releases)** &nbsp;·&nbsp; **[Article: key remapping on Wayland](https://dev.to/saad_b9c2d26b377f/i-built-powertoys-for-linux-in-python-heres-how-key-remapping-works-on-wayland-7fc)**

</td>
</tr>
</table>

<details>
<summary><b>Architecture</b> &nbsp;<sub>how Knobu works under the hood</sub></summary>

<br>

```mermaid
flowchart LR
    UI["Settings app<br/>GTK4 + libadwaita"] -- writes --> CFG[("config.toml")]
    UI -- systemctl reload --> D["knobu daemon<br/>systemd user service"]
    CFG --> D
    D --> G["Touchpad Gestures<br/>evdev"]
    D --> K["Keyboard Manager<br/>evdev grab to uinput"]
    D --> A["Awake<br/>logind inhibitors"]
    D --> S["Color Picker / OCR<br/>xdg-desktop-portal"]
    G --> AU["PipeWire / PulseAudio<br/>MPRIS over D-Bus"]
```

- **Input:** reads the touchpad and keyboards directly through `evdev`. Remapped keys go out through a `uinput` virtual keyboard, so they behave the same on Wayland and X11.
- **Audio and media:** volume through `wpctl`/`pactl`, media control through MPRIS on D-Bus. It respects the desktop's over-amplification limit.
- **Distribution:** ships as a Debian package with a udev rule and a systemd user service.

</details>

<img src="./assets/divider.svg" width="100%" alt="">

## Selected Work

<details open>
<summary><b>ERP Modernization and Payroll Automation</b> &nbsp;<sub>Production · Frappe / ERPNext</sub></summary>

<br>

- Migrated a production Frappe deployment from **v15 to a custom v16 container**
- Built overtime and payroll automation as a custom Frappe app: [`frappe_overtime_management`](https://github.com/Saad-1719/frappe_overtime_management)
- Set up an **off-site backup and restore workflow, tested end to end**

`Python` `Frappe` `ERPNext` `Docker` `MariaDB`

</details>

<details>
<summary><b>Verbally</b> &nbsp;<sub>2nd place, Best Final Year Project · Bahria University Open House</sub></summary>

<br>

An AI English-learning platform with pronunciation assessment, accent-focused feedback, CEFR-based progression, authentication, and real-time communication. NestJS backend, a Python speech-processing module, and web and admin frontends.

[Live app](https://verbally-frontend.vercel.app/) &nbsp;·&nbsp; [Admin panel source](https://github.com/Saad-1719/verbally-admin-panel)

`NestJS` `TypeScript` `Python` `PostgreSQL` `React`

</details>

<details>
<summary><b>Nur</b> &nbsp;<sub>Private · running in production</sub></summary>

<br>

A scheduled Azkar broadcasting platform with a protected admin dashboard, scheduled delivery workflows with concurrency controls, persistent delivery history, object storage, and Discord integration.

`TypeScript` `PostgreSQL` `Cloudflare R2` `Discord API`

</details>

<details>
<summary><b>FeelLog</b> &nbsp;<sub>AI-assisted wellness journal</sub></summary>

<br>

A journaling app that runs sentiment analysis on each entry and gives personalized feedback.

[Frontend](https://github.com/Saad-1719/FeelLog-Frontend) &nbsp;·&nbsp; [Backend](https://github.com/Saad-1719/FeelLog-Backend)

`React` `FastAPI` `PostgreSQL` `Hugging Face` `Gemini`

</details>

<img src="./assets/divider.svg" width="100%" alt="">

## Toolkit

| | |
|:--|:--|
| **Languages** | Python &nbsp;·&nbsp; TypeScript &nbsp;·&nbsp; JavaScript &nbsp;·&nbsp; Bash |
| **Backend** | FastAPI &nbsp;·&nbsp; NestJS &nbsp;·&nbsp; Frappe / ERPNext &nbsp;·&nbsp; REST &nbsp;·&nbsp; Auth and RBAC |
| **Data** | PostgreSQL &nbsp;·&nbsp; MySQL &nbsp;·&nbsp; MariaDB &nbsp;·&nbsp; Cloudflare R2 |
| **Linux and Infra** | Docker &nbsp;·&nbsp; systemd &nbsp;·&nbsp; D-Bus &nbsp;·&nbsp; evdev / uinput &nbsp;·&nbsp; Debian packaging |
| **Desktop** | GTK4 &nbsp;·&nbsp; libadwaita &nbsp;·&nbsp; Wayland &nbsp;·&nbsp; X11 |
| **Frontend** | React &nbsp;·&nbsp; Next.js &nbsp;·&nbsp; Tailwind CSS |

<details>
<summary><b>Now building</b></summary>

<br>

- **Knobu:** full Xubuntu and Lubuntu support, a GNOME volume pop-up, Flatpak packaging
- **Infrastructure:** container networking and self-hosted deployment for ERP workloads

</details>

<img src="./assets/divider.svg" width="100%" alt="">

<p align="center"><sub>Build useful things &nbsp;·&nbsp; Understand how they work &nbsp;·&nbsp; Make them reliable</sub></p>
