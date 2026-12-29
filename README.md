<p align="center">
  <img src="assets/gaia-cover.png" alt="GAIA — Monitoring Nature. Automating Data Flows. Original June 2026 presentation cover." width="100%">
</p>

<h1 align="center">GAIA · Environmental Monitoring Prototype</h1>

<p align="center">
  <strong>University of Michigan-Dearborn · ESIEA · June 2026</strong>
</p>

<p align="center">
  <a href="https://aur3ns.github.io/GAIA/"><strong>Launch live demo ↗</strong></a> ·
  <a href="presentation/Gaia_presentation.pptx">Presentation</a> ·
  <a href="mockup/GAIA_platform_mockup_v2_interactive.html">Original mockup</a>
</p>

---

## The project

GAIA is an interactive environmental monitoring prototype developed during the University of Michigan-Dearborn summer engineering program in June 2026. It was designed around the Environmental Interpretive Center (EIC) as an academic concept for bringing environmental observations together in one interface.

> [!NOTE]
> GAIA is an academic prototype using simulated data. It is not a deployed monitoring system and is not an official service endorsed by the university.

## Academic context

<table>
  <tr>
    <td align="center" width="180"><a href="https://umdearborn.edu/"><img src="assets/um-dearborn-logo.png" alt="University of Michigan-Dearborn" height="90"></a></td>
    <td><strong>University of Michigan-Dearborn</strong><br>Summer engineering program · June 2026</td>
  </tr>
  <tr>
    <td align="center" width="180"><a href="https://www.esiea.fr/"><img src="assets/esiea-logo.png" alt="ESIEA" height="90"></a></td>
    <td><strong>ESIEA</strong><br>Home engineering school</td>
  </tr>
</table>

The institutional marks identify the student's academic context only; they do not imply institutional approval or sponsorship.

## 🌿 What GAIA explores

| Monitoring | Platform |
| :--- | :--- |
| 🗺️ **Ecosystem map** — interactive monitoring zones | 📊 **Analytics** — environmental indicators and trends |
| 📡 **Simulated sensors** — water, soil, acoustic and weather readings | 🔔 **Smart alerts** — simulated incidents and notifications |
| 🔌 **Sensor integration** — onboarding and calibration workflows | 📱 **Mobile preview** — ecosystem status and alerts |
| 🌱 **Environmental health** — calculated ecosystem health score | 📄 **Reports** — report generation and JSON snapshot export |

The interface also includes a presentation demo mode to walk through the simulated workflow.

## ▶️ Try it

**[Open the interactive demo](https://aur3ns.github.io/GAIA/)**, or open `index.html` in a modern browser.

- Explore the ecosystem map.
- Add a simulated sensor and trigger an alert.
- Browse analytics and generate a report.

No installation, backend, API key or external service is required.

## 📂 Original project materials

| Material | Description |
| :--- | :--- |
| [Presentation (.pptx)](presentation/Gaia_presentation.pptx) | Original five-slide presentation: problem, system concept and interface preview. |
| [Interactive mockup V2 (.html)](mockup/GAIA_platform_mockup_v2_interactive.html) | Last classroom version preserved as archived in June 2026. |
| [Public demo](https://aur3ns.github.io/GAIA/) | Browser-ready version with explicit simulation labels and small fixes. |

The original materials illustrate proposed functionality and contain simulated readings, not live monitoring data.

## Implementation

**HTML · CSS · JavaScript**

GAIA runs entirely in the browser. Sensor readings, alerts, health scores and automated insights are simulated; no physical sensors are connected and no live environmental data is collected.

The public version retains the original interface and demonstration workflows, while making the simulated nature of the data explicit and safely rendering user-entered sensor names.
