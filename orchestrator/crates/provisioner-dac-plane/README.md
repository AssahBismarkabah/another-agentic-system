# dac-plane provisioning

This crate implements the orchestrator's `AgentProvisioner` port over dac-plane's public
Surface API. It is intended for a dedicated tenant with one scoped service principal.
The port receives the existing orchestrator owner key and kind and uses their standard
`<kind>-<owner>` name. The Surface API's name uniqueness and command keys converge on one
record across concurrent requests. The latest retired record determines the next creation key,
so a retired record can be replaced without replaying its original creation.

The creator's billing account must match on writes that receive an account. It is fixed at
creation and is never used as a route identifier or placed in diagnostics. dac-plane stores
the account. Billing and spending policy belong to the deployment. The orchestrator's
credential source supplies the scoped service bearer, which the client sends to the configured
Surface API and the A2A readiness probe's exact card and RPC URLs.

An agent is ready after an authenticated A2A read succeeds on that exact route. Suspension
reuses the record on resume and stops admission of new work. Deletion retires the record.
There is no process-local index to rebuild after a restart.

The dispatcher resolves private endpoints using the stored thread owner and agent kind.
The provisioner checks the stored billing account and derives the card and JSON-RPC URLs
from the configured A2A origin, tenant and record. These endpoints stay outside the
shared registry. The A2A client verifies the exact JSON-RPC URL in each fresh card and
disables redirects for pinned endpoints. Other provisioners can keep using registry routes.

The binary still needs deployment configuration that selects a backend for each owner
served by the provisioned agent kind. That selection must stay stable across the API
and workers. Verify a task through the deployed orchestrator with both backends enabled.

`cargo test -p orch-provisioner-dac-plane` runs the offline checks. The ignored Surface API
tests exercise the Rust client and native port against a disposable HTTPS deployment.
