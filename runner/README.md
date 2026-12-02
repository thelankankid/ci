# Runner host

One Ubuntu 24.04 VM that runs the private repos' jobs instead of GitHub's paid runners. core-infra creates it
(Hetzner, Terraform) and runs `install.sh` from cloud-init.

thelankankid is a personal account, so there are no org-wide runners: a runner belongs to one repo. A dispatcher
watches the private repos for queued jobs labelled `tlk` and starts a runner for that repo, **one job in a fresh
container**, at most `TLK_RUNNERS` at a time. Nothing a job leaves behind reaches the next. The VM is never on the
tailnet; a job that needs it (netlab) joins for itself, as on GitHub's runners.

| File | What |
| --- | --- |
| `Dockerfile` | The job image: GitHub's runner image (pinned by digest) plus the AWS CLI, Docker Compose, Node.js, `gh`, `make`, `zip`, `rsync`, `xz`, `ssh` |
| `dispatch` | Polls for queued jobs, starts a one-job runner per job, removes runners whose job went away, pushes the heartbeat |
| `tlk-dispatch.service` | Keeps the dispatcher running |
| `tlk-runner-prune.*` | Every 4 hours, removes what jobs left in Docker |
| `install.sh` | Sets it all up; safe to run again |

## How a job runs

1. A private repo's job asks for `runs-on: tlk` (through `vars.CI_RUNNER`).
2. Within `TLK_POLL` seconds (10) the dispatcher sees it queued, asks GitHub for a single-use runner config for that
   repo (JIT: it takes one job and is then removed) and starts `tlk-runner:local` with it.
3. The runner takes the job, runs it and exits; the container goes with it.
4. A runner with no job after `TLK_IDLE` seconds (600: its job was cancelled) is removed and unregistered.

Requests carry the last ETag, and GitHub doesn't count an unchanged answer (304) against the App's rate limit, so
polling every 10 seconds is cheap.

What a job gets:

- The host's Docker (hygiene's actionlint and gitleaks, service containers). The workspace is at the same path on
  the host and in the container, so `docker run -v "$PWD:…"` works. A service container's ports are on
  `host.docker.internal`, not `localhost`.
- `NET_ADMIN` and `/dev/net/tun`, so `tailscale/github-action` can join the tailnet for that job.
- Not most tools GitHub's `ubuntu-latest` image preinstalls (Terraform, language runtimes beyond Python, browsers):
  use the `setup-*` actions, or add the tool to the `Dockerfile`.

## Heartbeat

Once a minute the dispatcher pushes `tlk_runner_*` to Argus (the stack's Influx line endpoint): `up`, `poll_ok`
(the last pass read GitHub), `busy`, `queued`, `oldest_queued_seconds`, `heartbeat_timestamp_seconds`,
`disk_free_bytes` and `disk_free_ratio` (the disk Docker and the caches use), and, from an hourly look at GitHub's
runner releases, `versions_behind` and `version_superseded_seconds` (how long since the first release newer than
the image's runner), and `start_ok` and `start_failed` (runners started and failed since the last push), labelled
`app=ci`, `fail_streak` (failed starts in a row) and `heals` (fixes tried since boot); plus `tlk_runner_version_info` with the image's runner version as a label, and `tlk_runner_start_error_info`
for the last runner that didn't start: `stage` (`config`: GitHub refused a runner config, `start`: `docker run`
failed, `exited`: the runner quit at once) and `code` (the HTTP or exit status), with `at_seconds`; for `config`, `reason` is GitHub's message, lowercased with
`_` for anything else. The details
(GitHub's message, the runner's last lines) are in the journal.

**Stale registrations.** Each runner is registered with GitHub before its container starts, and an account's runner
group holds at most 10,000. A start that fails, or a runner that quits without a job, has its registration removed;
and every 30 minutes (every 20 after GitHub refuses a config with HTTP 422, the group-full answer) the dispatcher
removes offline `tlk-*` registrations over 10 minutes old whose container is gone, at most 100 a run and one a second.
A delete is a write, and GitHub allows about 500 an hour: going over throttles everything the App does, the job reads
included (2 Dec 2026: 800 a run stopped the host seeing queued jobs). A pass that can't read every repo's jobs reports
`poll_ok` 0, so RunnerPollFailing fires. 30 Nov 2026: a missing job image made every start fail, the group filled, and GitHub refused
every new runner until this cleared it.

**Self-healing.** After 5 failed starts in a row with none working in between, the dispatcher tries a fix, at most
one every 15 minutes, in turn: a new App token and fresh cached answers; the job image removed and rebuilt; Docker
restarted (only when no runner is up). systemd restarts the dispatcher if it stops checking in for 20 minutes
(`WatchdogSec`), and whenever it exits. Argus alerts on the streak whatever the fixes do.
Argus alerts when the heartbeat stops (the host is down), a job has waited too long, GitHub can't be read, the disk
is nearly full, or the runner has been superseded for two weeks (GitHub stops giving jobs to runners that fall too
far behind). It needs `TLK_PUSH_URL` in `runner.env` and a metrics:write token in `/etc/tlk-runner/push.curl`
(`user = "<stack user>:<token>"`); core-infra writes both, with a token Argus mints. Without them nothing is sent.

## Caches

Every job starts in a fresh container, so tools that download what they need would download it every time. Two
caches live on the host instead, in `/srv/tlk-cache` (owned by the image's runner user), mounted into each job at
`/tlk-cache`:

| Cache | Set by | Saves |
| --- | --- | --- |
| npm's package cache, `/tlk-cache/npm` | `npm_config_cache` | `npm ci` reads packages from disk instead of the registry |
| Playwright's browsers, `/tlk-cache/ms-playwright` | `PLAYWRIGHT_BROWSERS_PATH` | `npx playwright install chromium` finds Chromium already there. Its system libraries are in the image (`Dockerfile`), so jobs skip `--with-deps` on this host |

So on this host a job doesn't use GitHub's npm cache: `node-ci.yml` sets `setup-node`'s `cache: npm` only on
GitHub's runners, and a repo's own `setup-node` steps do the same
(`cache: ${{ runner.environment == 'github-hosted' && 'npm' || '' }}`). Otherwise `setup-node` would upload the whole
shared cache to that repo's GitHub cache. Both caches are safe for jobs running at once: npm writes by content hash and
checks every package against the lockfile's integrity hash; Playwright takes a lock while it installs. The prune timer
deletes cache files no job has read for 14 days. Docker images need no cache of their own: jobs use the host's Docker,
so an image pulled once stays until it's been unused for 24 hours.

## Set it up

1. **A GitHub App** on your account: Settings → Developer settings → GitHub Apps → New GitHub App. Untick
   "Webhook: Active"; any homepage URL. Repository permissions: **Administration: read and write** (registering a
   repo's runner needs it) and **Actions: read** (to see queued jobs); Metadata: read comes with them. "Only on this
   account". Create it, note the App ID, generate a private key (`.pem`).
2. **Install it** (the App's page → Install App) on **only the private repos** that will use the runner. The
   dispatcher also skips public repos; GitHub's runners are free for them, and a public repo must never reach this one.
3. **The VM:** core-infra's Terraform writes the key to `/etc/tlk-runner/app.pem` and `TLK_APP_ID` to
   `/etc/tlk-runner/runner.env`, clones this repo at a pinned commit and runs `runner/install.sh`. By hand on any
   Ubuntu 24.04 machine: do the same as root.
4. **Send a repo's jobs to it:** the repo variable `CI_RUNNER=tlk`
   (`gh variable set CI_RUNNER -b tlk -R thelankankid/<repo>`). Its workflows read
   `runs-on: ${{ vars.CI_RUNNER || 'ubuntu-latest' }}`; deleting the variable sends them back to GitHub's runners.

## Run it

| To | Do |
| --- | --- |
| Watch it | Argus alerts on the heartbeat (RunnerHostDown, RunnerPollFailing, RunnerJobsStuck; argus `docs/runbooks.md`). On the VM: `journalctl -u tlk-dispatch -f`. The repo's Settings → Actions → Runners shows its `tlk-…` runner only during a job |
| See running jobs | `docker ps --filter label=tlk.repo` |
| Change limits | `TLK_RUNNERS`, `TLK_POLL`, `TLK_IDLE`, `TLK_REPOS` (only these repos) in `/etc/tlk-runner/runner.env`, then `systemctl restart tlk-dispatch` |
| Update the image | Dependabot opens the PR for a new runner base image here. Once a change to `runner/` is on main, core-infra's **Runner pin** workflow (daily) opens a PR there that moves `runner_ci_ref` to it; merge it and run core-infra's apply (Actions → Terraform → apply). The apply waits until no job is running (up to 45 minutes; `force` skips it), then rebuilds the VM from scratch (it holds no state); queued jobs run on the new one |
| Empty the caches | on the VM, `rm -rf /srv/tlk-cache/npm/* /srv/tlk-cache/ms-playwright/*`; they refill on the next jobs |
| Stop sending a repo's jobs | delete its `CI_RUNNER` variable; queued jobs keep the runner they were queued for |

## Security

- Only private repos' code runs here. Every job can use the host's Docker, which is as good as root on the VM.
- The VM holds one secret, the App key. With Administration write on the repos it's installed on, it could change
  their settings, so: install the App only on the repos that use the runner, keep the VM for this alone, and rotate the
  key (the App's page) if the VM is ever in doubt. Each job's container gets only its own single-use runner config.
- No inbound ports: the dispatcher and the runners call GitHub. core-infra's firewall allows outbound only.
- `unattended-upgrades` keeps Ubuntu patched.
