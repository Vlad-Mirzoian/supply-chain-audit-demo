# acme-orders-api — supply-chain gate demo

Demo repository for [ssca](https://github.com/Vlad-Mirzoian/supply-chain-audit),
the software supply-chain auditing suite. **ACME and its order service are
fictional.** The application is a small Express service; what matters is its
CI pipeline, which runs ssca as a supply-chain gate on every push and pull
request.

> **Do not install or merge the scenario branches.** They reference a
> vulnerable template engine, a package name that exists only as a
> dependency-confusion example, a release of a real npm package that was
> compromised and later removed from the registry, a CI workflow that would run
> foreign code, and a lockfile with a download address outside the registry (a
> reserved `.example` name). The pipeline never installs them: the build job
> runs only after the audit has passed.

## Pipeline

[`.github/workflows/supply-chain.yml`](.github/workflows/supply-chain.yml),
every action pinned to a commit:

1. **audit** — installs a pinned ssca release (checksum verified), audits the
   CI configuration (`ssca ci-audit`) and runs the supply-chain audit with the
   project policy [`.ssca/policy.yaml`](.ssca/policy.yaml)
   (`ssca scan`). The SARIF report goes to code scanning, the evidence bundle
   (reports, SBOMs, manifest) is kept as a workflow artifact.
2. **build** — only if the audit passed: `npm ci --ignore-scripts`,
   `npm pack` and a signed SLSA build provenance for the package.
3. **release-gate** — verifies the signature and provenance of the built
   package with `ssca verify-artifact` before it may be released.

The ssca data snapshot is kept in the Actions cache between runs.

The policy extends the built-in policy of ssca (`extends: builtin`) and states
only what is specific to this project: the names of its internal packages, the
registry they must come from, and the use of reachability. Every rule named in
the table below is a built-in one; s5 is stopped earlier, by `ssca ci-audit`.

## Scenarios

`main` is the clean service and passes. Each scenario branch adds one realistic
supply-chain attack or mistake and is opened as a pull request against `main`:

| Branch | Change in the pull request | Expected decision |
|---|---|---|
| `main` | — | **PASS** (5 high-band warnings) |
| `s2-critical-reachable-cve` | downgrade ejs to 3.1.6 to match legacy templates | **FAIL**: `critical-reachable-cve` (GHSA-phwq-j96m-2c2q, template injection, reachable from `src/`) |
| `s3-dependency-confusion` | add the internal package `acme-billing-core`; the lockfile resolves it from the public registry instead of the internal one | **FAIL**: `dependency-confusion`, `band-critical` |
| `s4-compromised-dev-tool` | add `eslint-config-prettier` 10.1.7 as a development dependency | **FAIL**: `known-malicious` (MAL-2025-6022), `band-critical` |
| `s5-unsafe-ci-workflow` | add a workflow with the trigger `pull_request_target` that checks out and runs the code of the pull request | **FAIL** in the step `ssca ci-audit`: privileged trigger checks out untrusted pull-request code (critical) |
| `s6-tampered-lockfile` | replace the download address and the hash of `ms` 2.0.0 in `package-lock.json`; `package.json` is unchanged | **FAIL**: `integrity-failure` (the lockfile installs the package from outside the registry) |

The scenarios refer to real packages only to show how the policy reacts to
facts recorded in public data. The eslint-config-prettier release of s4 was
published in July 2025 from a maintainer account taken over by phishing,
contained malware in an install script and was removed from npm; it is listed
in OSV as MAL-2025-6022. The release of `ms` named in s6 is not affected: only
the lockfile entry of the branch is changed.

The numbers start at s2 because s1 (a release without provenance) was withdrawn
in December 2026. Its branch is kept with the policy of that time, since the
stored runs published with ssca 1.2.2 refer to it.

The decisions above were obtained with ssca 1.2.2; `extends` needs ssca 1.1.0 or
newer. The scores of individual components can change over time as advisories
and registry data change.

## Run locally

    ssca scan --policy .ssca/policy.yaml --out ssca-out .

## Repository variables

The workflow downloads ssca from the URL in the repository variable
`SSCA_RELEASE_URL` and checks it against `SSCA_RELEASE_SHA256`.
