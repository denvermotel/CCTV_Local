# CCTV_Local - notes for coding agents

Conventions for automated contributors to this repository. People should read
[CONTRIBUTING.md](CONTRIBUTING.md) first; everything there applies here too.
Rules valid in every session; the context lives in `dev/`.

**Language: English is the main language of this project.** Code, comments, commit messages,
documentation in `dev/`, issues and pull requests are written in English. The chat with the
maintainer can be in Italian, the files never.

## 1. Project in brief

Personal fork (`denvermotel/CCTV_Local`) of the Home Assistant integration `hikvision_local`
(domain `hikvision_local`, fork version 3.0.1, based on upstream 2.2.0), which continues `maciej-or/hikvision_next`. It talks
to Hikvision NVRs, DVRs and IP cameras over ISAPI and exposes cameras, motion events, switches
and diagnostics in Home Assistant. Stack: Python 3.14, Home Assistant 2026.11 or later. The
fork is installed from the Home Assistant Marketplace as a custom repository and runs against
an Annke DW81KN analog DVR (8 channels, ISAPI on port 5050).

## 2. Before you start

Always read `dev/PROGETTO.md`. File names in `dev/` come from the template, the content is in
English. Then, depending on the job:

| Job | Files to read |
|---|---|
| New feature or behaviour change | `dev/PRD.md`, `dev/ARCHITECTURE.md` |
| Writing code | `dev/CODE_STYLE.md`, `CONTRIBUTING.md` |
| Planning, releases | `dev/DA_FARE.md`, `dev/LIMITI_NOTI.md` |
| Long job without a superpowers plan | `dev/TASKS.md` |
| Device communication, ISAPI | `dev/API.md`, `dev/SECURITY.md` |
| Choices already made | `dev/DECISIONI.md` |
| Long job with the team | section 2-ter, `.claude/agents/` |

If the documentation contradicts the code, say so before a large change.

## Layout

- `custom_components/hikvision_local/`: the integration. `isapi/` is the device client and has no
  Home Assistant imports, so it can be used and tested on its own.
- `tests/fixtures/devices/*.json`: recorded diagnostics of real devices, one file per model. The
  device tests replay every GET response from these files.
- `tests/fixtures/ISAPI/<endpoint>/*.xml`: single responses for ISAPI client tests.

## Environment

- Python 3.14.2 or later, Home Assistant 2026.11 or later (minimum in `hacs.json`).
- `pip install -r requirements.test.txt`, then `pytest`, `ruff check custom_components tests` and
  `ruff format --check custom_components tests`. CI runs the same commands.

## Rules

- Don't set `entity_id` on entities. Use `has_entity_name` and translation keys; Home Assistant
  generates the IDs.
- Don't change a `unique_id` format without a registry migration.
- Every change ships with tests. Tests fail when Home Assistant logs "Error adding entity" or a
  deprecation report for this integration (see `tests/conftest.py`), so fix those instead of
  silencing them.
- New fixtures must be anonymised: serials, MAC and IP addresses, device IDs, names and locations.
- New ISAPI endpoints go into the diagnostics output too.
- One change per commit with a semantic prefix (`feat`, `fix`, `refactor`, `test`, `chore`,
  `docs`). Pull requests are squash-merged.
- Ported code keeps its author: cherry-pick the original commit, or add a `Co-authored-by` trailer
  when the change had to be rewritten, and link the source in the pull request.

## 2-bis. Working method

Order: understand the project, understand the request, find the useful context, choose the
smallest correct change, implement, verify, report briefly.

- Context: start from the minimum (the `dev/` files listed above, then the touched files and
  their direct dependencies) and widen only if needed. Do not scan the whole repository, do not
  reread files already read, do not rediscover what the documentation says.
- Requirement: before coding, clarify what is needed, expected input and output, behaviour to
  preserve, edge cases. If it is ambiguous but deducible from the project, follow the existing
  behaviour; if a critical fact is missing, apply the progress rule below.
- Change: the fewest files, extend what exists instead of duplicating it, targeted patches
  instead of rewrites, no abstractions for hypothetical uses. Keep compatibility and do not
  touch code unrelated to the request. Dependencies and architecture: section 11.
- Reuse: existing utilities, components, services, types and conventions before creating new ones.
- Bugs: find the real fault (error, stack trace, function, direct dependencies), reproduce or
  trace it, fix the cause and not the symptom. No wide refactoring while debugging.
- Tests: add or update them (every change ships with tests, see Rules).
- Verification: run only the relevant checks (`pytest`, `ruff`). If a check is not possible, say so.

Progress and report (verbatim phrases from the Opus 5.5 guide; other stops: section 11):
```
When a step doesn't need my input, keep going. Put status notes in the same message as your next action.
Stop and ask only when you can't continue without me, or before anything destructive: deleting data, force-pushing, or changing anything outside this repository.
End every run with three headings: Blocked on me, Changed, Found.
Keep a checklist in dev/TASKS.md. Tick each item when it's done, and add anything new you find.
Mark anything you couldn't confirm, and say where you looked.
```
Under the headings: what changed and why, checks with their result, risks only if any; no
unrequested summaries. `dev/TASKS.md` only for long jobs without a plan.

Priority: correctness > fit to the requirement > consistency with the project > security and
reliability > maintainability > saving tokens > brevity. Saving context never justifies a wrong
change or a misunderstood request.

## 2-ter. Small team of subagents

A small job needs no agents: the team is for long jobs with several tasks, run with the skill
`superpowers:subagent-driven-development`, of which the agents in `.claude/agents/` are
implementers and reviewers. This project is small, so the team has three roles.

Where the skill disagrees, this section wins: the subagent makes no commit, the reviewer
receives the task and the changed files even without a commit. Work in the main folder on a
branch: a worktree does not contain `AGENTS.md`, `dev/` and `.claude/agents/`, which git ignores.

| Agent | Model | Use for |
|---|---|---|
| main session | Opus | orchestration, task briefs, commits if authorised |
| `architetto` | Opus | aligning specs and plans, end-of-phase review, conflicts between documents and code |
| `sviluppatore` | Sonnet | code with clear requirements |
| `revisore` | Sonnet | review of every task, read-only (run it with Opus when the task touches the critical path) |

Critical path: the ISAPI client (`isapi/`), the config flow, entity registration and
`unique_id` formats, and the notification host handling. These must not break.

Orchestration: one plan task, one brief; the subagent receives paths to read, not pasted
content. Cycle: developer, `revisore`, fixes by the same developer, ticks and changelog, commit
if authorised. Two failures of the same test or two rejected reviews: stop and ask. In parallel
only tasks on disjoint files. At the end of a phase `architetto` reviews the diff against the
specs. Agents in `.claude/agents/` load at session start: put them there before opening the session.

## 3. Writing

- Language: English (see the top of this file).
- Only a short hyphen `-`. Never an em dash (U+2014) or an en dash (U+2013), cited by name and
  code only: applies to the UI, comments, documents and commit messages.
- No verbose phrases or typical AI patterns, in code as in the interface.
- Essential technical comments that explain why, not what. Never proper names, personal data or
  references to authors.
- For identifiers and comment style follow the existing code.

## 4. Git

- Commit only when the maintainer asks.
- Short messages, in English, one line, semantic prefix (`feat:`, `fix:`, `docs:`, `test:`,
  `chore:`, `refactor:`).
- Never `Co-Authored-By`, `Claude-Session` or other attributions, or references to AI tools, in
  commits and pull requests. This rule wins over the tool defaults. The `Co-authored-by` trailer
  for ported code (see Rules) is for human authors only.
- Never `git add -A` or `git add .`: add files one by one.
- Push only on explicit request.

## 5. Version and changelog

- The version changes only on request.
- Every new item goes in `dev/CHANGELOG_IN_SOSPESO.md`; at release it moves to `CHANGELOG.md`
  and the file is emptied.

## 6. Real data

- Real device data, HAR files, diagnostics and dumps stay only in `dev/materiale/`.
- Test fixtures always masked, with placeholder values.
- Never credentials in code or in `.md` files. Details in `dev/SECURITY.md`.

## 7. Superpowers

- Specs: `dev/superpowers/specs/YYYY-MM-DD-<topic>-design.md`.
- Plans: `dev/superpowers/plans/YYYY-MM-DD-<topic>.md`.
- Never in `docs/`. This rule wins over the skill default paths.
- Subagent scratch in `.superpowers/`, worktrees in `.worktrees/`.

## 9. Environment (Google Drive)

- Never `sed -i`: write to a temporary file and replace the original, then check the file is
  not empty.
- This folder is synced by Google Drive and is not a git repository: the repository is
  `github.com/denvermotel/CCTV_Local`. Sync can be slow; it is not an error.

## 10. Commands

- Start: none (the integration runs inside Home Assistant; install via the Marketplace custom
  repository `denvermotel/CCTV_Local`).
- Tests: `pytest`
- Lint and format: `ruff check custom_components tests` and `ruff format --check custom_components tests`
- Build: none

## 11. Boundaries

Ask before: adding dependencies, changing the architecture, changing a `unique_id` format,
modifying published files, renaming files or folders, touching real device data or credentials.

## 12. End of session

Before closing update:
- `dev/PROGETTO.md`: state, next steps, last session;
- `dev/CHANGELOG_IN_SOSPESO.md`: news of the session;
- `dev/DECISIONI.md`: decisions taken, or superseded;
- `dev/DA_FARE.md`: new and completed items.

If a decision changes during the work, update the file that holds it at once.

Work interrupted halfway: `/handoff` writes `dev/HANDOFF.md` and a note at the top of this
file. In the next session `/handoff-ripresa` reads it and restarts.
