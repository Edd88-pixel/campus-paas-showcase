# How Campus handles a deployment

[Back to the showcase](../README.md)

A student can keep an API and a website in the same GitHub repository. Campus treats the repository as the source of a project and each service as a separate unit of deployment. That distinction matters when one service needs a running process and another only produces files.

## From repository to release

```mermaid
flowchart TD
    S["Student"] --> UI["Campus web app"]
    UI --> API["Campus API"]
    G["GitHub repository"] -->|Selected revision| API
    API -->|Identity and project state| DB["Supabase Auth and PostgreSQL"]
    API -->|Approved plan and source archive| CI["Isolated CI executor"]
    CI -->|Result| W["Deployment worker"]
    W -->|Static assets| CF["Cloudflare"]
    W -->|Server process| CO["Coolify"]
    CO --> TR["Traefik"]
    TR --> H["Application and URL checks"]
    CF --> H
    H -->|Release status| API
```

### 1. Inspect the repository

Campus identifies service directories and proposes a framework, runtime and commands. In the Clima Douala example, the student reviews an Express API and a Vite frontend. The API needs a listening port. The frontend needs a build output directory.

### 2. Bind approval to a revision

The platform records what the student approved, including the branch, working directory, environment and commands. It checks the plan fingerprint, commit identifier and source archive before deployment. A branch name alone would allow a later push to change the input after review.

### 3. Prepare and verify

A worker hands preparation and optional tests to an executor in the lab environment. Campus can run this process independently of GitHub Actions. If no test command exists, the pipeline only prepares the project. A successful preparation makes no claim about application tests.

### 4. Choose a delivery path

| Workload | What gets delivered | Operational concern |
| --- | --- | --- |
| Static site | Build output to Cloudflare Static Assets | A value bundled into JavaScript is visible to visitors. |
| Server application | A running service managed by Coolify and routed through Traefik | The process must start and listen on the expected port. |

### 5. Check the result

A build can succeed while a process fails to start. Campus checks the application and its public URL before reporting it online. A student can then inspect deployment history and the status of each service.

## Operating the shared lab

Administrators manage student access, project counts, CPU and memory limits. The resources view separates host and laboratory measurements. This helps distinguish a student's allocation from actual machine usage.

[Engineering decisions](decisions.md) · [Security boundaries](security.md)
