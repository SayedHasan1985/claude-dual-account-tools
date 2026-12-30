# Claude Dual Account Tools

Small Windows 11 x64 tray tools for using two Claude accounts on one PC, with Claude Desktop running in a separate Windows account for each.

Both Windows accounts stay signed in. You switch between them with one click, see in one account when Claude needs you in the other, and keep the PC awake while Claude works.

This is an independent project. It is not made, endorsed or supported by Anthropic. Claude is a trademark of Anthropic. You are responsible for using your accounts within Anthropic's terms.

## Tools

Each tool has its own repository and is included here as a Git submodule.

| Tool | What it does |
|---|---|
| [Account Switcher](https://github.com/SayedHasan1985/dual-account-switcher) | Switches between two signed-in Windows accounts with one click, and brings your clipboard along |
| [Notification Pipe](https://github.com/SayedHasan1985/dual-account-notification-pipe) | Shows one account's notifications in the other; click one to switch |
| [Windows Messages Pipe](https://github.com/SayedHasan1985/windows-messages-pipe) | Lets the Claude app in one account see and operate the other. Off until you turn it on. Early version: not yet tested between two real accounts |
| [Power Profile Tray](https://github.com/SayedHasan1985/dual-account-power-profile) | Switches between normal sleep settings and staying awake |
| [Developer Tools Updater](https://github.com/SayedHasan1985/developer-tools-updater) | Installs the tools you tick, starts them with Windows and keeps them up to date |

All are plain Win32 programs in C that use only DLLs that ship with Windows.

## Install

1. Download [`DevToolsUpdater.exe`](https://github.com/SayedHasan1985/developer-tools-updater/raw/main/release/DevToolsUpdater.exe).
2. Run it, choose the two Windows accounts, tick the tools you want and choose **Install**. Windows asks for administrator approval.
3. Sign in to both accounts and leave both signed in.

The updater offers only the tools in its current [release list](https://github.com/SayedHasan1985/developer-tools-updater/blob/main/release/manifest.txt). Each repository also has a ready-built .exe or build steps. The files aren't code-signed, so SmartScreen may warn the first time.

## Security: read this first

These tools deliberately lower the wall between two Windows accounts. Use them only when both accounts belong to you.

- **One-click switching skips the other account's password or PIN.** Anyone using either account while it's unlocked can open the other, and so can any program running in either. You can turn this off.
- **Notifications cross accounts.** Each account shows the other's message previews, including sign-in codes.
- **The clipboard crosses accounts.** What you copy in one account can be pasted in the other, including a password if the program you copied it from didn't mark it as private. You can turn this off.
- **Windows Messages Pipe gives Claude in one account control of the other.** A web page, email or document that misleads Claude in one account could cause harm in the other. While control is on, any program running in the other account can use it too, not only Claude. Leave it off unless you need it, and read its [risks and limits](https://github.com/SayedHasan1985/windows-messages-pipe#risks-and-limits) first.
- **Staying awake** leaves the PC running on battery until you switch back.
- **The updater runs as SYSTEM and installs new versions by itself.** It accepts only releases signed with the publisher's key, so you are trusting whoever holds that key.

Each tool's README covers its own limits and how to remove it.

## Get the source

```
git clone --recurse-submodules https://github.com/SayedHasan1985/claude-dual-account-tools
```

To move every tool to its latest version later: `git submodule update --remote`.

## License

[MIT](LICENSE). Each tool has the same license.
