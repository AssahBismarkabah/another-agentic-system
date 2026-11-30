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

The composition root still needs an owner-aware registry route for these records. Resolve
it only for the owner of the thread or an internal dispatch already authorized for that
owner. The general registry's role-based audiences do not express this binding. The
A2A driver must pin the JSON-RPC URL when reading each fresh card before sending the
service credential. Verify a live task through the composed orchestrator with the existing
provisioner enabled alongside dac-plane.

`cargo test -p orch-provisioner-dac-plane` runs the offline checks. The ignored Surface API
tests exercise the Rust client and native port against a disposable HTTPS deployment.
