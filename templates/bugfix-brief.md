# Bugfix Brief

## Goal

Fix: `<failing behavior or test name>`

## Non-goals

- Do not refactor unrelated code.
- Do not change public API unless required.
- Do not edit generated/vendor/build files.

## Relevant files

Start with only these files:

- `<path/to/source>`
- `<path/to/test>`

If more context is needed, list the exact file or command output needed and why before broad exploration.

## Failure evidence

Command:

```bash
<reproduction command>
```

Observed result:

```text
<first actual error, not the whole log>
```

Trace excerpt:

```text
<50-200 relevant lines around the first failure>
```

## Constraints

- Keep the change minimal.
- Prefer fixing the root cause over weakening the test.
- Preserve existing behavior unless the failure proves it is wrong.
- Explain any need to edit files outside the relevant list.

## Validation

Run:

```bash
<targeted test command>
```

Then, if appropriate:

```bash
<broader test/lint command>
```

## Stop conditions

Stop when one of these is true:

- The targeted validation passes.
- The root cause is identified but requires a decision.
- More context is required; ask for exact context instead of scanning broadly.
