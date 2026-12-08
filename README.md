# Seeker and Pier

Two Mac apps that work as one Windows-style setup:

- **Pier** replaces the Dock and works like the Windows taskbar. Every icon can be moved, Finder included. It shows
  window previews, and Command-Tab switches between windows. It also has Run (Control-R), clipboard history
  (Control-V) and a volume control for each app.
- **Seeker** is a file browser in the spirit of Windows Explorer. It has a folder tree, tabs, icon, list and column
  views, a details pane, a Trash view with Put Back, and Undo for file changes.

Pier opens folders in Seeker, and the two share one Run box. With both installed, Seeker takes Finder's place at the
left end of the Dock, as Explorer does on the taskbar; you can still move it or put Finder back. Each app works
without the other.

**Requires** macOS 26 or later, on Apple silicon or Intel. Available in English, Chinese (Simplified and Traditional),
French, German, Italian, Japanese, Korean, Portuguese (Brazil) and Spanish.

## Install

1. Download **Seeker-and-Pier.pkg** from the [latest release](https://github.com/Candy9512/seeker-pier/releases/latest).
2. Open it. The apps aren't notarized by Apple, so macOS first says it can't check the installer for malicious
   software. Click Done.
3. Open System Settings › Privacy & Security. Scroll down to the message saying "Seeker-and-Pier.pkg" was blocked, then
   click Open Anyway and confirm with your password or Touch ID.
4. Follow the installer. "Install for all users of this computer" puts both apps in Applications (this needs an
   administrator's password). "Install for me only" puts them in the Applications folder in your home folder.

On its first start, Pier asks for Accessibility and Screen Recording permission. It works without them, but some
features are off until you allow them. [PRIVACY.md](PRIVACY.md) explains what each permission is for.

## Updates

Pier checks for a new version once a day (you can turn this off in its Settings). In Seeker, choose
Seeker › Check for Updates…. To update, download the new installer and open it. It updates both apps and keeps your
settings.

## Uninstall

Quit Pier (in its Settings, or right-click an empty part of the Dock) and Seeker. Then drag both from Applications to
the Trash. Quitting Pier brings the macOS Dock back.

## Feedback

Bug reports, ideas and translation fixes are welcome as
[issues](https://github.com/Candy9512/seeker-pier/issues). For a bug in Pier, Copy Diagnostics in its Settings gives
details worth pasting in. Check them first: they include the names of your settings.

## Privacy

Neither app collects anything. The only thing sent over the internet is the update check. See [PRIVACY.md](PRIVACY.md).
