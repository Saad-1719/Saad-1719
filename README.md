<p align="center">
  <img src="./assets/unit.svg" width="100%" alt="A hardware front panel labelled SA-1719. The display reads: Hello, I'm Saad. Backend developer, applied AI, exploring infra, now shipping Knobu v0.1.0.">
</p>

I'm Saad, a **Software Engineer**. I build APIs and the systems behind them in Python and TypeScript, and I like it most when there's a model in the loop: speech scoring, sentiment analysis, LLM-driven feedback, wired into products people actually use.

Lately I've been going further down the stack: containers, Linux internals, and how things get deployed and kept running. On the Linux side I build Knobu, my answer to "but Windows has PowerToys."

<p>
  <a href="https://www.saaadi.dev/"><img src="./assets/key-portfolio.svg" height="56" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/saaadi/"><img src="./assets/key-linkedin.svg" height="56" alt="LinkedIn"></a>
  <a href="mailto:saaadi.work@gmail.com"><img src="./assets/key-email.svg" height="56" alt="Email"></a>
  <a href="https://dev.to/saad_b9c2d26b377f"><img src="./assets/key-writing.svg" height="56" alt="Writing on dev.to"></a>
</p>

<br>

<h2><img src="./assets/label-featured.svg" height="52" alt="Featured unit"></h2>

### [Knobu](https://github.com/Saad-1719/knobu)

Windows has PowerToys. Ubuntu has Knobu. A native GTK4 app with touchpad volume gestures, key remapping, a color picker, OCR text grab and keep-awake. Works on Wayland and X11.

<sub>v0.1.0 &nbsp;·&nbsp; GPL-3.0 &nbsp;·&nbsp; .deb for Ubuntu and Kubuntu 24.04+</sub>

<p align="center">
  <img src="./assets/knobu.svg" width="100%" alt="Three Knobu modules: CapsLock remapped to Ctrl, a three-finger touchpad swipe raising the volume, and a color picker copying hex codes.">
</p>

<p>
  <a href="https://github.com/Saad-1719/knobu"><img src="./assets/key-source.svg" height="44" alt="Knobu source"></a>
  <a href="https://github.com/Saad-1719/knobu/releases"><img src="./assets/key-download.svg" height="44" alt="Download the .deb"></a>
  <a href="https://dev.to/saad_b9c2d26b377f/i-built-powertoys-for-linux-in-python-heres-how-key-remapping-works-on-wayland-7fc"><img src="./assets/key-article.svg" height="44" alt="How key remapping works on Wayland"></a>
</p>

<details>
<summary><b>Open the back panel</b> &nbsp;<sub>how it's wired</sub></summary>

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

Knobu reads the touchpad and keyboards straight from `evdev`. Remapped keys go back out through a `uinput` virtual keyboard, which is why the same remap works on Wayland and X11. Volume goes through `wpctl`/`pactl`, media keys through MPRIS on D-Bus, and the whole thing ships as a Debian package with a udev rule and a systemd user service.

</details>

<br>

<h2><img src="./assets/label-field.svg" height="52" alt="Field work"></h2>

<details open>
<summary><b>Verbally</b> &nbsp;<sub>applied AI · 2nd place, Best Final Year Project, Bahria University</sub></summary>

<br>

An English-learning platform that listens to you speak and tells you what to fix: pronunciation scoring, accent-focused feedback, CEFR-based levels and real-time sessions. A NestJS backend, a Python speech module, and web and admin frontends.

<p>
  <a href="https://www.saaadi.dev/project/fyp-language-platform"><img src="./assets/key-case-study.svg" height="44" alt="Verbally case study"></a>
  <!-- <a href="https://verbally-frontend.vercel.app/"><img src="./assets/key-live-app.svg" height="44" alt="Verbally live app"></a>
  <a href="https://github.com/Saad-1719/verbally-admin-panel"><img src="./assets/key-admin-panel.svg" height="44" alt="Verbally admin panel source"></a> -->
</p>

<sub>NestJS · TypeScript · Python · PostgreSQL · React</sub>

</details>

<details>
<summary><b>FeelLog</b> &nbsp;<sub>applied AI · journaling with a second opinion</sub></summary>

<br>

A journal that reads the mood of each entry and responds with feedback. Sentiment from Hugging Face models, responses from Gemini.

<p>
  <a href="https://www.saaadi.dev/project/feellog"><img src="./assets/key-case-study.svg" height="44" alt="FeelLog case study"></a>
  <!-- <a href="https://github.com/Saad-1719/FeelLog-Frontend"><img src="./assets/key-frontend.svg" height="44" alt="FeelLog frontend source"></a>
  <a href="https://github.com/Saad-1719/FeelLog-Backend"><img src="./assets/key-backend.svg" height="44" alt="FeelLog backend source"></a> -->
</p>

<sub>React · FastAPI · PostgreSQL · Hugging Face · Gemini</sub>

</details>

<details>
<summary><b>Nur</b> &nbsp;<sub>backend · private, in production</sub></summary>

<br>

Broadcasts Azkar to Discord on a schedule. It has an admin dashboard behind auth, concurrency controls so nothing goes out twice, a delivery history in PostgreSQL, and media on Cloudflare R2.

<p>
  <a href="https://www.saaadi.dev/project/nur-azkar"><img src="./assets/key-case-study.svg" height="44" alt="Nur case study"></a>
</p>

<sub>TypeScript · PostgreSQL · Cloudflare R2 · Discord API</sub>

</details>

<details>
<summary><b>ERP modernization and payroll automation</b> &nbsp;<sub>backend + infra · in production</sub></summary>

<br>

Moved a live Frappe/ERPNext deployment from v15 to a custom v16 Docker container. Built the overtime and payroll automation as its own Frappe app (`frappe_overtime_management`), and set up off-site backups with a restore that has actually been tested.

<p>
  <a href="https://github.com/Saad-1719/frappe_overtime_management"><img src="./assets/key-payroll-app.svg" height="44" alt="Payroll app source"></a>
</p>

<sub>Python · Frappe · ERPNext · Docker · MariaDB</sub>

</details>

<br>

<h2><img src="./assets/label-components.svg" height="52" alt="Components"></h2>

| Part | Spec |
|:--|:--|
| **Core** | Python, TypeScript, JavaScript, Bash |
| **Backend** | FastAPI, NestJS, REST APIs, auth and RBAC, scheduled jobs, Frappe |
| **Applied AI** | Hugging Face models, Gemini API, speech processing and pronunciation scoring |
| **Storage** | PostgreSQL, MySQL, MariaDB, Cloudflare R2 |
| **Infra** | Docker, Linux, systemd, Cloudflare, backup and restore |
| **Linux desktop** | GTK4, libadwaita, D-Bus, evdev / uinput, Wayland, X11 |
| **Frontend** | React, Next.js, Tailwind CSS |

<details>
<summary><b>On the bench</b> &nbsp;<sub>what I'm working on next</sub></summary>

<br>

- **Infra:** container networking, deployment automation, and keeping services up without babysitting them
- **Knobu:** Xubuntu, Lubuntu and MATE support, a GNOME volume pop-up, and a Flatpak

</details>

<br>

<h2><img src="./assets/label-contact.svg" height="52" alt="Get in touch"></h2>

If you're hiring for backend or applied AI work, email is fastest. Found a bug in Knobu? Open an issue and tell me your distro and desktop.

<p>
  <a href="mailto:saaadi.work@gmail.com"><img src="./assets/key-send-email.svg" height="48" alt="Email saaadi.work@gmail.com"></a>
  <a href="https://github.com/Saad-1719/knobu/issues"><img src="./assets/key-report-bug.svg" height="48" alt="Report a Knobu bug"></a>
</p>

<br>

<p align="center"><sub>SA-1719 &nbsp;·&nbsp; Build useful things. Understand how they work. Make them reliable.</sub></p>
