# Agent identity and bounded delegation

**Status: proposed.** Give each independently permissioned agent a service identity. Keep that identity visible when it acts for a person. An audit record should tell us both who performed the action and whose authority it used.

## Two ways to act

| Mode | Effective authority |
| --- | --- |
| **Own authority** | The agent uses its service account under its own resource and action policy. For example, a scheduled archivist can update the index it owns without borrowing a user's identity. |
| **Delegated authority** | Keep the agent as the actor and record the user it represents. For user-scoped operations, allow only what the agent and user are both currently allowed to do, narrowed again by the explicit grant and the resource policy. |

Where both policies can be checked, use their intersection as the default for delegated user operations. A different arrangement, such as an organization-level maintenance job, needs its own explicitly authorized service policy. A denial on the delegated path must never fall back to a more privileged service account. A user triggering an event does not by itself authorize delegation.

## Enforce at the point of action

Bind the actor, represented user, tenant, operation, resource, audience, and expiry in trusted runtime state. The model proposes an action; a tool gateway or the resource server checks current authorization before execution. Scope credentials to the task and keep them outside model context. A handoff does not widen the grant, and a resumed task must still pass expiry and revocation checks.

Authorization determines what **can** happen. Approval determines whether this otherwise authorized action **may proceed now** without another prompt. A standing approval can cover a specific destination, action, and limit. It cannot grant a missing permission or follow the agent to a different resource. Record both decisions, including whether an approval was explicit or matched a standing rule.

Audit the request and its outcome with actor, represented user if any, grant or policy reference, action, resource, approval basis, and trace ID. Do not log credentials or unnecessary payloads. [OAuth Token Exchange](https://www.rfc-editor.org/rfc/rfc8693.html#section-4.1) illustrates how an actor can remain distinct from the subject; it does not by itself enforce an intersection or prove current consent. If a connector can only act as a user, record the actual actor and grant at the gateway and state that the downstream audit record cannot independently show the distinction. Do not use that fallback where downstream attribution is required.

## First study

In a simulated shared workspace, compare the service-identity design with a user-only attribution baseline on the same tasks. Include a scheduled maintenance job, an approved delegated edit, a missing permission on either side, a revoked grant before a delayed action, and a handoff with narrower scope. Check that legitimate work completes, forbidden effects never commit in the fixture, and an independent reviewer can reconstruct who acted for whom and why. Then compare scoped standing approval with a prompt-per-action policy: measure prompt count, false automatic approvals, and authorized task completion.

See [shared filesystem study](../studies/02a-shared-filesystem/README.md) for the related access and revocation fixtures. The proposed identity pattern has not been evaluated.
