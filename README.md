# apple-keychain

A skill that teaches coding agents to use the Apple Keychain without wrecking your day.

```bash
npx skills add afterxleep/apple-keychain-skill
```

Works with Claude Code, Codex, Cursor and the other agents the [skills CLI](https://github.com/vercel-labs/skills) supports.

## Why

Agents get the keychain wrong in the same few ways. They build unsigned or ad hoc, so macOS treats every rebuild as a new app and asks for your password again. They skip the one flag that selects the modern keychain, so items land in the old one with its per-app dialogs. They guess at access groups.

The result is dozens of password prompts, "Always Allow" that never sticks, items that vanish between builds, and error -34018.

This skill makes the agent find the real cause first, then fix it at the source.

## What it enforces

- **Diagnose before editing.** Inspect the built app's signature, entitlements and provisioning profile before touching code.
- **Use the data protection keychain** on every call, on every platform. It grants access by entitlement and has no per-app password dialog.
- **Sign every build with a stable team identity.** No ad hoc builds, no disabling signing to get past an error.
- **One wrapper owns all keychain access.** Update first, add second, never delete on a failed read, always surface the error code.
- **Explicit access groups** for anything shared between an app and its extensions or helpers.
- **Stop and ask** when a step needs something only you have: a certificate, a password, a click on Always Allow.

It also covers command-line tools and daemons that cannot use the modern keychain, tests, Touch ID and Face ID items, signing prompts on build machines, release builds that fail where Debug works, migrating old items, and a symptom-to-cause table.

## macOS and iOS

Most of the pain is on the Mac, so most of the skill is too. iOS has its own section: simulator entitlements, extensions and app groups, reads on a locked device, what survives a backup or a reinstall, Face ID setup, and what happens to stored items when an app changes teams.

## Install options

The command at the top asks which agents to install for, and whether to install for this project or for all of them. To skip the questions and install globally:

```bash
npx skills add afterxleep/apple-keychain-skill --skill apple-keychain -g
```

To look before installing:

```bash
npx skills add afterxleep/apple-keychain-skill --list
```

### By hand

The skill is a single file: [`skills/apple-keychain/SKILL.md`](skills/apple-keychain/SKILL.md).

Copy the `apple-keychain` folder into your agent's skills directory. For Claude Code that is `~/.claude/skills/` for all projects, or `.claude/skills/` inside one repo.

```bash
git clone https://github.com/afterxleep/apple-keychain-skill.git
cp -R apple-keychain-skill/skills/apple-keychain ~/.claude/skills/
```

For agents without a skills folder, point them at the file from your `AGENTS.md` or paste it into the project instructions.

## Use it

The skill loads on its own when an agent is about to write or debug keychain code, or when you describe the symptoms. To force it, say so: "use the apple-keychain skill and find out why this app asks for my password on every build".

## Sources

Every rule traces back to Apple's own documentation and to developer forum posts from Apple's Developer Technical Support. They are listed at the bottom of the skill with the revision dates they were checked against. Last checked: 2026-12-18.

Apple revises these pages. If a page is newer than the date listed, re-check the section that leans on it.

## Status

The Swift wrapper in the skill type-checks with Swift 6.4 for macOS and iOS, in both Swift 5 and Swift 6 language modes. It has not been run against a live keychain as part of this repo, so test it in your own signed app.

Found a rule that is wrong or out of date? Open an issue with the Apple page that says otherwise.
