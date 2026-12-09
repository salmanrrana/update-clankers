# Troubleshooting

Read only when the runner cannot complete. Inspect the printed failure and the affected agent's log, not every log.

| Blocker | Action |
| --- | --- |
| Python missing/older than 3.10 | Check `python3`, `python`, or Windows `py -3 --version`. If unavailable, report the prerequisite; don't install it silently. |
| Agent skipped unexpectedly | Inspect PATH and activate its intended Node/shell environment. Aliases/functions and inactive installations aren't visible. WSL updates Linux CLIs, not Windows CLIs. |
| npm `E404` from a corporate/private registry | The configured proxy may not serve these public packages. With the user's approval and where policy permits, retry affected agents with `--npm-registry https://registry.npmjs.org`. This explicitly overrides lookup/install registries without editing `.npmrc`; no automatic fallback. |
| npm prefix mismatch / unknown package shim | Compare the printed executable target with the manager's global package location. Don't install a second copy using an unrelated npm. |
| Unknown older Codex | Older releases have no `update` subcommand. Identify the original installer and its documented update procedure; never pass `update` as an agent prompt. |
| pnpm installation group | pnpm 11 can replace a whole group when adding one package. Update the group manually, preserving its other packages; the runner intentionally refuses this case. |
| Unsupported manager/layout | Nix, Scoop, WinGet, unresolved version-manager shims, and custom layouts need their owning installer/environment. Don't replace them with npm or downloaded binaries. |
| ACTION NEEDED: pacman package (Omarchy/Arch) | Distro packages are root-owned and update with the whole system; the runner only checks via `checkupdates`. Give the user the printed `omarchy-update` / `sudo pacman -Syu`; don't run it. If `checkupdates` cannot sync, a repo key or mirror is broken (e.g. an unimported repo key): report it, don't edit pacman keys. |
| ACTION NEEDED: apt/dpkg or dnf/rpm package | Same: the system package manager owns it. Report it; don't run a native updater or npm over it. |
| Permission denied, offline, package pinned | Report the exact blocker. Don't use sudo, bypass restrictions, or change pins automatically. |
| Version verification failed | The update didn't make the active CLI report the expected version. Inspect its path and log; don't report success. |
| Timeout | The command tree is stopped. Inspect the log before retrying; `--timeout 900` allows a longer update. |

## Installer behavior

- npm/pnpm/Bun: match global package metadata and its declared executable/shim, query the registry's `latest`, install that exact version, and verify the active CLI. This targets latest/stable, not an existing prerelease channel. Bun supports its default global layout and `BUN_INSTALL_GLOBAL_DIR`; custom `bunfig.toml` global directories may need manual handling.
- `--npm-registry URL` affects npm only: both the `latest` lookup and pinned installation use that registry, overriding default and agent-scope registry settings. Other installers and persistent npm configuration are unchanged. Do not put credentials in the URL, since commands are logged; use normal npm auth configuration. See [npm configuration precedence](https://docs.npmjs.com/cli/using-npm/config) and [scope registries](https://docs.npmjs.com/cli/using-npm/scope).
- Homebrew: resolve into Caskroom/Cellar and use that prefix's `brew upgrade --cask/--formula`.
- Omarchy account dispatchers (`~/.local/state/omarchy/agent-accounts/bin`) are skipped, like the dispatcher does, so the real CLI behind them is targeted.
- Distro packages (pacman, dpkg, rpm) are detected before npm and native updaters, since Omarchy's wrappers disable self-update and AUR packages live under `/usr/lib/node_modules`.
- Native installs: Claude/Copilot/Cursor use `update`; OpenCode uses `upgrade`; Pi uses `update --self`. Recent Codex uses its installer-aware `update` only after confirming the subcommand exists.
- Pi's installed npm package name is preserved; extensions, desktop apps, and editor plugins are out of scope.

Commands run sequentially with closed stdin and a temporary working directory, avoiding shared-manager conflicts and project-local config. Only the first executable on absolute PATH entries is targeted. Logs are retained at the printed temporary path. An unchanged native-updater version is **checked**, not proof of the newest upstream release.
