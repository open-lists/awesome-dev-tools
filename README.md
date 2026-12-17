# Awesome Dev Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Developer tools that work across languages: command line, Git, API clients, databases, containers, tunnels, linters and debugging aids.

![Entries](https://img.shields.io/badge/entries-30-blue) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](LICENSE)

Tools a developer runs on their own machine or in CI and that are not tied to one framework: command-line utilities, Git tools, API clients, database clients, container tools, local environments and tunnels, formatters, linters and debugging aids. Open-source and proprietary tools are both accepted when the licence is stated. Not included: libraries and SDKs, frameworks, full IDEs, hosting platforms and projects without a commit in the last 18 months.

## Contents

- [Command line](#command-line)
- [Git](#git)
- [API clients](#api-clients)
- [Databases](#databases)
- [Containers](#containers)
- [Local environments](#local-environments)
- [Tunnels and remote access](#tunnels-and-remote-access)
- [Formatting and linting](#formatting-and-linting)
- [Debugging and observability](#debugging-and-observability)

## Command line

Search, filter and view files and data in the terminal.

- [bat](https://katalog.nks-hub.cz/en/entries/bat) - Prints files in the terminal with syntax highlighting, line numbers, Git change markers and automatic paging. · [repo](https://github.com/sharkdp/bat) ![stars](https://img.shields.io/github/stars/sharkdp/bat?style=flat)
- [fd](https://katalog.nks-hub.cz/en/entries/fd) - Finds files and directories by name with regex or glob patterns, ignoring hidden and gitignored paths unless told otherwise. · [repo](https://github.com/sharkdp/fd) ![stars](https://img.shields.io/github/stars/sharkdp/fd?style=flat)
- [fzf](https://katalog.nks-hub.cz/en/entries/fzf) - Interactive fuzzy finder that filters any list from standard input, such as files, command history, processes or Git branches. · [web](https://junegunn.github.io/fzf/) · [repo](https://github.com/junegunn/fzf) ![stars](https://img.shields.io/github/stars/junegunn/fzf?style=flat)
- [gmail-cli](https://katalog.nks-hub.cz/en/entries/gmail-cli) - Command-line client for Gmail and Google Calendar that reads, searches, sends and organizes mail, with JSON output for scripts and a standalone binary. · [web](https://nks-hub.cz/reference/repo-gmail-cli) · [repo](https://github.com/nks-hub/gmail-cli) ![stars](https://img.shields.io/github/stars/nks-hub/gmail-cli?style=flat)
- [hyperfine](https://katalog.nks-hub.cz/en/entries/hyperfine) - Benchmarks shell commands by running them repeatedly, with warmup runs, outlier detection and export of the results to CSV, JSON or Markdown. · [repo](https://github.com/sharkdp/hyperfine) ![stars](https://img.shields.io/github/stars/sharkdp/hyperfine?style=flat)
- [jq](https://katalog.nks-hub.cz/en/entries/jq) - Command-line JSON processor for slicing, filtering and transforming structured data with a small expression language. · [web](https://jqlang.org) · [repo](https://github.com/jqlang/jq) ![stars](https://img.shields.io/github/stars/jqlang/jq?style=flat)
- [just](https://katalog.nks-hub.cz/en/entries/just) - Command runner that keeps project commands as recipes in a justfile and runs them by name with arguments, without the file tracking of a build system. · [web](https://just.systems/) · [repo](https://github.com/casey/just) ![stars](https://img.shields.io/github/stars/casey/just?style=flat)
- [ripgrep](https://katalog.nks-hub.cz/en/entries/ripgrep) - Recursively searches directories for a regex pattern while respecting gitignore rules and skipping hidden and binary files. · [repo](https://github.com/BurntSushi/ripgrep) ![stars](https://img.shields.io/github/stars/BurntSushi/ripgrep?style=flat)
- [Task](https://katalog.nks-hub.cz/en/entries/task) - Task runner and build tool that reads tasks from a YAML Taskfile and skips a task when the checksums of its declared source files have not changed. · [web](https://taskfile.dev/) · [repo](https://github.com/go-task/task) ![stars](https://img.shields.io/github/stars/go-task/task?style=flat)

## Git

Terminal interfaces, diff viewers and command-line clients for Git and code hosting.

- [delta](https://katalog.nks-hub.cz/en/entries/delta) - Pager for git diff, grep and blame output with syntax highlighting, word-level changes and a side-by-side view. · [web](https://dandavison.github.io/delta/) · [repo](https://github.com/dandavison/delta) ![stars](https://img.shields.io/github/stars/dandavison/delta?style=flat)
- [GitHub CLI](https://katalog.nks-hub.cz/en/entries/github-cli) - Official GitHub command-line tool for working with pull requests, issues, releases, Actions runs and the API from the terminal. · [web](https://cli.github.com) · [repo](https://github.com/cli/cli) ![stars](https://img.shields.io/github/stars/cli/cli?style=flat)
- [lazygit](https://katalog.nks-hub.cz/en/entries/lazygit) - Terminal UI for Git that handles staging individual lines, interactive rebases, stashes and worktrees with keyboard shortcuts. · [repo](https://github.com/jesseduffield/lazygit) ![stars](https://img.shields.io/github/stars/jesseduffield/lazygit?style=flat)

## API clients

Send, script and test HTTP requests.

- [Bruno](https://katalog.nks-hub.cz/en/entries/bruno) - Offline API client that stores request collections as plain text files in your repository, so they can be versioned with Git. · [web](https://www.usebruno.com/) · [repo](https://github.com/usebruno/bruno) ![stars](https://img.shields.io/github/stars/usebruno/bruno?style=flat)
- [Hurl](https://katalog.nks-hub.cz/en/entries/hurl) - Runs and tests HTTP requests written in a plain text format, with chained requests, captured values and assertions on responses. · [web](https://hurl.dev) · [repo](https://github.com/Orange-OpenSource/hurl) ![stars](https://img.shields.io/github/stars/Orange-OpenSource/hurl?style=flat)
- [xh](https://katalog.nks-hub.cz/en/entries/xh) - Sends HTTP requests from the terminal with the request syntax of HTTPie and serializes data items as JSON, form fields or multipart bodies. · [repo](https://github.com/ducaale/xh) ![stars](https://img.shields.io/github/stars/ducaale/xh?style=flat)

## Databases

Graphical and terminal clients for querying databases.

- [DBeaver](https://katalog.nks-hub.cz/en/entries/dbeaver) - Desktop database client with an SQL editor, data browser and ER diagrams for PostgreSQL, MySQL, SQLite and other JDBC databases. · [web](https://dbeaver.io) · [repo](https://github.com/dbeaver/dbeaver) ![stars](https://img.shields.io/github/stars/dbeaver/dbeaver?style=flat)
- [pgcli](https://katalog.nks-hub.cz/en/entries/pgcli) - Interactive PostgreSQL command-line client with context-aware auto-completion and syntax highlighting. · [web](https://www.pgcli.com) · [repo](https://github.com/dbcli/pgcli) ![stars](https://img.shields.io/github/stars/dbcli/pgcli?style=flat)

## Containers

Build, run and inspect containers.

- [lazydocker](https://katalog.nks-hub.cz/en/entries/lazydocker) - Terminal UI for Docker and Docker Compose that shows containers, logs and resource usage and runs common actions with single keys. · [repo](https://github.com/jesseduffield/lazydocker) ![stars](https://img.shields.io/github/stars/jesseduffield/lazydocker?style=flat)
- [Podman](https://katalog.nks-hub.cz/en/entries/podman) - Daemonless engine for building and running OCI containers and pods, with rootless mode and a Docker-compatible command line. · [web](https://podman.io) · [repo](https://github.com/podman-container-tools/podman) ![stars](https://img.shields.io/github/stars/podman-container-tools/podman?style=flat)

## Local environments

Server stacks that run on the developer machine. Awesome Local Dev covers them in depth.

- [NKS WebDev Console](https://katalog.nks-hub.cz/en/entries/nks-webdev-console) - Local web development environment that manages Apache, PHP, MySQL or MariaDB, SSL certificates, Redis and Cloudflare tunnels for local domains. · [web](https://nks-hub.cz/reference/repo-webdev-console) · [repo](https://github.com/nks-hub/webdev-console) ![stars](https://img.shields.io/github/stars/nks-hub/webdev-console?style=flat)

## Tunnels and remote access

Tunnels and relays that reach a local port or a machine behind NAT.

- [cloudflared](https://katalog.nks-hub.cz/en/entries/cloudflared) - Cloudflare Tunnel client that exposes a local service on a public hostname through an outbound connection, without opening inbound ports. · [web](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) · [repo](https://github.com/cloudflare/cloudflared) ![stars](https://img.shields.io/github/stars/cloudflare/cloudflared?style=flat)
- [ngrok](https://katalog.nks-hub.cz/en/entries/ngrok) - Hosted tunnelling service that gives a local server a public HTTPS address and lets you inspect and replay the incoming requests. · [web](https://ngrok.com)
- [RemoteCmd](https://katalog.nks-hub.cz/en/entries/remotecmd) - Relay for running commands and moving files on machines behind NAT or firewalls from scripts and AI agents, with a built-in MCP server. · [web](https://nks-hub.cz/reference/repo-remote-cmd) · [repo](https://github.com/nks-hub/remote-cmd) ![stars](https://img.shields.io/github/stars/nks-hub/remote-cmd?style=flat)

## Formatting and linting

Formatters and static analysers that keep code consistent.

- [Biome](https://katalog.nks-hub.cz/en/entries/biome) - Formatter and linter for JavaScript, TypeScript, JSX, JSON and CSS in one binary with a single configuration file. · [web](https://biomejs.dev) · [repo](https://github.com/biomejs/biome) ![stars](https://img.shields.io/github/stars/biomejs/biome?style=flat)
- [Prettier](https://katalog.nks-hub.cz/en/entries/prettier) - Opinionated code formatter for JavaScript, TypeScript, CSS, HTML, JSON, Markdown and YAML that reprints code in one consistent style. · [web](https://prettier.io) · [repo](https://github.com/prettier/prettier) ![stars](https://img.shields.io/github/stars/prettier/prettier?style=flat)
- [Ruff](https://katalog.nks-hub.cz/en/entries/ruff) - Python linter and code formatter written in Rust that covers rules from Flake8, isort and pyupgrade and formats like Black. · [web](https://docs.astral.sh/ruff/) · [repo](https://github.com/astral-sh/ruff) ![stars](https://img.shields.io/github/stars/astral-sh/ruff?style=flat)
- [ShellCheck](https://katalog.nks-hub.cz/en/entries/shellcheck) - Static analysis tool that finds bugs, quoting mistakes and portability problems in sh and bash scripts. · [web](https://www.shellcheck.net) · [repo](https://github.com/koalaman/shellcheck) ![stars](https://img.shields.io/github/stars/koalaman/shellcheck?style=flat)

## Debugging and observability

Inspect traffic, mail, logs and large data files while developing.

- [Mailpit](https://katalog.nks-hub.cz/en/entries/mailpit) - Local SMTP server that catches outgoing mail from your application and shows it in a web UI with an API for automated tests. · [web](https://mailpit.axllent.org) · [repo](https://github.com/axllent/mailpit) ![stars](https://img.shields.io/github/stars/axllent/mailpit?style=flat)
- [mitmproxy](https://katalog.nks-hub.cz/en/entries/mitmproxy) - Interactive TLS-capable proxy for intercepting, inspecting, modifying and replaying HTTP/1, HTTP/2 and WebSocket traffic. · [web](https://mitmproxy.org) · [repo](https://github.com/mitmproxy/mitmproxy) ![stars](https://img.shields.io/github/stars/mitmproxy/mitmproxy?style=flat)
- [Textida](https://katalog.nks-hub.cz/en/entries/textida) - Text and hex editor that opens files larger than RAM by reading them in pages, with tree and table views for JSON, XML and YAML. · [web](https://textida.nks-hub.cz/) · [repo](https://github.com/nks-hub/textida) ![stars](https://img.shields.io/github/stars/nks-hub/textida?style=flat)

## Contributing

One project is one JSON file in `entries/`. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to propose one, and [AGENTS.md](AGENTS.md) holds the file format and the rules for people and coding agents.
This README is generated after every merge, so changes made to it by hand are overwritten.

Every entry is also published in the [NKS Hub catalog](https://katalog.nks-hub.cz), and each project name above links to its catalog page.

The list data is dedicated to the public domain under CC0 1.0. Icons and images belong to their projects; CC0 does not cover them.
