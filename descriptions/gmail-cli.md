gmail-cli works with Gmail and Google Calendar from the command line. It is one executable that a shell script, a task scheduler, a CI step or an AI assistant with terminal access can call. With `--json` it returns results in a form ready for further processing.

## What it does

- Searches with the same syntax as Gmail and reads messages and whole threads.
- Archives, labels or moves to trash up to 1,000 messages in one call.
- Replies in the thread, also from another address configured in your Gmail.
- Downloads attachments to a folder and attaches files to outgoing mail.
- Lists, creates and deletes calendar events.
- Switches between several accounts.

It cannot delete mail permanently; messages only go to the trash.

## Signing in

The tool has no shared access to Google and uses your own Google Cloud project. The command `gmail auth setup` guides you through creating one. Credentials and tokens stay on your computer.

## Where it runs and how to start

Executables are available for Windows x64, macOS on Intel and Apple silicon, and Linux x64 and ARM64, with nothing else to install. They are not signed, so Windows warns about an unknown publisher at first launch. The tool is free under the MIT licence and can be downloaded from [GitHub](https://github.com/nks-hub/gmail-cli/releases). The npm package of the same name is a different project.
