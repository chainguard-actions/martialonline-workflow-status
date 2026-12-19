<!-- markdownlint-disable -->

# Hardening Report: martialonline--workflow-status/v3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **martialonline--workflow-status/v3** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a), an expression placed directly in a run: block. The workflow-status step contains `token="${{ github.token }}"`, so the value is substituted into the YAML template before the shell sees it. The fix is to pass it in through an env: entry (e.g. `GH_TOKEN: ${{ github.token }}`) and reference it in the script as "$GH_TOKEN".

Locations:

- `action.yml:17`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

In action.yml, the token is now passed to the workflow-status step through an env: entry (GH_TOKEN: ${{ github.token }}), and the script reads it with token="${GH_TOKEN}". It used to be pasted straight into the script as an expression. Nothing else in the step changed. The step still uses the deprecated ::set-output command. I left that alone because it only ever writes one of three fixed values, so it isn't an injection risk.

