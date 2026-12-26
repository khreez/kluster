# Design

## Context

See proposal.md for motivation and specs/external-secrets/spec.md for requirements. Facts below were checked against the ESO v2.15.0 source and chart, and the manifests in this repository. Items marked *inferred* were not tested.

- Kubernetes is v1.37.2. ESO 2.15 supports 1.37. ESO supports only its latest minor version.
- The provider caches its 1Password client by the store's `resourceVersion`. It does not notice a changed token.
- The provider's `Validate()` always returns Ready, so store status does not detect failures.
- Reading one key is one SDK `Resolve` call. `extract` and `find` make more. Errors are not cached.
- The chart renders its CRDs as templates, so a Helm uninstall deletes them unless they are annotated.
- ExternalSecrets carry a finalizer. The validating webhook also covers DELETE, with `failurePolicy: Fail`.
- Prometheus selects only ServiceMonitors labelled `release: kube-prometheus-stack`. In the pinned chart (93.9.0), `serviceMonitorSelector: {}` falls back to that label. PrometheusRules need the same label, set explicitly in this repository.
- No HA is assumed.

## Goals / Non-Goals

**Goals:**

- Every object except the 1Password vault, service account and token is declared in Git.
- A failing or removed ESO affects the freshness of secrets, not their presence.

**Non-Goals:**

- HA for ESO.
- Fixing or working around the SDK bug in code.
- Changing existing apps or their scrape configuration.

## Decisions

### Layout and ordering

```
 kubernetes/apps/external-secrets/
   namespace.yaml
   kustomization.yaml
   external-secrets/
     ks.yaml          3 Flux Kustomizations (smoke is temporary)
     app/             OCIRepository, HelmRelease, PrometheusRule
     store/           ClusterSecretStore, token (SOPS)
     smoke/           throwaway ExternalSecrets

 external-secrets --> external-secrets-store --> external-secrets-smoke
        (arrows: "is depended on by")
```

- Three Kustomizations are needed because the CRDs and webhook must exist before custom resources can be applied.
- The operator Kustomization sets `wait: true` and a `healthChecks` entry for its HelmRelease, as `kube-prometheus-stack` does. Without them it becomes Ready once the HelmRelease object is applied, before the chart is installed, and `dependsOn` no longer holds the store back until the CRDs and webhook are available.
- The operator Kustomization sets `targetNamespace: external-secrets`. The store and smoke Kustomizations do not: their namespaced objects set `metadata.namespace` explicitly, the `ClusterSecretStore` is cluster-scoped, and the smoke ExternalSecrets span two namespaces.
- The namespace kustomization omits `components/sops`, and the Kustomizations omit `postBuild`. Nothing here uses `SECRET_DOMAIN`, so `cluster-secrets` is not copied into this namespace. Decryption still works, because `cluster-apps` adds it to every child Kustomization.
- No `bootstrap/` change is needed. `bootstrap-apps.sh` creates namespaces from the directory names.

*Alternative:* one Kustomization, with CRDs added to `bootstrap/helmfile.d/00-crds.yaml`. Rejected: another version to keep in step, and it does not cover webhook readiness.

### Helm values

- Chart `oci://ghcr.io/external-secrets/charts/external-secrets`, tag `2.15.0`, following the repository's OCIRepository pattern. Confirmed at implementation (2026-11-29): 2.15.0 is the latest release, its support table lists Kubernetes 1.37, its notes contain no 1Password SDK change, and the tag resolves in the OCI registry.
- `crds.annotations: helm.sh/resource-policy: keep`. Without it, an uninstall deletes the ExternalSecret CRD, then every ExternalSecret, then every Secret they own.
- `certController` stays enabled, so there is no dependency on cert-manager.
- `serviceMonitor.enabled: true` with `additionalLabels: release: kube-prometheus-stack`.
- `deploymentAnnotations: secret.reloader.stakater.com/reload: onepassword-token`.
- Controller memory limit 512Mi as a starting point. One report showed about 207Mi normally and 440Mi while failing.
- Single replicas.

### Store

One `ClusterSecretStore` named `onepassword`:

- Provider `onepasswordSDK`, dedicated vault, token from Secret `onepassword-token`, key `token`, in namespace `external-secrets`.
- `conditions.namespaces: [external-secrets]`. Phase 2 adds each namespace when it needs it.
- No provider cache. It is experimental and little help with a 6-hour refresh.

*Alternative:* a `SecretStore` per namespace. Rejected: it copies the token into every namespace.

### ExternalSecret conventions

- `refreshInterval: 6h`, explicit `data[].remoteRef.key` as `<item>/<field>`, no `dataFrom`.
- `creationPolicy: Owner` and `deletionPolicy: Retain`, which are the defaults.
- Phase 2 uses new Secret names. With `Owner`, ESO adopts an existing Secret that has no controller. Reverting could then delete that Secret until the next Flux reconcile (*inferred*). New names avoid this.
- Urgent rotations: change an annotation on the ExternalSecret to request a sync. This is a transient action and not a state to keep.

### Alerting

PrometheusRule labelled `release: kube-prometheus-stack`:

- `externalsecret_status_condition{condition="Ready",status="False"} == 1` for 10 minutes, severity `warning`. Ten minutes plus scrape and grouping delay stays inside the required 15.
- The existing Discord AlertmanagerConfig has no matchers, so no routing change is needed.

The alert is built on ExternalSecret status because store status is always Ready. If the controller itself is down its metrics disappear, so that case relies on the stack's default rules for unavailable targets and Deployments. The tasks verify this.

### Provider: 1Password SDK

Chosen by the user. external-secrets#6941 and 1Password/onepassword-sdk-go#288 were open when this was written: a DNS or network failure can leave the SDK failing until the pod restarts. v2.15.0 pins the affected SDK v0.4.1, which was the latest release. The bug delays updates but leaves Secrets in place, so it is accepted with the alert and a documented restart.

*Alternative:* 1Password Connect. It avoids this SDK but adds a service and its own credentials. Not evaluated in depth. Reconsider it if the bug recurs often.

## Blast Radius

- **Phase 1:** no existing workload uses ESO, so a failure affects only the `external-secrets` namespace.
- **Webhook:** limited to `SecretStore`, `ClusterSecretStore` and `ExternalSecret`. While it is down, changes to those fail, and other resources are unaffected.
- **RBAC:** the controller can read and write Secrets cluster-wide. A compromised controller exposes all of them, not only the synced ones.
- **1Password:** exhausting the 1,000 requests per day blocks every service account on the family account. People's normal use is not documented as affected.

## Verification

- CI: flux-local passes on the pull request.
- The smoke ExternalSecret becomes Ready from a namespace on the list. One in `default` is refused and raises the Discord alert.
- A changed value arrives through an on-demand sync.
- A rotated token works after the old one expires, with no manual restart.
- CRDs carry the keep annotation.
- API use is measured with `op service-account ratelimit` and `externalsecret_provider_api_calls_count`. Deferred to phase 2.

Checks use Secret metadata (existence, key names, `resourceVersion`). None reads a Secret value. The smoke item holds a dummy value.

### Scenario coverage

| Scenario | Evidence |
|---|---|
| Field exists, Field does not exist, Namespace not listed | Task 4.2 |
| Credential scope | Task 1.2 |
| Scheduled refresh | Task 4.6, partial: the refresh ran, but no changed value was delivered by it |
| On-demand refresh | Task 4.5 |
| 1Password unreachable | Task 5.1, partial: tested with a revoked token, not an outage |
| Persistent failure | Task 4.3 |
| Recovery | Tasks 4.4 and 5.2 |
| Token rotated | Task 5.2 |
| Helm release removed | Rendering only (task 2.3); a live test would be destructive |
| Cluster rebuild | Review only; a live test would be destructive |
| Fresh cluster | Rendering and review only (task 2.3) |

The user accepted the two partial results on 2026-12-26.

## Risks / Trade-offs

- [SDK stops working after a DNS failure] → Alert within 15 minutes. Restart the controller. Secrets remain in place.
- [Failing ExternalSecrets use up the daily quota] → Retries ran at about 8.5 per hour each in one report, so five could reach 1,000 per day (*estimate*). The alert fires early. Fix or revert the ExternalSecret promptly.
- [A lookup costs more than one request] → Not measured in phase 1: the user deferred it to phase 2 on 2026-12-26. Phase 2 must measure requests per lookup with its first migrated key, before migrating more. Phase 2's projected use must stay below 250 requests per day, a quarter of the account limit, leaving room for retries and other use on the account. At one request per lookup and a 6-hour refresh, that covers about 60 keys.
- [Token expires before rotation] → The alert fires within 15 minutes and Secrets stay in place. Rotate as in tasks 5.1 and 5.2.
- [1Password is down during a rebuild] → Secrets cannot be created until it returns. Running clusters are unaffected.
- [age key is lost] → SOPS remains necessary. The user keeps an offline backup of `age.key` outside 1Password.
- [Kubernetes and ESO upgrades are coupled] → Check the ESO support table before upgrading Kubernetes.
- [Alpha provider changes its API] → Read the release notes before merging Renovate updates.

## Migration Plan

1. The user creates the vault, service account, smoke item and encrypted token.
2. Add the operator, then the store, then the smoke ExternalSecrets, each verified before the next.
3. Run the verification above, then remove the smoke resources.

### Rollback

All steps are Git reverts, applied by Flux, in this order. Wait for each to finish:

1. Remove the smoke Kustomization. This must come first: ExternalSecrets have a finalizer, and their deletion is validated by the webhook, so both need a running operator.
2. Remove the store Kustomization.
3. Remove the operator Kustomization. The CRDs remain by design.
4. Optional: with the user's explicit approval, delete the remaining CRDs by hand, after confirming that no ExternalSecrets exist. Deleting them earlier deletes synced Secrets.
5. The user revokes the service account.

Removing all three at once can leave an ExternalSecret stuck in deletion.

A bad operator upgrade is rolled back by reverting the chart tag. Synced Secrets are unaffected meanwhile.
