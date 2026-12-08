# Changelog

What changed in each release of insensical, newest first. Each release's section is also
its release notes.

## Unreleased

## 0.10.0 - 2026-12-08 18:32 +06:00

### New

- When an agent can't go on, you're told once, and a quiet line says which and why until "It works again".
- `isc ls` says what has stopped a whole agent, such as a usage limit.
- After a restart, Vim, Neovim, tmux, Claude Code, Codex and Copilot start again by themselves.
- `isc rule` makes lasting rules: when a pane ends or waits, or at a time, notify, restart, run or tell.
- `isc prompt "QUESTION" --option TEXT` lets a program ask you to pick or type an answer; it can't grant anything.
- Resume rules in Settings say which other commands start again, wait for you to Resume or Cancel, or are left.
- "Always start this", or `isc resume PANE --always`, starts that exact command after every restart.
- `isc restart PANE` runs a pane's command again; `--wait` waits for it and exits with its status.
- `isc resume PANE` starts what waits in a pane; `--cancel` drops it and opens the shell.
- `isc agent answer --if-question N` answers only the question you saw, and types nothing if it has changed.
- `isc daemon start` also starts the daemon with your computer (on a Mac, at login); `isc daemon stop` ends both.
- `isc host add` can also put `isc` on the machine and keep its daemon running, after one yes.
- `isc host put --all` and `restart --all` update all your named machines; `isc host ls` shows which are behind.
- `isc --host NAME forward PORT` opens another machine's port on this computer; "Forwarded ports" lists them.
- Ctrl+click (Cmd on a Mac) a `localhost` address in another machine's pane to open it in your browser here.
- `isc project open` takes `--here`, to add to the current project, and `-`, to read the file from standard input.
- `isc do` prints the new panes it opened.
- `isc capture --skip N` reads what is above the newest N lines of a pane.
- Drop files on a pane or paste a picture to type their paths; for another machine, the files are sent there first.
- `isc hub check` says how to fix a hub; `isc hub log` shows who paired, joined, left or was removed.
- You're told once when a device pairs by a code or a link; the tray says so until you open a window.
- `isc logs` shows what the daemon said, or the hub with `--hub`.

### Improvements

- pi is now told how to use insensical when a session starts.
- On Linux, a question reaches your phone after 1 minute, not 2, when your screen is locked.
- On Wayland, news can reach your phone sooner when you've left the computer for 3 minutes.
- A finish is told where you last used insensical; `notify-url` and `notify-command` go with the phone's turn.
- Your phone is told only what still stands after 1 to 5 minutes, and only an agent's newest question.
- Muting a pane or a kind ends its waiting news; `isc notify` still reaches your phone after its pane closes.
- A failure in a pane you're watching still reaches your phone if you leave without seeing it.
- Clicking or closing a desktop notification counts as seen; one the desktop can't show goes to your phone at once.
- Your phone gets one notification per computer, 5 minutes apart unless it's a question, retried while it matters.
- A long question from a program shows "↓ more", and you can allow it only once you've seen its end.
- Devices not used for 60 days are marked on the Hub page, in the window and in `isc hub device ls`.
- `isc hub status` says if the hub and daemon can't work together; `isc hub machine ls` shows machines behind.
- The phone page connects again by itself once a machine on another version is updated.
- Removed: `isc list` (use `ls`), `tab new` (`run`) and `agent start --tab` (`agent start`).
- Removed: `isc integrate cursor-agent` (use `cursor`) and `project icon --color` (`--colour`).
- **Scripts:** `isc events` has a new format, with filters, `--now`, `--after`, `--count` and `--keep`.
- **Scripts:** `isc ls --json` is flat lists with a `cursor` for `events --after`; `isc api '"State"'` has the model.
- **Scripts:** what opens a pane or project gives its ids and a `cursor` with `--json`, for `events --after`.
- **Scripts:** `ask`, `capture`, `upload`, `status explain`, `close --opened` and all of `isc agent` take `--json`.
- **Scripts:** errors give their kind and a command to try, and with `--json` they're one JSON line.
- **Scripts:** exit codes are now the same for every command: see `isc --help`.
- **Scripts:** `isc run --wait --json` exits with 0 and gives the program's status as `exit_code`, not `status`.
- `isc agent start`, `tell` and `answer` take `--wait`, which gives the reply to that message.
- `isc wait` takes several panes (`--any`, `--all`); `isc run` and `split` can wait for an address, a line or quiet.
- `isc ls --json` takes filters, and `--state` takes several states.
- `isc send --enter` presses Enter, and `isc run --reuse NAME` reuses a finished pane.
- `--grep` searches all of a command's output that its pane still holds, not only the last 4 KB.
- New names can't be only digits or begin with `pane:`, `tab:` or `project:`.
- What an agent opens no longer takes your keyboard; `--front` and `--background` choose either way.
- A pane says if its directory is gone or a signal ended its program (`isc run --wait`: 128 plus the signal).
- The phone page's keys have `Return` and `Shift` in place of `~`, `|` and `-`.

### Bug fixes

- A phone is no longer told again of a notice that was already sent when a newer one is seen.
- When you update, notices waiting for their time are no longer sent early, and those standing don't vanish.
- A program's question shows Allow in red and Deny plain; a button not ready yet stays readable in light mode.
- Panes no longer stack an empty prompt and a divider at every restart.
- `send-keys` and `isc upload` no longer type into a command from before the daemon stopped that waits at the prompt.
- **Security:** `isc hub rekey` now replaces the hub's own key too. If you ran it because someone may have your `hub` folder, run it again and follow the manual's "If a device or computer is lost".
- Security: after you change a machine's `ssh` address, what you type can't go to the old one.
- Security: links in other machines' panes are checked more strictly.
- Security: a machine's own version can't send control codes to your terminal in `isc host put` and `check`.
- Security: a pairing code with no end and no limit on uses is refused unless it may only look.
- Security: programs in other panes can't close, clear or put to sleep a pane that keeps agents out.
- Security: an agent no longer gets a notification that has anything in it of a pane it's kept out of.
- Security: keeping agents out stops their earlier reads, and waits up to 2 seconds for what they typed or closed.
- A restored or woken pane keeps its earlier text if your `shell` can't start and another shell opens instead.
- A restored or woken pane whose directory can't be entered opens in the next one, and says why.
- If a restored or woken pane's earlier text can't be read, the pane says why and where the file is kept.
- Updating, closing or waking as a project goes to sleep no longer loses panes or brings closed ones back.
- Waking or closing a project during an update no longer loses its panes: you're told to try again.
- `isc agent wait` and `isc agent reply` always give the reply of the turn that just ended, if it gave one.
- `isc wait` sees a state that lasts only a moment, and gives the exit status of a pane that closes at once.
- `isc ask` gives each command's own exit status, or says why it can't, and shows the end of very long output.
- `isc ask` no longer waits for ever after `exit` in a nested shell.
- On a Mac, a shell started with an option like fish's `--features NAME` is no longer taken for a script.
- `isc ask` and `isc send` never add to what's already at a prompt, and `isc ask` never types while a command runs.
- In bash, starship no longer hides failed commands. Put `isc shell-integration` last in `~/.bashrc`.
- `isc wait` and `isc ask` end as soon as their pane closes, and `isc wait --output` finds lines far back.
- `isc wait --address` never gives a stopped server's address, at a shell that marks its commands.
- `isc send`, `key` and `wait` fail if the pane isn't there; `isc key` presses nothing if a key is unknown.
- A missing `--cwd` directory fails, and a program that can't be started is named.
- Commands that only look, and `isc kill-server`, no longer start a server.
- `isc kill-server` no longer loses recent changes or brings back what you just closed, except shells left by `exit`.
- Notifications from `isc notify` and programs are no longer lost when their pane changes or closes.
- A question just after `isc send` or in an `isc notify`'s words, and a finish beside a subagent's failure, are told.
- `isc capture --last` shows output after a cleared screen; `isc history` shows long commands in fish 4.
- `isc host restart` and the window no longer say "Nothing is running there" when they don't know.
- The phone page no longer says "the link is lost" when it connects again by itself.
- The window no longer repeats in a notice what its Needs you panel lists.
- On Linux, files and the settings file open in a pane when your default program, such as `nvim`, needs a terminal.
- `isc host put` also works if another build of the same version there can't connect to this one.

## 0.9.1 - 2026-11-10 22:56 +06:00

### Improvements

- The window stays as you set it while a dialog or the settings is open, only dimmed; it no longer fades almost away.
- Panes are solid by default and the sidebar shows only a little of the desktop (0.9); set `background-opacity` and `interface-opacity` for more.

### Bug fixes

- A sleeping project keeps its tabs and screens through an update; it used to wake as a blank project.
- A pane's `⋯` in the sidebar opens its menu there, not under the pane's header.
- A light sidebar stays light and readable over a dark wallpaper, without a pale band above Needs you or a smudge round a tab's tile.

## 0.9.0 - 2026-11-09 23:44 +06:00

### New

- The page's pane menu has Keep the screen on, so a phone or computer doesn't dim while you watch a pane.
- Hold the window, or the page, light or dark whatever your system says, and give the terminals their own side, such as dark terminals in a light window. Pick a dark and a light theme from previews in their own colours.
- A redesigned window that lets your desktop show through, with a new sidebar, top bar, pane headers, dialogs, palette and settings. Every row and header has a menu (`⋯` or a right-click), and a Needs you panel lists the panes that wait.
- Clear a pane's history and screen with `Ctrl+Shift+L` (`⌘K` on a Mac), its menu, or `isc clear`; the menus of a tab and a project clear every pane in them, and busy panes are asked about first. Finding in the sidebar moves to `Ctrl+Shift+S` (`⇧⌘S`).
- The page on a phone has a new look and a new Home: what needs you is a deck of cards, one at a time. With nothing waiting, All clear shows how things stand, and a Meanwhile line you can share to X. Under it is what's running now.
- On a phone, a bar at the bottom has Home, Everything and Activity, each keeping its place. Everything groups projects by machine, with a search, and Activity is one list, what needs you first.
- The page's bell opens a list of what needed you, finished or failed since the page opened; where notifications are off it asks your browser first.
- The page on a wide screen has a column at the left that leads to Home, Everything and Activity as a phone's does, with nothing to fold; Home's cards stand side by side, the bell opens under itself, and Settings is a button of its own, drawn larger.
- When the page can't reach the hub, it says why (you're offline, or the hub can't be reached) in place of a blank screen, and opens by itself once the hub answers.
- With notifications on, the home-screen icon's badge counts the panes that need you even while the page is closed, and clears once nothing does.
- On an iPhone with iOS 18.4 or later, notifications arrive and open their pane even after iOS clears the page's stored data.

### Improvements

- A pane at a password prompt, from `sudo`, `ssh`, a script's `read -s` or any program that hides what you type, needs you to sign in, and its card on the page asks with a password field.
- On an iPhone, the home-screen app takes the place of the device in Safari once it pairs: it keeps its name, and Safari asks to pair again.
- The page reconnects quietly when you come back to it: nothing is said for the first few seconds, then a small line under the top bar says what it's reconnecting to, and only a longer outage says what may be wrong, with Try again.
- New project: Tab moves between the card's fields and buttons and stays in the card; the arrows walk the folders listed under the directory, and Choose opens your system's folder picker. Tab stays inside every other dialog and sheet too.
- The page on a wide screen fits its panes to its own space by itself, when a tab is shown, when the space changes and when you come back to it; the Fit to this screen and Give the sizes back buttons are gone.
- On a Mac, insensical keeps the Mac awake whenever it runs, not only while `isc hub` runs. Turn it off with Keep this Mac awake on Settings > General.
- Machines and devices are shown by their pictures; their colour setting is gone, and a machine's chip and heading are no longer tinted.
- Settings > Hub shows the version and protocol of the hub: this computer's own, or the one it joined, with a different protocol shown as a warning. Settings > General > Updates shows your own version and protocol.
- Settings > Interface > Layout has a Tree view switch for the sidebar: turned off, each project lists its tabs flat, without tree lines or pane rows; Tabs and Panes switches under it choose the levels.
- The sidebar tree is tighter, projects, tabs and panes share one card, and the sheet of every key has a card per heading.
- Settings has General, Interface and Terminal pages in place of Themes. Interface sets the sidebar's and the panes' opacity apart, and on a Mac, Menu bar and Dock is a card on General.
- New icons: plain signs for controls, and full-colour pictures for machines, devices, projects and settings pages.
- The interface uses the Inter font, and Fjord has a light side and is the default in both light and dark.
- On a light theme, text that programs drew for dark terminals is made readable in the theme's own colours, in the window and on the web page.
- A pane whose program says done or idle while one of its tasks still works now shows running.
- Programs' marks are one size along a row and in their makers' real colours. Many more are in full colour, and Aider, Crush, Droid, Auggie and Paperclip have marks of their own.
- In the sidebar, a pane an agent started in its own tab is listed beside it with the tab's other panes; only what it started in another tab is listed under it.
- The sidebar shows the pane in front on a raised row, with the names above it in bold. A pane coming to the front unfolds its project unless you folded it.
- A Claude Code pane stays running while Claude waits on work it started in the background (a command, a subagent, a workflow), and is done when that has finished.

### Bug fixes

- On a Mac, panes opened from an insensical started from the Dock or Finder use UTF-8: they get your language and region as `LANG` when nothing set one, so letters outside ASCII are no longer read as bytes.
- A project shown by a program's mark is on the mark maker's card, as the program is, and not on the colour picked for its letter; in Name and icon the colour row is faded unless the letter is picked.
- A project's own drawing has no dark rim or jagged corners at its edge.
- A long line that wrapped before insensical was updated or restarted copies as one line, and a link on it opens whole, where each row came out as a line of its own.
- A pane offers an agent's resume command only once, and only if the agent was still running when the daemon stopped, not after you quit it.
- A program in a pane can no longer pass for the window by saying it is one; only the window or `isc hub` installed beside the server, started from a pane, counts as you.

## 0.8.0 - 2026-10-28 01:55 +06:00

### New

- **At login.** Settings > Interface can open insensical when you log in, or start it in the tray (the menu bar on a Mac).

### Improvements

- A copy built from source puts itself on your Linux machines, even over a release of the same version.
- insensical is smaller: 42 MB installed where it was 50, and `isc` 25 where it was 28.
- Tidier settings in the window and on the page: one style of switch, a grey Disconnect, "connected 1h ago" on each connection and "Alert me only when I'm away"; on the page, each machine's state with the hub tagged, and Settings named for its machine.
- The settings dialogs and Add Remote Host show `Esc` and `Enter` on their answers, as the window's other dialogs do.

### Bug fixes

- Each uploaded path is followed by a space, so the next upload or word doesn't run into it.
- `isc project new` refuses a directory that isn't there unless you add `--make`, where it used to open in your home directory; `.` and a bare name are from where you are.
- On a phone, the page's This browser sheet no longer scrolls sideways.
- On a Mac, the settings file says `⌘,` opens the settings.

## 0.7.0 - 2026-10-21 02:30 +06:00

### New

- **`isc hub start` and `stop`.** `isc hub start` turns the hub on and keeps it running, and `isc hub stop` turns it off. They replace `isc hub autostart`. On a Mac, launchd keeps it running and the Mac stays awake while it's on power.
- **An iPhone's home-screen app pairs itself.** In Safari, press Add where the page offers it, and the app opens already paired.
- **The Hub page has Restart Hub**, and a joined machine has the hub's switch too.

### Improvements

- The page connects to every machine you have, so Home shows all their projects without waiting.
- The page lists connections by machine, and who's connected by session.
- A machine that runs another version of insensical sends a notice, and the page says what to run to fix it.
- Projects start folded in the sidebar, new ones too, and the page remembers what you folded on a joined machine.
- `isc hub`, `isc hub status` and `isc version` say what the hub is doing, and a copy built from source shows its commit.
- A joined machine's hub follows an update by itself.
- Agents on other machines can't use a computer until you turn on "Can agents on other machines use this computer?" under Agents in the settings.
- `isc agent tell` works with Claude Code, Codex, opencode, pi and Hermes.
- Small icons (the tray, notifications and the browser tab) show the terminal chip alone, and notifications show insensical's icon on Linux.

### Bug fixes

- A restart no longer leaves your hub down, and `isc hub start` with new options keeps it running.
- The window stays responsive while the server is replaced after an update.
- A machine that leaves its hub (`isc hub leave`, `isc hub rekey`) is gone from it.
- A message waiting for an agent's turn to end is no longer lost.
- Keeping agents out now holds across machines with `isc --host` and `isc tui --host`.
- `isc hub tailscale on` no longer takes over another program's Tailscale mapping.

## 0.6.0 - 2026-10-20 00:59 +06:00

### New

- **insensical updates itself.** `isc upgrade` installs a new version over the one you're running. 0.5.0 can't, so to get this release, update the way you installed 0.5.0.
- **Update checks.** insensical looks once a day for a new release and the window says when one is out, with What's New, Update and Skip. `check-for-updates = false` stops the daily look.
- **Update remote hosts from here.** Hosts that run an older version say so as they connect, and Update Them brings each to this computer's version. It works on a Mac and with package or Homebrew copies.

### Improvements

- `install.sh` checks the release's signature when `minisign` is installed.
- Tab completion offers `--host`, `--socket` and `--rights` only where a command takes them, and completes devices, machines, commands, panes, tabs and projects for the hub commands.
- The settings sheet has a close button.

### Bug fixes

- A hub with machines joined to it can no longer join another hub, which left them dialling a hub that no longer listened.

## 0.5.0 - 2026-10-19 21:16 +06:00

### New

- **Run a hub and join other computers to it.** `isc hub invite NAME` makes a code, and a paired phone or browser reaches every machine joined to the hub from one page, with what each device may do.
- **Pair devices by a code.** Open the code's link, paste it or scan it. Approve a new phone from one that's paired, and pair a device again with `isc hub device pair-again`.
- **Allow and Deny.** insensical asks before a program in a pane changes who can reach this computer.
- **Agents start and talk to other agents.** `isc agent start codex "Review the diff"` opens a helper, which is listed under the agent that started it. Limits keep it in check (`agents-at-once`, `agents-deep`).
- **Coding agents can use insensical.** Ask in your own words, and the agent opens tabs and panes and reads and types into them.
- **`isc upload PANE FILE` gives an agent your files**, and the page's paperclip adds photos and files from a phone.
- **Keep agents out of a pane** from the palette or `isc`.
- **A Home tab on the page** shows every project as a card.

### Improvements

- `isc web` is now `isc hub`, and `isc web token` is now `isc hub device`. Cookies, `isc web login`, `--trust-proxy` and `/enrol` are gone, and the hub's files moved to `~/.local/share/insensical/hub`.
- A computer joined to your hub notifies your phone too.
- `isc hub setup` walks you through reaching this computer from a browser or a phone, and `isc hub tailscale on` does what the Tailscale switch does.
- `isc capture` prints only the end of a pane (`--trim` is gone), and `isc wait` and `isc ask` wait for the right thing.
- `isc run` and `isc split` take `--name`, `--background` and `--wait`, and `isc ls` can filter by program, state, opened and here, with a shorter line for each pane.
- Cursor CLI, Copilot CLI and Hermes report what they're doing, and about six hundred programs have their own icon.
- The window is grey by default, with a new app icon, calmer settings, and menus and fields that look and work alike. Settings has no Changed page.
- The window speaks to screen readers.
- Windows with many agents stay light, and an idle hub and joined machines cost nothing.
- Devices have an icon and a colour.
- `isc tui`'s settings have three pages: Settings, Remote Hosts and Hub.

### Bug fixes

- Removing a device takes hold at once.
- `isc hub status` no longer says now and then that the hub isn't running while it is.
- A paired phone or browser isn't asked to pair again when the hub just can't be reached.
- A pane you open while the page is reconnecting has its keys at once.

## 0.4.0 - 2026-10-13 05:17 +06:00

### New

- **insensical in a browser.** `isc web` serves a page you can open on a phone or at a desk. It shows what needs you, opens panes at your phone's width, and a home-screen copy pairs by itself.
- **Share a project or a terminal with a guest**, on your network or not, from the Share dialog. They see what you shared and nothing else.
- **Other machines in the window.** Reach another machine's daemon through your own `ssh` or its tailnet address, and add a machine, even put insensical on it, from the window.
- **Know what needs you.** Each row says in words what its pane is doing and how long it has needed you. Long shell commands count as activity, and many panes stopping at once make one notification.
- **Notify when nobody is attached.** Set `notify-command` to a program the daemon runs.
- **Open a project from a file.** Put a `.insensical.toml` in a directory and open it in one go.
- **Commands and modes of your own**, with a resize mode, under `[commands]` and in the keys.
- **Select and copy with the keyboard.** `Ctrl+Shift+X` or the leader and `v`.
- **The overview shows every pane's screen**, small and live.

### Improvements

- The sidebar can show only activity, and the count of panes that need you has moved from the bell to the activity button.
- Pictures show in more places and stay, and the terminal engine is a newer Ghostty.
- `isc api` lists what you can ask, `isc clients` and `isc disconnect` manage connections, and `--rights` asks for fewer rights.
- A server with very many panes starts much faster on Linux.
- The settings sheet is a panel of cards with a page for each thing you set.
- `isc ls` rows say what a waiting pane waits for, and a new project can be made in a directory that isn't there yet.
- A new icon, `isc` by itself for arm64 Linux, and an install line that takes a version.
- Your `[keys.direct]` and `[keys.leader]` tables now lie over the defaults. After the leader, `v` selects and `Shift+S` splits right, and the sidebar's field only filters.
- On a Mac, keys are shown in signs alone.

### Bug fixes

- A picture too large for its pane is shown whole.
- Ctrl-C works in a pane whatever started the server, and the daemon no longer dies with the session that started it.
- One mistyped setting no longer undoes the others, and two programs changing the settings file at once no longer lose a change.
- `isc attach` ends when the program in the pane does.
- An agent that stops on its usage limit says "Usage limit reached".
- A pane's number is never given to another pane, even after a crash.
- Tab in a shell no longer hangs when the daemon doesn't answer.

## 0.3.0 - 2026-10-10 23:20 +06:00

### New

- **The whole interface in a terminal.** `isc` with nothing after it runs insensical inside your terminal, over `ssh` too.
- **Install `isc` by itself** with one line on any Linux, for a machine with no window.
- **Pictures in the terminal.** Programs can show pictures by the Kitty graphics protocol.
- **Drag a pane anywhere**, and drag projects in the sidebar to reorder them.
- **An icon for each project**, and icons for your own programs in an `[icons]` table.
- **`Alt+1` to `Alt+9`** go to a project's tabs.

### Improvements

- A path a program printed is underlined only while you hold `Ctrl`, and `Ctrl`+click opens fewer files.
- Two windows on one pane work: it's sized to the window you used last.
- Tab goes into a directory in the file finder.
- `isc capture --vt` prints text, colours and styles only.
- What the server refuses is said, and a window uses less memory for a pane with a long history.
- Wrong settings values are explained in plain words.

### Bug fixes

- A pane no longer goes blank after you make it narrower, and one the window couldn't open says "Not shown yet".
- Search finds a word that the terminal's width broke across two rows.
- Clicking a notification with no window open now shows the pane, and the tray no longer opens a second window.
- A program can no longer fill your clipboard from a window on another workspace, or put a fake link in the note that says where a click leads.
- `Ctrl`+click on a path can no longer start something you didn't mean, and opening the file finder no longer runs a program a repository names.
- The saved layout and the daemon's socket can no longer be read by other users of the machine.
- A client that stopped reading, or a pane sized far beyond any screen, can no longer fill the server's memory or end the daemon.
- `isc integrate` no longer leaves an agent's settings half-written or mishandles paths with spaces.
- `isc wait --timeout inf` no longer crashes.
- A new window no longer opens with everything unfolded in the sidebar.
- Long directories, the palette, the sheet of keys and the settings no longer cut off their last rows in a small window.
- Notices, themes and fonts are listed with readable names in the settings.

## 0.2.0 - 2026-10-06 03:16 +06:00

### New

- **Knowing what needs you.** A waiting pane glows, a password prompt is noticed, and you're told where you are while insensical is in front. A short sound plays for a pane that waits or failed.
- **A tray icon on Linux**, and notifications that carry insensical's icon. On a Mac the menu bar and the Dock say what needs you, and notifications arrive with the window closed.
- **Mute a whole project**, or turn notifications off with `notifications = false`.
- **Put a project to sleep** to give back its memory. A project's heading shows what it costs.
- **A settings sheet**, opened with `Ctrl+,` (`⌘,` on a Mac), and `isc config get`, `set` and `reset`.
- **Ctrl+click opens files in your editor at the line**, and follows links a program marks.
- **A tab shows a deck of its programs**, and programs are shown as tiles.
- **Five new themes** for a dark desktop and a light one, a see-through window with `background-opacity`, and ligatures.
- **`isc wait --output TEXT`** and **`isc api`** for scripts.
- **A Mac build**: an icon, a disk image, Option as Alt with `option-as-alt = true`, and quitting asks first while something runs.

### Improvements

- Far less memory with many panes, and output from a program that floods a pane is more than twice as fast on a Mac.
- `scrollback` sets how much history a pane keeps, and `long-command` says what counts as a long command.
- A better command palette, with headings, icons and keys, and a sheet of keys that says why a command has no key.
- Any font works, since the icons now come with insensical.
- A calmer window, with taller rows and a little motion.
- `Ctrl+Shift+Up` and `Down` scroll from command to command.
- The window opens at the size it last had, and the file finder leaves out what git ignores.
- The settings file is there from the first start, and input methods work if you turn them on.

### Bug fixes

- The overview no longer puts every project on a row of its own.
- The search field no longer lies over the match it found.
- Dragging a pane's border no longer types text such as `28;5R28;10R` at the prompt.
- A path or an address that ended its row is no longer opened on a click by mistake.
- A project's name in the sidebar is no longer cut to a letter or two.

## 0.1.0 - 2026-10-04 04:35 +06:00

### New

- **Programs that stay.** They outlive the window, come back after a restart of the machine, and survive an update.
- **Projects in a sidebar**, as a tree of tabs and panes, with splits, floating panes, a dock for minimized panes and an overview of every tab.
- **A command palette**, a file finder, and search in a pane's text.
- **Themes and keys your way**, each command on a chord of its own or after a leader key as in tmux.
- **A state on every pane**: working, waiting for you, done or failed, with a count of panes that need you and a key to go to the most urgent.
- **Hooks for Claude Code, Codex, Gemini CLI, opencode and pi**, and desktop notifications when a pane waits, finishes or fails.
- **The `isc` command line** to drive everything the window does.
- **Installing** on Arch Linux (`insensical-bin` in the AUR), Debian 12 and later and Ubuntu 24.04 and later (the `.deb`), other Linux on x86-64 (the tarball), and macOS 13 and later on Apple silicon (the disk image, or Homebrew).
