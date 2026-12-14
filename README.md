# gh herdr: Copilot agents in Codespaces, run from Herdr

One command. Get a Codespace with Copilot running in it, shown in
[Herdr](https://herdr.dev) like a local agent.

```bash
gh herdr -n flags -b my-branch -p "look at PR #123"
```

What it does:

1. Find Codespace `herdr-<name>`. Make it if missing.
2. Wait for SSH. SSH also wakes a stopped Codespace.
3. With `--sync`, copy your Copilot instructions, skills, prompts, agents, and the
   `subagents` and `remoteExport` settings into `~/.copilot` there.
   Skips symlinks on the Codespace. Sync is off by default.
4. Trust the repo folder in Copilot on the Codespace. No trust prompt.
5. Add the Codespace to Herdr as machine `cs-<name>`. Skip if there.
6. Open a new Herdr space there running `copilot`.
7. Print the agent address, e.g. `cs-flags/t1`.

New Codespace: ~3-4 min. Reused one: ~10 sec.

## Need

- `gh`, logged in, with Codespaces access.
- Herdr app running. `hc` and `herdr-app` on `PATH`.
  Or, with `--ui tui`, the [Herdr TUI](https://herdr.dev/tui/) (`herdr` on `PATH`).
- `python3` locally and in the Codespace image.
- `copilot` in the Codespace image, e.g. the `copilot-cli` devcontainer
  feature (`ghcr.io/devcontainers/features/copilot-cli:1`).

## Install

```bash
gh extension install aashah/gh-herdr
gh extension upgrade herdr  # later, for updates
```

Repo is private. Need read access.

## Use

```bash
gh herdr                                # default Codespace
gh herdr -n flags -b my-branch          # Codespace "flags" on a branch
gh herdr -n flags -p "look at PR #123"  # reuse it, new agent with a first prompt
gh herdr -R owner/repo                  # other repo, its default branch
gh herdr -R owner/repo -n other         # other repo
gh herdr -n flags -- --allow-all-tools  # args after -- go to copilot
gh herdr -n flags --sync                # copy local Copilot config to the Codespace
gh herdr -n flags --ui tui              # use the Herdr TUI instead of the app
gh herdr ls                             # list herdr Codespaces
gh herdr stop flags                     # stop Codespace, keep it
gh herdr rm flags                       # delete Codespace, drop from Herdr
gh herdr rm flags --force               # same, even with unpushed work
```

Each run opens one more agent. Many agents can share one Codespace.

Defaults are `github/github`, `master`, `xLargePremiumLinux256gb`.
With another `-R`, the name is the repo's name, the branch is its default
branch, and the machine is the smallest one with a ready prebuild.
Pass `-n`, `-R`, `-b`, `-m`, `-d` to change. Or fork and edit top of
`cmd_up`.

## Drive an agent from elsewhere

Any terminal or agent on your machine can talk to it with `hc`:

```bash
hc send cs-flags/t1 "run the tests"  # type prompt, press enter
hc wait cs-flags/t1                  # wait till done or blocked
hc read cs-flags/t1                  # print its screen
hc keys cs-flags/t1 enter            # press keys, e.g. approve a tool
hc ls                                # find addresses
```

Address dies with the terminal. New agent, new `tN`.

## Herdr TUI

With `--ui tui`, the Codespace is a TUI machine `cs-<name>` and each run opens
a workspace there with a Copilot agent named like `flags-1`. It prints the
machine and agent, e.g. `cs-flags flags-1`.

The TUI reaches machines through OpenSSH only, so gh herdr writes an alias
`gh-herdr-<name>` to `~/.config/gh-herdr/ssh/<name>.conf`. Add this line to
the top of `~/.ssh/config` once. The first run tells you if it's missing.

```sshconfig
Include ~/.config/gh-herdr/ssh/*.conf
```

The first run asks before installing Herdr in the Codespace. Then:

```bash
herdr --machine cs-flags agent prompt flags-1 "run the tests" --wait
herdr --machine cs-flags agent read flags-1
herdr --machine cs-flags agent list   # find agents
```

## Gotchas

- First Codespace for a repo may need extra permissions. Script stops
  and prints a link. Approve in browser. Run again.
- Copilot asks before each tool by default. Want it unattended? Pass
  `-- --allow-all-tools`. Your call.
- Copilot may wait ~1 min on slow MCP servers before the first prompt
  runs.
- Codespaces from one image can share a hostname. Don't use `hostname`
  to tell them apart.
- Idle Codespaces stop. Herdr shows the machine offline and does not wake
  it. Run `gh herdr -n <name>` again to wake it.

## Sources

- Herdr machines: `hc machine add --help`
- Herdr TUI machines: `herdr machine add --help`, `herdr agent`
- Herdr spaces: `space.new` in `~/.config/herdr-app/AGENTS.md`
- Driving terminals: `hc --help`
- Codespaces: `gh cs --help`
- gh extensions: `gh extension --help`
