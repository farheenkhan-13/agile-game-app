# Agile Game App – Car Racing Simulator

## Project Description
**Agile Game App** is a car racing simulator where players select and tune performance cars, race across dynamic weather tracks, record lap telemetry, and compete on global time-trial leaderboards. Built to demonstrate end-to-end Agile development, Git branching, GitHub Issues, and Kanban board workflows.

## Project Objectives
- Deliver responsive car driving physics (steering, drifting, nitro boost, braking).
- Allow players to customize and upgrade vehicles in a virtual garage.
- Track accurate lap times, sector splits, and checkpoint validation.
- Maintain a global and friends leaderboard for competitive racing.

## Team Members & Roles
| Member | Agile Role | Primary Responsibility |
| :--- | :--- | :--- |
| **Zaid** | Product Owner | Defines racing features, prioritizes backlog, and validates gameplay vision. |
| **Meera** | Scrum Master | Facilitates sprints, maintains the Agile board, and resolves team blockers. |
| **Aarav** | Physics & Gameplay Developer | Implements car controls, speed, drift physics, and lap timing. |
| **Zara** | UI & Garage Developer | Builds HUD speedometer, car selection garage, and track menus. |
| **Rohan** | QA & Telemetry Tester | Tests lap timing accuracy, verifies Acceptance Criteria, and logs bugs. |
| **Farheen** | Scrum Master | Facilitates sprints, maintains the Agile board, and resolves team blockers. |

## Tools & Technologies
- **Version Control:** Git & GitHub (`main` + `feature/*` branching)
- **Agile Management:** GitHub Issues & GitHub Projects (5-Column Agile Board)
- **Documentation:** Markdown (`.md`)
- **Simulator Stack (Planned):** Unity / C# / Firebase Realtime Leaderboard

## Branching Strategy
- `main`: Stable, tested simulator releases only.
- `feature/*`: Isolated branches for individual features before Pull Request review:
  - `feature/car-physics`
  - `feature/garage-tuning`
  - `feature/track-time-trial`
  - `feature/leaderboard-api`

## Repository Structure
- `README.md` — Project overview, team roles, and branching workflow
- `Stakeholders.md` — Internal and external stakeholder analysis
- `User-Stories.md` — Prioritized product backlog of 8 racing user stories
- `Acceptance-Criteria.md` — Testable Given-When-Then criteria
- `DoR-DoD.md` — Definition of Ready and Definition of Done checklists

## Agile Board Workflow
`Backlog` → `To Do` → `In Progress` → `Review` → `Done`
