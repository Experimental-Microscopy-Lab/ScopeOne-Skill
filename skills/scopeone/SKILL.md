---
name: scopeone
description: Configure and operate a running ScopeOne microscopy application through its bundled stdio MCP server. Use when an MCP-capable AI agent needs to connect to ScopeOne, inspect microscope state, load Micro-Manager configurations, control preview, exposure, ROI, or stages, focus, calibrate the stage, center a target or correct drift, run experiments, recordings, or mosaics, manage processing, image layers and annotations, or get recordings into Python or napari. Do not use for ordinary ScopeOne source editing, builds, packaging, or code review unless the task also requires controlling the running application.
---

# ScopeOne

Control the running desktop application through `ScopeOneMcpServer`. Treat the
Local API as the authority and use MCP tools instead of clicking GUI controls or
calling the Python client.

## Select the path

1. If the request only concerns source code, building, packaging, or review,
   follow the repository instructions and do not configure MCP.
2. If ScopeOne MCP tools are already available, skip registration.
3. If the tools are unavailable and the user wants runtime control, repair the
   active client's MCP configuration before attempting microscope operations.

## Configure the MCP client

1. Locate `ScopeOneMcpServer.exe` beside an installed `ScopeOne.exe`, in the
   portable package, or under `build/Release` in a source checkout. On Linux,
   use the corresponding executable without the `.exe` suffix.
2. Do not launch the MCP server manually. The MCP client starts it as a stdio
   child process after registration.
3. In Claude Code, use the plugin's required `ScopeOne MCP Server` setting. The
   plugin starts that executable automatically. Do not also run `claude mcp add`.
   If the configured path is missing or wrong, ask the user to update the plugin
   setting and reload plugins.
4. In Codex, first check the existing entry:

   ```text
   codex mcp get scopeone
   ```

5. If the entry is absent, resolve the executable to an absolute path and give
   the user this exact command with that path substituted:

   ```text
   codex mcp add scopeone -- "ABSOLUTE_SERVER_PATH"
   ```

6. Do not try to modify Codex MCP configuration from the running Codex session
   when its configuration is locked. Tell the user to close Codex, run the
   prepared command in a terminal, start ScopeOne, and reopen Codex. If an
   existing entry uses the wrong path, also provide `codex mcp remove scopeone`
   before the corrected add command.
7. Stop runtime-control work at this boundary. Continue only in the restarted
   session where the ScopeOne MCP tools are actually present. Never claim that
   writing the configuration dynamically adds tools to the current session.

## Establish state

1. Ensure the ScopeOne desktop application is running. Launch it only when the
   user explicitly requests that action.
2. Call `capabilities` to discover the current operation catalog.
3. Call `state_snapshot` before changing hardware or acquisition state.
4. Use the current MCP schemas as the parameter authority, not memory.

## Execute operations

- Read back state after each mutation. Use hardware reads for exposure, ROI,
  properties, and stage positions; use status calls for acquisitions.
- Prefer the functions that Core runs itself (`autofocus`, `auto_exposure`,
  `calibrate_stage`, `center`, `correct_drift`, `acquire_background`) over your
  own loop of moves and frames.
- Follow experiments and mosaics to a terminal state, unless the user requests
  cancellation.
- ScopeOne acquires and does not analyze. Data goes one way, from ScopeOne to
  Python, and no image can be sent back for display.
- Read [references/tool-routing.md](references/tool-routing.md) for canonical
  operation sequences and troubleshooting.

## Apply safety boundaries

- The server asks for no confirmation, so the check is yours: a clear user command
  approves the operations it names; ask before anything beyond it.
- Treat configuration changes, camera settings, ROI changes, stage motion,
  light on the sample, acquisition, cancellation, file writes, and destructive
  removals as real effects on laboratory state.
- The operator sets the access (`observe`, `acquire`, or `configure`), the light
  budget, the watchdog, and the limits. When one refuses or halts you, stop,
  report it, and ask the operator. Never work around it through another tool,
  another client, Python, or an edited or reloaded configuration.
- Call `halt` when something is going wrong on the microscope. Only the operator
  can reset it, so use a cancel tool to end a run normally.
- Never infer a stage destination, recording directory, output name, or
  destructive target when the user has not supplied enough context.
- Do not expose UI-only actions such as opening dialogs, changing docks, or
  simulating button clicks. Use domain operations only.
- Do not fall back to Python merely because MCP setup is incomplete. Use Python
  only when the user explicitly requests a script, notebook, or Python workflow.

## Recover cleanly

- If the client cannot start the MCP server, verify the registered absolute path
  and confirm that the executable belongs to the same ScopeOne installation.
- If the MCP server starts but reports that the Local API is unavailable, ask
  the user to start ScopeOne and ensure only the intended instance is running.
- If the Claude plugin is enabled but tools are absent, verify its configured
  executable and reload plugins. For Codex, restart it and inspect
  `codex mcp get scopeone`.
- If an operation fails, report its exact error, refresh state, and correct the
  request. Do not retry physical or destructive operations blindly.

For raw protocol or Python-client work only, consult the
[ScopeOne Python guide](https://github.com/Experimental-Microscopy-Lab/ScopeOne/blob/main/ScopeOneCore/python/scopeone/README.md).
