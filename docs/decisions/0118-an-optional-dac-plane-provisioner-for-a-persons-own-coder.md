---
sidebarTitle: "0118 · Optional dac-plane provisioner"
---

# ADR 0118 — An optional dac-plane provisioner for a person's own coder

- **Status:** proposed (2026-12-01), awaiting the upstream owner's decision.

## Context

[ADR 0007](0007-protocol-only-dependencies.md) keeps the orchestrator independent of agent hosts.
[ADR 0022](0022-platform-provisions-agents-system-discovers-them.md) names the platform as a source
of A2A agents. [PR #782](https://github.com/vymalo/another-agentic-system/pull/782) proposes dac-plane
as a second provider of a person's own coder. Its Surface API can create, suspend, resume and retire
an agent. The agent itself receives work at its A2A card URL.

## Decision

Permit a narrow exception to ADR 0007 for dac-plane provisioning. Keep the Surface API client in
its own adapter crate behind the `AgentProvisioner` port. The orchestrator binary includes this
adapter only when the `provisioner-dac-plane` Cargo feature is enabled. The feature is off by
default. An operator who builds with the feature chooses where to use it in their deployment's
configuration. The agent registry and dispatcher still use the standard A2A card and protocol.

Each deployment configures one dac-plane tenant and its own tenant-scoped service credential.
The same credential serves the deployment's dac-plane owners. The orchestrator is responsible
for isolation between those owners. It checks the thread owner, the recorded route's tenant and
backend, and the agent's billing account. If a recorded private route cannot be resolved, the
dispatch fails. The adapter derives the card and RPC URLs from its configured HTTPS gateway.

## Consequences

A deployment can enable dac-plane alongside the platform. Builds with the feature disabled
keep the existing provisioning options and direct A2A dispatch. Deployments that enable it take
on operation of the service credential and the tenant.

## Threat note

- The adapter handles the service bearer, owner routing and billing attribution. The code owner
  reviews this high-risk change.
- A person or a stale route could reach someone else's agent. Check the authenticated owner, tenant
  and billing account. A missing private endpoint ends that route.
- A card or redirect could send the service bearer to another origin. Require HTTPS, compare the
  advertised card and RPC URLs with the configured gateway and refuse redirects.
- A stale agent version can delay a write. Use the ETag and a bounded retry with a delay.
- The service bearer can act across the configured tenant. The operator restricts it to a dedicated
  tenant and rotates it outside the orchestrator.

## Options

| Option | Consequence |
|---|---|
| Allow the optional adapter (proposed) | This deployment can select dac-plane. Its host-specific management calls stay behind a tested port. |
| Replace ADR 0007 | A broader rule would apply to host dependencies beyond this integration. |
| Require an existing provisioning contract | dac-plane would need to implement the platform's contract or adopt a standard provisioning protocol before the orchestrator could use it. |

## Confirmation

Run `agent_provisioner_conformance!` for the dac-plane adapter in CI against a stand-in Surface API
and A2A gateway. Cover create, readiness, suspend, resume, retire, stale versions and refusal paths.
Verify that an owner's private route cannot fall back to the shared registry. Build the default
binary and the feature-enabled binary. Verify that a mixed deployment can provision a dac-plane
agent and send it an A2A task.
