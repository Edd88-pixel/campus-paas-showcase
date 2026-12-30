# Engineering decisions

[Back to the showcase](../README.md)

## Keep one project, deploy services separately

A repository can contain both a frontend and an API. Asking a student to split the repository changes how they work. Running everything as one service makes it difficult to explain which part failed. Campus keeps one project while exposing each service's working directory, commands and deployment status.

**Trade-off.** Detection can make the wrong assumption. Students can inspect the proposed service configuration before allowing commands to run.

## Separate a failed test from a broken build

A student may need to demonstrate a working feature with an unrelated failing test. A failed build, missing artifact or process that cannot start is a different problem.

| Condition | Campus behavior |
| --- | --- |
| No test command | Run preparation only. |
| Recorded test failure | Allow an explicit owner decision to proceed. Keep the failed CI result and audit the decision. |
| Preparation error, timeout, build failure or startup failure | Block release. |
| Public endpoint has not passed its checks | Withhold the online status. |

This policy is specific to a teaching environment. A deployment and a passing test suite answer different questions.

## Use different infrastructure for static and server workloads

A static frontend does not need a long-running application process. Sending its output to a static host leaves lab capacity available for server workloads. The cost is maintaining two delivery paths and explaining their different configuration requirements.

## Distinguish a quota from a measurement

A project quota limits what a student can allocate. A time series shows how much the shared machines are using. An administrator can check both before changing limits. The values in the demo are illustrative and should not be interpreted as capacity benchmarks.
