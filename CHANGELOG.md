# Changelog

All notable changes are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/).

## [0.4.3] - 2026-12-17

Security updates of the development tooling. The extension's code is unchanged: neither package is part of the bundle.
The webview is now built with `vite` 8.3.7.

### Security

- `vite` 8.3.7 (#15), the bundler of the webview:
  [GHSA-p4f5-76q4-ffq7](https://github.com/advisories/GHSA-p4f5-76q4-ffq7) (critical), code execution through a Vite
  dev server that is reachable over the network. Kiro Studio only runs `vite build` and starts no dev server.
- `semver` 7.8.6 and 6.3.2 (#15), used by the build and test tooling:
  [GHSA-rfgr-cjwv-66j6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6) (moderate), a ReDoS when parsing ranges.

## [0.4.2] - 2026-12-10

Security updates. `dompurify` is part of the webview bundle, so this release changes the shipped extension; `minimatch`
is development tooling only.

### Security

- `dompurify` 3.5.1 (#13), pulled in by `mermaid` for the diagrams in the chat:
  [GHSA-hrxw-jjj6-2g2j](https://github.com/advisories/GHSA-hrxw-jjj6-2g2j) (high) and
  [GHSA-qm7q-q8h9-jg8q](https://github.com/advisories/GHSA-qm7q-q8h9-jg8q) (moderate), both in the `SAFE_FOR_TEMPLATES`
  option. Kiro Studio does not set that option and runs mermaid with `securityLevel: 'strict'`.
- `minimatch` 11.0.10 (#13), used by the build and test tooling, pinned with `overrides` (now `^11.0.8`):
  [GHSA-cf2h-pxjq-68xw](https://github.com/advisories/GHSA-cf2h-pxjq-68xw) (high),
  [GHSA-hqmv-qgp3-jx75](https://github.com/advisories/GHSA-hqmv-qgp3-jx75) and
  [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4) (moderate).

## [0.4.1] - 2026-12-02

Security updates of the development tooling. The extension itself is unchanged: neither package is part of the bundle
or the `.vsix`.

### Security

- `cross-spawn` 7.1.2 (#11), used by ESLint and by the test coverage tooling:
  [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) (critical), command injection on Windows when
  a batch file is started.
- `glob` 14.0.7 (#11), used by `@vscode/test-cli` and the test coverage tooling, pinned with `overrides` (now `^14.0.6`):
  [GHSA-qxr8-q827-836c](https://github.com/advisories/GHSA-qxr8-q827-836c) (moderate), `ignore` patterns had no limit on
  brace expansion (denial of service).

## [0.4.0] - 2026-11-19

For Kiro CLI 3. Since 3.0 (2026-11-03) the V3 engine is Kiro's default; Kiro Studio has always started it explicitly, so
the connection works as before. What changed in hooks, agents and the protocol is taken from Kiro's documentation
(_Migrate an ACP client to CLI V3_, the hook and agent references, the changelog up to 3.5.0), not from a run against a
CLI 3.x. Note that from Kiro CLI 3.5 on, empty `kiroStudio.defaultMode` and `kiroStudio.defaultModel` mean your
`chat.defaultAgent` and `chat.defaultModel`, which Kiro now applies to sessions that ACP clients start.

### Added

- Hooks in the format of Kiro CLI 3 and Kiro IDE 1.0: `.kiro/hooks/*.json` files (`"version": "v1"`), in the workspace
  and in `~/.kiro/hooks`. Every hook of a file is listed and switched on or off on its own. The view names the triggers of
  Kiro CLI 3, also `SessionEnd`, `PreCompact` and `PostCompact` (3.1) and `PermissionRequest` (3.4).
- _Convert Hook to the Current Format_ on a `.kiro.hook` file (the format of Kiro IDE 0.x, and what Kiro Studio created
  up to 0.3.1) writes a `.json` file next to it with Kiro's trigger names, turns its glob patterns into the regular
  expression the current format matches against the path, and offers to move the old file to the trash. A hook you start
  yourself has no equivalent there and is not converted.
- Custom agents written in Markdown (`.kiro/agents/*.md`, front matter and prompt) are listed with their name,
  description, model and MCP servers.
- In a workspace with several folders, a new or loaded session gets the other folders as `additionalDirectories` when
  the CLI offers it (`sessionCapabilities.additionalDirectories`), so Kiro can work in all of them.
- A tool call that was refused or cancelled says so on its card, when Kiro gives the reason (`_meta.kiro.failureReason`).
- Kiro's notices of a rate limit and of a custom agent that is missing or has an error in its configuration
  (`_kiro/error/rate_limit`, `_kiro/customAgent/not_found`, `_kiro/customAgent/config_error`) appear in the chat of the
  session, also when they arrive before the session has started.

### Changed

- _New Hook…_ writes `.kiro/hooks/<name>.json` in the current format (switched off, as before). Up to 0.3.1 it wrote a
  `.kiro.hook` file, which Kiro CLI 3 does not load: its documentation names only `*.json` files. Such files are still
  listed, marked _old format_.
- _New Agent…_ writes the format of Kiro CLI 3 (`tools` as tags and a `permissions` block that lets the agent read the
  workspace). Kiro CLI 3 rewrites an agent without `permissions` when a session starts and leaves a `.json.bak`; the view
  now marks such agents (_format of Kiro CLI 2_) and says so.
- A Kiro CLI 3.x counts as having the V3 engine even if its `acp --help` no longer lists the engines.

### Fixed

- Signed out (or with a sign-in that ran out), Kiro CLI 2.37 and later refuse every request with "Authentication
  required". The chat now says to sign in, and Kiro Studio checks the sign-in again, so that the status bar and the views
  offer it.

## [0.3.1] - 2026-10-31

The first published version with these changes. A tag `v0.3.0` exists, but it names a commit before the release, so
its release was never published.

### Added

- The editor in the chat: _Kiro Studio_ in the editor's context menu adds the selected lines or the file to the chat, or
  asks Kiro to explain or fix the selection (with the problems VS Code knows of in it); the explorer and the editor tab
  add files and folders; `#selection` attaches the selected lines from the input. Errors and warnings offer _Fix with
  Kiro_ among their quick fixes (setting `kiroStudio.quickFix`).
- Keys: <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>K</kbd> (<kbd>Cmd</kbd>+<kbd>Alt</kbd>+<kbd>K</kbd> on macOS) adds the
  selection to the chat, or opens the chat when nothing is selected; <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd> starts
  a session while the chat has the focus. _Stop the Running Turn_ is a command.
- ↑ and ↓ in the empty input bring back the earlier messages of the session.
- `#terminal` attaches a recent command of the active terminal and what it printed (the end of it, without colour codes),
  recorded through VS Code's shell integration.
- _Delete Session…_ in the Sessions view, when the CLI offers `session/delete` (2.33.1 does), after a confirmation. An open
  session is closed first.
- Checkpoints record every folder of a multi-root workspace, not only the first; with several folders a file is shown
  after its folder's name.
- `kiroStudio.checkpoints.exclude` leaves more files out of checkpoints (`.gitignore` syntax), and
  `kiroStudio.checkpoints.maxFileSizeMB` (default 10) leaves out new files that are larger. A turn that creates such a
  file gets a notice in the chat, because Revert cannot put it back.
- On Windows a `kiro-cli.cmd` (an npm or Scoop shim) is found on the `PATH` and can be chosen as the CLI; it is started
  through `cmd.exe`.

### Changed

- A long session opens with its last 200 items; earlier ones come when you scroll to the top (or with _Show earlier
  messages_), so the first view of a session of a thousand turns no longer waits for all of it.
- The debug commands of the first phase (_Debug: New Session_, _Send Prompt_, _Cancel Turn_) are no longer in the command
  palette; they are only there while the extension is being developed.

### Fixed

- _Revert_ of a turn also put back what a second session changed in the same folder while the turn ran, without a word,
  because a checkpoint compares the whole folder. A file that only the other session's tool calls named is now left to
  that session's checkpoint, and both cards say that another session worked at the same time. Files that no tool call of
  the turn named (a command Kiro ran, or your own edits during the turn) are marked on the card, and _Revert_ lists them
  and offers to put back only the files from tool calls.
- Two windows on the same folder shared the index and the chain of snapshots of the checkpoint repository: their snapshots
  could fail on the index lock and switch checkpoints off, and each new window cut off the other's chain. Every window now
  has an index, an exclude list and a chain of its own; the objects are still shared.
- A file or folder whose name starts with two dots (`..cache`) was taken for a way out of the workspace, and Kiro could not
  read or write it. It is allowed now.

### Security

- Kiro could read and write files outside the workspace through a symbolic link inside it (`link -> ~/.ssh`, say): the
  check compared paths only as they were written. It now compares where the file really is, and so does the refusal to
  write `.kiro/settings/mcp.json`, which a link to `.kiro/settings` got around.

## [0.2.0] - 2026-10-28

### Added

- Under every answer: the credits it cost and how long it took, also in a conversation that was opened again. Kiro
  reports credits per answer, not tokens.
- The line under the input box shows the credits of the whole session instead of the last answer, and the context fill
  names the tokens in the context when Kiro reports them.
- An overview of your Kiro plan at the bottom right, in the chat and in the status bar: the share of the monthly credits
  used, the reset day and the bonus credits. It is read from `kiro-cli chat --no-interactive /usage` when the connection
  is first ready, after answers at most every 15 minutes and on a click; in between, the credits of your answers are
  added. Turn it off with `kiroStudio.planUsage.enabled`.
- Add MCP servers from the chat: ask Kiro in your own words ("add the Linear MCP server"), and its answer shows a card.
  _Add…_ opens a VS Code dialog that shows exactly what is written where: the address or the full command, and the file
  (`~/.kiro/settings/mcp.json`, or this workspace only). Servers from Kiro Studio's list of 22 known ones are written as
  listed; others are marked as not in the list, and an address that differs from the known one needs your choice.
- Sign in from the card: the browser opens right after adding (or on _Sign in in browser_), with _Open sign-in page
  again_ and _Copy link_ while Kiro waits. _Continue_ asks Kiro to carry on once the server is connected.
- API keys a server needs are asked for in a password field and kept in VS Code's secret storage, never in a file or the
  chat. Kiro gets them as environment variables when it starts, so it restarts once to use a new key; your chats stay
  open.
- Sign-ins to MCP servers survive restarts: Kiro Studio offers Kiro its secret storage.
- The setting `kiroStudio.mcp.addFromChat` (on by default, user settings only) turns the cards and Kiro's instructions
  for them (about 900 tokens per answer) off.

### Changed

- Pages Kiro asks to open no longer open without asking. The sign-in page opens by itself only within 90 seconds of
  adding a server from the chat or clicking _Sign in in browser_; any other page shows a notification with _Open_ and
  _Copy link_.
- The state of MCP servers is tracked per session, as Kiro reports it, instead of one list for the window.

### Fixed

- Choosing an entry of the `/` or `#` list (a command, or a file from the picker, also after cancelling it) left the chat
  empty. Newer Chromium, as in current VS Code, returns a promise from `scrollIntoView`, which the list handed to React as
  its clean-up; React threw when the list closed and removed the whole page.
- An error while the chat is drawn no longer leaves it empty: the chat says what happened, writes the error to the
  protocol log and offers to show the chat again.
- Adding a server in the MCP panel with a name the file already has is refused instead of overwriting that server, and a
  `mcp.json` that is not valid JSON is no longer edited blindly.

### Security

- Autopilot leaves changes to MCP servers to you: a request that touches `.kiro/settings` or runs `kiro-cli mcp add` (or
  `import`, `remove`, `powers install` and the like) asks, with a note why.
- Kiro cannot write `.kiro/settings/mcp.json` through Kiro Studio; it is told to propose servers as a card instead.
- The protocol log hides the secrets Kiro stores and the API keys you entered.
- The MCP panel no longer adds, switches or removes servers in an untrusted window.

## [0.1.0] - 2026-10-25

First preview. Built in five phases (see [docs/PLAN.md](docs/PLAN.md)).

### Added

- **Setup and connection:** finds the Kiro CLI, checks the version, the V3 engine and the sign-in; status bar item with
  a menu; getting-started walkthrough (English and German); one `kiro-cli acp` process per window with restart and resume;
  the whole process tree is ended on exit; off in untrusted workspaces.
- **Chat:** sessions as tabs, streaming Markdown, highlighted code, Mermaid diagrams, tool cards with diffs, the plan,
  `/` commands, `#` context, images, answers to Kiro's questions in the chat, a protocol log with redaction. "Kiro is
  thinking…" while a turn shows nothing yet; reasoning is open while it streams and closes when Kiro moves on. The input is
  a rounded box with agent, model and effort pickers and a purple send button; below it Supervised/Autopilot,
  the context fill and the credits of the last turn; above it a chip with Kiro's latest changes.
- **Checkpoints** in a separate Git repository with _View changes_ and _Revert_ (a changed file is only reverted after
  a second confirmation); session export to Markdown.
- **Kiro panel:** sessions, specs, steering, hooks, MCP servers and agents, read from `.kiro` and `~/.kiro`, with actions;
  edits keep comments and formatting; hooks only after an opt-in.
- **Specs:** an assistant for new specs, task execution from `tasks.md` (CodeLens, view, buttons), a spec view with tabs,
  diagrams, progress and review.
- **Themes and accessibility:** light, dark and high-contrast themes; axe-checked roles and names; screen-reader
  announcements for questions and finished turns; keyboard paths; reduced motion.
- **Performance:** a streaming answer re-renders only the block that grows; highlighted code and diagrams are cached;
  a benchmark keeps the host side within budgets.
- **Tooling:** unit, webview and integration tests, CI on Windows, macOS and Linux with VS Code 1.93 and stable, a
  `.vsix` with the licences of all bundled packages and a check of its contents.

### Fixed

- Switching between sessions left the chat empty or very late: the host sent the new session but not which tab is
  active, so the page kept looking for the old one. The tab list now includes the active session, and the page follows the
  session it is sent.
- A line diff of two large, very different files (a rewritten file of 100 KB takes seconds) froze the extension host
  whenever such a session was shown, and froze the page when its diff was opened. Diffs now give up after a few
  milliseconds and fall back to an estimate (host) or to showing the new text (page); counts are remembered.
- A failure while building one session no longer leaves the page without it: nothing is marked as sent, the error goes
  to the protocol log, and the next change tries again.
- A session that could not be loaded (opening it from the list, or resuming it after a restart) stayed behind as a tab
  that was "starting" for ever. It is removed, or marked lost again if it was open before.
- A new session became the active one only after the CLI had advertised the model and effort (up to 5 s), with no sign of
  life. It is shown at once, a banner says that it is starting, and the defaults are written in the background; a
  prompt sent meanwhile waits for them.
- The Sessions and Agents views were rebuilt about 25 times a second while an answer streamed, and the spec view parsed
  its tasks each time. They are rebuilt only when what they show has changed.
- A question from a session that the chat is not showing got no picker while the chat was open, and was only visible as a
  dot on its tab. The chat now asks the questions of the session it shows; any other session's question opens the
  picker, also when the user switches away from the session that asked.
- A failure to fetch the list of sessions popped an error on every reconnect; now only when the user refreshes it. A
  prompt to write steering files while Kiro was busy ended in an unhandled error; it now says so.
- A session without an open folder starts in the home folder; the chat now says so.
- Whether the reader had scrolled up in one session no longer decides whether the next one follows new text.
- After a lost connection Kiro replays the conversation but not our checkpoint cards, so _View changes_ and _Revert_ of
  earlier turns disappeared. They are kept and put back after the replay (at its end: their place is not known).
- "Reverted one file" instead of "Reverted 1 files".
- A session opened from the Sessions view, resumed after a lost connection or forked kept the autonomy Kiro had stored
  for it, and Kiro starts sessions in Autopilot: with automatic approval on, every tool request was allowed although the
  setting said Supervised. Such a session now gets the autonomy it had in this window, else the one of the setting, and
  a prompt waits until it is written.
- A repository could switch on Autopilot, and with it automatic approval (on by default), through `kiroStudio.autonomy`
  in its `.vscode/settings.json`, and choose one of its own agents through `kiroStudio.defaultMode`. Both are now read
  from the user settings only.
- The checkpoints of a resumed session were lost for good when the reload failed, could not be reverted while the
  replay ran, and came back with the time of the reload. The session now keeps them throughout; their cards come back
  after the replay (also after a failed one), and one that a turn records during the replay no longer lands in its
  middle.
- A double click on a session in the Sessions view, or a restart while sessions were being resumed, loaded the same
  session twice at once: the second load reset the transcript in the middle of the first replay and the conversation
  showed up twice. A load that is running is now shared.
- A prompt to a session that had lost its connection (from _Start task_, the spec view or _Generate steering_) showed
  the question and then nothing, not even an error. Such a prompt is refused with a message, and the spec and steering
  actions use a new session instead.
- Starting a session while a reconnect was still waiting (the chat's **+**, say) dropped the reconnect, and the sessions
  lost with the old process stayed lost. Every start of the connection now resumes them.
- _Revert_ took every file with CRLF line endings in a repository with `* text=auto` (usual on Windows) for one the user
  had changed since the turn, and asked again. The file is now compared with the same line-ending rules the snapshot used.
- The Supervised/Autopilot button showed the session but switched from the setting, so with the setting on Supervised
  and a session in Autopilot, "switch to Supervised" put the setting on Autopilot and left the session as it was. The
  button, the command and the menu now start from the session on show.
- With the chat hidden, only the first of several questions from Kiro opened a picker; after the answer Kiro waited for
  the next one, which only the status bar showed. The next question now opens as soon as one is answered.
- Closing the window waited up to 30 s per session for `session/close` before it ended the CLI, longer than VS Code waits
  for an extension, so a CLI that did not answer could be left running. It now waits at most a second, and only for the
  sessions that are open on the connection.
- A message that the host did not send (a turn had just started, the connection was lost, an attachment could not be
  read) was gone: the input had already been emptied. It now comes back into the input.
- A `#git diff` longer than 300 KB was cut off in the middle of a line without a word, so Kiro took the end of the text
  for the end of the diff. It now ends at a whole line and says that it was cut off.
- The checkpoint repository read the user's global Git configuration, so a global `core.excludesFile` left files out of
  the checkpoints, and filters or a file system monitor configured there ran for it. It now runs without it.
- The checkpoint repository only grew: every snapshot of every window stayed reachable through the chain of commits and
  a reflog. A window now starts a chain of its own, writes no reflog and prunes what earlier windows left that is older
  than two days. Git is looked for once, not before every turn.
- Setting the CLI path while the first check still ran (it can take half a minute) showed the result for the old path.
  A check that is asked for while one runs now runs once more after it.
- A replay that rebuilt a session's transcript to at least its old length between two updates of the chat left the page
  with the old items. The chat now notices from the last item it was sent that the transcript is a new one.
- A link in an answer that could not be decoded (`%C3` alone, say) threw in the click handler, and a line number that
  was not a whole number reached the editor as an invalid range. Both are ignored now.
- _Add MCP server_ split the command at every space, so a program or an argument with spaces in its path was broken
  apart. Quotes now keep such a part together.
- The package left out this changelog, so the Marketplace would have shown no Changelog tab. It is in the package now,
  and the package check insists on it.
- `#git diff` sent only what was not staged, so after `git add` it said there was nothing. It now sends everything not
  committed (`git diff HEAD`; in a repository without a commit the staged and the unstaged changes) and names the new
  files git does not track yet.
- After switching the agent in the chat or in the Agents view, that view went on marking the old agent as in use: it
  read a value Kiro does not necessarily update. It now follows the agent option, like the chat and the status bar.
- `#current` in a chat opened as an editor tab always said there was no open file, because VS Code has no active text
  editor while that tab has the focus. It now takes the file editor used last, as long as it is still open.
- With twelve attachments, `#problems` or `#git diff` added a thirteenth; the host refused the message without a word and
  the text was gone from the input. A draft never holds more than twelve now.
- A `/` command was inserted in lower case (`/api-guidelines` for a steering file `API-Guidelines`), which Kiro may not
  know. It is inserted as Kiro names it; matching still ignores case.
- A CLI that was slow to answer the first check (a cold start can take many seconds) was reported as too old, or as
  signed out. A check that runs out of time now says so, with _Check again_.
- Credits were written with a decimal point in every language ("0.42 Credits" in German). They follow the language of
  the window now.
- What the connection layer tells the user was English in every language: "Automatically allowed once (Autopilot)", a
  default that could not be applied, a lost or restarted connection, a session that could not be loaded or is not ready.
  It is translated now.

### Known limits

- Not yet tried against a real Kiro CLI beyond probe runs; see the assumptions in [docs/PLAN.md](docs/PLAN.md).
