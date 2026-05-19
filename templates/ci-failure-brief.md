# CI Failure Brief

## Goal

Diagnose and fix this CI failure with minimal context and minimal changes.

## Failing job

- CI system: `<GitHub Actions / GitLab CI / Jenkins / other>`
- Job name: `<job>`
- Commit/branch: `<sha or branch>`

## Reproduction command

Local equivalent, if known:

```bash
<command>
```

If unknown, first infer the likely reproduction command from the failure evidence.

## Failure evidence

First failing command or test:

```text
<test name or command>
```

First actual error:

```text
<short error>
```

Relevant log excerpt only:

```text
<50-200 lines around the first failure>
```

## Recent changes

Files changed recently:

- `<path>`
- `<path>`

Optional diff summary:

```text
<short summary, not full huge diff>
```

## Constraints

- Do not analyze the full CI log unless the excerpt is insufficient.
- Identify 1-3 likely root causes first.
- Ask for exact missing log sections if needed.
- Prefer a targeted fix and targeted re-run.

## Validation

Run or recommend:

```bash
<targeted local command>
```

If local reproduction is impossible, state the smallest remote CI check needed.

## Stop conditions

Stop when:

- The root cause and minimal fix are clear.
- The targeted validation passes.
- More context is needed; name the exact missing log section or file.
