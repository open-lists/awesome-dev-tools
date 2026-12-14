RemoteCmd runs commands, moves files and takes screenshots on computers that cannot be reached from the internet, such as a build machine in an office, a computer behind somebody else's router or a test laptop in another network.

A relay that you host yourself stands in the middle. The computers contact it over outbound connections, so no port is opened on them.

## What it does

- Runs PowerShell or bash and returns the output with the exit code.
- Uploads and downloads files, up to 200 MB through the REST API.
- Adds a computer with a one-time code and a ready-made install command.
- Connects an AI agent through a built-in MCP server. A person approves the agent on the dashboard and can revoke the access at any time.
- Switches a computer off on the dashboard, so that the relay passes it no commands.

The dashboard lists every command with its output. It is available only on the machine with the relay, and a password can be turned on.

## Security

Connections use TLS with the relay's own certificate, which the computers remember. Commands, results and files are also encrypted with the key of the computer concerned. With that key a computer can only collect work and answer it; it cannot send commands to others.

## Where it runs and how to start

The relay and the client are for Windows, Linux and macOS on x64 and arm64. There is also a client for Windows 7 and one for rooted Android. Installation needs administrator rights because it registers a system service. The licence is MIT, and the instructions and install scripts are on [GitHub](https://github.com/nks-hub/remote-cmd).
