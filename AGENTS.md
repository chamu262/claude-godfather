# Set up Godfather

Instructions for any AI assistant (Claude, Codex, Cursor, Gemini or another) setting this repo up for someone. The dashboard works on its own. The skills are for Claude Code.

## Prerequisites

Node 18 or newer, git and bash. No packages, accounts or secrets.

## 1. Clone and try the demo

```bash
git clone https://github.com/chamu262/claude-godfather.git && cd claude-godfather
```

```bash
npm run demo
```

Open http://127.0.0.1:4417. Everything shown is made up. If the port is taken, run `GODFATHER_PORT=4420 npm run demo`.

## 2. Install the skills

Tell the person what this adds first: skills in `~/.claude/skills/` and templates in `~/.claude/godfather/`. It doesn't overwrite existing files.

```bash
./install.sh
```

It prints optional hook lines for `~/.claude/settings.json`. **Ask before adding them.** Merge them with any hooks already there, and never replace the file.

```bash
./install.sh --check
```

## 3. Run it on real data

```bash
npm start
```

It reads `~/.claude` read-only, so it is empty until Claude Code has been used.

## 4. Start the Godfather session

1. Make a folder for it, for example `~/Documents/Godfather`, and copy `templates/CLAUDE.md` into it. List the person's own projects there.
2. The person opens Claude Code in that folder and says "set up the Godfather".

## Check your changes

```bash
npm test
```

CI also runs `bash -n install.sh`. See `README.md` for how the code fits together and `docs/conventions.md` for the working habits.

## Rules

- Keep it dependency-free, read-only and on `127.0.0.1`.
- Use made-up data only in demos, tests and screenshots. This repo is public.
- Ask before deleting, archiving or changing anyone's settings.
