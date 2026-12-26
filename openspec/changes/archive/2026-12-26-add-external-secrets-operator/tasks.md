# Tasks

Each task takes 2 hours or less, excluding waiting time. Tasks marked **(user)** involve credentials, 1Password or the live cluster. The user makes every commit and push, between groups. No check may print a Secret value. No Talos node changes are needed.

## 1. 1Password preparation

- [x] 1.1 **(user)** Create a dedicated vault, and a smoke item in it with one text field holding a dummy value. Validate: the vault contains only that item, and the vault, item and field names are acceptable in a public repository.
- [x] 1.2 **(user)** Create the service account with 1Password CLI 2.18.0 or later, signed in as an owner or administrator. Use the CLI because the web wizard documents no expiry option.
  1. Confirm that the dedicated vault is not Personal, Private, Employee or the default Shared vault, which cannot be granted.
  2. Run `op service-account create "<name>" --vault "<dedicated-vault>:read_items" --expires-in 90d`. The CLI refuses an expiry of more than 90. Do not pass `--can-create-vaults`, `write_items` or `share_items`, and grant no other vault.
  3. The token (prefix `ops_`) is printed only once. Paste it into a new Password item in a vault other than the dedicated one, then clear the terminal scrollback. Never put it in a file, a chat or a command line.
  4. Create a calendar reminder 4 weeks before the expiry date. 1Password documents no expiry reminder.

  Validate: under Developer > Service accounts, 1Password shows read access to the dedicated vault and nothing else, plus the token's expiry date; the reminder exists; the token copy is in a different vault. Access cannot be edited later, so revoke and recreate the account if it is wrong. If the command is refused, for example because the plan doesn't support service accounts or the expiry is too long, stop and update `design.md`.
- [x] 1.3 **(user)** Record the starting API use with `op service-account ratelimit`, using the new token in a way that keeps it out of shell history. Validate: the command reports the token and account limits, and the account limit matches the expected 1,000 per day.
- [x] 1.4 **(user)** Confirm that an offline backup of `age.key` exists outside 1Password. Validate: the user states that it exists; its content is not inspected by an agent.

## 2. Operator

- [x] 2.1 Check the current ESO release and its notes, and confirm that its support table covers the version in `talos/talenv.yaml`. Validate: the chosen chart tag is recorded in `design.md`, and its tag resolves in the OCI registry.
- [x] 2.2 Add `kubernetes/apps/external-secrets/` with `namespace.yaml` (prune disabled, as in the other namespaces), `kustomization.yaml` without `components/sops`, and `external-secrets/ks.yaml` containing only the operator Kustomization, with `targetNamespace: external-secrets`, `wait: true`, a `healthChecks` entry for the `external-secrets` HelmRelease, a `timeout`, and no `postBuild`. Validate: `kustomize build kubernetes/apps/external-secrets` succeeds, shows no `cluster-secrets` resource, and the rendered operator Kustomization has `targetNamespace: external-secrets`, `wait: true`, the HelmRelease health check, `path: ./kubernetes/apps/external-secrets/external-secrets/app` and no `postBuild`.
- [x] 2.3 Add `external-secrets/app/` with the OCIRepository and HelmRelease, using the values in design.md. Validate: `helm template` with those values renders every ESO CRD with `helm.sh/resource-policy: keep`, the Reloader annotation on the controller Deployment, the `release: kube-prometheus-stack` label on the ServiceMonitor, and no cert-manager resource.
- [x] 2.4 Add the PrometheusRule to `app/`. Validate: `kustomize build` succeeds, the rule carries the `release: kube-prometheus-stack` label, and `promtool check rules` (or an equivalent parser) accepts the rule's groups.
- [x] 2.5 **(user)** Open a pull request and merge it once flux-local passes. Validate: the `external-secrets` Kustomization and HelmRelease are Ready, all three Deployments are available, and the ESO targets are up in Prometheus.
- [x] 2.6 **(user)** Confirm that alerting covers a missing controller, which the ESO rule cannot detect. Validate: the loaded Prometheus rules include default alerts for unavailable targets and for Deployment replica mismatch. If not, stop and update design.md.

## 3. Store

- [x] 3.1 Add `external-secrets/store/` with the `ClusterSecretStore` (`conditions.namespaces: [external-secrets]`), and the `external-secrets-store` Kustomization with `dependsOn: external-secrets` and no `targetNamespace`. Validate: the rendered `ClusterSecretStore` has no `metadata.namespace`, and the ClusterSecretStore passes a schema check against the CRD from the chart.
- [x] 3.2 **(user)** Create the encrypted token Secret, in the same branch as 3.1.
  1. From the repository root, using the relative path so that the `kubernetes/` rule in `.sops.yaml` matches, run `sops edit kubernetes/apps/external-secrets/external-secrets/store/secret.sops.yaml`. For a new file sops opens example content in `$EDITOR`. A GUI editor must block, for example `code --wait`. sops keeps the plaintext in a temporary directory outside the repository and encrypts it when the editor closes.
  2. Replace all the example content with:
     ```yaml
     apiVersion: v1
     kind: Secret
     metadata:
       name: onepassword-token
       namespace: external-secrets
     type: Opaque
     stringData:
       token: <paste from the 1Password recovery item>
     ```
     Copy the token from the item created in 1.2. Never type it or pass it on a command line. Save and close the editor. If sops reports an error, the file is not written; fix it and run the command again.
  3. Add `./secret.sops.yaml` to `resources` in `store/kustomization.yaml`.
  4. Check the file without decrypting it: `sops filestatus <path>` prints `{"encrypted":true}`; `yq '.metadata' <path>` shows name `onepassword-token` and namespace `external-secrets` in plaintext; `yq '.stringData.token' <path>` starts with `ENC[AES256_GCM`.
  5. After committing and before pushing: `git log -p origin/main..HEAD | grep -c 'ops_'` prints `0`, and `git status --short --ignored kubernetes/apps/external-secrets/` lists no swap, backup or `*.decrypted~*` file.

  Validate: every check in steps 4 and 5 passes, and `kustomize build kubernetes/apps/external-secrets/external-secrets/store` lists the Secret with its value still encrypted. No agent reads or decrypts the file.
- [x] 3.3 **(user)** Push the branch, open a pull request and merge it once flux-local passes. Then run `task reconcile`, or wait for the next sync.
  1. `flux -n external-secrets get ks` shows `external-secrets` and `external-secrets-store` Ready. If the store Kustomization fails with a decryption error, run `kubectl -n external-secrets describe kustomization external-secrets-store`, then stop and fix the file. Do not apply the Secret by hand: the rebuild scenario requires Git alone to be enough.
  2. `kubectl get clustersecretstore onepassword` shows that the store exists.
  3. `kubectl -n external-secrets describe secret onepassword-token` shows key `token` with a non-zero byte size. `describe` shows sizes, not values. Do not use `-o yaml`, `-o json` or a `jsonpath` on `.data`.

  Validate: steps 1 to 3 pass. A Ready store does not prove that the token works, because the provider always reports Ready; group 4 tests it.

## 4. Smoke test

- [x] 4.1 Add `external-secrets/smoke/` with `smoke-allowed` (namespace `external-secrets`), `smoke-missing` (namespace `external-secrets`, referencing a field that does not exist in the smoke item) and `smoke-denied` (namespace `default`), and the `external-secrets-smoke` Kustomization with `dependsOn: external-secrets-store`, `wait: false` and no `targetNamespace`. Validate: `kustomize build` shows each ExternalSecret in its own namespace.
- [x] 4.2 **(user)** Merge the change. Validate: `smoke-allowed` is Ready and its Secret has the expected key name; `smoke-missing` and `smoke-denied` are not Ready and have no Secret.
- [x] 4.3 **(user)** Wait for the alert. Validate: a Discord alert that names `smoke-denied` arrives within 15 minutes.
- [x] 4.4 **(user)** Remove `smoke-missing` and `smoke-denied` through Git, promptly, since failing ExternalSecrets retry against the daily request limit. Validate: both ExternalSecrets are gone and their alerts resolve in Discord.
- [x] 4.5 **(user)** Change the dummy value in 1Password and request a sync by changing an annotation on `smoke-allowed`. Validate: the Secret's `resourceVersion` changes and the ExternalSecret stays Ready.
- [x] 4.6 **(user)** Leave `smoke-allowed` untouched for at least 6 hours. Validate: its `status.refreshTime` advances without a requested sync.

## 5. Failure and rotation

- [x] 5.1 **(user)** Rotate the service account token with the old one expiring immediately, then request a sync before updating Git. Validate: `smoke-allowed` becomes not Ready, its Secret still exists with the same `resourceVersion`, and the Discord alert fires.
- [x] 5.2 **(user)** Update `store/secret.sops.yaml` with the new token and merge it. Validate: the controller Pod is replaced with no manual restart, `smoke-allowed` becomes Ready, and the alert resolves.
- [x] 5.3 **(user)** Measure API use over one day with `op service-account ratelimit` and `externalsecret_provider_api_calls_count`. Validate: requests per lookup and the projected daily use for phase 2 are recorded in `design.md`, and the projection is below 250 per day. **Deferred to phase 2 by the user on 2026-12-26; not measured here.**

## 6. Cleanup and documentation

- [x] 6.1 **(user)** Remove `external-secrets/smoke/` and its Kustomization through Git while the operator is running. Validate: the ExternalSecret and its Secret are gone, nothing is stuck in deletion, and the operator and store are still Ready.
- [x] 6.2 Update `AGENTS.md`: which secrets use SOPS and which use ESO, the ExternalSecret conventions, the on-demand sync, the controller restart for external-secrets#6941, the removal order, and why the `external-secrets` namespace omits `components/sops` and `postBuild` (both must be added back if anything there needs `cluster-secrets` variables). Validate: each documented command was run during groups 4 to 6 or is marked as untested.
- [x] 6.3 Check the result against the spec. Validate: each scenario is mapped to a completed task, or listed as verified only by rendering or review. Operator removal and the cluster rebuild are in the second group, because testing them live would be destructive. `openspec validate add-external-secrets-operator --strict` passes.

## Workflow follow-up

- Archive this change after the user accepts the result.
- Propose phase 2 as a separate change. It must include the API use measurement deferred from 5.3, done with the first migrated key and before migrating more.
