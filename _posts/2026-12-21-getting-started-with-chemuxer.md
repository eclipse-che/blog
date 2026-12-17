---
title: "Getting Started with Chemuxer"
layout: post
author: Oleksii Kurinnyi
description: >-
  Run Chemuxer, a browser-based terminal multiplexer, as the editor for an
  Eclipse Che workspace: split panes, persistent sessions, and an MCP server for AI agents.
categories: []
keywords: ['Chemuxer', 'Eclipse Che', 'terminal multiplexer', 'CDE', 'AI agents', 'MCP', 'Devfile']
slug: /@oleksii.kurinnyi/getting-started-with-chemuxer
---

Eclipse Che's default che-code editor (Visual Studio Code) already lets you open several terminals in one browser tab, through its built-in terminal panel. That was fine until CLI AI agents showed up: loading the full IDE just to sit in a terminal running an agent stopped making sense. As a first step, we integrated [ttyd](https://github.com/tsl0922/ttyd) as a lighter editor replacement. That looked much better, but our `ttyd` integration gave us a single browser terminal per workspace. Running a terminal multiplexer inside it was painful: copy-paste and keyboard shortcuts kept breaking. So I built Chemuxer.

[Chemuxer](https://github.com/che-incubator/chemuxer) is a browser-based terminal multiplexer. It has split panes, tabs, drag-and-drop, a command palette, and shell sessions that survive a disconnect. An optional MCP server lets AI agents manage those sessions. You can run it as the editor for any Che workspace.

![Chemuxer with a backend build, git log, and test results in three panes](/assets/img/getting-started-with-chemuxer/chemuxer-overview.png)

Let's launch a DevWorkspace with Chemuxer as the editor and try a few features.

## What is Chemuxer?

Chemuxer is an open source project in the [che-incubator](https://github.com/che-incubator) organization, built with TypeScript, React, and xterm.js. It runs as a single Node.js process, an Express server plus a WebSocket layer, that serves the terminal UI and manages your shell sessions.

### What it brings to your Che workspace

| If you… | Chemuxer gives you… |
| --- | --- |
| Live in the terminal | A lightweight browser multiplexer — no full IDE needed |
| Juggle builds, tests, and agents | Split panes and tabs with drag-and-drop |
| Get disconnected | Sessions that survive and reconnect automatically |
| Work with an AI agent | An MCP server on the same terminals you see |
| Want it in Che | A workspace editor that works with any repo |

## Getting started

### Prerequisites

- Access to an Eclipse Che instance with Chemuxer available in the editor selector

### Step 1: Launch a DevWorkspace with Chemuxer as the editor

From the Che dashboard, open **Create Workspace**. In **Editor Selector**, switch to **Choose an Editor**, then pick **Chemuxer** from the grid of available editors.

![Editor selector with the Choose an Editor option](/assets/img/getting-started-with-chemuxer/chemuxer-editor-selector.png)

![Chemuxer selected in the editor picker](/assets/img/getting-started-with-chemuxer/chemuxer-editor-choice.png)

Then, in **Git Repo URL** near the top of the page, paste `https://github.com/eclipse-che/che-dashboard` and let Che load the devfile from the repo. Click **Create & Open**. Che opens the workspace creation flow in a new tab. Any public Git repository works the same way — we're using `che-dashboard` here as an example.

![Git Repo URL with the che-dashboard repository](/assets/img/getting-started-with-chemuxer/chemuxer-git-repo-url.png)

Che creates a DevWorkspace from the che-dashboard repo, starts the containers, and opens Chemuxer instead of the usual IDE.

### Step 2: First look

Once the workspace is ready, Chemuxer opens with a single pane and a shell already running inside your project's container. It works like a desktop terminal app, just in the browser.

![Chemuxer open in a single pane with project files listed](/assets/img/getting-started-with-chemuxer/chemuxer-first-look.png)

## Things to try

### Run a build and tests side by side

When I work on che-dashboard, I prefer to keep watch builds (frontend, backend, or both) and tests running, with an agent in another pane. Let's start simpler: the backend build next to its tests.

Each new terminal starts in `/home/user`, so change to the cloned repository first. In this workspace, it's `/projects/che-dashboard`. Install the dependencies and build the shared `@eclipse-che/common` package, which the backend build and tests need:

```bash
cd /projects/che-dashboard
yarn install
yarn workspace @eclipse-che/common build
```

The che-dashboard devfile defines the install command, but it doesn't run automatically when the workspace starts. When both commands finish, open the command palette with `F1`, type `Split Right`, and press Enter. Chemuxer opens a new terminal in a pane to the right.

In the left pane, build the dashboard backend:

```bash
cd /projects/che-dashboard
yarn workspace @eclipse-che/dashboard-backend build
```

In the right pane, run its test suite:

```bash
cd /projects/che-dashboard
yarn workspace @eclipse-che/dashboard-backend test --runInBand
```

Now you can watch the build output and test results side by side. Resize the split by dragging the divider between panes.

![Dashboard backend build output and test results in side-by-side panes](/assets/img/getting-started-with-chemuxer/chemuxer-build-and-test.png)

### Close the tab, keep the process

Start a long-running command in the left pane, such as the backend build in watch mode:

```bash
cd /projects/che-dashboard
yarn workspace @eclipse-che/dashboard-backend build:watch
```

In the right pane, print the shell's process ID:

```bash
echo "shell PID: $$"
```

Close the browser tab, then reopen the workspace. Your running process (including any TUI app) and its scrollback are still there, while the workspace and the Chemuxer server keep running.

If the connection drops while the tab stays open, Chemuxer shows a reconnect countdown and reconnects to the same shell.

![Chemuxer showing the reconnect countdown while the page remains open](/assets/img/getting-started-with-chemuxer/chemuxer-disconnected.png)

![Chemuxer reconnected to the running shell session](/assets/img/getting-started-with-chemuxer/chemuxer-reconnected.png)

Run `echo "shell PID: $$"` again after it reconnects. It prints the same process ID, because it's still the same shell.

### Find commands in the palette and zoom a pane

You already used the command palette to split a pane. Open it with `F1` or `Ctrl/Cmd+Shift+P` (`Cmd` on macOS, `Ctrl` on Windows or Linux). Type `split` to filter the list, then choose **Split Right**, **Split Left**, **Split Down**, or **Split Up**. You can also choose **Rename Terminal** or **Open Settings** from the palette. To rename a tab with the mouse, right-click it and choose **Rename**.

Palette commands act on the focused pane, so click the pane first if you want to split or rename a particular terminal.

Press `Ctrl/Cmd+Shift+M` to show only the focused pane, and press it again to restore the other panes. If your browser intercepts that shortcut, press `F1` and choose **Toggle Zoom Pane** instead.

![Command palette filtered to show split commands](/assets/img/getting-started-with-chemuxer/chemuxer-command-palette.png)

### Switch themes in the settings editor

Open the command palette and select **Open Settings** to open Chemuxer's Monaco-based JSON editor, with schema validation as you type. To keep a terminal visible alongside the editor, open Settings in one pane while another pane stays on its terminal tab.

Change the existing `terminal.theme` value between `catppuccin-mocha` and `catppuccin-latte`, or adjust the font size. Press `Ctrl/Cmd+S` to save the JSON. The terminal applies the changes once the save completes, no restart needed.

![Chemuxer settings editor showing the terminal theme beside a terminal pane](/assets/img/getting-started-with-chemuxer/chemuxer-settings.png)

### Let an AI agent use your terminals

CLI agents are the reason Chemuxer exists, so it can also hand its terminals to one. `chemuxer-mcp` lets an MCP-capable AI agent use the same terminal sessions you see in the browser. It works across Chemuxer workspaces you have access to.

The MCP server needs its own setup. Choosing Chemuxer as the editor doesn't install it. Follow the [MCP setup guide](https://github.com/che-incubator/chemuxer/blob/main/packages/chemuxer-mcp/README.md) to run the server locally using your kubeconfig, or deploy it alongside Chemuxer and connect through the npm stdio bridge.

It exposes nine tools:

| Task | Tools |
| --- | --- |
| Find workspaces and sessions | `list_workspaces`, `list_terminals` |
| Read the current terminal output | `get_terminal_output` |
| Send text or control keys | `send_terminal_input` |
| Create or close a terminal | `create_terminal`, `close_terminal` |
| Read recent activity snapshots | `get_activity_feed` |
| Discover and run devfile exec commands | `list_devfile_commands`, `run_devfile_command` |

Once connected, try asking your agent:

> Find my running Chemuxer workspace. Create a terminal, run `pwd`, read its output, and close only the terminal you created.

`send_terminal_input` only confirms that the input was accepted, so the agent needs to call `get_terminal_output` afterward to read the current terminal buffer (the last 16 KiB by default). For longer-running work, `get_activity_feed` collects changed terminal snapshots across workspaces, every 60 seconds by default. Use the current-output tool when you need an immediate result.

## Wrap-up

Chemuxer started as a lightweight, terminal-first editor for Che. Since then, broader tools like [herdr](https://github.com/herdrdev/herdr) and [orca](https://github.com/stablyai/orca) have appeared, and Chemuxer stays focused as a lightweight editor you can try in one workspace.

These projects overlap, but they are not drop-in replacements:

| Project | What it is | Where it fits |
| --- | --- | --- |
| [Chemuxer](https://github.com/che-incubator/chemuxer) | Browser-based terminal multiplexer for Eclipse Che workspaces | Lightweight editor inside Che, with local or workspace-level agent integration |
| [herdr](https://github.com/herdrdev/herdr) | Terminal-native runtime for coding agents | Persistent agent sessions in your existing local or SSH terminal |
| [Orca](https://github.com/stablyai/orca) | Agent IDE with chat, terminal, orchestration, bots, and integrations | Broader agent workflows across local and remote machines |

Chemuxer is an active che-incubator project. Try it and let me know what you think. The [repo](https://github.com/che-incubator/chemuxer) has the full feature list and architecture notes, and it's the place to file issues.
