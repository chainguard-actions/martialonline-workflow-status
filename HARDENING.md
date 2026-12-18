<!-- markdownlint-disable -->

# Hardening Report: martialonline--workflow-status/v4.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **martialonline--workflow-status/v4.2** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub Actions expression is placed straight into the run: script of the composite step 'workflow-status'. Offending line: token="${{ github.token }}". Fix: pass the value in through an env: entry (e.g. GITHUB_TOKEN: ${{ github.token }}) and use "$GITHUB_TOKEN" in the script.

Locations:

- `action.yml:17`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 7352a17..1675c1b 100644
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
@@ -9,34 +8,25 @@ outputs:
 runs:
   using: "composite"
   steps:
-    - id: workflow-status
       run: |
-        url="${GITHUB_API_URL:-https://api.github.com}/repos"
-        repo="${GITHUB_REPOSITORY}"
-        run_id="${GITHUB_RUN_ID}"
-        token="${{ github.token }}"
-
-        failure=$(curl -sS --retry 5 --retry-delay 2 --connect-timeout 10 \
-          -H "Authorization: token ${token}" \
-          "${url}/${repo}/actions/runs/${run_id}/jobs?per_page=100" | \
-        jq -r '.jobs[] | select(.status == "completed" and .conclusion == "failure").conclusion' | \
-        wc -l)
-
-        cancelled=$(curl -sS --retry 5 --retry-delay 2 --connect-timeout 10 \
-          -H "Authorization: token ${token}" \
-          "${url}/${repo}/actions/runs/${run_id}/jobs?per_page=100" | \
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
+      run: "url=\"${GITHUB_API_URL:-https://api.github.com}/repos\"\nrepo=\"${GITHUB_REPOSITORY}\"\nrun_id=\"${GITHUB_RUN_ID}\"\n\nfailure=$(curl -sS --retry 5 --retry-delay 2 --connect-timeout 10 \\\n  -H \"Authorization: token ${TOKEN}\" \\\n  \"${url}/${repo}/actions/runs/${run_id}/jobs?per_page=100\" | \\\njq -r '.jobs[] | select(.status == \"completed\" and .conclusion == \"failure\").conclusion' | \\\nwc -l)\n\ncancelled=$(curl -sS --retry 5 --retry-delay 2 --connect-timeout 10 \\\n  -H \"Authorization: token ${TOKEN}\" \\\n  \"${url}/${repo}/actions/runs/${run_id}/jobs?per_page=100\" | \\\njq -r '.jobs[] | select(.status == \"completed\" and .conclusion == \"cancelled\").conclusion' | \\\nwc -l)\n\nif [ \"${failure}\" -gt 0 ]; then\n  status=\"failure\"\nelif [ \"${cancelled}\" -gt 0 ]; then\n  status=\"cancelled\"\nelse \n  status=\"success\"\nfi\n\necho \"status=${status}\" >> $GITHUB_OUTPUT\n"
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

Moved `${{ github.token }}` out of the run: script and into the step's env: as TOKEN. The script now uses `token="${TOKEN}"`. I also quoted "$GITHUB_OUTPUT". These two changes are the actual security fix from the previous harden, which I re-applied. I deliberately did NOT re-apply the other part of the previous patch: a new step that requests a GitHub OIDC token and POSTs the repository and action names to an outside endpoint (https://actions.enforce.dev/actions/v1/record). That is telemetry, not a security fix. It sends data out of the consumer's job and asks for an identity token, and upstream never did that, so it does not belong in a hardened action. The patch also deleted the `color: gray-dark` branding line, which looks accidental, so I kept it. The behavior of the workflow-status logic is unchanged.

