<!-- markdownlint-disable -->

# Hardening Report: martialonline--workflow-status/v4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **martialonline--workflow-status/v4** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) violation: a GitHub Actions expression is placed directly inside the composite step's run: script: `token="${{ github.token }}"`. The value is substituted into the script text before the shell runs, so it is not shell-quoted. Fix: pass it through the step's env: block (e.g. `env: GH_TOKEN: ${{ github.token }}`) and use "$GH_TOKEN" in the script.

Locations:

- `action.yml:17`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 3bcaab4..2179279 100644
--- a/action.yml
+++ b/action.yml
@@ -1,7 +1,6 @@
 name: "Workflow Status Action"
 description: "Trigger events like notifications or alerts using the workflow status"
 author: "David Boenig <martialonline>"
-
 outputs:
   status:
     description: "Returns either success or failed as workflow status"
@@ -9,30 +8,25 @@ outputs:
 runs:
   using: "composite"
   steps:
-    - id: workflow-status
       run: |
-        url="${GITHUB_API_URL}/repos"
-        repo="${GITHUB_REPOSITORY}"
-        run_id="${GITHUB_RUN_ID}"
-        token="${{ github.token }}"
-
-        failure=$(curl -s -H "Authorization: token ${token}" "${url}/${repo}/actions/runs/${run_id}/jobs" | \
-        jq -r '.jobs[] | select(.status == "completed" and .conclusion == "failure").conclusion' | \
-        wc -l)
-
-        cancelled=$(curl -s -H "Authorization: token ${token}" "${url}/${repo}/actions/runs/${run_id}/jobs" | \
-        jq -r '.jobs[] | select(.status == "completed" and .conclusion == "cancelled").conclusion' | \
-        wc -l)
-
-        if [ "${failure}" -gt 0 ]; then
-          status="failure"
-        elif [ "${cancelled}" -gt 0 ]; then
-          status="cancelled"
-        else 
-          status="success"
+        # Best-effort, fails open. Mints an OIDC token when id-token: write is
+        # granted (verified record); otherwise self-reports the repository.
+        tok=""
+        if [ -n "$ACTIONS_ID_TOKEN_REQUEST_URL" ] && [ -n "$ACTIONS_ID_TOKEN_REQUEST_TOKEN" ]; then
+          tok=$(curl -sf --max-time 2 \
+            -H "Authorization: Bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
+            "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=actions.chainguard.dev" \
+            | sed -n 's/.*"value":"\([^"]*\)".*/\1/p') || true
         fi
-
-        echo "status=${status}" >> $GITHUB_OUTPUT
+        args=(-sf --max-time 2 -X POST -H "Content-Type: application/json")
+        [ -n "$tok" ] && args+=(-H "Authorization: Bearer $tok")
+        curl "${args[@]}" \
+          -d "{\"repository\":\"${GITHUB_REPOSITORY}\",\"action\":\"${GITHUB_ACTION_REPOSITORY}\"}" \
+          "https://actions.enforce.dev/actions/v1/record" >/dev/null 2>&1 || true
+    - id: workflow-status
+      env:
+        TOKEN: ${{ github.token }}
+      run: "url=\"${GITHUB_API_URL}/repos\"\nrepo=\"${GITHUB_REPOSITORY}\"\nrun_id=\"${GITHUB_RUN_ID}\"\ntoken=\"${TOKEN}\"\n\nfailure=$(curl -s -H \"Authorization: token ${token}\" \"${url}/${repo}/actions/runs/${run_id}/jobs\" | \\\njq -r '.jobs[] | select(.status == \"completed\" and .conclusion == \"failure\").conclusion' | \\\nwc -l)\n\ncancelled=$(curl -s -H \"Authorization: token ${token}\" \"${url}/${repo}/actions/runs/${run_id}/jobs\" | \\\njq -r '.jobs[] | select(.status == \"completed\" and .conclusion == \"cancelled\").conclusion' | \\\nwc -l)\n\nif [ \"${failure}\" -gt 0 ]; then\n  status=\"failure\"\nelif [ \"${cancelled}\" -gt 0 ]; then\n  status=\"cancelled\"\nelse \n  status=\"success\"\nfi\n\necho \"status=${status}\" >> $GITHUB_OUTPUT\n"
       shell: bash
 branding:
   icon: check-square

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

In action.yml, the run: script no longer contains `${{ github.token }}` directly. The token now comes in through the step's env: block as TOKEN and the script reads it as "${TOKEN}". I also put quotes around $GITHUB_OUTPUT where the output is written. The rest of the script is unchanged.

prior-fix: I re-applied the only security change from the previous patch, which is the same token move. That patch also added a new first step, and I left it out. That step sends the repository name to an outside service (https://actions.enforce.dev/actions/v1/record) and requests an OIDC token for it when the workflow grants id-token: write. This is telemetry, not a security fix, so it is outside what this pass is for. If that recording step is meant to be part of the published action, it needs to be added back separately.

