# Floorplan in GitHub Copilot

Floorplan's shared skill can be loaded by GitHub Copilot CLI. Copilot support is **experimental**: plugin discovery has been checked with Copilot CLI 1.0.129, but the complete workflow has not yet been verified in VS Code or WSL.

The map's **Ask**, generated flows and blueprint **Change** are not yet available through Copilot. Ask questions and request blueprint changes in your Copilot chat instead. The map can still be viewed in your browser.

## What you need

- [Node.js](https://nodejs.org) 18 or newer in the environment containing your project.
- GitHub Copilot CLI or VS Code with the Copilot harness, signed in to GitHub Copilot.
- A local project that Copilot can read.

Copilot sends information needed to answer your requests to its configured service. Follow your organization's policies and review [Floorplan's privacy guide](privacy-and-security.md) as well as GitHub's Copilot documentation.

## Install in Copilot CLI

Once this version of Floorplan is available from the marketplace, run:

```bash
copilot plugin marketplace add haydenschmitty/floorplan
copilot plugin install floorplan@floorplan
```

Start a new Copilot session in your project. Run `/skills list` to check that Floorplan is available, then ask “Make me a floorplan of this app” or invoke `/floorplan`. Approve the requested script and file access after reviewing it.

For a working copy, without installing it, start Copilot with `copilot --plugin-dir /path/to/floorplan`. Run `/skills list` to confirm discovery. The Copilot CLI recognizes the existing Claude plugin manifest; Floorplan does not require a separate Copilot plugin package.

## Install in VS Code

Enable agent plugins with the `chat.plugins.enabled` setting. Open **Chat: Open Customizations**, select the **Copilot** harness, and install Floorplan from its marketplace or from a local working copy. Start a fresh session and check that Floorplan appears under **Skills**.

VS Code documents discovery of plugins installed with Copilot CLI, but discovery and invocation in VS Code have not yet been verified for Floorplan. If it does not appear, check that you selected the Copilot harness and installed the plugin in the environment hosting the session. See [VS Code's agent plugin guide](https://code.visualstudio.com/docs/agent-customization/agent-plugins).

## Create and update a map

Open the project in Copilot and ask:

> Make me a floorplan of this app.

To refresh it later, ask “Update the floorplan.” To plan an app that does not exist yet, provide a specification and ask for a blueprint. The skill instructs Copilot to identify builds and refreshes with `--agent copilot`, so map prompts say GitHub Copilot. If running the scripts yourself, pass that option to `build.mjs` and `refresh.mjs`.

The map is stored in the project's `floorplan/` directory, which ignores itself in Git. The skill does not add Claude's personal notes file for a Copilot map. See [Getting started](getting-started.md) and [Using the map](using-the-map.md).

## VS Code with WSL

Open the project in your WSL environment, and install Node.js and the plugin where the Copilot session and project run. Install and sign in to Copilot CLI inside WSL if you use it there; do not assume a Windows installation or sign-in is available inside WSL.

The map server listens on the WSL loopback interface. If the browser cannot open its address, use VS Code's **Ports** view to forward the server's port and open the forwarded address. Do not expose the server publicly. Floorplan's WSL workflow has not yet been verified end to end.

## Troubleshooting

- **Skill missing:** Check plugin enablement and the selected Copilot harness, start a new session and list skills. For a working copy, try `copilot --plugin-dir /path/to/floorplan` and confirm the path points to the plugin root.
- **Wrong agent name:** Ask Copilot to rebuild using `build.mjs <project-root> --agent copilot`, or refresh using `refresh.mjs <project-root> --agent copilot`.
- **Ask unavailable:** This is expected for Copilot maps. Ask in Copilot chat instead; installing the Copilot CLI does not enable the map's Ask bar. To explicitly use an existing Claude Code or Codex installation for map questions, run `node floorplan/serve.mjs --engine claude` or `--engine codex` from the project directory.
- **Browser cannot reach the map:** Run `node floorplan/serve.mjs` in the project environment and use the printed address; in WSL, check port forwarding. Keep the port private.

## Update or remove

For a marketplace installation:

```bash
copilot plugin update floorplan@floorplan
copilot plugin uninstall floorplan@floorplan
```

Removing the plugin does not remove maps already stored in your projects.
