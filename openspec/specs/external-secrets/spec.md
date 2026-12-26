# external-secrets Specification

## Purpose

Delivers application secrets from 1Password to Kubernetes Secrets, with limited access, bounded refresh time, visible failures and safe removal.

## Requirements

### Requirement: Secrets are delivered from 1Password

The cluster MUST create a Kubernetes Secret from each ExternalSecret that references an existing 1Password item field in the configured vault.

#### Scenario: Field exists

- **GIVEN** a 1Password item in the configured vault with a populated field
- **WHEN** an ExternalSecret that references that field is applied in an allowed namespace
- **THEN** the ExternalSecret reports Ready
- **AND** the target Secret exists with the requested key

#### Scenario: Field does not exist

- **GIVEN** an ExternalSecret that references a field missing from 1Password
- **WHEN** it is reconciled
- **THEN** the ExternalSecret reports not Ready

### Requirement: Store use is limited to named namespaces

The store MUST be usable only from namespaces that are explicitly listed in Git.

#### Scenario: Namespace not listed

- **GIVEN** a namespace that is not listed on the store
- **WHEN** an ExternalSecret in that namespace references the store
- **THEN** the ExternalSecret reports not Ready
- **AND** no target Secret is created

### Requirement: 1Password access is least privilege

The 1Password credential MUST have read-only access to one dedicated vault.

#### Scenario: Credential scope

- **GIVEN** the service account used by the cluster
- **WHEN** its access is reviewed in 1Password
- **THEN** it has read access to the dedicated vault
- **AND** it has no write access and no access to another vault

### Requirement: The 1Password credential is encrypted in Git

The 1Password credential MUST be stored in Git only in SOPS-encrypted form, and MUST NOT be stored in 1Password as the source used by the cluster.

#### Scenario: Cluster rebuild

- **GIVEN** a cluster re-created with `task bootstrap:talos` and `task bootstrap:apps`, with the age key available
- **WHEN** Flux reconciles the repository
- **THEN** the operator, store and credential Secret are created without a manual step or a change under `bootstrap/`

### Requirement: Changed values are refreshed

A value changed in 1Password MUST reach the target Secret within 6 hours while 1Password is reachable and syncing is healthy.

#### Scenario: Scheduled refresh

- **GIVEN** a synced ExternalSecret
- **WHEN** its value is changed in 1Password and 6 hours pass
- **THEN** the target Secret holds the new value

#### Scenario: On-demand refresh

- **GIVEN** a synced ExternalSecret
- **WHEN** its value is changed in 1Password and an administrator requests a sync
- **THEN** the target Secret is updated without waiting for the scheduled refresh

### Requirement: Synced Secrets survive provider failure

A synced Secret MUST NOT be deleted or emptied because 1Password is unreachable or the store is failing.

#### Scenario: 1Password unreachable

- **GIVEN** a synced Secret
- **WHEN** 1Password is unreachable at the next refresh
- **THEN** the Secret keeps its last synced data

### Requirement: Sync failures are alerted

An ExternalSecret that stays not Ready MUST raise an alert on the cluster's configured alert notification channel within 15 minutes, regardless of the status the store reports.

#### Scenario: Persistent failure

- **GIVEN** an ExternalSecret that is not Ready
- **WHEN** it stays not Ready for 15 minutes
- **THEN** an alert that names it has been delivered to the configured notification channel

#### Scenario: Recovery

- **GIVEN** an active alert for an ExternalSecret
- **WHEN** the ExternalSecret becomes Ready
- **THEN** the alert resolves

### Requirement: Credential rotation takes effect without a manual restart

A new 1Password credential applied through Git MUST be used by the operator without a manual restart.

#### Scenario: Token rotated

- **GIVEN** a running operator
- **WHEN** the credential Secret changes through Git
- **THEN** the operator restarts and uses the new credential
- **AND** syncing succeeds after the old credential has expired

### Requirement: Operator removal does not delete synced Secrets

Removing the operator's Helm release MUST NOT delete ExternalSecrets or the Secrets synced from them.

#### Scenario: Helm release removed

- **GIVEN** a synced Secret
- **WHEN** the operator's Helm release is removed
- **THEN** the ESO CRDs, the ExternalSecret and the Secret still exist

### Requirement: Operator has no dependency on cluster services it may feed

The operator MUST become ready without cert-manager, the ingress gateways or any Secret that it syncs.

#### Scenario: Fresh cluster

- **GIVEN** a cluster with networking, DNS and Flux running but without cert-manager ready
- **WHEN** Flux reconciles the operator
- **THEN** the operator becomes ready
