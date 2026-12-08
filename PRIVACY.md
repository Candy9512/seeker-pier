# Privacy

Last updated: December 8, 2026

Seeker and Pier collect nothing about you. They have no accounts, analytics, ads, crash reporting or third-party code,
and nothing you do in them is sent anywhere. The one thing either app sends over the internet is the update check
described below.

## The update check

- **What is sent:** a request to GitHub for the newest release of Seeker and Pier
  (`https://api.github.com/repos/Candy9512/seeker-pier/releases/latest`). It carries nothing about you, your files or
  how you use the apps. Like any web request, it shows GitHub your IP address. It also shows the app's name, its build
  number and your macOS version, which macOS adds to every app's web requests.
- **When:** Pier checks a minute after it starts and then once a day. Seeker checks only when you choose
  Seeker › Check for Updates….
- **Turning it off:** in Pier's Settings, under Updates, turn off "Check for updates automatically".
- **What happens next:** if there's a newer version, the app tells you. Download… opens the release page in your
  browser; nothing is downloaded or installed by the app itself.

GitHub handles the request under the
[GitHub General Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

## What stays on your Mac

- **Settings.** Each app keeps its settings in macOS's usual place
  (`~/Library/Preferences/io.github.candy9512.seeker.plist` and `io.github.candy9512.pier.plist`):
  - For Pier: what's on your Dock and how it looks, what you typed into Run (its history), each app's volume and
    sound output, a copy of the macOS Dock's app menus so they open at once, and the macOS Dock settings Pier changed,
    so it can put them back.
  - For Seeker: window layout, view and sort choices, your recent folders, and the last thing you typed into Run.
- **Pier's clipboard history** (Control-V) is kept only in memory and is gone when Pier quits. Items that password
  managers mark as private are never recorded.
- **Logs.** Both apps write short notes to the macOS system log on your Mac, such as "hid the macOS Dock" or a file
  move that failed. In Seeker's notes, file names and error messages are masked. Pier's notes never hold window
  titles, clipboard contents or anything you type.
- **Copy Diagnostics** (in Pier's Settings) puts Pier's version, its permissions, its settings (not your Dock's items
  or Run history) and its log since it started on your clipboard, for you to paste into a bug report yourself. Nothing
  is sent.
- **Between the two apps.** Pier and Seeker pass messages to each other on your Mac (which folder to open, which files
  were dropped where). These never leave your Mac.

## Permissions, and what each one is for

macOS asks you before either app gets these. Each can be turned off in System Settings › Privacy & Security.

**Pier**

- **Accessibility:** to read the badges on app icons from the macOS Dock, to switch between windows (Command-Tab), to
  paste the item you pick from the clipboard history, and to show, hide and close windows when you ask.
- **Screen Recording:** for pictures of windows in Command-Tab and in the previews over the Dock, and for Pier's
  screenshots (Command-Shift-3 and 4). Window pictures are shown and not kept. Screenshots are saved where macOS saves
  them.
- **System Audio Recording Only:** to set each app's volume. Pier takes in an app's sound, changes its volume and plays
  it straight out. No sound is recorded or saved.
- **Automation (Finder):** to have Finder empty the Trash when you choose Empty Trash.
- **Desktop, Documents and Downloads folders:** to show what's in them when they're on your Dock.

**Seeker**

- **Desktop, Documents, Downloads, removable and network volumes:** to show these folders when you open them.
- **Full Disk Access** (optional): only for the Trash view, which lists what's in the Trash and can put it back.

## Questions

Open an issue at [github.com/Candy9512/seeker-pier/issues](https://github.com/Candy9512/seeker-pier/issues).
If this policy changes, the new version will be here, with a new date at the top.
