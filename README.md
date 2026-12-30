# Campus PaaS

A student can bring a GitHub repository to Campus, review how its services will run and follow a deployment to a public HTTPS address. Administrators can manage the shared lab without giving students access to the underlying servers.

[**Full walkthrough · 1 min 12 s (MP4)**](https://github.com/Edd88-pixel/campus-paas-showcase/raw/refs/heads/main/media/campus.mp4) · [Architecture](docs/architecture.md) · [Engineering decisions](docs/decisions.md) · [Security](docs/security.md)

[![Campus product tour showing project search, service deployment, history and activity](media/preview.gif)](https://github.com/Edd88-pixel/campus-paas-showcase/raw/refs/heads/main/media/campus.mp4)

The recording combines the running Campus interface with its animated product tour. Accounts, GitHub responses, deployment outcomes and infrastructure metrics are simulated. No live student workload was deployed for this recording.

## One repository, two services

Clima Douala is a sample weather application. Its Express API needs a running process, while its Vite frontend produces static files. Campus identifies both services in one repository and lets the student review their settings before authorizing execution.

| In the walkthrough | What to look for |
| --- | --- |
| 00:00 — Import | Find the GitHub repository and inspect the services Campus detected. |
| 00:13 — Review | Check the API directory, listening port and commands. |
| 00:32 — Product tour | Follow verification, deployment, release history and activity. |
| 00:55 — Administration | Inspect student quotas and compare host and lab usage. |

![Clima Douala deployment with both services online](media/deployment.webp)

## What happens after approval?

Campus checks the approved plan against the source revision, prepares the project in an isolated lab and runs any configured tests. Static builds go to Cloudflare. Server applications run through Coolify and Traefik. Campus checks the application and its URL before marking the release online.

A failed test and a failed build lead to different decisions. A project owner can explicitly proceed after a recorded test failure. The CI result stays failed and the decision is audited. A failed build or startup blocks the release.

[Follow a deployment through the system](docs/architecture.md) · [Read the reasoning behind these choices](docs/decisions.md)

## Inside the workspace

| [Review a service](media/import.png) | [Manage quotas](media/quotas.png) | [Inspect resources](media/resources.png) |
| --- | --- | --- |
| [![Express service settings](media/import.png)](media/import.png) | [![Student quota editor](media/quotas.png)](media/quotas.png) | [![CPU and memory charts](media/resources.png)](media/resources.png) |

## Technology

| Responsibility | Components |
| --- | --- |
| Student and administrator workspaces | React, TypeScript, Vite, Tailwind CSS |
| API and background jobs | Node.js, Express, GitHub integration |
| Accounts and data | Supabase Auth, PostgreSQL, row-level security |
| Build and delivery | Isolated CI executor, Coolify, Traefik, Cloudflare Static Assets |

## Source availability

Campus is a closed-source project. This repository contains only the public case study and demonstration media. The application, deployment configuration and operational data remain private.
