
# Multi-UAV Search & Rescue Carrier System

![TEKNOFEST](https://img.shields.io/badge/TEKNOFEST-2025-purple)
![UAV](https://img.shields.io/badge/Platform-Multi--UAV-blue)
![Robotics](https://img.shields.io/badge/Engineering-Robotics-green)
![Embedded](https://img.shields.io/badge/Development-Embedded%20Systems-orange)
![Status](https://img.shields.io/badge/Status-Proposal%20Stage-yellow)

## Project Overview

The **Multi-UAV Search & Rescue Carrier System** is a proposed unmanned aerial vehicle platform developed as part of a university engineering team for TEKNOFEST 2025.

The concept involves a primary carrier drone designed to transport and deploy four smaller UAVs over a disaster area.

Following deployment, the smaller drones would perform distributed aerial searches to help identify individuals in distress and support emergency response coordination.

The project combines UAV system architecture, mechanical integration, electrical engineering, and embedded control development.

> **Project status:** Competition proposal stage. The complete multi-UAV carrier system was not manufactured, integrated, or flight-tested.

---

## Mission Concept

The proposed mission consists of the following stages:

1. A primary UAV transports four smaller drones toward a disaster area.
2. The carrier reaches a designated search location.
3. A deployment mechanism releases the smaller UAVs.
4. The sub-drones distribute across assigned search regions.
5. Onboard sensing supports the search for individuals requiring assistance.
6. Search information is intended to support rescue coordination.

These stages describe the planned mission architecture, not a completed autonomous operation.

---

## System Architecture

```mermaid
flowchart TD
    A[Primary Carrier UAV] --> B[Mechanical Deployment System]
    B --> C[Sub-Drone 1]
    B --> D[Sub-Drone 2]
    B --> E[Sub-Drone 3]
    B --> F[Sub-Drone 4]
    C --> G[Search and Rescue Mission]
    D --> G
    E --> G
    F --> G
    G --> H[Rescue Coordination]
```

---

## Engineering Scope

### 1. Carrier UAV Mechanical Concept

The mechanical design work focused on a carrier platform intended to house, transport, and deploy four smaller UAVs.

Key engineering considerations included:

- Carrier structure and packaging
- Sub-drone mounting and retention
- Deployment mechanism configuration
- Weight distribution
- Mechanical integration requirements
- Safe separation between the carrier and deployed drones

The carrier mechanical integration concept was not developed into a validated physical system.

### 2. Electrical System Design

The team developed the electrical and power architecture for the sub-drone units.

The documented scope includes:

- Electrical circuit design
- Power distribution planning
- Embedded electronics integration
- Subsystem electrical architecture

The project's original documentation reports that electrical components functioned during isolated testing. Supporting test records have not yet been uploaded to this repository.

### 3. Embedded Control Development

Embedded control logic was developed for the proposed sub-drone units.

The original project documentation reports isolated functionality testing.

The source code and associated test results are not currently available in the repository.

### 4. UAV Deployment Mechanism

The planned mechanical release mechanism was a central engineering challenge.

The design required reliable separation of four UAVs from the carrier while maintaining mechanical clearance and safe deployment conditions.

During project review, the reliability of the mechanical integration and release mechanism remained a significant unresolved technical risk.

No physically validated deployment system was completed.

---

## Main Engineering Challenge

The most significant integration challenge was the deployment of multiple drones from a single carrier aircraft.

The electrical and control subsystems were developed separately, but the complete design required further work on:

- Mechanical retention and release
- Separation clearance
- Structural integration
- Flight stability during deployment
- System-level validation

This experience highlighted the importance of verifying interfaces between mechanical, electrical, and embedded subsystems.

---

## Technical Skills

| Engineering Area | Project Scope |
|---|---|
| UAV System Design | Multi-aircraft mission architecture |
| Mechanical Engineering | Carrier and release-mechanism concept |
| Electrical Engineering | Sub-drone circuit and power architecture |
| Embedded Systems | Sub-drone control logic |
| System Integration | Mechanical-electrical interface planning |
| Robotics | Multi-UAV search mission concept |
| Engineering Documentation | Competition proposal preparation |

---

## Repository Structure

```text
multi-uav-search-rescue-carrier/
├── CAD_Design/
│   └── photo
├── Electrical_System_Selection/
│   └── photo
├── Simulation/
│   └── simulation
├── README.md
└── LICENSE
```

The engineering directories currently contain placeholder files. CAD documentation, electrical schematics, control source code, and testing evidence may be added when available and authorized for public distribution.

---

## Project Status

| Development Area | Status |
|---|---|
| TEKNOFEST 2025 technical proposal | Prepared |
| Electrical architecture | Documented as completed |
| Embedded control logic | Documented as developed |
| Isolated subsystem tests | Reported in original documentation |
| Carrier deployment mechanism | Unresolved |
| Complete physical system | Not built |
| Integrated flight testing | Not conducted |
| Competition advancement | Did not pass technical review |

---

## Key Engineering Lessons

This project demonstrated how system-level feasibility depends on the integration of multiple engineering disciplines.

Although individual electrical and embedded components were developed, the mechanical deployment mechanism introduced additional challenges requiring further validation.

The project reinforced the importance of mechanical-electrical integration, interface requirements, reliability assessment, and realistic feasibility evaluation during early-stage UAV development.

---

## Team

Developed as part of a university engineering team for TEKNOFEST 2025.

## Author

**Yaser Raslan**

Mechatronics Engineering | UAV Design | Robotics | Mechanical Systems

[GitHub Profile](https://github.com/yasoking)

## License

See [LICENSE](LICENSE).
