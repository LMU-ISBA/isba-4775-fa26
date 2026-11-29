# Repository instructions

For any task involving student submissions, grading, or student feedback, read
[grading/AGENTS.md](grading/AGENTS.md) before evaluating work or preparing grades.
It contains the instructor's grading approach, file conventions, and feedback
style. Read it even when the task starts from the repository root.

The `grading/` directory is private and gitignored. Never commit its contents,
force-add them, or copy student information into tracked course materials.
The private guide must be carried over separately when moving to a new checkout;
it is not included in a Git clone.

Before planning a lesson, sync the class log in
[planning/class-log/README.md](planning/class-log/README.md) so the last class
has its Granola transcript, Zoom summary, and Zoom transcript. If the Zoom
transcript is missing and not in ~/Downloads, say so before planning.

## Student guides

Keep guides short, with a clear goal and a few actionable steps. Use simple,
memorable prompts that students can adapt. Avoid elaborate prompts and assumed
audiences, designs, or implementation details. Let the agent inspect the actual
project. Retain essential verification, deadlines, and recovery instructions,
but link existing guidance instead of repeating it. Keep instructor rehearsal
details in private planning files. Apply this check before publishing new or
revised guides. See planning/writing-style.md for the course voice.

In all guides, put copyable prompts, commands, code, and configuration values
in fenced code blocks so readers can use Copy. Use `text` for prompts and the
appropriate language for code. Keep explanations outside the blocks and give
separately pasted items separate blocks.

## Next step acceptance

Finish authorized work without reconfirmation. If a clear next step exceeds
that scope, end with one concise proposed action and "Proceed?" Treat "yes,"
"proceed," or "accept" as authorization to execute it, without a pasted prompt.
If declined, don't act. If revised, follow the revision.

## Agent skills

The `docs/agents/` files are private and gitignored, like the grading guide.

### Issue tracker

Issues and specs are local markdown files in `planning/issues/`, which is
private and gitignored. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels, kept as a `Status:` line in each issue file. See
`docs/agents/triage-labels.md`.

### Domain docs

Single-context: one glossary at `docs/GLOSSARY.md` and ADRs in `docs/adr/`,
both private. Never create a glossary or ADR in a tracked folder. See
`docs/agents/domain.md`.
