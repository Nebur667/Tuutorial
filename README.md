# Tuutorial

**Build it. Fire it up. Keep the water flowing.**

Tuutorial is an interactive educational steam pumping station simulator inspired by **Stoomgemaal De Tuut**, a historic steam-powered pumping station dating from 1918 in Appeltern, the Netherlands. Assemble the installation, learn how its machinery works together, raise steam, operate the pumps and respond to unexpected faults as a virtual stoker and engine operator.

[Visit Stoomgemaal De Tuut](https://www.stoomgemaaldetuut.nl/) · [Source code](https://github.com/Nebur667/Tuutorial) · [Report an issue](https://github.com/Nebur667/Tuutorial/issues)

## About the project

Tuutorial brings industrial heritage to life through an accessible, hands-on simulation. It is designed for museum visitors, children, families, schools, steam enthusiasts and anyone interested in the history of water management and mechanical engineering.

The simulator is inspired by the machinery and operating principles of De Tuut, including its Lancashire boilers, Stork uniflow steam engines and centrifugal pumps. It combines an interactive assembly puzzle with a dynamic simulation of steam generation, mechanical power transmission and water pumping.

Developed in 2026 by Ruben C. J. Smit, with feedback from volunteers of De Tuut, their children, players and external experts.

## Features

- Interactive drag-and-drop assembly of the steam installation.
- Three gameplay modes: Demonstration, Normal and Expert.
- Six interface languages: Dutch, English, German, French, Spanish and Italian.
- Animated steam and water flows, machinery and mechanical connections.
- Live operating dashboard with boiler temperature, steam pressure, water level, engine speed, pumping capacity and coal consumption.
- Interactive firing, steam supply, feedwater and mechanical drive controls.
- Operating faults, warnings, maintenance challenges and game-over scenarios.
- Sound effects, achievement screens and hidden Easter eggs.
- Responsive browser-based interface for desktop and mobile devices.

## How to play

1. Select your language and gameplay mode.
2. Assemble the installation by dragging components into their corresponding positions.
3. Explore the connections between the boiler, engine, pumps and waterways.
4. Begin firing the boiler and monitor the operating dashboard.
5. Manage steam supply, feedwater and mechanical power to bring the installation into operation.
6. Maintain pumping performance, respond to warnings and resolve faults before they escalate.
7. Complete the objectives to earn your virtual stoker achievement.

These instructions apply only to the simulator, not to real steam plant operation.

## Gameplay modes

| Mode | Description |
| --- | --- |
| Demonstration | Explore the installation and its operating principles in a guided, low-pressure environment. |
| Normal | Assemble and operate the installation while managing operating conditions and selected challenges. |
| Expert | Take on more demanding operating conditions and additional faults requiring timely intervention. |

## The simulated installation

| Component | Purpose in the simulation |
| --- | --- |
| Lancashire boiler | Converts heat from coal combustion into steam. |
| Superheater | Raises the temperature of steam before it reaches the engine. |
| Stork uniflow steam engine | Converts steam energy into mechanical motion. |
| Flywheel and mechanical drive | Transmit and smooth mechanical power. |
| Plunger feedwater pump | Supplies water to the boiler. |
| Centrifugal pump | Moves water from the drainage waterway towards the river Maas. |
| Condenser | Condenses exhaust steam. |
| Wet air pump | Supports condensate and air removal. |
| Nieuwe Wetering, sluice and Maas | Represent the water management environment. |
| Low-water warning whistle | Alerts the player to a simulated low-water condition. |

### Flow legend

| Colour | Meaning |
| --- | --- |
| Purple | Saturated steam |
| Red | Superheated steam |
| Light red | Exhaust steam |
| Blue | Water |
| Brown | Mechanical power transmission |

### Operating challenges

The simulator introduces challenges associated with boiler water level, steam pressure, equipment faults, overheating and maintenance. Some scenarios can be resolved through timely intervention; others may end the game if ignored. Discovering the individual scenarios is part of the gameplay.

## Supported languages

| Language | Code |
| --- | --- |
| Nederlands | `nl` |
| English | `en` |
| Deutsch | `de` |
| Français | `fr` |
| Español | `es` |
| Italiano | `it` |

## Getting started

### Run locally

Clone the repository:

```bash
git clone https://github.com/Nebur667/Tuutorial.git
cd Tuutorial
```

Open `index.html` in a modern web browser. Alternatively, serve the repository locally with Python:

```bash
python3 -m http.server 8000
```

Then navigate to <http://localhost:8000>.

### Deploy using GitHub Pages

1. Open the repository settings on GitHub.
2. Navigate to **Pages**.
3. Select **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.
5. Open the published URL shown by GitHub once deployment is complete.

The expected GitHub Pages address is `https://nebur667.github.io/Tuutorial/` if Pages is enabled with the default configuration.

## Technical overview

The simulator is delivered as a self-contained HTML application using browser-native technologies:

- HTML5 for the interface.
- CSS for styling, responsive layout and animations.
- JavaScript for simulation state, interaction, game logic and localisation.
- SVG for the interactive machinery diagram and flow visualisation.
- Browser-based audio for machinery and event sound effects.
- Embedded assets for convenient single-file distribution.

No application server, database or build pipeline is required for basic operation. A modern browser with JavaScript enabled is required. Audio may require an initial user interaction, depending on browser autoplay policies.

### Repository structure

```text
Tuutorial/
├── index.html    # Simulator application
└── README.md     # Project documentation
```

Additional documentation, assets or licensing files may be introduced as the project evolves.

## Development and contributions

Feedback and proposed improvements are welcome, particularly in the areas of historical accuracy, educational value, accessibility, translations, gameplay, performance and mobile usability.

Before submitting a proposed change, open an issue describing its purpose. Where permission to modify and contribute has been granted, create a separate branch, keep changes focused and submit a pull request explaining the change and its testing. Avoid introducing unnecessary dependencies or increasing the size of embedded assets without good reason.

### Regression checklist

- Verify assembly and component placement with mouse and touch input.
- Test all three gameplay modes, including restart and completion.
- Check steam, water and mechanical state transitions.
- Verify warnings, faults, repair interactions and game-over conditions.
- Check all six languages for missing or clipped text.
- Test audio, portrait and landscape layouts, and mobile responsiveness.
- Check for browser console errors and unnecessary animation or rendering work.
- Update version information and documentation when preparing a release.

### Future development

Potential directions include closer visual resemblance to the original machinery, richer educational explanations, additional operating scenarios, improved accessibility and continued optimisation for mobile devices. These are possible development directions, not release commitments.

## Educational and safety disclaimer

Tuutorial is a simplified educational simulation. Its physical models, operating values, timings, controls and fault scenarios are adapted for gameplay and may differ substantially from real steam installations.

It is not a certified training system, engineering calculation tool, operating manual or substitute for professional instruction. In-game achievements do not constitute qualifications to operate boilers, steam engines or other machinery. Real equipment must only be operated by appropriately trained and authorised personnel in accordance with applicable procedures and safety requirements.

## Credits and acknowledgements

- **Concept and development:** Ruben C. J. Smit (2026).
- **Historical inspiration:** Stoomgemaal De Tuut, Appeltern, the Netherlands.
- **Feedback and testing:** volunteers of De Tuut, their families, players and external experts.
- **Copyright notice:** Monumentenstichting Baet & Borgh, as stated in the simulator.

Special thanks to the volunteers who preserve this remarkable piece of Dutch industrial heritage and keep its story alive for future generations.

## Copyright and licensing

© 2026 Monumentenstichting Baet & Borgh. All rights reserved, as stated in the simulator.

The software is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE), matching the licensing model of SimTuti. Noncommercial use, modification and redistribution are permitted subject to the license terms, including its provisions for qualifying institutions. Commercial use outside the permitted purposes requires separate permission from the rights holder. Logos and third-party materials may be subject to separate rights. The full license text governs.

## Visit the real De Tuut

Experience the historic steam pumping station in Appeltern and discover the machinery that inspired the simulator. Visit the [official website](https://www.stoomgemaaldetuut.nl/) for information about the museum, opening days and steam events.

---

**Preserving industrial heritage through interactive education.**
