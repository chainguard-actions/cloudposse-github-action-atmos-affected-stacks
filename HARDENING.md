<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-atmos-affected-stacks/v6.14.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-atmos-affected-stacks/v6.14.0** was hardened automatically. 4 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps whose uses: refs are tags, not full commit SHAs: actions/setup-node@v6 (line 112), actions/checkout@v6 (lines 116 and 170), cloudposse-github-actions/install-gh-releases@v1 (lines 121 and 160), hashicorp/setup-terraform@v4 (line 154), aws-actions/configure-aws-credentials@v6 (line 200), cloudposse/github-action-matrix-extended@v0 (line 295). Only cloudposse/github-action-setup-atmos is pinned to a SHA.

Locations:

- `action.yml:112`
- `action.yml:116`
- `action.yml:121`
- `action.yml:154`
- `action.yml:160`
- `action.yml:170`
- `action.yml:200`
- `action.yml:295`

### github-env-injection (severity: high)

Step 'Set vars' writes a value derived from inputs.atmos-config-path (through env ATMOS_CONFIG_PATH) to $GITHUB_ENV, and the value is not sanitized first: `echo "ATMOS_CLI_CONFIG_PATH=$(realpath "$ATMOS_CONFIG_PATH")" >> $GITHUB_ENV`. A path containing a newline would add arbitrary environment variables. Fix by running it through printf '%s' ... | tr -d '\n\r' before the write.

Locations:

- `action.yml:139`

### github-env-injection (severity: high)

Step 'config' writes values from `atmos describe config -f json | jq -r ...` straight to $GITHUB_OUTPUT (opentofu-version, terraform-version, group-by, sort-by, aws-region, terraform-plan-role) with no sanitization step. These values come from atmos.yaml, which the repo controls, and from the inherited ATMOS_CLI_CONFIG_PATH env var. jq -r can print strings that contain newlines, which would add extra output keys. Each value should go through printf '%s' ... | tr -d '\n\r' before the write.

Locations:

- `action.yml:145`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 75e2e73..e1611f8 100644
--- a/action.yml
+++ b/action.yml
@@ -91,7 +91,6 @@ inputs:
     required: false
     description: "Skip all Atmos functions such as terraform.output"
     default: "false"
-
 outputs:
   affected:
     description: The affected stacks
@@ -102,40 +101,52 @@ outputs:
   matrix:
     description: The affected stacks as matrix structure suitable for extending matrix size workaround (see README)
     value: ${{ steps.matrix.outputs.matrix }}
-
 runs:
   using: "composite"
   steps:
     - name: Install Node
       uses: actions/setup-node@v6
       with:
         node-version: 24
-
     - uses: actions/checkout@v6
       if: ${{ inputs.skip-checkout != 'true' }}
       with:
         ref: ${{ inputs.head-ref }}
-
     - uses: cloudposse-github-actions/install-gh-releases@v1
       if: ${{ inputs.install-jq == 'true' }}
       with:
         cache: true
         config: |-
           jqlang/jq: jq-${{ inputs.jq-version }}
-
     - if: ${{ inputs.install-atmos == 'true' }}
       uses: cloudposse/github-action-setup-atmos@49625d9fcea135fe450ff3baa36283ac67b21cb8 # v3
       with:
         atmos-version: ${{ inputs.atmos-version }}
         install-wrapper: false
-
     - name: Set vars
       shell: bash
       env:
         ATMOS_CONFIG_PATH: ${{ inputs.atmos-config-path }}
       run: |-
-        echo "ATMOS_CLI_CONFIG_PATH=$(realpath "$ATMOS_CONFIG_PATH")" >> $GITHUB_ENV
-
+        safe_path=$(printf '%s' "$ATMOS_CONFIG_PATH" | tr -d '\n\r')
+        echo "ATMOS_CLI_CONFIG_PATH=$(realpath "$safe_path")" >> "$GITHUB_ENV"
     - name: config
       shell: bash
       id: config
@@ -146,32 +157,28 @@ runs:
         echo "sort-by=$(atmos describe config -f json | jq -r '.integrations.github.gitops.matrix["sort-by"]')" >> $GITHUB_OUTPUT
         echo "aws-region=$(atmos describe config -f json | jq -r '.integrations.github.gitops["artifact-storage"].region')" >> $GITHUB_OUTPUT
         echo "terraform-plan-role=$(atmos describe config -f json | jq -r '.integrations.github.gitops.role.plan')" >> $GITHUB_OUTPUT
-
     - name: Install Terraform
       if: ${{ steps.config.outputs.terraform-version != '' && steps.config.outputs.terraform-version != 'null' }}
       uses: hashicorp/setup-terraform@v4
       with:
         terraform_version: ${{ steps.config.outputs.terraform-version }}
         terraform_wrapper: false
-
     - name: Install OpenTofu
       uses: cloudposse-github-actions/install-gh-releases@v1
       if: ${{ steps.config.outputs.opentofu-version != '' && steps.config.outputs.opentofu-version != 'null' }}
       with:
         cache: true
         config: |-
           opentofu/opentofu: ${{ startsWith(steps.config.outputs.opentofu-version, 'v') && steps.config.outputs.opentofu-version || format('v{0}', steps.config.outputs.opentofu-version) }}
-
     # atmos describe affected requires the main branch of the git repo to be present on disk so it can compare the
     # current branch to it to determine the affected stacks. This is different from a file-based git diff in that we
     # look at the contents of the stack files to determine if any have changed.
     - uses: actions/checkout@v6
       if: ${{ inputs.skip-checkout != 'true' }}
       with:
         ref: ${{ inputs.default-branch }}
         path: base-ref
         fetch-depth: 0
-
     - name: checkout base ref
       id: base-ref
       shell: bash
@@ -188,19 +195,14 @@ runs:
         fi
         git checkout "${args[@]}"
       working-directory: base-ref
-
     - name: Configure Plan AWS Credentials
-      if: ${{ steps.config.outputs.aws-region != '' &&
-        steps.config.outputs.aws-region != 'null' &&
-        steps.config.outputs.terraform-plan-role != '' &&
-        steps.config.outputs.terraform-plan-role != 'null' }}
       uses: aws-actions/configure-aws-credentials@v6
+      if: ${{ steps.config.outputs.aws-region != '' && steps.config.outputs.aws-region != 'null' && steps.config.outputs.terraform-plan-role != '' && steps.config.outputs.terraform-plan-role != 'null' }}
       w
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, github-env-injection, prior-fix

**Notes:**

I pinned every composite uses: in action.yml to a full commit SHA, found with lookup_action_sha, and kept the tag as a comment: setup-node v6, checkout v6 (2 places), install-gh-releases v1 (2 places), setup-terraform v4, configure-aws-credentials v6 and matrix-extended v0.

The 'Set vars' step now strips newlines from the realpath result with printf | tr -d '\n\r' before writing it to $GITHUB_ENV. The 'config' step now uses a small helper that strips newlines from each atmos/jq value before writing it to $GITHUB_OUTPUT. Both use '|| true' when capturing the command output. Upstream ran these commands inside echo, so a failure didn't stop the step, and this keeps that behaviour.

This also covers the security part of the prior-fix finding, which was the newline stripping for $GITHUB_ENV. The rest of that old patch only removed blank lines and moved an if: line, so I didn't redo it. Its diff was cut off, so I couldn't see all of it. The rest of the file showed no other problem: the 'affected' output is jq -c, which is always one line.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In the 'atmos affected stacks' step of action.yml, the jq -c output is now stripped of \n and \r with printf '%s' | tr -d before it is written as affected=... to "$GITHUB_OUTPUT". The `affected=$(jq ...)` line was already a plain assignment, so if jq fails the step still stops under errexit.

