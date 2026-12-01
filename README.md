# Poker‑Mentor‑Patch

**Author:** WindowNodeConverter

**Domain:** poker‑strategy‑assistant

---

## Overview

Poker‑Mentor‑Patch is an open‑source companion for poker players who want to analyze their hands, track performance metrics, and receive data‑driven suggestions for improving play. It works as an overlay that can be used with popular poker clients, offering real‑time insights without disrupting the gaming experience.

---

## Features

- **Hand analysis** – Import hand histories (TXT, JSON) and get detailed breakdowns of each street.
- **Statistics dashboard** – View win‑rate, VPIP, PFR, aggression factor, and other key metrics over configurable time frames.
- **Play recommendations** – Based on built‑in strategy models, the tool suggests optimal actions for a given situation.
- **Custom overlays** – Position and style on‑screen widgets to match your preferred layout.
- **Export & import** – Save session data locally or load previous sessions for review.
- **Extensible** – Plug‑in architecture allows community contributions for new analysis modules.

---

## Getting Started

### Prerequisites

- Windows 10 or later / macOS 10.15 or later
- .NET 6.0 runtime (included in the installer)
- A supported poker client (list available in the documentation)

### Installation

1. Download the latest installer from the button below.
2. Run the installer and follow the on‑screen prompts.
3. Launch **Poker‑Mentor‑Patch** and configure your client connection in the Settings tab.

### Quick Use

```bash
# After installation, start the application
PokerMentorPatch.exe
```

1. **Import** a hand history file via *File → Import*.
2. Review the **Analysis** tab for a step‑by‑step breakdown.
3. Adjust the overlay settings under *View → Overlay Settings* to position widgets on your screen.
4. Use the **Recommendations** panel during play for real‑time suggestions.

---

## Contributing

We welcome contributions! Please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the enhancement or bug fix.

Please follow the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/0/code_of_conduct/) and ensure any new code is licensed under the same MIT license as the project.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Download

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/">
    <img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download">
 </a>
</div>

---

## Support

If you encounter issues or have questions, please open an **Issue** on GitHub. For general discussions, join our community Discord (link in the repository wiki).

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```