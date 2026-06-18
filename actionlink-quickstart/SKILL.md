---
name: actionlink-quickstart
description: Help users install, verify, log in to, and start using the public ActionLink CLI. Use when the user asks how to install ActionLink CLI, run npx @actionlink/cli install, fix PATH/native binary issues, initialize config, run doctor, log in, or understand first-use commands.
---

# ActionLink CLI quickstart

Use the public installer:

```bash
npx @actionlink/cli@latest install
```

The installer globally installs `@actionlink/cli`, verifies the native
`actionlink` binary for the current platform, installs public ActionLink Agent
skills, initializes local config, runs a doctor smoke test, and offers to run
`actionlink login`.

## First checks

```bash
actionlink --version
actionlink config init --new
actionlink doctor --section env
actionlink status
```

If `doctor --section env` reports warnings about missing config before login,
run:

```bash
actionlink login
```

## Useful install options

```bash
npx @actionlink/cli@latest install --yes --skip-login
npx @actionlink/cli@latest install --skip-skills
npx @actionlink/cli@latest install --no-github-fallback
```

Use `--skip-login` in non-interactive terminals. Users can always log in later
with `actionlink login`.

## Basic public commands

```bash
actionlink login
actionlink logout
actionlink status
actionlink profile username <name>
actionlink actionset list
actionlink community browse
actionlink portal list
actionlink ble scan
actionlink joycon gen2 scan
```

If a command requires authentication, run `actionlink login` and retry.
