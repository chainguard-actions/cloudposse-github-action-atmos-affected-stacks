<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-atmos-affected-stacks/v6.13.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-atmos-affected-stacks/v6.13.0** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps whose uses: refs are mutable tags, not 40-char commit SHAs: actions/setup-node@v6 (line 110), actions/checkout@v6 (lines 114, 168), cloudposse-github-actions/install-gh-releases@v1 (lines 119, 158), hashicorp/setup-terraform@v4 (line 152), aws-actions/configure-aws-credentials@v6 (line 197), cloudposse/github-action-matrix-extended@v0 (line 293). Only cloudposse/github-action-setup-atmos is pinned to a SHA.

Locations:

- `action.yml:110`
- `action.yml:114`
- `action.yml:119`
- `action.yml:152`
- `action.yml:158`
- `action.yml:168`
- `action.yml:197`
- `action.yml:293`

### github-env-injection (severity: high)

The 'Set vars' step writes a value built from inputs.atmos-config-path (through env ATMOS_CONFIG_PATH and realpath) to $GITHUB_ENV with no newline stripping: echo "ATMOS_CLI_CONFIG_PATH=$(realpath "$ATMOS_CONFIG_PATH")" >> $GITHUB_ENV. A path that contains newlines could inject extra environment variables. Fix: run printf '%s' ... | tr -d '\n\r' on the value before the write.

Locations:

- `action.yml:137`

### github-env-injection (severity: high)

The 'config' step writes values from `atmos describe config` (read from the atmos.yaml at the caller-supplied inputs.atmos-config-path, which is repo content) to $GITHUB_OUTPUT with no sanitization, e.g. echo "opentofu-version=$(atmos describe config -f json | jq -r ...)" >> $GITHUB_OUTPUT. jq -r output can contain newlines, so extra outputs could be injected (for example terraform-plan-role or aws-region, which later feed configure-aws-credentials). Fix: run tr -d '\n\r' on each value before the write.

Locations:

- `action.yml:143`

### github-env-injection (severity: high)

The 'atmos affected stacks' step writes the output of a command run with input-derived arguments to $GITHUB_OUTPUT without the required printf '%s' | tr -d '\n\r' step: affected=$(jq -c '.' affected-stacks.json); printf "%s" "affected=$affected" >> $GITHUB_OUTPUT. In practice jq -c prints a single line, so the risk is low. It still breaks the required sanitization pattern.

Locations:

- `action.yml:281`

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

Pinned every composite uses: to a full commit SHA, looked up with lookup_action_sha and with the tag kept as a comment: setup-node v6, checkout v6 (2 places), install-gh-releases v1 (2 places), setup-terraform v4, configure-aws-credentials v6, github-action-matrix-extended v0.

Newlines are now stripped from every value written to GITHUB_ENV or GITHUB_OUTPUT:
- 'Set vars' step: the realpath result is saved to a variable, cleaned with printf | tr -d '\n\r', then written.
- 'config' step: each atmos/jq value goes through a small write_output helper that cleans it the same way before writing.
- 'affected' step: the jq -c result is cleaned before it is written.

Upstream ran these commands inside echo's arguments, so a failed command did not stop the step. To keep that, each one is captured with '|| true'.

The previous harden's security changes are all in place again: the pins and the 'Set vars' newline stripping. I did not repeat its other edits (removing blank lines, putting the AWS credentials if: on one line) because they have no security effect.

