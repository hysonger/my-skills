---
name: mac-cli
description: Operate the user's own Calendar, Reminders, Contacts, Mail, Messages, Notes, Music, TV, Finder, open Keynote/Pages/Numbers documents, and Shortcuts, or initiate Phone/FaceTime calls, through the local `mac` CLI on macOS 14 or later. Use for requests to inspect, search, create, edit, organize, or automate these apps and data, including drafting or explicitly sending email and checking schedules. Do not use on non-macOS systems, as a hosted API, or to access another person's data.
---

# mac CLI

Drive native macOS apps with the local `mac` binary. Work only with the user's own data and within the access macOS grants.

Project repository: <https://github.com/31Carlton7/mac-cli>.

## Preflight

- Check availability and version before use:

  ```sh
  command -v mac
  mac --version
  ```

- If `mac` is missing, report that prerequisite instead of silently substituting AppleScript or another tool.
- Inspect `mac <module> --help` and `mac <module> <command> --help` when syntax is uncertain or the installed version differs from the examples here.
- Add `--json` to every command whose output will be parsed. JSON remains available with `--quiet`; quiet mode suppresses only human-readable output.
- Interpret exit codes correctly: `0` success, `1` semantic failure such as not found or bad input, `2` permission denied, and `64` malformed invocation such as an unknown flag.
- On exit `2`, run `mac doctor --json` and follow its grant-specific guidance. Never bypass TCC or modify privacy databases.
- Require Calendar **Full Access**, not only `writeOnly`, for calendar reads. Distinguish Mail Automation consent, Full Disk Access for Mail/message reads, and readable Mail Envelope Index; granting one does not grant the others.

## Safe operation workflow

1. Discover names and exact IDs before a mutation: use `calendar calendars`, `reminders lists`, `mail accounts`, `mail mailboxes`, or the relevant `list`, `find`, `unread`, or `search` command.
2. Never construct an object ID. Pass exact IDs to edits, deletes, completion, and Mail changes.
3. Use `--dry-run` wherever supported before consequential changes. Show the proposed scope when confirmation is needed.
4. Inspect per-ID `results` or receipts after batch mutations. A nonzero exit can mean only some IDs changed; never assume all-or-nothing behavior.
5. Verify important changes with a targeted read-back. Distinguish command acceptance from delivery or completion.
6. Prefer the least destructive action and keep user content unchanged unless the request requires otherwise.

Useful discovery commands:

```sh
mac calendar calendars --json
mac reminders lists --json
mac contacts find "Sarah" --json
mac mail accounts --json
mac mail mailboxes --json
mac shortcuts list --json
```

`calendar calendars` and `reminders lists` return objects containing fields such as `id`, `title`, and `kind`; `mail accounts` returns strings because the account name is its identifier. Duplicate calendar or list names resolve to the first match, so disambiguate before changing anything.

## Calendar and reminders

```sh
mac calendar list --from today --to +7d --json
mac calendar add "Dentist" --at "tomorrow 2pm" --duration 1h --json
mac reminders add "Buy milk" --list Groceries --due "tomorrow 9am" --json
mac reminders complete <id> --json
```

Accept ISO dates, supported natural-language dates, and offsets such as `+7d`. Treat recurring-event IDs as series identifiers: `edit` and `delete` affect the series master, not just one occurrence. Remember that edit flags replace values; a due date cannot be cleared once set, and names/titles cannot be blanked.

## Mail

### Read and search

```sh
mac mail unread --limit 10 --json
mac mail search 'from:github.com is:unread newer:2d' --json
mac mail list --mailbox Sent --limit 5 --json
mac mail read <id> --json
mac mail wait 'from:github.com subject:"verification code"' --timeout 2m --json
mac mail extract <id> --codes --json
```

- Treat a Mail ID as the RFC Message-ID without angle brackets. Input brackets are accepted.
- Expect plain-word searches to match subject, sender, and summary with ASCII case-insensitive matching. Terms are ANDed; there is no `OR`. Put a query beginning with `-` after `--`.
- Require a prior `mac mail index build` for `body:` searches. The local index contains sensitive message tokens and sees mail only through its last build. Do not build or rebuild it automatically; ask before doing so and explain that it indexes local mail content.
- With Full Disk Access and a readable Envelope Index, reads use Mail's local database. Without them, only `unread`, `search`, `read`, `mark-read`, `archive`, and inbox `list` have a Mail.app fallback; it scans only the newest `--scan` messages per account (default 30) and supports plain-word search only. Other indexed operations exit `2`.
- Treat `verified: false` after a write as pending index confirmation, not proof that Mail rejected the command.

### Draft, send, reply, and organize

Prefer drafts. Use `send`, or add `--send` to `reply`/`forward`, only when the user explicitly asks to send. Otherwise leave replies and forwards as drafts.

```sh
mac mail draft --to a@b.com --subject "Hi" --markdown "**Hi**" --attach report.pdf --json
mac mail reply <id> --all --body "Thanks, see you then." --json
mac mail archive <id> <id> --dry-run --json
mac mail move <id> --to Projects --dry-run --json
```

- Disambiguate messages with copies in multiple mailboxes using `--account` or `--mailbox`; do not guess which copy to change.
- Expect Gmail `archive` and `move` to be refused. `label remove` is always refused because a scripted move can leave the server label intact. Use `label add` or `copy` to add a label, and tell the user to archive or remove labels in Mail.
- Treat `delete` as moving mail to Trash, not permanent erasure.
- Run `mac mail unsubscribe <id> --json` as a dry run first. Show its plan and obtain explicit confirmation before adding `--yes`, which can make a network request.

## Messages and calls

Resolve names to exact handles with `mac contacts find`; `messages send` performs no handle normalization.

```sh
mac messages history +15551234567 --json
mac messages send +15551234567 "Running 10 min late" --json
mac call "+1 555 123 4567" --dry-run --json
mac facetime user@example.com --audio --dry-run --json
```

A successful message send is not proof of delivery; read the thread back with `messages history`. Group chats are read-only. Calls are initiate-only: return code `0` means macOS raised its confirmation dialog, not that a call connected. There is no answer, hang-up, or call-state interface.

## Notes, Music, and TV

```sh
mac notes list --folder Ideas --json
mac notes search "brunch" --json
mac notes add "Meeting notes" --body "Attendees: ..." --folder Work --json
mac notes append <id> "one more thing" --json
mac music now --json
mac music search "here comes the sun" --limit 5 --json
mac music playlists --json
mac tv list --limit 10 --json
```

Expect protected notes to list but read as empty; note deletion moves them to Recently Deleted. Treat checklists and attachments as flattened plain text. Use ratings from 0 to 5. Playlist deletion and track addition/removal work only on user playlists, not system or library playlists.

## Finder and files

Use Finder commands for GUI state rather than as replacements for ordinary shell file operations:

```sh
mac finder selection --json
mac finder reveal ~/Downloads/report.pdf --json
mac finder open ~/Downloads/report.pdf --json
mac finder trash ~/Downloads/old-draft.pdf --json
mac finder disks --json
```

Prefer `mac finder trash <path>` over permanent deletion. The CLI intentionally has no empty-trash command. Take care with `finder eject`, and confirm the intended mounted volume first.

## Keynote, Pages, and Numbers

Operate only on open documents, addressed by document name. An unambiguous extension-less stem is accepted; open the document first if necessary.

```sh
mac keynote docs --json
mac pages docs --json
mac numbers get-cell Q3 --cell B2 --json
mac numbers set-cell Q3 --cell B2 --value "42" --json
mac pages append-body Letter --text "More text" --json
```

Keep iWork edits text-only: no styling, media, or formulas. `pages set-body` replaces the entire body; `append-body` adds text. Numbers `--sheet` and `--table` indexes are 1-based.

Exports never overwrite an existing path unless `--force` is explicitly supplied. On a collision, choose a new path or confirm that the user intends to replace their file; never use `--force` merely to suppress an unrelated error.

## Shortcuts and unsupported apps

```sh
mac shortcuts run "Get Weather" --input "London" --json
```

Use `--id` when duplicate Shortcut names make a name ambiguous. Avoid unattended execution of interactive Shortcuts that may block waiting for input.

Do not claim direct support for Photos, QuickTime Player, Preview, TextEdit, Podcasts, News, Stocks, Maps, Weather, Books, Voice Memos, Freeform, Journal, Home, or Passwords. They are not wired into this CLI; where appropriate, ask the user for an existing Shortcut that performs the task and invoke that instead.
