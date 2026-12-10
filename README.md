# Autonomous Self-Balancing Vehicle

> [!NOTE]
> This repository is being updated with more up-to-date documentation in the coming weeks. If you have any questions in the meantime, feel free to reach out at [jyoon@olin.edu](mailto:jyoon@olin.edu)

Abstract— This paper presents a modular, open-source robotic platform designed for the study and development of two-wheeled single-tracked autonomous vehicles. Unlike proprietary or rigid systems, this platform utilizes a tubular frame architecture and 3D-printable components, allowing for nondestructive modification and rapid hardware iteration. We demonstrate the platform’s utility through a reaction wheelstabilized configuration, introducing a control methodology that actively modulates the system’s balance point in response to actuator torque. The integration of SLAM-based navigation with this decoupled stabilization approach provides a robust foundation for research in dynamically unstable systems.

[Design and Development of a Modular Open-Source Platform for
Two-Wheeled Self-Balancing Vehicles](docs/paper.pdf)

## Repository contents

- [`docs/paper.pdf`](docs/paper.pdf): the paper describing the platform
- [`docs/bill_of_materials_base.md`](docs/bill_of_materials_base.md) and [`docs/bill_of_materials_full.md`](docs/bill_of_materials_full.md): parts lists for the base and full configurations
- [`docs/CAD/`](docs/CAD): 3D-printed parts, as STEP (for editing) and STL (for printing)
- [`docs/STM32/`](docs/STM32): STM32CubeIDE project for the STM32F411CE controller (USB CDC serial)

## Building the firmware

Open `docs/STM32` in STM32CubeIDE (*File → Import → Existing Projects into Workspace*) and build. The IDE generates the `Debug/` folder, so build output is not kept in the repository.
