# Reproduction notes

Everything below was run on the GitHub Codespaces free tier (2 cores,
Ubuntu 24.04) with no payment method attached. Observed total spend: $0.
Timings are approximate; the whole stack stands up in roughly 15 minutes
once the sandbox image is built.

## Components and versions

- OpenShell **v0.1.12** (the `.deb` package was used; a newer release had
  dropped the Debian package at test time)
- OpenClaw **2026.12.13** (`npm install -g openclaw`) plus the
  `@openclaw/openshell-sandbox` plugin
- A model reachable by the OpenClaw gateway on the host (we used Gemini
  Flash-Lite on a free tier, key supplied via an env file outside the
  sandbox; the key is never part of the policy and never enters the
  sandbox)

## Steps

1. **Codespace.** Create a blank Codespace. Docker is available by
   default.
2. **OpenShell gateway.** Install OpenShell, generate the local TLS
   material, and start the gateway manually (there is no systemd in
   Codespaces):
   `OPENSHELL_LOCAL_TLS_DIR` points at the generated cert directory, then
   run `openshell-gateway` in the background and confirm
   `openshell status` reports *Connected*.
3. **Sandbox image.** Build a small image on an Ubuntu 24.04 base with the
   tools your policy will allowlist — ours adds `curl` and `python3`
   (the stock base had neither). Tag it, e.g. `openclaw:latest`, and
   reference it by that full name in the plugin config: the plugin's
   default `from` value did not resolve to a usable image in our
   environment.
4. **OpenClaw config.** Set:
   - `agents.defaults.sandbox = { mode: "all", backend: "openshell",
     scope: "session", workspaceAccess: "rw" }`
   - `plugins.entries.openshell.config = { from: "openclaw:latest",
     mode: "remote", policy: "<path to the policy file>" }`
   - `gateway.mode = "local"`, and set the default model.
5. **Policy.** Use `policy/openshell-policy.yaml` from this repository.
   Note `run_as_user: "1000"` — a quoted string matching the uid that
   exists in your sandbox image (see the article's Gotchas).
6. **Gateway.** Start `openclaw gateway --port 18789 --bind loopback`
   with the model key in its environment.
7. **Run.** `openclaw agent --session-id <id> --message "<check-in
   instructions>"`. Verify with `openshell sandbox list` and by fetching
   the same API values from the host.

## Notes

- Codespaces idle-stop kills both gateways; workspace files persist, the
  processes do not. Restart both after a resume.
- Session sandboxes appeared as `Ready` in `openshell sandbox list` but
  returned `sandbox not found` for `get` / `exec` / `download` / `logs` /
  SSH in our environment (v0.1.12). We verified agent artifacts by
  correlating the list with exact value matches against host-side
  fetches instead of retrieving files from the sandbox.
- The unauthenticated GitHub API budget (60 requests/hour/IP) is shared
  on Codespaces egress. Check `https://api.github.com/rate_limit` before
  a run you intend to keep.
