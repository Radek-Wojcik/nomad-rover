# Nomad

Mechanical design of Nomad, a modular Mars rover built by the KoNaR student robotics club at Wrocław University of Science and Technology: chassis, independent suspension, 6-DOF manipulator, active cooling and all-terrain wheels.

![License](https://img.shields.io/badge/license-All%20rights%20reserved-red) ![CAD](https://img.shields.io/badge/CAD-Fusion%20360-informational)

<img src="docs/assets/castrol-stand.jpg" alt="Nomad rover with its robotic arm raised on a display stand at an exhibition" width="450">

## Key features

- **Four independent drive modules** — each wheel has its own BLDC motor with a planetary gearbox, mounted on an independent suspension for manoeuvring in rough terrain.
- **Modular aluminum frame** — 6061 aluminum alloy with latch-fastened modules, so components can be swapped without tools.
- **6-DOF manipulator with a tool changer** — custom 100:1 cycloidal gearboxes and quick tool exchange; the design is in the [chwytatron](https://github.com/Radek-Wojcik/chwytatron) repository.
- **3D-printed composite wheels** — custom tread, checked with a finite-element simulation of the tire; a damaged wheel can be reprinted quickly.
- **Active cooling for the computing units** — fans keep the GPU and other electronics at working temperature.
- **Mass** — about 50 kg.

## Gallery

<table>
<tr>
<td><img src="docs/assets/rover-front.jpg" alt="Front view of the rover with the arm raised" width="300"></td>
<td><img src="docs/assets/rover-side.jpg" alt="Side view of the rover showing the four-wheel suspension" width="400"></td>
<td><img src="docs/assets/nomad-rover.jpg" alt="Nomad rover with its robotic arm raised, on a dark floor against a plain wall" width="300"></td>
</tr>
<tr>
<td><img src="docs/assets/electronics-bay.jpg" alt="Open electronics bay with modular boards in a rack" width="400"></td>
<td><img src="docs/assets/wheel-closeup-1.jpg" alt="Close-up of a 3D-printed rover wheel with a lattice tread" width="300"></td>
<td><img src="docs/assets/wheel-closeup-2.jpg" alt="Wheel and suspension fork seen from the side" width="300"></td>
</tr>
<tr>
<td><img src="docs/assets/field-test.jpg" alt="Rover with its arm extended during a test in an industrial hall" width="300"></td>
<td><img src="docs/assets/hall-test.jpg" alt="Rover on a metal grating floor in an industrial hall" width="400"></td>
<td><img src="docs/assets/render-rover.jpg" alt="CAD render of the complete rover with the manipulator" width="300"></td>
</tr>
<tr>
<td colspan="2"><img src="docs/assets/render-suspension.jpg" alt="CAD render of the chassis and suspension with four wheels" width="500"></td>
<td><img src="docs/assets/tire-fea.png" alt="Finite-element simulation of tire deformation, color-coded displacement" width="300"></td>
</tr>
</table>

## My role

Coordinated the mechanical engineering team of the rover through the whole design-to-manufacturing process (2024–2026). The mechanical team had five members, including me as coordinator, in a project team of about ten people. The electronics and software are developed by other members of the club.

## Competitions

The Nomad project won second place in the Freestyle category at RobotChallenge 2026 in Beijing and took part in KoKoS 2025 (finalist in the Vehicle category), the Robotic Tournament in Rybnik (2025) and ENRICH 2025 in Zwentendorf, and was presented again at KoKoS 2026.

## License

Copyright (c) 2026 Radosław Wójcik. All rights reserved. No use, copying, modification or distribution without the author's written permission. See [LICENSE](LICENSE).

## Author

**Radosław Wójcik** — [GitHub](https://github.com/Radek-Wojcik)
