# Tasks

Each task takes 2 hours or less, excluding waiting time. Tasks marked **(user)** involve credentials, 1Password or the live cluster. The user makes every commit and push, between groups. No check may print a Secret value. No Talos node changes are needed.

## 1. 1Password preparation

- [ ] 1.1 **(user)** Create a dedicated vault, and a smoke item in it with one text field holding a dummy value. Validate: the vault contains only that item, and the vault, item and field names are acceptable in a public repository.
- [ ] 1.2 **(user)** Create a service account with read-only access to that vault only, and a long token expiry, with a reminder set to rotate the token before it expires. Save the token, which is shown only once, as a recovery copy in a different vault from the dedicated one, and never in plaintext on disk. Validate: 1Password shows read access to that vault and no other access, the token's expiry date is shown, the rotation reminder exists, and the token copy is in a different vault. Service account access cannot be edited later, so recreate it if it is wrong.
- [ ] 1.3 **(user)** Record the starting API use with `op service-account ratelimit`, using the new token in a way that keeps it out of shell history. Validate: the command reports the token and account limits, and the account limit matches the expected 1,000 per day.
- [ ] 1.4 **(user)** Confirm that an offline backup of `age.key` exists outside 1Password. Validate: the user states that it exists; its content is not inspected by an agent.

## 2. Operator

- [x] 2.1 Check the current ESO release and its notes, and confirm that its support table covers the version in `talos/talenv.yaml`. Validate: the chosen chart tag is recorded in `design.md`, and its tag resolves in the OCI registry.
- [x] 2.2 Add `kubernetes/apps/external-secrets/` with `namespace.yaml` (prune disabled, as in the other namespaces), `kustomization.yaml` without `components/sops`, and `external-secrets/ks.yaml` containing only the operator Kustomization, with `targetNamespace: external-secrets`, `wait: true`, a `healthChecks` entry for the `external-secrets` HelmRelease, a `timeout`, and no `postBuild`. Validate: `kustomize build kubernetes/apps/external-secrets` succeeds, shows no `cluster-secrets` resource, and the rendered operator Kustomization has `targetNamespace: external-secrets`, `wait: true`, the HelmRelease health check, `path: ./kubernetes/apps/external-secrets/external-secrets/app` and no `postBuild`.
- [x] 2.3 Add `external-secrets/app/` with the OCIRepository and HelmRelease, using the values in design.md. Validate: `helm template` with those values renders every ESO CRD with `helm.sh/resource-policy: keep`, the Reloader annotation on the controller Deployment, the `release: kube-prometheus-stack` label on the ServiceMonitor, and no cert-manager resource.
- [x] 2.4 Add the PrometheusRule to `app/`. Validate: `kustomize build` succeeds, the rule carries the `release: kube-prometheus-stack` label, and `promtool check rules` (or an equivalent parser) accepts the rule's groups.
- [ ] 2.5 **(user)** Open a pull request and merge it once flux-local passes. Validate: the `external-secrets` Kustomization and HelmRelease are Ready, all three Deployments are available, and the ESO targets are up in Prometheus.
- [ ] 2.6 **(user)** Confirm that alerting covers a missing controller, which the ESO rule cannot detect. Validate: the loaded Prometheus rules include default alerts for unavailable targets and for Deployment replica mismatch. If not, stop and update design.md.

## 3. Store

- [ ] 3.1 Add `external-secrets/store/` with the `ClusterSecretStore` (`conditions.namespaces: [external-secrets]`), and the `external-secrets-store` Kustomization with `dependsOn: external-secrets` and no `targetNamespace`. Validate: the rendered `ClusterSecretStore` has no `metadata.namespace`, and the ClusterSecretStore passes a schema check against the CRD from the chart.
- [ ] 3.2 **(user)** Create `store/secret.sops.yaml` with `sops edit <path>`, so that the file is written encrypted and no plaintext copy exists in the repository. It holds Secret `onepassword-token` with explicit `metadata.namespace: external-secrets` and key `token`. List it in the store `kustomization.yaml`. Validate: the user confirms that the file is encrypted and its namespace is `external-secrets`, no plaintext or editor backup copy exists in the repository, and `git log -p` shows no plaintext token before pushing.
- [ ] 3.3 **(user)** Merge the change. Validate: `external-secrets-store` is Ready and the Secret `onepassword-token` exists (metadata only). A Ready store does not prove that the token works; group 4 does.

## 4. Smoke test

- [ ] 4.1 Add `external-secrets/smoke/` with `smoke-allowed` (namespace `external-secrets`), `smoke-missing` (namespace `external-secrets`, referencing a field that does not exist in the smoke item) and `smoke-denied` (namespace `default`), and the `external-secrets-smoke` Kustomization with `dependsOn: external-secrets-store`, `wait: false` and no `targetNamespace`. Validate: `kustomize build` shows each ExternalSecret in its own namespace.
- [ ] 4.2 **(user)** Merge the change. Validate: `smoke-allowed` is Ready and its Secret has the expected key name; `smoke-missing` and `smoke-denied` are not Ready and have no Secret.
- [ ] 4.3 **(user)** Wait for the alert. Validate: a Discord alert that names `smoke-denied` arrives within 15 minutes.
- [ ] 4.4 **(user)** Remove `smoke-missing` and `smoke-denied` through Git, promptly, since failing ExternalSecrets retry against the daily request limit. Validate: both ExternalSecrets are gone and their alerts resolve in Discord.
- [ ] 4.5 **(user)** Change the dummy value in 1Password and request a sync by changing an annotation on `smoke-allowed`. Validate: the Secret's `resourceVersion` changes and the ExternalSecret stays Ready.
- [ ] 4.6 **(user)** Leave `smoke-allowed` untouched for at least 6 hours. Validate: its `status.refreshTime` advances without a requested sync.

## 5. Failure and rotation

- [ ] 5.1 **(user)** Rotate the service account token with the old one expiring immediately, then request a sync before updating Git. Validate: `smoke-allowed` becomes not Ready, its Secret still exists with the same `resourceVersion`, and the Discord alert fires.
- [ ] 5.2 **(user)** Update `store/secret.sops.yaml` with the new token and merge it. Validate: the controller Pod is replaced with no manual restart, `smoke-allowed` becomes Ready, and the alert resolves.
- [ ] 5.3 **(user)** Measure API use over one day with `op service-account ratelimit` and `externalsecret_provider_api_calls_count`. Validate: requests per lookup and the projected daily use for phase 2 are recorded in `design.md`, and the projection is below 250 per day.

## 6. Cleanup and documentation

- [ ] 6.1 **(user)** Remove `external-secrets/smoke/` and its Kustomization through Git while the operator is running. Validate: the ExternalSecret and its Secret are gone, nothing is stuck in deletion, and the operator and store are still Ready.
- [ ] 6.2 Update `AGENTS.md`: which secrets use SOPS and which use ESO, the ExternalSecret conventions, the on-demand sync, the controller restart for external-secrets#6941, the removal order, and why the `external-secrets` namespace omits `components/sops` and `postBuild` (both must be added back if anything there needs `cluster-secrets` variables). Validate: each documented command was run during groups 4 to 6 or is marked as untested.
- [ ] 6.3 Check the result against the spec. Validate: each scenario is mapped to a completed task, or listed as verified only by rendering or review. Operator removal and the cluster rebuild are in the second group, because testing them live would be destructive. `openspec validate add-external-secrets-operator --strict` passes.

## Workflow follow-up

- Archive this change after the user accepts the result.
- Propose phase 2 as a separate change.
