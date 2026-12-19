# Pull Request Workflow Overview

`handle_pr.yml` is the only workflow in this directory triggered directly by a pull request. It handles `opened`, `reopened`, `synchronize`, `edited` and `ready_for_review` events, then coordinates three reusable workflows in order:

```text
handle_pr
  ├─ new_pr       (opened only)
  ├─ preprocess_pr (skipped on reopened)
  └─ validate_pr  (runs after preprocessing, including when preprocessing is skipped or fails)
```

All other workflows in this directory are reusable workflows, called by `handle_pr` or by one of its coordinators. Job dependencies enforce ordering where needed; the `new_pr` actions and validation checks run independently.

## `new_pr`

[`new_pr.yml`](new_pr.yml) handles actions specific to newly opened pull requests. `handle_pr` calls it only for `opened` events. Its three child workflows run concurrently:

### [`new_pr_make_draft.yml`](new_pr_make_draft.yml)

Converts a newly opened PR to draft if it is not already a draft.

### [`new_pr_clean_body.yml`](new_pr_clean_body.yml)

Removes any text before the `### Purpose` heading in the PR body.

### [`new_pr_welcome_comment.yml`](new_pr_welcome_comment.yml)

Posts the welcome comment with submission guidance and links to places to get help.

## `preprocess_pr`

[`preprocess_pr.yml`](preprocess_pr.yml) prepares the PR base and body before validation. Its jobs run in order, and later stages continue after earlier jobs fail or are skipped. The coordinator is skipped for `reopened` events.

### [`preprocess_pr_retarget_base.yml`](preprocess_pr_retarget_base.yml)

On `opened` and `edited` events, reads `start-branch` from the `.assignment` file in the PR head and retargets the PR base when needed.

### [`preprocess_pr_normalize_checkboxes.yml`](preprocess_pr_normalize_checkboxes.yml)

On `opened` and `edited` events, normalizes malformed checked boxes such as `[ x ]` to `[x]`.

### [`preprocess_pr_strip_info.yml`](preprocess_pr_strip_info.yml)

On `opened` and `edited` events, removes informational placeholder lines from sections that contain user content.

### [`preprocess_pr_add_licensing_certification.yml`](preprocess_pr_add_licensing_certification.yml)

On `opened` and `edited` events, ensures the PR body has exactly one Licensing Certification section matching the PR template and removes DCO-attestation checkboxes from elsewhere in the body. It preserves a checked box only when the attestation text is unchanged, and places the section immediately before Attributions when present or at the end of the body otherwise.

### [`preprocess_pr_sync_trailers.yml`](preprocess_pr_sync_trailers.yml)

On `opened` and `synchronize` events, collects `Assisted-by` and `Generated-by` trailers from commits and updates the Attributions section. It preserves other PR-body sections, keeps Licensing Certification immediately above Attributions, and places Attributions at the end.

`Generated-by` entries are kept only when every commit has a `Generated-by` trailer, no commit has an `Assisted-by` trailer, and there are no other `Assisted-by` entries already in Attributions. Otherwise, they are converted to `Assisted-by`. This avoids implying that an entire PR (or its eventual squash commit) was AI-generated when only some of its work was generated.

## `validate_pr`

[`validate_pr.yml`](validate_pr.yml) runs after the preprocessing workflow. It runs the four independent checks below, then collects their results. Each failed check is marked as failed and reported individually; if any check fails, the finalizer converts the PR to draft. The finalizer itself succeeds when its reporting and draft-conversion steps succeed.

### [`validate_pr_purpose.yml`](validate_pr_purpose.yml)

Checks that the Purpose section contains non-placeholder text.

### [`validate_pr_related_issue.yml`](validate_pr_related_issue.yml)

Reads the expected issue number from `.assignment` on the PR base and checks that the Related Issue section contains a matching GitHub closing reference.

### [`validate_pr_dco.yml`](validate_pr_dco.yml)

Checks that the DCO attestation checkbox in the Licensing Certification section is checked.

### [`validate_pr_no_empty_sections.yml`](validate_pr_no_empty_sections.yml)

Checks that every section defined by a third-level heading contains non-whitespace content.
