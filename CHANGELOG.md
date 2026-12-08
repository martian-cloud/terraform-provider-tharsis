## Unreleased

### Added

- New resource `tharsis_workspace_role_binding`, which binds a role to a workspace by `workspace_id`
  and `role_name`. It can be imported by the workspace's ID or TRN. (#57)
- Import support for `tharsis_assigned_managed_identity`. An assignment has no identifier of its
  own in Tharsis, so it is imported using a composite ID of the form
  `<workspace_id>/<managed_identity_id>`. Both halves must be IDs; TRNs contain forward slashes
  and are rejected with an explanatory error. (#58)
- Import documentation for every importable resource. Each resource page now has an Import
  section with an `import` block example, showing the ID or TRN to use. Previously no resource
  page mentioned import at all. (#58)
- Usage examples and descriptive text on the resource, data source, and provider documentation
  pages. (#57)
- Acceptance test coverage for `tharsis_workspace_vcs_provider_link`, which had an `ImportState`
  implementation but no tests. The test links to an existing VCS provider whose OAuth
  authorization has been completed, supplied through environment variables, and is skipped
  when they are not set. (#58)
- Acceptance test coverage for importing by TRN, alongside the existing import by ID. (#58)
- New resource `tharsis_runner`, a group runner, with `name`, `description`, `group_id`, `tags`,
  `disabled` and `run_untagged_jobs`. It can be imported by its ID. (#59)
- New resource `tharsis_runner_service_account_assignment`, which assigns a service account to a
  runner by `runner_id` and `service_account_id`, letting the runner authenticate as it. It is
  imported using a composite ID of the form `<runner_id>/<service_account_id>`; both halves must
  be IDs. (#59)
- The `kubernetes_federated` managed identity type, with an `audience` attribute that must match the
  client ID of the cluster's OIDC identity provider configuration. (#59)
- `tharsis_apply_module` now has an optional `wait_timeout` attribute (default `1h`) that sets how
  long to wait for a run blocked on a policy gate. The provider never prompts for input, so a
  blocked run fails with an explanatory error once the timeout elapses. Changing only
  `wait_timeout` updates state without starting a run.

### Changed

- `tharsis_workspace_outputs` and `tharsis_workspace_outputs_json` read outputs with
  `GetCurrentWorkspaceOutputs`, which follows the workspace's output visibility setting and
  doesn't need view access to the workspace. Sensitive outputs whose values the server withholds
  are skipped with a warning.
- `last_updated` now records the last change made by Terraform instead of being refreshed on every
  read, which removes the drift it caused. After an import there is no earlier value, so it is set
  from the update time reported by Tharsis. (#57)
- Attributes that accept a group, workspace, or managed identity identifier now document that either
  an ID or a TRN may be given. (#57)
- Updated the `tharsis-api` client dependency from v0.95.0 to v0.106.0 and `grpc` from v1.80.0 to
  v1.83.1. `tharsis_apply_module` was adjusted to match the newer client's run status values. (#57)
- Importing a `tharsis_apply_module` now fails with an explanation rather than Terraform's generic
  unsupported-import message. The resource represents the act of applying a module to a workspace
  rather than a stored Tharsis resource, so there is nothing for an import to read back. (#58)
- Reference attributes (`group_id`, `parent_id`, `workspace_id`, `managed_identity_id`,
  `alias_source_id`, `vcs_provider_id`, and the IDs on the assignment resources) keep the form written
  in the configuration, an ID or a TRN. Switching between the two forms of the same object is an
  in-place update rather than a replacement; moving a reference to a different object still
  replaces the resource. (#59)
- `tharsis_workspace_vcs_provider_link`'s deprecated `workspace_path` is now computed, so it is
  filled in when the link is configured by `workspace_id`. (#59)
- `tharsis_apply_module` now follows runs through the shared `tharsis-api` run follower, and logs
  stage progress at debug level (log contents only at trace level).

### Fixed

- `tharsis_apply_module` was replaced, with a destroy run and a new apply run, when `workspace_id`
  switched between the ID and the TRN of the same workspace, or between `workspace_path` and
  `workspace_id`. That switch is now an in-place update that starts no run; moving to a different
  workspace still replaces the resource.
- Removing `description` or `tags` from a `tharsis_runner` configuration kept the old value in Tharsis.
  An unset `description` now means `""`, and unset `tags` an empty set; removing the tags replaces
  the runner, because the API can't clear tags through an update.
- A `tharsis_runner` with no tags and `run_untagged_jobs` not `true` now fails at plan with an
  explanation, instead of at apply with Tharsis's error. The `tags` and `run_untagged_jobs`
  descriptions say that one of them is required.
- Invalid `ascii_armor` on a `tharsis_gpg_key` now fails at plan, using the same rules Tharsis
  applies. Before, the error only showed at apply, and changing a working key to invalid text
  deleted the old key before the create failed, leaving the group without one.
- `tharsis_apply_module` errors for a failed plan or apply showed Terraform's colour codes (for
  example `[31m`), because Tharsis reports the job's coloured output. They are now removed.
- `tharsis_managed_identity_alias` was replaced when its source switched between
  `alias_source_path` and `alias_source_id` (or its TRN) of the same managed identity. That switch
  is now an in-place update; a different source still replaces the alias.
- Removing `verify_state_lineage` from a `tharsis_managed_identity_access_rule` configuration kept
  the old value in Tharsis. An unset `verify_state_lineage` now means `false`.
- A `tharsis_managed_identity` whose fields don't match its `type` (for example `azure_federated`
  without `azure_client_id`) now fails at plan. Before, the error only showed at apply, and changing
  the type of a working identity deleted it before the create failed.
- `tharsis_gpg_key` failed on create with "Provider produced inconsistent result after apply" against
  Tharsis v0.113.0 and later, which store a key re-armored. The configured armor is now kept, and
  re-armoring of the same key (for example after an import) is an in-place update rather than a
  replacement.
- Creating a `tharsis_managed_identity` without `description`, or a `tharsis_terraform_module` or
  `tharsis_terraform_provider` without `repository_url` or `private`, failed with "Provider produced
  inconsistent result after apply" and left the resource tainted, so the next apply replaced it.
  These attributes now default to `""` and `false`, the values Tharsis stores when they are not set,
  and removing one from the configuration clears it.
- `tharsis_assigned_managed_identity` was removed from state on every refresh, and re-created on every
  apply, when `managed_identity_id` was a TRN. (#59)
- `tharsis_workspace_vcs_provider_link` could not be created with `workspace_id`: every apply failed
  with "Provider produced inconsistent result after apply" for `workspace_path`. (#59)
- Opt-in acceptance tests for `tharsis_workspace_vcs_provider_link` against a GitLab stand-in
  (`internal/provider/testdata/fake_vcs`), run when `THARSIS_TEST_FAKE_VCS_URL` is set. (#59)

## 0.0.1 (Unreleased)

Initial release of the Tharsis Provider for Terraform.

Added two data sources for Tharsis Workspace Outputs:
    - `tharsis_workspace_outputs`
        * Currently this data source only supports outputs that are strings. Once terraform supports dynamic schemas we'll add all types.
    - `tharsis_workspace_outputs_json`
        * Supports all output types but all output values are JSON encoded and need to be decoded to access the values.
