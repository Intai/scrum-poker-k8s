## Overview

Scrum Poker is a real-time web application for agile planning-poker estimation. Each team gets a persistent room with a stable URL which stays valid across sprints. Participants vote on stories using a configurable voting system (Fibonacci, T-shirt, Linear, Powers, or custom), with votes hidden until reveal. After voting, each participant places a bet (consensus, exact, or over/under) on the outcome; once everyone has voted and bet, results auto-reveal and update a leaderboard that accumulates across rounds. State is synchronised across clients over WebSockets and survives reconnects and mid-round joins.

## Tech Stack

- `ESLint` for code linting and formatting.
- `React`, `shadcn/ui`, `Tailwind CSS`, `Zustand`, `Zod`, `React Compiler` for UI development.
- `Ramda` for functional programming.
- `RxJS` for interactive functional programming.
- `i18next` for localisation.
- `date-fns` and `date-fns-tz` for date time manipulation.
- `Jest`, `React Testing Library` and `RxJS Marbles` for unit testing and coverage.
- `Docker compose`, `Kubernetes` and `Helmfile` for containerisation and deployment.
- `Terraform` for provisioning cloud resources.
- `GitHub Actions` for CI/CD.

## Local Development

- `make dev` to start development environment on port 8080.
- `make dev-bg` to start development environment in background.
- `make dev-stop` to stop development environment.
