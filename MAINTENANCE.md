# Homelab Maintenance — Host Updates

Update runbook for the host `quanianitis` (Debian 13 trixie, Homebrew/Linuxbrew,
`frpc`, Tailscale, `rex`).

**Scope:** host-level tooling only — apt packages, Homebrew, `frpc`, and
standalone binaries. Out of scope:

- **In-cluster / ArgoCD-managed apps** — have their own upgrade procedure.
- **k3s** — has its own upgrade procedure.

No automatic upgrades are configured (`unattended-upgrades` is not installed;
`apt-daily.timer` only refreshes package lists). Everything below is manual.

## Installed Components (as of 2026-12-31)

| Component | Current | Installed via | Update method |
|---|---|---|---|
| Debian packages (`gh` 2.46.0, `git`, `nodejs`/`npm`, `zsh`, `nfs-kernel-server`, `open-iscsi`, microcode/firmware, …) | trixie | `apt` | `apt full-upgrade` |
| `rex` | 1.0.1 | `apt` from `pkgs.superlogical.com` (pinned) | `apt full-upgrade` + user-unit restart |
| Homebrew (Linuxbrew) at `/home/linuxbrew/.linuxbrew` | 7.0.23 | brew | `brew update && brew upgrade` |
| `tailscale` | 1.106.5 | brew formula (runs as systemd `sh.brew.tailscale.service`) | `brew upgrade` + unit restart |
| `1password-cli` | cask | brew cask | `brew upgrade --cask` |
| `frpc` | 0.69.1 | `~/deploy/frp-client/setup.sh` | bump `FRP_VERSION`, re-run `setup.sh`, restart unit |
| `helm` | 3.17.3 | manual download (`/usr/local/bin` + shadow copy in `~/.local/bin`) | get-helm-3 script |
| `kustomize` | 5.8.3 | manual download (`~/.local/bin`) | download release |
| `jq` | 1.7.1 | brew + manual copy in `~/.local/bin` | `brew upgrade jq` |
| `mcp-grafana` | 2.10.0 | manual download (`~/.local/bin`) | re-download release |
| `qodercli` | 1.2.8 | self-managed symlink into `~/.qoder/bin` | auto-managed, leave alone |

**Not installed** (no update step needed): snap, flatpak, nix, pip/pipx/uv,
cargo/rustup, go, docker/podman, argocd CLI, kubectl krew/plugins,
unattended-upgrades. `npm ls -g` is empty.

## 1. Debian / apt

```bash
sudo apt update
apt list --upgradable
sudo apt full-upgrade -y
sudo apt autoremove --purge -y
```

Notes:
- `rex` is pinned to `pkgs.superlogical.com` (`/etc/apt/preferences.d/rex`).
  Do **not** install Debian's `rex` 1.16.0; `apt upgrade` only pulls from the
  pinned repo.
- Kernel, microcode, or firmware changes require a reboot — see the end of
  this runbook.

## 2. Homebrew (Linuxbrew)

```bash
brew update
brew outdated
brew upgrade
brew upgrade --cask 1password-cli
brew cleanup --prune=all
brew doctor
```

Optional drift check against dotfiles (many Brewfile entries are intentionally
not installed on this host):

```bash
brew bundle check --file=~/Documents/dotfiles/homebrew/Brewfile || true
```

## 3. frpc (host systemd unit)

Source of truth: `~/deploy/frp-client/`. Bump `FRP_VERSION` (currently `0.69.1`,
latest is `0.73.0`), then:

```bash
cd ~/deploy/frp-client
FRP_VERSION=0.73.0 make setup        # downloads binary, re-creates user/dirs (idempotent)
```

Notes:
- Keep the VPS-side `frps` (`root@47.250.55.24`, `/etc/frp/frps.toml`) on the
  same version.
- Only run `make configure` if `frpc.toml` changed; `make secret-rotate` if the
  1Password token rotated.

## 4. Standalone binaries

```bash
# helm — updates /usr/local/bin/helm (the one that wins in PATH)
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# kustomize
VER=v5.8.4   # set to latest release
curl -sLo- "https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2F${VER}/kustomize_${VER}_linux_amd64.tar.gz" \
  | tar xz -C ~/.local/bin kustomize

# jq — brew jq already shadows the ~/.local/bin copy
brew upgrade jq

# mcp-grafana — re-download when a new tag appears
TAG=$(gh release view -R grafana/mcp-grafana --json tagName --jq .tagName)
gh release download -R grafana/mcp-grafana --pattern 'mcp-grafana_Linux_x86_64.tar.gz' --dir /tmp
tar xzf /tmp/mcp-grafana_Linux_x86_64.tar.gz -C /tmp mcp-grafana
install -m 0755 /tmp/mcp-grafana ~/.local/bin/mcp-grafana
```

Housekeeping: `helm` and `jq` exist twice — `/usr/local/bin` and brew win over
`~/.local/bin`, so the `~/.local/bin/helm` and `~/.local/bin/jq` copies are
shadowed and can be deleted. `~/.local/bin/mcp-grafana.copy` is a stale backup.
Leave `~/.local/bin/qodercli` alone (managed by Qoder).

## 5. Restart Services (run after all updates above)

```bash
sudo systemctl restart frpc
sudo systemctl restart sh.brew.tailscale.service
systemctl --user daemon-reload
systemctl --user restart rex.service   # ends all Rex sessions
```

Notes:
- Tailscale runs as the system unit `sh.brew.tailscale.service`, **not**
  `brew services` (which reports it as `none`). Do not use
  `brew services restart tailscale`.
- `rex`'s apt upgrade never restarts the user unit; the restart ends every open
  Rex session.

## 6. Verify

```bash
systemctl is-active frpc sh.brew.tailscale.service
systemctl --user is-active rex.service

# cluster health (k3s upgrade is out of scope here)
kubectl get pods -A | grep -vE 'Running|Completed|Succeeded' || echo "all pods healthy"

# frp ingress path
curl -sk --resolve argocd.62a.quanianitis.com:443:10.43.201.212 \
  https://argocd.62a.quanianitis.com/ -o /dev/null -w '%{http_code}\n'
curl -sI https://argocd.62a.quanianitis.com/ | head -5
```

If the first `curl` fails while pods are healthy, the pinned gateway ClusterIP
has drifted — see the re-pin procedure in `~/deploy/frp-client/README.md`.

Reboot if the kernel or firmware changed:

```bash
[ -f /var/run/reboot-required ] && cat /var/run/reboot-required && sudo reboot
```
