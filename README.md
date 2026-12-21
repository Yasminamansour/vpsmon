# Agentic VPS Monitoring system

Self-hosted system that builds and maintains the **memory** of an application running on one or more VPSes:
a knowledge graph, short summaries and log suggestions. A Monitoring Agent uses this memory to investigate
production problems and write reports.

- **Code copy**: a private git copy of the codebase, committed after each change.
- **Memory Agent**: builds and updates the graph, summaries and log suggestions.
- **Monitoring Agent**: investigations are triggered by hand or by Prometheus Alertmanager. Read-only on servers; reads
  logs over SSH; writes a report (verdict, confidence, evidence, recommendation) and notes in a
  cheatsheet.
- **Dashboard** (React) and **MCP server** for the developer's own agent.


## Install (Debian 12+, main server)

```bash
git clone https://github.com/Yasminamansour/vpsmon.git && cd vpsmon
```

```bash
(cd frontend && npm ci && npm run build)   # needs Node.js 20+; can be done on another machine
```

```bash
sudo ./deploy/install.sh
```

The service listens on `127.0.0.1:8080`. Do the setup wizard through an SSH tunnel, so nobody else can reach it first:

```bash
ssh -L 8080:127.0.0.1:8080 root@<main server>
```

Then open http://localhost:8080.

The `vpsmon` user must be able to read the codebase folder:

```bash
sudo setfacl -R -m u:vpsmon:rX /srv/app && sudo setfacl -R -d -m u:vpsmon:rX /srv/app
```

### HTTPS for remote access

Passwords and MCP tokens must not travel over plain HTTP. Example with Caddy (`/etc/caddy/Caddyfile`):

```
monitor.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

## Preparing each VPS

Create a dedicated SSH user for VPS Monitor and add the main server's SSH key to it.

**Read-only mode:** use a normal user without full sudo, and don't add it to the `docker` group. To let it inspect Docker, allow only read-only commands with `visudo -f /etc/sudoers.d/vpsmon`:

<details>
<summary>Sudoers rule (user <code>vpsmon-ro</code>)</summary>

```
vpsmon-ro ALL=(root) NOPASSWD: /usr/bin/docker ps, /usr/bin/docker ps *, /usr/bin/docker inspect *, /usr/bin/docker images, /usr/bin/docker images *, /usr/bin/docker image ls *, /usr/bin/docker image inspect *, /usr/bin/docker image history *, /usr/bin/docker history *, /usr/bin/docker container ls *, /usr/bin/docker container inspect *, /usr/bin/docker top *, /usr/bin/docker port *, /usr/bin/docker diff *, /usr/bin/docker stats *, /usr/bin/docker events *, /usr/bin/docker system df, /usr/bin/docker system df *, /usr/bin/docker network ls, /usr/bin/docker network ls *, /usr/bin/docker network inspect *, /usr/bin/docker volume ls, /usr/bin/docker volume ls *, /usr/bin/docker volume inspect *, /usr/bin/docker info, /usr/bin/docker version, /usr/bin/docker compose ls, /usr/bin/docker compose ls *, /usr/bin/docker logs *
```

</details>

- Replace `/usr/bin/docker` with the output of `command -v docker` if it differs.
- Remove `docker logs *` if investigations shouldn't read container logs.
- When editing the rule, avoid `*` in the middle of a command: it also matches spaces and can allow more than intended.
- With rootless Docker or Podman, the SSH user must be the one running the containers.
- To let the agent read root-owned config files, grant read access with `setfacl`.


## Using it

1. Finish the wizard. It asks for the servers, LLM, Prometheus, Brave key, Jev URL and access mode.
2. **Agent runs → Start full build.** The first build maps everything. Later code changes trigger update runs automatically.
3. If a build reaches its token limit it pauses. A banner asks whether to continue; the partial graph is kept.
4. Read the results under **Graph**, **Summaries**, **Log suggestions** and **Activity**.
5. **Investigations → New investigation**: ask about a problem. The report shows the verdict, evidence and what to
   change. Mark it wrong if it is, and tick memory entries that misled it.

### Alertmanager

**Settings → Alertmanager → Create new token**, then add the receiver shown there to your Alertmanager config
(URL `https://<host>/api/alertmanager`, the token as `authorization.credentials`, `send_resolved: true`). Each alert
group starts an investigation; alerts of the same group join it.

### MCP

Make a token in **Settings → MCP tokens**, then point your agent at `https://<host>/mcp` with
`Authorization: Bearer <token>`. For Claude Code:

```bash
claude mcp add --transport http vpsmon https://monitor.example.com/mcp --header "Authorization: Bearer vpsm_..."
```

Tools: `get_system_summary`, `list_services`, `get_service_details`, `search_graph`, `list_log_suggestions`,
`get_log_suggestion`, `list_changes`, `undo_change`, `restore_change`, `get_vps_status`, `list_paused_builds`,
`approve_continue`, `start_investigation`, `list_reports`, `get_report`, `give_feedback`.
`approve_continue` works only for tokens where it was turned on.


## Files on the main server

| Path | What |
|---|---|
| `/etc/vpsmon/config.yaml` | config (written by the wizard and Settings, hand edits fine) |
| `/etc/vpsmon/master.key` | key that encrypts the secrets; readable only by the `vpsmon` user |
| `/var/lib/vpsmon/secrets.enc` | SSH keys and API keys, encrypted |
| `/var/lib/vpsmon/vpsmon.db` | graph, summaries, suggestions, changes, runs, users (SQLite) |
| `/var/lib/vpsmon/repo/` | the private code copy (git) |
| `/var/lib/vpsmon/memory/system.md` | system summary for the Monitoring Agent |
| `/var/lib/vpsmon/patches/` | code logging patches |
| `/var/backups/vpsmon/<change id>/` | backups of config files changed on servers (on each server) |

Back up `/etc/vpsmon` and `/var/lib/vpsmon` separately: the encrypted secrets are useless without the key.

CLI: `vpsmon check`, `vpsmon create-user NAME`, `vpsmon reset-password NAME`.
