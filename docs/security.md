# Security boundaries

[Back to the showcase](../README.md)

Campus runs student-controlled workloads on shared infrastructure. The design separates account access, source approval, execution and the decision to publish.

| Boundary | Control | What still needs attention |
| --- | --- | --- |
| Account and project access | Supabase Auth, project ownership checks and PostgreSQL row-level policies | Access to a GitHub repository and access to a Campus project are distinct. |
| Source selection | Check the revision, archive and approved command plan | A valid plan can still contain unsafe application logic. |
| Execution | Run preparation and tests in a separate lab environment | Isolation and resource limits still require operational maintenance. |
| Configuration | Distinguish server secrets from public build inputs | Masking build logs cannot make a bundled frontend value secret. |
| Exceptions | Record explicit decisions to deploy after failed tests | The recent audit log has limited retention. It is not a permanent compliance archive. |

## What the public demo contains

The walkthrough uses example accounts, repository metadata, commit identifiers, service states and resource measurements. The product tour illustrates a successful deployment. The recording does not provision a live student application.

This showcase contains no application source, build artifacts, private repository exports, credentials or operational configuration. The architecture is intentionally described at the component level.
