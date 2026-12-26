# Proposal

## Why

Application secrets live in Git as SOPS files, so rotating one means re-encrypting, committing and pushing. Adding External Secrets Operator (ESO) with 1Password as the source gives application secrets one place to be stored and updated. This change installs and proves the mechanism (phase 1) before any existing secret moves (phase 2).

## What Changes

- Install ESO through Flux in a new `external-secrets` namespace.
- Add one `ClusterSecretStore` using the 1Password SDK provider, limited to a dedicated vault and to named namespaces.
- Add the 1Password service account token as a SOPS-encrypted Secret. SOPS stays for pre-cluster and bootstrap secrets.
- Restart ESO automatically when that token changes.
- Alert through the existing alert notification route when an ExternalSecret is not Ready.
- Keep ESO's CRDs when the Helm release is removed, so that removal does not delete synced Secrets.
- Prove the path with throwaway ExternalSecrets, then remove them.
- Document the two secret mechanisms in `AGENTS.md`.

No service is exposed on the LAN or publicly.

### Out of scope

- Migrating any existing SOPS secret. That is phase 2, a separate change.
- Moving `talsecret`, `sops-age`, `cluster-secrets` or the 1Password token out of SOPS. They stay in SOPS after phase 2 as well.
- Writing to 1Password (`PushSecret`), secret generators, and automatic rotation at upstream services.
- 1Password Connect.
- Grafana dashboards for ESO.

## Capabilities

### New Capabilities

- `external-secrets`: delivery of application secrets from 1Password to Kubernetes Secrets, including access limits, refresh, failure behavior, alerting and credential rotation.

### Modified Capabilities

None.

## Impact

- **Repository:** new `kubernetes/apps/external-secrets/`; `AGENTS.md`. Existing apps, `bootstrap/` and `talos/` are unchanged.
- **Cluster:** three new single-replica Deployments (controller, webhook, cert controller), ESO CRDs, and a validating webhook that covers ESO resources only.
- **External dependency:** syncing needs 1Password to be reachable. This runs against the goal of less cloud dependency and is accepted in exchange for a single source of truth. Synced Secrets stay in the cluster during an outage.
- **1Password:** needs a dedicated vault and a read-only service account. The Families plan allows 1,000 requests per day across the account.
- **Privacy:** the repository is public, so vault, item and field names become visible. Values do not.
- **Maturity:** ESO lists the 1Password SDK provider as alpha. An open bug can stop syncing until the ESO pod restarts (external-secrets#6941).
