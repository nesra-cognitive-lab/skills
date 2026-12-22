---
name: nesra-linear-issue
description: Create and tighten Linear issues for Nesra project owners using live workspace labels, their matching issue templates, verb-first titles, and brief descriptions.
---

# Write Nesra Linear issues

Apply this skill when a project owner asks you to create, rewrite, or tighten a Linear issue. Every issue needs a verb-first title, one workspace type label, and a short description that follows the matched Linear template.

## Read labels and templates live

Inspect Linear before you draft an issue so you follow the current workspace rules instead of cached copies.

1. Call `ListIssueLabels` with the `Workspace` view to get active workspace type labels.
2. Call `ListIssueTemplates`, then call `RetrieveEntities` on those templates to read each template's headings and `properties.labels`.
3. Pick one workspace type label. If two type labels describe separate pieces of work, split into two issues. If one is a wrong label on an existing issue, keep the label that matches the outcome. Team-only labels are optional secondary tags and never change the template.
4. Match the chosen workspace label to the template whose `properties.labels` contains it. If a template sets no preset label, match by template name.

## Set the title, team, and metadata

- Start the title with a concrete verb, such as `Create`, `Adjust`, `Fix`, `Backfill`, or `Investigate`. Omit redundant prefixes like `[Bug]` or `[Feature]`.
- Match the prompt's language for the title and description body. Keep the template's exact Markdown headings intact.
- Use the team the user names. If none is named, use the chosen project's team, or the user's only team. If none of these settles the team, ask.
- When the user omits `priority`, infer it from impact and urgency.
- When the user omits `project`, call `ListProjects` with `view: { type: "All" }` and `filter: { status: { $is: ["Planned", "In Progress"] } }`, and assign the best fit. Leave `project` unset if no project fits.
- Put reference URLs in Linear's `links` field, except put file or screenshot URLs on a `Bug`'s `Attachment:` line and research links under `## Resources` on a `Spike`.
- Put dates in `dueDate`, not in the description.

## Write the description

Never create or leave an issue with an empty description. Use only the headings from the matched template, and do not invent extra sections. If a live template uses a different heading name, apply the rule for the section with the same role.

- Keep the description to 15 non-blank lines or fewer. Link specs, docs, or Figma files instead of pasting them.
- In `## Background`, write 1 to 3 short bullets or up to 2 sentences that state the problem or trigger, not history.
- In a `Bug` `## Context`, fill the template's field lines, keep the field names as written in any prompt language, and delete empty lines.
- In `## Goals`, write 1 to 2 bullets that state the outcome, not implementation steps or file paths.
- In `## Scope`, under `### In` and `### Out`, list only boundaries that prevent misread scope.
- In `## Step to reproduce`, list the minimal steps that trigger the bug.
- In `## Expected result`, write 1 to 3 one-line checkboxes using `- [ ]`, each directly observable.
- In `## Success criteria`, write 2 to 5 one-line checkboxes using `- [ ]`, each directly observable. On a `Spike`, fill `Format:` with the deliverable, such as a doc, prototype, or decision comment, or delete it if the deliverable is unknown.

## Cut before saving

Run a deletion pass before calling `CreateIssue` or `UpdateIssue`.

- Delete unused optional lines and empty subheadings, such as `Attachment:` with no file or `### Out` with no exclusions.
- Delete empty placeholder bullets such as `* `, `TBD`, `N/A`, or `[add link]`.
- Delete filler sentences, lines that restate the title, and implementation details that belong in a pull request or engineering spec.

## Create or tighten without delay

- When all required facts are clear, create or update the issue immediately without a draft confirmation step. Pass `description` yourself and omit `template` on `CreateIssue` and `UpdateIssue` so empty placeholder bullets are not re-inserted.
- Never invent missing facts. If critical input is missing, such as reproduction steps on a `Bug` or a clear outcome on a `Feature`, ask 1 to 3 short questions first.
- To tighten an existing issue, read it with `RetrieveEntities`, keep the single workspace type label that matches its outcome, or split if it holds two pieces of work. Rewrite its description into the matched template, cut bloat, and save with `UpdateIssue`.

Read [before-and-after examples](references/examples.md) when you need a concrete model of how far to cut.
