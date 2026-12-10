# LocalMind

**Persistent memory for Claude Code, built from plain Markdown files you own.**

A boilerplate pattern for using a plain-Markdown note vault as [Claude Code](https://claude.com/claude-code)'s
persistent memory, independent of any specific note app. It works whether the vault is
opened in Obsidian, a plain text editor, or nothing at all. No Dataview, no plugin config,
no app-specific syntax required.

By default, an AI coding or agent tool has no memory of your project, priorities, or past
decisions once a session ends. This pattern gives it one: a small set of Markdown files
and a few rules that let Claude Code orient itself at the start of every session, covering
what's current and where to look next.

## Why this exists

Most AI coding and agent tools store memory inside their own cloud service. This pattern
takes a different starting point:

- **Your data stays yours.** Memory lives in plain-text files on your own machine, in your
  own git repo, not on a vendor's server. It survives closing an account, switching tools,
  or a vendor changing its memory feature entirely.
- **No lock-in.** Plain Markdown works with any AI tool that can read a file, not only
  Claude Code. A short `AGENTS.md` points tools that look for one (Codex and Cursor, for
  example) at the same three files, so the vault you build today keeps working if you
  move to a different assistant next year.
- **Every fact is auditable.** The assistant's memory is a set of files you can open, diff,
  and check into git history, not an opaque blob you have to take on faith. If it acted on
  something wrong, you can see exactly what it read and when that file last changed.
- **It grows with you.** A single person starts with a handful of daily notes and one
  project folder. A team adds more folders and more contributors without changing the
  underlying pattern, because the three files describe structure and priorities, not a
  fixed list of content. The same `CLAUDE.md`, `INDEX.md`, and `NOW.md` pattern that works
  for one person's notes on day one still works once there are years of them.
- **It doesn't stop at work.** Nothing about the pattern is job-specific. The same vault
  that tracks a project's decisions can hold your own notes alongside it: health, finances,
  personal projects, a reading list, whatever you'd otherwise scatter across other apps,
  under the same rules and the same off-limits protections as everything else in the vault.

## Why three files, not one

- **[CLAUDE.md](template/CLAUDE.md)** holds *rules*: what's off-limits, how to file new
  notes, editing conventions, a memory policy. It changes rarely, so it stays small enough
  to read in full every session.
- **[INDEX.md](template/INDEX.md)** holds *where things live*: a map of folders by purpose
  and naming pattern, not an exhaustive file listing. It changes occasionally, when the
  shape of the vault changes, not when its contents do.
- **[NOW.md](template/NOW.md)** holds *what matters right now*: current priorities and
  situation, dated, short, and rewritten whenever priorities change.

These three age at different rates and get read for different reasons. Merge them into
one file and either the rules get buried under a wall of changing status updates, or the
status updates get stale because you don't want to touch the file that also holds the
rules. Keeping them separate means each file stays exactly as long as it needs to be, and
you can trust each one for its own job.

[`AGENTS.md`](template/AGENTS.md) isn't a fourth source of truth. It's a pointer for
tools other than Claude Code, telling them to read the same three files in the same
order, so there's still only one place to edit each rule.

## Quickstart

![Cloning LocalMind, building a vault from the template, and running /onboard in Claude Code](assets/demo.gif)

1. Copy the contents of [`template/`](template/) into a new or existing vault, including
   the hidden files: the `.claude/` folder (deny rules and the onboarding skill) and a
   starter `.gitignore`. `cp template/*` and most file managers skip hidden files, so
   copy it like this instead (or clone this whole repo and start from there):

   ```bash
   cp -r template/. /path/to/your/vault/
   ```

   In an existing vault, this overwrites any file with the same name, such as an existing
   `.gitignore`. Back those up first and merge them by hand.
2. Fill in the `[PLACEHOLDER]` text in `CLAUDE.md`, `INDEX.md`, and `NOW.md` with your own
   context, either by hand or by running `/onboard` in a Claude Code session (see
   [Onboarding skill](#onboarding-skill) below).
3. Adjust `.claude/settings.json` if you have specific files that should be off-limits to
   Claude Code (see [Privacy and secrets](#privacy-and-secrets) below).
4. Start a Claude Code session in the vault. Claude Code loads `CLAUDE.md` automatically,
   and its `@INDEX.md` and `@NOW.md` imports pull in the other two files, so every session
   starts oriented without being told where to look.

Folder and file names in `template/` are suggestions. Rename `daily-notes/`, `projects/`,
or anything else to fit how you work. The three files and the separation between them are
what make the pattern work; folder names are yours to choose.

## Onboarding skill

`template/` ships with a Claude Code skill at
[`.claude/skills/onboard/SKILL.md`](template/.claude/skills/onboard/SKILL.md). Run
`/onboard` in a Claude Code session inside your vault, and it interviews you (vault
purpose, off-limits files, naming conventions, folder structure, current priorities),
writes the answers straight into `CLAUDE.md`, `INDEX.md`, and `NOW.md` in place of the
placeholders, and creates the folders you list once you confirm them. If you stop
partway, running it again picks up from the sections that still have placeholders.
Once setup is done, run it again to refresh `NOW.md`, or to walk through adding a new
folder to `INDEX.md`.

It's a shortcut, not a requirement. Every file it touches is still plain Markdown, so
hand-editing works exactly as well before, during, or after using it.

## Philosophy

- **Memory lives in one place.** Split durable facts between the vault and the tool's own
  separate memory feature, and neither one is trustworthy: you end up checking both, or
  trusting neither. The vault stays the single source of truth because it's plain text,
  versioned, and portable across tools. The template's `.claude/settings.json` backs this
  up with `"autoMemoryEnabled": false`, which stops Claude Code reading or writing its own
  auto-memory folder for the vault. Set it to `true` if you want auto memory for
  something narrow.
- **The index describes patterns, not files.** List every file and the index goes stale
  the moment you add one that isn't on it. Describe a folder as "daily notes live here,
  named like this, containing that," and the index stays accurate as the vault grows:
  new files that follow the pattern don't need an entry.
- **NOW.md keeps context current.** Without it, Claude Code infers what's current from
  file timestamps and guesswork, or works from whatever it read last, which might be
  weeks old. Rewriting it whenever priorities change, with the date on it, makes stale
  context visible: an old `updated:` date is a warning in itself. The opt-in
  [NOW.md staleness hook](extras/hooks/now-staleness/) turns that into an automatic
  warning at the start of each session.

## Worked example

[`example/`](example/) is a small, fully filled-in vault for a fictional team (no
placeholders) that shows the pattern at work: two [daily notes](example/daily-notes/), a
[project](example/projects/onboarding-redesign/) using the numbered-file convention
(`00-overview.md`, `01-decisions.md`), a [meeting note](example/meetings/), a
[reference runbook](example/reference/), and a [personal note](example/personal/)
sitting right alongside the work notes, in the same vault, under the same rules. Its own
`CLAUDE.md`, `INDEX.md`, and `NOW.md` are filled in end to end. Start there if you want to
see the pattern in practice before adapting `template/` to your own vault.

Here's that same vault in an ongoing Claude Code session: recalling a project decision,
updating `NOW.md` as priorities change, then doing the same for a personal note, all
without leaving the conversation.

![Claude Code recalling and updating project decisions in NOW.md, then doing the same for a personal note](assets/demo-memory.gif)

## Privacy and secrets

This pattern means an AI agent reads your notes. If the vault holds anything that
shouldn't be exposed that way (credentials, private drafts, anything sensitive),
[`.claude/settings.json`](.claude/settings.json) shows how to deny read and edit access
to specific files or folders:

```json
{
  "permissions": {
    "deny": [
      "Read(./SECRETS.md)",
      "Edit(./SECRETS.md)",
      "Read(./private/**)",
      "Edit(./private/**)"
    ]
  }
}
```

A rule in `CLAUDE.md` ("never read this file") is a convention, and a model can be talked
past a convention. A `settings.json` deny rule is enforced by Claude Code whatever the
prompt says, but only where Claude Code can see the file being read: its own file tools,
and shell commands that name the file, such as `cat SECRETS.md`. A command that reads
files without naming them, like `grep -r password .`, gets past the deny rule alone.

To close that gap, turn on Claude Code's sandbox (run `/sandbox` in a session). The
sandbox applies your Read deny paths at the OS level to every shell command, so the two
layers together cover both routes.

Even then, this is a backstop. Use the `CLAUDE.md` rule and the deny rule together, and
keep live credentials out of the vault when you can.

Both of those enforcement layers belong to Claude Code. Other tools don't read
`.claude/settings.json`, so with them the off-limits list is only a convention:
`AGENTS.md` asks them to honour it, but nothing makes them. If you point another tool at
the vault, assume it can read anything in it.

## What this isn't

- Not an Obsidian plugin or theme. It's plain Markdown and YAML frontmatter, nothing more.
- Not a note-taking app.
- Not a fully automated agent system. The three files and the rules around them are the
  whole pattern on their own; the included [onboarding skill](#onboarding-skill) is a
  convenience for filling them in, not a requirement for using them.
  [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills) can add more
  automation on top if you want it (a skill that re-audits `INDEX.md` for drift, for
  example), but nothing here requires one. Opt-in automation lives in
  [`extras/`](extras/).

## Author

Created by [Michael Morley](https://michael.morley.cloud) ([LinkedIn](https://www.linkedin.com/in/michaelmorleyau/)).

## License

[MIT](LICENSE)
