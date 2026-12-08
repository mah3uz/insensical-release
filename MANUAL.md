# insensical: the manual

insensical is a terminal multiplexer with a native window, for running many terminals
and coding agents and knowing which of them needs you.

## Contents

1. [What it is](#1-what-it-is)
2. [Getting it running](#2-getting-it-running)
3. [A first session](#3-a-first-session)
4. [Concepts](#4-concepts)
5. [The window](#5-the-window)
6. [Projects and the sidebar](#6-projects-and-the-sidebar)
7. [Tabs](#7-tabs)
8. [Panes](#8-panes)
9. [The terminal](#9-the-terminal)
10. [States and attention](#10-states-and-attention)
11. [Agents](#11-agents)
12. [Notifications](#12-notifications)
13. [Keys](#13-keys)
14. [The command palette and the overview](#14-the-command-palette-and-the-overview)
15. [Settings and themes](#15-settings-and-themes)
16. [The command line, `isc`](#16-the-command-line-isc)
17. [Stopping, restarting and new versions](#17-stopping-restarting-and-new-versions)
18. [When something goes wrong](#18-when-something-goes-wrong)
19. [Reference](#19-reference)

---

## 1. What it is

insensical runs many terminals and agents side by side and shows which one needs you. A
background server, the *daemon*, owns every program. The window (`insensical`) and the
command line (`isc`) are its clients, so closing the window stops nothing.

You get:

- Programs that keep running with no window open, and through an update.
- Your layout back after the daemon has been stopped, each pane in its directory showing
  what it showed.
- Tabs grouped into projects, in a sidebar tree.
- Panes you can float, minimize to a dock, or drag to rearrange.
- Pictures drawn with the Kitty graphics protocol.
- A state on every pane, and one key to the most urgent.
- A notice when a pane starts waiting, finishes or fails, in the window or on the desktop.
- Memory use per project, and sleep for a project you don't need: its programs end, and
  its panes are kept.
- Every setting on one sheet, and everything the window does from the command line too.
- The whole interface in a terminal, with `isc` alone: locally, with no desktop, or over
  `ssh`.

---

## 2. Getting it running

### Installing

Releases are at <https://insensical.com/download>, each file with its SHA-256 beside it.

**Arch Linux.**

```sh
yay -S insensical-bin
```

**Debian 12 and later, Ubuntu 24.04 and later**, x86-64. Download the `.deb`, then install
the new one the same way to update (there's no apt repository):

```sh
sudo apt install ./insensical_*_amd64.deb
```

**Other Linux**, x86-64 with glibc 2.36 or later. Unpack the tarball and put `insensical`
and `isc` together in a directory on your `PATH`. It also holds the desktop entry, the icon,
the user unit and completions for bash, zsh and fish; put them where your system looks.

The window is x86-64 only. On an ARM machine, install `isc` by itself.

**Without the window, on any Linux**, x86-64 or arm64, with or without a desktop. `isc`
alone is the daemon, the command line and
[the whole interface in a terminal](#the-whole-interface-in-a-terminal), in one file that
needs nothing installed. The packages above install the same `isc` beside the window.

```sh
curl -fsSL https://insensical.com/install.sh | sh
```

It downloads `isc-x86_64-linux` (`isc-aarch64-linux` on ARM) and its checksum from the
latest release, and installs the file only if they agree. If `minisign` is installed, it
also checks the signature. Run the same line to update.

| Set | Effect |
|---|---|
| `ISC_VERSION=0.3.1` | Installs that release instead of the latest. `isc --version` prints yours. |
| `ISC_DIR=~/.local/bin` | Installs there, with no password. The default is `/usr/local/bin/isc`, using `sudo` if needed. |
| `ISC_QUIET=1` | Asks nothing and restarts nothing. It stops if the directory needs a password. Also the behaviour when there's no terminal to ask on. |

Put the variable before `sh`, as in `curl -fsSL https://insensical.com/install.sh |
ISC_DIR=~/.local/bin sh`.

- An `isc` already on your `PATH` is replaced, except `/usr/bin/isc`: a package owns that.
- If a daemon is running, it asks whether to restart it (Enter says yes). Your panes keep
  running. Say no and run `isc restart-server` later.
- Completions aren't installed. `isc completions bash`, `zsh` or `fish` prints them.
- The checksum catches a damaged download, not a wrong release.

By hand (on ARM the file is `isc-aarch64-linux`; for one release, put `download/v0.3.1`
where it says `latest/download`):

```sh
cd "$(mktemp -d)"
curl -fLO https://github.com/mah3uz/insensical-release/releases/latest/download/isc-x86_64-linux -O https://github.com/mah3uz/insensical-release/releases/latest/download/isc-x86_64-linux.sha256
sha256sum -c isc-x86_64-linux.sha256 && install -m755 isc-x86_64-linux ~/.local/bin/isc
isc
```

A machine that can't reach the release needs only those two files, copied to it. Replacing
the file leaves a running daemon alone; `isc restart-server --yes` moves it to the new
version with everything still running.

**macOS 13 and later, on Apple silicon.** With Homebrew, which also puts `isc` on the
`PATH`:

```sh
brew install --cask mah3uz/tap/insensical
```

Or open the `.dmg` and drag the application to Applications. It isn't signed with a
Developer ID or notarised, so clear the quarantine flag first (Homebrew does this for you):

```sh
xattr -dr com.apple.quarantine /Applications/insensical.app
```

`isc` is at `/Applications/insensical.app/Contents/MacOS/isc`. There's no build for an
Intel Mac.

**Starting at login.** Set **At login** in Settings > General: **Open the window**,
**Start in the tray** (**Start in the menu bar** on a Mac) for no window, or **Do nothing**.

- On Linux this adds `insensical.desktop` to `~/.config/autostart`. **Start in the tray**
  opens the window if your desktop shows no tray or `tray` is off. Plain Hyprland, without
  uwsm, ignores that folder: add `exec-once = insensical` to its config.
- On a Mac, insensical adds itself to Login Items in System Settings > General. If macOS
  asks, allow it there; the row says when it's waiting or turned off. The menu bar item or
  the Dock icon opens a window.
- On a Linux machine with no desktop, run `isc daemon start`: it keeps the daemon running
  after you log out and starts it with the computer, and its shells get systemd's
  environment (see [The daemon's environment](#the-daemons-environment)). To set one up from your own
  computer, run `isc host add NAME WHERE` instead: see
  [Other machines, over ssh](#other-machines-over-ssh).

You needn't do either: the first window or command that needs the daemon starts it. After
a package upgrade the running daemon carries on until you move it (see
[A new version](#a-new-version-installed-underneath)).

**What any uninstall leaves:**

- your settings, in `~/.config/insensical`;
- the saved layout, what the panes showed, the window's size and your recent palette
  choices, in `~/.local/state/insensical` (on a Mac,
  `~/Library/Application Support/insensical`);
- what `isc hub` keeps (its keys, paired devices and joined machines), in
  `~/.local/share/insensical/hub` (on a Mac, `~/Library/Application
  Support/insensical/hub`);
- hooks added to an agent's own settings. Run `isc integrate AGENT --remove` before `isc`
  is gone;
- **a running daemon**, with every program in its panes. Run `isc kill-server` first.

Delete the two directories to be rid of everything.

### What it needs

- **Linux:** x86-64 with glibc 2.36 or later for the window (`isc` alone also runs on
  arm64), on Wayland or X11 with Vulkan.
- **macOS:** 13.0 or later.
- **Fonts:** none in particular. The default is `JetBrainsMono Nerd Font`.

### The two binaries must be together

The window finds `isc` in this order: the file `$INSENSICAL_ISC` names, the `isc` beside
the window, then `isc` on `PATH`. If none exists, it says the server can't be reached.

### The icon

A taskbar or switcher shows the icon only if the desktop can match the window to the
desktop entry. Run without installing, the window gets a generic icon. A stale
`icon-theme.cache` can hide it: rebuild it with
`gtk-update-icon-cache --force --ignore-theme-index ~/.local/share/icons/hicolor`, then
restart the launcher or panel.

### Starting it

Start `insensical` from a launcher or a terminal. If no daemon is running, the window
starts one. Where you start it matters twice: the first project is made from that directory
(see [First launch](#first-launch)), and the daemon takes the environment of whatever
started it (see [The daemon's environment](#the-daemons-environment)).

---

## 3. A first session

The keys here are the Linux defaults; section 19 lists all of them, the macOS keys and the
leader keymap too.

1. **Open it.** Start `insensical`. You get one project, one tab and one pane running
   your shell.
2. **Split.** Press `Ctrl+Shift+O` to split right, or `Ctrl+Shift+E` to split down. The
   new pane opens in the same directory. `Ctrl+Alt+arrow` moves between panes. Drag a
   divider to resize.
3. **Open a tab.** Press `Ctrl+Shift+T`. The shell opens in the project's root, or in the
   current pane's directory if the project has none. `Ctrl+Tab` and `Ctrl+Shift+Tab` go
   to the next and previous tab.
4. **Open a project.** Press `Ctrl+Shift+N`, leave the name empty, type a directory that
   exists, such as `~/Projects/quote`, and press Enter. `Ctrl+Alt+PageDown` and
   `Ctrl+Alt+PageUp` move between projects.
5. **Float a pane.** `Ctrl+Shift+D` opens a new floating pane. `Ctrl+Shift+G` floats the
   current pane, or puts a floating one back. Drag a float by its header and resize it
   from any edge or corner.
6. **Minimize a pane.** `Ctrl+Shift+M` puts the pane in the dock at the bottom, still
   running. Click its chip or press `Ctrl+Shift+R` to bring it back.
7. **Find the pane that needs you.** Run `sleep 40` in one pane, then switch to another
   tab. When it ends, the pane becomes `done`: its tab, its sidebar row and the count at
   the top of the sidebar show it, and a desktop notification arrives. Press
   `Ctrl+Shift+A` to go there. Looking at the pane clears the mark.
8. **Close the window.** Everything keeps running. Open `insensical` again and it's all
   there.

Good to know:

- **Closing a pane never asks**, whatever is running in it. Closing a tab or a project
  shows what would end and asks first.
- `Ctrl+Shift+/` shows every key on one sheet, and `Ctrl+Shift+P` opens the command
  palette, which lists every command with its key.

---

## 4. Concepts

### Words

| Word | Meaning |
|---|---|
| Project | A named group of tabs with a root directory, usually one codebase. |
| Tab | One layout of panes inside a project. |
| Pane | One terminal running one program. |
| Placement | Where a pane is: *tiled* in the layout, *floating* above it, or *minimized*. A pane moves between the three without restarting. |
| Dock | The strip at the bottom of the window that holds minimized panes. |
| State | What a pane is doing: `idle`, `running`, `waiting`, `done`, `failed`, `exited`. |
| Attention | A pane that needs you: one that's `waiting`, `done` or `failed`. |
| Daemon | The background process that owns everything. The window calls it the *server*. |
| Hub | The one machine the others connect through. It runs `isc hub`, which serves the page and lets your devices and other machines in. |
| Machine | A computer running insensical: this one, one joined to your hub, or one reached over `ssh`. |
| Device | Something you look from that has no insensical of its own, such as a browser, paired with your machines by its key. |

### The daemon

- The first window or `isc` command that needs it starts it. It runs in its own session
  and outlives whatever started it. `isc daemon` runs it in the foreground; a second daemon
  on the same socket refuses to start and says "a daemon is already running".
- It owns the projects, tabs, panes and layout. Anything a window does, a command can do,
  and each sees the other's changes at once. It does no work while idle.
- On Linux with systemd, it runs in a scope of its own (`insensical-daemon-…` in
  `systemctl --user`), so closing the terminal that started it takes neither it nor your
  programs. A logout that stops your user manager does, unless lingering is on
  (`loginctl enable-linger`). On a different socket, `INSENSICAL_SCOPE=1` gives the same
  scope and `INSENSICAL_SCOPE=0` turns it off.
- **Stopping it kills your programs.** `isc kill-server` or a termination signal ends
  every program in every pane and keeps the layout for the next start. Moving it to a new
  version stops nothing. Section 17 covers both.

**Keeping it running: `isc daemon start`.** It keeps the daemon running after you log out
(Linux with systemd) or starts it at each login (Mac, and **with nobody logged in it doesn't
run**). It starts a daemon only if none is running, and never stops or restarts one. A
daemon that crashes isn't started again until the next login or computer start, or until a
window or command needs it.

- **Linux.** It uses the `insensical.service` a package installed, or writes its own in
  `~/.config/systemd/user/`. It turns the service on, and lingering on if it's off. If you
  aren't allowed to, it gives you the one command to run and exits with 1; until you run it,
  the daemon stops when you log out. A daemon started another way is left as it is, and the
  service takes over at the next computer start, or at `isc daemon start` after
  `isc kill-server`.
- **Mac.** It writes `~/Library/LaunchAgents/com.insensical.daemon.plist`. Run it while
  you're logged in to the Mac's screen. If it says "starting the daemon didn't work", run
  it again; if it then says "no daemon answers", run `isc daemon stop`, then
  `isc daemon start`.
- Both need the default socket, and refuse if `--socket` or `INSENSICAL_SOCKET` names
  another (on a Mac, also a `TMPDIR` other than the one the Mac gives you). On Linux, `isc daemon start` also refuses if `INSENSICAL_SOCKET` or
  `XDG_RUNTIME_DIR` in systemd's user manager or the service would put the daemon
  elsewhere, and says where it's set. If the service reads its environment from a file
  (`EnvironmentFile=`), `systemctl --user cat insensical` shows where; take those lines out.
- A file where it would write that insensical didn't write stops it: it tells you what to
  do and changes nothing.

**`isc daemon stop`** undoes that. It says what would end and asks; `--yes` skips the
question. With no terminal and no `--yes`, or if you say no, it exits with 4 and changes
nothing. After a yes, **every program in every pane ends**, the layout is saved, and the
service is turned off (on a Mac its file is removed; on Linux the file and lingering stay,
and it gives you the command that turns lingering off). The next window or command that
needs the daemon still starts it. If the daemon wouldn't let you run `isc kill-server`, it
doesn't let you do this either, and the service stays on.

**Who can reach it.** Only your user can connect. It listens on its socket and on no
network, but **any program running as you can drive it through the socket**: open and close
panes, type into them and read them. For another machine, go through `ssh`: see
[Other machines, over ssh](#other-machines-over-ssh). For a browser, start `isc hub`, a
separate program that listens on this machine only: see [In a browser](#in-a-browser).
`isc` and the interface in a terminal can use another machine's daemon, and the window
shows other machines' projects beside this computer's: see
[Other machines in the window](#other-machines-in-the-window).

**The socket.** Its directory must be owned by you and closed to others (`0700`). The
daemon creates it that way, and refuses to start, saying why, if the directory is wider, is
a link, or holds something else where the socket goes. Paths are limited to about 108 bytes
on Linux and 104 on macOS ("path must be shorter than SUN_LEN"). With neither
`INSENSICAL_SOCKET` nor `XDG_RUNTIME_DIR` set (`TMPDIR` on macOS), `isc` fails with "no
per-user runtime directory".

### The daemon's environment

**The daemon has the environment of whatever started it, and every pane inherits it.**

- From a launcher, panes get the launcher's `PATH`, not a login shell's, so a command
  other terminals find might not be found.
- **On macOS, a new pane's shell starts as a login shell.** A `shell` setting runs exactly
  as written and needs its own `-l`.
- A variable you change in a shell profile reaches new panes through the shell's own
  start-up files, or after `isc kill-server` and a restart from an environment that has it
  (that kills every program). Moving the daemon to a new version keeps its environment.
- `INSENSICAL_HOST` and ignored signals aren't passed on, so `isc` in a pane means that
  pane's own daemon.
- **Started by the user unit**, the daemon has systemd's user manager environment, which
  reads no shell profile: `PATH` is usually short. `systemctl --user show-environment`
  prints what it has. To add to it, run `systemctl --user import-environment PATH` before
  the unit starts, or put `Environment=` lines in a drop-in from
  `systemctl --user edit insensical`.
- **Neither the service nor launchd gets `INSENSICAL_STATE_DIR`, `INSENSICAL_CONFIG_DIR` or
  `INSENSICAL_DATA_DIR` set in a shell.** Its daemon uses the usual folders, so your layout
  looks different; `isc daemon start` tells you when they differ. On Linux, put the same
  values in that drop-in, one `Environment=NAME=/full/path` line each. They count the next
  time the service starts the daemon: to have that now, save your work, run
  `isc kill-server` (it ends every program), then `isc daemon start`.

---

### The hub, machines and devices

- One of your machines is your **hub**: where `isc hub` runs, reachable by your devices
  on your network, your tailnet or the internet.
- Your other **machines** join it: `isc hub invite` on the hub makes a line, and
  `isc hub join` on the other machine takes it. A joined machine doesn't listen on the
  network; its `isc hub` dials the hub.
- A **device** pairs with the hub once, by a code, and is known by its key from then on.
  It reaches every joined machine with no further code, and its page lists them.
- What a device and a machine say to each other is sealed for the two of them. The hub
  passes it on and can't read it.

See [In a browser](#in-a-browser) and
[Joining another machine to your hub](#joining-another-machine-to-your-hub).

## 5. The window

### First launch

- With no daemon running, the window opens one project with one tab and one pane running
  your shell. Start it in a directory other than your home directory, and that directory
  becomes the project, named after it. Start it from a launcher and it opens in your home
  directory (on a Mac, `/`); the project has no root and gets a generated two-word name
  such as `amber-fjord`.
- With a daemon already running, the window shows what the daemon has.
- The window opens centred, at its last size, or 1200×800 the first time. It doesn't
  remember its position.
- Each `insensical` process has one window. Two processes give you two windows on the same
  daemon: see [Two windows](#two-windows).

### Parts

- **Sidebar**, on the left: a row of tools, the find field, then the project tree under
  each machine's heading.
- **Top bar**: the sidebar button, where you are (the project's tile and name, a slash, its
  tabs), then `+` for a new tab. On the right: a settings problem, the update notice, the
  notice about agents that don't report yet (section 11), the count of panes that need
  you, and a count and switch for floating panes when the tab has any.
- **The tab's area**: tiled panes with dividers, and floating panes above them.
- **Dock**, at the bottom, only while the tab has minimized panes.

Tabs run along the top or down the side, never both. The `tabs` setting chooses, and
`Ctrl+Shift+B` hides them and shows them again in the same place.

| `tabs` | What you get |
|---|---|
| `"sidebar"` (default) | The sidebar lists every tab of every project. Its head has the button that hides it, All and Activity, the bell, the palette and the settings; notices are at its bottom. No top bar. |
| `"top"` | The top bar shows the current project's tabs only, and has the top bar's other things. No sidebar. |
| Hidden | Panes get the whole window. `Ctrl+Shift+A` still goes to the pane that needs you and the palette still lists them. The window opens with tabs hidden next time. |

### With nothing open

A project with no tabs shows its name and "Nothing is running here.", over four ways on,
each with its keys: New tab, New project, Command palette and Show every key. A window
with no project, and a tab whose panes are all minimized, show the same. A setting that
couldn't be used shows in red at the foot of the sidebar, or in the top bar; click it to
see every such problem.

### What resizes terminals and what does not

Terminals resize when their room changes: showing or hiding the sidebar, dragging its
edge, the dock appearing, hiding pane headers, or changing `sidebar`, `pane-header`,
`density` or `pane-gap`. Things that float over them (the palette, the overview, search,
zoom, the leader's panel, the restart question) don't.

### What the window does not remember

It remembers its size, whether tabs were hidden, the sidebar's width, and which projects
and tabs you folded. It doesn't remember its position, and a new window always opens with
its keys unlocked.

### Two windows

A pane has one size: **it fits the window you used last.** The same goes for a window and
`isc attach`.

- Click or switch to a window and the panes it shows take its size. The other window keeps
  showing them at that size.
- A pane sized by another window has a "Sized elsewhere" mark in its header. Press it to
  size the pane for this window.
- A browser page on a wide screen takes the sizes by itself: see "On a wide screen".
- A pane larger than its space shows its foot, where the cursor is. Hold Shift and turn the
  wheel to move across it, or Alt and the wheel to move up and down.

### Other machines in the window

One window shows this computer's projects and those of every machine you've added. A pane
on another machine works like any other and keeps running if you close the window or the
link drops. It all goes through your own `ssh`: see
[Other machines, over ssh](#other-machines-over-ssh).

**Adding a machine.** Press "Add a machine" under the projects in the sidebar (or use the
palette, or "Add Remote Host" in the settings sheet).

1. Pick `Your tailnet` (its machines, those that are on first; the default when your
   tailnet has other machines) or `ssh configuration` (the names in `~/.ssh/config`).
2. Choose a machine, or type to narrow the list. Anything else you type goes to `ssh` as
   it is: a host, or `user@host`. `Tab` moves between the field and the two tabs, Left and
   Right switch tabs, Up and Down move through the list.
3. Press Enter, or `Add`. The dialog checks the machine, as `isc host check` does; a
   failing line says what to do.
4. A machine that's ready is added at once, and its projects appear in the sidebar.

- **If `ssh` has a question, press `Answer`.** That covers a new host, a key or password,
  and a Tailscale sign-in. It opens a tab on this computer running `isc host answer` for
  that machine, where you answer `ssh` itself; insensical never sees what you type. The
  button is also under the machine's name in the sidebar and in Remote Hosts. A
  changed host key has no `Answer`: its words say what to find out first.
- **If insensical is missing or older there, one button brings it**, like "Put insensical
  0.3.0 on atlas" (what `isc host put` does). Where a package or Homebrew owns insensical
  there, the dialog gives you the command to run on that machine instead. A copy built from
  source sends itself to a Linux machine, even one with the same version.

**In the sidebar,** each machine is a heading over its projects: "This computer" first,
then the others in your settings' order.

- A heading has the machine's picture, its name and the link's mark. Folded, it counts the
  panes that need you. Press it to fold the machine. Under the pointer, its `+` starts a new
  project there. A machine with nothing open says "Nothing open there", with "New Project".
- **The link's mark is three bars:** three under 60 ms round trip, two under 200 ms, one
  beyond. Point at it for the figure. While the machine is out of reach it's a cut plug,
  and pointing says why.
- **A machine with another version says so under its heading.** "Update it" puts this
  version there. If the machine has the newer one, update this computer, then press "Try
  again".
- The filter, going to the pane that needs you, and "Next project" and "Previous project"
  cover every machine. The overview groups projects under each machine, and the palette
  says which machine a pane is on.

A pane on another machine shows the machine's chip in its header. **A machine marked
careful** has a chip filled in the waiting colour, and a paste of more than one line there
asks first. See [Pasting](#pasting).

**One machine is in front at a time.** Keys and commands go to the machine whose pane, tab
or project you last went to. A pane, tab or project stays on its machine. "New project"
asks which machine once there's more than one; `Alt+M` goes to the next, and the
directories offered are that machine's. A request meant for one machine is never done on
another: if a machine can't be asked, nothing happens and a line says so. Another machine
can tell you a pane needs you, but can't take the keyboard.

**When the link is lost,** the machine's panes keep what they last showed, dimmed, with
"Link to atlas lost · trying again" at their foot. **Nothing you type there is sent, or
kept for later**; the line beats once so you know, and commands that act on that machine do
the same. It retries by itself, and coming back to the window retries at once. When it's
back the panes say "Connected" for a second. What ran there never noticed.

**Settings.** The Remote Hosts page of the settings sheet has one card per machine. Press a
folded card's row to open it. Open, a card has:

| Control | What it does |
|---|---|
| Icon | A picture of its kind: server, laptop, desktop, mini PC, NAS, board (a small computer such as a Raspberry Pi), container or cloud |
| careful | On or off |
| `Check` | Meets the machine again, as adding it did |
| Pencil | Renames it in its row: Enter keeps, Escape leaves |
| `Forget` | Forgets it. What runs there runs on, and adding it again finds it. |

The settings a server reads (the shell, scrollback, notifications and so on) and the
agents' hooks belong to each machine. In Hub, Terminal, Notifications and Agents, a
chooser at the top right says whose you're looking at, and `Alt+M` goes to the next.
Everything else on the sheet is this window's. From the keyboard on Remote Hosts, Up and
Down go between machines and "Add Remote Host", Left and Right go along a machine's
controls, and Enter presses the marked one.

Good to know:

- If you change where `ssh` reaches a machine, the window treats it as another one: the
  old one's panes leave the window and keep running. A paste still asking you there is
  dropped, a name you're typing or a question about it is closed, and nothing you were
  typing, or press before the new one's panes appear, goes to the new one.
- A pane or project can't be moved between machines, and two machines' panes can't be
  shown side by side.
- The interface in a terminal shows one machine at a time. A careful machine is marked in
  the top row, and a multi-line paste asks first.
- In "Go to a machine", a machine `ssh` has a question for says `ssh asks`. Press `a` to
  open a tab running `isc host answer` for it. A machine not reached for another reason says
  why, and `a` does nothing there.
- When this computer's server stops, only its part of the window says so ("its server has
  stopped"); other machines carry on. Press the heading for the way to start it again.

### Appearance

- **Fonts.** The UI uses Inter at 13 pixels, whatever `font-size` is. `interface-font`
  names another.
- **A program is a tile**: its own mark (Claude's, Neovim's, Docker's) on a small card in
  the program's colours, so you can find a pane by colour. Tiles appear in the sidebar,
  pane header, tab strip, dock, overview and palette. A tab shows its panes' tiles as a
  deck, the one that has or last had the keyboard in front.
- **The sidebar's head** has the bell (it counts what finished and lists it), the command
  palette and Settings. The `+` on "This computer" starts a new project. With the sidebar
  hidden, Settings, Show every key and the overview are at the right end of the top bar.
- **A pane, tab or project has a menu**: right-click it, or press its `⋯`. Renaming,
  clearing, sharing and sleeping a row are there; a pane's menu also has its arrangements
  (split right or down, float, minimize, fill the tab). A key shows
  beside a row only for the pane, tab or project in front. Menus take Up and Down, Home and
  End, Enter, Escape, and a letter to jump to a row.
- `density = "comfortable"` (default) draws each pane as a rounded card with space around
  it. `"compact"` puts panes edge to edge with a hairline between them. `pane-gap` sets the
  space between panes, 0 to 40 pixels (default 12 comfortable, 0 compact). Panes stay 6
  pixels from the window's edges whatever the gap, or touch them when compact.
- The focused pane has an accent border. A state is never shown by colour alone: each has
  a mark and a word.
- **Motion is small.** `motion = "off"` stops it. `"system"` (default) follows the
  desktop's reduced-motion setting.
- **Screen readers** hear the window's chrome. Terminal content isn't exposed.
- **In a sheet or a question,** `Tab` and `Shift+Tab` go round its controls, `Space` or
  `Enter` presses the one with the ring, and `Escape` closes.

---

## 6. Projects and the sidebar

Projects group your work, and the sidebar lets you see all of it and jump to any part.

### Projects

A project is a name, an optional root directory, and tabs. It stays until you close it,
even with nothing running, and comes back after the daemon restarts.

**Closing a tab or a project asks first**, because it kills every program in it. The
window lists the panes that would close (a count above six). Enter closes; Escape, "Keep
it" or a click outside doesn't. A project with nothing running closes without asking.
Closing a pane doesn't ask, and neither do `isc tab close` or `isc project close`.

**Opening one.** Press `Ctrl+Shift+N`, or click the project's name in the top bar.

- **Name**, optional. With a directory and no name, the project is named after the
  directory. With neither, it's given a name.
- **Directory**, where its tabs open. It starts as the directory of the pane you're in.
  Type a path beginning with `/` or `~`, or leave it empty for none. For a project on this
  computer, **Choose** opens your system's folder picker.

Folders of the path typed so far are listed under it, six at a time (hidden ones once you
type a dot). Down and Up mark one; Right, or a
click, goes into it; Left, at the end of a path ending in `/`, goes up one. Enter on a
marked folder takes it; Escape takes the mark away. A line under the list says which keys
work.

If the path doesn't exist but could, the button reads "Make the directory". Enter asks
once more ("Make it and create"), and Enter again makes it, and any missing ones above it,
on the machine the project is for (permissions 755 less your `umask`), then opens the
project. If it can't be made, the card says why and nothing is made.

`Tab` and `Shift+Tab` go round the card's controls. Enter with no folder marked, or
"Create", makes the project and opens a shell in it. Escape, "Cancel" or a click outside
makes nothing.

`Ctrl+Shift+S` (`⇧⌘S` on a Mac) puts the keyboard in the sidebar's field, showing the
sidebar if hidden (with `tabs = "top"` it opens the palette instead). That field only
narrows the tree: Enter on an existing project's name goes there, and nothing typed makes
a project.

From the command line:

```sh
isc project new [DIR] [--name NAME] [--make]
isc run --new-project
```

A `DIR` that isn't there is refused. `--make` creates it first, with the ones above it, on
the machine the command is for. On this machine, `.` or a name like `app` means from the
directory you're in; on another machine, give it from `/` or `~`. To open a project with
all its tabs and panes at once, see [A project in a file](#a-project-in-a-file).

| New | Opens in |
|---|---|
| Tab | The project's root. With no root, the directory of the project's front pane, and your home directory only if there's none. |
| Split | The directory of the pane it splits |
| Floating pane | The focused pane's directory |

A project's name doesn't follow its panes. Tab and pane rows show where they really are.

**Renaming.** Choose "Name and icon" in the project's menu or "Rename this project" in the
palette, or run `isc project rename OLD NEW`. Enter keeps the name, Escape leaves the old
one, and an empty name isn't allowed.

**A project's icon.** Every project has a tile beside its name: by default its first letter
on a colour that comes from the name. To change it, press the tile on the project's sidebar
row, or choose "Name and icon" in its menu. Each icon you pick shows at once. "Save"
(Enter) keeps the name and icon; "Cancel" (Escape), or a click outside the card, puts both
back. "Save" can't be pressed while the name is empty.

- **Icon**: type to find a mark, such as `git`, `rust` or `docker`. The first is the
  letter. Next are insensical's own tiles: `folder`, `code`, `web`, `database`, `docs`,
  `mobile`, `package`, `rocket`, `lab`, `server`, `design`, `chart` and `shield`. After
  them are the marks programs are shown by.
- **Colour of the letter**: one of ten colours, or "From the name". Only the letter takes
  a colour; the row is faded while a program's mark, an own tile or your SVG is picked.
- **"Use an SVG"** takes a `.svg` file of yours, 256 KB at most, drawn whole in a square.
  A copy is kept in `~/.config/insensical/icons/`. A drawing with an `<image>` in it, or
  a gzip-packed one, isn't taken.
- "Reset" goes back to the letter and the name's colour.

From the command line, `isc project icon NAME --mark rust`, `--colour '#ff8800'` for the
letter, or `--svg logo.svg`. What you leave out is cleared, so `isc project icon NAME`
alone resets it. The file is read where you run the command, so
`isc --host build project icon api --svg logo.svg` takes a `logo.svg` from this machine.

| To | Do |
|---|---|
| Put projects in order | Drag a project's row onto another's, or `isc project move NAME INDEX` (counted from 0) |
| Close | Press the cross on its row (asks first), or `isc project close NAME` |
| Move between projects | `Ctrl+Alt+PageDown` or `Ctrl+Alt+PageUp`, click a row, or `isc project select NAME` |

On the command line, a project is its name, or its number as `isc ls` prints it (`4` or
`project:4`). Two projects can share a name; the name then means the first listed, and the
number tells them apart. A number always means that project.
### A project in a file

Write a project down, with its tabs, panes and what each runs, and **`isc project open`
makes it in one go.** Commit the file as `.insensical.toml` in the project's directory and
everyone who clones the repository gets the same project.

```sh
isc project open                      # the .insensical.toml in this directory
isc project open ~/code/shop          # the one in that directory
isc project open ~/layouts/shop.toml  # a file by name, kept anywhere
```

It prints the project as `project:N` and goes to it.

- `--here` adds the file's tabs to the project of the pane you run `isc` in, and leaves
  what's open alone; the project keeps its name, directory and icon. Outside a pane, or with `--host`, it's an error. If opening stops
  part way, it says which panes were left open.
- `-` reads the file from standard input. Directories in it are taken from where you run
  `isc`. Empty input, or a terminal, is a usage error (exit 2). Nothing is remembered about
  it, and it can't ask you, so a file
  that starts programs is listed and refused (exit 4) unless you say `--yes`.

**Two panes side by side.** This is a whole file:

```toml
name = "shop"

[[tab]]
columns = ["nvim", "cargo watch -x test"]
```

**One big pane and two stacked beside it.** A list inside a list goes the other way, so
inside `columns` it's a stack. `size = 2` gives the editor twice the room. `""` is a shell.

```toml
name = "shop"

[[tab]]
name = "work"
columns = [{ run = "nvim", size = 2 }, ["cargo watch -x test", ""]]
```

**A morning's work.** Two tabs, two agents each in its own directory, a floating pane, and
a pane that starts minimized:

```toml
name = "shop"

[[tab]]
name = "work"
columns = [
  { run = "nvim", size = 2 },
  [
    "cargo watch -x test",
    { run = "claude", dir = "api", name = "api agent", front = true },
    { run = "claude", dir = "web", name = "web agent" },
  ],
]

[[tab.float]]
run = "lazygit"
at = [0.1, 0.1, 0.8, 0.8]

[[tab]]
name = "servers"
rows = [
  { run = ["sh", "-c", "npm run dev | tee dev.log"], dir = "web" },
  { run = "docker compose up", minimized = true },
]
```

**What a file can say.** Every key is optional. A key it doesn't know is an error.

| Where | Key | What it means |
|---|---|---|
| The project, at the top | `name` | The project's name. Default: its directory's name. |
| | `root` | The directory its panes start in. Default: the file's directory. A path not beginning with `/` is taken from the file, and `~` is your home. |
| A tab, under `[[tab]]` | `name` | The tab's name |
| | `front = true` | This tab is in front. Default: the first. |
| | `columns = [ ]` | Its panes side by side, left to right |
| | `rows = [ ]` | Its panes stacked, top to bottom. A tab has `columns` or `rows`, not both. |
| | `run`, `dir` | For a one-pane tab without a list. A tab with none of these is one shell. |
| A pane, in a list | `"command"` | The command, in quotes. `""` is a shell. |
| | `{ run = "command" }` | The same, with room for the keys below |
| | `dir` | Where it starts: a directory from the root, or a whole path |
| | `name` | The pane's name |
| | `size` | Its share of the list's room. Size 2 has twice the room of size 1, the default. |
| | `front = true` | This pane has the keyboard. Default: the tab's first. |
| | `minimized = true` | It starts in the dock, with its program running |
| A list in a list | `[ ]` | Panes going the other way: rows inside columns, columns inside rows. Nest as deep as you need. |
| | `{ rows = [ ], size = 2 }` | The same when the group needs a size, or `{ columns = [ ] }` |
| A floating pane, under `[[tab.float]]` | `run`, `dir`, `name`, `front`, `minimized` | As for any pane |
| | `at = [x, y, width, height]` | Where it floats, in parts of the tab from 0 to 1. Default: `[0.2, 0.15, 0.6, 0.7]`. |
| | `pinned = true` | It stays above floating panes that aren't pinned |
| | `everywhere = true` | It shows over whichever tab of the project is in front |

**A command is words, not a shell line.** `run = "cargo watch -x test"` starts `cargo`
with three arguments, and quotes keep a word whole. There's no `&&`, `$HOME` or `~`; for those, write
`run = ["sh", "-c", "make && ./serve"]`. A pane closes when its program ends, as with
`isc run`.

**It asks before it starts someone else's programs.** The first time you open a file,
`isc` lists every program it would start, with each directory. Only `y` starts them.

- Your yes is remembered for that file at that path. If it changes, or you copy it
  elsewhere, you're asked again.
- `--yes` skips the question and counts as your yes for next time.
- With nobody to ask (a script, a pipe), an unapproved file isn't opened. A file that only
  opens shells isn't asked about.

**Opening it twice doesn't make two.** If a project with the file's name and root is open,
`isc project open` goes to it. `--again` opens a second one.

**A mistake makes nothing.** The whole file is checked first. A misspelt key, a wrong kind
of value, broken TOML or a missing `dir` is reported with its line, and no tab is made:

```text
isc: /home/me/shop/.insensical.toml, line 5: a pane has no `sise`. It has `run`, `dir`,
`name`, `front`, `minimized`, `size`. Nothing was opened
```

**Saving one.** Arrange a project the way you like it, then:

```sh
isc project save              # writes .insensical.toml in the project's directory
isc project save shop.toml    # or a file you name
isc project save -            # or prints it
```

It writes the project in front: tabs, panes, split sizes, floating and minimized panes,
names, and which tab and pane are in front. A file saved in the project's own directory
names no `root`. It won't overwrite a file without `--force`.

- Each pane is saved with the command it was started with. A pane started as a shell is
  saved as a shell; if it's running something, `isc project save` tells you which pane so
  you can add a `run`.
- Not saved: the scratch pane, a zoomed pane, floating panes you hid, the project's icon,
  and what is muted.

**In the window.**

- **Make a new project (`Ctrl+Shift+N`) in a directory that holds `.insensical.toml`, and
  the window opens it as the file arranges it.** If the file starts programs, it lists
  each and asks. "Open as written" (Enter) opens the file. "Just the directory" (`D`) makes
  an ordinary one-shell project. Escape makes nothing.
- Your yes is shared with the command line, and a changed file asks again.
- "Open a project file" in the palette asks for a directory and opens the file in it.
  "Save this project as a file" writes `.insensical.toml` in the project's directory,
  asking first if one is there.
- A mistake in the file shows in a notice with its line.
- The window always makes a new project. A name you type is used if the file gives none.

**Good to know.**

- The window opens and saves only `.insensical.toml` in a directory on this computer. For
  another machine or file name, use `isc project open FILE` and `isc project save`.
- Only `isc project save` tells you which saved shells are running something.
- A file starts 100 panes at most.
- With `--host`, the file is read here and the project made there. `root` must be a whole
  path on that machine, and directories aren't checked first. `isc project save` needs the
  file's name there, and always writes `root`.
- A file can't keep a pane open after its program ends.

### Putting a project to sleep

A project you aren't working on still holds what its programs hold: a few megabytes for a
shell, several hundred for an agent. **Putting it to sleep ends its programs and keeps
everything else.**

- Tabs, splits, floating and minimized panes stay, and so does what each pane showed. The
  sidebar heading says `asleep` and its rows are dimmed.
- **Waking it** puts a shell in each pane, in its directory, under what it showed. What
  ran there is typed at the prompt for you to run again with Enter: an agent's own resume
  command, once, if it was still working when the project went to sleep, otherwise the
  command the pane was started with. The same happens to every pane when the daemon
  restarts, except that some agents start again by themselves ([section
  17](#17-stopping-restarting-and-new-versions)).
- A project that's asleep when the daemon stops or moves to a new version is still asleep
  afterwards.

To sleep one, hover its heading and press the sleep mark; or choose "Put this project to
sleep, or wake it" in the palette (command `sleep-project`, no default key); or run `isc
project sleep NAME`. The window shows what would end and asks first. To wake it, select it
and press Enter or `Wake it`, or use the same mark, command or `isc project wake NAME`.

- insensical never puts a project to sleep by itself.
- You can't start a pane in a sleeping project. Wake it first.
- If you wake or close a project during an update, you're told "the server is moving to a
  new version; try again in a moment".
- Closing a sleeping project removes it and what was kept of its panes.
- With `keep-scrollback = false`, a waking project has its panes and directories but not
  what they showed.

### The sidebar

The sidebar is a tree of project, tab and pane. It shows while `tabs = "sidebar"`, and
`Ctrl+Shift+B` hides and shows it. Drag its right edge to change its width, from 190 to
520 pixels (at least 240 are left for the panes).

| Row | Shows |
|---|---|
| Project | Its icon and name. On the right: memory its programs hold, and its pane count. Folded, instead: how many of its panes need you, with the most urgent mark. |
| Tab | The tab's deck of tiles, then its name, or what its focused pane is called. Folded, on the right: its most urgent pane's mark. |
| Pane | The program's icon, then what the pane is called. On the right: a mark if floating or minimized, and its state. |

**What a pane is called** is the same in the sidebar, on a dock chip, in the palette and
in a close question:

1. the name you gave it, if any;
2. otherwise the title its program set, unless it's a shell;
3. otherwise the program and the last part of its directory, such as `nvim · api`. A shell
   is called by its directory alone, such as `api`. The home directory is `~`.

- A tab with one pane and no name has no row: its pane's row stands in for it.
- **A pane with something to say shows it on a second line**, starting with the state in
  the state's colour: "wants permission", "asks a question", "needs you to sign in",
  "waiting", "failed" or "done". The program's own words follow. Hover for the whole text.
- A working pane shows progress after its name when it fits, as in "40% · Pushing image",
  and on its own line when it doesn't.
- **A row says how long its pane has needed you**: `now` for the first minute, then `2m`,
  `1h`, `3d`. After ten minutes the figure turns bold in the waiting colour.
- Click a row to go to it. Click a minimized pane's row to bring the pane back.
- **What an agent started in another tab is listed under it.** What it started in its own
  tab stays beside it. A tab whose panes all sit under their agents has no row of its own.
  Folding the agent's tab or project folds its team.

**Sharing.** "Share this project" in a project's menu shares it with a guest, or lists who
has it: see [Sharing one project or one
terminal](#sharing-one-project-or-one-terminal). A shared project shows an eye, or a
keyboard if a guest can type in it.

**Naming.** Choose "Rename" in the row's menu. Enter keeps the name, Escape leaves the old
one. For a tab or pane, an empty name removes it. Names survive a restart and appear in
the tab strip, the pane's header, notifications and `isc ls`.

- From the command line: `isc tab rename TAB NAME` or `isc rename PANE NAME`.
- From the palette: "Name this pane" or "Name this tab" (`name-pane`, `name-tab`, no
  default keys). Where the name isn't written on screen, a "Rename pane" or "Rename tab"
  card asks. Its empty field shows what the pane or tab goes by without a name.

**Folding.** Point at a project or tab row and its icon turns into a fold arrow: click it
to hide or show what's under the row. `Left` and `Right` fold and unfold the row you're
on. Every project starts folded. When a pane comes to the front, its project unfolds,
unless you folded it yourself. The next window opens with projects and tabs folded as you
left them. While the filter has text, matches show even inside something folded.

**The pane in front** sits on a raised, outlined row. If its tab is folded, the tab row
carries it, and if its project is folded, the project row does. The project and tab above
it have bold names, and the tree lines that lead to it are drawn stronger.

**Filtering.** Type in "Find a project or pane" (`Ctrl+Shift+S`) to narrow the tree to
projects, tabs and panes whose name, title, program or directory contains what you typed.
Case doesn't matter. When nothing matches, "Clear the search" empties the field.

**From the keyboard.** `Ctrl+Shift+S` (`⇧⌘S` on a Mac, leader `e`) puts the keyboard in
the field. Down and Up move a highlight through the rows, or the matches after you've
typed. Left folds the highlighted project or tab, Right unfolds it. Enter goes to the row
and gives the keyboard back to the pane; with none highlighted, it goes to the project
whose name you typed. Escape leaves the field.

**What is listed.** In Settings > Interface > Layout, "Tree view" lists what each project
holds, joined by tree lines. Under it, Tabs and Panes choose the levels: both (the
default), tabs only, or panes only. One of them always stays on. In a file that is
`sidebar = ["tabs", "panes"]`; an empty `sidebar = []` is reported as a problem and both
are used. With Tree view off (`sidebar-tree = false`), each project lists its tabs flat
beneath it, with no tree lines and no pane rows. Folding a project still works.

**Showing only activity.** Press Activity at the head of the sidebar (All goes back), or
choose "Show only activity in the sidebar, or everything" in the palette (`activity`,
`Ctrl+Shift+Y`), to list only panes that are agents or have something to say. Shells,
editors and monitors go. The window remembers your choice. With nothing to list it says
"Nothing is working or waiting.", with "Show everything".

Each row shows the pane's name, how long it has been as it is, and under the name its
state and what its program says, as `wants permission · Allow the edit?`. An agent another
agent started says whose it is, as `waiting · from Claude`, and one that started others
counts them, as `working · 3 started`. In each project, panes that need you come first,
then those at work, then finished, then agents at rest.

- A long command at a shell that marks its commands (`isc shell-integration` sets bash and
  zsh up) gets a row with what you typed and how long it has run.
- A finished or failed pane stays until you look at it. A waiting pane stays until its
  program says otherwise. If the program is gone and the row is stale, point at it and
  press the arrow "Forget what this pane's program said it was doing".
- The filter and arrows work as in the full list. Folds and the `sidebar` setting don't
  apply. Set `activity-idle = false` to leave out agents at rest.
- `next-activity` (`Ctrl+Shift+J`) and `previous-activity` (`Ctrl+Alt+/`) walk the list
  from anywhere, round at the ends and across machines. While the sidebar shows activity,
  `Ctrl+Shift+A` goes to the next pane that needs you or has finished.
- With `tabs = "top"` the button is in the bar and the list shows beside the panes while
  it's on. The interface in a terminal has the same list: see [The whole interface in a
  terminal](#the-whole-interface-in-a-terminal). So does the page `isc hub` serves (see "In
  a browser"), though there agents at rest are always listed, and there's no filter or
  forget arrow.

**Drag a row to put it in order.** A project dragged onto another takes its place, and a
tab dragged onto another tab of the same project takes that tab's place. A one-pane tab
with no name is dragged by its pane's row. Panes aren't ordered here.

---

## 7. Tabs

Tabs keep a separate layout of panes for each thing you're working on. A tab lasts as long
as it holds a pane: close its last pane and the tab closes. A project with no tabs left
stays, and the window says nothing is running there, with New tab first among the ways on.

| To | Do |
|---|---|
| Open a tab | `Ctrl+Shift+T` or the `+` in the top bar. It opens a shell in the project's root, or where the pane in front is if the project has no root. `isc run` opens one with a shell where you run it. |
| Switch | Click the tab; `Ctrl+Tab` / `Ctrl+Shift+Tab`; `Ctrl+PageDown` / `Ctrl+PageUp`; `Alt+1` to `Alt+9` for the project's first to ninth tab (`⌘1` to `⌘9` on macOS, leader `1` to `9`); `isc tab next`, `isc tab prev`, `isc tab select TAB`. |
| Close | The cross on the tab, a middle click, `Ctrl+Shift+Q`, or `isc tab close [TAB]`. The window asks first. |
| Move | `Ctrl+Shift+PageUp` / `Ctrl+Shift+PageDown`; `isc tab move TAB INDEX`, counted from 0; or drag the tab onto another, along the top or in the sidebar. It takes that tab's place. |
| Name | "Rename" in its menu, "Name this tab" in the palette, or `isc tab rename TAB NAME`. |

- **Closing a tab closes every pane in it.** `isc tab close` doesn't ask.
- A tab shows its panes as tiles, with the focused pane's program in front, and its name or
  what that pane is called ([section 6](#6-projects-and-the-sidebar)). It shows a state
  mark only when one of its panes needs you.

---

## 8. Panes

A pane is one running program in a terminal. Split, float, minimize and move panes to
arrange your work.

### The life of a pane

A pane runs the shell, or the command you give to `isc run` or `isc split`.

- **When its program ends, the pane closes.** A pane started with `isc run --keep` stays
  open and shows how it ended (`done`, `failed` with the exit code, or `ended by a
  signal`). Press Enter to close it. Its output goes with it, so read it first with
  `isc capture`.
- **Closing a pane ends its program, without asking.** The program gets a hang-up, its
  terminal closes after 300 ms, and its process group is killed after three seconds.
- Close a pane with `Ctrl+Shift+W`, the close button in its header, or `isc close [PANE]`.
- `isc restart PANE` ends what runs in a pane and runs its command again, in the pane's
  present directory.
  - After that program ends, the pane stays open or closes as it did before.
  - If the command can't start, a shell opens there and says why. `--wait` then waits for
    that shell, so give it a `--timeout`.
  - A pane started with no command, or whose directory is gone, isn't restarted.
  - Closing the pane or putting its project to sleep takes the restart back. If a live
    update comes in the middle, a shell opens with the command ready to run.
  - With `keep-scrollback` off, a restart can lose history if the start fails or an update
    or stop comes in between.
- When the focused pane closes, the keyboard goes to the pane that takes its space.
- A fault inside one pane closes only that pane.

A window or terminal shows at most 512 panes at once (the rest say "Not shown yet" and
retry on their own), and a pane isn't shown if its terminal would have more than
1,024,000 cells.

### Which shell runs

A pane with no command runs the first of these that applies:

1. The `shell` setting: a program and its arguments split at spaces, such as `"fish"` or
   `"/bin/zsh -l"`. A path can't contain a space.
2. `$SHELL` as the daemon sees it.
3. `/bin/sh`.

- A change to `shell` applies to the next pane; open panes keep theirs.
- If the `shell` setting's shell can't start, `$SHELL` starts instead, or `/bin/sh` if
  that's unset. A pane that's restored or woken says so in a dim line with the reason; a
  new pane doesn't.
- `shell` changes what new panes run, not `$SHELL` inside them.

### What is known about a pane

- **Program**: the foreground process's name. A pane that has printed and been sent
  nothing has no known program yet and shows the generic terminal icon.
- **Directory**: read from the pane's own process, so it's right with any shell.
- **Title**: what the program set, without a busy mark such as an agent's spinner. `isc ls`
  shows the title exactly as set.
- **Tile**: chosen from the program's name. About six hundred programs have their own
  mark, in white on their maker's colour. A maker whose colour is black, as OpenAI or
  GitHub, gets a black mark on a white card, and a mark in several colours, as Gemini's,
  keeps them on a white card. Anything else gets the terminal's. To give your own program
  one, see [Icons for your own programs](#icons-for-your-own-programs). The list is fixed.

  | Kind | Programs |
  |---|---|
  | Agents | claude, codex, gemini, copilot, cursor-agent, opencode, pi, amp, goose, hermes, openclaw, nemoclaw, cline, qwen, kiro, kilo, roo, kimi, trae, codebuddy, qoder, jules, junie, devin, openhands, grok, antigravity, zencoder, vibe, aider, crush, droid, auggie and paperclipai |
  | Models | ollama, lms, vllm, deepseek, hf, nvidia-smi |
  | Editors | nvim, vim, emacs, hx, zed, codium, subl, the JetBrains editors, xcodebuild |
  | Version control | git, lazygit, tig, gitui, jj, gh, glab, hg, svn, git-lfs, tea, gt |
  | Rust, Go, Zig | cargo, rustc, rustup, go, zig |
  | JavaScript | node, npm, pnpm, yarn, bun, deno, tsc, vite, webpack, esbuild, next, nuxt, astro, ng, eslint, prettier, jest, vitest, turbo, nx, tailwindcss, gulp, babel, biome, sass, mocha, puppeteer, electron, tauri, expo, nest, ember |
  | Python | python, ipython, pip, uv, ruff, pytest, jupyter, poetry, conda, django (`manage.py`), flask, uvicorn, gunicorn, celery, streamlit, scrapy, pdm, rye |
  | Sites and services | hugo, jekyll, gatsby, docusaurus, mkdocs, vitepress, wp, drush, firebase, stripe, shopify, newman, http (HTTPie), rover |
  | Ruby and PHP | ruby, irb, rake, bundle, rails, gem, php, artisan (Laravel), composer, symfony |
  | Other languages | lua, perl, R, julia, nim, crystal, elixir, erlang, ghc, ocaml, kotlin, swift, scala, clojure, dart, flutter, dotnet, java, gradle, mvn, cmake, make, gcc, clang, gleam, gfortran, racket, sbcl, elm, solc, octave, sage, groovy, typst, latex, pandoc, bazel, conan, just |
  | Databases | psql, pgcli, mysql, mariadb, sqlite3, redis-cli, mongosh, clickhouse, duckdb, supabase, prisma, cqlsh, influx, cypher-shell, cockroach, etcdctl, rabbitmqctl, nats, pscale, turso, surreal, snowsql, bq, trino |
  | Data and learning | spark-submit, pyspark, airflow, prefect, kafka-topics, hadoop, mlflow, dvc, wandb, tensorboard, kaggle, modal, quarto |
  | Containers and clouds | docker, podman, kubectl, k9s, helm, terraform, tofu, ansible, vagrant, pulumi, gcloud, wrangler, vercel, netlify, fly, nginx, caddy, tailscale, doctl, hcloud, railway, serverless, sst, k3s, istioctl, argocd, flux, nerdctl, lxc, incus, qemu, VBoxManage, consul, vault, nomad, packer, prometheus, grafana, traefik, httpd, jenkins, act |
  | Security and networks | op, bw, keepassxc-cli, openvpn, mullvad, tor, tshark, msfconsole, openssl, certbot, ngrok, snyk, trivy |
  | The system | pacman, yay, apt, dnf, nix, brew, flatpak, tmux, curl, ffmpeg, mpv, htop, gpg, snap, zypper, apk, emerge, rpm, yum, pkg, port, rclone, borg, syncthing |
  | Devices and apps | adb, fastboot, arduino-cli, pio, ros2, pod, fastlane, yt-dlp, vlc, blender, godot, firefox, obsidian |
  | Remote | ssh, mosh, sftp, scp, rsync |
  | Monitors | btop, top, nvtop, glances, btm |
  | Shells | sh, bash, zsh, fish, nu, dash, ksh, pwsh |

  A tool run by a language's program is known by its own name: Vite runs as `node` but the
  pane is called `vite`, and likewise `rails`, `artisan` and `manage`. A script of your own
  stays `node` or `python`. A shell script is known by its own name, `deploy` for
  `./deploy`.

### The header

The header shows, in order: the icon; the title, or the name you gave the pane; the
directory, unless the title has it; a mute mark; a crossed-out robot while the pane keeps
agents out (see [Agents](#11-agents)); an eye or a keyboard while a guest can look at the
pane or type in it; a chip with the state, when the pane isn't idle, with a percentage when
the program reports progress, what the state is about and how long; "Floating" on a float;
and "Enter closes" on a kept pane whose program has ended.

The focused pane has an accent outline and a tinted header. A pane that's waiting for you
has an amber outline, an amber header and a glow round its edge.

Buttons show on the focused pane and the pane under the pointer: split right, split down,
float (put into the layout, on a float), minimize and fill the tab (or "Stop filling"),
then `⋯` for the pane's menu, and close. Under the pointer the header also shows the
memory the pane's programs use, and the processor while they're busy. The menu (`⋯`, or
right-click the header) has the same five arrangements along its top, then rename, clear
history, keep on top and show over every tab (on a float), share (see [Sharing one project
or one terminal](#sharing-one-project-or-one-terminal)), mute, keep agents out, and close.
A pane on another machine has no share item.

The `pane-header` setting:

| Value | Header |
|---|---|
| `full` (default) | Everything above |
| `name` | The same, without the buttons |
| `hidden` | No header; the terminal uses the space |

A floating pane keeps its name even with `hidden`, because you drag it by that bar.
Changing this setting resizes the terminals.

### Splitting and focus

- **Split right / down**: `Ctrl+Shift+O` / `Ctrl+Shift+E`, the pane's menu, or
  `isc split right|down [PANE] [-- COMMAND…]`. The new pane takes half of the pane it
  splits. With a floating pane focused, the tiled layout is split.
- **Focus by direction**: `Ctrl+Alt+arrow`, or `isc focus left|right|up|down`, across tiled
  panes.
- **Next / previous pane**, floats included: `Ctrl+Shift+]` / `Ctrl+Shift+[`.
- Click a pane to focus it. `isc focus PANE` gives a pane the keyboard.

### Resizing

**With the mouse**, drag the divider between panes. Ratios stay between 5% and 95%.

**With the keyboard**, `Ctrl+Alt+Shift+arrow` moves the focused pane's edge that way, by 5%
of the space being divided. From the command line:
`isc resize left|right|up|down [PANE] [--by PERCENT]`.

- The arrow says which way the divider goes: "right" widens a pane whose divider is on its
  right and narrows one whose divider is on its left.
- A pane as wide as the tab has no divider to move, so the key does nothing.
- On a floating pane, the same keys move its right and bottom edges.

### Moving and swapping

- "Move this pane left / right / up / down" swaps a tiled pane with its neighbour on that
  side, and the pane keeps the keyboard. On a floating pane it moves it a twentieth of the
  tab, up to the tab's edges.
- The commands (`move-left`, `move-right`, `move-up`, `move-down`) have no direct key. Use
  the palette or bind one in `[keys]`. After the leader they're `Ctrl+H`, `Ctrl+J`,
  `Ctrl+K`, `Ctrl+L`, and they repeat.
- `isc swap A B` swaps the places of two panes.
- `isc put PANE left|right|above|below --of OTHER` moves a pane to that side of another,
  half each. Without `--of` the pane takes that half of the whole tab, or of the tab
  `--tab` names.

**Drag a tiled pane by its header.** Where you let go says what happens:

| Let go | What happens |
|---|---|
| In the middle of another pane | The two swap places |
| Near a side of another pane: within a quarter of it, 160 pixels at most | The pane takes that half of the other's place |
| Within 24 pixels of the tab's edge | The pane becomes a column, or a row, at that side of everything |
| On a tab, along the top or in the sidebar | The pane moves to that tab, at the right of what's there |
| Anywhere else | Nothing changes |

- **You see it before it happens.** The panes glide to where they'd be, and the pane you
  carry is ringed, with a word in its middle for what letting go does: "Swap", "Top half",
  "Left of everything".
- **Escape puts it back** while you're still holding it.
- A tab left with no pane is gone. You can't drag while one pane fills the tab.

### Filling the tab (zoom)

Press `Ctrl+Shift+Enter`, choose "Fill the tab" in the pane's menu, or run `isc zoom [PANE]
[--off]`. The pane fills the tab and the others keep their size underneath. "Stop filling"
in its header puts it back.

### Floating panes

A floating pane sits above the layout and works like any other pane. You can float as many
as you like.

| To | Do |
|---|---|
| Open a new float | `Ctrl+Shift+D`, or `isc run --float [--rect X,Y,W,H]` |
| Float the focused pane, or put it back | `Ctrl+Shift+G`; `isc float [PANE] [--rect X,Y,W,H]`, `isc tile [PANE]` |
| Move | Drag the header |
| Resize | Drag any edge or corner |
| Keep on top of other floats | `Ctrl+Shift+K`, the pane's menu, `isc pin [PANE] [--off]` |
| Put over the left half, right half, middle or whole tab | The palette commands `float-left`, `float-right`, `float-centre`, `float-fill`. They have no default keys. |
| Hide or show every float in the tab | `Ctrl+Shift+H`, the switch in the top bar, `isc floats show\|hide` |
| Hide one float, and bring it back | `isc hide [PANE]`, `isc show PANE` |

- A float stays inside the tab and is at least a tenth of it each way.
- `--rect` takes fractions of the tab: `--rect 0.5,0,0.5,1` is the right half. The default
  is `0.2,0.15,0.6,0.7`.
- Floating a tiled pane gives its space to its neighbours. Putting it back places it beside
  the focused tiled pane.
- Hidden floats keep running. A float closes when its command exits, like every pane.

**Over every tab.** To make a float show over whichever tab of the project is in front, in
the same place and size, choose "Show over every tab" in the pane's menu, "Show this
floating pane over every tab" in the palette, leader `I`, or `isc follow [PANE] [--off]`.

- Closing a tab doesn't close it while the project has another tab.
- Minimized, it sits in the dock of the tab it was over.

### The scratch pane

A quick shell for a one-off command, without disturbing your layout. Press `` Ctrl+` ``
and a shell floats across the lower part of the tab with the keyboard. Press it again to
put it away. After the leader the key is `` ` ``; from the command line, use
`isc scratch [--project NAME]`.

- There's one scratch shell per project, the same over every tab. What runs in it keeps
  running while it's away.
- Its header and sidebar row say "scratch".
- If it's on screen but another pane has the keyboard, the key gives it the keyboard.
- It's an ordinary pane: move, resize, rename, tile, minimize or close it.
- Programs in panes don't get `` Ctrl+` ``. To give it back, bind it to `none` in `[keys]`:
  ``"ctrl-`" = "none"``.

### Minimizing and the dock

Minimize a pane to get it out of the way while its program keeps running. Press
`Ctrl+Shift+M`, use the header button, or run `isc minimize [PANE]`. The pane leaves the
layout and keeps its size.

- It waits in the dock as a chip: icon, title, percentage if reported, state mark, and a
  border in its state's colour. Chips stay in the order they were minimized.
- **Restore**: click the chip; `Ctrl+Shift+R` restores the one minimized last;
  `isc restore PANE`. A tiled pane returns beside its old neighbours with its old share. A
  float returns to its rectangle.
- A middle click on a chip closes the pane without asking.
- `minimize-others` and `restore-all` are palette commands with no default keys.
- Beyond about one chip per 170 pixels of the tab's width, idle minimized panes share one
  chip, "3 idle", which opens the palette. Working, waiting, done or failed panes keep
  their own.

---

## 9. The terminal

Escape sequences behave as they do in Ghostty.

### `TERM`

`TERM` is `xterm-ghostty`, which comes with insensical:

- If your system has it, that one is used. Otherwise the daemon compiles its own with `tic` the first time a pane starts.
- With no `tic`, `TERM` is `xterm-256color`.
- `term = "xterm-256color"` in the settings makes it that for every pane started afterwards.

**Over `ssh`** to a machine without that description, programs complain about an unknown terminal. Install it there (`infocmp -x xterm-ghostty | ssh host tic -x -`), set `TERM=xterm-256color` for that command, or set `term` if most of your work is on other machines.

Every pane also has `COLORTERM=truecolor`, `TERM_PROGRAM=insensical`, `TERM_PROGRAM_VERSION`, `INSENSICAL_PANE` and `INSENSICAL_SOCKET`, and a secret in `OSC7577_TOKEN` (see [Environment variables](#environment-variables)).

On a Mac, a pane gets `LANG` when insensical has none of `LANG`, `LC_ALL` and `LC_CTYPE`, as when you open it from the Dock or Finder. It's your language and region from System Settings in UTF-8, such as `en_US.UTF-8`, or `en_US.UTF-8` if your Mac has no locale for them. Without it, programs treat every letter outside ASCII as bytes. A `LANG` you set yourself is kept.

### Scrollback

Each pane keeps 10 MB of history. The `scrollback` setting changes it, from 1 to 200 megabytes, for panes started afterwards. Section 17 covers what happens to it when the daemon stops.

- **The sidebar shows what each project's programs hold**, beside its heading: `1.2 GB · 40% cpu`. The overview shows it per pane, and `isc usage` prints it.
- **History from another machine comes a part at a time.** With `--host`, a pane shows its screen and the newest half megabyte at once. Scroll to the top and the next four megabytes are fetched, and so on. The top of the scrollbar's track is marked while there's more to come, and searching looks only through what has come.

**From command to command.** `Ctrl+Shift+Up` scrolls to the prompt of the command before what you're looking at, and `Ctrl+Shift+Down` to the one after (`⌘↑` and `⌘↓` on macOS).

- It needs a shell that marks its prompts: fish 4 does, and bash and zsh do with the line `isc shell-integration` prints. Without marks the keys do nothing.
- After the last command, `Ctrl+Shift+Down` goes to the bottom.

**Clearing it.** `Ctrl+Shift+L` (`⌘K` on a Mac, leader `C`) empties the pane's history and its screen, in every window and browser that shows it, and what the pane keeps for after a restart. The program then draws again. Nothing is typed into it.

- The eraser button in a pane's header does the same. One on a tab, and on a project's heading in the sidebar, clears every pane in it. Each is also in the palette.
- A pane is busy when something other than its shell runs there, or it says it's running. A busy pane isn't cleared until you say so: you're told what runs there and asked. A tab or a project always asks first, and names its busy panes.
- `isc clear` does the same from any terminal. It clears the pane you run it in, or the one with the keyboard. Name another by number or name.
- `--tab` clears every pane of this pane's tab, or of the tab you name. `--project` does the same for a project.
- With busy panes, `isc clear` clears nothing, names them and exits with an error. `--force` clears them anyway.

### Text

- **Font.** `font-family` names the terminal's font. `font-size` is in points: 12 by default, 13 on macOS. On Linux a point is 1⅓ pixels. The text around the terminals has its own font: see [Appearance](#appearance).
- **Ligatures.** Symbols side by side are drawn as the font's ligature, if it has one: `->`, `!=`, `<=`, `===`. `font-ligatures = false` turns that off. Letter ligatures such as `www` or `fi` aren't formed, nor are symbols a program gave different colours or weights.
- Characters the font lacks, emoji included, come from the system's fallback fonts. A wide Nerd Font glyph can overlap its neighbour.
- **Cursor**: block, bar or underline as the program asks, in the theme's cursor colour or the program's. It blinks until a program asks for a steady one. Only the pane you type in has a solid cursor. Other panes show an outline, as does every pane while the window isn't in front or a panel has the keyboard.
- **Half-drawn screens are held.** When a program says it's mid-draw (synchronized output), its screen shows when it says it's done, or after one second.

### Colours

- The sixteen named colours come from the theme. 256 colours and true colour show as the program gives them.
- **On a light theme**, text that programs drew for a dark terminal, such as pale yellow or white, is painted darker so you can read it (4.5:1). What you copy is unchanged.

### Selecting and copying

- Drag to select. Click twice to select the word, three times for the line. Hold Alt while you drag to select a rectangle. Hold the pointer beyond the top or bottom to scroll.
- Selecting copies to the selection clipboard on systems that have one (Linux).
- Press `Ctrl+Shift+C` to copy to the clipboard. The selection turns the accent colour for a second and "Copied" (or "Copied 14 lines") shows at the bottom of the pane. With nothing selected, nothing is copied. Wrapped lines are joined.
- `select-all` selects everything in the pane. It has no default key.
- Typing returns to the bottom and clears the selection. A selection stays on its text as output arrives.

### Selecting with the keyboard

Move through a pane's screen and history, select and copy, without the mouse. Start with `Ctrl+Shift+X` (`⇧⌘X` on a Mac), the leader then `v`, or "Select and copy with the keyboard" in the palette. The same key leaves.

- **While it's on, every key is its own.** Nothing you press reaches the program.
- **It starts at the program's cursor**, usually the line you're looking at. A strip at the foot of the pane shows the keys that work right now.
- **Copying leaves.** `y` or Enter copies and ends it.
- **Escape lets go first, then leaves.** With something selected it drops the selection; with nothing selected it leaves. `q` always leaves. Pasting also leaves.

**Moving**

| Keys | Where the cursor goes |
|---|---|
| `h` `j` `k` `l`, or the arrows | Left, down, up, right |
| `w` `b` `e` | The next word, the word before, the end of the word |
| `W` `B` `E` | The same, counting everything between blanks as one word |
| `0` `^` `$`, `Home` `End` | The start of the line, its first character, its end |
| `g` `G` | The top of the history, and the end |
| `H` `M` `L` | The top, middle and foot of what's shown |
| `{` `}` | The blank line before, and after |
| `PageUp` `PageDown`, `Ctrl+B` `Ctrl+F` | A screen up or down |
| `Ctrl+U` `Ctrl+D` | Half a screen |
| `f` `t`, then a character | To that character on the line, or just short of it |
| `F` `T`, then a character | The same, going back |
| `;` `,` | To that character again, and the other way |
| `[` `]` | The command before, and the command after |
| A number first | Does the next key that many times: `5j` |

A wrapped line is one line. The wheel and scrollbar still scroll, and a click puts the cursor there.

**Selecting**

| Key | What it selects |
|---|---|
| `v` | From here, as you move. Press it again to stop |
| `V` | Whole lines |
| `Ctrl+V` | A block |
| `o` | With something selected: jumps to the other end of it |
| `o` | With nothing selected: the whole output of the command you're in. At a prompt, the output of the command before |
| `c` | The command line: what was typed at the prompt you're in or under |
| `p` | The path or web address under the cursor, or the nearest on the line |
| `y`, Enter | Copies and leaves. With nothing selected, copies the line |

`o`, `c`, `[` and `]` need a shell that marks its prompts (OSC 133). The shells insensical sets up do.

**Labels.** Press `Space` and every path, web address, commit and machine address in view gets a letter. Type the letter to copy that one and return to your prompt.

- The newest get the keys under your fingers: `a`, `s`, `d`, `f`. With more than 26 in view, labels are two letters.
- Hold Shift with the letter to select without copying, so you can stretch the selection before `y`.
- Escape, or any key that isn't a label, puts the labels away.

**Searching**

- `/` opens the pane's search, starting from the nearest match above the cursor.
- Enter puts the cursor on the match and returns to selecting. A selection you'd started now reaches the match.
- Escape closes the search and restores everything. Up and Down step through matches while the field is open.
- `n` goes to the match before, `N` to the one after.

**Good to know**

- In a full-screen program it works on what's shown, with no history.
- If the program takes over the screen or gives it back while you select, the selection is dropped and the cursor starts again at the program's.
- In the window, pressing the leader twice sends the leader's key to the program and leaves.
- When the link to another machine is lost, it ends. The pane keeps its last picture, dimmed.

### Pasting

- `Ctrl+Shift+V` pastes the clipboard. `Shift+Insert` or the middle button pastes what you last selected.
- **A paste that would do more than it looks like is held, and you're asked first.** That's:
  - more than one line, into a program that hasn't asked for pastes to be marked (bracketed paste), which would run each line as it arrives;
  - text containing the sequence that ends a marked paste;
  - more than one line, into a pane on a machine you marked careful, whatever the program asked for. See [Other machines in the window](#other-machines-in-the-window).
- What a program put on the clipboard (see [The clipboard and programs](#the-clipboard-and-programs)) is pasted like your own copy.
- **The question shows what you'd paste.** A card at the bottom of the pane gives the line count, the reason and the text. Control characters show as their sign (`␛` for Escape), and invisible or direction-changing ones by number, as in `<U+202E>`.
- Press Enter or click "Paste" to paste. Press Escape or click "Cancel" to drop it.

### Adding files and pictures

Drop files on a pane, or paste a picture into it, and their paths are typed where you're typing. Nothing is run: you press Enter yourself.

**Drop files:**

1. Drag them from your file manager over a pane. The pane says what will happen, or that it can't take them and why.
2. Let go. The pane gets the keyboard. Anywhere but on a pane, nothing happens.

| The pane is on | What happens |
|---|---|
| This machine | Each path is typed, quoted if it needs to be, with a space after it. Nothing is copied, so folders and files of any size work |
| Another machine | Each file is sent there and kept in `.insensical-uploads` in the pane's directory. The path it has there is typed |

**Paste a picture:** copy one and press `Ctrl+Shift+V` (`⌘V` on a Mac). It's kept as a PNG in `.insensical-uploads`, on this machine too, and its path is typed.

- If you copied text and a picture together, the text is pasted.
- On a Mac, files you copied in Finder paste as if you'd dropped them.
- `Shift+Insert` and the middle button only paste text.

**While files are being sent,** a card at the top of the pane shows the file, which one of how many, and how far along they all are. You can keep typing or go to another tab.

- **Cancel** stops it, and so does `Ctrl+Shift+Delete` (`⌘.` on a Mac) in that pane. The file being sent isn't kept. Any that already arrived are kept, and named.
- "Added" goes away by itself. Anything that failed, or may not have arrived, stays until you clear it with its cross or the same key. With nothing to stop or clear, the key goes to the program.
- A pane takes one drop or picture at a time. Until it's finished, another one is refused.
- Closing the pane or the window cancels what it's sending.

**Good to know.** If any file can't go when you drop them, none is sent or typed, and the pane says why.

- Files sent to another machine: 50 MB each, and no folders.
- Pictures: 50 MB and 40 million pixels. PNG, TIFF, JPEG, BMP, GIF and WebP work.
- A path with a control character, or one that isn't valid text, isn't typed.
- A pane can't take files once its program has ended, while its machine is out of reach, or while it's asking about a paste.
- On Linux, you can't paste files you copied in a file manager. Drop them instead.
- On X11, a long drop is refused. Drop fewer files at a time. If you let go before the list arrives, nothing happens.
- On X11, something copied as both text and a picture, such as spreadsheet cells, pastes as the picture.

### Mouse and wheel

- A program that asks for the mouse gets presses, releases, motion and the wheel. Hold Shift to select text instead.
- The wheel scrolls history, three rows per notch. In a full-screen program it sends arrow keys, or goes to the program if it asked for the mouse.
- A scrollbar shows while the view is scrolled back, and when the pointer is at the pane's right edge. Drag its thumb.

### Finding text

Press `Ctrl+Shift+F` to open a field over the pane's top right corner.

- It finds text anywhere in the history, ignoring case, shows which match you're on and how many there are, and brings each match to the middle, selected, so you can copy it.
- Enter goes to the previous (older) match, Shift+Enter to the next. Escape returns to where the program is writing.
- Text is found across a wrap over two rows, not three. There are no regular expressions.

### Web addresses and paths

- `Ctrl`+click a web address to open it (`⌘`-click on macOS).
- `Ctrl`+click a file's path to open it or show it in your file manager, by the kind of file (see "What a click on a path does" below).
- **A web address is underlined under the pointer**, and a note in the pane's bottom right shows where it leads, as in "Ctrl+click opens localhost:5173".
- **A path is marked only while you hold `Ctrl`**, and the note says what the click will do: "Ctrl+click opens main.rs in src/".
- Only `http://` and `https://` addresses are opened.
- A path is marked only if it exists. It's read from the pane's directory, and `~/` is the home directory. A line and column, as in `src/main.rs:12:5`, go to the editor you chose with `open-files-with`; your desktop's opener opens the file at its beginning. Paths on network or automounted file systems aren't looked up.
- **Links a program marks** (OSC 8), such as an agent's "open the pull request", work the same way. Only a web address, or a `file://` link to a file that exists on this machine, is followed.
- **The note names the machine first.** Names with letters outside ASCII are shown in their network form (`xn--mnchen-3ya.example`), and a name and password before the machine aren't shown.
- **A click follows only what the note said.** If the words changed under the pointer, the click opens nothing and the note shows the new destination. Click again to follow.
- An address or path with an invisible or direction-changing character is never marked or opened.
- **In a pane of another machine, a `localhost` address forwards its port first.** For `http` or `https` at `localhost`, `127.0.0.1`, `[::1]`, `0.0.0.0` or `[::]` with any port written plainly, the note says "Ctrl+click forwards, then opens localhost:3000", and the click forwards that port of the machine and opens the address here in your browser. With no port, it's 80 for `http` and 443 for `https`. Nothing is asked of the machine, and nothing listens here, until you click. In a pane of this computer, and for every other address, the click only opens it.
  - It uses the same port number here if it's free and 1024 or more, and another if not. The window says "Port 3000 of desk is open on this computer", or "Port 3000 of desk is localhost:3001 on this computer", and if the forward fails, why.
  - If you leave the pane's tab, or click another address there, before the port opens, the click is cancelled and nothing is said. The port is closed as soon as it opens, unless it was already open or another click is waiting for it.
  - It needs `ssh` to that machine, as `isc forward` does. A machine that isn't one of your other machines in the settings can't have a port forwarded.
  - It stays until its pane closes, insensical quits, or one of the ends listed under [Other machines, over ssh](#other-machines-over-ssh). On a Mac, closing the last window doesn't quit insensical: choose Quit to end its forwards. While it's open, any user or program on your computer can connect to it, as that part says.
  - The window doesn't say when a forward ends or its connection is lost. Look in "Forwarded ports", and close its browser tabs when you're done.
  - Removing or renaming the machine, or changing where `ssh` reaches it, ends its forwards. A click on the same port in another pane uses the same forward, which still ends with the first pane.
  - To see or close them, choose "Forwarded ports" in the palette. Each row shows the port and its machine, the pane it was opened for if it's still there, the address here once it has one, and whether it's opening, open, or waiting for the machine. **Close** ends the forward. **Open**, on an open one, opens `http://localhost:PORT/` in your browser. Up and Down move between rows, Enter opens, and Escape closes the list. It lists only what this window's process forwards, so ports opened with `isc forward` aren't in it. "Forwarded ports" in `isc tui` is [another list](#the-whole-interface-in-a-terminal): what other computers forward from the machine it shows.
  - To close one from a terminal, run `isc --host desk forward ls`, then `isc --host desk forward close ID`.

**What a click on a path does.** A path opens only when opening it just shows it.

- With `open-files-with` at `system`, plain text, source code, pictures and PDFs open in your desktop's usual program. `csv` and `tsv` don't, because a spreadsheet works out formulas. On Linux, if that program runs in a terminal, such as `nvim`, it opens in a new pane to the right of the one you clicked in.
- Everything else is shown in your file manager: directories, programs, scripts, web pages, installers and files with no ending.
- So is a file someone else could replace, such as one in `/tmp` or in a directory your group can write to, and a file whose content doesn't look like its name.
- With an editor chosen in `open-files-with`, any file opens in it. A directory is still shown in the file manager.
- A path in a pane on another machine is that machine's. With `nvim`, `vim`, `hx` or `nano` chosen, `Ctrl`+click opens it in that editor in a new pane on that machine; otherwise the click copies the path. A web address opens in your browser from any pane.

**Choosing the editor.** `open-files-with` says what a `Ctrl`+clicked file opens in:

| Value | Opens the file |
|---|---|
| `system` (the default) | With whatever your desktop uses for that kind of file, at its beginning, if it's one of the kinds listed above |
| `code`, `cursor`, `zed`, `subl`, `idea` | In that editor, at the line and column written after the path |
| `nvim`, `vim`, `hx`, `nano` | In that editor in a new pane, split to the right of the one you clicked in, at that line |
| a command with `{file}` in it | By running it, with `{file}`, `{line}` and `{column}` filled in: `"myedit --goto {line} {file}"` |

- With no line after the path, the line is 1.
- A command of your own is cut into words at spaces and run directly, not by a shell. If it can't start, the file is handled as with `system`.

### The clipboard and programs

A program can put text on the clipboard (OSC 52). That's how an editor on another machine, reached over `ssh`, copies: `"+y` in Neovim there lands on the clipboard here.

- **Only the program in the pane you're looking at can do this**: the pane with the keyboard, in a window that's in front. A program in another tab or a minimized pane is ignored.
- Pasting it is like pasting anything else. [Pasting](#pasting) says when a paste is held.
- Text only, up to a megabyte, and only the clipboard: requests for the primary selection (OSC 52 with `p` or `s`) change nothing.
- **No program can read the clipboard**, and no setting allows it.
- Bursts are limited: at most three texts at once, then one a second. The rest are dropped.
- `clipboard = "never"` turns it off. Set on this computer, it holds for every machine's panes.

### Pictures

Programs can show pictures in a pane: a plot, a thumbnail, a file manager's preview. insensical draws pictures sent by the **Kitty graphics protocol**, which `kitty +kitten icat`, `chafa`, `timg`, `viu`, matplotlib's kitty backend and many others use.

- A picture scrolls with the text, goes into the history, and is cut off at the pane's edge. One too large for its pane is shrunk to fit, in its own shape.
- **Unicode placeholders** work, so programs such as Yazi can show pictures. The browser page doesn't draw pictures. The interface in a terminal shows them where your terminal can: see [The whole interface in a terminal](#the-whole-interface-in-a-terminal).

Good to know:

- **Sixel** pictures aren't shown.
- A picture must be sent in the escape sequences themselves, not named by a file or shared memory. `icat` falls back to sending it.
- Each pane keeps 64 MB of pictures; the oldest off-screen ones are forgotten first.
- `isc capture` and copying give the text only.

### What the terminal does not do

- **Input methods (IME) are off unless you turn them on.** With `input-method = true`, your system's input method (fcitx, ibus, the Mac's) composes text in a pane, shown underlined at the cursor. Turn it off again if typing misbehaves.
- The words of a command running longer than a few seconds are read from the system, so everyone who may see your panes can see them: don't put a secret on a command line.
- Narrowing a pane rewraps its lines. A full-screen program's screen is cut off at the new edge, and the program draws it again.

---
## 10. States and attention

Every pane shows whether its program is working, waiting for you, or finished. The daemon keeps each state, so it's right even when no window is open.

| State | Means | Counts as needing you |
|---|---|---|
| `idle` | At a prompt, or nothing has reported | |
| `running` | A command or agent is working. Shows a percentage if one is reported | |
| `waiting` | Blocked on you: a question, a permission, a password | ✓ |
| `failed` | Ended with an error, and you haven't looked yet | ✓ |
| `done` | Finished, and you haven't looked yet | |
| `exited` | The program ended and the pane was kept (`isc run --keep`) | |

Each state has its own mark in its own colour. `running` is a spinning ring, the only mark that moves. `waiting` is a ringed dot, `done` a tick, `failed` a cross, and `exited` a ring with a bar across it. `done` and `failed` clear when you look at the pane: when it has the keyboard in a window that's in front.

### Where a state shows

- **On the pane**: the header says the state, what the program said, and how long it has needed you. A waiting pane glows. Turn that off with `attention-glow = false`; it's also left out when `pane-gap = 0`.
- **Tab, sidebar row, dock chip**: the same mark. Hover over it to read the words. A folded tab or project shows the most urgent state inside: `waiting`, `failed`, `done`, then `running`.
- **Counts** at the top of the sidebar or in the top bar: how many panes need you, and how many finished. The tray, the Mac's menu bar and `isc tui` show them too.
- **The sidebar's Needs you panel**, while any pane waits or failed: each one's name, project and message, in the order `Ctrl+Shift+A` walks them. Click a row to go there, or right-click it for its menu.
- **The bell**: press it for "Finished, not looked at yet". Click a row to go to that pane. Escape or a click outside closes it.

A waiting pane says what it waits for when its program tells it: "wants permission", "asks a question" or "needs you to sign in". An agent's permission question names the tool and what it would act on, such as `Needs permission: Bash · git push origin main`.

When the dock has more chips than room, the `idle` panes share one chip, such as "3 idle". Click it to open the palette. A pane with a state always keeps its own chip. Nothing is ever reordered because of a state.

### Going to the pane that needs you

Press `Ctrl+Shift+A`, or click the count in the top bar. You go to the most urgent pane, restored if it was minimized. Press it again to step through the rest: first what needs you, then what finished.

You can also:

- Open the palette: the panes that need you are listed first.
- Open the overview: every tab of every project, with what each waiting pane asks and for how long.
- Press the pulse-line button at the head of the sidebar to show only activity. See [The sidebar](#the-sidebar).

### Where a state comes from

The strongest of four wins.

1. **A report.** The program says it in its own terminal (see [Programs that report by themselves](#programs-that-report-by-themselves)), or an agent's hooks or a script run `isc status running|waiting|done|failed|idle [-m "what about"]`. `running` and `waiting` stand until the next report or until the command ends (in a pane started with a command, such as `isc run -- claude`, until the program ends).
2. **What the program writes to its terminal.**
   - **Progress** (OSC 9;4): a percentage or unknown amount is `running`; removed is `done` if the pane was running; error is `failed`; paused is `waiting` until the command ends or you look.
   - **A notification** (OSC 9, 777 or 99) is `waiting` with its text, until you look. It doesn't change a reported `done` or `failed`.
   - **The bell**, while nobody is looking, is `waiting` until you look. It never sends a desktop notification.
   - **A password prompt** is `waiting` and "needs you to sign in", with the line it asks on, such as `[sudo] password for you:`. The page's card for it has a password field. It's spotted when the terminal stops showing what you type while still taking a whole line, as `sudo`, `ssh`, `git` and `read -s` do. It stops when typing shows again or the command ends.
3. **The foreground command ending**: `done` if the pane was `running`, or the command ran 30 seconds or more (or as long as `long-command` says). No shell integration needed.
4. **A kept pane's program ending**: `failed` if it exited non-zero.

| Command | Does |
|---|---|
| `isc status explain [--pane N]` | Tells you why a pane is in its current state. |
| `isc status clear [--pane N]` | Forgets what was reported and puts the pane at rest. Use it when a pane says `running` or `waiting` for something that's gone. |

The palette has the same as "Forget what this pane's program said it was doing" (`forget`). Looking at a pane never clears `running` or `waiting`.

### Programs that report by themselves

A program can tell its terminal what it's doing, with no hook or setup. It works over `ssh` and in a container, where `isc status` can't reach. This is the Program Status Protocol, OSC 7501, revision 0.4. Claude Code speaks it from version 2.1.295. So can any script:

```sh
status() {
  printf '\e]7501;state=%s:msg=%s\e\\' "$1" "$(printf '%s' "$2" | base64 | tr -d '\n')"
}
status working "Syncing photos"
rsync -a ~/Photos backup:/photos && status done "Photos synced" || status error "rsync failed"
```

| The program says | The pane shows |
|---|---|
| `idle` | `idle` |
| `working`, with a percentage if it gives one | `running` |
| `blocked` | `waiting` |
| `done` | `done`, until you've seen it |
| `error` | `failed`, until you've seen it |

A program can also say what it's blocked on (`permission`, `question` or `auth`, shown in `isc ls` too), give its name (such as `claude-code`, which picks an icon, or one you gave under `[icons]`), report tasks of its own (the pane shows the most urgent, the overview a count like "3 tasks · 1 waiting"; if the program itself says done or idle while a task still works, the pane shows running, unless another task waits or failed), and take back what it said (`state=clear`).

While it says working or waiting, it outranks an agent's hooks; after anything else the hooks count again, and if it has been silent while working, a hook that says waiting, done or failed is believed. Working and waiting end when the command ends at your shell's prompt. `done` and `failed` stay until you've seen them.

**Good to know**

- A program inside `tmux` or `screen` isn't heard.
- A pane can keep saying `running` or `waiting` after its program was killed, if it ran through `ssh`, `docker exec` or `su`, under a shell inside a shell, or in a pane started with a command that isn't a shell. Run `isc status clear`, choose Forget in the palette, or type `printf '\e]7501;state=clear\e\\'` in the pane. A state never ends for being silent.
- `isc shell-integration` (below) makes the shell end working and waiting at each prompt.
- A shell function that reports and then waits with `wait` or `read` looks like a shell at its prompt. Put the work in a script.

### Commands that fail, and short commands

- A long command is one that ran 30 seconds. `long-command` changes that, from 1 second to 3600.
- With shell integration, a failed command is `failed`, with a note such as "exited with 2 after 1m 35s". Without it, it shows as `done`.
- A short command isn't marked, even if it fails. Exit status 130 (Ctrl+C) counts as finished, not failed.

To turn shell integration on:

| Shell | Add |
|---|---|
| bash 4.4 or later | `eval "$(isc shell-integration bash)"` as the last line of `~/.bashrc` |
| zsh | `eval "$(isc shell-integration zsh)"` in `~/.zshrc` |
| fish older than 4 | `isc shell-integration fish \| source` in `~/.config/fish/config.fish` |
| fish 4 and later | Nothing: it does this itself |

In bash, keep it last, after a prompt or hook such as starship, zoxide or direnv. Also keep it after bash-preexec, which atuin can use: each status then comes through it, unless something replaces `precmd_functions`. What else runs before it in `PROMPT_COMMAND` can change a command's status, so that shell then gives none. The same goes for any change to `PROMPT_COMMAND` after the first prompt. If something replaces it before that, nothing is marked. It does nothing outside a pane, and leaves an older bash, such as the Mac's `/bin/bash` (3.2), alone. Other terminals' integrations that write the same marks (OSC 133 C and D) work too.

### Lasting rules

A rule is something you tell insensical once: when this happens, do that. It lasts for days, survives a restart of the server, and acts without you. It's a fixed list of actions, never a script, and you can't edit one: make another.

**When** is one of:

- a pane's program, or a command at its shell, ends (`any`, `failed` or `ok`). Only ends after the rule was made count. Ctrl+C, a hang-up, and a pane closed or put to sleep are never `failed`
- a pane, any pane of a project or any pane becomes `waiting`, `failed` or `done`, and stays so for a time you give (up to 24 hours)
- a time of day on days you choose, by this computer's clock. A time missed because the server was off, or more than five minutes ago, is passed over

**Then** is one to three actions, in the order you give. The first that fails stops the rest.

- `--notify WORDS` tells you, with the pane's name and what happened. It's always told, also of the pane you're at, and goes on to your phone if you weren't at the computer
- `--restart` starts the pane's program again
- `--run [--dir DIR] [--keep] -- PROGRAM ARGS` starts a program in a new background pane. It's a program and its arguments, never a shell line. The pane closes when the program ends; add `--keep` to leave it open. The log says `started`, and you read the result in the pane
- `--tell PANE WORDS` tells an agent in a pane

A rule never types, closes anything or changes settings.

```
isc rule add --when-ends failed --pane 3 --restart --notify "the server came back"
isc rule add --when waiting --any --for 5m --notify "something has waited five minutes"
isc rule add --when-ends ok --pane 4 --run --dir ~/app -- cargo test
```

The first brings a crashed server back. It waits 1 second before it starts again, then 2, then 4, up to 60, and starts again at 1 second after the program has run for a minute. After five goes in ten minutes the rule pauses and tells you once. The second tells you once when any pane has waited five minutes. The third starts the tests when a build ends well. Without `--pane`, it's the pane you run `isc` in, and `isc` says so. `--pane` takes a number or a name; the rule keeps the number.

**Seeing and stopping them.** `isc rule ls` lists them: who made each, when it ends, its last go and any pause. `isc rule show N` shows one, `isc rule log N` its last 50 goes (when, what set it off, how it ended), `isc rule pause N` and `isc rule resume N` stop and restart one, and `isc rule rm N` removes it. Each takes `--json` where it prints. Each go also shows in `isc events` with `cause` `rule:N`.

In the window, Settings → Rules lists them, naming each pane by its name and showing each change as it happens, with Pause or Resume and Remove on each. Click a rule, or press Enter on it, to see its goes; arrow keys move among rules and buttons. A pane a rule is about has a small circling-arrow sign on its header and sidebar row; rest the pointer on it to read the rule. In `isc tui` they're on page 4 of the settings, Rules: Space pauses or resumes, Backspace removes after asking, Enter shows the goes.

**A program's rule asks you first.** When a program in a pane makes or resumes a rule, you're asked, in words made from the rule: who asks, when, every action, the whole argument list and directory, and when it ends. The program's words are in plain `"` quotes, and an invisible character is shown as its code, like `\u{2800}`. If it's longer than its box, "↓ more" says so, ↑, ↓, Page Up and Page Down scroll it, and Allow waits until you've seen the end; Deny works at any time. With no answer in time, or nobody to ask, it's a no.

- Its rule may name only panes that are open and that it may reach. Only you can make a rule about any pane or a project's panes.
- A program may pause or remove only a rule its own pane made. A rule about a pane it's kept out of is, to it, one that isn't there.
- Guests, scoped connections and the devices of an `isc hub` can't make, resume or see rules.

**Limits.**

- At most 50 rules, and 10 made from one pane. A rule lasts 30 days unless `--for-days` says otherwise (365 at most), and one about a pane ends when the pane closes. An ended rule reads "Ended" in the lists and can't be resumed.
- A rule does one thing at a time. If it's set off meanwhile, that's noted in its log and not queued.
- A rule's `--run` only starts in a directory that's yours, or root's and not writable by others. In another, such as one that someone else made again under the same name in `/tmp`, the go fails with "its directory isn't yours" in the rule's log.
- A program asks you one question at a time: while one of its questions waits for you, another from the same pane is refused as busy. A program's rule that is about a pane you've since kept agents out of fails its go, saying so.
- All rules together act at most 120 times an hour. Past that, the ones that would act pause, and you're told once.
- A rule isn't started again for a program that wasn't running when the server started.
- Any program of yours could change `rules.json` in the state directory. A rule that isn't valid when read is paused with the reason, and a file that can't be read is set aside and nothing runs.
- A program in your own pane could print what looks like the end of a command, if it prints the marks shell integration writes.
- The page in a browser doesn't show rules.

---

## 11. Agents

insensical learns a coding agent's state two ways, and lets the agent use insensical too.

- **With no setup**, from what agents already write to their terminal: their own reports (Claude Code from version 2.1.295), progress, notifications and the bell, as in section 10.
- **Exactly**, from the agent's own hooks, which call `isc status`. insensical can add hooks for Claude Code, Codex, Gemini CLI, opencode, pi, Cursor CLI, Copilot CLI and Hermes.

The same setup lets an agent open, read and type into panes with `isc`. Ask it in your own words:

| You ask | The agent |
|---|---|
| "Open nvim with top in a narrow pane on the right." | Opens a tab with the editor, and `top` in a narrow pane beside it. |
| "Start the dev server in another tab and tell me when it's ready." | Starts it without taking your focus, and waits until it's listening. |
| "Run the tests beside you and fix what fails." | Runs them in a split, waits, and reads the failures. |
| "Run `\dt` in the psql pane." | Types it into the pane named psql, presses Enter, and reads the answer. |
| "Show me that project, with bigger text." | Brings the project to the front and raises `font-size`. |
| "Close everything you opened." | Closes the panes it opened, and none of yours. |

Each agent gets three things:

- **Hooks** that report its state.
- **A skill** it reads when a request is about terminals, panes or tabs. It tells the agent to run `isc guide`, so a new version of insensical teaches every agent at once. For Claude Code it lets the agent read `isc guide` and its topics without asking, and nothing wider.
- **A note at the start of each session**, inside a pane only, saying where it runs and that `isc guide` explains insensical. An agent you started yourself is asked to name an unnamed tab after your task.

"Here", "beside you" or no place means the agent's own pane and tab. "The focused pane" means the one with the keyboard. An agent types only into panes it opened or that you named, and asks you first otherwise. It tells you about another agent's question and answers only when you ask.

`isc guide` prints the guide; `isc guide layout`, `reading`, `acting`, `waiting`, `agents` and `standing` print one topic each. `standing` is for "whenever" and "tell me when": the agent makes a rule with `isc rule` and tells you how to stop it. For an agent insensical doesn't set up, tell it to run `isc guide`.

**Keeping agents out of a pane.** For a pane with a production database, a secret or anything else no agent should see, choose Keep agents out of this pane in the palette (`protect`), or run `isc protect PANE`. To let them in, choose Let agents into this pane, or run `isc protect PANE --off`. It's kept with the layout, and the pane shows a crossed-out robot.

- A program in another pane can't read it (`isc capture`, `isc history`, `isc attach`, `isc status explain`), wait on it (`isc wait`), type into it (`isc send`, `isc key`, `isc ask`), close it or its tab or project, clear it, or put its project to sleep. `isc` exits with status 4, and the guide tells agents to tell you. A request that would end several panes ends none if one keeps agents out, and names it.
- Agents' new requests are refused at once. `isc protect` waits up to 2 seconds for what they had already typed or closed; if the pane is held up for longer, that can still happen afterwards.
- `isc ls` in another pane still lists it, ending in `keeps agents out`, without its title, tasks and running command.
- You aren't refused anything: the window, `isc tui` and `isc` in a terminal outside insensical work as ever, and so do the pane's own program and you. Stopping the server is yours too. Only you can let agents in again: `isc protect --off` in a pane is refused.
- `isc` run in another pane is refused, whoever typed it, and so are `isc --host` and `isc tui --host` run in a pane, on the other machine, once you've let agents on other machines in. A terminal you open from a pane is in that pane too. A window or `isc hub` you start from a pane is you, as long as it's the one installed beside the server. Anything else in a pane is a program, whatever it says it is.
- It holds back an agent that follows what it's told. It isn't a wall: a program that runs as you can't always be told from you. One that leaves the pane, such as tmux or `setsid` at a shell, counts as you, and so does `isc --host` run in a pane without `INSENSICAL_PANE`, a browser connection carried by `isc proxy` run in a pane, and a program that runs the window or `isc` its own way, or starts it in its own place after connecting.

> [!WARNING]
> Letting an agent run `isc` lets it do anything you can. `isc run`, `isc split` and `isc agent start` open panes outside any sandbox the agent has, with your whole home and the network. Allow `isc` only in an agent you'd let run commands as you, and keep a pane that matters out of its reach.

**Agents that start other agents.** Claude Code, Codex and Gemini CLI can hand work to one another. Ask "have Codex review this diff" and the agent runs `isc agent start codex "Review the diff"`. Codex opens in a new tab with the task as its first prompt, so you can watch and take over. With `--wait` the same call waits, then prints `done` and the whole reply, or `waiting` and the question. Both agents need their hooks set up.

| Command | Does |
|---|---|
| `isc agent start AGENT TASK` | Opens the agent in a new tab, leaving your keyboard alone; `--front` brings it forward. `--name NAME` refuses while a pane of that name is there. |
| `isc agent wait` | Waits for a turn to end. `--timeout` sets how long; exits with status 124 when it runs out. |
| `isc agent tell PANE "MESSAGE"` | Pastes a message as the agent's next prompt. While the agent works, it goes in when the turn ends. |
| `--wait` on `start`, `tell` and `answer` | Waits for the turn this begins, or for the rest of the turn that asked, and prints its reply or question. Never an older reply. |
| `isc agent reply PANE` | Prints the last whole reply again, or nothing if a turn has since failed without one. |
| `isc agent answer PANE yes`, `no` or words | Answers a permission prompt. Words refuse it and go in as the next prompt. |
| `--quiet` on `start` | Runs the agent's one-question mode (`claude -p`, `codex exec`, `gemini -p`) with no pane and prints only its answer. |
| `isc ls --opened` | Lists the agents started from this pane. |
| `isc close --opened` | Ends the whole team, but for a pane you've typed into or focused. |

- `start` won't start an agent whose hooks aren't set up; it tells the asker to ask you. Agents never run `isc integrate` themselves.
- If a started agent's hooks say nothing for a while, the pane turns to waiting for you with the likely reason: Codex runs no hook you haven't trusted with `/hooks`, and Claude Code runs none in a folder you haven't trusted.
- `answer` presses Enter or Esc for Claude Code, `y` or Esc for Codex, and `1` or Esc for Gemini CLI. Answer other prompts in the pane.
- A program can't answer, or type into, the agent in its own pane or in a pane it opened: those questions are yours.
- A started agent can ask its starter something by ending its turn with the question. The starter's wait returns at once, and it answers with `isc agent tell`.
- `tell` and `answer` need the agent's hooks, or the plugin `isc integrate` writes for opencode, pi and Hermes. pi and Hermes also pass on their replies, so `reply` and `wait` show them; opencode doesn't.

One agent can have 8 agents open at once, and agents started by agents go 2 levels deep. Change them under Agents in the settings sheet, or with `agents-at-once` and `agents-deep` in `config.toml`.

**Agents on other machines are kept out.** An agent that runs `isc --host` or `isc tui --host` from a pane on another machine is refused here. To let it in, turn on "Can agents on other machines use this computer?" under Agents in the settings sheet, or run `isc config set agents-from-other-machines true`. It applies at once, and only to agents: you on another machine, the window, `isc hub` and agents on this computer aren't affected.

### Setting up from the window

When an agent on the system isn't set up, the foot of the sidebar says so: "Codex can use insensical · Set up".

1. Press it to list the agents, with each file that changes and what goes in it.
2. Press Enter to add them. **Nothing is ever added without that Enter.** Escape leaves it for later; `N`, or the cross on the notice, says never.
3. Do what the line after adding says is still yours: for Codex, trust the hooks with `/hooks` (the dialog has an Open Codex to trust them button); for Hermes, enable the plugin.

"Set up the agents on this system to use insensical" in the palette asks at any time, and includes agents you declined.

In `isc tui`, `Ctrl+Space` then `Shift+A` asks, `Enter` sets up, `Esc` leaves the notice and `N` says never. Declined agents are kept in `~/.local/state/insensical/agents-declined`, one per line. Delete a line to be offered that agent again.

### Setting up from the command line

| Command | Does |
|---|---|
| `isc integrate` | Finds the agents on this system, shows what would change for each, and asks. |
| `isc integrate claude` | The same for one agent: `claude`, `codex`, `gemini`, `opencode`, `pi`, `cursor`, `copilot` or `hermes`. |
| `isc integrate --yes` | Adds every agent found, without asking. |
| `isc integrate --remove` | Removes them all, or the one you name. |
| `isc integrate --force` | Replaces a skill called `insensical` that insensical didn't write. With `--remove`, removes it. |
| `isc integrate --status` | Prints what was found and how each agent's hooks, skill and note stand, as JSON. Changes nothing. |

- An agent counts as found when its program is on `PATH` or its settings directory exists.
- With no terminal to ask on, `isc integrate` changes nothing unless you pass `--yes`, and exits with status 1.
- With `--host` it's the other machine's agents; you must give `--yes` or `--remove --yes`, and its daemon must be running.
- `--status` can't be combined with `--remove`, `--yes` or `--force`. For each agent it prints `agent`, `title`, `found`, `integrated`, `stale`, `file`, `items` and `then`. `items` has `hooks`, `skill` and `note`, each with a `file` and a `state`: `current`, `outdated`, `missing`, `foreign` or `unsupported`.
- A hook of your own that isn't `isc hook AGENT` is never changed or removed. A settings file over 16 MB, or not readable as text, is left alone.
- `CLAUDE_CONFIG_DIR` and the other agents' variables count only when they hold a whole path, from `/`.

> [!WARNING]
> The hooks name `isc` by the full path it had when you ran `integrate`. If you move or reinstall `isc`, the agent's state stops being reported and the window offers to set it up again. Run `isc integrate` for that agent to rewrite them.

What each agent gets:

| Agent | Hooks or plugin | Skill | Note at a session's start | Resume offered |
|---|---|---|---|---|
| Claude Code | `~/.claude/settings.json`, or under `$CLAUDE_CONFIG_DIR` | `~/.claude/skills/insensical/SKILL.md` | A hook | `claude --resume <session>` |
| Codex | `~/.codex/hooks.json`, or under `$CODEX_HOME` | `~/.agents/skills/insensical/SKILL.md` | A hook | `codex resume <session>` |
| Gemini CLI | `~/.gemini/settings.json`, or `$GEMINI_CLI_HOME/.gemini/settings.json` | `~/.agents/skills/insensical/SKILL.md` | A hook | None |
| opencode | `~/.config/opencode/plugins/insensical.js` (under `$XDG_CONFIG_HOME`) | `~/.agents/skills/insensical/SKILL.md` | None | `opencode --session <id>` |
| pi | `~/.pi/agent/extensions/insensical.ts`, or under `$PI_CODING_AGENT_DIR` | `~/.agents/skills/insensical/SKILL.md` | The extension, at the first prompt | `pi --session` |
| Cursor CLI | `~/.cursor/hooks.json` | None | A hook in `hooks.json` | None |
| Copilot CLI | `~/.copilot/hooks/insensical.json`, or under `$COPILOT_HOME` | `~/.agents/skills/insensical/SKILL.md` | A hook | `copilot --resume <session>` |
| Hermes | Plugin in `~/.hermes/plugins/insensical`, or under `$HERMES_HOME` | `~/.hermes/skills/insensical/SKILL.md`, or under `$HERMES_HOME` | The plugin, at the first turn | `hermes --resume <session>` |

- Existing hook files are kept, with a copy saved once beside them as `*.before-insensical`. `--remove` takes only insensical's hooks out; files insensical writes whole (opencode, pi, Copilot CLI, Hermes) are deleted.
- A skill called `insensical` that insensical didn't write is yours: `--force` replaces it. Five agents share the one skill in `~/.agents/skills`; removing one agent leaves it while another is set up.
- Hooks print nothing, never fail and do nothing outside a pane.

What each agent reports:

| Agent | `running` | `waiting` | `done` | `failed` | `idle` |
|---|---|---|---|---|---|
| Claude Code | A prompt; a tool has run | A permission or a question | It finished responding, with its first line; not while work it started in the background is still going | It stopped on an error | A session starts or ends |
| Codex | A prompt; a finished tool | A request for approval | End of a turn, with its first line | Not reported | An interrupted turn |
| Gemini CLI | A prompt; a finished tool | Asking to use a tool | End of a turn, with its first line | Not reported | None |
| opencode | Working | A permission or a question | Going quiet after working | An error, with its message | A turn you stopped |
| pi | Working | A dialog an extension puts up | Finishing, with what it said | Ending in an error | Stopping it yourself |
| Cursor CLI | A prompt; a finished tool | Never | End of a turn | A turn that errors | A turn you stopped |
| Copilot CLI | A prompt; a tool | A request for permission | End of a turn | An error it can't get past | None |
| Hermes | Working | A command or a question | Finishing, with its first line | Same as `idle` | A stopped turn, or none ended without an answer |

### Claude Code

Claude Code 2.1.295 and later also reports in its own terminal (section 10), and the pane shows that. Keep the hooks: they name the session to resume (section 17).

When Claude runs several tools at once and one finishes while another still waits for you, the row keeps saying `waiting` until that tool has run, a new tool starts, the turn ends or you send a prompt. Codex, Gemini CLI and Copilot CLI work the same way.

### Codex

**Codex runs no hook until you trust it.** After integrating, open Codex, run `/hooks`, and trust the new ones. Until then nothing is reported. If `isc` moves and you add the hooks again, trust them again.

### Gemini CLI

A failed or cancelled turn isn't reported, so the pane stays `running` until the next prompt.

### opencode

Subagents that opencode starts itself aren't reported.

### pi

pi reports only when it's running with a screen. It never asks before using a tool, so `waiting` comes only from a dialog an extension shows.

### Cursor CLI

**It never says `waiting`.** Cursor has no event for a question it asks you, so the pane stays `running` until you answer. What it said at the end of a turn isn't shown.

### Copilot CLI

What it said at the end of a turn isn't shown. Your own hook files in `~/.copilot/hooks` aren't touched.

### Hermes

**Hermes loads no plugin until you enable it.** After integrating, run `hermes plugins enable insensical`. Until then nothing is reported. Subagents that Hermes starts itself aren't reported.

### Any other agent or script

Any agent or script can call `isc status` and `isc notify` from its own hooks.

```sh
isc status running
isc status waiting -m "Allow \`cargo publish\`?"
isc status done
isc status running --resume "mytool --continue 42"
isc notify "Build" "Finished"
```

- `--resume` says how to pick the work up again. The pane offers that command once at its prompt after the daemon has stopped, unless the program ended by itself.
- Inside a pane they need nothing more. Outside one they need `--pane`.
- A message that begins with a hyphen works: `isc status done -m "- fixed"`. In a script, `--message="$text"` keeps text and option together.

### Agents that open their helpers in tmux panes

Some agents start helpers, each in a pane of its own, by running `tmux` commands, but only inside tmux. With `tmux-shim` on, those helpers open as panes here, beside the agent, and you can move, name and zoom them like any pane.

```sh
isc config set tmux-shim true
```

Or switch on "Answer as tmux" in the settings sheet, under Terminal. It's off until you turn it on, and applies to panes started afterwards.

> [!NOTE]
> While it's on, `tmux` in a pane is `isc`, not the real tmux. If you use tmux yourself inside insensical, run it by its full path, such as `/usr/bin/tmux`, or leave the setting off. Nothing outside insensical's panes changes.

A session is a project, a window is a tab, and a pane is a pane. Targets are written as in tmux: `%5`, `@7`, `$3`, `api:0.1`, `api:logs`, `:1`.

- **Understood**: `split-window`, `new-window`, `new-session`, `respawn-pane -k`, `send-keys`, `kill-pane`, `kill-window`, `select-pane`, `select-window`, `rename-window`, `list-panes`, `list-windows`, `list-sessions`, `display-message -p`, `capture-pane -p`, `resize-pane`, `select-layout`, `has-session` and `-V`. Common flags work (`-h`, `-b`, `-l`, `-p`, `-c`, `-e`, `-d`, `-P -F`, `-n`, `-s`, `-S`, `-E`, `-Z`). Chain commands with `;`. `send-keys` types nothing, and says why, where [a command from before the daemon stopped](#after-the-daemon-has-been-stopped) waits at the prompt, as `isc send` does.
- **Formats**: the `pane_*` (`id`, `index`, `title`, `current_command`, `current_path`, `start_command`, `active`, `width`, `height`, `dead`, `dead_status` (empty if a signal ended the program)), `window_*` (`id`, `index`, `name`, `active`, `panes`, `zoomed_flag`) and `session_*` (`name`, `id`, `windows`, `attached`) names, `client_control_mode`, `version`, `#S`, `#I`, `#W`, `#P`, `#D`, `#T` and `#{?name,this,that}`.
- **Ignored**: `set-option`, `set`, `set-window-option`, `bind-key`, `unbind-key`, `source-file`, `set-hook`, `set-environment`, `start-server` and `refresh-client`. **Refused**: `kill-server` (use `isc kill-server`). Anything else is `unknown command`, exit status 1.

**Good to know**

- A pane closes when its program ends: `remain-on-exit` isn't kept.
- `respawn-pane` needs `-k` and a command. `capture-pane` needs `-p`. A session can't be attached to.
- Opening a pane in a tab you aren't looking at shows you that tab briefly; `-d` returns the keyboard.
- If your shell's start-up file replaces `PATH`, a program you start won't find `tmux`.

---

## 12. Notifications

insensical tells you when a pane needs you, so you can walk away from your agents and come back when it matters. You're told when a pane becomes `waiting`, `done` or `failed`, when a program sends a notification sequence, or when something runs `isc notify TITLE [BODY]`. With nothing attached, the daemon can run a command or post to a web address instead: see [When nobody is attached](#when-nobody-is-attached).

- Panes that wait, fail or finish together are one notification, such as `10 panes failed`. Click it to go to the first pane.
- A finish is held about 15 seconds. If you look at the pane or type in it first, you aren't told. An agent that pauses and wakes by itself isn't told of until it stops for good. A pane that waits for you is never held back.
- A pane that says the same thing again isn't told of again until it says something different or you've looked.
- What `isc notify` says, or a program's own notification, is told once, even if its pane changes state or closes straight after; if the pane also starts waiting, one notification says both. If one pane sends two within a second, you get the second.
- A notification an agent sends just as it reports a finish counts as that finish. One from `isc notify` never does.
- A finish isn't told when you've used the pane in the last minute, with it in front. A failure, `isc notify` or a program's notification there waits like any other, and goes on to your phone if you walk away without seeing it. Nothing is told for a muted pane or for the bell.
- What a [lasting rule](#lasting-rules) tells you is always told, also of the pane you're at, and using that pane doesn't end it. It goes on to your phone after 5 minutes only if you weren't using the computer when it came or since. A rule that pauses tells you the same way. A rule about an open pane is told as that pane's; any other (a project's rule, a closed pane, a pause, the time of day) is titled "Rules", and tapping it on your phone opens the page. In the window and `isc tui`, choosing it opens Settings → Rules. The web page shows it and lets you put it away, but has no Rules page.
- When an agent can't go on, a quiet line at the foot of the side says which agent, why, since when and in how many panes. Click it, or choose it from the palette, to see its panes. Choose **It works again** once it does, and the next failure is told.

**Where you're told.** With insensical in front, you get a notice inside the window and nothing on the desktop. Otherwise, or with no window open, you get a desktop notification.

**A finish** is told once, where you last used insensical: on the computer, or, if that was a phone page, only on the phone, after 5 minutes if you haven't seen it. Using the computer first tells it there instead. A server that can't show it tells no one, unless `notify-command-when` or `notify-url-when` is `always`.

**The notice in the window** sits at the foot of the sidebar, or over the window's bottom right corner when the sidebar is hidden or the tabs are along the top. It never resizes a terminal.

- It shows the state mark, `pane · project` and what the pane says. Click it to go to the pane; `×` closes it.
- A finish goes after six seconds; a wait or failure stays until you've seen the pane.
- It shows only while its pane waits, has finished or has failed. If the pane has moved on or closed, what `isc notify` said of it isn't shown in the window.
- A pane that waits or failed gets no notice while the sidebar shows it in Needs you; hide the sidebar and its notice shows over the corner.
- Three show at once; a line above them counts the rest and opens the overview.
- What the window says of no pane, such as "It could not be done", shows at the middle of the window's foot and goes after six seconds, or when you click it.

**Sound.** A pane that waits or failed makes a short sound of two rising notes. A finish makes a softer single note, if you ask for it.

| `sound` | Plays |
|---|---|
| `needs-you` (default) | Waiting and failed |
| `all` | Waiting, failed and finished |
| `off` | Nothing |

The settings sheet has a button to hear each. Linux needs `pw-play`, `paplay` or `aplay`, macOS uses `afplay`. You can't use sounds of your own.

**Turning them off.** `notifications = false` stops all of them. `notify-waiting`, `notify-failed` and `notify-done` turn off one kind each. Panes still show their state.

**A desktop notification.** Each piece of news has one, taken down once that news is over. The title is `project · pane`, cut to 120 characters; the body is what the program said, or "Waiting for you", "Done" or "Failed", cut to 600. They're sent at normal urgency, so do-not-disturb applies. Clicking one goes to the pane, restores it if it was minimized, and asks a window to come forward; with no window open, one opens on the pane. On Wayland the window may stay behind, though the pane is still selected; Hyprland brings it forward with `misc:focus_on_activate` on.

Clicking one counts as seeing it, so it doesn't go on to your phone. On Linux, closing one counts too, once one of insensical's notifications has timed out by itself. If the desktop can't show a notification, it goes to your phone at once.

**Muting a pane.** Use the `mute` command in the palette (no default key), or `isc mute [PANE] [--off]`. The pane's states still show, and a mark appears in its header.

**Muting a project.** Use "Silence this project's notifications" in the palette (`mute-project`, no default key), or `isc project mute NAME [--off]`. No pane in the project sends a notification, including panes you open later. Panes muted on their own stay muted.

Muting a pane or project, moving a pane into a muted project, or turning off a kind of notification also ends what's already been said: nothing more is told of it, even if you turn it on again. If several panes were told of together, only the muted ones' part ends.

**On Linux, a tray icon says what needs you**, with no window open too. It has an amber dot while any pane waits or failed. Its menu lists those panes, and picking one goes to it. **Quit insensical** in the menu asks first and says which panes would end. The tray needs a desktop that shows status notifier items (GNOME needs the AppIndicator extension). `tray = false`, or **Show in the tray** under **Notifications** in the settings, takes the icon away.

**On macOS**, notifications arrive even with the window closed. The system asks once whether to allow them.

- The menu bar item counts panes that wait or failed, and its menu lists them.
- The Dock icon shows the same number as a badge. If it doesn't appear, turn on **Badge application icon** for insensical in System Settings, Notifications.
- At the top of **Notifications** in the settings, a line says whether macOS lets insensical notify you and badge its Dock icon. **Open System Settings** takes you there.
- `menu-bar = false` removes the menu bar item and `dock-badge = false` the Dock number, both under **Menu bar and Dock** on Settings > General, a card only a Mac has.

### When nobody is attached

An agent on a server stops to ask you something at two in the morning, and no window is open. The daemon can still tell you, by running a command of yours or posting to a web address of yours. Both go outward only: nothing listens.

The two settings belong to the daemon, so set them on the machine the agent runs on. From another machine, put `--host NAME` before each command.

```sh
isc config set notify-command /home/you/bin/tell-me
isc config set notify-url https://ntfy.sh/a-topic-only-you-know
```

Set one or both, then try them:

```sh
isc notify --test
```

That sends one through each, whoever is attached, and prints how it went:

```
notify-command: ran, exit status: 0, in 0.3 s
notify-url: posted, HTTP 200, in 0.4 s
```

It exits with an error if either failed. `isc notify --sinks` shows what's set, how the last one to each went, and how many weren't sent.

**What gets sent** is what would have been a notification, with the same mutes, switches and gathering. For several panes the title is the count, and the pane, project and program are the first pane's.

**When.** By default, when you haven't seen the news by the time the computer's wait ends, or at once if nothing on the computer can show it. A finish goes this way only if you used a phone page last. `isc events`, a script, a program in a pane and anything attached with only the `look` right don't count as showing it. To send each one at once, as it's told on the computer:

```sh
isc config set notify-command-when always
isc config set notify-url-when always
```

**The command** is a program and its arguments, cut at the spaces, with no shell: `|`, `$VAR` and quotes mean nothing. Put anything longer in a script and name the script. What happened is in its environment:

| Variable | What it holds |
|---|---|
| `INSENSICAL_EVENT` | `waiting`, `failed` or `done` |
| `INSENSICAL_TITLE` | `project · pane`, as on a notification |
| `INSENSICAL_BODY` | What the pane says |
| `INSENSICAL_KIND` | What a wait is for, if the program said: `permission`, `question` or `auth`. Otherwise empty |
| `INSENSICAL_PANE` | The pane's number |
| `INSENSICAL_PROJECT` | The project's name |
| `INSENSICAL_MACHINE` | The name of the machine the daemon is on |
| `INSENSICAL_PROGRAM` | The program in the pane |

A title or message is whatever a program wrote, so keep it in double quotes in your script: `"$INSENSICAL_BODY"`. The rest of the environment is the daemon's, so an `isc` your script runs reaches the same daemon and, with `INSENSICAL_PANE`, acts on the pane the notification is about.

**The web address** is posted this, as JSON:

```json
{"title": "api · claude", "message": "Wants permission: Allow edit to main.rs?",
 "event": "waiting", "kind": "permission", "pane": 41, "project": "api",
 "machine": "build", "program": "claude"}
```

With `notify-url-body = "text"`, the message alone is the body and the title goes in a `Title` header. Headers of your own go in a table of the settings file, or one at a time:

```sh
isc config set notify-url-headers "Authorization: Bearer tk_yourtoken"
```

`isc config get notify-url-headers` shows each value masked, and `isc config reset notify-url-headers` takes them all out.

For a topic that needs you to sign in, give a token, or a user and password:

```sh
isc config set notify-url-token tk_yourtoken
isc config set notify-url-user me
isc config set notify-url-password "your password"
```

Other users can read a command line while it runs, so give a secret on standard input: `printf %s "$TOKEN" | isc config set --stdin notify-url-token` reads the value to the end of its input, less one final newline.

A token is sent as `Authorization: Bearer …`, a user and password as Basic. With both set, the token is used, and either replaces an `Authorization` header you wrote. `isc config get`, `isc notify --sinks` and the settings sheets show only that a secret is set (a token by its last four characters).

Neither is sent over plain `http://` to another machine, nor is an `Authorization` header you wrote: use an `https://` address. An address on this machine (`127.0.0.1`, `localhost`, `[::1]`) may be `http://`. Keep the settings file to yourself (`chmod 600`).

Only a connection with the `manage` right (every connection of your own unless you asked for fewer) sees the address and command in full. Others, such as a browser paired as a device that only looks, see `notify-url` as its scheme and host (`https://ntfy.sh`) and `notify-command` as the program's name (`tell-me`).

**ntfy.** Pick a topic nobody would guess; it's the only secret. In the settings file on the machine the agent runs on:

```toml
notify-url = "https://ntfy.sh/a-topic-only-you-know"
notify-url-body = "text"

[notify-url-headers]
Priority = "high"
Tags = "robot"
```

Subscribe to the topic in the ntfy app, then run `isc notify --test`.

**Pushover, Telegram, Slack and anything else** want a body of their own shape, so let `curl` shape it in the command. For Pushover, save this as `/home/you/bin/tell-me`, `chmod +x` it, set it as `notify-command` and run `isc notify --test`:

```sh
#!/bin/sh
exec curl -fsS --max-time 8 \
  --form-string "token=YOUR_APP_TOKEN" \
  --form-string "user=YOUR_USER_KEY" \
  --form-string "title=$INSENSICAL_TITLE" \
  --form-string "message=$INSENSICAL_BODY" \
  https://api.pushover.net/1/messages.json
```

**A desktop you're logged in to, with a daemon that can't reach it.** A daemon started over `ssh` doesn't know the desktop's session; tell `notify-send` where it is:

```sh
#!/bin/sh
export DBUS_SESSION_BUS_ADDRESS="unix:path=/run/user/$(id -u)/bus"
exec notify-send --app-name=insensical "$INSENSICAL_TITLE" "$INSENSICAL_BODY"
```

**Good to know.**

- A window left open while you're at lunch counts as you being there. Use `always` to have your phone told too.
- The command and the address each get ten seconds. The command runs in your home directory, so name it by its full path: `~` isn't expanded, and a path with a space can't be named.
- At most four are sent at once. One more is dropped and counted, and `isc notify --sinks` shows the count.
- `https` trusts the authorities built into `isc`, not your system's. For a certificate of your own making, use the command with `curl`.
- `https` needs an x86-64 processor from about 2014 or later, or an ARM one with the AES and SHA-2 extensions (a Raspberry Pi 4 lacks them). Otherwise use `curl` in the command, or plain `http`.
- To post through a proxy, start the daemon with `ALL_PROXY`, `HTTPS_PROXY` or `HTTP_PROXY` in its environment, and `NO_PROXY` for hosts to reach directly. See [The daemon's environment](#the-daemons-environment).

---
## 13. Keys

Every command has a key, and you can change any of them. `keymap = "direct"` is the default:
each command has its own chord. `keymap = "leader"` puts every command on a key you press
after a leader key. Section 19 has the full table for both.

Keys are spelled out, joined by `+`: `Ctrl+Shift+T`, `Ctrl+Alt+Left`. A key is named by what
you press, so `?` is `Shift+/`. A capital letter never means Shift: after the leader, `T` is
the `t` key and `Shift+H` is the capital.

**On macOS**, keys use your menus' signs in this order: `⌃` `⌥` `⇧` `⌘`, then the key, as in
`⇧⌘N`. Keys pressed one after another are a space apart: `⌃Space T`. The direct keys are
`⌘`-based; on Linux they're `Ctrl+Shift` with a letter.

- Closing the window or `⌘Q` doesn't quit: insensical stays in the menu bar and still tells
  you when a pane needs you. Reopen it from the menu bar item, the Dock or Spotlight.
- To quit, choose **Quit insensical** or press `⌥⌘Q`. If a pane is running or waiting, it
  asks first: `Esc` goes back, `W` closes the window and leaves the application running,
  `Enter` quits. With `menu-bar` off there's no item, and `⌘Q` quits.
- `⌘,` opens Settings. `⌘H`, `⌥⌘H` and `⌥⌘Q` don't reach a pane.
- Option types the layout's character (Option+B is `∫`), so a shell's Alt+B doesn't answer.
  `option-as-alt = true` makes Option Alt in the pane, and those characters can't be typed.
- If the system's `⌃Space` ("select the previous input source") is on, it takes the key
  before the leader can.

On Linux, closing the window quits. The `quit` command has no key; find it in the palette, or
add `"ctrl-alt-q" = "quit"` to `[keys]`.

A chord in the direct keymap doesn't reach the program in the pane. `` Ctrl+` ``,
`Ctrl+Shift+Space`, `Ctrl+Shift+I` and `Alt+1` to `Alt+9` are among them. To hand one back,
set it to `none` in `[keys]`, use the leader keymap, or lock the keys.

### Seeing every key

Press `Ctrl+Shift+/` or `Ctrl+F1`, or leader `?`, or choose "Show every key" in the palette.
A sheet lists every command and its keys, in a card for each heading.

- Commands with no key are folded at the foot of their card, under a line such as "2 without a key"; click to show them. If your own `[keys.direct]` or `[keys.leader]` table took a command's key, it isn't folded: its row says `not in your [keys.direct]`.
- Type to narrow the sheet by a command's words, heading or keys: `split`, `ctrl alt`. It searches every command, with a key or without.
- A chord you press while the sheet is open is described, not run: use this to find out how
  a key is written. Escape, Enter, "Close" or a click outside closes it.

### Locking the keys

When a program needs every key (an editor, another multiplexer, a remote desktop), press
`Ctrl+Alt+Shift+L` in either keymap, or choose "Give every key to the program, or take them
back" in the palette.

- While locked, every key goes to the program in the pane, including the window's chords, the
  leader, copy, paste and find. Only the lock key stays the window's, and it unlocks.
- The pane with the keyboard shows a "Locked" mark in its header (or over its corner when
  headers are hidden). Click it to unlock.
- The pointer works as usual. The lock is off the next time the window opens. A lock key you set in `[keys]` must be a
  single chord; one starting with the leader can't unlock.

### The leader keymap

Use it to keep the `Ctrl+Shift` chords for your programs.

```toml
keymap = "leader"
leader = "ctrl-space"   # the default
```

- The direct chords then reach the panes. Copy, paste, paste-selection, find and stop-files
  keep their chords in both keymaps.
- While the leader waits, a panel at the bottom lists every key that can follow. After about
  a second with no key, the leader goes to the program. Press it twice to send its own key;
  Escape cancels it.
- `keymap = "leader"` turns the keymap on; `leader` alone changes nothing. If the desktop
  takes `Ctrl+Space` (input method switchers do), set another `leader`.

**Repeat.** After you move a pane (`Ctrl+H` `Ctrl+J` `Ctrl+K` `Ctrl+L`), move its edge
(`H` `J` `K` `L`) or move a tab (`<` `>`), the same keys work without the leader for one
second: leader, `L`, `L`, `L`.

### Changing keys

Add a line under `[keys]` to rebind a command:

```toml
[keys]
"ctrl-shift-y" = "split-right"   # another key for a command
"leader y" = "split-right"       # after the leader, in either keymap
"alt-enter" = "zoom"
"ctrl-shift-m" = "none"          # leave this key to the program
```

- Write what you hold first (`ctrl`, `shift`, `alt`, `cmd` or `super`), joined by hyphens:
  `ctrl-shift-t`, `ctrl-alt-left`. Separate keys in a sequence with spaces; `leader` stands
  for the key `leader` is set to. On Linux `ctrl-shift-]` and `ctrl-}` are the same key, and so are `ctrl-shift-/` and `ctrl-?`.
- Your keys win over the defaults. To remove a default, set its key to `none`. Section 19 has
  the command names.
- The top bar reports a bad name or key (the rest still apply) and conflicts: one key for two
  commands (`ctrl-shift-y` and `shift-ctrl-y` are the same), a key that also starts a sequence, and the leader bound to a command.

**To see every key in one place and move any of them**, write out a whole keymap:

```toml
[keys.direct]                  # what keymap = "direct" binds
"ctrl-shift-t" = "new-tab"
"ctrl-t" = "split-right"

[keys.leader]                  # what keymap = "leader" binds: the key after the leader
t = "new-tab"
"shift-h" = "resize-left"
```

- A table lies over that keymap's defaults; set a key to `none` to take it away, and removing a line brings the default back. Each is read
  only in its own keymap; `[keys]` is read in both, on top. Copy, paste, paste-selection,
  find, stop-files and the lock key are changed in `[keys]`.
- `isc config` prints both tables in full, with unbound commands as lines to uncomment.

**Make commands of your own.** A command is a name and a list of steps under `[commands]`.
Bind it like any other; the palette lists it. A command written wrongly is left out, and the
top bar says so.

```toml
[commands]
tidy = ["minimize-others", "zoom"]
tests = [{ run = "cargo watch -x test", in = "right" }]

[commands.review]
title = "Review: lazygit over the tab"
steps = [
  { run = "lazygit", in = "float", cwd = "~/src/app" },
  "float-fill",
]

[keys]
"ctrl-alt-t" = "tests"
"leader shift-t" = "tests"
```

A step is one of three things:

- **A command's name**, in quotes: any command in section 19, such as `"split-right"`.
- **`{ run = "…" }`** runs a program in a new pane. `in` is `"tab"` (the default), `"right"`
  or `"down"` (beside the pane in front), or `"float"`. `cwd` is the starting directory (`~`
  is your home on the pane's machine). `keep = true` leaves the pane open when the program
  ends. `run = ""` runs your shell. Words split at spaces; for an argument with a space, use
  a list: `run = ["sh", "-c", "make && ./serve"]`.
- **`{ type = "…" }`** types text into the pane in front. End it with `\n` to press Enter:
  `{ type = "git status\n" }`.

Good to know:

- After a step that opens a pane, the pane in front is the new one:
  `[{ run = "", in = "right" }, { type = "npm test\n" }]` types into the new shell.
- If a step fails, or asks first (`close-tab` with something running), the rest don't run.
- A name is letters, digits and hyphens, and can't be an existing command.
- The palette and the leader's panel ("Your commands") list yours; the sheet of keys doesn't.
- `isc do NAME` runs one from a shell: see [Running things](#running-things).
- A step can't be another command of your own, and there are no conditions or loops.

**A mode makes plain keys into commands**, with no leader and no chord, for as long as it's
on. One comes ready: **resize mode**. Press the arrows or `H` `J` `K` `L` to move the edges
of the pane in front, and Escape when done.

- Turn it on with leader then `Shift+R` (in the leader keymap, and in a terminal). In the
  direct keymap, choose "Resize mode" in the palette or give `resize-mode` a key.
- While it's on, its keys aren't sent to the program, and a small sign with its name stays at
  the bottom. Escape or Enter turns it off; any other key turns it off and then does what it
  always does.

Write your own modes, or change the resize mode, under `[modes]`:

```toml
[modes.tabs]
title = "Walk the tabs"
timeout = 3
"n" = "next-tab"
"p" = "previous-tab"
"x" = "close-tab"

[keys]
"leader shift-t" = "tabs-mode"
```

- A mode's command is its name plus `-mode` (`tabs-mode`). Bind it like any other.
- Each key is one key, written as under `[keys]`, and runs one command, insensical's or your
  own. A key can't turn on another mode.
- `timeout` is the seconds without a key before the mode turns itself off; without it the
  mode stays on.
- `[modes.resize]` replaces the ready one whole: write every key you want.
- A mode's name is letters, digits and hyphens, and `NAME-mode` can't be an existing command.
  The page in a browser has no modes.

### Keys that are fixed

Questions over the window (restart, close a tab or project, clear panes, a held paste) take
`Enter` for the coloured button and `Escape` for no. `Enter` closes a kept pane whose program
has ended. The agents question also takes `N` to stop the offer. On the new project card, Tab
and Shift+Tab go round it, Up and Down mark a folder, Right goes into it and Left goes up.
When adding a machine, Up and Down mark one and `Enter` meets it. Where one of several
machines is chosen, `Alt+M` goes to the next.

Every place you type a line is a proper field. Press to put the caret there, drag to select;
in the window a double press takes a word and a triple press the line.

In lists such as the palette, Up, Down, Tab and Enter stay the list's, and Left, Right, Home and End are the field's.

- Move: `Left`, `Right`, `Home`, `End`; by word `Ctrl+Left`, `Ctrl+Right` (`Option` on a
  Mac) or `Alt+B`, `Alt+F`. On a Mac, `Cmd+Left` and `Cmd+Right` go to start and end.
- Select: `Shift` with any move; `Ctrl+A` selects all (`Cmd+A` on a Mac).
- Delete: `Backspace`, `Delete`; a word `Ctrl+Backspace`, `Ctrl+W`, `Ctrl+Delete`, `Alt+D`
  (`Option` on a Mac); to the start or end `Ctrl+U`, `Ctrl+K` (`Cmd+Backspace`,
  `Cmd+Delete` on a Mac).
- Undo, redo: `Ctrl+Z`, `Ctrl+Shift+Z` or `Ctrl+Y`. Copy, cut, paste: `Ctrl+C`, `Ctrl+X`,
  `Ctrl+V` or `Shift+Insert`.
- In a terminal (`isc tui`), fields also take `Ctrl+B`, `Ctrl+F`, `Ctrl+A`, `Ctrl+E`,
  `Alt+Left`, `Alt+Right` and `Alt+Backspace`; undo is `Ctrl+Z` or `Ctrl+/`; select all is
  `Cmd+A` or `Ctrl+Shift+A`, where your terminal sends them; paste with the terminal's own
  paste. There's no copy or cut.

A paste is always one line. A secret field, such as a token, shows dots and copies and cuts
nothing. Where one of these keys already means something, such as `Ctrl+Left` and
`Ctrl+Backspace` on a setting with a value to change or reset, it keeps that meaning, and the
field has `Alt+B`, `Alt+F` and `Ctrl+W`.

Every question over the window is a card with buttons at its foot, each naming the key that
gives the same answer. Enter gives the coloured button on the right: the accent colour when it
doesn't end anything, red when it does.

---

## 14. The command palette and the overview

The palette gets you to anything by typing a few letters. The overview shows every tab of
every project at once, so you can spot what needs you and jump to it.

### The palette

Press `Ctrl+Shift+P`, or leader `Space`. With nothing typed, it lists **Needs you**,
**Recent** (the last five commands and settings you chose), **Commands**, **Settings**,
**Projects**, **Panes** and **Themes**.

- Your own commands and each mode's command are under **Commands**.
- A command shows its keys, a setting its value, and a pane its project and what it says if
  it needs you.
- Typing narrows the list by any of your words, in any order: the start of a name ranks
  highest, then the start of a later word, then inside a word. Ties go to what you chose
  more recently. Type `pane`, `project`, `setting` or `theme` to ask for that kind.
- `Enter` runs the command, goes to the project or pane, or chooses the theme. On a setting
  it opens the settings sheet with its list open; the palette never changes a setting to a
  value you haven't seen.
- Themes listed are the built-in ones, those in your `themes` directory, and `ghostty` when
  Ghostty's configuration names a theme. Highlight one and the whole window shows it;
  `Enter` keeps it and writes `theme = "…"`, `Esc` goes back. If the settings file can't be
  read, the theme is applied but not written, and the top bar says why.

### The overview

Press `Ctrl+Shift+Space` or leader `w`, or choose "See every tab of every project at once"
in the palette. It covers the window with each project's tabs drawn small, in their layouts:
tiled panes where they sit, floating panes over them, minimized panes as a row of icons.

- A pane shows its icon, name, a border in its state's colour, the memory its programs hold
  (from a megabyte), and its screen, small and live. A pane that's waiting, done or failed
  also shows what it says, readable, so you can read an agent's question without going there.
- A project's name is followed by how many of its panes need you. A sleeping project is
  marked "asleep"; `Enter` on one of its tabs wakes it and goes there.
- It opens on the tab in front, and the pane you came from says "here". `Left` and `Right`
  step through every tab, across projects; `Up` and `Down` go to the nearest tab above or
  below. A ring marks the pane `Enter` goes to: the first that needs you, or else the one
  that had the keyboard. `Space` moves it to the next pane.

- `Enter` goes to the ringed pane; clicking a pane or a tab's title goes there. `Tab` shows
  only tabs with a pane that needs you (it says "Nothing needs you." if none do), and again
  for all. `Esc`, or a click elsewhere, closes it, changing nothing.

Looking never resizes a pane or tells its program anything. The small screens are live only
for panes in view, so a very busy pane may lag. A dropped link shows "link lost" over a
machine's panes. `isc tui` has an overview of layouts and words, with no small screens.

### Finding a file

Type a file's path into the pane without typing the path. Press `Ctrl+Shift+I` or leader `/`,
or choose "Find a file under the pane's directory and type its path" in the palette.

A list opens at the cursor with the files and directories under the focused pane's directory
(on the daemon's machine, if it's another one), each with an icon. Type a few letters, then
press `Enter` to type the path into the pane.

- The path `Enter` would type is shown dimmed at the cursor; nothing reaches the program
  until you press `Enter`, which types the path and a space. `Esc`, or a click outside,
  types nothing.
- Your letters must appear in the path in order, in any case; the nearer path wins ties.
  `Up` and `Down` choose among up to ten paths.
- `Tab` goes into the marked directory. `Shift+Tab`, or `Backspace` with nothing typed, comes
  back out. The path typed is still from the pane's directory.
- The path is relative, as in `src/main.rs`; a directory's ends in a slash. It's quoted when
  a shell would read it as more than one word, as in `'my notes/to do.md'`.
- What git ignores isn't listed inside a repository.

Directories named `target`, `node_modules` or `__pycache__` and those starting with a dot are
skipped, at most 30 000 entries are listed (nearest first), and a file whose name holds a
control or text-direction character isn't listed.

---

## 15. Settings and themes

Everything about how insensical looks and behaves lives in one file you can edit by hand or
through the settings sheet.

Settings live in `~/.config/insensical/config.toml` (`$XDG_CONFIG_HOME/insensical/config.toml`
if that's set; `INSENSICAL_CONFIG_DIR` overrides both). Without it, the defaults apply.

The window makes the file the first time it starts, if there isn't one. It explains every
setting and shows its default, but sets none: each setting line begins with `#`. Remove the
`#` to set a line, or use the settings sheet. A file that's already there is never written
over. `isc` on its own doesn't make the file; the window and `isc config set` do. `isc config`
prints a complete file with every setting, the `[tui]` table and both keymaps:

```sh
isc config > ~/.config/insensical/config.toml
```

To read or change one setting without opening the file:

```sh
isc config get font-size        # what the file gives it, or its default
isc config set font-size 13
isc config set sidebar tabs,panes
isc config reset font-size      # takes the line out, which leaves the default
```

- `set` changes that one line and keeps the rest of the file (with no file, it makes one).
  A setting shown in a comment, such as `# shell = "fish"`, is written under that comment; `reset` takes out only that line.
- A value the setting can't have is refused, and the message says what it can be.
- `colours` and `mouse`, which only `isc tui` has, are under `[tui]`.
- These work for [every setting](#settings), not for the `[keys]` tables.

**Some settings are the daemon's, and the rest are the interface's.** The daemon's are
`shell`, `agents-at-once`, `agents-deep`, `agents-from-other-machines`, `resume`, `term`,
`scrollback`, `keep-scrollback`, `tmux-shim`, `clipboard`, `notifications`, `notify-waiting`,
`notify-failed`, `notify-done`, `sound`, `long-command`, `tray`, `notify-command`,
`notify-command-when`, `notify-url`, `notify-url-when`, `notify-url-body`,
`notify-url-headers`, `notify-url-token`, `notify-url-user` and `notify-url-password`. With a
daemon on another machine, those are in the file there:

```sh
isc --host build config get scrollback      # what the file on build gives it
isc --host build config set scrollback 50   # written to the file on build
isc --host build config set theme paper     # refused: theme is this machine's
```

The daemon there makes the change, so it must be running. `isc --host build config` alone prints the same complete file as without `--host`.

An example:

```toml
theme = { light = "fjord", dark = "fjord" }   # or "ghostty", or "ghostty:Tokyo Night"
font-family = "JetBrainsMono Nerd Font"
font-size = 12
shell = "fish"
keymap = "leader"
```

The meaning and default of [every setting](#settings) are in section 19.

### Icons for your own programs

Give a program insensical doesn't know its own tile, under `[icons]`, by the name it runs
under (the one in the pane's header and in `isc ls`):

```toml
[icons]
gitu = "git"                                    # as git is shown
myagent = "claude"
deploy = { mark = "docker", colour = "#ff8800" }   # Docker's mark on a tile of your colour
```

- The value names a program that has a tile (`git`, `nvim`, `claude`, `docker`) or a mark
  (`agent`, `activity`, `remote`, `shell`, `terminal`). `colour` is `#rrggbb`; without it the
  tile keeps the named program's colour.
- A line here beats what's built in, so you can change a known program too: `node = "vite"`. A name the program reports (section 10) is tried first.

### The settings sheet

Press `Ctrl+,` (`⌘,` on macOS) or leader `,`, or choose "Settings" in the palette. You don't
type a value: you switch, pick or step it. A number steps by one, the background's opacity
by 0.05, and `long-command` (up to 3600 seconds) by five.

- **Pages are down the left**, under the search field: General, **Hub**, Interface, Terminal,
  Shortcuts, Remote Hosts, Notifications and Agents. Arrows by the page's name go back and
  forward through pages you've visited. The sheet opens on the page you last looked at; `Esc` or the X at its top right closes it.
- **A change applies at once** and is written to that setting's one line in `config.toml`.
  Type to find a setting by name or what it does.
- **To reset a setting** your file changes, press the small arrow left of its control, or
  `Ctrl+Backspace` with the pointer on its row.
- **Showing**, at the top right of Hub, Terminal, Notifications and Agents once you've named
  another computer, says which computer the page is about. Press it to pick one, or press
  `Alt+M` to step through them. A computer that can't be reached can be picked; its page says
  so and waits.

Controls: click a switch or `Enter` to flip it; click a word on a track or `Enter` to
change it; a word with `⌄` or a value with `›` opens a menu or list (type to narrow, arrows
and `Enter` choose, `Esc` leaves); buttons with `✓` tick or untick; `−` `+` or `Ctrl+Right` and
`Ctrl+Left` step a number; key caps (the leader) take the key you press with `Ctrl`, `Alt` or
`Cmd` held, `Esc` cancels. `Up` and `Down` move between rows, `Tab` and `Shift+Tab` between
controls, `Ctrl+Tab` and `Ctrl+Shift+Tab` between pages, and `Esc` closes the sheet.

The pages:

- **Hub** is for this computer's server and who can reach it: its version and protocol (a protocol that isn't this app's is a warning; `Version not known` when no hub runs or is joined, or it's older), socket path with a copy button and
  `Restart Server` (which asks first); **Connected**, every window, browser, `isc tui` and
  hub notification looking at your terminals, each with `Disconnect` (for a named device,
  `Disconnect and Remove Device` also ends its pairing); and the switch **Open in a browser
  or on your phone**, which runs `isc hub start` and `isc hub stop` and, while on, adds
  `Restart Hub`, `Open in Browser`, a sign-in link, **Reach it from anywhere on your
  tailnet** and **Notifications on your devices**. See [Reaching isc hub from another
  device](#reaching-isc-hub-from-another-device).
  - **Your devices**: each shows its icon, name and when it was last used or ends; one not used for 60 days says so in the accent colour. Press one for **Pair Again** or **Remove**; a guest has `End`. `Add a
    Device` asks for a name, what it may do (Everything, Look and type, or Only look), how
    long it stays paired and its icon, then shows a QR code and a link. See [Pairing a
    device](#pairing-a-device) and [Sharing one project or one
    terminal](#sharing-one-project-or-one-terminal).
  - **Joined machines** (on a hub) has `Remove` and `Invite a Machine`. **Join a hub** (on a
    computer that joined none) has `Join a Hub`, where you paste the invite line. See
    [Joining another machine to your hub](#joining-another-machine-to-your-hub). A computer
    that joined a hub shows **Joined to the hub at** with `Leave`, and its devices are managed
    on the hub, in Settings > Hub there: it has no browser link, Tailscale row, notifications
    row, Joined machines or Add a Device. **Guests** lists the guests it shared something with.
  - **Notifications on your devices** counts the devices that asked for them, and `Send a Test` tries each.
- **General** is the app itself: **At login**; **Updates** (version, protocol, `Check Now`,
  `Update` when a release is out, **Check for updates automatically**; see [A new version
  installed underneath](#a-new-version-installed-underneath)); on a Mac, **Keep this Mac
  awake** (`keep-awake`) and **Menu bar and Dock** (**Show in the menu bar**, **Count on the Dock icon**); and the **Settings file**, which opens when pressed (on Linux, in a new tab if your desktop opens it in a terminal program), with
  a copy button.
- **Interface** is the window around your terminals: colours (**Neutral** or **From the
  terminal theme**), font, motion, density, pane gaps and header, where the tabs are, what
  the sidebar lists, idle agents in Activity, and the window's and panes' opacity and blur.
- **Terminal** is what's inside each pane. **Appearance** is System, Light or Dark for the
  window, and for the terminals Same as the window, Light or Dark. **Dark** and **Light**
  show every theme's versions as previews; pick one to use it for that side (written as
  `theme = { light = …, dark = … }`). **All themes** also lists Ghostty's theme and your own:
  the window shows each as you move through it, `Esc` puts back the one you had, and picking one uses it for both sides. **Text**
  has the font (only fonts of one width are listed; name any other in the file), size and
  ligatures. **Behaviour** has the shell, terminal type, answering as tmux, type ahead,
  how much each pane keeps and whether it's kept when the server stops, whether programs may write the clipboard, what opens a file, the input method, and Option as Alt.
- **Remote Hosts** has a card per computer you've named, with its state and `Check`, which
  says what's wrong in plain words (state: Connected, Can't be reached, or its server can't be used). A card starts open if it's your only one, just added, or needs you; otherwise folded. Open it for `Rename`, the address (`Change`), whether
  it's careful (it asks before a paste of more than a line) and `Forget`, which changes
  nothing on that computer. A host with an older or missing insensical offers `Update There`
  or `Restart Its Server`; where a package, Homebrew or a source build owns it, the row says
  what to run there. A host with a newer insensical says to update this computer. Where `ssh`
  has a question, the row has an `Answer` button. `Add Remote Host` offers your tailnet's
  machines and the names in your ssh configuration; anything you type is given to ssh.
- **Notifications** has three cards: **Being told** (notifications at all, the tray's icon),
  **What you're told of** (a pane that waits, fails or finishes, and how long a command
  counts as long) and **Light and sound** (the glow, the sounds, each with `Play`).
  - **When you're away** is how you're told on your phone when something needs you and no
    window or terminal is open. Choose **ntfy** with a server (the free `https://ntfy.sh`
    unless you change it), a topic and, if needed, an access token; or **Another web
    address**. **Alert me only when I'm away**: off, you're told every time. `Send a Test`
    says how it went, and a quiet line says how the last alert went.
  - **More options** holds how an address is sent, a user and password, a token and a command
    to run. Secret fields show only dots. An ntfy topic also sets `notify-url-body` to `text`. `notify-url-headers` is set
    only with `isc config set`. [Every setting](#settings) behind this page is in section 19.
- **Agents** has how many agents one agent may start and how many levels deep, whether
  agents on other machines can use this computer, and each agent it knows and whether it
  reports what it's doing (it does, it doesn't, its hooks are stale because they name an `isc` that's gone, or the agent isn't on this system). `Set up` asks before adding hooks, as in [section 11](#11-agents).
- **Shortcuts** has the keymap and the leader, and buttons for the sheet of every key and for
  opening the file. The `[keys]` tables and a theme's own file aren't on the sheet.
- With more than one machine, pages that hold a server's settings say whose they are; see
  [Other machines in the window](#other-machines-in-the-window).

### When a change applies

- Saved changes apply within a second; you needn't restart. The daemon reads `shell` and `keep-scrollback` when
  the next pane starts (open panes keep their values), and `clipboard` each time a program asks.
- Changing `sidebar`, `pane-header`, `density` or `pane-gap` resizes the terminals.

### When the file is wrong

- **One unreadable line voids the whole file.** A misspelt or unknown key, a value of the
  wrong type or broken TOML shows in the top bar with its line number, and every setting
  falls back to its default until you fix it.
- A wrongly written command under `[commands]` or mode under `[modes]` is left out alone.
- A value that reads but can't be used (a font size of 500, a missing theme, a leader that
  isn't a key, a shell that isn't a program) is reported, and only that setting falls back.
- The daemon is more forgiving: it leaves only the unreadable setting at its default, and a
  broken file leaves the settings it last read. It reports what it couldn't use in a
  notification, at the end of `isc notify --sinks`, and in `isc --host NAME config get`.

### Themes

A theme is a terminal's colours: foreground, background, the sixteen named colours, and
optionally cursor and selection. The window's colours come from them, so any terminal theme
styles the whole application. Text is shifted in lightness until it's readable.

Eight themes come with insensical:

| Name | Looks like | Has |
|---|---|---|
| `fjord` | Cool blue-grey, sky-blue accent | dark and light |
| `ember` | Warm brown, amber accent | dark |
| `paper` | Warm off-white, dark ink | light |
| `tidepool` | Deep sea-green, coral | dark and light |
| `heather` | Dusk plum, heather-pink accent | dark and light |
| `lichen` | Olive green, lichen-yellow accent | dark and light |
| `lantern` | Indigo night lit by amber | dark and light |
| `quartz` | Quiet grey, a touch of rose | dark and light |

A theme with both follows the desktop: `theme = "lantern"` is dark when the desktop is dark
and light when it's light. To hold the window to one side, set `appearance = "dark"` or
`"light"`. A theme with one version, such as `ember`, stays as it is.

`terminal-appearance = "dark"` keeps the terminals, and their panes' ground, in your theme's dark version while the
window follows `appearance` (a light window with dark terminals, say); `"light"` is the other
way round, and `"interface"`, the default, has them follow the window. The window's greys, accent and state colours stay the window's side. With
`interface-style = "terminal"` the window is worked out from its own side's version.

A theme name is looked up like this:

| Name | Means |
|---|---|
| `ghostty` | The theme named in Ghostty's own configuration for the desktop's current appearance |
| `ghostty:Name` | The Ghostty theme with that name |
| anything else | `themes/NAME.toml` beside the settings file, then the themes that come with insensical |

- Without Ghostty installed, `ghostty` and `ghostty:…` are errors. Only its theme is used,
  not its font, font size, font style, padding, opacity, blur, cursor style or `command`.
- The terminals' colours always come from the theme. The window around them is grey unless you set `interface-style = "terminal"`. A program's tile is always in its own colours.

### A neutral interface

By default the window around the terminals is grey: near-black on a dark desktop, near-white
on a light one, so the colour is the terminals'. `interface-style = "terminal"` (From the
terminal theme in the settings) works the window out from the theme instead, so a warm theme
gives a warm sidebar. `isc tui` is the other way round: it's in the theme's colours unless
you write `interface-style = "insensical"`.

- In grey, the sidebar, tabs, headers, borders and sheets are grey; the theme's accent, the
  state colours and the terminals stay as they are. A theme file's `[interface]` surfaces
  aren't used; its `accent`, `running`, `waiting`, `done` and `failed` are.

### A see-through window

By default your desktop shows through the window, blurred: a little through the sidebar, and
between the panes. The panes themselves are solid. Two settings set how much shows through,
each from `0.2` to `1` (20% to 100% on Settings > Interface):

```toml
interface-opacity = 0.7     # the sidebar
background-opacity = 1      # each pane; 1 is the theme's background, solid
background-blur = true
```

- `interface-opacity` sets the sidebar. The words beside the panes keep a ground thick enough to read on, whatever you set. A light sidebar is never thinner than 0.88, since
  thinner light glass turns grey over a dark wallpaper.
- `background-opacity` sets the panes only. Text, cells a program coloured, tiles, borders and
  floating or zoomed panes stay solid.
- Left out, the panes are solid, and the sidebar is 0.9 with `background-blur` on and solid
  with it off, since see-through over a sharp desktop is hard to read. What you set is used either way.
- While a dialog, the palette, the settings or the overview is open, the window under it is dimmed and keeps the opacities you set.
- `background-blur` asks the desktop to blur what shows through, as strongly as your desktop blurs. It's one request for the whole window, so it can't differ between the sidebar and the panes. On
  Hyprland and other compositors that blur by their own rules, turn blur on for the window
  there (the class and title are both `insensical`). On a desktop that doesn't blur, turn it
  off.
- A waiting pane's glow is left out on a pane thinner than the default: it's too thin to hide it.
- With no compositor there's nothing to show through, and the window is drawn over black.
- Both apply as you save. Text over a busy picture is harder to read.

### A theme file

Put your own theme in `~/.config/insensical/themes/<name>.toml`:

```toml
name = "Fjord"

[terminal]
foreground = "#d0d4dc"
background = "#101216"
cursor = "#d0d4dc"        # optional: the foreground if left out
selection = "#3aaceb"     # optional: the accent if left out
palette = [               # the sixteen named colours: eight normal, then eight bright
    "#1b1e25", "#f0706a", "#7fd18b", "#f0b35a", "#6fa8ff", "#c58fe8", "#7fd1c7", "#c5cad3",
    "#4c5464", "#ff8f8a", "#9be3a5", "#ffc978", "#93beff", "#d9aef5", "#9fe6dc", "#eef1f6",
]
```

Light or dark is worked out from the background, unless `appearance = "light"` or `"dark"` at
the top of the file sets it.

One file can hold a theme for both. Write each side under `dark` and `light`, and the
desktop's appearance picks:

```toml
name = "Mine"

[dark.terminal]
foreground = "#d0d4dc"
background = "#101216"
palette = [ … ]

[light.terminal]
foreground = "#2b2a27"
background = "#f6f3ec"
palette = [ … ]

[light.interface]         # optional, as [interface] is
accent = "#1f7a78"
```

- A file has either `[terminal]`, or both `[dark.terminal]` and `[light.terminal]`; it needs
  `foreground`, `background` and `palette` (exactly sixteen colours). One side alone, or mixing the two forms, is an error. You can leave out `name` (it's called "unnamed"), `appearance`, `cursor`, `selection` and all of `[interface]`.
- A colour is six hexadecimal digits, with or without the `#`. Shorter forms such as `#fff` and colour names are errors.
- An unknown key is an error. If a theme file can't be read, the top bar names it and the
  default theme is used.

To set any interface colour yourself instead of having it derived:

```toml
[interface]
canvas = "#0a0b0e"       # behind and between panes
raised = "#171a20"       # under the pointer
selected = "#1e222b"     # the current tab, project or pane in a list
border = "#242933"
text = "#d0d4dc"
text-muted = "#767f90"
text-faint = "#4c5464"
accent = "#3aaceb"       # the focused pane, the current item
running = "#6fa8ff"      # pane states
waiting = "#f0b35a"
done = "#7fd18b"
failed = "#f0706a"
```

What you leave out comes from the theme: the canvas is the background a step darker, muted
and faint text sit between the foreground and the canvas, the accent is the palette's blue,
and the state colours are its blue (cyan if the accent took the blue), yellow, green and red.
Text that wouldn't stand out enough is shifted in lightness until it does, colours you set included.

---
## 16. The command line, `isc`

`isc` is the daemon and its command line in one binary. Anything you do in the window you
can do from a shell, and scripts can wait for a pane or follow events. Section 19 lists
every command.

### Naming things

- A pane is its number from `isc ls` (`3` or `pane:3`), or the name you gave it with
  `isc rename` or `--name`. Tabs work the same way (`7`, `tab:7` or a name). Names ignore
  case, and a number is always a number.
- A name can't be only digits or start with `pane:`, `tab:` or `project:` in any case. The window,
  `isc` and the page refuse it and say why. A saved layout that has one still opens: reach
  it by number, or rename it. A project named after its folder, such as `2024`, is still
  made; reach it by number.
- A project is its name or number. If two things share a name, the command fails and lists
  them with their numbers. See [Projects](#projects).
- A layout command with no pane acts on the pane it runs in (`$INSENSICAL_PANE`), or
  outside a pane, the one with the keyboard. `isc status` and `isc notify` outside a pane
  need `--pane`. Every command takes `--socket PATH` in place of `$INSENSICAL_SOCKET`.
- `isc --help` and `isc COMMAND --help` describe the commands. `isc --version` prints the
  version of `isc` only, with the commit if you built from source: `isc 0.7.0+bcb3964c`.

### Which commands start the daemon

These start it if it isn't running: commands that open or change something (`run`,
`split`, `tab`, `project`, `agent start`, `close`, `rename`), `isc daemon start`,
`isc status explain`, `isc notify --test`, `isc notify --sinks` and `isc restart-server`.

These never start it: `ls`, `wait`, `capture`, `history`, `events`, `usage`, `clients`,
`send`, `key`, `ask`, `api` with a request that isn't one, `daemon stop`, `logs`,
`kill-server`, `version`, `status` with a state, `notify` with a title, `integrate`,
`shell-integration`, `config`, `completions`, `host` and the agents' hooks. With `--host`,
the same holds on the other machine.

The daemon and `isc hub` log short, general lines: a pane's number, never what it showed,
a command, a file, a key, a code or an address. Where the log goes depends on what started
it:

| Started by | Where it goes |
|---|---|
| `isc daemon` or `isc hub` | Where you ran it |
| The window | Whatever started the window. Run `insensical` in a terminal to read it. Mistakes in the settings file show here and in the settings sheet |
| The user unit | `journalctl --user -u insensical` (`insensical-hub` for the hub) |
| On demand, by a window or command | `daemon.log` in the state directory |
| `isc hub start`, or the window | `hub.log` in the state directory, or on a Mac `~/Library/Logs/insensical/hub.log` |

Each line in `daemon.log` and `hub.log` starts with its UTC date and time. At 1 MiB a file
becomes `.old`, replacing the older one, so the pair stays near 2 MiB. Other users can't
read them.

`isc logs` reads them wherever they went: the last 200 lines, oldest first (`-n N` changes
that), and the `.old` file too when the new one is short. `--hub` reads the hub's log.
`--follow` goes on until you stop it, across a turn-over, and says on standard error where
it reads from. Where a unit started the daemon or hub, it runs `journalctl --user -u` for
you. It never starts a daemon; with nothing written yet it says so and succeeds. `--host`
is refused: run it on that machine.

### Listing

`isc ls` shows your projects, tabs and panes, and marks the current project, tab and
focused pane with `*`.

- A project's line has its number, name and root, and `asleep` while it sleeps.
- A tab's line has its number, its name if it has one, and `zoomed` while a pane fills it.
- A pane's line has its number, state, program, directory (`~` for home), name or title,
  and what its state is about, each after two spaces. Empty parts are left out.
- Plain `isc ls` ends with a line for each thing that has stopped a whole agent, as under
  Needs you: `Claude Code: usage limit since 15:04 (resets 3:45pm), 3 panes`. It's left
  out when nothing has, in a pane, for an agent or a guest, and with `--json`.

A pane's line can also show `floating` or `minimized`; what a waiting pane waits for and
how long (`wants permission, 2h`); the name a program gives itself, in brackets; how many
things it reports; `opened by pane:N`; and `keeps agents out`. If an update was installed
under the running daemon, `isc ls` says so on standard error.

```text
* project:5  api  /home/you/code/api
    tab:4  zoomed
      * pane:3  waiting  node  ~/code/api  Refactor the auth middleware  Allow the edit to session.rs?  wants permission, 2h  (claude-code)
        pane:6  idle  nvim  ~/code/api  src/session.rs  opened by pane:3
  * tab:8  servers
      * pane:10  idle  fish  ~/code/api  floating
        pane:7  waiting  cargo  ~/code/api  minimized
  project:9  web  /home/you/code/web  asleep
      tab:12
        pane:11  idle  fish  ~/code/web
```

These options narrow the list. A pane must fit all you give. The command exits 1 when none
fits; with `--json` it still prints the object, with `"panes":[]`.

| Option | Lists |
|---|---|
| `--program NAME` | Panes running that program, by process name (`psql`) or reported name (`claude-code`), in any case |
| `--state STATE` | Panes in that state: `idle`, `running`, `waiting`, `done` or `failed`. Name several (`--state waiting,failed`, or repeat the option) for any of them. `isc ls --state waiting` is everything waiting for you |
| `--opened` | Panes opened by the pane `isc` runs in |
| `--here` | Panes of the tab the pane `isc` runs in |

`isc ls --json` is for scripts: one object with flat lists of projects, tabs and panes,
joined by number, in layout order. Empty or unknown fields are left out. With a filter it
lists the matching panes and the projects and tabs that hold them. `isc api '"State"'`
gives the whole state.

```json
{"cursor":"k3f9.4900","at":1764424932000,"focused":3,
 "projects":[{"project":5,"name":"api","root":"/home/you/code/api","tabs":[4],"active_tab":4}],
 "tabs":[{"tab":4,"project":5,"panes":[3,6],"focused":3}],
 "panes":[{"pane":3,"tab":4,"project":5,"title":"Refactor the auth middleware","cwd":"/home/you/code/api","program":"node","state":"waiting","kind":"permission","note":"Allow the edit to session.rs?","app":"claude-code","since":1764424920000,"cols":120,"rows":40}]}
```

| Field | Is |
|---|---|
| `cursor` | Where the listing was taken in the events. `isc events --after CURSOR` goes on from there, missing nothing. Left out when the daemon keeps no events or your connection can't watch them |
| `at` | The daemon's clock now, in milliseconds since 1970 |
| `focused` | The pane with the keyboard |
| project | `project`, `name`, `root`, `tabs`, `active_tab`, and `asleep`, `muted` when true |
| tab | `tab`, `project`, `name`, `panes`, `focused`, and `zoomed` when true |
| pane | `pane`, `tab`, `project`, `name`, `title`, `cwd`, `program`, `command`, `state`, `kind`, `question`, `note`, `app`, `agent`, `progress`, `since`, `running`, `running_since`, `tasks`, `opener`, `cols`, `rows`, `exit` as `{"code":N}`, and `floating`, `minimized`, `muted`, `protected`, `offered` when true |

- `since` is when the pane came into its state (milliseconds since 1970, daemon clock), so
  the newest `failed` pane has the greatest `since`.
- `kind` is what a waiting pane needs: `permission`, `question` or `auth`.
- `running` is a command that has run a while at a shell that marks its commands;
  `running_since` is when it began.
- `tasks` lists what a program says it's doing, each with `id`, `title`, `state`, `kind`,
  `progress` and `note`.
- Text a program wrote (`title`, `note`, `program`, `app`, `agent`, `running`, `tasks`) has
  terminal control codes removed and is cut to 200 characters.
- A pane that keeps agents out has no `title`, `note`, `app`, `running`, `tasks`,
  `question` or `command` for a program in another pane.

`isc usage`, `isc clients` and `isc api` take `--json` too, and `isc integrate --status`
always prints JSON. These also print one object with `--json`:

| Command | Fields, with `pane` in each |
|---|---|
| `isc ask`, `isc capture` (not with `--vt`) | `output`; `left_out`, the earlier lines left out; `since`, the token `--since` takes; `notes`, what else the closing line says; and for `ask`, `exit_code` when known, or `timed_out` |
| `isc agent wait`, and `tell` and `answer` with `--wait` | `state`, then `question`, or `reply` with `left_out` and `not_kept` (the first bytes the daemon didn't keep); or `timed_out` |
| `isc agent reply` | `reply`, `left_out` and `not_kept` |
| `isc agent tell`, `isc agent answer` | `said`, what the text form says; for `answer`, the `state` the agent moved to |
| `isc upload`, `isc status explain`, `isc close --opened` | `paths`; `why`; `left_open` when a pane stayed open |

### Running things

`isc run` opens a command in a new pane, or your shell if you give none, and prints
`pane:N`.

```sh
isc run [--cwd DIR] [--keep] [--name NAME | --reuse NAME] [--front | --background] [--wait[=FOR]] [--timeout SECONDS] [--tail N] [--grep PATTERN [--context N]] [--json] [WHERE] [-- COMMAND…]
```

- The new pane takes the keyboard and comes to the front, unless the pane you run it in
  has an agent in it. Then your keyboard stays put, so an agent never moves you as you
  type. `--front` takes the keyboard even from an agent's pane; `--background` leaves it
  even from yours. Both together is a usage error (exit 2). This holds for `run`, `split`,
  `project new`, `project open` and `isc do`; `agent start` leaves the keyboard unless
  `--front`. Outside a pane, for a pane that's gone, on another machine's daemon, or where
  `isc` can't tell, the keyboard moves as usual. An agent that has only just started or
  ended counts as the daemon last heard of it.
- The working directory is the one you run `isc` in. Give one place, as `WHERE` in
  [every isc command](#isc-commands). With `--split`, `--beside` names the pane when it
  isn't the one `isc` runs in or the focused one.
- `--keep` leaves the pane open when the command ends. Press Enter in it, or run
  `isc close`, to close it.
- `--reuse NAME` runs the command again in the pane called `NAME`:
  - If its program has ended (a pane you kept), the command starts in a new pane of that
    name, in the same place if it floated (otherwise where `run` would put it), and the old
    pane closes. If the command can't
    start, the old pane stays, with what it printed.
  - If it's asleep with its project, nothing starts and you're told how to wake it (exit 1).
  - If it still runs, nothing starts: its number is printed with a note on standard error.
    With `--json`, `"reused":true` and a `cursor` from now are added, and there's no note.
  - If no pane has the name, it acts as `--name NAME`. If several do, nothing happens
    (exit 3).
  - `--reuse` with `--name` is a usage error. With `--wait` on a pane that still runs it
    exits 4: use `isc wait PANE`.
  - A pane that keeps agents out is left alone by an agent.

`isc run` and `isc split` share these options:

| Option | Does |
|---|---|
| `--wait` | Prints the pane at once, waits for the command to end, then prints the end of its output (up to 4 KB of whole lines) and a last line with its status (`exit 7`, or `exit 7, 1980 earlier lines left out`). It exits with that status, or 128 plus the signal number if a signal ended it (`exit 137` for `kill -9`), so `isc run --wait -- make test && echo passed` works. The pane closes afterwards unless you add `--keep`. Ctrl+C exits with 130 and leaves the pane open |
| `--wait=FOR` | Waits for something else, as `isc wait` does, and prints what it prints. `FOR` is `exit` (same as `--wait`), `address` (a server shows where it listens), `output=PATTERN` (a line matches) or `quiet=SECONDS` (nothing printed for that long). Nothing printed before the wait begins is missed, and the pane stays open even after its program ends. If the program ends first, it fails with 1 and says how, and the pane closes unless you add `--keep`. A bad `FOR` or pattern exits with 2 and opens nothing |
| `--timeout SECONDS` | With `--wait`, gives up after that long: the pane stays open, the last lines are printed and `isc` exits with 124 |
| `--grep PATTERN` | With `--wait`, searches all the output the pane holds with a regular expression, not only its end. The first matches that fit in 4 KB are printed, and the last line counts the rest (`exit 1, 340 later lines left out`, or `no line matches`). `--context N` adds `N` lines around each match; `--tail N` keeps the last `N` lines. A line the pane's width broke in two is two lines |
| `--json` | Prints `{"pane":12,"tab":7,"project":3,"cursor":"k3f9aqx2m7bd.4900"}` at once, in place of `pane:N`. The `cursor` is just after the pane opened, so `isc events --after CURSOR --pane 12 --kind pane.exited --count 1 --json` gives its end even if the command ended before you asked. It's left out where the daemon keeps no events or this connection can't watch them. With `--wait` a second line follows when the wait ends: the same four fields plus `exit_code`, `output`, and `left_out` (earlier) and `left_out_after` (later) when lines were left out; `address` for `address`, `line` for `output=`, `quiet` for `quiet=`; `timed_out` and the end of the output when time ran out. After Ctrl+C only the first line is printed. `isc`'s own exit code is then 0 if the wait ended as asked, whatever the command's status, which is `exit_code` |

A pane you open from inside another pane remembers it as its opener. `isc close --opened`,
run in that pane, closes every pane it opened and every pane those opened, so an agent can
tidy up without touching yours. A pane you've typed into or focused stays, with what it
opened, and the command says `pane:9 left open: the user is using it`. `isc close --opened 3`
does the same for pane 3.

`isc do NAME` runs a command by name: one of your own from `[commands]` in the settings
file on this machine (see [Changing keys](#changing-keys)), or one of the commands in
section 19.

```sh
isc do tests            # your own
isc do split-right      # one that exists already
isc --host build do tests
```

- It prints each new pane as `pane:N`, one per line. With `--json` it prints one object:
  `panes`, `tabs` and `projects` (ids of what it opened, empty if nothing) and a `cursor`
  from just before it began, for `isc events --after`.
- Steps run in order on the daemon the command is for. If one fails, `isc do` stops, says
  which step, and exits with an error. What earlier steps opened stays open and is printed.
- A command only an interface can do, such as `palette` or `copy`, is refused, and so is a
  list at the step that holds one.
- A step that would end something running, such as `close-tab`, is refused unless you say
  `--yes`.

### Typing into a pane and reading it

| Command | Does |
|---|---|
| `isc send PANE TEXT [--enter]` | Types text; a pane that isn't there is an error. `--enter` presses Enter in the same request, so a pane that refuses gets neither. Text that already ends in a line end gets the Enter too. To message an agent use `isc agent tell`: an agent may treat text and Enter that arrive together as a paste. If TEXT starts with one of `isc`'s own options (`--host`, `--rights`, `--socket`), put `--` first: `isc send 3 -- --host`. The same goes for a title given to `isc notify`, which also has `--test`, `--sinks` and `--pane`. It's refused in the cases where `isc ask` types nothing, namely where [a command from before the daemon stopped](#after-the-daemon-has-been-stopped) waits at the prompt, or keys typed in an earlier program may still be on the line |
| `isc key PANE KEY…` | Presses keys by name, in order: `isc key 3 escape : w q enter`. It checks every key first: a bad one stops it with exit 2 and nothing is pressed. A pane that isn't there is an error. Write keys as in `[keys]`: `ctrl-c`, `enter`, `escape`, `shift-tab`, `space`, `a`, with `ctrl`, `shift`, `alt`, `cmd` or `super` held |

`isc upload`, `isc ask`, `isc capture` and `isc history` are in [every isc
command](#isc-commands).

**Uploading.** `isc upload PANE FILE…` sends files to the pane's machine and types each
path at the cursor with a space after it, as if you'd dragged the file in. It presses
nothing else. It prints where each file went: `.insensical-uploads` in the pane's
directory, made on first use with a `.gitignore` that keeps it out of git. Files are
limited to 50 MB, and a file keeps its name without replacing another. Where [a command
from before the daemon stopped](#after-the-daemon-has-been-stopped) waits at the prompt,
the file is kept, its path isn't typed, and `isc upload` says so. A file you drop or paste
is always typed.

**Asking.** `isc ask PANE LINE` types a line and waits. What it waits for depends on the
pane:

- At a shell that marks its commands (from its first prompt on), it waits until the command
  ends, prints the end of the output with a closing line as `isc capture --last` does, and
  exits with the command's status: `isc ask build 'make test'`. If the pane no longer holds
  the start of the output, the last 4 KB print under a line saying the start is cut, and the
  status is still given.
- Anywhere else, such as a database prompt or a shell that marks nothing, it waits until the
  pane has printed nothing for a second (`--quiet SECONDS` changes that) and prints what
  came after the line: at most 4 KB with the end kept, and a closing line with a `--since`
  token. `isc ask psql '\dt'`. An answer that pauses longer is cut short. If nothing was
  printed, the closing line says so.

The exit code is the command's own status where one is known, as [the table of exit
codes](#isc-commands) says. At a shell that marks its commands, 0 means the command
succeeded. At any other program, 0 only means the line was typed and the pane went quiet;
the closing line says "no status is known". With 1, nothing was typed and `isc` says why,
or the closing line says it's the command's own status, or why none is known. With 3, 4 or
124 the closing line says whose status it is. With 124 and no closing line, `--timeout` ran
out and the command may still be running.

If the connection to the daemon is lost while `isc ask` waits, it exits with 1 and says the
line may have been typed and may still be running. Look at the pane; it doesn't send the
line again.

No status is known, and `isc ask` exits with 1, at a shell that doesn't mark its commands.
Turn on [shell integration](#commands-that-fail-and-short-commands). The same goes for what
you run from that shell, unless it takes keys one at a time, as most database prompts do:
your line may be read by that command, or run after it. `isc ask` can't see a shell through
`ssh`, `docker exec`, `script` or `tmux`; one that marks nothing counts as any other
program.

At a shell that marks its commands, no status is known when:

- you reach the shell through `ssh`, `docker exec` or `script`. Run your command through
  it instead: `isc ask build 'ssh server make test'`
- your command was stopped (Ctrl-Z in fish), or ended its shell (`exit` in a nested shell,
  or a function that runs `exec fish`). End or resume it with `fg`
- in bash, something ran before insensical's hook, or changed `PROMPT_COMMAND` after the
  first prompt. Put the line last in `~/.bashrc` and open a new shell
- the line started no command, someone else typed first, or its end can't be told from
  another command's or from something entered before the last Ctrl-C (fish)
- a slow prompt got in the way. If it's safe to run twice, ask again
- the shell gave no status, has no line editor, or waits for a key, as for `read -n1`
- you used `--anyway` where `isc ask` would otherwise have typed nothing.

A command that prints an end mark itself (from a log, say) and then waits at bash's
`read -e`, zsh's `vared` or fish's `read` can fool `isc ask` into the wrong status, even 0.
So can a bash command that puts a self-removing hook first in `PROMPT_COMMAND`. Use
`--timeout` for a line that removes insensical's hook from `PROMPT_COMMAND`, or has `exec`
start `dash`: `isc ask` may never see it end.

`isc ask` types nothing, after waiting up to 3 seconds if that may help, when:

- **A command is running**, even a silent one, at a shell that marks its commands. It says
  which, and how to wait for it or stop it. That includes a database or `ssh` you started
  from that shell, until a shell inside it marks a prompt: use `--anyway` there. It prints
  the answer but exits with 1. That includes a command that asks you something with fish's
  `read`. If you typed a function that runs `exec fish` yourself, run any other command
  there before `isc ask`.
- **Something typed earlier may still be waiting**: half a line, keys typed while a command
  ran, or keys left over from an editor, a database prompt or a hidden password. Look first
  with `isc capture PANE --screen`; `isc key PANE ctrl-c` loses anything half typed. Where
  nothing marks commands, only half a line is noticed. In fish, Enter on an empty prompt
  also counts until Ctrl-C.
- **The text has a line end, a tab or another control character** and is for such a shell.
  Join commands with `&&` or `;`.
- **The shell isn't ready**: it's still drawing its prompt, waits in its own `read`, a
  full-screen program is up, or it has no line editor (`bash --noediting`). A pane's own
  bash, zsh or fish not yet seen at its prompt counts too, as in `isc run -- bash` (not
  `bash -c` or a script).
- **The program is printing**, where nothing marks commands.
- **A command from before the daemon stopped waits** at the prompt: see [After the daemon
  has been stopped](#after-the-daemon-has-been-stopped).

`--anyway` types in every case but the last.

**Capturing.** `isc capture PANE` prints at most 4 KB, the end kept. Control characters
print as escapes like `\u{1b}`; trailing spaces and empty lines are left out. It always
ends with a line starting `--`: how many earlier lines were left out, if any, and a token
to read on from: `-- 1980 earlier lines left out; --since 3fa2c1d0`.

| Option | Prints |
|---|---|
| `--all` | All of it |
| `--screen` | Only what's in view |
| `--tail N` | Only the last `N` lines |
| `--skip N` | Skips the newest `N` lines and reads what's above, so you can read backwards. Takes `--tail`, `--grep` (searching what's above) and `--all`, not `--screen`, `--last` or `--since`. Skipping more lines than the pane holds prints only the closing line |
| `--last [N]` | Only what the latest command printed, without its prompt. The closing line says how it ended (`exit 1`, or `running`). `--last 2` is the one before. It goes by the marks your shell writes around each command (see [Commands that fail, and short commands](#commands-that-fail-and-short-commands)) and says so when the shell writes none. The last 20 commands' output is held; `--last 21` says it's gone |
| `--grep PATTERN` | Only lines matching a regular expression, searched in everything the pane holds (with `--last`, all the command printed). The first matches that fit in 4 KB are printed, and the closing line counts the rest (`340 later lines left out`). `--context N` adds `N` lines around each; touching contexts print once. With no match it prints only the closing line and exits with 1. A pane keeps only as much history as the `scrollback` setting allows. A kept pane whose command has ended is read the same way |
| `--since TOKEN` | Only what came after the read whose closing line gave the token, so rereading a log prints nothing twice. A pane keeps its last 8 reads; if the place is gone, all of it is printed and the closing line says so |
| `--vt` | All of it with colours and styles as escape sequences. Takes no other option |

Options combine: `isc capture 4 --last --grep error --context 2`. `--since` can't be used
with `--last` or `--screen`.

**What was run in a pane.** `isc history PANE` prints the commands run there, newest last:
start time, how long it ran, how it ended (`exit 1`, or `running`), the directory, and
what was typed.

```text
14:02:11  1.2s  exit 0  ~/code/api  cargo fmt
14:02:20  38s  exit 101  ~/code/api  cargo test
14:03:05  4m12s  running  ~/code/api  npm run dev
```

It prints at most 4 KB, the newest kept, then a line saying how many earlier ones were left
out. `--all` prints all of the last 100. `--json` prints them with times in milliseconds
since 1970.

### Waiting

```sh
isc wait PANE [--until STATE]… [--timeout SECONDS]
isc wait PANE PANE… --any|--all [--until STATE]… [--timeout SECONDS] [--json]
```

- It waits for the states named in [every isc command](#isc-commands) and prints which one
  it reached. It exits with 124 when time runs out. The time can be a fraction of a second;
  `inf` is refused.
- Given several panes, pick `--any` (ends when one is done) or `--all` (ends when every one
  is), not both. It prints each pane's result as `pane:4  failed  exit 2`: the state, and
  the program's status where known. A pane given twice counts once. With `--json` it prints
  `{"panes":[{"pane":4,"state":"failed","finished":true,"code":0,"exit_code":2}],"timed_out":false}`;
  `code` is what a wait for that pane alone would exit with.
  - `--all` exits with 0 when every code is 0, otherwise with the first non-zero in the
    order given. `--any` exits with the code of the first to finish. On timeout it prints
    what finished and exits with 124.
  - Only `--until`, `--timeout` and `--json` go with several panes. `--output`, `--prompt`,
    `--quiet` and `--address` wait for one pane and exit with 2 if given several.
- A pane that has closed counts as `closed`. A number no pane can have had, such as one not
  given yet or a tab's, fails with "no such pane". Panes, tabs, projects and connections
  share one run of numbers, so a gone tab, project or connection also counts as a closed
  pane.

```sh
pane=$(isc run -- claude -p "fix the failing test")
isc wait "${pane#pane:}" --timeout 1800 && isc capture "${pane#pane:}" | tail -20
```

Or wait for one specific thing. Give one of these, and not `--until`. Each exits with 124
on timeout. If the pane closes first, each ends at once with status 1 and says which pane
closed and its last lines; what was printed just before it closed still counts. If the
server stops or moves to a new version, they say the daemon went away.

| Option | Waits for |
|---|---|
| `--output PATTERN` | A line on the screen or in the history that matches a regular expression, and prints it. It succeeds at once if the line was printed before you asked. A line the pane's width broke in two is two lines, so wait for a shorter piece. Colours don't matter |
| `--prompt` | The command running at the shell to end, by your shell's marks. It prints the end of the output and a closing line as `isc capture --last` does, and exits with the command's status. With nothing running, it does that at once for the last command. A shell that writes no marks is an error |
| `--quiet SECONDS` | The pane to print nothing for that long |
| `--address` | The pane to show an address on this machine with a port (`localhost:5173`, `127.0.0.1:8000`, `0.0.0.0:3000`, `[::1]:4000`). It prints the last one shown, as `http://localhost:5173/`. One printed before you asked counts, but not one printed before the program was restarted (`isc restart`). At a shell that marks its commands, only what the running command printed counts, so a stopped server's address never does. With none running, it waits for the next. If the program or that command ends without showing one, it fails at once and says how it ended, with the last lines, even in a pane kept with `--keep` |

To restart a server, run it from a shell that marks its commands (see [Commands that fail,
and short commands](#commands-that-fail-and-short-commands)). Press Ctrl+C, use `--prompt`
to wait until it has stopped (its old address still counts meanwhile), run it again, then
use `--address`. In a shell that has marked no command since it started, or since the
server moved to a new version, any address shown counts.

```sh
pane=$(isc run -- npm run dev)
isc wait "${pane#pane:}" --output "ready in" --timeout 60 && xdg-open http://localhost:5173
```

**Agents.** These start an agent and wait for it. See section 11.

```sh
isc agent start claude|codex|gemini TASK [--split right|down] [--front | --background] [--cwd DIR] [--name NAME] [--json] [--wait [--timeout SECONDS]]
isc agent start claude|codex|gemini QUESTION --quiet [--cwd DIR] [--timeout SECONDS]
isc agent wait PANE [--timeout SECONDS] [--all]
isc agent reply PANE [--all]
isc agent tell PANE MESSAGE [--wait [--timeout SECONDS]]
isc agent answer PANE yes|no|TEXT [--if-question N] [--wait [--timeout SECONDS]]
```

- `start` opens the agent in a new tab, or beside your pane with `--split`, with TASK as
  its first prompt, and prints `pane:N`. The keyboard stays put unless you give `--front`.
  It refuses an agent whose hooks aren't set up, and a `--name` an open agent pane has.
- `start --quiet` runs the agent's one-question mode on this machine, with no pane, prints
  only the answer and exits with the agent's status.
- `wait` waits until the agent's turn ends, then prints `done` or `failed` with its reply,
  or `waiting` with its question. It waits 30 minutes unless you give `--timeout`, then
  exits with 124. It fails sooner, saying why, if the agent's hooks say nothing 30 seconds
  after it starts.
- `answer` takes `yes`, `no` or text. Text goes in after the "no", as the next prompt. With
  `--if-question N` it answers only the question with that number (from `question` in
  `isc events` and `isc ls --json`). Each question gets a new number, even one in the same
  words, and can be answered once. If the agent has asked another by now, nothing is typed
  and you're told: read the new question first. An agent may show a prompt a moment before
  it reports it, and insensical can't know of it until then. If it asks something new
  before text is typed, the text isn't, and you're told.
- With `--wait`, `start`, `tell` and `answer` print what `wait` prints, for one turn: the
  one your task or message begins, or for `yes` and `no` the rest of the turn that asked.
  If that turn asks something, answer with `isc agent answer PANE yes --wait`.
  - `start --json` prints `{"pane":12,"tab":7,"project":3,"cursor":"k3f9aqx2m7bd.4900"}`,
    as `isc run --json` does. With `--wait` the end is a second line: `pane`, `state`, and
    `reply` with `left_out`, or `question`, or `timed_out`.
  - A message sent while the agent works waits for its own turn. Messages that wait together
    begin one turn, whose reply answers them all.
  - It waits 30 minutes unless you give `--timeout`, then exits with 124. The last line
    says whether the message was typed or had to wait. The message stays, as it does after
    Ctrl-C. After that, `isc agent wait` waits for whichever turn the agent is in, which can
    be the one before your message's.
  - If it can't tell which turn is yours, it says why and exits with 1: you typed in the
    pane meanwhile, the agent took another turn first (one it begins by itself when
    background work finishes, or that of an agent it runs inside its own), its version
    doesn't name turns, or the daemon was replaced. `isc agent reply` still prints the last
    reply.
  - If the agent or its pane goes first, it exits with 1. Some agents don't say when you
    stop a turn by hand; it then waits until another turn ends or time runs out. A command the agent runs itself,
    such as `/clear`, begins no turn.
  - It works with Claude Code, Codex and Gemini CLI; other agents are refused before
    anything is sent.
- `reply` and `wait` cut a reply to its last 4 KB, with a closing line counting what was
  left out, unless you say `--all`.
- Without `--wait`, `answer` prints the state the agent moved to, and fails if it still asks
  10 seconds later.
- All of them take `--host`, except `--quiet`.

### Any request, as JSON

Everything the window does is a request to the daemon, and `isc api` sends one. Use it for
what the commands don't cover.

```sh
isc api '"State"'                                  # the whole state, as the daemon keeps it
isc api '{"Mute":{"pane":3,"on":true}}'
isc api '{"Float":{"pane":3,"rect":{"x":0.5,"y":0.1,"w":0.45,"h":0.8}}}'
echo '{"Zoom":{"tab":2,"on":true}}' | isc api
```

A request is one JSON value: a name alone if it takes nothing, or an object with the name
as its key. The answer is JSON: `"Done"`, `{"Pane":7}`, `{"State":{…}}`, `{"Text":"…"}`.
`"Clients"`, `{"List":{"dir":"~/src","deep":false}}` (a directory's names), `"Hooks"` and
`"Settings"` are requests too.

**To see what's available, ask `isc api`.** It sends nothing and starts no daemon.

```sh
isc api                 # every request
isc api Float           # what one holds
isc api --json          # the same list, as JSON
isc api Float --json
```

With no request it lists every request: its name, the right it needs, and what it does.
`NAME` is the request's name alone, without quotes; capitals don't matter, and
`hide-floats` is `HideFloats`.

```
Float: Lifts a pane out of the layout to float, or moves one that floats. The rectangle is in fractions of the tab.
Needs the right to arrange.

  pane  a whole number
  rect  {x: a number, y: a number, w: a number, h: a number}

Example:  isc api '{"Float":{"pane":3,"rect":{"x":0.5,"y":0.1,"w":0.45,"h":0.8}}}'
Answers:  "Done"
```

- `--json` gives `name`, `needs`, `says`, `fields` (each with `name`, `is`, `optional` and
  `defaulted`), `example` and `answers`.
- `isc api '"?"'` fails and lists the names. So does empty standard input.

### Events

`isc events` prints what happens, a line per event, until you stop it. It starts at now.
Each line has the time, the kind of event, and what it's about:

```
#4813 14:02:12 pane.state pane:3 waiting was=running after=3m04s kind=permission ask="Allow the edit to session.rs?" question=7
```

With `--json` each line is one object, and unknown fields are left out:

```json
{"ev":"pane.state","seq":4813,"t":1764424932000,"pane":3,"state":"waiting","was":"running","after_ms":184000,"kind":"permission","ask":"Allow the edit to session.rs?","question":7}
```

`isc events --list` prints every kind and which come when you ask for none: opened,
closed, exited, moved, renamed, state and notified. It needs no running server. `cause`
says who did it when it wasn't the pane's own program.

**Choosing.** The same option twice means "or"; different options mean "and".

| Option | What it keeps |
|---|---|
| `--kind KIND` | That kind, such as `pane.state` |
| `--pane PANE`, `--project PROJECT` | Events of that pane or project, by number or name |
| `--opened` | Events of panes the pane you run it in opened, and of those they opened. Once an opener closes, later events in the panes it opened aren't included |
| `--state STATE` | What a pane came into or gave a notice in: `idle`, `running`, `waiting`, `done` or `failed` |
| `--failed` | Only failures: a state or notice of failure, a command that failed, a program that ended so |

**Going on.** Without `--count`, the first line is `stream.start`, with the `cursor` it
begins at, the `version` and the `kinds` that may come. The last line is always
`stream.end`: `why` it ended (`count`, `timeout`, `cut`, or the word of an error such as
`busy` or `refused`, with its `message`) and the `cursor` to go on from. Give that to
`--after` and the next run starts with the next event, missing and repeating nothing:

```sh
isc events --timeout 60 --json
isc events --after k3f9aqx2m7bd.4900 --count 20 --json
```

Commands that open a pane or project (`isc run`, `isc split`, `isc agent start`,
`isc project new` and `open`, `isc do`) give a `cursor` with `--json`. A script can open a
pane and then read its end, even if the program ended at once:

```sh
opened=$(isc run --json --keep -- make test)
isc events --after "$(jq -r .cursor <<<"$opened")" --pane "$(jq -r .pane <<<"$opened")" \
  --kind pane.exited --count 1 --timeout 600 --json
```

If the events after your cursor are gone, or the cursor is from another run of the server,
you get `stream.lost` with a new `cursor`, and it goes on from there. Read `isc ls` again
before you rely on what you knew.

**Starting from what is there.** `--now` first prints a `pane.now` line for each pane as it
is (state, name, tab, project, program, folder, time in that state; never a title or what
a program printed), then `stream.live`, then the events from that same moment. `--pane`,
`--project`, `--opened`, `--state` and `--failed` choose the panes; `--kind` doesn't. With
`--count`, only events count. It can't be used with `--after`.

```
pane.now pane:3 waiting name=api tab:2 project:1 program=claude cwd=/work/api after=3m04s
```

With `--keep`, a cut doesn't end the stream. It reconnects by itself and goes on from where
it was, so you still get one `stream.start` and one `stream.end`:

- Over a move to a new version, nothing is missed or repeated. If the events after its
  cursor are gone, you get `stream.lost`.
- It never starts the server. It waits for one, quietly, retrying every few seconds.
- `--count` and `--timeout` apply to the whole stream; `--timeout` also ends the wait for a
  server.
- If the server refuses it, or you disconnect it from another client, it ends.
- It's for this machine's server only, and is refused with `--host` or `INSENSICAL_HOST`.

| Option | What it does |
|---|---|
| `--after CURSOR` | Go on from a cursor |
| `--count N` | End after N events |
| `--timeout SECONDS` | End after that long, also when nothing happens |
| `--keep` | Connect again when the stream is cut, and go on |
| `--json` | One JSON object a line |

**Exit codes.** 0 after `--count` events, 124 when time ran out, and 75 when the stream was
cut (the `cursor` in `stream.end` goes on from there) or on an error you may retry, such as
`busy`. Any other error after the stream began ends with `stream.end` and that error's
usual exit code. A request refused before the stream begins, such as an unknown kind or a
bad cursor, is an ordinary error with no `stream.end`. If the reader closes the pipe, it
ends quietly.

### Who is connected

`isc clients` shows who is connected to the daemon.

```
session:12  desk · App  0.7.0  look,type,arrange,manage  6 connections  pid 4121  looking at pane:3  for 512s
session:31  kitchen tablet · Browser  0.7.0  look,type  2 connections  pid 3990  through `isc proxy` (claimed, not verified)  for 40s
```

Each line is one session: a window, a browser, `isc tui`, or the hub's notifications. It
shows the session's number, its machine (or a browser's device) and kind, its version, what
its connections can do between them, how many there are, the process at the socket's other
end, the pane it's looking at, and how long it's been connected.

- A command you run, and a program in a pane, aren't listed.
- A guest's browser, paired with `isc hub device add --only`, shows what it's kept to:
  `only project 4` or `only pane:12`.
- `isc clients --json` adds each session's `scope` (`{"project": 4}`, `{"pane": 12}`, or
  `null` for one that sees everything) and its `connections`.

**Putting a session off.** `isc disconnect 12` (or `session:12`) ends every connection of
that session: a window's panes and notifications go with it, and it connects again only
when you press Enter in it. It needs the right to `manage`, and you can't end your own.
With `--host NAME` it acts on that machine's server. Each browser is its own session, named
by its device, so two browsers paired as the same device are two lines. Putting one off
doesn't unpair it; to keep it out, remove its device with
`isc hub device rm`, which ends all its sessions.

**Rights.** A connection has up to four:

| Right | Lets it |
|---|---|
| `look` | See projects, tabs and panes, each pane's screen and history, what programs use, who is connected, a directory's names, the daemon's settings (with `notify-url` and `notify-command` cut short), how the last notification sent outward went, and agents' hooks |
| `type` | Type and paste into a pane, set the size it's shown at, and report a state or a notification for it |
| `arrange` | Open a pane with any command, close, split, move, float, focus, name, mute, put to sleep and wake, and choose icons |
| `manage` | Stop the daemon, change its settings, add or remove agents' hooks, and send a test notification outward |

You get all four unless you ask for fewer with `--rights`, before any command:

```sh
isc --rights look ls
isc --rights look,type attach 3
```

- A command that needs a right the connection wasn't given is refused, and says which.
  Typing without the right to type is dropped silently.
- `look` reads every screen, including any password, key or token a program printed there. It changes nothing.
- `type`, `arrange` and `manage` each let a client run programs as you (`arrange` opens a
  pane with any command, so it needs no `type`). Give them only to what you'd give your
  account.

### Attaching from a terminal

`isc attach [PANE]` shows a pane in the terminal you run it in and sends what you type to
it. Press `Ctrl+]` to leave. You reach a pane on another machine the same way:

```sh
ssh build-host isc attach 3
isc --host build attach 3
```

The second runs `isc` here and needs the machine named first: see [Other machines, over
ssh](#other-machines-over-ssh).
### Other machines, over ssh

Use the daemon on another machine as you use this one: list its panes, run things in them,
attach, or show the whole interface in your terminal. It all goes through your own `ssh`,
and the daemon there opens nothing to the network.

You need two things:

- **`ssh` to that machine asks nothing.** Use a key (in your agent if it has a passphrase)
  and connect once by hand to accept the host's key. If `ssh build true` prints nothing and
  asks nothing, you're set.
- **`isc` is there, in the same version as here.** `isc host put` brings it there, or
  install it yourself with the one-line install, which takes a version: see
  [Installing](#installing). `~/.local/bin`, `/usr/local/bin` and Homebrew's `bin` are
  looked in even when a shell started by `ssh` doesn't.

Name the machine and set it up, at a terminal:

```sh
isc host add build me@build.example.com
```

The second word is whatever you'd give `ssh`: a host, `user@host`, or a `Host` from your
`~/.ssh/config`. Your ssh configuration, keys, agent and jump hosts all apply.

The name is saved first. Then `isc` meets the machine, as `isc host check` does, and asks
one question that lists every change:

- **Putting `isc` there**, as `isc host put` does, if it's missing or older.
- **Keeping its daemon running**, by running `isc daemon start` there. On Linux with
  systemd it then survives logout and starts with that machine. On a Mac it runs only while
  you're logged in there.

A yes does all of it and nothing else, after looking at the machine again: if it has
changed, nothing is done. A no changes nothing there.

- `--no-keep` leaves out keeping the daemon running. `--yes` prints the list and doesn't ask.
- With no terminal and no `--yes`, as in a script, only the name is saved and `ssh` isn't run. Run the command
  again at a terminal to set the machine up.
- If the machine can't be reached, you're told why. If `ssh` has a question, run
  `isc host answer build`, then `isc host add` again.
- If `isc` can't be put there from here, you get the reason and, if there is one, the
  command to run there; with no `isc` there, nothing else is done. If the machine won't let
  you turn lingering on, you get the command for that too, and until you run it the daemon
  stops when you log out there and doesn't start with the machine. A line that starts "build said:" is for that machine, not this one.
- A server already running there is never restarted. `isc host restart build` does that.
- If something fails, the rest isn't done. If the link is lost or you press Ctrl+C, what was
  begun there can still finish. `isc host check build` shows how it is now, and running the
  command again is safe.
- To stop keeping the daemon running, run `isc daemon stop` on that machine (not with
  `--host`). It ends every program in its panes, so it asks first.

Exit codes: 0 if all you agreed to was done or there was nothing to do, 1 if something
failed, isn't known or couldn't be done, 4 if you said no, 130 after Ctrl+C.

`isc host check NAME` meets the machine and prints four lines. It changes and starts
nothing, and fails unless the machine is ready. The other `isc host` commands are in
[every isc command](#isc-commands).

A name may use ASCII letters and digits and `.` `-` `_` `+` `@` `:` `%` `[` `]`, with
`ssh://` before it if you like (`ssh://me@build:2222`). Anything else is refused, in the
settings file too. Give an
ssh `Host` with other characters a second name there.

`isc host check` prints:

```
✓ Reached build · 42 ms
✓ insensical 0.3.0 is there
✓ Its server is running
✓ 3 projects, 1 wants you
```

The lines say whether `ssh` got there and how long a round trip takes, whether insensical
there works with this one, whether its server is running, and what's open. `✓` holds and
`✗` doesn't, with what to do underneath. Lines after a failure are marked `·`, and `→` marks
what `isc host put` can fix. No server running yet isn't a failure: the first command that
needs one starts it.

Names are lines under `[hosts]` in your settings file: `build = "me@build.example.com"`.
A machine can also carry an icon and a mark that it's one to be careful on:

```toml
build = { ssh = "me@build.example.com", icon = "server", careful = true }
```

- `icon` is one of `server`, `laptop`, `desktop`, `mini`, `nas`, `board`,
  `container` and `cloud`. Any other word shows as a server.
- A tailnet machine that `isc host add` found also keeps its node: `build = { ssh =
  "me@build", node = "nABC123CNTRL" }`. See "A machine of your tailnet" below.

**Putting insensical on a machine.** `isc host put build` brings an `isc` there to this
version, never a newer one: the two must match exactly.

- **An `isc` that can update itself** is asked to: `isc upgrade --version` with this
  version, which checks the release's signature. This works on a Mac too. If the machine
  can't reach GitHub, a Linux machine gets a copy from here.
- **An `isc` that a package or Homebrew owns** isn't touched. You get the command that
  updates it, to run there.
- **No `isc`, or one from before `isc upgrade --check --json`:** a copy goes in
  `~/.local/bin`, no sudo, on x86-64 and arm64 Linux. On a Mac you get the line to run there.
- **A running server** stays on the older version, and you're told what a restart would
  come to. `--restart-server`, a yes to a second question at a terminal, or `isc host
  restart build` does it. A server that can move over keeps everything in its panes. One
  that can't is stopped and started, which ends what runs in its panes; you're told how
  many first.

**Updating every machine at once.** `isc host put --all` puts this version on every named
machine whose `isc` in `~/.local/bin` is behind. `isc host restart --all` moves servers
that are older than the `isc` beside them. Both first meet every machine, four at a time,
change nothing, and print a line for each:

- **put**, or for a restart whether its server moves over or is stopped, and how many panes
  that ends.
- **up to date**, or **newer**: a newer machine is never put back.
- **not reached**, with the reason `isc host check` gives.
- **installed another way** (a package, Homebrew, a copy found before `~/.local/bin`, or
  anything that can't be ruled out, even a copy that could update itself): never written to. The line says what to run; `isc host put NAME` updates a copy outside
  `~/.local/bin`.
- **not there**: no `isc`. `isc host put NAME` puts it there. An `isc` in `~/.local/bin` that
  doesn't say its version is put over.

Then they ask once; `--yes` skips the question, and with nothing to do they ask nothing.
Without a terminal and `--yes` they stop and print the plan (exit 4). Each machine is then
looked at again and done in turn. If its system, processor, `isc`'s place or installation,
its name for itself or its version has changed, or a server would now end more panes than
planned, it's left alone and you're told. One that fails doesn't stop the others.
`put --all` never restarts a server, and `restart --all` never stops one that can't say how
many panes it would end (it's listed as not possible from here): use `isc host restart
NAME`, which asks and says its panes would end, with no count. A pane that opens between the
last look and the stop is ended with the rest; `restart --all` asks again right before it
stops one. A machine only a hub reaches is never
touched.

Exit codes: 0 if every machine is up to date or only needs its package manager, 1 if any
failed, wasn't reached, couldn't be counted or was left alone, 4 if there was no yes, 130
after Ctrl+C (which stops before the next machine; the one being done also hears it, so it
ends as failed, and a file being written is whole or as it was).

Good to know:

- A restart that fails after the stop may have been sent says "Its server may be stopped.
  The next command that needs it starts it, with its projects, tabs and panes."
- After Ctrl+C or a lost connection, a file that had arrived can still be put in place, and
  `isc upgrade` there can still end.
- Two names for one machine count its panes twice.
- If `~/.local/bin/isc` is a link to a package's copy and that copy takes too long to say who
  updates it, the link can be replaced with a copy of its own; the package's own file isn't
  changed.

`isc host ls` shows each machine's version, whether it's behind this one and when it was
last met, as text or `--json`. It reaches no machine: it reads what meeting a machine last
saw, from `host-versions.json`. A machine you haven't met shows nothing, and a name given
to another machine can show the old one's version until it's met again.

Put `--host` before any command:

```sh
isc --host build ls
isc --host build run -- make test
isc --host build attach 3
isc --host build
```

The last one is the whole interface, in this terminal, on that machine's projects.

- **In the interface**, "Go to a machine" in the palette lists this computer and every
  machine you've named, each tried as `reached` (with its `isc` version) or `not reached`;
  mark one and the line below says why. `Enter` shows its projects, and its name stands at
  the left of the top row. One machine is shown at a time; what runs on the others keeps
  running. A machine that can't be reached leaves you where you were, with a notice.
- `INSENSICAL_HOST=build` does the same for every command in that shell, except the ones
  that end something: `isc kill-server`, `isc close`, `isc tab close`, `isc project close`
  and `isc project sleep`. Those are refused and say which machine it names; add `--host
  build` to act there.
- What belongs to that machine is its own: its files in the file finder, a new project's
  directory (`~` is your home there), a project's drawing. `isc --host build integrate` sets
  up agents there, and `isc --host build config set` changes the daemon's settings there:
  see [section 11](#11-agents) and [section 15](#15-settings-and-themes).

**When the machine can't be reached.** After four seconds of silence a command says "the
link to the other machine was lost" and ends. Nothing typed into the silence is delivered
later: see [Other machines in the window](#other-machines-in-the-window).

The interface dims your panes and puts a card over them: "build is out of reach", how long
ago it was last heard (once that's over ten seconds), and the key to leave. It tries again
after a second, then two, then four, up to every thirty seconds, and shows your panes again
when the machine answers. Any key tries at once. Nothing there was touched. If `ssh` would ask
for a password or doesn't know the machine's key, it tries once and stops, since a machine that counts failed logins might lock you out, and
says what `ssh` needs. Put that right, then press a key.

**Typing on a far machine.** When the round trip takes 70 milliseconds or more, a letter
you type is drawn at once, a little fainter, and turns normal when the program shows it.
`type-ahead = "off"` turns it off; `"on"` draws ahead over any link to another machine. A
pane on this machine never has it.

**From a browser.** `isc hub` on this computer can carry a paired browser on to these
machines over the same `ssh`. Only a device you made with `--far` gets that; see "Your
other machines, through this computer" under [In a browser](#in-a-browser).

**Tailscale, Headscale and WireGuard** need nothing of their own. Give `ssh` the machine's
name or address on that network:

```sh
isc host add build me@build.tailnet-name.ts.net
isc host add nas me@100.64.0.7
isc host add office me@10.8.0.2
```

With Tailscale SSH there's no key to set up; `ssh build true` must still ask nothing.

**A machine of your tailnet.** A tailnet name stops working when the machine or tailnet is
renamed, or when this computer doesn't use the tailnet's DNS. The address keeps working. So
when you add one of your tailnet's machines, its node's id is written beside it and it's
dialled at its address:

```sh
isc host add build me@build
```

- `--no-node` keeps it as typed. So does a name your ssh configuration gives a machine.
  The window's `Add Remote Host` dialog keeps the node of a machine you choose under
  `Tailscale` or type by its tailnet name, and changing a machine's address in the settings
  sheet looks for its node as `isc host set build --ssh me@build` does.

**When `ssh` has a question.** Links run `ssh` told to ask nothing, so each thing it would
have asked is a machine that isn't reached:

| It says | What happened | What to do |
|---|---|---|
| `ssh hasn't met build before` | `ssh` has no host key for it yet | `isc host answer build`, and say yes once you've compared the fingerprint |
| `build's host key is not the one ssh has for it` | The key changed: a machine set up again, or another in its place | Find out why first. When you're sure, `ssh-keygen -R build` forgets the old key |
| `ssh needs your key or password for build` | It wants a key, a passphrase or a password | `isc host answer build` shows what it asks. A key in your agent (`ssh-add`) or on the machine (`ssh-copy-id`) lets it in |
| `Tailscale wants you to sign in again before it lets ssh through` | The tailnet's rules ask for a fresh sign-in | `isc host answer build` shows the link |
| `Tailscale's rules don't let you in as root on build` | The access rules refuse that user, or you | Whoever looks after the tailnet changes its rules |
| `build is off` | Tailscale says it isn't online | Turn it on, or start Tailscale there |
| `build did not answer in time`, `build could not be found`, `build refused the connection`, `build cannot be reached from this network` | As they say | The line under each says what to check |

`isc host check` prints `ssh`'s own last line under these, after `` `ssh` said: ``.

`isc host answer build` runs your own `ssh` at your terminal, free to ask. You answer
`ssh`'s question yourself, with nothing run there but `true`; insensical doesn't read, keep
or pass on what you type. Then it meets the
machine and prints the four lines. It needs a terminal and succeeds only if the machine was
then reached. For a machine you haven't named, give it where `ssh` goes: `isc host answer
me@build`. In the window the `Answer` button runs it in a new tab, and in the interface in a
terminal `a` does in "Go to a machine".

**Good to know**

- **A link can't ask you anything.** A host that wants a password, a passphrase or a yes to
  its key is refused, with what to do.
- **The two versions must match** (`isc version` prints them). You're told which machine
  has which. `isc host put` updates the other machine; if it's newer, update this one.
- **`--host` is for `isc` and the interface in a terminal.** The window shows every machine
  you've named at once: see [Other machines in the window](#other-machines-in-the-window).
- **Some commands are about this machine only:** `daemon`, `proxy`, `restart-server` and
  `host`. Restart a server elsewhere with `isc host restart build`, not `ssh build isc
  restart-server` (a shell started by `ssh` often can't find the server). `isc --host build
  kill-server` asks the daemon there to stop, and can't signal one that doesn't answer.
- **`config` reaches the daemon's settings there and no others.** A setting of the
  interface, such as `theme`, is read from this machine's file: `isc --host build config
  set theme paper` is refused.
- **A path you click there is the other machine's.** Only web addresses are followed on this
  computer. With `nvim`, `vim`, `hx` or `nano` in `open-files-with`, the click opens the
  file in a pane on that machine; otherwise it copies the path. See [What a click on a path
  does](#web-addresses-and-paths).
- `INSENSICAL_SSH` names a program to run in place of `ssh`, given the same arguments.
  `INSENSICAL_TAILSCALE` does the same for `tailscale`.

**Using a port of another machine.** `isc --host build forward 3000` makes port 3000 of
`build` reachable on this computer and prints `http://localhost:3000 -> build:3000`. Add
`--open` to open it in your browser here. It holds its own `ssh` link, so it works only while
it runs; Ctrl+C or closing its terminal ends it and leaves nothing behind. If it's killed
(`kill -9` or Ctrl+\\) or crashes, its `ssh` normally ends by itself but can stay as long as
the other machine keeps it open. The machine needs to be running insensical
and let you in, or `isc` says why and listens on nothing. A jump host or a password asked
each time can't be answered here: run `isc host answer NAME` first, and put a key in your
agent.

- `--open` goes on even if no browser can be opened; it says so.
- `--pane PANE` names a pane of `build` (`3`, `pane:3` or its name). The forward ends when
  that pane closes or its project sleeps. A pane that keeps agents out refuses; a pane that
  isn't there exits with 3 and nothing is listened on. The pane `isc` runs in is never
  taken for it.
- `--json` prints one JSON line with the machine, the port, the port here and its state, and
  another when the state changes.
- It ends by itself, says why and exits with 1 when its pane closes, when nothing has used
  it for an hour, when the connection has been lost for ten minutes, or when insensical on
  `build` ends it or stops. A refusal is 4.
- If the link drops, nothing listens here until it's back, and `isc` says so, then that it's back. If the login
  would only be refused again, the machine's key changed, or another program took the port,
  the forward ends and says why.
- If the port is taken here, or is below 1024, another number is used, and `isc` says which.
- `isc --host build forward ls` lists the forwards that programs on other machines hold open
  on `build`, with the pane, who holds each and when it was last used (`--json` too). `isc
  forward ls` lists this machine's. `isc --host build forward close 7` ends one by its number
  (`7` or `forward:7`); `INSENSICAL_HOST` alone never names the machine for `close`.
- A machine can have 64 forwards open, each with 64 connections. A machine reached only
  through the hub has none: `isc` says so and exits with 1.

**Who can connect.** While a forward is open, any user or program on your computer can
connect to it, and web pages you visit can send requests to it, and read its answers if it
doesn't check `Host`. So the server on `build` needs its own login and should check `Host`
and `Origin`. It shares the browser's `localhost` data (cookies, saved data, service
workers) with any server you ran here on the same number. When the link is lost, the number
is let go and another program can take it and get what open tabs send; `isc forward` then
ends and says so, but only once the connection is back, and the tabs don't know.

Two limits: the machine's name must always lead to the same machine, since nothing checks
that the second login reached the machine that accepted the forward. On a Mac, a program
started at the very moment a port is opened can keep that port in use until it ends; on
Linux, a port just let go of can still be in use for a moment, so a forward can very rarely
end as its link comes back.

### In a browser

`isc hub` lets you use insensical from a phone, a tablet, or a laptop with nothing
installed. On a phone it opens on what needs you, with each agent's question and keys to
answer it, and it can notify you when you're away. On a wide screen a column at the left
leads to everything, and Home or the pane you chose is beside it. Anywhere, you can open a pane, read it, scroll back, and type into it.

It's a separate program that runs only when you ask, and a client of the daemon like the
window. The daemon still listens on nothing but its socket.

### Starting isc hub

The guide sets everything up one step at a time:

```
isc hub setup
```

1. **Hub or join.** Choose whether this computer is the hub, where your browsers and phones
   go, or joins a hub you already have. A computer that's already joined skips to step 3.
   `isc hub leave` makes it a hub of its own again.

   **Choose the computer that's on most.** While the hub is off or asleep, no device can
   open the page or reach any joined machine, and nothing is sent to your phone. Programs
   keep running, and each machine still works at its own window or with `isc`. A desktop or
   a server suits it better than a laptop. If you
   choose another hub, pair each device again there and join every machine again with a new
   invite: [Joining another machine to your hub](#joining-another-machine-to-your-hub).
2. **Reach** (the hub). Choose how you'll reach this computer: Tailscale, a name of your own
   behind your proxy, an ssh tunnel, or this computer only. A proxy name must be `https://`,
   since a browser can't pair over plain `http://`.

   **Join** (a joined computer). Paste the line from the hub and press `Enter`. **Invite a
   Machine** on the hub's Hub page gives it, and so does `isc hub invite NAME`. The guide hands it to `isc hub join` and nowhere else, so
   it stays out of your shell history and scrollback.
3. **Keep running.** Where systemd runs for your user, choose whether the hub starts after a
   restart. **Yes** is `isc hub start`.
4. **Add a device.** **Yes** opens the form that shows the code to scan. On a joined
   computer, the code pairs at the hub's address.
5. **Done.** It shows the address, who's paired, and the plain commands that do the same.

`Enter` goes on, `Shift`+`Tab` goes back, and `Esc` leaves. Nothing changes until you choose
in step 2 or press `Enter` on the line. The guide needs a terminal; in a script, use the
commands below.

To start the hub yourself:

```
isc hub
```

It listens at `http://127.0.0.1:7433`, this machine only. `--port 8000` picks another port.
It runs until `Ctrl`+`C` or `isc hub stop`, which also stops the window starting it again.

`isc hub status` says whether it's running, where, and what keeps it running (systemd,
launchd, the window or a terminal). On a joined machine it names the hub and whether it's
connected. `--json` adds `owner` (`systemd`, `launchd`, `window` or `terminal`), `version`,
`installed`, and a `tailscale` object with `state`, `address` and `serves_port`; a joined
machine's leaves out `door`, `tailscale` and `members`, and `devices` counts its guests.

If the hub is older than the installed version, `isc hub restart` moves it. If the hub and
the daemon are too far apart to talk, notifications to phones stop; `status` and `check` say
so and what to run: `isc restart-server` if the daemon is older, `isc hub restart` if the
hub is. Notifications resume within seconds.

`isc hub log` shows who paired, was approved, removed, ended or banned, and which machines
joined or left, newest first, with the time, the name and id, and the approving device if
any. It never holds addresses, codes, keys or links, keeps the newest 500, and is readable
only on the hub's computer.

On Linux, when a device pairs by a code or a link, `isc hub` shows a desktop notification
with its name and what it can do: "“phone” was paired with this computer, and can do
everything. If that wasn't you, remove it in Hub settings." Remove it there, or run `isc hub
device rm NAME`. You also see one for a guest, a home-screen app, a device you pair again
and a device you add yourself (anyone could have opened its link first). You see none for a
device you approve by the code it shows, or for `isc hub open`. Devices that pair within 5
seconds of one another share the next notice, which says how many paired and names up to 5,
guests last. Your phones, `notify-url` and `notify-command` aren't told; choosing the
notification only closes it. At the window, it tells you there instead, in the same words;
with no desktop notifications the window or `isc tui` tells you. When only the desktop
notification told you, the tray says "A device was paired: see Hub settings" and marks its
icon until you open a window from it. On a Mac the app shows it, even with no window open,
and choosing it opens Hub settings. With none of these, `isc hub log` is the only place that
shows who paired. `INSENSICAL_NOTIFICATIONS=clients` turns
these off.

`isc hub check` is the command to run when a device can't reach the hub. It prints a line
for each thing, in order, and after a failing one what to do:

```
✓ isc hub is running at http://127.0.0.1:7433 (process 4121, kept by systemd)
✓ Its version, 0.9.1, is the one installed
✓ The daemon isn't running; the first device to connect starts it
✓ The installed insensical-hub.service is switched on, and lingering is on, so systemd starts the hub with the computer, with nobody logged in
✓ It answers to 127.0.0.1:7433, desk.example.ts.net, each asked at 127.0.0.1:7433
✓ Tailscale serves the hub at https://desk.example.ts.net
✓ 2 devices paired, 2 may reach this hub now

The hub is working.
```

`✓` holds, `✗` doesn't, and `·` wasn't checked because the hub isn't running. A joined
machine gets one line about its link in place of the names and Tailscale. It looks at this machine within 15 seconds, changes and
starts nothing (no hub, daemon or Tailscale), and exits 0 only if no line fails. `--json` gives `ok` and `checks`, in the
same order, each with `name`, `state` (`ok`, `failed` or `skipped`), `message` and, for a
failure, `next`.

It can't see your phone's network. If it says the hub is working and the page still won't
open, check the phone's Wi-Fi or data, Tailscale on it if you use Tailscale, and the address
in its browser.

The hub keeps what you start it with. `--name`, `--port`, `--listen`, `--tls-cert` with
`--tls-key`, `--guest-port` and `--guest-name` each replace the one it kept; the rest stay.
`--name ''` and `--guest-name ''` remove the names; `--listen ''` and `--tls-cert ''
--tls-key ''` go back to this machine alone, unencrypted. A value it can't run with is
refused, and nothing changes.

To turn it on and keep it running:

```
isc hub start
```

It takes the same options. With systemd for your user, or launchd on a Mac, the service keeps
it running: see **Keep it running** under [Reaching isc hub from another
device](#reaching-isc-hub-from-another-device). Without either, it starts the hub in the
background, logs to `hub.log` (see `isc logs --hub`), and starts it again when you open the
window. If it's already running, `start` says so, or restarts it if you gave other options.
`isc hub stop` stops it now and turns it off.

To change a setting while it runs, or just start it again:

```
isc hub restart --name desk.example.ts.net
```

It takes the same options and works however the hub was started. No connection is turned
away, and devices reconnect by themselves. If the hub can't start with what you gave, it
starts again as it was (say a port something else holds) and `restart` tells you why.
`start` on a hub that's off does the same.

**Open it in your browser on this computer**

```
isc hub open
```

This opens the hub in your default browser (`xdg-open` on Linux, `open` on a Mac), paired as the device `This computer` with every
right. It stays signed in until you remove the device. Run it again for another address for
the same device; removing the device signs out every browser paired this way.

The address works once, for 10 minutes, and only for a request from this machine that asks
for `127.0.0.1`, `localhost` or `[::1]`. From anywhere else it's refused and not used up.
A port forward of yours that ends here (`ssh -L`) does pass, so keep the address to yourself.

- `--print` prints the address and how long it works, and opens nothing.
- `--json` prints `{"url": …, "code": …, "until": …}` and opens nothing. `until` is in
  seconds since the epoch.

A browser that opens `http://127.0.0.1:7433` unpaired sees the pairing screen, which tells
you to press Open in Browser under Settings > Hub. A code made there can still be typed.

### Pairing a device

Pair a phone, a tablet, or a browser on another computer so it can use the hub. Nobody else
can until you do. A device pairs by a code.

**Pair your phone**

1. In the window, open Settings > Hub and press **Add a Device**. The Hub page of the
   settings in `isc tui` has the same.
2. Give the device a name, say what it may do, and press **Add**.
3. On the device, point its camera at the QR code, open the code's link, or type its letters
   (twelve groups of five) on the page's pairing screen.

From a shell:

```
isc hub device add --name phone
```

In a terminal you can leave the name out and get the same form; anything else on the command
line, such as `--rights look`, is where the form starts. With `--name`, `--json`, or no
terminal, it prints the link on one line and the letters on the next. `--json` gives `url`,
`code` (the same link) and `typed`. `--url https://desk.example.ts.net` prints the address
and code for a name other than this machine's own.

**Icon.** A device shows a picture of what it is: phone, tablet, laptop, desktop or browser.
Pick one in the **Icon** row of Add a Device. Left alone, it's the one the browser reports.

```
isc hub device add --name slate --icon tablet
isc hub device set slate --icon laptop
isc hub device set slate --no-icon
```

`--no-icon` takes the choice away. `isc hub device ls` shows it; `--json` has `icon`, null
where none was chosen.

**How many, and for how long.** A code pairs one device, within 10 minutes, unless you say
otherwise. In the window that's under **More options**.

```
isc hub device add --name family --uses 3 --expires 1h
isc hub device add --name wall --rights look --uses any --expires never
```

| Flag | Value |
|---|---|
| `--uses` | A number of devices, or `any` |
| `--expires` | How long the code pairs: minutes, hours or days (`10m`, `1h`, `7d`), or `never` |

`--uses any` with `--expires never` is refused unless the device may only look (`--rights
look`). Once a code is used up or expired, neither it nor a copy of its link pairs anything
more; the device that paired stays paired. Five failed tries close a code for good. `isc hub
device ls --json` gives each device's `code` as `open`, `used`, `closed` or `expired`.

**When a program in a pane asks.** An agent in a pane could otherwise make itself a phone
that types anywhere. So when one of these runs inside an insensical pane, you're asked first:

- `isc hub device add`, `isc hub device pair-again`, `isc hub device set --far`
- `isc hub open`
- the device step of `isc hub setup`

The window, or `isc tui` in a terminal of its own, shows the question over everything,
naming the pane and its program. The command waits.

- **Allow**, in red, or `A`, lets it go on. For the first second neither choice counts.
- **Deny**, `Enter` or `Esc` stops it, as does not answering within two minutes.
- Only the window and an `isc tui` outside insensical's panes can answer. A program in a pane
  can't, and a browser is never asked.
- With no window open, you're told on the desktop (a notification, and a mark on the tray
  icon or menu bar), and clicking either opens the question.
- If there's nothing to show or tell you, the command is refused at once and says to use
  **Add a Device** on the Hub page, or a terminal outside insensical.

**Typing the code on the page.** Case, spaces and dashes don't matter, and `I`, `L` and `O`
are read as `1`, `1` and `0`. Nothing is sent until the code checks, so a typo uses nothing
up.

**Good to know**

- **A browser keeps its own key** through restarts, until you press **Forget This Browser**
  or remove its device. Clearing site data loses it, and the browser needs a new code.
  Another name or port is a different browser.
- **A plain-HTTP address can't pair.** A browser gives keys only to a page over HTTPS, or at
  `localhost` or `127.0.0.1`. Use an `https://` address (Tailscale gives one) or an ssh
  tunnel.
- **If another server later answers at the same address with a different key**, the page says
  so and stops.
- **One device can pair several browsers.** `isc hub device ls` shows each device, what it
  may do, when it was last used, how its code stands, when the device ends, and its browsers.
  A device unused for 60 days says "not used for" and how long (`"idle": true` in `--json`).
  Nothing is removed for it.
- **Scan the Code** on the page opens the camera, where the browser may use one.
- **A home-screen app is a browser of its own.** On an iPhone, the app you add to the home
  screen doesn't share Safari's pairing, so Safari hands it one: press **Add** where the page
  offers the home screen. The app then takes your device's place, with its name (`iPhone`)
  and rights and the same end, and Safari's pairing ends, so Safari asks to pair again. Its
  code works once, for 10 minutes and counts among the devices added from pages; if nothing
  paired by then, your device stays and Safari offers the home screen again. A guest's app
  pairs by a link of its own; remove or ban it as any device. If the app still asks to
  pair, give it a code and scan with **Scan the Code** in the app, not the Camera app, which
  would open Safari and use the code up.
- **A paired browser opened at a link with a code** says it's already paired. The code isn't
  used.

### What a device may do

A device carries rights, the same four the daemon gives every client: `look`, `type`,
`arrange` and `manage`. See [Who is connected](#who-is-connected). Left alone, a device has
all four.

> [!WARNING]
> `type`, `arrange` or `manage` is enough to run programs as you, so a device with one is
> a key to your account on that machine. `manage` is the one to think about most: it can
> change what the server runs to tell you (`notify-command`). Give **Can do everything**, or
> `manage`, only to devices that are yours.

```
isc hub device add --name hallway-screen --rights look
isc hub device add --name guest --rights look,type --expires 1h --uses 2
```

The second code pairs up to two browsers in the next hour. Rights are set on the device:
`isc hub --rights look` is refused.

A device with only `look` can read every pane and its history, and can't type, resize or
change anything. The daemon refuses, so a page somebody wrote themselves gets no further.
It doesn't count as you looking: a pane open in that browser still notifies
you. See [Who is connected](#who-is-connected). `isc clients` lists a browser under its
device's name, as in `kitchen tablet · Browser`.

**Make a device that ends by itself.** To pair a co-worker's or client's browser for a while:

```
isc hub device add --name client --rights look --stays 1d
```

`--stays` is how long the device stays paired, counted from when you add it: minutes, hours
or days (`30m`, `1h`, `7d`), or `always`, the default. When time is up, every browser paired
as the device is signed out and the device leaves `isc hub device ls`. Until then the list
says "ends in 40m", and `--json` has `stays_until` in seconds since the epoch, or `null`.
`--expires` is only the code: a browser that paired stays paired after it expires.

**Remove or re-pair a device**

- `isc hub device rm phone` removes a device at once and closes every browser paired with
  it. Do this for a lost phone.
- `isc hub device pair-again phone` gives a device a new code and link without removing it,
  for a replaced phone or a browser that forgot its pairing. `--json` is for scripts, and
  `--expires` sets how long the code works (10 minutes if left out). The device keeps its
  name, icon, rights and how long it stays; the browser that pairs takes the place of the
  ones it had, which stay paired until then. The device lists in the window and `isc tui` (`p`) and on the page have
  **Pair Again**. A guest is ended and shared again instead.

A device sees every terminal on this computer unless you make it with `--only`, as in the
next section.

### Sharing one project or one terminal

Show a co-worker or client one thing and nothing else.

**Share one project**

1. Press the eye on the project's row in the sidebar, or in the terminal's header. Or choose
   "Share this project" or "Share this terminal" in the palette.
2. Set the options below.
3. Press `Make the Link` and send them the link, with its QR code or the button that copies
   it.

They open it in a browser and install nothing. The link works once, for a day, or until the
share ends if that's sooner.

| Option | Default | Other choices |
|---|---|---|
| **What they can do** | `Only look` | `Look and type`: shows a warning, and the link can't be made until you press `Let Them Type`. Typing in a terminal here is typing as you |
| **Where they are** | `Your network` | `Anywhere`, see [Sharing with someone who isn't on your network](#sharing-with-someone-who-isnt-on-your-network) |
| **For how long** | `For a day` | `For an hour`, `For a week`, `Until I end it`. When time is up they're signed out |

They see only this project and anything you open in it, or only this terminal wherever you
move it.

If "Open in a browser or on your phone" is off, the button reads `Turn On and Make the Link`
and turns it on first. If the link's address opens only on this computer, the dialog says
so: someone elsewhere needs Tailscale turned on, on the Hub page.

While something is shared, its sidebar row and the header of each terminal a guest sees carry
a small sign: an eye where guests look, a keyboard where one can type. The same button lists
who it's shared with. **End** signs one out at once and stops their link, and `Share With
Someone Else` makes another link. Settings lists every guest on the Hub page. The window
names the guest after what's shared: `api guest`, then `api guest 2`. You can share only what
is on this computer, not a project on another machine.

### Sharing with someone who isn't on your network

A client outside your network or tailnet can't open that link. In the dialog, set **Where
they are** to `Anywhere`. Then **What they can do** is `Only look`, and **For how long** is
`For an hour`, `For a day` or `For a week`: a public link always ends, a week at most.

Press `Open a Public Link`. It has `isc hub` answer to this computer's Tailscale name at its
guest door (`isc hub --guest-name`, which restarts it and drops no paired device), makes the
guest (`isc hub device add --public`), and opens the address (`isc hub public on`). Then it
shows the public link and its QR code. Whoever opens the link first gets in, and it works
once. Don't post it where others can read it.

- **What it exposes.** The address is Tailscale's, made by Tailscale Funnel on port 8443 of
  this computer's Tailscale name. Anyone on the internet can reach its sign-in page, and it
  shows up in public certificate lists and gets scanned. A stranger gets the page and nothing
  else; only someone with a link you made gets past it, and only to look at what you shared.
  Nothing of insensical's own listens on the internet, and nobody of ours is in between. Your
  own devices don't work at that address at all, so a lost phone or leaked code of yours is
  worth nothing there.
- **If it can't be opened, the dialog says why** and offers the fix: `How to Install`, `Sign
  In`, or `Turn On Funnel`. Something else Tailscale already serves on port 8443 is left
  alone. If a step fails, the guest it made is removed.
- **A `Public link open` sign** stands in amber in the bar, at the sidebar's foot, or over
  the window's corner. Press it to see what's shared, each with `End`.
- **To close it**, press the sign and then `Close Public Link`, or press `Close` on the
  `Public link` row of the Hub page. That's `isc hub public off`, as below. While the window
  is open, it also closes the link when the last public guest ends.

**Share from the command line**

```
isc hub device add --name sam --only project:api --stays 1d
isc hub device add --name kim --only pane:12 --rights look,type --stays 1h
```

That device is a guest. Send them the address it prints. You can also make a guest on the
page: **Settings**, **Your devices**, **Add a Device**, and under **What it sees** choose
**One project** or **One terminal**. See [Managing isc hub from the
page](#managing-isc-hub-from-the-page). `isc hub device ls` shows what each device sees:
`everything`, `only project 4 (api when made)` or `only pane 12 (claude in api when made)`.
`--json` has `scope`, `sees` and `reset`.

**What a guest sees.** With `project:api`, that project: its tabs and terminals, and anything
you open in it later. A terminal you move out is gone from their page. With `pane:12`, that
one terminal wherever you move it. Nothing else on this computer is listed or shown (no
other project or terminal, not who else is connected, not your settings or home directory)
except its name. They can scroll back through everything the terminal has shown, including what was
printed before you shared it.

**What a guest can do.** Look, and that's all unless you say `--rights look,type`. `arrange`
and `manage` are refused with `--only`: a guest never opens, closes, moves or renames
anything, and never changes a setting. A guest never gets notifications, the Settings screen,
the list of devices, or the means to make a device (their home-screen app's too). A guest looking at a terminal doesn't
mark it seen, so you're still notified.

> [!WARNING]
> A guest who can type has your account. Someone who can type in a terminal can read your
> files and run anything as you, here and wherever this computer can reach, including `isc`
> to see every other terminal. `--only` keeps their page to one project; it doesn't confine
> what they type. Share typing only with someone you'd hand your keyboard to. A guest who
> can only look runs nothing, so for them "only this terminal" is exact.

**Good to know**

- **A share follows the project's number.** `project:api` is looked up when you make the
  device. Rename the project and the guest sees the new name; call another project `api`
  later and the guest doesn't move to it. If two projects are called `api`, `isc hub device
  add` refuses and gives their numbers: say `--only project:4`. A terminal is always by its
  number, as `isc ls` shows it. It has to be open when you make the device.
- **Give it an end** with `--stays 1h`, `1d` or `7d`. Without it a guest stays until you
  remove it.
- **To end it now**, `isc hub device rm sam`. If you close the terminal or project instead,
  the guest has nothing left to see, and the device stays until it ends or you remove it.
- **A new terminal's number** tells a guest roughly how many terminals you've opened in all,
  never what they are.
- **If insensical's saved state is lost or can't be read**, every guest device shows as
  `ended` in `isc hub device ls`. Remove it and make a new one.
- **A guest's page** has a bar across the top saying what they are and when the share ends,
  and under it only what you shared: no Home, Settings, bell or notifications. They see each
  terminal at your size and colours, and can scroll, find, copy, and change the letter size
  on their own screen. **Leave** is in the menu at the end of the bar. When it's over, the
  page says so and to ask for a new link.

**Share from the command line to someone outside your network.** Add `--public`, then open
the address:

```
isc hub device add --name sam --only project:api --stays 1d --public
isc hub public on
```

This puts an address on the public internet that shows that one project or terminal to
whoever has the link. Read these limits first.

- **It's look only.** `--rights look,type` is refused with `--public`. To type together,
  share on your own network.
- **It ends within a week.** `--stays` is required, 7 days at most. The link pairs one
  browser, for ten minutes, unless you say `--uses 2` or `--expires 1h`. `--uses any` and
  `--expires never` are refused.
- **The address is Tailscale's.** `isc hub public on` asks your own Tailscale to open it with
  Funnel, at `https://your-machine.your-tailnet.ts.net:8443`. Anyone can reach its sign-in
  page; see **What it exposes** above.
- **Close it with one command.** `isc hub public off` removes every public device, signs them
  out, and takes the address away. `isc hub device rm sam` ends one. When the last one ends,
  an open window closes the address; with no window open it stays with Tailscale until you
  run `off`. If Tailscale won't close it, `off` still removes the devices, says what
  Tailscale said, and fails, so you know to run it again.

Start `isc hub` with the name Tailscale gives this computer, as `isc hub --guest-name
desk.example.ts.net`. `isc hub public on` tells you if it's missing, and gives the link to
turn Funnel on if your tailnet doesn't allow it yet. Without Tailscale you can point a tunnel
of your own at `127.0.0.1:7434`, but whoever runs a tunnel that ends the encryption reads
everything through it, the link included. `isc hub device ls` marks these devices `public`.

**Check a public address.** `isc hub public status` says whether the address is open and for
which devices, open with nothing shared, closed, not known because Tailscale isn't answering,
or held under a name this computer no longer has. It succeeds when the address is open and
fails otherwise, so a script can ask. `--json` always succeeds and has `state`, `open` (null
when Tailscale can't be asked), `address`, `port`, `leads_to`, `devices` (each with `name` and
`ends`), `record` and `record_without_device`. `isc hub status --json` carries the same under
`door`.
### Your other machines, through this computer

Let a device reach the machines `isc host ls` lists, through the computer `isc hub` runs on:

```
isc hub device add --name phone --far
isc hub device set phone --far
isc hub device set phone --no-far
```

The second and third give `--far` to a paired device and take it back.

- It's all your machines or none, with the rights the device has here.
- `isc hub` reaches a machine the way the window does: your own `ssh`, running `isc proxy`
  there. The other machine needs only `isc`. The `ssh` forwards nothing, whatever your
  `~/.ssh/config` says.
- Only a device that may type can have `--far`; one that only looks can't. **A guest never
  can**: `--far` with `--only` or `--public` is refused, and a guest's browser isn't told
  you have other machines.
- `--no-far`, removing the device, its time running out, or taking the machine out of the
  settings closes what the device has open there.
- `isc hub device ls` marks these devices `and your other machines`.
- `ssh` runs only while a browser has a terminal of that machine open, or a device with
  `--far` has notifications on: see [Notifications on your
  phone](#notifications-on-your-phone).
- A machine needs the same insensical version. A name with anything but letters, digits,
  `-`, `_` and `.` isn't offered to a browser.

**What the page shows.** On such a device the page lists your other machines too:

- Each machine is a heading over its projects: this computer first, then the others in your
  settings' order. The arrow only hides its rows; the machine stays connected and counted.
  A device without `--far`, and a guest, see nothing about other machines.
- The page connects to every machine on its own and starts nothing there. If a machine's
  server isn't running, its heading says so, with **Start** if the device may arrange.
- Home and the counts cover every machine. Each card says which machine it's on, and an
  answer goes there. A machine you can't reach shows its heading and why.
- A terminal on another machine has a chip in its header with the machine's icon and name.
- `?pane=3&at=atlas` is terminal 3 on `atlas`. A notification about another machine's
  terminal opens that machine and lands on the card.
- **Devices**, **Add a Device** and the page's settings are this computer's. You can't
  share, make or move a project or terminal on another machine from the page.

**When a machine has a problem**

- **Out of reach.** The heading says so, its terminals dim, and what you type there isn't
  sent. The page keeps trying.
- **Needs a password.** Nothing retries. Fix it as "When the machine can't be reached" says
  under [Other machines, over ssh](#other-machines-over-ssh), then press **Try again**.
- **Another version.** Run `isc upgrade` on the older side, then `isc restart-server`
  there. The page looks again by itself every 30 seconds at most, and when you come back to
  it. **Try again** looks now. If the page is older, it loads a newer one from its hub, or
  shows **Reload** if you may be typing. If it still says another version, it doesn't load
  again.
- **"Newer than this page" or "older than this page".** The computer you paired with has
  another version than the page. Do what the line says.
- **"The insensical running on" your computer "is older".** Run `isc restart-server` on
  that computer.
- **Closed: it sent what no machine sends.** That machine sent something no insensical
  sends, or listed more than 4,096 terminals, tabs or projects, and the page shows nothing
  of it. Fold it and open it again to try once more. If it says so again, don't trust that
  machine until you know why.
- What `ssh` said shows as one line of at most 300 characters, and can include your user
  name and the machine's address.

### Managing isc hub from the page

A browser paired as a device that may do everything, or at least change settings, can do
what `isc hub device`, `isc hub push`, `isc notify` and `isc clients` do. Open **Settings**
from the menu under your device's tile (on a wide screen, the settings button). Other
browsers aren't shown it, and the server refuses if they ask. It covers the computer `isc hub` runs on.

- **This computer**, **Your devices** (with **Add a Device**) and **Notifications on your
  devices**, where **Send a Test** says for each browser whether its push service took it.
- **Alerts when away**: where the server tells you when nobody is looking, either ntfy (a
  server, a topic, and a token if needed) or another web address. Turn off **Alert Me Only
  When I'm Away** to be alerted every time. It has a test, and under **More Options** the
  rest, including a command.
- **Connected now**: what is connected, what it may do and when it connected (`connected
  1h ago`), each row naming the machine first, such as `arch · App` or `kitchen tablet ·
  Browser`. **Disconnect** asks first, then ends one with all its connections, as `isc
  disconnect` does. This page's own row and **Hub notifications** (how the hub tells your
  phone) have no button.

Nothing else of the server's settings changes from the page. A token or password is never
sent back, only its last few characters; **Clear** takes it out. An address is shown
shortened: **Change** empties the field so you can type the whole address.

**Add a device from the page**

1. Press **Add a Device**.
2. Enter a name and choose what it may do: everything, look and type, or only look.
3. Choose how long it **Stays paired**: until you remove it, 1 hour, 1 day or 7 days. Under
   More Options, set how many devices the code pairs and for how long.
4. Press **Add**. You get a code to scan and the link, which is this page's own address.

A new device sees every terminal on this computer unless you change **What it sees** to
**One project** or **One terminal** and pick which. It's then a guest: see [Sharing one
project or one terminal](#sharing-one-project-or-one-terminal). A guest can **Look** or
**Look and Type**, and starts on Look, ending in 1 day. **Add** stays dim for Look and Type
until you press **Let Them Type**.

Good to know:

- You can't make a device that may do more than this browser may.
- At most six a minute in all, and three from one browser.
- A device never stays paired longer than the browser that made it.
- **Everything** is for devices that are yours: a device that may manage can run programs
  as you.

**The device list.** The device this page is paired as comes first, marked "this device".
Each row shows what it may do (for a guest, what it sees, marked "guest"), when it was last
used, how many browsers it paired, and how long its code or the device has left. A device
that ends is gone, and a page paired as it is signed out.

A device not used for 60 days says "not used for" and how long, in the accent colour, here,
in the window's list and in `isc hub device ls`. Nothing ends by itself. If you don't know
the device, press **Remove** or run `isc hub device rm NAME`; `isc hub log` says when it
paired.

**Pair Again** shows a new code for a device. **Remove** asks once, then ends it at once,
like `isc hub device rm`; on the device this page is paired as, it signs this page out.

A choice of two shows both side by side: tap one, or use `Left` and `Right`. A choice of
more opens a list: tap it, or press `Space`, `Enter` or an arrow key, then pick; `Esc`
closes it.

### Reaching isc hub from another device

`isc hub` listens on this machine only. `isc hub setup` offers the ways below and sets up
the one you choose.

**ssh**

```
ssh -L 7433:127.0.0.1:7433 you@this-machine
```

Then open `http://127.0.0.1:7433` on the device that ran `ssh`. It pairs with a code like
any other.

**Tailscale**

Tailscale must be installed, running and signed in on this computer, with MagicDNS and
HTTPS certificates turned on for your tailnet (under DNS in its admin console). That puts
your machines' names in public certificate lists.

```
isc hub tailscale on
```

This starts `isc hub` if needed, has it answer to this computer's Tailscale name, and has
Tailscale serve it on port 443 of that name, to your tailnet. It prints the address, such
as `https://desk.example.ts.net`, and what happens after a restart (see **Keep it
running**). If no device is paired yet, it ends with `isc hub device add --name phone`.

- If Tailscale asks for something at a link, it prints the link and stops. Turn it on
  there, then run the command again.
- If Tailscale isn't installed, signed in or answering, it says which and changes nothing.
- If Tailscale already serves something else on port 443, it leaves it alone, except a
  mapping to a port nothing answers on (a 502), which it replaces.
- `isc hub tailscale off` takes away the mapping `on` made, and nothing else.
- `isc hub tailscale status` ends with 0 only when `isc hub` is served. `--json` always
  ends with 0 and has `state` (`on`, `off`, `absent`, `signed out`, `silent`, `taken` or
  `mismatch`), `address` and `serves_port`. It's the same as the Tailscale switch on the Hub
  page of the settings.

By hand: `tailscale serve 7433`, then start `isc hub --name desk.example.ts.net` and add
the device with `--url` and that address.

**Keep it running**

```
isc hub start
```

This turns the hub on and keeps it running, and says each thing it did. With systemd for
your user, it does only what's missing, in this order:

1. Writes `insensical-hub.service` to `~/.config/systemd/user/` (or under
   `$XDG_CONFIG_HOME`), running the `isc` you ran. A service a package installed is never
   written over.
2. Switches the service on and starts it. A hub running on its own is restarted from the
   service with the same settings and port.
3. If your user's services don't run with nobody logged in, runs `loginctl enable-linger`.
   If you aren't allowed to, it tells you to run `sudo loginctl enable-linger NAME`.

Run again with everything in place, it changes nothing. The service runs a plain `isc hub`,
which uses the settings the hub keeps. Change them with `isc hub restart --name
desk.example.ts.net`, not in the unit. A package installs the unit but turns nothing on;
`systemctl --user enable --now insensical-hub` does.

On a Mac, it writes `~/Library/LaunchAgents/com.insensical.hub.plist` for launchd, which
starts the hub now, at each login, and again if it ends any way but by `isc hub stop`. The
log is `~/Library/Logs/insensical/hub.log`, which `isc logs --hub` reads. With no one logged
in to the Mac's screen (such as over `ssh`), it starts `isc hub` in the background instead,
and opening the window starts it again.

| Command | What it does |
|---|---|
| `isc hub stop` | Stops the hub now and turns it off: the service is switched off, and the window doesn't start it again. A service file is left for the next `start`; on a Mac the file in `~/Library/LaunchAgents` is removed. Lingering is left as it is: `loginctl disable-linger` is yours to run |

A Mac that sleeps can't be reached, so insensical keeps it awake whether or not a hub runs,
unless you turn off `keep-awake` ([Settings](#settings)).

**Headscale, or a proxy of your own.** Point it at `127.0.0.1:7433`, with your own
certificate. It has to speak TLS to the browser, pass the `Host` and `Origin` headers on
as they came, and pass WebSockets. Start `isc hub` with `--name` and the name the browser
will ask for.

**A public address, for a guest.** `isc hub public on` has Tailscale Funnel open one, to a
second door that `isc hub` keeps at `127.0.0.1:7434` (`--guest-port` changes the port, but
not to the hub's own). The door is open only while a device made with `--public` exists,
and lets in only those devices, who can only look. It answers to the names you give with
`--guest-name` and to `127.0.0.1`, not to `--name`'s names or `localhost`. A key paired at
one door is nobody at the other. See [Sharing one project or one
terminal](#sharing-one-project-or-one-terminal).

**What the hub accepts.** `isc hub` answers only to its own names: this machine's
addresses, `localhost` and each `--name`. Asked by any other name it gives nothing, not
even the page. `--listen 0.0.0.0` is refused unless you also give `--tls-cert` and
`--tls-key`, a certificate and its key as PEM files, and then it speaks `https` only. Over
`ssh -L`, `ssh` does the encrypting; over Tailscale, Tailscale does.

**Other accounts on this machine can reach the port**, where they can't reach the daemon's
socket. Without a device's key they get the page and nothing else.

### On a phone: Home

**Home** shows what needs you right now, and what's running under it. Your machine's name
and the bell head it.

The bar at the bottom has three tabs: **Home**, **Everything** and **Activity**. Each keeps
where you left it. Tap the tab you're on to go back to its top.

Under **Needs you** is a deck of cards, one for each pane that wants you, most urgent first:
waiting, then failed, then finished. You see one card at a time, with the next two peeking
out under it and your place, such as "1 of 4". Swipe sideways or press the arrows for the
next; tap a card that peeks to bring it forward. To answer one:

1. Read the question in large type. Under it is the foot of the pane's live screen, so you
   can see the choices the agent drew. Tap it to open the pane.
2. Press a key under the card, or write an answer in the line.
3. The card says what was sent. When the agent goes back to work, the card goes.

| Under the card | What it does |
|---|---|
| `Enter`, `y`, `n`, `1`, `2`, `3`, `Esc` | Each sends that key and nothing else. |
| The line | Type or dictate, then press the arrow. It's sent as typed, then `Enter`. |
| Password field | Hides what you type, with `Enter` and `Esc`. |
| **Open the pane**, **Seen** | For a pane that only failed or finished. |

With nothing waiting, the deck becomes **All clear**: cards of how things stand. Swipe or
press the arrows to go through them.

| Card | What it shows |
|---|---|
| **Agents now** | A ring of your agents by state: at work, needing you, done, failed, at rest. Under it, how many commands are running and how many shells are at a prompt. |
| **Projects** | Each project, on each machine, with a block per pane coloured by its state. |
| **Longest at work** | The pane at work longest and for how long, and the next two. Tap one to open it. Shown while something is at work. |
| **Machines** | Each machine and whether it's reachable, with **Start** for one whose server isn't running. Shown when you have more than one machine. |
| **Meanwhile** | A short line to smile at, first in the deck. The die gives you another. **Share** makes a picture of the line in your theme's colours: on a phone it opens the share sheet, where you can pick X; on a computer it downloads the picture and opens a post on X for you to add it to. |

**Running now**, under the deck, has a card for each project with something at work, and a
row in it for each pane at work with what it's doing and for how long. Tap a row to open
the pane. On a wide screen the cards stand side by side, two to six as the width allows.

**Everything** lists your projects in a group for each machine. Each row says what its panes
are doing, like "1 needs you · 1 working". A machine that's out of reach says so, with
**Start** or **Try again** where that helps. **Search** keeps only the projects whose name,
or one of whose panes' names, has what you typed. Tap a project to open it: a group for
each tab, and a row for each pane with its state, how long it has waited and its mark. Tap
a pane to open it.

**Activity** is one list of the panes at work or with something for you, by the rules in
"Showing only activity" under [The sidebar](#the-sidebar): what needs you first, then
what's working, then what finished.

The number on **Home** counts panes that need you (waiting and failed, not finished). The
page's tab and the home-screen icon's badge show it too, and each notification brings the
count, so the badge keeps up while the page is closed. A joined machine's panes are counted
as of its last notification.

### A pane in the browser

Tap a pane to open it at your screen's width. Tap it again for the keyboard.

- **Scroll back** by sliding down at the top. More history arrives each time you reach it.
- **Resize the letters** by pinching.
- **Copy** by holding a finger on a word, dragging to select more, and pressing **Copy**.
  **Copy everything**, under `…`, copies all the pane holds.
- **Search** with **Find**, under `…`.
- **Keep the screen on** with the switch under `…`, so it doesn't dim while you watch. It works in home-screen apps on iOS 18.4
  and later, on Android, and in desktop browsers; elsewhere the switch isn't shown. It's one
  choice for this browser, and lets go when you leave the pane or the page is hidden.
- **Open a web address** by tapping it. A sheet shows where it really leads, with **Open**
  and **Copy**. Only `http` and `https` open. With a mouse, hold `Ctrl` (`⌘` on a Mac) and
  click.
- **With a keyboard**, `Ctrl+Shift+C` copies what you've selected with the mouse and
  `Ctrl+Shift+V` pastes (`⌘C` and `⌘V` on a Mac).

**The bar of keys** works with the phone's keyboard open or closed: `Esc`, `Tab`, `Ctrl`,
`Alt`, the arrows, `Ctrl+C`, `Shift+Tab`, `Shift`, `/`, paste, a pencil and `Return`.

- `Return` sends one Enter each press, and doesn't repeat if you hold it.
- `Ctrl`, `Alt` and `Shift` hold for the next key and work together. Press one again to let
  it go. `Ctrl+C` ignores a held `Shift`.
- `Shift` then `Return` sends Shift+Return, never a plain Return. A program that doesn't
  know it may ignore it, or show characters such as `[27;2;13~`.
- The pencil opens a line you can type or dictate into, sent whole.

**Add photos and files:**

1. Tap the paperclip in the pane's bar and choose what to add. On an iPhone you can also
   take a photo there.
2. Wait for the ring to fill. **Cancel** on the card drops a file.
3. Type your question and press `Enter` yourself.

Each file (50 MB at most) is kept on the pane's machine, in `.insensical-uploads` in the
pane's directory, and its path is typed at the cursor with a space after it, as `isc
upload` does.

**Fit panes to your screen.** The button beside `…` (also **Give the size back** under `…`)
switches whether the pane has your screen's size. Leaving the pane gives it back. **Fit
panes as they open**, in the page's menu, makes it the default; the browser remembers it.

When the machine is far, what you type is drawn at once, a little fainter, until the
program shows it: see "Typing on a far machine" under [Other machines, over
ssh](#other-machines-over-ssh).

A device that only looks has no paperclip and no fit button.

### On a wide screen

From 900 pixels wide, a column at the left holds your machine's name, the bell, your
device's tile and the settings, and under them **Home**, **Everything** and **Activity**.
Beside it is Home, or the pane you opened.

- **Everything** and **Activity** open in the column as on a phone. **Back** leads back.
- **Click a pane's row** to open it beside the column, in its tab, with the tab's other
  panes where its layout puts them, each live. Which tab you look at is your browser's own
  and doesn't change what's in front at your desk.
- **Click a pane** to type in it. The button at the end of its header makes it fill the tab,
  and puts it back.
- **The bell** opens what you were told, and asks your browser first where notifications
  are off. **The settings button** opens Settings, for a device that may do everything.
- **The panes fit your screen by themselves** when a tab is shown, resized, or returned to.
  A device that only looks leaves the sizes alone. **Fit panes as they open** in the page's
  menu turns this off. Leaving the tab gives the sizes back.

A device that may arrange can also drag the border between two panes (`Escape` while you
hold it puts it back), or drag a pane by its header onto another: in the middle the two
swap, near a side the pane takes that half. On a touch screen, hold the header first.

**Text Size**, in the menu under your device's tile, changes every pane in this browser:
`−` and `+` move it a pixel, between 9 and 28, and **Reset** goes back to the window's size
(a phone's own 14). Pinching changes the same size.

**Fonts.** Letters use your `font-family` and `font-size` settings. A browser without that
font uses the first of `JetBrains Mono`, `Cascadia Mono`, `SF Mono`, `Menlo`, `Roboto
Mono`, `Consolas`, `Liberation Mono` and `DejaVu Sans Mono` that it has.

### Adding the page to your home screen

From the home screen the page opens full screen, like an app.

1. On an iPhone or iPad, in Safari, press **Add** where the page offers the home screen.
   The page loads again with a code in its address. Then tap the share button and **Add to
   Home Screen**. On Android, in Chrome, tap `⋮`, then **Add to Home screen** or **Install
   app**.
2. Open the page from the new icon. On an iPhone it pairs itself by that code, once.

On an iPhone the app has storage of its own, so it's a device of its own: see "A home-screen
app is a browser of its own" under [In a browser](#in-a-browser). A code nobody used ends
after 10 minutes, and Safari offers the home screen again.

After you update insensical, the page updates itself the next time you open it, or shows
**Reload** if you're typing.

`isc hub` follows your daemon to a new version once you've restarted the server, keeping
its port, so paired devices and the Tailscale mapping carry on. A joined machine dials its
hub again; until it has, the page says **Not connected**. `isc hub restart` does it by hand.

If the hub can't be reached, see [When the page can't open](#when-the-page-cant-open).

### Notifications on your phone

The page can tell your phone when a pane waits, fails or finishes while the page isn't in
front of you.

1. On an iPhone, add the page to your home screen first and open it from there.
2. Make sure the page is on `https`: `tailscale serve` gives you that, and so does a
   certificate of your own. Over `ssh -L` the address is `http://127.0.0.1`, which a browser
   also allows.
3. Press the bell, or **Tell me** when the page offers after your first answer, and allow
   your browser's question. If you don't, notifications stay off; allow them later in the
   browser's settings for the site.

With notifications on, the bell opens **Notifications**: what needed you, finished or
failed since the page opened, newest first, each row saying which pane, project and (if not
this one) machine, and how long ago. Tap one to open its pane, or its card if it still needs
you. **Clear** empties the list; a reloaded page starts empty too.

A line at the foot shows what stops an agent, such as a usage limit, and when it began. Open
it for its panes, or choose **It works again** if it's working.

You're told what the daemon tells on your computer: the machine's name, the state, and the
program's words. What you've muted stays quiet. Press one and the page opens at that pane's
card. You aren't told while the page is open in front of you.

**When your phone is told**

- A question reaches your phone if it still stands 2 minutes after your computer told you,
  or 1 minute if no window or `isc tui` is open. If your computer can't show it, your phone
  gets it at once.
- **Linux, locked screen.** If your screen is locked, a question reaches your phone after 1
  minute. It's read once, when that minute is up, and only while you have a window open
  and haven't used insensical since. It's your own session's lock, if logind sees it as
  local, active and on a seat. GNOME and KDE set it; some lockers don't, and then the usual
  times apply. Any program you run can set it, so the most it does is bring a question
  forward by a minute.
- **Wayland, idle.** If your compositor supports `ext-idle-notify-v1`, insensical can tell
  when you haven't used the keyboard or mouse for 3 minutes. It only checks while news
  waits, and can only make news sooner: a question after 1 minute, a failure or other news
  after 3 instead of 5. A finish isn't sped up.
- Everything else that needs you waits 5 minutes. A finish goes to your phone only if you
  used a phone page last, and then waits 5 minutes too.
- If you used insensical on your phone last, it's told first, and your computer after the
  same wait.
- Using insensical where you were told starts the wait again. So does opening your first
  window or closing your last one, but a lost connection doesn't. Seeing the pane or
  clicking its notification ends it. Closing a desktop notification counts only on a
  desktop that tells a closing from a timing out. A question in the pane in front of you
  still reaches your phone, unless you use insensical before the wait ends.
- An update doesn't change this: what's waiting is still told at its time, and what was told
  still stands, with the same count on your phone, and isn't sent again.
- If a pane asks something else before you answer, your phone gets the newest question with
  no new alert, and the wait goes on from the first question.
- A question, failure or finish is over when its pane goes on or closes. What `isc notify`
  says, or a program's own notification, can still reach your phone after its pane closes.
  If the pane itself was waiting for your reply, it's over with that question.

**What arrives**

- Each computer's news is one notification: its most important news, and how much more
  there is. A newer one replaces it if your phone allows that.
- A question is sent at once. Other news waits until 5 minutes after that computer's last
  notification, and isn't sent if it's over by then.
- If your phone is off, a finish is kept for 10 minutes and other news for 12 hours.
- If the phone's notification service can't be reached, the hub tries again after 10
  seconds, 30 seconds and 2 minutes, then every 5 minutes, for up to 12 hours. It stops if
  the news is over, if you open the page on that phone, or if the hub loses its link to that
  computer; if the news still matters when the link is back, it's sent then. If the hub
  restarts, it sends again only what may not have reached the service, if it still matters.
- If a joined machine's link to the hub is lost, nothing is sent from it until the link is
  back, and then only what still matters. An older version on either end can't do this, so
  what was lost with the link stays lost.
- Rarely, you may get a notification twice, or two for one computer the hub reaches in two
  ways.
- On an iPhone with iOS 18.4 or later, a notification still arrives when iOS has cleared
  the page's stored data. If you turned notifications on before your hub was updated, turn
  them off and on again for this.

Turn notifications off under your device's tile. **Forget This Browser** and `isc hub
device rm` turn them off too.

**Who hears what:**

- **This computer's panes** reach any device with notifications on.
- **Machines of `isc host ls`** reach a device made with `--far`, with the machine's name
  first in the title.
- **Machines joined to your hub** reach every device paired with the hub that has
  notifications on. No `--far` needed, and you can't turn off one joined machine and keep
  the rest.
- A guest hears of nothing.

> [!NOTE]
> While a device with `--far` has notifications on, `isc hub` keeps one `ssh` open to each
> machine of `isc host ls`, about 20 MB a day each. On a laptop on battery or a metered
> connection, that's the cost. It ends when the last such device turns notifications off or
> loses `--far`.

**Privacy.** Notifications go through your browser maker's push service (Apple's, Google's
or Mozilla's), encrypted for your browser before they leave your machine. The service sees
that something was sent, when, and how urgent it was. The server posts only to an `https`
address on port 443 whose name resolves to public addresses, and follows no redirect.

| Command | What it does |
|---|---|
| `isc hub push ls` | Lists the browsers that get notifications, and marks the ones that hear your other machines. With `--json`, each names its device as `device`. |
| `isc hub push test --at NAME` | Sends a test as from that machine, to the browsers that hear of it. |

**Your device's tile**, at the top right, opens **This browser**, laid out like a phone's
own settings:

- **Icon**: one of five pictures.
- **Theme**: **Appearance** is **System**, **Light** or **Dark**. **Terminals** is **Same
  as Page**, **Light** or **Dark**, so a light page can have dark terminals. Under these you
  pick a dark theme and a light theme from the ones that come with insensical. Both start
  as `fjord`.
- **Notifications** and **Fit Panes as They Open**, as switches.
- **Text Size**, for the terminals in this browser only.
- **Machines**: each machine this browser reaches and whether it's online. The hub's own
  machine is tagged **Hub**.
- **Settings on desk** (your computer's name), for a device that may manage.
- **Forget This Browser**.

### When the link drops

If your connection fails, the page keeps what it last showed and reconnects by itself, at
once when you come back to the page or your phone comes back online. For the first 5
seconds it says nothing. You can still scroll back, select and copy.

After that, a small line under the top bar says **Reconnecting to desk** (with your
computer's name in place of `desk`), and the page dims a step. Other machines you reach are
named in the same line, as **Reconnecting to desk and atlas**. A machine's panes say so too.

- After about 25 seconds it says **Can't reach desk**, with **Try again** to retry now. At a
  Tailscale address it adds **Is Tailscale on?**, and after a minute it says when it last
  heard from the machine.
- With your device offline it says **You're offline**.
- When the link is back the line goes away.

**Nothing you type blind reaches an agent.** What you type arrives within a couple of
seconds or never, and nothing is kept to send later. An answer you press on a card while the
link is lost isn't sent: the card says **Not sent** and stays unanswered, so read the
question again and answer then. A line you wrote stays in its field. A change that arrives
late (removing a device, a setting) isn't made, and the page tells you to try again.

If the page says the link is lost on a link that works:

- A link slower than about a second and a half there and back is too slow to type over.
- A proxy in front has to pass WebSocket messages on as they come.
- **Not connected · this page is older than its server: load it again** means your browser
  kept an older page. It reloads by itself; reload it yourself if it doesn't.

### When the page can't open

If the hub can't be reached when you open the page, you see a page that says why, instead
of a blank screen:

- **You're offline**: your phone or computer has no connection at all.
- **Can't reach** and your machine's name: you have a connection but not to the hub.
  Tailscale is off, you're on another network, its name can't be looked up, or `isc hub`
  isn't running. `isc hub check` on the hub's machine says which, as far as it can see.

It shows after about 4 seconds at most. It tries again by itself, after 2, 4, 8 and then
every 15 seconds, and when your connection comes back; **Try again** tries now. When the
hub answers, the page opens. It shows only once you've opened the page from the hub at least
once in that browser.

### The page's addresses

| Add to the address | Opens |
|---|---|
| `?pane=3` | Pane 3 straight away |
| `?card=3` | Pane 3's card |

A finished or failed pane is marked as seen when you press or type something in it, not
when the address opens. A device that only looks never marks a pane as seen.

### Running isc hub all the time

`isc hub start` keeps it running: see **Keep it running** above. On Linux, a package
installs a user unit that nothing turns on:

```
systemctl --user enable --now insensical-hub
```

### Limits in a browser

- **Machines.** A device made without `--far` shows only the machine `isc hub` runs on.
  Make it with `--far` to see machines named with `isc host add`, or run `isc hub` on each.
- **Changes.** You can't open, close, split, minimize or rename anything, and only a device
  with `arrange` moves panes. Settings changes only what [Managing isc hub from the
  page](#managing-isc-hub-from-the-page) lists.
- **Keys.** The browser keeps `Ctrl+W`, `Ctrl+T`, `Ctrl+N` and the like for itself.
- **Selecting.** A phone's own selection handles don't appear over a pane. Hold a finger
  still to select.
- **Drawing.** Kitty graphics aren't shown. No sound is played.
- **Paths.** A press on a path in a pane does nothing.
- **Devices.** Everyone who pairs by one device's code is the same device to the server. To
  give someone less, share one project or one terminal instead.
- **Encryption.** `--tls-cert` and notifications need an x86-64 processor from about 2014
  or later, or on arm64 one with the AES and SHA-2 extensions, which a Raspberry Pi 4 lacks.
  On those, put a proxy in front.

### Joining another machine to your hub

Another computer of yours can join the `isc hub` your browser goes to, and your devices
then reach it at the hub's address. The joined machine doesn't listen on the network: its
`isc hub` dials the hub. What a device and that machine say to each other is sealed, so the
hub can't read it, except notifications, which the hub reads to tell your devices.

Join to the hub that's on most. When it's off, your devices can't reach this machine at all,
and nothing it notices is sent to your phone.

**Join a machine to your hub:**

1. On the hub, name the machine:

   ```
   isc hub invite studio
   ```

   It prints a line: the hub's address, then `#j1.` and letters. In the window, **Invite a
   Machine** on the Hub page gives the same line. It joins one machine, within ten minutes.

2. On the other machine, open Settings > Hub, press **Join a Hub** and paste the line. Or
   run `isc hub join` and paste the line. It isn't shown as you paste it, and it's never an
   argument, so it stays out of your shell's history. From a script, give it on standard
   input.

   Devices you'd paired at that machine's own address are removed, and so are its public
   links, since a joined machine has no guest door. It says how many. Guests you made there
   stay.

3. Run `isc hub status` there to see which hub it's joined to and whether it's connected
   (`joined` in `--json`: `address`, `name`, `since`, `connected`).

Give the hub an address the other machine reaches: its Tailscale name from `isc hub
tailscale on`, or yours with `--url https://desk.example.com`. Over `https://` the
certificate must be one a public authority signed, as Tailscale's are.

Good to know:

- Three wrong tries close the invite.
- A hub with machines joined to it can't join another hub. Remove them first with `isc hub
  machine rm NAME`, or **Remove** on the Hub page.
- `isc hub join` checks that the server at that address has the key the line names, and
  stops with nothing changed if it doesn't.
- It starts `isc hub` on the joined machine if it isn't running. If that fails, the join
  still holds and you run `isc hub` yourself.
- Hub-only commands are refused on a joined machine: `isc hub open`, `invite`, `machine`,
  `ban`, `unban`, `tailscale on` and `public on`. Run them on the hub, or `isc hub leave` to
  make this machine a hub of its own. `status`, `stop`, `leave`, `rekey`, `device` and
  `push` work as ever.

**Your devices reach it.** A device paired with the hub reaches every joined machine, with
what it may do on the hub. There's no code to make on the joined machine. Remove a device on
the hub, or change what it may do, and it's so on every joined machine at once. A guest sees
only the project or terminal you shared, and none of the joined machines.

A joined machine doesn't pair your devices itself: `isc hub device add` there says to pair
the device with the hub. It can still share one project or terminal of its own with a guest,
by `isc hub device add --only` or `isc hub open`, and that code is at the hub's address. If
the hub can't reach this machine, you're told above the guest's code: either it isn't joined
any more (join it again with `isc hub invite` and `isc hub join`), or it isn't connected
right now (check that insensical runs there, and the network).

**It appears on your page by itself.** A page paired with the hub lists every joined machine
after the hub's own heading, **online** or **not connected**. Press a heading to open it;
what you type in its terminals goes to it alone. **This browser** lists them under
**Machines**. A machine that's not connected stays in the list, dimmed. One taken away from
the hub, or that leaves it, goes from the list.

**Notifications from a joined machine** reach a device with notifications on, as "Who hears
what" says under [Notifications on your phone](#notifications-on-your-phone). A joined
machine sends only its own panes' notifications, not those of machines it reaches over
`ssh`.

**Add a device from another device.** A device that may manage a machine can add another
device by its key, from its page, with no code. The new device never gets more than the
device that adds it has: no right it lacks, no later end, and your other machines only if it
reaches them. `isc hub device ls` says "added by phone".

On the page it's **Approve a Device**:

1. On the new device, open the hub's address and press **Already paired a phone? Approve
   from it**. It shows a picture to scan, a link to copy, and three groups of four letters
   under **This device**. **Pair with a Code Instead** goes back to the field.
2. On a device that may manage, open **Settings**, then **Your devices**, press **Approve a
   Device**, and scan the picture or paste the link. Approve only for a device you're
   holding: anyone can send you a link.
3. Under **Check the Device**, look at the new device. If it shows the same three groups,
   turn on **The Same as on the Device**; **Approve** stays off until you do. A key someone
   else made shows other groups.
4. Name it and choose what it may do and how long it stays. **Only Look** is chosen first,
   and you're offered only what your own device may do. With machines joined to the hub,
   **On** chooses which one lets it in. If your device reaches your other machines, a switch
   gives the new one that too.
5. Press **Approve**. The new device's page goes on by itself.

A machine takes at most three devices an hour added this way, from all devices together. The
fourth is refused: add it at the machine with `isc hub device add`.

`isc hub device rm phone` lists the devices it added and asks whether to remove them too.
`--with-approved` removes them without asking.

**Take a machine or a device away:**

| Command | What it does |
|---|---|
| `isc hub machine ls` | On the hub, lists the joined machines, whether each is connected now (`connected` in `--json`), when each last dialled, and the `isc` version each reported and whether it's behind this one (`version`, `behind`). To update a machine, run `isc upgrade` on it, or `isc host put` if you reach it with `ssh`: the hub never updates one. `full` marks a machine that adds no more devices, which usually means it has turned bad. |
| `isc hub machine rm studio` | Cuts the machine off at once. It joins again only by a new invite. Its id works too. |
| `isc hub ban ID`, `isc hub unban ID` | On the hub, carries nothing more for a device, by its id as `isc hub device ls --json` shows it. Each machine still lists it, and the devices it added aren't banned: run `isc hub device rm NAME --with-approved` on each machine. `unban` lifts a ban. |
| `isc hub leave` | On a joined machine, leaves the hub, which drops it at once. If the hub can't be reached within a few seconds, the machine leaves anyway and prints the command to run on the hub: `isc hub machine rm` and this machine's id. It then listens as a hub of its own, and each device pairs again at its own address. |
| `isc hub rekey` | Gives a machine a new hub key, machine key and id, for when someone else may have got its `hub` folder. It says what will end and asks first; `--yes` skips the question, and "no" makes no new keys (4). See [If a device or computer is lost](#if-a-device-or-computer-is-lost). |

**Move the hub to another computer.** A new hub starts empty, and nothing follows it by
itself. The devices you paired, the machines joined, each device's notifications, and the
hub's settings (its names, port, address and certificate) stay with the old hub. The address
changes too. Programs keep running on every machine all the while.

1. **Make the new computer the hub.** Run `isc hub setup` there and choose the hub, with an
   address the machines reach.
2. **Move each machine.** On the machine, run `isc hub leave`, then `isc hub invite studio`
   on the new hub and `isc hub join` on the machine. If the old hub is off, `leave` still
   works and prints an `isc hub machine rm` line: run it there when that hub is next on.
3. **Pair each device again.** Run `isc hub device add --name phone` on the new hub, open
   the new address on the device and use the code. Turn its notifications on again.
4. **Retire the old hub.** Run `isc hub stop` there. To keep the computer as a machine,
   first run `isc hub machine rm NAME` for each machine `isc hub machine ls` still lists,
   then `isc hub invite desktop` on the new hub and `isc hub join` there. Joining removes
   the devices paired at the old hub. If the old computer is lost, see [If a device or
   computer is lost](#if-a-device-or-computer-is-lost).
5. **Check.** On the new hub, `isc hub machine ls` and `isc hub device ls` list what you
   moved. On each machine, `isc hub status` says it's joined and connected.

**Don't copy the hub's folder to the new computer.** The copy is a second hub with the same
key, devices, codes and machines, and nothing can tell the two apart. If you did, delete the
copy. If someone else may have got it, do the steps in [If a device or computer is
lost](#if-a-device-or-computer-is-lost).

**Security.**

- If the hub can't read `members.json` (a file you edited badly, or one closed to you), it
  says so in its log and changes nothing until it can. No ban is lifted by a file it can't
  read, and a hub that never read it carries nobody.
- A machine joins one hub. The hub carries a device only to machines that keep it, and a
  stranger only to a code that's open.
- The hub serves the page every device runs, so it's trusted as the page is: keep it on a
  computer of yours.
### What leaves your computer

This is what insensical's own programs send. Some are off until you use them. Programs in
your panes, and commands you set such as `notify-command`, send what they choose to.

| What | To whom | When | What they can read | Turn it off |
|---|---|---|---|---|
| The look for a new release | GitHub | A minute after the daemon starts, then about daily | Your version, system and processor, and your internet address | **Check for updates automatically** off, or `check-for-updates = false` |
| An update | GitHub | You press **Update**, or run `isc upgrade` or `isc host put` | The same | Don't. Each file is checked against a signed record |
| An alert when you're away | The web address you set in `notify-url`, `ntfy.sh` if you picked it | A pane waits, fails or finishes, and nobody is attached, or always if `notify-url-when` is `"always"` | The notification's title and words, and your internet address. Unless `notify-url-body` is `"text"`, also what happened, the pane's number, its project and program, and this computer's name. Any headers, token or password you set for it are sent too | `isc config reset notify-url` |
| A push to a device | Its browser's own push service, such as Apple's, Google's, Mozilla's or Microsoft's, from the hub | A pane waits, fails or finishes while the page isn't in front | That something was sent, when and how urgent, and the hub's internet address. The words are sealed for the browser | Notifications off under the device's tile, **Forget This Browser**, or `isc hub device rm` |
| The page and everything you do in it | Your devices, from the hub, at the address you chose | A device opens the page | Sealed between the device and the machine. The hub passes it on | `isc hub stop` |
| A joined machine | Its hub | While it's joined | The hub reads the version of its `isc hub` and the words of its notifications, and nothing else. It tells no device the version | `isc hub leave` on it |
| Tailscale | The `tailscale` program on this computer | You run `isc hub tailscale on`, or `isc hub public on` | What Tailscale itself sees. insensical only runs its commands | `isc hub tailscale off` |
| The public link | Anyone on the internet who has it | While a public device exists | Its sign-in page. The address shows in public certificate lists | `isc hub public off` |
| `ssh` to your other machines | The machine, through your own `ssh` | You open one, forward one of its ports, or run `isc` for it, or a device with `--far` has notifications on | What you do there. `ssh` seals it on the way | Don't open it. For a device, `isc hub device set NAME --no-far` |
| **Share** on a Meanwhile line | X, in your browser | You press it on a computer | The line's words, in a post you can still change | Don't press it |

### If a device or computer is lost

Do these in order.

**A phone or other device.** On the hub's computer, run `isc hub device rm phone`, or press
**Remove** on the Hub page of the settings or on the page's **Your devices**.

1. Every browser paired as the device is signed out at once, its notifications stop, and
   it reaches no joined machine.
2. `isc hub device rm` lists devices it added from its page (named `added by phone` in
   `isc hub device ls`) and asks. Say yes, or use `--with-approved`. A device added at a
   joined machine is kept there: remove it there too.
3. To make the hub carry nothing more for a device, run `isc hub ban ID`. The id is in
   `isc hub device ls --json`. Each machine still lists the device.
4. If a public link was open, run `isc hub public off`.
5. Remove the phone from your Tailscale list of devices. A device with the right to type
   could run programs as you, so change anything a pane might have shown it, such as a
   password.

It doesn't undo what the device already did or read. Programs it started keep running.

**A joined machine.** On the hub, run `isc hub machine rm studio`. `isc hub machine ls`
shows its name and id.

1. The hub cuts its connection and closes every circuit to it. It joins again only by a
   new invite. Your devices stay paired and stop listing it.
2. Its panes, history and `hub` folder stay on it. If you find it, run `isc hub rekey`
   before joining it again.
3. Take its `ssh` keys out of `authorized_keys` on your other machines, and remove it from
   your Tailscale list of devices. Lock or wipe it if you can.

**The computer that's the hub.** Whoever holds its files can run a hub your devices and
machines trust, and nothing you do elsewhere ends that. Move to a new hub:

1. Take the computer out of your Tailscale list of devices.
2. On each joined machine, run `isc hub leave`. If the lost hub can't be reached, the
   machine leaves anyway and prints the command to run on the hub. It then listens as a
   hub of its own again. Run `isc hub rekey` there, to be safe.
3. On each device, clear the site data of the old hub's address.
4. Choose a new hub with `isc hub setup`. Join each machine again with a new invite, and
   pair each device again.
5. Change the `ssh` keys that computer used to reach other machines.

**Someone else may have got your `hub` folder, and you still have the computer.** The
folder holds the keys your devices and machines trust. Someone could get it by breaking
into the computer, from a shared folder, from an old disk, or from a backup others can
open. If none of that has happened, you don't need these steps: your own private backup
isn't a reason.

Someone with the folder who can take your hub's place on the network can act as your hub.
New keys end that at your hub, but each machine joined to it trusts the old key until it
leaves, and until then that person can let devices in there.

1. Sit at the computer, or use `ssh`. Don't use a browser or go through a hub: that
   connection ends, and you need this computer to pair again. Make sure you can reach each
   joined machine (`isc hub machine ls`) without this hub too.
2. Run `isc hub rekey`. It names what will end and asks. Every pairing, open code and
   invite ends, the list of joined machines is emptied, and the key that signs
   notifications is replaced. Device names, what each may do, and bans are kept. If it
   says it isn't done, do what it says first.
3. If this computer had joined a hub, it leaves it. If it says the hub couldn't be told,
   run the command it prints on that hub, if this machine is still listed there. Until then,
   whoever has the folder can still act as this machine there.
4. Before you pair anything, run `isc hub device ls` and `isc hub device rm NAME` for any
   device you don't know. Check that `isc config get notify-url` is an address you set. If
   someone could type in your panes, treat the computer as broken into.
5. If it was a hub, run `isc hub leave` on **every** machine joined to it before you join
   any again, and do step 4 there. If someone could type in that machine's panes, run
   `isc hub rekey` there after `isc hub leave`.
6. If it was a hub, for one machine at a time run `isc hub invite NAME` on it, and `isc hub
   join` on the machine within 10 minutes. If it was a joined machine, run `isc hub invite
   NAME` on its hub and `isc hub join` on the machine.
7. Each browser that used the hub's address won't connect, and says the server's key isn't
   the one it paired with. Clear the site data of that address, or remove a home-screen app
   and add it again. This also ends its old notifications. Then run `isc hub device
   pair-again NAME`.
8. If you use your own certificate (`--tls-cert` and `--tls-key`), `rekey` keeps it. If
   its key may be exposed too, get a new certificate, have the old one revoked, and run
   `isc hub restart`.

**Good to know**

- `rekey` restarts a running `isc hub` with the new keys. If it can't, it stops it and says so.
- If `rekey` is interrupted, either nothing here has changed or the next `isc hub` command
  finishes it. A joined machine leaves its hub first, so the hub may have forgotten it even
  if nothing here changed. Run `isc hub rekey` again to put that right, or if you aren't
  sure. It first prints what's left to do on other machines; do it or save it before you
  answer no: a no makes no new keys, and the list isn't printed again.
- If an error names the `rekey` folder, do what it says. Don't delete the folder when the
  error says it holds the new keys.
- A running `isc hub` that nobody starts again ends by itself, normally within half a
  minute of its keys being replaced; until then it may go on with the devices and machines
  it knew. If `rekey` is paused or stuck (a disk that doesn't answer, say), run `isc hub
  stop`. A hub started by version 0.9.1 or older doesn't end by itself: run `isc hub
  restart` (for another server, use its `--socket`).
- Don't run `isc hub join` during `rekey`. If `join` failed, run `isc hub machine rm ID`
  on the hub for this machine's old id (`isc hub machine ls` shows it).
- Don't restore a `hub` folder from before `rekey`: it brings back the old keys and
  pairings. If you did, do all these steps again.
- The hub can't read what's sealed between a device and a machine, but it can read
  notification words. insensical can't lock or wipe a computer.

### The whole interface in a terminal

Run `isc` with nothing after it and insensical draws in the terminal you're in, with no
window. It's handy on a machine with no desktop, and over `ssh`:

```sh
ssh build-host -t isc
isc --host build
```

The first runs the interface on the other machine. The second runs it here, on the other
machine's daemon: see [Other machines, over ssh](#other-machines-over-ssh).

It's another client of the same daemon: what you do in it shows in a window at once, and
the other way round. Press `Ctrl+Space` then `D` to leave; nothing ends.

- `isc tui` is the same in full. It takes `--host`, `--socket` and `--rights`.
- `isc --help` lists the commands. So does `isc` alone where there's no terminal to draw
  in (a script, a pipe) and inside one of insensical's own panes.

**What it needs:**

- **A terminal** of at least 20 columns by 6 rows. Under 76 columns the list of projects is
  left out.
- **A Nerd Font**, since every icon is one. Ghostty, kitty, WezTerm and insensical's own
  panes carry the icons themselves; in another terminal, set its font to a Nerd Font. If
  icons are cut off at the right, use the "Mono" variant.
- **Colours.** `colours = "auto"` reads `COLORTERM` and `TERM`. Over `ssh`, `COLORTERM` is
  often not passed on, so if colours look coarse set `colours = "truecolor"` under `[tui]`.

**What's on the screen:**

- **The top row** has the tabs of the project in front, a `+` to open a tab, the counts of
  what finished and what needs you (press them to go to the next pane that needs you), and
  the leader's key.
- **The list at the left** is your projects, each with the state of what runs in it.
- **Each pane is in a box** with its name, state and how long it has needed you. The
  focused pane's box is in the accent colour, a waiting one in its waiting colour.
- **The line at the foot** says what your keys are doing (`PANE`, `MENU` after the leader,
  `LIST`, `LOCKED`), where the focused pane is, and the keys you'll want most.
- **The dock**, under the panes, has a pill for each minimized pane in the tab.

**Show only activity.** Press `Ctrl+Space` then `Y` (`activity`) to turn the list into the
panes that are at work or need you, under their projects' names. The same key turns it
back. It follows "Showing only activity" under [The sidebar](#the-sidebar). Click a row to
go to its pane. `Ctrl+Space` then `}` and `{` walk the rows (`next-activity`,
`previous-activity`). While it's on, `Ctrl+Space` then `A` goes to the next pane that needs
you or has finished.

**Keys.** Commands follow the leader, `Ctrl+Space`, with the keys of [the leader
keymap](#the-leader-keymap): `T` opens a tab, `Shift+S` and `S` split right and down, `H`
`J` `K` `L` move between panes. While the leader waits, a panel at the foot lists every
key that can follow.

| Keys | Does |
|---|---|
| `Ctrl+Space` then `Space` | The palette |
| `Ctrl+Space` then `Shift+/` | Lists every key |
| `Ctrl+Space` then `C` | Copy |
| `Ctrl+Space` then `Shift+V` | Paste |
| `Ctrl+Space` then `Ctrl+F` | Find text |
| `Ctrl+Space` then `Ctrl+A` | Select everything |
| `Ctrl+Space` then `Shift+Up` / `Shift+Down` | Go to the command before and after |
| `Ctrl+Space` then `PageUp` / `PageDown` | Scroll (`scroll-up`, `scroll-down`) |
| `Shift+PageUp` / `Shift+PageDown` | Scroll without the leader |
| `Ctrl+Space` then `Shift+X` | Give every key to the program |
| `Ctrl+Space` then `Shift+A` | Ask to set up the agents |
| `Ctrl+Space` then `Shift+U` | The restart question: restarts the server onto the installed version, or says what to run |
| `Ctrl+Z` | Goes to the program in the pane |

- The window's `keymap`, `leader`, `[keys]`, `[keys.leader]` and `[keys.direct]` apply here.
- The leader always works, whichever keymap you use. Your own chords work where the
  terminal tells keys apart (Ghostty, kitty, WezTerm, foot and others with the Kitty
  keyboard protocol) and doesn't take the chord first. To free a chord, unbind it in that
  terminal.
- To get the keys back when locked, press the leader then `Shift+X`, click `LOCKED`, or
  press the locking chord (`Ctrl+Alt+Shift+L` by default).
- To stop the interface itself, send it `SIGTSTP` (`kill -TSTP`); bring it back with `fg`.
- If you unbind the leaving key, `Ctrl+Space` then `Shift+D`, `Shift+Q` or `Ctrl+D` leaves,
  or else `D`.
- Closing a tab or project and putting a project to sleep ask first. `Enter` wakes a
  sleeping project.

**The palette** lists what the window's does, in the same order: see [The
palette](#the-palette). Here it also has the `terminal` theme, copy, paste, select-all and
find, and **Recent**, the last five commands you chose. These commands exist only here and
have no default key; give one a key under `[keys.leader]` if you use it often.
`rename-project` and `close-project` are here too: see [every key](#keys).

| Palette entry | Command | What it does |
|---|---|---|
| Move this project up / down the list | `move-project-up`, `move-project-down` | Moves it in the list, as dragging its row does. |
| Move this pane to another tab | `move-to-tab` | Lists every other tab; `Enter` puts the pane at the right of that tab's panes and takes you there. |
| Resume after a restart | `resume-rule` | Listed for a pane whose program reported itself. Shows the rule that would start it again after a restart; **Save** keeps it. |
| Choose this project's icon | `project-icon` | See below. |
| Go to a machine; the Remote Hosts and Hub pages | `go-to-machine`, `settings-hosts`, `settings-server` | See below. |

**Choose a project's icon:**

1. Open the palette and choose "Choose this project's icon". Colours are across the top
   and marks below.
2. Type to narrow the marks (`git`, `rust`, `docker`). `Up` and `Down` move through the
   marks, `Left` and `Right` through the colours. The first colour, "by name", comes from
   the project's name.
3. Press `Enter` to set it, as `isc project icon` would. `Escape` leaves it as it was.

The first mark is the folder. A project with your own SVG drawing shows "Keep your
drawing" first. Only marks your Nerd Font has are listed.

**A new project** asks for a directory, or only a name. Write a directory from `/` or `~`;
`Tab` goes into the one marked. One that isn't there is made after one more `Enter`.

**Lists and sheets** open over the panes and take your keys until they close; the foot
says `LIST`. `Esc` closes any of them.

| List | Keys | Does |
|---|---|---|
| The palette | `Up`, `Down`, `Tab`; `PageUp`, `PageDown`; `Enter` | Moves and chooses. |
| Every tab (`overview`), `Ctrl+Space` then `W` | Arrows or `H` `J` `K` `L`; `Enter`; `Tab` | A card for each tab of every project. `Enter` goes to the tab; `Tab` narrows to tabs with a pane that needs you, and back. |
| Find a file (`pick-path`), `Ctrl+Space` then `/` | `Up`, `Down`; `Enter`; `Tab`; `Backspace` | Type a few letters of a file or directory under the pane's directory. `Enter` types the path into the pane, `Tab` goes into the directory marked, `Backspace` on an empty field comes out of it. |
| Find text, `Ctrl+Space` then `Ctrl+F` | `Enter` or `Up`; `Shift+Enter` or `Down`; `Esc` | The match is selected, so `C` copies it. `Enter` or `Up` goes to the one before, `Shift+Enter` or `Down` to the one after. |
| Every key | `Up`, `Down`, `PageUp`, `PageDown`; `Esc` or `Enter` | Type to narrow it. |
| Go to a machine | `Up`, `Down`, `K`, `J`, `Tab`; `Enter` | Lists this computer and each machine under `[hosts]`, each tried as the list opens: `reached`, `not reached`, `ssh asks`. The machines you leave carry on. |
| Forwarded ports (`forwards`) | `Up`, `Down`, `K`, `J`, `Tab`; `Backspace` or `Delete`; `Enter` | Lists the ports of the machine you're looking at that programs on other computers forward. `Backspace` asks whether to close the marked one, and `Enter` closes it. See below. |

**Forwarded ports** shows what `isc forward ls` shows for the machine you're looking at:
the ports there that programs on other computers hold open, whoever opened them. (`isc
tui` forwards no ports itself. The window's list shows only ports that window forwards.)

- Each row has the port, the computer that holds it, the port number there, its pane if it
  has one, and its state: `opening`, `active`, `away` (the connection is lost) or `not
  connected`. In a narrow terminal, names are cut first.
- Closing one needs the right to `arrange`, as `isc forward close` does. If it's refused,
  the list says why.
- The list is read when you open it, after you close a forward, and when a listed
  forward's pane closes or its project sleeps. To see other changes, reopen it. It closes
  by itself if the connection is lost.

**The settings sheet** is `Ctrl+Space` then `,`. It has three pages: **Settings**,
**Remote Hosts** and **Hub**. `1`, `2` and `3` or a click go to a page. The bottom line
says what the keys do on the row you're on, and `Esc` closes the sheet. The palette opens
the other two pages directly.

*Settings* lists every setting in sections, and a change is written to your file at once.
A dot after a name means your file changes it. You can click a value too.

| Setting type | Keys |
|---|---|
| Any | `Up` and `Down` (or `K` and `J`) move; `Tab` goes to the next heading; `Backspace` puts the setting back to its default. |
| On or off | `Right` on, `Left` off, `Space` or `Enter` turns it over. |
| Two values | `Left` takes the first, `Right` the second, `Space` or `Enter` the other. |
| More values | `Space`, `Enter` or `Right` opens the list; `Up`, `Down`, `Home`, `End` or a letter move; `Enter` or `Space` chooses; `Esc` closes without choosing. |
| A number | `−` and `+`, or `Left` and `Right`. |

*Remote Hosts* lists the machines under `[hosts]`, each tried when you open the page:
`reached`, `not reached` or `ssh asks`.

| Key | Does |
|---|---|
| `Enter` | Tries the machine again |
| `N`, or `Enter` on "Add a remote host" | Adds one. Type what you'd give `ssh`, or pick from your tailnet's machines or your ssh configuration's names (`Tab` changes lists). |
| `R` | Renames the machine |
| `Backspace` | Forgets it, after asking |
| `A` | Answers what `ssh` asks, in a new tab on this computer |

*Hub* is how this computer is reached from a browser or a phone, as the window's Hub page
has it: see [In a browser](#in-a-browser). With another machine shown, it says "This is
set on that computer itself."

- **Open in a browser or on your phone** runs `isc hub start` and `isc hub stop`, and says
  the address.
- **Restart the hub** runs `isc hub restart`. It says if the hub runs an older version.
- **This computer's browser** opens insensical in the browser here, signed in.
- **Tailscale** says how it stands. `Enter` turns it on or off, or signs in. Under it are
  the two ways in that need no switch: an `ssh -L` line and a proxy of your own.
- **Each paired device** shows its name, what it may do, when it was last used and when it
  ends. `Backspace` removes it, after asking.
- **Add a device** asks for a name, what it may do (Everything, Look and type, or Only
  look), whether it reaches your other machines, how long it stays paired, how many devices
  the code pairs and how long the code works. You get the code to scan, the address to
  open, and the code as twelve groups to type instead.
- **Send a test notification** says what each device answered.
- **On a hub**, **Joined machines** lists each joined computer; `Backspace` removes one,
  after asking. **Invite a machine** gives the line to paste on that computer; `C` copies
  it. See [Joining another machine to your hub](#joining-another-machine-to-your-hub).
- **On a computer that joined no hub**, **Join a hub** takes the line from another hub's
  Invite a machine and runs `isc hub join`.
- **On a computer joined to a hub**, the switch turns `isc hub` on and off, **Joined to**
  names the hub and whether it's connected, and **Leave the hub** leaves it, after asking.
  Only guests are listed there, and there's no test notification.

The code is black on white whatever your theme. It needs about 49 columns and 25 rows; in
a smaller terminal you get the address alone.

**If the server stops** while you're in it, a card says "The server has gone away". You
don't have to leave: when a server runs on that socket again, the panes come back, as they
were if the server kept them: see [What survives what](#what-survives-what). Start one with
any `isc` command or `isc daemon`. If the server becomes another version, leave and run
`isc` again.

**The mouse** goes to the pane you press, selects text, scrolls, and drags the edge where
two panes meet.

- Press a tab, project or dock pill to go there; the `+` after the tabs opens a tab. Press
  a notice to go to its pane, or its cross to drop it.
- When a new release is out, a notice says so. Press it to update, read what changed or
  skip that version. In the settings, `c` on "Check for new versions" looks now.
- Drag a project's row to move it. Drag a floating pane by the top of its box, and its
  bottom, right side or corner to resize it.
- Press the cross on a tab, or use the middle button on it, to close it.
- The middle button in a pane pastes what you last selected here.
- Hold `Shift` and the mouse is your terminal's own again.
- Only `http://` and `https://` addresses in a pane are passed to your terminal as links.

**A pane that a window also shows** is the size that fits whichever you used last, as with
[two windows](#two-windows). The pane then says "sized by another window". To take the
size back, press a key or mouse button here, press those words, or run "Size the panes for
this window, over any other that shows them" in the palette (`lead`).

**Copying and pasting** use your terminal's clipboard, so they work across `ssh`.

- The leader then `v` selects with the keyboard: see [Selecting with the
  keyboard](#selecting-with-the-keyboard).
- Copy is sent as OSC 52, which a terminal can refuse and Terminal on a Mac doesn't take.
  Selecting alone sends nothing.
- Your terminal's own paste key always works. The paste command asks the terminal for its
  clipboard, which many refuse; if yours doesn't answer, a notice says so.
- A paste is held and asked about as in the window: see [Pasting](#pasting).
- A program can put text on your clipboard only while you're known to be here: while your
  terminal says it has the keyboard, or for a minute after you last pressed a key or a
  mouse button here.

**Pictures** drawn with the Kitty graphics protocol show where your terminal supports them
(Ghostty, kitty, WezTerm and others). See [Pictures](#pictures). Inside `tmux` or `screen`
there are none. Anything floating over a picture takes it away.

**Notifications.** A pane that needs you says so in a notice at the foot of the list of
projects, or at the top right of the panes when that list isn't shown. On a machine with no
desktop, it's also sent to your terminal (OSC 777), with a bell. A waiting or failed pane
keeps its notice until you've gone to it. What `isc notify` or a program's notification
says doesn't go just because its pane moves on or closes. A bell in the tab in front rings your terminal,
unless you've silenced the pane or project. Titles and text are cut and bursts held back,
as [section 12](#12-notifications) says.

**Themes.** It uses your insensical theme: the light or dark one of a pair, by your
terminal's background, unless `appearance` holds it to one. One more theme exists only
here, `terminal`: your terminal's own background, text colour and sixteen colours. Type
`theme` in the palette to choose one. A theme chosen here is the window's too, and the
other way round. Only `terminal`, and any theme once `[tui]` already names one, are
written under `[tui]`.

```toml
[tui]
theme = "terminal"
```

- Under `terminal` your terminal's background is never painted over, so a transparent or
  pictured background stays.
- Under any other theme your terminal's background is set to the theme's while it runs,
  and put back when you leave.
- Put `theme = "terminal"` under `[tui]`, not at the top of the file: the window has no
  terminal to take colours from.

**Settings.** It reads the window's settings for the theme, keys and motion. Notifications,
sounds, scrollback and the rest are the daemon's. A `[tui]` table in `config.toml` can
differ for a terminal alone on `appearance`, `theme`, `activity-idle`, `interface-style`,
`motion`, `attention-glow`, `type-ahead`, `clipboard`, `keymap` and `leader`, and holds the
two settings only a terminal has:

```toml
[tui]
theme = "terminal"     # or any of those seven, to differ here
colours = "auto"       # "truecolor", "256" or "16"
mouse = true
```

- The window never reads `[tui]`. Only the eleven settings named above are read from it;
  `[keys]` and its tables are read from the top of the file only.
- Changes apply within a second of saving.
- A line this interface can't use is said in a notice headed Settings, and only that
  setting falls back to its default. Broken TOML leaves every setting at its default here.
- The settings sheet lists the settings that take effect here, and under "This terminal",
  `colours` and `mouse`. `leader`, `shell`, `notify-command`, `notify-url` and your own
  keys are set in the file.

**Limits:**

- One machine is shown at a time; "Go to a machine" changes which.
- A pane has no buttons: closing, zooming, floating and putting away are commands, and a
  double-click on a pane's name fills the tab with it. `move-to-tab` and `isc put` move a
  pane; the mouse doesn't.
- Sharing, opening and saving a project file, and "Add a machine" are the window's. `isc
  host add` and the Remote Hosts page add a machine, and `isc host set` changes its icon,
  address and `careful` mark.
- `isc hub open --print`, `isc hub public` and `isc clients` give what the Hub page
  doesn't: a link for this computer's browser, a public link, and who is connected.
- Under 20 columns or 6 rows it says "Needs more room".
- A key written as a sign (`?`, `<`) works wherever that sign is on your keyboard. One
  written with `Ctrl` or `Alt` and a sign (`ctrl-}`) is found by where the key is on a US
  keyboard.
- Curly, dotted, dashed and double underlines are plain unless your terminal is known to
  show every colour or `colours = "truecolor"` says it does.
- It can't run inside one of insensical's own panes on the same daemon.

### Other commands

[Every isc command](#isc-commands) is listed in the reference. Two things it doesn't say:

- `isc restart-server` starts a daemon if none is running. If you answer no, nothing
  changes and it exits with status 4.
- `isc upgrade` prints the command that updates insensical if a package or Homebrew
  installed it: see [A new version installed underneath](#a-new-version-installed-underneath).

**Shell completions.** The packages install them for bash, zsh and fish (on a Mac, also in
`Contents/Resources/completions` in the application). To put them somewhere yourself:

```sh
isc completions fish > ~/.config/fish/completions/isc.fish
isc completions zsh > ~/.local/share/zsh/site-functions/_isc    # any directory in $fpath
isc completions bash > ~/.local/share/bash-completion/completions/isc
```

Tab offers commands and options, live panes, tabs and projects, the states `isc status`
takes, the sides `isc focus` takes, your hub's devices and machines (for `isc hub device
rm`, `isc hub machine rm`, `ban` and `unban`), the names under `[hosts]`, and the commands
`isc do` runs. A project whose name a shell wouldn't read as one word, or that another
project shares, is offered by its number. A device or machine named that way isn't offered.

`--host`, `--socket` and `--rights` are offered only on commands that take them. Asking
never starts the daemon. It asks the one at the default socket or `$INSENSICAL_SOCKET`, not
one given with `--socket` on the line you're typing.

---

## 17. Stopping, restarting and new versions

Close the window, update insensical or stop the daemon whenever you like. Here's what keeps
running and what comes back.

### What survives what

| What happens | Programs | Screens and scrollback | Layout, directories, names |
|---|---|---|---|
| The window is closed | keep running | kept | kept |
| The window is opened again | — | shown as they are | — |
| The daemon moves to a new version (restart from the window, `isc restart-server`) | keep running | kept | kept |
| The daemon is stopped (`isc kill-server`, a logout that stops your user manager, reboot) | **end** | kept, as text and colour | kept |
| The daemon dies with no warning (crash, power cut, `kill -9`) | **end** | **lost** | kept |

### After the daemon has been stopped

Your layout is saved whenever it changes: projects, tabs, splits, floats, minimized panes,
focus, each pane's directory, and names. When the daemon starts, it rebuilds all of it.

Each pane gets a fresh shell in its directory, or in the project's root or your home
directory if that's gone, with a dim line saying so: "── /the/directory is gone: this is
/where/it/started ──". If a shell can't start in a directory, the pane tries the next one,
and the line gives the reason, such as "permission denied". If none works, the pane closes,
and `isc logs` says why. A project you wake does the same. A pane that ran `nvim` comes
back as a shell, and a program's environment isn't kept. Some agents start again by
themselves, as below.

A pane whose program had ended, such as a shell you left with `exit`, can come back if the
daemon stops within about a minute. A pane you closed can come back if the computer shuts
down or crashes soon after.

Each pane also shows what it showed before, history included, at the same size. If
something was cut off (a program was running, a line was half typed, or the shell doesn't
mark its prompts), a dim line, "── from before the server stopped ──", separates it from
the new prompt.

- You can scroll, search and copy it, but it's only the printed text.
- It's written when the daemon is told to stop and when a pane's program ends. A crash or
  power cut keeps the layout but loses the screens.
- If it can't be read, a dim line says why and where the file is, such as "── what this pane
  showed could not be read (damaged): it's kept in /path/to/screens/7.unread ──". Look at
  it with `less -R`, and move it elsewhere to keep it: closing the pane removes it. If the
  line says "may be written over", copy the file before you stop insensical, put the project
  to sleep or end the pane's program.

Screens are saved in `~/.local/state/insensical/screens`, readable only by you. They hold
everything a program printed, secrets included. With `keep-scrollback = false`, nothing is
written, and files already there are removed as their panes close.

**What ran in a pane is offered, not run**

- A pane started with a command, as in `isc run -- npm start`, comes back as a shell with
  that command typed at the prompt. Press Enter to run it, or edit it first. Commands you
  typed in the shell aren't offered.
- Until you press Enter, clear it with Ctrl-C, or a command starts, `isc ask`, `isc send` and messages to
  agents type nothing in that pane, not even with `--anyway`. They say what to do: `isc key
  PANE enter` runs it, and `isc key PANE ctrl-c` clears it. You can type there as usual. In `isc ls --json`, such a
  pane has `"offered": true`.
- With the Claude Code hooks installed, a pane where Claude was still working gets `claude
  --resume <session>` at the prompt, once. If you quit Claude yourself, it isn't offered
  again. Codex, opencode and pi are offered their own resume commands (section 11). Gemini
  CLI isn't.
- A run for one task, such as `claude -p`, `codex exec` or `copilot -p`, is never brought back.
- `isc resume PANE` starts what waits in a pane, and `isc resume PANE --cancel` drops it and
  opens the shell there.

**Agents that start again by themselves**

After the server was stopped or the computer restarted, Claude Code, Codex and Copilot
start again in their panes and go on with the same session, if insensical knows it. That
holds only when:

- A resume rule says to start its command (below). Built in: `claude --resume ID`, `codex
  resume ID` and `copilot --resume ID`. **The rule's command is all it runs: options you
  started the agent with aren't given again, including ones that limit it,** such as a
  read-only sandbox, plan mode or another settings file. If you need them, write a rule
  with them.
- insensical knows the agent's directory, and the pane's shell starts there again. If all
  it has is the command from the agent's hook, it knows this only for Claude Code and
  Codex, and only if the hook, the agent and everything that started them were in that
  directory. For Copilot, the command is always typed for you. The directory must be yours,
  or root's with no one else allowed to write in it.
- Your shell is bash, zsh or fish, and `/bin/rm` is there. Otherwise the command is typed
  for you.
- You ran the agent in the pane's own shell. One under a wrapper (`sudo`, a sandbox, a
  script, `timeout`) isn't brought back. One insensical can't be sure of, such as an agent
  installed with npm that runs under `node`, or a report from outside its pane, is typed at
  the prompt and never started by itself.
- At most 16 start, and only the first pane with a given command. Any other is typed.

Otherwise the command, if insensical has one, is at the prompt for you to press Enter. Once
a pane has an ordinary shell instead, what waited there never starts by itself later.
Nothing starts by itself if insensical went down without a clean stop within two minutes of
starting agents.

**Other programs that were running**

When you stop the server, insensical looks at what runs in the front of each pane where no
agent reported itself. If you started it from the pane's shell, its words and folder are
kept, and the resume rules decide what happens:

- `nvim FILE…` and `vim FILE…` start by themselves and open the same files. If Neovim asks
  about a swap file, you answer it.
- `tmux attach-session -t =NAME` starts by itself and joins that session if it's still
  there. Any other tmux command isn't kept.
- `zellij attach NAME` is asked about. Any other zellij command isn't kept.
- Nothing else is kept, so no secret in a command line is written down. To keep one, such
  as `bin/dev`, write a resume rule for it. Its `command` is the words the program was
  started with, as `ps -o args` shows them: a script with a `#!/bin/sh` line runs as
  `/bin/sh bin/dev`. An editor started with an option, such as `nvim -c CMD FILE`, needs a
  rule too.
- If you'd set up the program's environment in that shell, such as a Python virtual
  environment, it's asked about. On a Mac all of these are asked about.
- Never kept: git and its editor, a script with no `#!` line, anything under a wrapper such
  as `sudo` or `timeout`, a run for one task, and a program whose input or output goes
  elsewhere (`nvim FILE > out`, a pipe).

**Resume rules**

A rule says what happens to a command that comes back. Its `choice` is:

- `resume`: it starts by itself.
- `ask`: it's typed at the prompt for you.
- `none`: nothing of it is kept or typed.

Its `command` is the whole command, word by word. `{uuid}` stands for one session id in
lower case; every other word must match exactly. Add `folder` and the rule holds only for a
command run in that folder or one inside it.

Built in are `claude`, `codex` and `copilot`, each `resume`, and `nvim`, `vim`, `tmux` and
`zellij`, as the list above says. A rule of yours with the same name takes its place. **An
agent's command that matches no rule is asked**, so `claude --dangerously-skip-permissions
--resume ID` is typed for you unless you write a rule for it:

```toml
[resume-rules.my-claude]
command = ["claude", "--dangerously-skip-permissions", "--resume", "{uuid}"]
choice = "resume"
folder = "/home/me/work"
```

Settings, under Agents and its Resume after a restart switch, lists every rule, in the
window and in `isc tui`. Change its choice there, put a built-in one back with Reset, or
take one of your own out. In the window `Enter` opens a rule's choice and
`Ctrl+Backspace` resets or removes it.

Your rules count before the built-in ones. If several of yours match, the strictest wins:
`none`, then `ask`, then `resume`. A rule that can't be read is left out, and the window
says why.

You don't have to write one. `isc resume PANE --always` makes the rule for the command in
that pane, saves it and prints it: the exact words, with only a session id let change, in
its folder or below it. It works on a waiting pane, which it then starts, and on one whose
program runs. Variables set only for that program, such as `FOO=1 claude`, don't come back.
To undo it, run `isc config reset resume-rules.NAME` with the name it printed, or take the
table out of the file. Only you can save one, from the window, `isc tui` or a terminal: not
your phone, a program in a pane or a guest.

For a pane whose program reported itself, **Resume after a restart** shows that rule, and
**Save** keeps it: in the window it's in the pane's menu, and in `isc tui` in the palette.

**A pane that's waiting**

After the server was stopped or restarted, a pane whose command is asked about has no shell
yet: it waits, with **Resume** and **Cancel** shown on it.

- **Resume** starts the command in that pane. If it can't be started, because its folder
  is gone or it's another user's, the pane gets its shell, with a dim line saying why.
- **Cancel** forgets the command and gives the pane its shell, in the command's folder if
  that's still there.
- It keeps waiting through an update, a restart, a crash and its project's sleep.
- Nothing can be typed into it, and `resume = false` gives it its shell at once.
- In `isc tui` and on a computer's page, `Enter` is **Resume** and `Esc` is **Cancel** in
  the pane you're in, once it's been on screen for a second. You can also click them.
- Only you can press them, from the window, `isc tui` or your phone: not a program in a
  pane or a guest.
- **Always start this** shows the rule `isc resume PANE --always` would save, with "any ID"
  where a session id may change, and **Save and start** saves it and starts the command.

To turn all of this off, set `resume = false`. It counts at once. If you edit the file
yourself, insensical sees it when something next happens in a pane or the window.

- Nothing starts by itself, and no agent's command is typed or offered. What programs and
  hooks say of it isn't kept. What you started with `isc run` is still typed.
- **It forgets every saved command.** Turning it on again doesn't bring them back.
- What's just starting doesn't start, unless your shell has already taken its command.
  Programs that run go on.
- Once it's on again, hooks count at once. A program in a pane opened while it was off
  can't report its own command (OSC 7577): open a new pane for it.

With no settings file, it's on. If the file can't be read, or `resume` is anything but
`true` or `false`, such as `"no"`, nothing starts by itself and nothing is forgotten. Put
the line above the first `[heading]` and spell it exactly.

Only you can change these settings, from the window, `isc tui` or a terminal: an agent, a
page, a phone or a guest can't. `isc config set resume` and `isc config reset resume` run
in a pane are refused and exit 4.

If insensical can't remove the saved commands, `isc logs` says which file they may be in.
Nothing starts from them while `resume` is off. Put right what the error says, such as a
full disk or the file's permissions.

**Good to know**

- If the shell takes over ten seconds to be ready, or a startup file or your prompt moves
  it somewhere else, the agent isn't started, and the command isn't typed this time.
- If the agent's program isn't found, the pane says so, and the command isn't typed.
- The agent's directory can't be reached through a link.
- Your shell's `PATH` is used. A relative or empty entry in it can find another program
  with the agent's name in the project's directory.
- Starting agents can slow the server's start, above all on a slow disk.

**When agents don't start by themselves because of `started.json`**

The server found `started.json`, a short-lived file in its state directory: either
insensical went down without warning soon after it started agents, or another server uses
the same state directory. `isc logs` says so, with the file's path. Usually you do nothing:
the file goes by itself within a few minutes, or at a normal stop.

To clear it yourself:

1. Save your work, then stop every server that uses that directory. `isc kill-server` ends
   what runs in the panes. For a server on another socket, run `isc --socket PATH kill-server`.
2. Delete that file only, not the rest of the directory, and not while a server runs. If
   the log says it can't be removed, put right what the error says first: its permissions,
   or a directory with that name.
3. Start insensical again.

If two servers share a state directory, give each its own: set `INSENSICAL_STATE_DIR` for
each, and its own socket with `INSENSICAL_SOCKET` or `--socket`.

**A layout file that can't be read**

The daemon sets it aside as `state.json.unreadable`, beside the original, and starts empty.
The file is from a version this one can't read, or damaged. To go back to it, run `isc
kill-server`, mend the file, and put it back as `state.json`.

### A new version installed underneath

The daemon asks GitHub for a new release a minute after it starts and then about every 24
hours, and tells every window and `isc version`. The request names only your version and
platform. If you're offline, it says nothing. To turn the daily look off, switch off
**Check for updates automatically** on Settings > General, or set `check-for-updates =
false`. Then insensical asks only when you press Check Now or run an update yourself.

When a new release is out, the window's notice says "insensical 0.6.0 is out", with three
buttons. It's never a desktop notification.

- **What's New** opens the release notes in your browser.
- **Update** installs it, as `isc upgrade` does, and then the notice says to restart. If a
  package or Homebrew installed insensical, the button says **How to Update** and shows the
  command to run, with a copy button. A copy built from source (such as a Linux window on
  arm64 or an Intel Mac) says "This copy was built from source. Build the new version the
  same way."
- **Skip** hides that version in every window. You're told again when a newer one is out.

Settings > General's **Updates** row says the same: the version you run, then when the
daemon last checked, or the version that's out with What's New. **Check Now** looks at
once, even with the daily look off. **Update** or **How to Update** works as in the notice.
If a check or an update fails, the row says why in red.

`isc version` prints one more line when a newer release is out, such as `insensical 0.6.0
is available`, with the command that updates it if a package or Homebrew installed
insensical. You can also watch the releases' Atom feed on GitHub.

`isc upgrade` fetches the latest release and installs it over the copy you're running,
after checking the download against the release's signed record. If they differ, it
replaces nothing. If a package or Homebrew installed insensical, it prints the update
command instead. `isc upgrade --check` only says what there is. It never restarts the
daemon.

Installing replaces files and nothing else. Your daemon and window keep working. The top
bar, `isc version` and `isc ls` say "insensical was updated. Restart to use the new
version."

To move to the new version, do any of these:

- press the notice;
- press `Ctrl+Alt+Shift+R` (leader `U`);
- choose "Restart insensical" in the palette;
- close the application and open it again;
- run `isc restart-server` in a terminal.

Each one asks first. Press Enter to restart, or Escape to leave everything as it is. With
no terminal to ask on, `isc restart-server` does nothing unless you pass `--yes`.

Restarting ends nothing. The daemon becomes the installed version in place, with the same
terminals, programs, screens and scrollback. The first move to a version that can do this
still ends everything, and the prompt says so.

**Good to know**

- If you open the application while the old daemon is still running, the window says so.
  Press Enter to restart the daemon, or Escape to leave it and close the window.
- If the server is newer than the window ("The server is already the new version, and this
  window is from before it"), the server is left alone whatever you press. The new application opens by itself or on
  Enter; otherwise close the window and open the insensical you installed.
- If the daemon can't make way, nothing is stopped. The window says "The server did not
  move to the new version" and why. Press Enter to go back. `isc restart-server` prints the
  reason and exits with status 1.
- Across a move, windows and `isc events --keep` reconnect by themselves. `isc attach`,
  `isc wait` and `isc events` without `--keep` end; run them again. With a different
  terminal engine, screens are redrawn: text, colours, history and cursor are kept, a
  redefined colour isn't.
- Restarting won't give you a fresh daemon, for instance after it started with the wrong
  environment. For that, run `isc kill-server`, which ends every program, then run any
  command or open the window.

**Remote hosts** run exactly your version. When hosts you're connected to run an older one,
a notice says so, such as "2 remote hosts run 0.5.0", with **Update Them** (**Update It**
for one) and **Not Now**.

- **Update Them** updates each host in turn to this computer's version, never the latest.
  If a host's server needs a restart, its card asks you first.
- A host where a package or Homebrew installed insensical isn't touched. The notice gives
  the command to run there, with **Copy**.
- **Not Now** hides the notice until this computer has a new version.

### When the daemon goes away under an open window

The window looks for a daemon once a second and carries on when one appears. Press Enter
to start one yourself.

- "The server has stopped": the layout comes back when it starts.
- "The server is moving to a new version": the window finds it again by itself.
- "This window fell behind the server and was cut off. It has connected again.": the
  daemon cut the window off after it left 8 MiB unread.
- "This window was disconnected": you ended its connection from another client. Press Enter.
- If the new daemon is a different version from the window, the window starts the
  installed application in its place, or tells you to close and reopen.

### Different versions of `isc`, window and daemon

- They work together when they share a protocol and terminal engine, whatever their
  version numbers. A mismatch is refused with a message that names `isc restart-server`.
- With `--host`, the other machine's `isc` has to match too.
- These always work: `isc version`, `isc status`, `isc notify`, the agents' hooks, `isc
  kill-server`, `isc restart-server`.

---

## 18. When something goes wrong

Find what you see, then do what's next to it.

### Starting, stopping and versions

| What you see | Why | What to do |
|---|---|---|
| "The insensical server cannot be reached" | No daemon is running and none could start: `isc` isn't beside the application or on `PATH`, or the socket's directory isn't private | Put `isc` beside `insensical`; check the directory's permissions |
| "insensical was updated", at launch | A new version was installed under a running daemon | Press Enter to restart it. Everything keeps running, unless the daemon is too old to make way. Escape leaves it |
| "The server is already the new version, and this window is from before it", at launch | An older application was still running when the server moved on | Press Enter to open the new application, or close the window and open insensical again. Nothing ends |
| `isc: protocol N does not match the running daemon's M` | The same, from the command line | Run `isc restart-server` |
| "The server has stopped" in the window | The daemon was stopped or crashed | Press Enter to start it; the layout comes back |
| "This window was disconnected", or "Disconnected" in a terminal or browser | You ended that connection from another client, with `isc disconnect` or **Disconnect** | Press Enter in the window, any key in a terminal, or reload the page |
| "The server did not move to the new version", or `isc: the daemon was not moved` | The installed `isc` is missing from where the daemon started, or can't take over | Press Enter to go back. Reinstall, or run `isc kill-server` and start again (ends what's running) |
| `daemon: running, but it does not say what it is`, from `isc version` | The daemon is too old to answer, or stuck | Run `isc restart-server` |
| A device can't reach the hub, or you don't know whether the hub works | The hub isn't running, runs an older version than the one installed, its daemon is of another version, nothing starts it by itself, a name is refused, or Tailscale doesn't serve it | `isc hub check` says which, and what to do |
| Your agents didn't start again by themselves | The server found `started.json` in its state directory. `isc logs` says so, with the file's path. Other causes are in the list [above](#after-the-daemon-has-been-stopped) | Usually nothing: the file goes by itself. To clear it by hand, follow **When agents don't start by themselves because of `started.json`** in section 17 |
| Something is wrong and you don't know what | The daemon or the hub said it, and nothing showed it | `isc logs` for the daemon, `isc logs --hub` for the hub |
| `a daemon is already running` | `isc daemon` was run twice | Nothing, or run `isc kill-server` first |
| `path must be shorter than SUN_LEN` | The socket's path is too long | Set a shorter `INSENSICAL_SOCKET` |
| `isc: ssh needs your key or password for build` | `ssh` to that machine needs something typed, and a link can't type it | `isc host answer build` shows what it asks. Give the machine a key (`ssh-copy-id build`), or load yours with `ssh-add` |
| `isc: ssh hasn't met build before` | `ssh` would have asked about the host's key | Run `isc host answer build` and answer it |
| `isc: build's host key is not the one ssh has for it` | The machine's key changed | Find out why first. `ssh-keygen -R build` forgets the old key |
| `isc: build is off` | A machine of your tailnet that Tailscale says isn't online | Turn it on, or start Tailscale there |
| `` isc: build has no `isc` where a shell finds it `` | insensical isn't installed there, or is somewhere `ssh` doesn't look | Install it there. `~/.local/bin`, `/usr/local/bin` and Homebrew's `bin` are checked |
| `isc: build has isc X … and this machine has isc Y … which cannot speak to each other` | The two machines have different versions | Install the same version on both (`isc host put build` puts this one there), then run `isc host restart build` |
| `isc: this connection was not given the right to …, which … needs. Its rights are: …` | The command ran with `--rights` and left out a right it needs | Run it with that right, or without `--rights` |
| `` isc: `isc integrate` asks before it changes an agent's settings, and on another machine there is nobody to ask `` | `isc --host NAME integrate` without `--status` or `--yes` | Run it in a terminal there, or look with `--status` and then add `--yes` |
| `isc: theme is a setting of the interface, read from the file on the machine the interface runs on` | `isc --host NAME config` was given a setting that isn't the daemon's | Leave `--host` out |
| `` isc: this daemon was not started as `isc daemon`, so it has no `isc` to do that with `` | Another program runs the daemon inside itself | Run `isc integrate` or `isc config` on that machine |
| `isc: the link to the other machine was lost`, or "is out of reach" in the interface | The machine stopped answering, or `ssh` ended | Run the command again; the interface retries by itself |
| The update notice appears though nothing was updated | The binaries were rebuilt or reinstalled | Restart when convenient |

### Settings and appearance

| What you see | Why | What to do |
|---|---|---|
| A red message in the top bar | A setting couldn't be used; the message names the file and line | Fix the line; it applies within a second |
| All settings seem ignored | One unreadable line voids the whole file | Same |
| Text smaller or larger than expected | `font-size` is in points | 12 points is 16 pixels on Linux |
| Text thinner than in another terminal | There's no font weight setting | Nothing; the regular face is used |
| `theme = "ghostty"` is an error | Ghostty isn't installed | Use a built-in theme or a theme file |
| The window has a generic icon | It was run without installing, or the icon cache is old | Install it from a package, or rebuild the icon cache (see [The icon](#the-icon)); restart the launcher or panel |

### Panes and shells

| What you see | Why | What to do |
|---|---|---|
| A different shell, prompt or completion than in another terminal | Panes run `$SHELL`; the other terminal runs something else | Set `shell = "…"` |
| Commands found in other terminals aren't found in panes, or a new variable in a shell profile is missing | The daemon started from a launcher with a short `PATH`, and keeps the environment it started with | Set `PATH` in the shell's start-up files, or run `isc kill-server` and start it from a terminal |
| On another machine, the first letters of a line show late and the rest at once | Typing is drawn ahead only once the program has shown two letters you typed | Nothing: it keeps passwords from being drawn. `type-ahead = "off"` makes every letter wait alike |
| On another machine, a letter you typed shows and then goes | The program answered the key with something else, or nothing | Nothing: what's left is what the program has |
| Programs over `ssh` complain about an unknown terminal | The other machine has no `xterm-ghostty` description | `infocmp -x xterm-ghostty \| ssh host tic -x -`, or `term = "xterm-256color"` |
| A pasted block waits at the foot of the pane | It has several lines and the program didn't ask for marked pastes, or it holds the sequence that ends one. The card says which | Read the card, then press Enter to paste or Escape to drop |
| `Ctrl`+click on a path shows it in the file manager | It's a directory, a runnable file, or a kind opening could run | Open it yourself, or set `open-files-with` to your editor |
| A path isn't underlined under the pointer | Paths are looked up only while `Ctrl` is held | Hold `Ctrl` |
| An input method does nothing | It's off by default | Set `input-method = true` |
| On a Mac, Alt+B and Alt+F do nothing in a shell, or type `∫` and `ƒ` | Option types the layout's character | Set `option-as-alt = true` |
| Search misses text that is on screen | The text wraps across three rows or more; two rows are found | Search for a part on one or two rows |
| A pane doesn't fit its window, and its header says "Sized elsewhere" | Another window, or `isc attach`, was used last | Click this window, or press the mark |
| `` Ctrl+` `` doesn't reach a program | That key brings up the scratch pane | Set the key to `none` in `[keys]` |

### States, agents and notifications

| What you see | Why | What to do |
|---|---|---|
| A pane never shows `done` | The command ran under 30 seconds and reported nothing | Lower `long-command`, use `isc status` from a hook, or a program that reports progress |
| A failed command shows `done` | The shell doesn't mark its commands, or in bash something runs before insensical's hook | Use fish 4, or the `isc shell-integration` line for bash or zsh. In bash, put it last in `~/.bashrc` |
| A pane is stuck in a state | A hook or the program reported it and nothing has reported since | `isc status explain` says who. Run `isc status clear`, or choose "Forget what this pane's program said it was doing" in the palette |
| `isc status` changes nothing in a pane | The pane's program reports its own state in its terminal, which wins | `isc status explain` says so. It counts again when the program says it's done or idle, or ends |
| A pane stays `running` or `waiting` after its program was killed | The program reported in its terminal and never took it back, somewhere insensical can't see it end: through `ssh`, in a pane started with a command, or under a nested shell. See "Programs that report by themselves" | Same as above |
| A program's reports aren't heard | It runs inside tmux or screen, which don't pass them on | Run it in the pane itself |
| A Gemini CLI pane stays `running` after a failed or cancelled turn | Gemini CLI has no event for either | The next prompt clears it, or run `isc status idle` |
| Hooks stopped reporting | `isc` moved since `integrate` | Run `isc integrate` for that agent again |
| Codex reports nothing | Its hooks aren't trusted | Run `/hooks` in Codex |
| The bell marks a pane but no notification arrives | The bell never notifies | Nothing |
| Nothing reaches your phone | A window, terminal or browser that can type is attached, so you count as there; or the command or address failed; or a `notify-` setting is mistyped | `isc notify --sinks` says how the last one went. Set `notify-command-when` or `notify-url-when` to `always` |
| `isc notify --test` says `https` can't be done on this processor | It lacks what the built-in `https` needs | Use `notify-command` with `curl` |
| A clicked notification selects the pane but the window stays behind | Wayland; see section 12 | Bring the window forward yourself |
| Notifications have no application name or icon, or the tray's icon is blank | The desktop entry or insensical's icons aren't installed | Install them |
| There's no icon in the tray | The desktop has no tray for status notifier items, or `tray` is off | On GNOME, add the AppIndicator extension |
| The leader does nothing | The desktop took `Ctrl+Space` | Pick another `leader` |

---
## 19. Reference

Look up a key, a setting, a command, a file or a variable here.

### Keys

A "—" means no default key: the command is in the palette, and you can bind it in
`[keys]`. The Command column is the name to use in `[keys]`. A capital letter after the
leader means the letter with Shift, written `shift-h` in `[keys]`.

| Action | Command | Linux | macOS | After the leader |
|---|---|---|---|---|
| New tab | `new-tab` | `Ctrl+Shift+T` | `⌘T` | `t` |
| New project | `new-project` | `Ctrl+Shift+N` | `⇧⌘N` | `o` |
| Find a project, tab or pane in the sidebar | `filter` | `Ctrl+Shift+S` | `⇧⌘S` | `e` |
| Close pane | `close-pane` | `Ctrl+Shift+W` | `⌘W` | `x` |
| Close tab | `close-tab` | `Ctrl+Shift+Q` | `⇧⌘W` | `q` |
| Split right | `split-right` | `Ctrl+Shift+O` | `⌘D` | `S` |
| Split down | `split-down` | `Ctrl+Shift+E` | `⇧⌘D` | `s` |
| Focus the pane left, down, up, right | `focus-left`, `focus-down`, `focus-up`, `focus-right` | `Ctrl+Alt+arrow` | `⌥⌘arrow` | `h` `j` `k` `l`, or the arrows |
| Move the pane's edge left, down, up, right | `resize-left`, `resize-down`, `resize-up`, `resize-right` | `Ctrl+Alt+Shift+arrow` | `⌃⌘arrow` | `H` `J` `K` `L` |
| Move the pane left, down, up, right | `move-left`, `move-down`, `move-up`, `move-right` | — | — | `Ctrl+H` `Ctrl+J` `Ctrl+K` `Ctrl+L` |
| Next / previous pane | `next-pane`, `previous-pane` | `Ctrl+Shift+]` / `Ctrl+Shift+[` | `⌘]` / `⌘[` | `]` / `[` |
| Next / previous tab | `next-tab`, `previous-tab` | `Ctrl+Tab` / `Ctrl+Shift+Tab`; `Ctrl+PageDown` / `Ctrl+PageUp` | `⌃⇥` / `⌃⇧⇥`; `⇧⌘]` / `⇧⌘[` | `n` / `p` |
| Go to the project's first to ninth tab | `tab-1` to `tab-9` | `Alt+1` to `Alt+9` | `⌘1` to `⌘9` | `1` to `9` |
| Next / previous project | `next-project`, `previous-project` | `Ctrl+Alt+PageDown` / `Ctrl+Alt+PageUp` | `⌥⌘]` / `⌥⌘[` | `N` / `P` |
| Move the tab left / right | `move-tab-left`, `move-tab-right` | `Ctrl+Shift+PageUp` / `Ctrl+Shift+PageDown` | the same | `<` / `>` |
| Fill the tab with the pane, or stop | `zoom` | `Ctrl+Shift+Enter` | `⇧⌘↩` | `z` |
| Show or hide the tabs, wherever the settings put them | `sidebar` | `Ctrl+Shift+B` | `⌘B` | `b` |
| Float the pane, or put it back | `float` | `Ctrl+Shift+G` | `⇧⌘G` | `f` |
| New floating pane | `new-float` | `Ctrl+Shift+D` | `⇧⌘F` | `F` |
| Keep a float on top, or stop | `pin` | `Ctrl+Shift+K` | `⇧⌘K` | `i` |
| Show a float over every tab, or over its own | `everywhere` | — | — | `I` |
| Hide or show all floating panes | `floats` | `Ctrl+Shift+H` | `⇧⌘H` | `g` |
| Bring the scratch pane, or put it away | `scratch` | `` Ctrl+` `` | `` ⌃` `` | `` ` `` |
| Minimize the pane | `minimize` | `Ctrl+Shift+M` | `⌘M` | `m` |
| Restore the pane minimized last | `restore` | `Ctrl+Shift+R` | `⇧⌘M` | `r` |
| Go to the pane that most needs you | `next-attention` | `Ctrl+Shift+A` | `⇧⌘A` | `a` |
| Show only activity in the sidebar, or everything | `activity` | `Ctrl+Shift+Y` | `⇧⌘Y` | `y` |
| Go to the next pane in the activity list | `next-activity` | `Ctrl+Shift+J` | `⌃⌘]` | `}` |
| Go to the pane before in the activity list | `previous-activity` | `Ctrl+Alt+/` | `⌃⌘[` | `{` |
| Command palette | `palette` | `Ctrl+Shift+P` | `⇧⌘P` | `Space` |
| Put this project to sleep, or wake it | `sleep-project` | — | — | — |
| Rename this project | `rename-project` | — | — | — |
| Close this project and everything in it | `close-project` | — | — | — |
| Size the panes for this window, when another window or a terminal sized them last | `lead` | — | — | — |
| Name this pane | `name-pane` | — | — | — |
| Name this tab | `name-tab` | — | — | — |
| Clear this pane's history | `clear-pane` | `Ctrl+Shift+L` | `⌘K` | `C` |
| Clear this tab's history | `clear-tab` | — | — | — |
| Clear this project's history | `clear-project` | — | — | — |
| Show every key | `keys` | `Ctrl+Shift+/`; `Ctrl+F1` | `⇧⌘/` | `?` |
| Settings | `settings` | `Ctrl+,` | `⌘,` | `,` |
| See every tab of every project | `overview` | `Ctrl+Shift+Space` | `⇧⌘O` | `w` |
| Find a file and type its path | `pick-path` | `Ctrl+Shift+I` | `⇧⌘I` | `/` |
| Restart insensical, to move to a new version | `restart` | `Ctrl+Alt+Shift+R` | `⌃⇧⌘R` | `U` |
| Quit the window; what is running carries on. On macOS with insensical in the menu bar, put its windows away and leave it there | `quit` | — | `⌘Q` | — |
| Give the leader's key to the program | | | | the leader |
| Take the leader back | | | | `Esc` |
| Copy the selection | `copy` | `Ctrl+Shift+C` | `⌘C` | same chord |
| Select and copy with the keyboard | `copy-mode` | `Ctrl+Shift+X` | `⇧⌘X` | `v` |
| Paste | `paste` | `Ctrl+Shift+V` | `⌘V` | same chord |
| Paste what was last selected | `paste-selection` | `Shift+Insert`, middle button | — | same chord |
| Find text in the pane | `search` | `Ctrl+Shift+F` | `⌘F` | same chord |
| Scroll to the command before | `previous-prompt` | `Ctrl+Shift+Up` | `⌘↑` | same chord |
| Scroll to the command after | `next-prompt` | `Ctrl+Shift+Down` | `⌘↓` | same chord |
| Give every key to the program, or take them back | `lock` | `Ctrl+Alt+Shift+L` | `⌃⇧⌘L` | same chord |
| Stop sending files here, or clear what was said | `stop-files` | `Ctrl+Shift+Delete` | `⌘.` | same chord |
| Open a web address | | `Ctrl`+click | `⌘`-click | |

These commands have no default key in either keymap:

| Command | What it does |
|---|---|
| `minimize-others` | Minimizes every pane except this one |
| `restore-all` | Restores every minimized pane |
| `float-left` | Floats this pane over the left half |
| `float-right` | Floats this pane over the right half |
| `float-centre` | Floats this pane in the middle |
| `float-fill` | Floats this pane over the whole tab |
| `mute` | Silences this pane's notifications, or stops silencing them |
| `protect` | Keeps agents in other panes from reading or typing into this pane, or lets them in again |
| `forget` | Forgets what this pane's program said it was doing, and puts the pane at rest |
| `select-all` | Selects everything in the pane |
| `integrate` | Gets the agents on this system to report what they're doing |
| `none` | Not a command. In `[keys]`, it leaves the key to the program. |

After the leader, these commands repeat without it for one second: `resize-left`,
`resize-right`, `resize-up`, `resize-down`, `move-left`, `move-right`, `move-up`,
`move-down`, `move-tab-left` and `move-tab-right`.

Resize mode is `resize-mode`: leader, then `Shift+R`. While it's on, the arrows or `H` `J` `K` `L` move the edges of the pane in front. Escape or Enter turns it off. See [Changing keys](#changing-keys).

Five commands have no key and are in the window only:

- `open-project-file` ("Open a project file") and `save-project-file` ("Save this project
  as a file"): see [A project in a file](#a-project-in-a-file).
- `share-project` ("Share this project") and `share-pane` ("Share this terminal"): see
  [Sharing one project or one terminal](#sharing-one-project-or-one-terminal).
- `add-machine` ("Add a machine"): see [Other machines in the
  window](#other-machines-in-the-window).

`forwards` ("Forwarded ports") has no key either. It's in the window (see [Web addresses and
paths](#web-addresses-and-paths)) and in `isc tui` (see [The whole interface in a
terminal](#the-whole-interface-in-a-terminal)), and each has its own list.

### Settings

Settings go in `config.toml`. Every key is optional, and an unknown key is an error.

| Key | Meaning | Default |
|---|---|---|
| `appearance` | Whether the window is light or dark. `system` follows the desktop; `light` and `dark` hold it there. | `system` |
| `terminal-appearance` | Whether the window's terminals are light or dark. `interface` follows `appearance`; `light` and `dark` hold the terminals in that version of the theme while the window keeps its own. `isc tui` doesn't read it. | `interface` |
| `theme` | A theme name, or one for light and one for dark: `{ light = "fjord", dark = "fjord" }`. A name can be a built-in theme (see [Themes](#themes)), a file in `themes`, `ghostty`, or `ghostty:Name`. | `fjord`, dark or light as the appearance is |
| `font-family` | The terminal font. | `JetBrainsMono Nerd Font` |
| `interface-font` | Font for tabs, sidebar, headers and panels | Inter |
| `interface-style` | `insensical`: greys around the terminals, with the theme's accent and state colours. `terminal`: the theme's colours (From the terminal theme in the settings). `isc tui` is `terminal` unless this is set. | `insensical` |
| `background-opacity` | How much of the desktop each pane hides, 0.2 to 1. At 1 a pane is the theme's background, solid. Settings > Interface > Panes. | `1` |
| `interface-opacity` | How much of the desktop the sidebar hides, 0.2 to 1. The space around the panes is never thinner than its words can be read on. A light sidebar is never thinner than 0.88. Settings > Interface > Window. | 0.9; 1 with `background-blur = false` |
| `background-blur` | Whether the desktop is asked to blur what shows through the window, as strongly as it blurs. It's one request for the whole window. | `true` |
| `at-login` | What insensical does when you log in. `off`: nothing. `window`: opens the window. `background`: starts in the tray (the menu bar on a Mac) with no window, or opens the window if your Linux desktop shows no tray. | `off` |
| `motion` | Whether sheets, notices and moved panes fade in, the working mark turns and cursors blink. `system` follows the desktop. | `system` |
| `font-ligatures` | Whether symbols side by side are drawn as the font's ligature, such as `->` and `!=` | `true` |
| `font-size` | Terminal text size in points, 6 to 72. | `12`; on macOS `13` |
| `density` | `comfortable`: each pane is a rounded card with space around it. `compact`: panes sit edge to edge with a hairline between. | `comfortable` |
| `pane-gap` | Space between panes in pixels, 0 to 40 | `12`, or `0` when `density` is `compact` |
| `sidebar-tree` | Tree view: what each project holds, joined by tree lines. `false` lists a project's tabs flat, with no lines and no panes. | `true` |
| `sidebar` | The levels the tree lists under a project's name: `["tabs", "panes"]`, `["tabs"]` or `["panes"]`. An empty list is a problem, and both are used. | `["tabs", "panes"]` |
| `activity-idle` | Whether agents at rest are listed when the sidebar shows only activity | `true` |
| `tabs` | Where tabs show. `sidebar`: down the side, for every project. `top`: along the top, for the current project. | `sidebar` |
| `pane-header` | `full`: what the pane is and does, plus arrange buttons. `name`: the same without buttons. `hidden`: no header; a floating pane keeps its name. | `full` |
| `keymap` | `direct`: each command has its own chord. `leader`: each command is a key pressed after the leader, leaving the chords to the programs. | `direct` |
| `leader` | The key pressed before a command's key when `keymap` is `leader` | `ctrl-space` |
| `shell` | What a pane runs when you give it no command, with arguments: `"fish"`, `"/bin/zsh -l"`. | the login shell, `$SHELL` |
| `input-method` | Whether your system's input method may compose text in a pane, as for Bangla, Chinese or Japanese. | `false` |
| `option-as-alt` | On a Mac, whether Option with a key is Alt to the program, as in a shell's Alt+B and Alt+F, instead of typing the layout's character. | `false` |
| `type-ahead` | Whether what you type in a pane on another machine is drawn at once, a little fainter, before its program shows it. `auto`: when the round trip takes 70 milliseconds or more. `on`: over any link to another machine. `off`: never. See [Other machines, over ssh](#other-machines-over-ssh). | `auto` |
| `open-files-with` | What a file you `Ctrl`+click opens in: `system`, an editor by name (`code`, `cursor`, `zed`, `subl`, `idea`, `nvim`, `vim`, `hx`, `nano`), or a command with `{file}` in it. See [Web addresses and paths](#web-addresses-and-paths). | `system` |
| `term` | The `TERM` a pane's program is told. `xterm-ghostty` gives programs every feature. `xterm-256color` is known on every machine, which matters over `ssh`, and has fewer. | `xterm-ghostty` |
| `scrollback` | History each pane keeps, in megabytes, 1 to 200. | `10` |
| `keep-scrollback` | Whether what panes show is saved when the daemon stops. With `false`, nothing is saved and earlier files are removed as panes close. | `true` |
| `check-for-updates` | Whether the daemon asks GitHub once a day for a new release. With `false`, it asks only when you press Check Now or update yourself. See [A new version installed underneath](#a-new-version-installed-underneath). | `true` |
| `keep-awake` | On a Mac, whether insensical keeps the Mac from sleeping while it runs, so your devices can reach it through a hub or over `ssh`. The display still sleeps, the screen still locks, and closing the lid still sleeps the Mac. A change applies within two seconds. Activity Monitor's Energy tab and `pmset -g assertions` show it as `isc`. If macOS refuses, the daemon says so in its log and runs anyway. On Linux it does nothing. | `true` |
| `agents-at-once` | How many agents one agent can have open at once, started with `isc agent start`, 1 to 64 (section 11). | `8` |
| `agents-deep` | How deep agents can start agents, 1 to 8. | `2` |
| `agents-from-other-machines` | Whether an agent on another machine, running `isc --host` or `isc tui --host` in a pane there, can use this computer. Off, it's refused and told how to turn this on. You at your own terminal are never refused (section 11). | `false` |
| `resume` | Whether agents and other programs can go on where they were after the server or the computer restarts. Claude Code, Codex and Copilot start by themselves, without the options you gave them (section 17). Counts at once. Turning it off forgets the saved commands. If the settings file can't be read, or this line isn't `true` or `false`, nothing starts by itself and nothing is forgotten. Put it above the first `[heading]`. | `true` |
| `tmux-shim` | Whether `tmux` in a pane is answered by insensical, so an agent that opens helpers in tmux panes opens them as panes here (section 11). While on, `tmux` in a pane isn't the real one. | `false` |
| `clipboard` | Whether a program can put text on the clipboard. `focused`: only the program in the pane you're looking at. `never`: no program. No program can read the clipboard. | `focused` |
| `notifications` | Whether you're told when a pane has something for you. | `true` |
| `attention-glow` | Whether a waiting pane takes the waiting colour at its edge and casts a soft light into the gaps around it | `true` |
| `notify-waiting` | Whether you're told when a pane waits for you, or a program asks for you. | `true` |
| `notify-failed` | Whether you're told when a command or agent ends badly. | `true` |
| `notify-done` | Whether you're told when a long command or an agent's turn ends well. | `true` |
| `notify-command` | A program and arguments the daemon runs to tell you. See [When nobody is attached](#when-nobody-is-attached). | none |
| `notify-command-when` | When the command runs. `away`: only with no window, terminal or browser attached. `always`: every time. | `away` |
| `notify-url` | An `http` or `https` address the daemon posts to, to tell you | none |
| `notify-url-when` | When it's posted to: `away` or `always`, as for the command | `away` |
| `notify-url-body` | What's posted. `json`: the title, the message and the rest. `text`: the message alone, with the title in a `Title` header. | `json` |
| `notify-url-token` | A token sent as `Authorization: Bearer …` with what's posted. A secret, shown masked. | none |
| `notify-url-user`, `notify-url-password` | A user and password sent as Basic. The token wins if both are set. Secrets. | none |
| `notify-url-headers` | A table of headers sent with what's posted, for a token. Shown masked; set it with `isc config set`. | none |
| `long-command` | Seconds a command runs before its end is news: the pane is marked done or failed, and you're told if you weren't looking. 1 to 3600. | `30` |
| `sound` | Which notifications make a sound. `needs-you`: a pane that waits or failed. `all`: those, and a softer sound for a finish. `off`: none. | `needs-you` |
| `tray` | On Linux, whether insensical has a tray icon, marked while a pane needs you, with a menu of those panes. | `true` |
| `menu-bar` | On a Mac, whether insensical has a menu bar item that counts and lists the panes that need you. | `true` |
| `dock-badge` | On a Mac, whether the number of panes that need you is on the Dock icon. | `true` |
| `[tui]` | What `isc tui` does differently from the window, which never reads this table: `appearance`, `theme` (`terminal` is the terminal's own colours), `activity-idle`, `interface-style`, `motion`, `attention-glow`, `type-ahead`, `clipboard`, `keymap` and `leader`, each overriding the top-level one, plus `colours` (`auto`, `truecolor`, `256`, `16`) and `mouse` | `colours = "auto"`, `mouse = true` |
| `[keys]` | Keys and the command each one runs, or `none`, in either keymap | empty |
| `[modes]` | Modes of your own, and the resize mode: a table for each, with a `title`, a `timeout` and the keys that work in it. See [Changing keys](#changing-keys). | `resize` |
| `[icons]` | A program's name and its tile: a program that has one, a mark, or `{ mark = "docker", colour = "#ff8800" }`. See [Icons for your own programs](#icons-for-your-own-programs). | empty |
| `[commands]` | Commands of your own: a name and a list of steps. See [Changing keys](#changing-keys). | empty |
| `[keys.direct]` | The direct keymap, written out. It lies over the defaults: your lines win, a default you don't mention stays, and `none` takes a default key away. | the keys in the table above |
| `[keys.leader]` | The leader keymap, written out. Each key is the one you press after the leader. It lies over the defaults like `[keys.direct]`. | the keys in the table above |
| `[hosts]` | Other machines by name and where `ssh` goes for each: `build = "me@build.example.com"`. Also `{ ssh = "…", icon = "…", careful = true }`: an icon (`server`, `laptop`, `desktop`, `mini`, `nas`, `board`, `container`, `cloud`), and a mark for one to be careful on. `isc host add` writes these, and `node = "…"` for a tailnet machine. See [Other machines, over ssh](#other-machines-over-ssh). | empty |

The file `isc config` prints sets `theme` to `{ light = "fjord", dark = "fjord" }`, shows `shell` and `interface-font` as lines to uncomment, and writes out `[keys]`, `[keys.direct]` and `[keys.leader]` with their defaults.

For the theme file format, see [A theme file](#a-theme-file).

### `isc` commands

**Exit codes.** Every command ends with one of these, and `isc --help` lists them:

| Code | Means |
|---|---|
| 0 | Done |
| 1 | Failed. This includes no server running, and a refusal the server gave that `isc` can't tell from other failures |
| 2 | Wrong usage: an option or value that isn't one |
| 3 | No such thing, or several: a pane, tab, project, machine or setting that isn't there, or a name that fits several (nothing is done, and they're listed) |
| 4 | Refused: anything that isn't allowed, such as a right this connection wasn't given (`--rights`), a pane that keeps agents out, typing into your own pane, or an answer of no |
| 124 | Out of time: `--timeout` ran out. What it waited for keeps running |
| 130 | You pressed Ctrl+C while it waited. What it waited for keeps running |

**What an error looks like.** In text, on standard error, `isc` says what went wrong and a word for the kind of
error in brackets, and, when one command would help, a line that starts `try:`:

```
isc: no such pane: pane:5 [not_found]
try: isc ls
```

A plain failure has no bracket. With `--json` the error is one line of JSON on standard output, and nothing goes to
standard error:

```json
{"error":{"code":"not_found","message":"no such pane: pane:5","about":{"pane":5},"retry":false,"next":"isc ls"}}
```

`code`, `message` and `retry` are always there. `about` (the pane, tab or project it is about) and `next` are left
out when there is nothing to say. `retry` is `true` when the same request may work later. A command that has
already printed JSON prints the error as its last line. The word is one of `bad_request` (wrong usage, exit 2),
`not_found` and `ambiguous` (exit 3), `refused` (exit 4), `timeout` (exit 124), and `conflict`, `busy`,
`unavailable`, `too_large`, `unsupported`, `failed` and `nobody_to_ask` (exit 1). A refusal never has a `next`, and with `--host` no
error has one. A wrong option or value that `isc` itself rejects is told in the same way with `--json`; without it,
you see the usage message of the command.

The commands that run a program or wait for one (`isc run --wait`, `isc split --wait`, `isc wait`, `isc ask` and
`isc agent start --quiet`) pass on the program's own status instead, as `isc` has it in its
last line (`exit 7`), and 128 plus the signal's number if a signal ended it (`exit 143`). A program may also exit
with 3, 4 or 124, so a status of those could be either: the last line says which, and with `--json` the code is always
`isc`'s own and the status is the `exit_code` in the answer. Without a last line, as with `isc agent start --quiet`,
the two can't be told apart: use a status that isn't one of these in what you run.

Run these in any terminal. Placeholders and options:

- `PANE` is a pane's number (`3` or `pane:3`) or its name. `TAB` is a tab's number (`7` or
  `tab:7`) or its name. A project is its name or number (`4` or `project:4`).
- A pane's or tab's name matches whatever its case; one that fits more than one does nothing
  and exits with status 3. A project's name must match exactly, and if two share it, the
  first listed is meant.
- Where `[PANE]` is optional, the command acts on the pane you run it in, or outside any
  pane, on the pane with the keyboard.
- Every command accepts `--socket PATH`. Every command about a daemon also accepts `--host
  NAME` to act on a named machine's daemon: see [Other machines, over
  ssh](#other-machines-over-ssh).
- `--rights look,type` asks the daemon for those rights and no others, of `look`, `type`,
  `arrange` and `manage`: see [Who is connected](#who-is-connected).

| Command | What it does |
|---|---|
| `isc ls [--json]` | Lists projects, tabs and panes, a line each, with state, program, directory, name or title, whether it floats or is minimized, who opened it, and whether it keeps agents out. `--json` prints everything the daemon knows. |
| `isc run [--cwd DIR] [--keep] [--name NAME \| --reuse NAME] [--front \| --background] [--wait[=FOR]] [--timeout SECONDS] [--tail N] [--grep PATTERN [--context N]] [--json] [WHERE] [-- COMMAND…]` | Runs a command in a new pane, or the shell if you give none, and prints the pane as `pane:N`. `--cwd` sets the directory (default: where you run `isc`); one that isn't there is an error, and nothing is started. `--keep` keeps the pane when the command ends; press Enter, or use `isc close`, to close it. `--name` names it. `--reuse NAME` starts it in the pane of that name, replacing one whose program ended. `--front` takes the keyboard and `--background` leaves it, whatever pane you run in (see [Running things](#running-things)). `--wait` waits, prints the end of the output and exits with the command's status. `--json` prints the pane's and tab's numbers, and with `--wait` the status and output. Limits: 256 KB for a command and its directory, 4 MB for everything open, 4,096 panes. |
| `WHERE` for `isc run` | Nothing: a new tab in the current project. `--project NAME`: a new tab in that project. `--new-project [NAME]`: a new project for the working directory, called `NAME` if given. `--split right\|down [--beside PANE]`: beside a pane, sharing its space. `--float [--rect X,Y,W,H]`: floating above the current tab. |
| `isc split right\|down [PANE] [--keep] [--name NAME] [--front \| --background] [--wait[=FOR]] [--timeout SECONDS] [--tail N] [--grep PATTERN [--context N]] [--json] [-- COMMAND…]` | The same, beside a pane, in that pane's directory |
| `isc focus PANE`, `isc focus left\|right\|up\|down` | Gives a pane the keyboard: by number, or the focused pane's neighbour on that side |
| `isc float [PANE] [--rect X,Y,W,H]` | Lifts a pane out of the layout, or moves one already floating. The rectangle is in fractions of the tab; default `0.2,0.15,0.6,0.7`. |
| `isc tile [PANE]` | Puts a floating pane back into the layout |
| `isc pin [PANE] [--off]` | Keeps a floating pane above the others. `--off` stops that. |
| `isc follow [PANE] [--off]` | Shows a floating pane over every tab of its project. `--off` shows it over its own tab only. |
| `isc hide [PANE]`, `isc show PANE` | Hides a floating pane while its program keeps running; brings it back to the front |
| `isc scratch [--project NAME]` | Brings the project's scratch pane to the front, or puts it away if it's there with the keyboard. Starts it the first time. `--project` names a project other than the one in front. |
| `isc floats show\|hide` | Shows or hides the current tab's floating panes |
| `isc minimize [PANE]`, `isc restore PANE` | Puts a pane away, program running and size kept; brings it back where it was |
| `isc zoom [PANE] [--off]` | Gives a pane the keyboard and lets it fill its tab. `--off` stops that. |
| `isc swap A B` | Swaps the places of two panes |
| `isc put PANE left\|right\|above\|below [--of OTHER] [--tab TAB]` | Moves a pane to that side of another pane, or of all the panes of a tab |
| `isc resize left\|right\|up\|down [PANE] [--by PERCENT]` | Moves the divider a pane shares with its neighbours in that direction, by 5% of the divided space unless you set `--by`. |
| `isc rename PANE NAME` | Names a pane, shown instead of its directory and title. `""` removes the name. |
| `isc clear [PANE] [--tab [TAB]] [--project [NAME]] [--force]` | Empties a pane's history and screen, or every pane's of a tab or project, and has each program draw again. Busy panes are named and nothing is cleared, unless you give `--force`. |
| `isc close [PANE]` | Closes a pane and ends its program |
| `isc restart PANE [--wait [--timeout SECONDS]] [--json]` | Ends a pane's program and runs its command again. It returns once the new program runs, so what you ask of the pane next is asked of it; if the old one hasn't ended in 10 seconds, it says so and exits with 124. `--wait` waits until the restarted program ends and exits with its status, or 124 when time runs out. `--json` prints the ids, the directory and a `cursor`, then with `--wait` the ids again with `exit_code` or `timed_out` |
| `isc resume PANE [--json]` | Starts the program that waits in a pane after a restart. Exits 3 if nothing waits there, and 4 from inside a pane |
| `isc resume PANE --cancel [--json]` | Drops what waits in a pane and opens the shell there, running nothing |
| `isc resume PANE --always [--json]` | Saves a rule that starts the pane's exact command in its folder by itself after a restart, prints it, then starts what waits there |
| `isc close --opened [PANE] [--json]` | Closes every pane that `isc run`, `isc split` or `isc agent start` opened from inside the pane you run it in (or `PANE`), and those they opened, except one you've typed into or focused. `--json` prints one object, `pane` and, if any stayed open, `left_open` |
| `isc tab next`, `isc tab prev` | Goes to the next or previous tab of the current project, wrapping round |
| `isc tab select TAB` | Goes to a tab |
| `isc tab close [TAB]` | Closes every pane in a tab, or the current tab |
| `isc tab move TAB INDEX` | Moves a tab to a position among its project's tabs, counted from 0 |
| `isc tab rename TAB NAME` | Names a tab. An empty name removes it. |
| `isc project new [DIR] [--name NAME] [--make] [--front \| --background] [--json]` | Opens a project for `DIR`, or the current directory, named after it unless `--name`. `DIR` must exist: `--make` makes it, with its parents, on the machine the command is for, and opens nothing if that fails. On another machine, give `DIR` from `/` or `~`. `--json` prints `{"project":3,"tab":7,"pane":12,"cursor":"k3f9aqx2m7bd.4900"}`, the cursor being the place just after the pane opened. |
| `isc project open [FILE\|-] [--here \| --again] [--yes] [--front \| --background] [--json]` | Makes the project a file describes: see [A project in a file](#a-project-in-a-file). `FILE` is the file, or a directory holding `.insensical.toml`; default the current directory. An open project of the same name and root is gone to, unless `--again`. A file that starts programs asks first, and again when it changes; `--yes` answers for you. `--here` adds its tabs to the project of the pane you run in; `-` reads the file from standard input, and asks nothing and remembers nothing, so a file that starts programs needs `--yes`. `--json` prints `{"project":3,"cursor":"k3f9aqx2m7bd.4900"}`, the cursor being a place from just before it opened anything, or from now for a project that was open already; the list of what a file starts then goes to standard error. |
| `isc project save [FILE] [--force]` | Writes the project in front as such a file: `.insensical.toml` in the project's directory, or `FILE`, or `-` for standard output. It won't write over a file without `--force`. |
| `isc project select NAME` | Goes to a project |
| `isc project rename NAME NEW` | Renames a project |
| `isc project icon NAME [--mark MARK] [--colour #rrggbb] [--svg FILE]` | Chooses what a project is shown by. With none of them, it's the first letter of its name again. |
| `isc project move NAME INDEX` | Moves a project to a position among the projects, counted from 0 |
| `isc project close NAME` | Closes a project and everything running in it |
| `isc send PANE TEXT [--enter]` | Types text into a pane, as if at its keyboard, then Enter with `--enter`. Refused where a command from before the daemon stopped waits at the prompt, or keys typed in an earlier program may still be on the line |
| `isc upload PANE FILE… [--json]` | Keeps files in the pane's directory, in `.insensical-uploads`, and types their paths into the pane, each followed by a space. `--json` prints one object, `pane` and `paths` |
| `isc key PANE KEY…` | Presses keys by name, in order: `ctrl-c`, `enter`, `escape`, `shift-tab`, `a` |
| `isc attach [PANE]` | Shows a pane in this terminal and lets you type into it. `Ctrl+]` leaves. |
| `isc`, `isc tui` | Draws the whole interface in this terminal. `isc` alone does so only for a person at a terminal; in a script, a pipe or one of insensical's own panes it lists the commands. `Ctrl+Space` then `D` leaves. See [The whole interface in a terminal](#the-whole-interface-in-a-terminal). |
| `isc capture PANE [--last [N]\|--screen] [--tail N] [--grep PATTERN [--context N]] [--since TOKEN] [--all] [--json]` | Prints the end of a pane's screen and scrollback as text, at most 4 KB, ending with a line that says what was left out and the token `--since` reads on from. `--last` is what the latest command printed and how it ended. |
| `isc ls [--program NAME] [--state STATE[,STATE…]] [--opened] [--here] [--json]` | Lists only the panes that fit, under the projects and tabs that hold them |
| `isc wait PANE --prompt\|--quiet SECONDS\|--address\|--output PATTERN` | Waits until the running command ends (printing the end of its output and exiting with its status), until nothing is printed for a while, until a local address is shown (printing it), or until a line matches (printing it) |
| `isc agent start AGENT TASK [--split right\|down] [--front \| --background] [--cwd DIR] [--name NAME] [--json] [--wait \| --quiet] [--timeout SECONDS]` | Starts claude, codex or gemini with a task in a new pane and prints it, and with `--wait` then its reply; with `--quiet`, alone, printing only its answer. See section 11. |
| `isc agent wait PANE [--json]`, `isc agent reply PANE [--json]` | Waits for an agent's turn to end and prints its whole reply or its question; prints its last reply |
| `isc agent tell PANE MESSAGE`, `isc agent answer PANE yes\|no\|TEXT`, each with `[--wait [--timeout SECONDS]] [--json]` | Gives an agent its next prompt, now or when its turn ends; answers its permission prompt. `--wait` waits for that turn's reply or question |
| `isc ask PANE TEXT [--quiet SECONDS] [--anyway] [--timeout SECONDS] [--json]` | Types a line and Enter, waits for the answer and prints only it; at a shell that marks its commands, exits with the command's status, or with 1 if it isn't known. See [Typing into a pane and reading it](#typing-into-a-pane-and-reading-it) |
| `isc prompt QUESTION [--option TEXT]… [--timeout SECONDS] [--json]` | Asks you a question at your window or `isc tui`, and prints your answer. You pick one of up to six options or, with none, type a line. The text below the table says more |
| `isc history PANE [--all] [--json]` | Prints the commands run in a pane, newest last: when, how long, how each ended, where, and what was typed |
| `isc capture PANE --vt` | Prints all of a pane's screen and scrollback with colours and styles, as escape sequences |
| `isc status STATE [-m MESSAGE] [--resume COMMAND] [-p PANE]` | Reports what a pane is doing: `idle`, `running`, `waiting`, `done` or `failed`. `-m` (`--message`) says what it's about. `--resume` is a command that picks the work up again, offered at the pane's prompt after the daemon has stopped. `-p` (`--pane`) is required outside a pane. |
| `isc status explain [-p PANE] [--json]` | Explains why a pane is in its current state. `--json` prints one object, `pane` and `why` |
| `isc status clear [-p PANE]` | Forgets what a program or hook reported for a pane, and puts it at rest |
| `isc notify TITLE [BODY] [-p PANE]` | Asks for your attention on a pane's behalf |
| `isc notify --test` | Runs `notify-command` and posts to `notify-url` now, and says how each went |
| `isc notify --sinks` | Says what those two are set to, how the last send to each went, and how many weren't sent |
| `isc mute [PANE] [--off]` | Stops a pane sending notifications. `--off` lets it again. Its state still shows. |
| `isc protect PANE [--off]` | Keeps agents out of a pane: a program in another pane can't read it, wait on it or type into it, close it or put it to sleep, and `isc` there exits with 4. `--off` lets them in, and is refused in a pane. |
| `isc integrate [AGENT] [--remove] [--yes] [--force]` | Sets an agent up to use insensical (hooks, a skill and a note at each session's start), after showing you the change and asking. With no agent named, offers each one found. `--remove` takes them out. `--yes` skips the question. `--force` replaces a skill of that name you wrote. |
| `isc integrate [AGENT] --status` | Changes nothing. Prints, as JSON, for each agent whether it's found and set up, how its hooks, skill and note stand, and what's left for you |
| `isc guide [layout\|reading\|acting\|waiting\|agents]` | Prints the guide agents are taught: where they are, where to act, one topic at a time. |
| `isc wait PANE [--until STATE]… [--timeout SECONDS]` | Blocks until the pane reaches a state: `idle`, `running`, `waiting`, `done`, `failed` or `closed`. Without `--until`: `done`, `failed`, `waiting` or `closed`. Prints the state reached. Exits with 124 when time runs out. |
| `isc wait PANE PANE… --any\|--all [--until STATE]… [--timeout SECONDS] [--json]` | The same for several panes: until one is done, or until every one is. Prints each pane's state and the program's status where known; exits as [Waiting](#waiting) says |
| `isc wait PANE --output TEXT [--timeout SECONDS]` | Blocks until the pane's screen or history shows the text. Exits with 124 when time runs out. |
| `isc events [--kind K] [--pane P] [--project P] [--opened] [--state S] [--failed] [--now] [--after CURSOR] [--count N] [--timeout S] [--keep] [--json] [--list]` | Prints what happens, a line each, until interrupted. See [Events](#events). Exits with 0 after `--count`, 124 on time and 75 if cut; `--keep` connects again when cut. |
| `isc api [REQUEST]` | Sends the daemon one request as JSON, from the argument or standard input, and prints the answer as JSON |
| `isc api [--json]`, `isc api NAME [--json]` | Lists every request, or says what one holds, with an example. Needs no daemon. |
| `isc do NAME [--yes] [--json] [--front \| --background]` | Runs a command by name: one of your own from `[commands]`, or one of the window's. Prints each new pane as `pane:N`, or with `--json` the ids of the new panes, tabs and projects. Stops at the first step that fails. `--yes` goes ahead where a step would end what's running. |
| `isc project sleep NAME` | Ends every program in the project and keeps its tabs, panes and what they showed. Doesn't ask. |
| `isc project wake NAME` | Puts a shell in each pane of a sleeping project, in the pane's directory |
| `isc project mute NAME [--off]` | Stops every pane of the project sending notifications, including panes opened later. `--off` lets them again. |
| `isc usage [--json]` | Prints what the programs in each pane use: memory, processor time and process count, with a total for each project |
| `isc clients [--json]` | Lists the windows, browsers, `isc tui` and hub notifications connected to the daemon, one session each: what it is, its machine or device, version, rights, connections, process, and the pane it's looking at |
| `isc disconnect SESSION` | Ends every connection of another session, by the number `isc clients` shows (`7` or `session:7`). Needs the right to `manage`. |
| `isc config` | Prints a settings file with every setting at its default and every key of both keymaps |
| `isc config get NAME` | Prints a setting's value from the file, or its default. With `--host`, from that machine's file. |
| `isc config set NAME VALUE` | Gives a setting a value, changing only that line. With `--host`, one of the daemon's settings on that machine. `--stdin` in place of `VALUE` reads it from standard input, out of sight of other users. |
| `isc config reset NAME` | Takes a setting out of the settings file, leaving its default. With `--host`, as `set`. |
| `isc completions bash\|zsh\|fish` | Prints what that shell needs to complete `isc` commands, including the panes, tabs and projects that exist |
| `isc shell-integration bash\|zsh\|fish` | Prints what that shell needs to tell its pane where each command starts and ends, and its exit status. fish 4 and later doesn't need it. |
| `isc --host NAME forward PORT` | Makes port `PORT` of another machine reachable here at `http://localhost:PORT`, or at another number if that is taken, until you press Ctrl+C. `--open` opens it in your browser, `--pane PANE` ends it with that pane of the other machine, and `--json` prints its state as JSON lines. Exits with 130 on Ctrl+C, 1 when it ended by itself, 3 if the pane isn't there and 4 if refused. See [Other machines, over ssh](#other-machines-over-ssh). |
| `isc rule add WHEN THEN [--for-days N] [--json]` | Makes a lasting rule. `WHEN` is one of `--when-ends any\|failed\|ok [--pane P]`, `--when waiting\|failed\|done [--pane P \| --project X \| --any] [--for 5m]` and `--at HH:MM [--days mon,tue,…]`. `THEN` is one to three of `--notify WORDS`, `--restart`, `--run [--dir D] [--keep] -- ARGV…` and `--tell PANE WORDS`, done in the order given. `--pane` is a pane's number or name, and the pane you run it in if left out. Exit 2 if a flag is wrong. |
| `isc rule ls`, `show N`, `log N` | List the rules, show one, or list one's goes, as text or `--json`. |
| `isc rule pause N`, `resume N`, `rm N` | Stop a rule, let it act again, or remove it. `N` is `7` or `rule:7`. |
| `isc --host NAME forward ls` | Lists the ports that programs on other machines hold open on that machine (`isc forward ls` for this one), as text or `--json`. |
| `isc --host NAME forward close ID` | Ends one of them, by the number `forward ls` shows (`7` or `forward:7`). Needs the right to `arrange`. Exits with 3 if there is none. |
| `isc host add NAME WHERE [--no-keep] [--yes]` | Names another machine. Then, after one yes that lists every change, it puts this version of `isc` there if needed and keeps its daemon running. `--no-keep` leaves the second out, and `--yes` doesn't ask. With no terminal and no `--yes`, it only saves the name. Never restarts a server. Exit 0, 1, 4 or 130. `WHERE` is what you'd give `ssh`. `--icon I` and `--careful` set those on it. A tailnet machine is kept by its node; `--no-node` keeps it as typed. |
| `isc host set NAME` | Changes what's set on a machine: `--ssh WHERE`, `--icon I` or `--no-icon`, `--careful` or `--no-careful`, and `--name NEW` to rename it. Only what you give changes. |
| `isc host ls [--json]` | Lists the machines you've named, with where `ssh` goes and what's set on each. It also says the version each had when last met, whether that's behind this one and how long ago, from `host-versions.json`, without reaching any machine. `--json` includes `node`, `version`, `behind` and `seen`. |
| `isc host put --all [--yes]` | Meets every named machine, four at a time, prints a line for each, asks once, and puts this version on those that are behind, one at a time. Newer, package-installed (or an `isc` found before `~/.local/bin`), unreached machines and ones with no `isc` are left alone. Servers aren't restarted. Exit 0, 1, 4 or 130. |
| `isc host restart --all [--yes]` | The same for servers older than the `isc` beside them. The plan says how many panes would end, and a machine that would end more by then is left alone, as is a server that can't move over and doesn't say how many panes it has. |
| `isc host answer NAME` | Runs your `ssh` to the machine at your terminal so it can ask: a host key, passphrase, password or sign-in. Then it meets the machine, and succeeds only if it was reached. `NAME` can be where `ssh` goes. |
| `isc host rm NAME` | Forgets a machine's name |
| `isc host check NAME` | Meets the machine and prints four lines: reached and round trip, a working insensical version, server running, and what's open. A failing line says what to do. It changes nothing there, and exits non-zero unless the machine is ready. |
| `isc host restart NAME [--yes]` | Restarts the server on a machine running an older version than its installed `isc`. It says what that comes to and asks; `--yes` doesn't. A server that can move keeps what runs in its panes. |
| `isc host put NAME` | Brings this version's `isc` to a machine over `ssh`, never a newer one. An `isc` there that can update itself runs `isc upgrade --version` for this version; if it can't reach GitHub, a Linux machine is sent a copy in `~/.local/bin` instead, with no sudo. A copy a package or Homebrew owns is left alone, and you get the command to run there; so is one built from source, and you're told to build the new version there. A copy built from source sends itself to a Linux machine. It asks first; `--yes` doesn't. A server running there is left alone unless you pass `--restart-server` or answer yes to a second question. |
| `isc proxy` | What `isc --host` runs on the other machine, through `ssh`. You don't run it yourself. |
| `isc hub [--port N] [--listen ADDR] [--tls-cert FILE --tls-key FILE] [--name NAME]… [--guest-port N] [--guest-name NAME]…` | Serves insensical to a browser, on this machine only unless given a certificate. `--name` is another name browsers reach it by. `--guest-port` (7434) and `--guest-name` are the port and names of the door a public address leads to. See [In a browser](#in-a-browser) |
| `isc hub setup` | Walks you through reaching this computer from a browser or phone: hub or joined machine, how you'll reach a hub, starting by itself, and adding a device with its code. It ends on the equivalent commands. |
| `isc hub device add` | In a terminal, with no `--name`: opens a form that asks for the name and the rest, starting from the flags you gave, and ends on the code to scan |
| `isc hub device add --name NAME [--rights …] [--uses N\|any] [--expires 10m\|never] [--stays 1h\|1d\|always] [--only project:NAME\|pane:N] [--far] [--public] [--url BASE] [--json]` | Adds a device and prints its code once, as a link and a code to scan. The link pairs one browser for ten minutes unless told otherwise; `--uses any` with `--expires never` is refused unless the device may only look. `--stays` is how long the device stays paired. `--only` makes a guest that sees one project or terminal and may look, or look and type. |
| `isc hub device pair-again NAME [--expires TIME] [--url BASE] [--json]` | Makes a new one-use code for a paired device; the browser that pairs with it replaces the device's browsers |
| `isc hub device ls [--json]`, `isc hub device rm NAME [--with-approved]` | Lists the devices, with what each sees and which device added it; ends one and closes every browser paired with it, and with `--with-approved` the devices it added from its page |
| `isc hub device set NAME --far\|--no-far` | Lets a paired device open your other machines' terminals through this computer, or keeps it to this one |
| `isc hub push ls [--json]`, `isc hub push test [--at MACHINE] [--json]` | Lists the browsers sent notifications, and which hear your other machines; sends each a test and says how its push service answered. `--at` tests as from that machine. |
| `isc hub open [--print\|--json]` | Opens insensical in your browser on this computer, signed in as `This computer`, from an address that works once, for ten minutes. `--print` or `--json` prints it and opens nothing. |
| `isc hub status [--json]` | Says whether `isc hub` is running, where, what keeps it running and whether it's the installed version. Without `--json` it also says if it can't speak to the daemon |
| `isc hub check [--json]` | Says whether the hub is working, a line for each thing: running, version, daemon, what starts it, its names, Tailscale, devices. A failing line says what to do. It changes and starts nothing, and exits non-zero if any line fails |
| `isc hub log [--json] [--limit N]` | Shows the hub's history of devices and machines, newest first: a device paired, approved, removed or ended, a machine joined or left, a device banned. It reads the hub's own file on this computer, starts nothing, and isn't offered through the hub or its page. `--json` gives one entry to a line, with the time in UTC, and `--limit` the newest N (50 if left out) |
| `isc hub start [OPTIONS]`, `isc hub stop` | Turns the hub on and keeps it running, back after a login (a user service, switched on, and lingering) or when the window opens; stops it now and turns it off |
| `isc hub restart [OPTIONS]` | Starts the running hub again as the installed `isc`, on its port, with the options given kept |
| `isc hub tailscale on`, `off`, `status [--json]` | Has Tailscale serve `isc hub` to your tailnet at `https://` and this computer's name; takes that mapping away; says whether it's served, and why not |
| `isc hub invite NAME [--url BASE] [--json]` | On the hub, prints a line that joins one machine to it, within ten minutes. See [Joining another machine to your hub](#joining-another-machine-to-your-hub) |
| `isc hub join`, `isc hub leave` | Joins this machine to the hub of a line `invite` printed, read from the terminal or standard input; leaves it, and the hub forgets it, so `isc hub` listens again |
| `isc hub machine ls [--json]`, `isc hub machine rm NAME` | On the hub, lists the machines joined to it, with the version each said it runs and whether that's behind this one; takes one away at once, by its name or id |
| `isc hub ban ID`, `isc hub unban ID` | On the hub, carries nothing more for a device, by its id; lifts that |
| `isc hub rekey` | Gives this machine a new hub key, machine key and id, once you say yes (`--yes` doesn't ask): each device pairs again, each machine joined to this hub leaves it and joins again, and a joined machine joins its hub again |
| `isc hub public on`, `off`, `status [--json]` | Has Tailscale Funnel open a public address to devices made with `isc hub device add --public`; removes those devices and the address; says whether one is open, where, and for which devices |
| `isc tmux COMMAND…` | Answers a `tmux` command with insensical's panes, as the `tmux` a pane finds with `tmux-shim` on does. See section 11. |
| `isc daemon` | Runs the daemon in the foreground |
| `isc daemon start` | Keeps the daemon running after you log out, and starts it with the computer. A running daemon is left as it is. On Linux it needs systemd. On a Mac it starts the daemon when you log in, and the daemon doesn't run with nobody logged in. |
| `isc daemon stop [--yes]` | Stops the daemon and every program it runs, and turns its service off. The layout and what the panes show are saved. It says what would end and asks first; `--yes` skips the question. Linux with systemd, or a Mac. |
| `isc kill-server` | Stops the daemon and every program it runs, and returns once it's gone. The layout comes back the next time it starts. Also works on a daemon of another version. |
| `isc restart-server [--yes]` | Moves the running daemon to this version while the programs in its panes keep running. It asks first, and exits 1 on no; `--yes` skips the question. With no daemon running, it starts one. |
| `isc upgrade [--version X] [--check [--json]] [--yes]` | Downloads the latest release's signed record and this machine's file, checks the file against the record, and replaces yours: `isc` alone, or `insensical` and `isc` from the tarball together. It asks first; `--yes` doesn't, and with no terminal and no `--yes` nothing is installed. Where the directory needs a password, it uses `sudo`. `--version` installs that release, older or not; without it, an older one is never installed. `--check` says what there is and installs nothing; with `--json` it prints one object, `{"running": "0.6.0", "latest": "0.6.1" or null, "update": ""}`, where `update` is empty if this copy can replace itself and otherwise says who updates it. A copy from a package or Homebrew isn't replaced: it prints the command that updates it. A copy built from source says "This copy was built from source. Build the new version the same way." It exits with status 1 when there's a newer version and nothing was installed. |
| `isc version` | Prints this version and the running daemon's, with the protocol and terminal engine of each, the daemon's process number, and whether they can talk to each other. A copy built from source shows its commit after the version, as `0.7.0+91c21a3d`, with `-dirty` added if it had uncommitted changes. While `isc hub` runs, one line gives its version and process number, and says if a newer one is installed. When a newer release is known, one more line says so |

**Asking you a question.** A program in a pane can ask you something with `isc prompt "Which branch?" --option main --option next`. Your window or `isc tui` shows who asks, the question and the options, or a line to type when there are none. The first answer counts. The question and each option are 200 characters at most, shown whole, and a pane can have one question waiting at a time, three in all.

In the window and `isc tui`, the question hangs where the command palette does, under a line that starts "A program asks" and names the pane and program, in the program's own words. Press 1 to 6 or click an option, or type your answer and press Enter (200 characters at most). Esc puts it away. It takes no key, Esc included, until you've stopped typing for a moment with it in front of you, so keys you meant for a pane, such as a password, never reach it; "Takes keys after a pause" shows while it waits. A question asking you to allow something comes first: a program's question waits behind it and shows once you've answered. When several wait, you see the oldest first and how many more there are.

It's only a question: it never asks you to allow anything, and what you answer gives the program no right. While insensical asks you to allow something, a program's question waits behind it. With `isc tui` open and no window, you also get a notice on the desktop.

`isc prompt` prints your answer and exits with 0. It exits with 4 if you put the question away, 124 if no one answered in time (`--timeout`, 300 seconds if left out, 3600 at most), and 1 with `nobody_to_ask` at once if no window or `isc tui` is open. After you put a pane's question away, that pane can't ask again for 30 seconds: `isc prompt` exits with 1 and `busy`, and you aren't asked, so a script that asks until it's answered can't keep you from your panes. With `--json` it prints `{"answer": "main"}`, or `{"answer": null, "reason": "put_away"}` or `"timed_out"`. Pages, phones and guests can't ask or answer.

### Files and directories

| What | Linux | macOS |
|---|---|---|
| Settings | `~/.config/insensical/config.toml` (`$XDG_CONFIG_HOME`) | the same |
| Your own themes | `~/.config/insensical/themes/<name>.toml` | the same |
| Drawings for projects' icons, kept by the daemon, and your own | `~/.config/insensical/icons/<name>.svg` | the same |
| Drawings a window was sent by its daemon | `~/.local/state/insensical/drawings/<name>.svg` | `~/Library/Application Support/insensical/drawings/<name>.svg` |
| The version of `isc` each named machine had when last met, which `isc host ls` shows; closed to other users | `~/.local/state/insensical/host-versions.json` | `~/Library/Application Support/insensical/host-versions.json` |
| Saved layout | `~/.local/state/insensical/state.json` (`$XDG_STATE_HOME`) | `~/Library/Application Support/insensical/state.json` |
| A short-lived mark that something started by itself a moment ago. It goes by itself within a few minutes or at a normal stop | `~/.local/state/insensical/started.json` | `~/Library/Application Support/insensical/started.json` |
| A saved layout that could not be read, set aside | `~/.local/state/insensical/state.json.unreadable` | `~/Library/Application Support/insensical/state.json.unreadable` |
| The highest number given to a pane, tab or project so far, or a little past it, so that none is ever given twice | `~/.local/state/insensical/numbers` | `~/Library/Application Support/insensical/numbers` |
| Which saved layout the numbers belong to: a random name that changes when the daemon starts with no layout to go on from | `~/.local/state/insensical/store-id` | `~/Library/Application Support/insensical/store-id` |
| What your phones know this computer's notifications by: a random name, closed to other users. Delete it and your phones may get what's waiting once more | `~/.local/state/insensical/told-by` | `~/Library/Application Support/insensical/told-by` |
| The last number your phones were given news by, so that a clock set back doesn't silence them | `~/.local/state/insensical/told-number` | `~/Library/Application Support/insensical/told-number` |
| What each pane showed when the daemon stopped | `~/.local/state/insensical/screens/<pane number>` | `~/Library/Application Support/insensical/screens/<pane number>` |
| For each pane, the command its program gave to start it again ([Environment variables](#environment-variables)), closed to other users: the command's arguments can be secret | `~/.local/state/insensical/resumes.json` | `~/Library/Application Support/insensical/resumes.json` |
| Agents declined | `~/.local/state/insensical/agents-declined` | `~/Library/Application Support/insensical/agents-declined` |
| The project files you've said may start their programs, each as a number made of its path and what it holds | `~/.local/state/insensical/project-files-allowed` | `~/Library/Application Support/insensical/project-files-allowed` |
| A project written down, where you keep it | `.insensical.toml` in the project's directory | the same |
| The devices of `isc hub`: each one's rights, its code until it's used, and the keys of the browsers paired with it | `~/.local/share/insensical/hub/access.json` | `~/Library/Application Support/insensical/hub/access.json`  |
| The key `isc hub` signs notifications to browsers with, closed to other users | `~/.local/share/insensical/hub/vapid.key` | `~/Library/Application Support/insensical/hub/vapid.key`  |
| The hub's history of devices and machines, which `isc hub log` shows, closed to other users | `~/.local/share/insensical/hub/history.jsonl` | `~/Library/Application Support/insensical/hub/history.jsonl`  |
| A hub's machines, the devices they keep and its open invites | `~/.local/share/insensical/hub/members.json` | `~/Library/Application Support/insensical/hub/members.json`  |
| What `isc hub rekey` left for you to do on other machines, until it's printed. It holds no key | `~/.local/share/insensical/hub/rekeyed.json` | `~/Library/Application Support/insensical/hub/rekeyed.json` |
| The hub a joined machine dials, and its key | `~/.local/share/insensical/hub/joined.json` | `~/Library/Application Support/insensical/hub/joined.json`  |
| What each device was sent, closed to other users. It has no words or computer names. One that can't be read is set aside as `pushed.json.old` in the same folder, which you can delete | `~/.local/share/insensical/hub/pushed.json` | `~/Library/Application Support/insensical/hub/pushed.json` |
| What `isc hub` runs with: its names, port, address, certificate and guest door | `~/.local/share/insensical/hub/settings.json` | `~/Library/Application Support/insensical/hub/settings.json`  |
| Where a running `isc hub` is, its version and the file it was started from | `hub.lock`, beside the daemon's socket | the same |
| Which port `isc hub public on` pointed the public address at, until `isc hub public off` has closed it | `~/.local/share/insensical/hub/funnel` | `~/Library/Application Support/insensical/hub/funnel` |
| That `isc hub start` or the settings sheet's switch left `isc hub` on, where no service keeps it started | `~/.local/share/insensical/hub/on` | `~/Library/Application Support/insensical/hub/on`  |
| That the settings sheet's Tailscale switch, or `isc hub tailscale on`, made the `tailscale serve` mapping, which is the only one either turns off | `~/.local/share/insensical/hub/serve` | `~/Library/Application Support/insensical/hub/serve`  |
| What `isc hub` said when `isc hub start` or the window started it on its own, added to each line, with the one before it as `hub.log.old`; 1 MiB at most each | `~/.local/state/insensical/hub.log` | `~/Library/Application Support/insensical/hub.log`, or `~/Library/Logs/insensical/hub.log` when launchd runs it |
| What a daemon that a window or command started said, with the one before it as `daemon.log.old`; 1 MiB at most each | `~/.local/state/insensical/daemon.log` | `~/Library/Application Support/insensical/daemon.log` |
| The window's size, whether its tabs were hidden, and what was folded in the sidebar | `~/.local/state/insensical/window` | `~/Library/Application Support/insensical/window` |
| What was chosen lately in the palette | `~/.local/state/insensical/palette-recent` | `~/Library/Application Support/insensical/palette-recent` |
| The terminal's description, when the daemon had to compile its own | `~/.local/state/insensical/terminfo/` | `~/Library/Application Support/insensical/terminfo/` |
| The host keys Tailscale holds for a machine of your tailnet that runs its own ssh server, which `ssh` is told to accept for it | `~/.local/state/insensical/tailnet-keys` | `~/Library/Application Support/insensical/tailnet-keys` |
| That the application has said, once, that it keeps running with no window | not written | `~/Library/Application Support/insensical/told-still-running` |
| Socket | `$XDG_RUNTIME_DIR/insensical/daemon.sock` | `$TMPDIR/insensical/daemon.sock` |

`INSENSICAL_CONFIG_DIR` replaces the settings directory. `INSENSICAL_STATE_DIR` replaces
the directory for the layout, screens and declined agents. `INSENSICAL_DATA_DIR` replaces
the directory the hub's folder is in. `INSENSICAL_SOCKET` replaces the socket.

The state directory is closed to other users (`0700`), and so is each file in it (`0600`), because the layout names your directories and commands. The daemon closes them if they're open at start, and writes nothing in a state directory that belongs to someone else.

Only when you tell it to, insensical also writes these files in other programs' directories:

| Agent | File |
|---|---|
| Claude Code | `~/.claude/settings.json`, with a copy at `settings.json.before-insensical` (or under `$CLAUDE_CONFIG_DIR`) |
| Codex | `~/.codex/hooks.json`, with a copy at `hooks.json.before-insensical` (or under `$CODEX_HOME`) |
| Gemini CLI | `~/.gemini/settings.json`, with a copy at `settings.json.before-insensical` (or `$GEMINI_CLI_HOME/.gemini/`) |
| opencode | `~/.config/opencode/plugins/insensical.js` (or under `$XDG_CONFIG_HOME`) |
| pi | `~/.pi/agent/extensions/insensical.ts` (or under `$PI_CODING_AGENT_DIR`) |

### Environment variables

| Variable | Read by | Meaning |
|---|---|---|
| `INSENSICAL_SOCKET` | everything | The daemon's socket. Set inside every pane. |
| `INSENSICAL_PANE` | `isc` | Set inside every pane to its number, so commands run there know which pane they're in. |
| `INSENSICAL_STATE_DIR` | daemon, window | Where the layout, what panes showed and the declined agents are kept. |
| `INSENSICAL_CONFIG_DIR` | window, daemon | Where settings and themes are read from. |
| `INSENSICAL_SCOPE` | window, `isc` | `1` starts a daemon on a socket you named in a systemd scope of its own, as the one on the default socket is. `0` starts it in none. See [The daemon](#the-daemon). |
| `INSENSICAL_NOTIFICATIONS` | daemon, `isc hub` | `clients` makes the daemon leave desktop notifications to its windows, and put no icon in the tray. `isc hub` then shows none when a device pairs. |
| `INSENSICAL_WEB_FILES` | `isc hub` | A directory to serve the page from, in place of the files built into `isc`. For working on the page. |
| `INSENSICAL_ISC` | window, `isc` | The `isc` binary to start the daemon from. When set, it's used before the `isc` beside the program and the one on `PATH`. |
| `INSENSICAL_HOST` | `isc` | The name of another machine, as `--host` takes it. Every command about a daemon then acts on that machine's, except the ones that end something (`kill-server`, `close`, `tab close`, `project close`, `project sleep`), which want `--host` on their own line. `--socket` given on the command line comes first. The daemon doesn't pass it on to its panes. |
| `INSENSICAL_SSH` | `isc` | A program to run in place of `ssh` to reach another machine, with the same arguments. |
| `INSENSICAL_TAILSCALE` | `isc`, the application | A program to run in place of `tailscale`, with the same arguments. When set, no other place is looked in. |
| `INSENSICAL_SYSTEMCTL`, `INSENSICAL_LOGINCTL` | `isc`, the application | A program to run in place of `systemctl`, or `loginctl`, when `isc hub start`, `isc hub tailscale` and the settings sheet start and keep `isc hub` running, and when `isc daemon start` and `stop` keep the daemon running or end that, with the same arguments. |
| `INSENSICAL_ISC_X86_64`, `INSENSICAL_ISC_AARCH64` | `isc` | A file on this machine to send as `isc` when insensical is put on another machine with that processor. When set, it's sent in place of the release's file. It has to be an `isc` for Linux in the version you have here. |
| `SHELL` | daemon | What a pane runs when there's no command and no `shell` setting. `/bin/sh` if unset. |
| `TERMINFO`, `HOME` | daemon | Searched for Ghostty's terminal description. |
| `TERMINFO_DIRS` | daemon | Kept, after the daemon's own directory, when it points a pane at the description it compiled. |
| `XDG_CONFIG_HOME` | window, daemon, `isc` | Where the settings directory is, instead of `~/.config`. Ghostty's and opencode's directories are also looked for here. |
| `XDG_DATA_HOME` | `isc`, the application | Where the hub's folder is, under `insensical/hub`, instead of `~/.local/share`. Linux only. |
| `INSENSICAL_DATA_DIR` | `isc`, the application | A folder used in place of `insensical` under the data directory. The hub keeps its keys and devices in `hub` inside it. |
| `XDG_STATE_HOME` | daemon, window | Where the state directory is, instead of `~/.local/state`. Linux only. |
| `XDG_RUNTIME_DIR` | everything | Where the socket's directory is, on Linux. Where `ssh` runs `isc proxy` without it, `/run/user/` and your user's number is used if it's there, and otherwise `run` under the state directory. |
| `TMPDIR` | everything | Where the socket's directory is, on macOS. |
| `PATH` | daemon, window, `isc` | Every pane inherits the daemon's. The window's is searched for `isc` and for the program that `shell` names. `isc integrate` searches its own for agents. |
| `CLAUDE_CONFIG_DIR`, `CODEX_HOME`, `GEMINI_CLI_HOME`, `PI_CODING_AGENT_DIR` | `isc integrate` | Where each agent keeps its settings, instead of its default directory. |

Set in every pane: `TERM`, `COLORTERM=truecolor`, `TERM_PROGRAM=insensical`,
`TERM_PROGRAM_VERSION`, `INSENSICAL_PANE`, `INSENSICAL_SOCKET`, `OSC7577_TOKEN`. On a Mac
with no locale set, `LANG` too.

`OSC7577_TOKEN` is a secret that's different in every pane, and new each time the pane's
first program starts. With it, a program in the pane can prove that it's the one telling
insensical how to start it again (the Program Resume Protocol, OSC 7577). **insensical uses
those reports to choose which agent session starts again by itself** (see [Stopping,
restarting and new versions](#17-stopping-restarting-and-new-versions)). Anything that has
the token can make reports as that pane's programs, and so may choose which session of
yours starts there. Keep it secret: don't print it, save it or pass it on to another
machine, for example with `SendEnv` in your `ssh` settings. There's
none when the daemon runs as root or with another user's rights, nor in a pane whose program
version 0.9.1 started, until it's started again. insensical never gives a pane's programs a token from outside it.

Set for `notify-command`: `INSENSICAL_EVENT`, `INSENSICAL_TITLE`, `INSENSICAL_BODY`,
`INSENSICAL_KIND`, `INSENSICAL_PANE`, `INSENSICAL_PROJECT`, `INSENSICAL_MACHINE` and
`INSENSICAL_PROGRAM`. See [When nobody is attached](#when-nobody-is-attached).
