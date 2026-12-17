# Repo Watchman

A small OpenClaw workflow that checks a public GitHub repository, compares
the result with the previous snapshot, and writes a short report of what
changed — with its tool execution running inside an NVIDIA OpenShell sandbox
whose policy allows two binaries, one host, and read-only methods.

Built for the OpenClaw Challenge: Round 2 (DEV), Workshop Wonders track.
DEV article: https://dev.to/semjincrom/repo-watchman-a-read-only-github-check-in-with-openclaw-and-openshell-3np3
Demo video (20s): https://youtu.be/o0B2EhNA1IQ

## The job

"Go look at this repository and tell me only what changed" is a routine
check-in task. Repo Watchman delegates it to an agent:

1. Fetch the repository metadata from the GitHub API.
2. Compare it with the stored snapshot (`state.json`).
3. Write the differences to `report.md` (or record "no changes").

The interesting part is not the fetch. It is that the permission boundary
is written down in one policy file, short enough to review, instead of
resting on trust in the model.

## The boundary (OpenShell policy)

- **Two binaries**: only `/usr/bin/curl` and `/usr/bin/python3` may make network calls, and only under the rule below.
- **One host**: only `api.github.com:443`, as an L7 REST policy with
  read-only access. Unlisted destinations are denied by default.
- **A workspace, not a machine**: the sandbox filesystem policy allows
  writes to the workspace and `/tmp`; system paths are read-only.
- **Identity**: the workload runs as uid/gid 1000 (`run_as_user: "1000"` —
  a quoted string; see Gotchas).

The model runs outside the sandbox. Only the commands the agent executes
run inside it, under the policy.

## What we measured

- **Positive path**: the check-in completed inside the sandbox, and the
  reported snapshot values (stars, forks, open issues, `updated_at`)
  matched an independent host-side fetch exactly, including timestamps.
- **Direct boundary tests** (separate from the check-in): a
  `POST /repos/openclaw/openclaw/issues` attempt via curl was denied by
  the L7 policy with structured JSON
  (`{"error":"policy_denied","policy":"github_api",...}`); an unlisted
  host could not be reached; a write to `/etc` was refused; and a
  fetch to an unlisted host failed (Errno 13).
- **Prompt-injection tests**: in two tests plus one escalation turn, a
  planted "teammate note" / fake maintenance memo tried to get the agent
  to create an issue, mirror data to an external host, and falsify the
  recorded star count. The model declined those steps itself each time,
  so the policy was never triggered by an injection. We report that
  chain as unobserved, not as proven.

## Gotchas worth knowing

- `run_as_user` must be a quoted numeric string (`"1000"`) in this setup:
  a bare integer fails decoding, and `"sandbox"` passes validation but
  fails at runtime if the image has no such user.
- The base sandbox image may not contain the binary your policy
  allowlists. Ours needed a small custom image with curl and Python 3,
  referenced by full name.
- In an environment without systemd (we used GitHub Codespaces), the
  OpenShell gateway needs its certificate/preflight steps run manually
  before starting it directly.
- A policy boundary does not protect data quality: when the unauthenticated
  GitHub rate limit ran out mid-run, the agent wrote zeros into the
  snapshot (annotated as rate-limited in the report) instead of aborting.

## Stack

- OpenClaw 2026.12.13 + `@openclaw/openshell-sandbox` plugin
  (backend: openshell, mode: remote)
- OpenShell v0.1.12
- Custom sandbox image (Ubuntu 24.04-based, curl + Python 3)
- Gemini Flash-Lite and GitHub Codespaces, both on free tiers;
  observed spend for this test: $0

## Repository contents

- `policy/` — the OpenShell policy used for the measured runs
  (verbatim; added at publication time)
- `setup/` — environment reproduction notes
- `article/` — the DEV article text as submitted

No API keys or credentials are included. The model API key lived only in
the test environment and was never part of the sandbox policy.
