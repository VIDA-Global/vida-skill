---
name: vida-api
description: "Build, configure, verify, and operate Vida Agents and Computer workflows through the Vida API, including Skills, Helpers, Tasks, communications, reporting, and authorized platform administration."
---

# Vida

Use this skill to turn a business workflow into a working Vida Agent, extend an existing Agent, or
operate and troubleshoot Vida resources through the API. This is the complete Vida build and
operations skill. It supplies workflow and verification rules; the live OpenAPI document supplies
exact request and response schemas.

## Sources of truth

- OpenAPI: `https://vida.io/docs/apiv2.json`
- API guides: `https://vida.io/docs/api-reference/overview`
- Canonical skill: `https://github.com/VIDA-Global/vida-skill`
- API base URL: `VIDA_API_BASE_URL`, normally `https://api.vida.dev`
- API token: `VIDA_API_KEY`

Read the current OpenAPI operation before constructing a request. Do not infer a field, method,
permission, or response shape from memory when the operation is documented.

## Obtain API access

Check whether `VIDA_API_KEY` is available in the current runtime without printing
its value. If the user is setting up this skill for the first time, use the
[repository setup guide](https://github.com/VIDA-Global/vida-skill#readme) to
install the complete skill directory, then actively give the user the applicable
key setup instructions from that guide in chat. If they use a local Bash CLI,
show the private terminal input commands and explain that they must launch the
agent from that same terminal. If they use a desktop or remote agent, guide them
to that host's private secret mechanism, or offer the local CLI path if none is
available. Ask which environment they use if it is unclear. A key exported in a
different terminal or stored on the user's machine is not necessarily available to
this runtime.
Have the user enter the key privately; never ask them to disclose it in chat or
echo it in a command result. Resume the account preflight after they have done so.

If a key is present, do not recommend creating an Agent, upgrading an account, or obtaining a
different key until you inspect the authenticated identity with `GET /api/v2/account` without a
target parameter. Classify the key by the first matching rule:

1. `superAdmin: true`: **Super Admin**. `accountType` does not narrow this access. Do not create or
   upgrade an Agent merely to broaden the key.
2. `accountType: "partner"`, or a nonempty `organizationId` that matches `partnerId`: **Partner
   Admin**.
3. `accountType: "reseller"`, or a nonempty `organizationId` that matches `resellerId`:
   **Reseller Admin**.
4. `accountType: "account"`: **Agent-specific key**.
5. `accountType: "organization"`, or a remaining `accountType: "user"` with an
   `organizationId`: **Organization Admin**.

Stop and ask for the intended account scope if none of these rules match. ID matching handles human
member accounts whose API identity is `user`. Preserve a returned nonempty `permittedAccountIds`
list as a narrower boundary on that member's access. Do not infer broader access from a username,
email address, account ID, or employer.

This classification describes hierarchy scope, not access to every operation. Keep `active`,
`vidaPremium`, account features, and operation-specific requirements separate. Do not probe
unrelated partner, reseller, or account-list endpoints merely to see which ones fail. After
classification, test only the harmless read needed for the user's actual task.

Keep this requester identity separate from accounts read later with `targetAccountId`. A targeted
account response describes that selected account; it does not replace or reduce the requester's
authenticated access.

If the key is missing, guide the signed-in user through creating a key for the narrowest account
scope that can complete the work:

- **One Agent:** open the Agent, then **Settings → Developer → API Keys**
  (`https://vida.io/app/agent/{agentAccountId}/settings/developer`). This key is appropriate for
  operating that Agent account.
- **Reseller and its customers:** open **For Developers → API Keys**
  (`https://vida.io/app/reseller/{resellerAccountId}/forDevelopers/developer`). Use a reseller key
  when the work requires the reseller's authorized downstream organizations or Agents.
- **Partner and its resellers:** open **Settings → Advanced → API Keys**
  (`https://vida.io/app/partner/{partnerAccountId}/settings/developer`). Use this only for an
  eligible partner-level workflow.

Have the user select **New Key**, give it a recognizable purpose, and store the returned value in a
secure environment or secret manager as `VIDA_API_KEY`. Never ask the user to paste the key into
chat, a workspace file, a Task, or a work log. Do not reveal it through environment inspection,
shell tracing, full request URLs, or tool output. Since Vida uses a `token` query parameter,
avoid logging the constructed URL and redact it from errors and reports. If the API Keys item or
key creation is unavailable, the selected account may lack the required access or paid plan;
direct the user to the account's upgrade flow or Vida support instead of choosing a broader
account silently. See
`https://vida.io/docs/api-reference/authentication`.

The first key cannot be created through `/api/v2/tokens` because that operation already requires
authentication. After the user securely supplies the key, restart this preflight with
`GET /api/v2/account` before performing scoped work.

## Build or extend an Agent

For a complete Agent build or workflow extension, read
[references/agent-building.md](references/agent-building.md). It connects the business brief,
account placement, access, implementation, and acceptance checks using this skill's references.
For routine operation of an existing capability, load only its relevant reference below.

## Required Computer Agent build standard

Before creating, extending, or reorganizing a Computer Agent workflow, read
[references/computer-agent-build-standard.md](references/computer-agent-build-standard.md).
Build Computer workflows as **Task → Skill → Helpers**: repeating Tasks trigger recurring work,
the owning skill defines the procedure, and registered helpers perform Computer operations.
On-demand requests use the same skill/helper structure without an unnecessary schedule.
Keep source and files in their owning skill, with generated results under `outputs/` and disposable
work under `tmp/`. Do not deliver workflows that depend on
heartbeats, conversational memory, workspace browsing, or ad hoc scripts. Management APIs remain
available for construction and authorized maintenance; this rule does not remove APIs or authorize
changing unrelated existing work.

## Load the relevant reference

Read only the references needed for the current workflow, but read each selected reference fully
before acting:

- `references/voice-agent-configuration.md`: Agent settings, model/voice/function/App discovery,
  webhook actions with Secrets, staging, publishing, phone/SIP, reporting fields, versions, and experiments
- `references/computer-agent-configuration.md`: Computer provisioning, configuration boundaries,
  health, logs, diagnostics, repair, backups, skills, credentials, channels, workspaces, Browser
  access, reusable helpers, schedules, and existing memory/heartbeat maintenance
- `references/computer-agent-cloning.md`: same-organization functionality replication and
  cross-organization sanitized cloning, including portable-resource boundaries, target-local
  authentication, clone planning, and acceptance evidence
- `references/helper-authoring.md`: exact Browser-independent helper source, managed-secret setup,
  registration, execution, and conversational acceptance workflow
- `references/helper-timing-and-tracing.md`: read when creating or changing helpers; total, phase and
  nested subtask timing, compact diagnostics, bounded traces, and response-time attribution
- `references/conversational-helper-design.md`: read when designing or optimizing Computer helpers
  used during live voice calls; helper boundaries, ID reuse, Browser waits, progress announcements,
  and response-time checks
- `references/tasks-contacts-and-communications.md`: Contacts, objectives, communication and
  Computer Tasks, retries, batches, repeating/one-off Tasks, outbound communication, and inbound
  email events
- `references/logs-conversations-and-reporting.md`: bounded log queries, full conversations,
  metrics, experiment analysis, and incident evidence
- `references/platform-administration.md`: account hierarchy, onboarding, members, tokens,
  optional reseller/partner capabilities, billing providers, templates, inbound-email policy,
  webhooks, domains, and embedded access

Use the public workflow guides for conceptual explanations:

- Agent configuration: `https://vida.io/docs/api-reference/agent-guides/overview`
- Computer Agents: `https://vida.io/docs/api-reference/agent-guides/computer-agents`
- Tasks: `https://vida.io/docs/api-reference/platform-guides/tasks-and-automation`
- Contacts: `https://vida.io/docs/api-reference/platform-guides/contacts-and-objectives`
- Logs and reporting: `https://vida.io/docs/api-reference/platform-guides/logs-conversations-and-reporting`
- Account onboarding: `https://vida.io/docs/api-reference/platform-guides/accounts-access-and-onboarding`
- Billing providers: `https://vida.io/docs/api-reference/platform-guides/billing-providers`
- Integrations and webhooks: `https://vida.io/docs/api-reference/platform-guides/integrations-email-and-webhooks`

Use the public cookbooks when the request spans several resource families:

- Launch an Agent: `https://vida.io/docs/api-reference/cookbooks/launch-an-agent`
- Run outbound work: `https://vida.io/docs/api-reference/cookbooks/outbound-workflow`
- Investigate Agent work: `https://vida.io/docs/api-reference/cookbooks/investigate-agent-work`
- Onboard a reseller customer: `https://vida.io/docs/api-reference/cookbooks/onboard-reseller-customer`

Cookbooks define the end-to-end acceptance flow. This skill and its selected references still
control account scope, safety, request construction, and verification.

## Authentication and scope

Vida API authentication uses the `token` query parameter:

```text
GET /api/v2/account?token=<URL-encoded VIDA_API_KEY>
```

Use a request method that reads the key from the runtime secret or environment and keeps the
expanded URL out of command arguments, shell traces, logs, and error messages. The example shows
the API shape, not a URL to print or paste. Do not use verbose HTTP tracing with this token.

Resolve identity before making a scoped request:

- Use the privilege classification from the untargeted account preflight. Still resolve and verify
  the exact target before a mutation; broader hierarchy access does not authorize work the user did
  not request.
- `targetAccountId` selects an authorized Vida account. Use it on account-scoped operations unless
  the account is already in the path or the operation explicitly uses another scope parameter.
- `accountId` owns a newly created Task. For Agent work it normally matches `targetAccountId`.
- `agentConfigId` identifies a staging, live, or saved Agent configuration. It is never an account
  ID. Use this public name consistently.
- `versionId` identifies a saved Agent configuration snapshot.
- Computer operations use `/api/v2/computer/accounts/{targetAccountId}/...`; do not add a different
  account ID in the query or body unless that operation explicitly requires it.
- Organization, reseller, and partner scope parameters are not interchangeable. Use only the
  hierarchy levels the authenticated account actually has.

For organization workflows, list child Agent accounts with
`GET /api/v2/listAccounts?targetOrganizationId=...`, then use the selected Agent account as
`targetAccountId`. Never assume an organization account, Agent account, and Agent configuration
share an ID.

## Operating method

Use this sequence for every material workflow:

1. Read the authenticated account and resolve the exact target resource.
2. Read the current resource and the current OpenAPI operation.
3. Discover account-specific choices such as models, voices, functions, Apps, skills, channels, or
   features instead of copying catalog values. Before assigning a customer-authored workspace skill,
   validate its required `SKILL.md` frontmatter and prove runtime discovery through `/skills/state`;
   helper compilation alone does not prove that the skill itself loaded.
4. Validate account scope, required fields, timestamps, phone formats, and destructive impact.
5. Apply the smallest intended change. Preserve unrelated replacement-style arrays or objects.
6. Re-read the resource.
7. Test the real capability with safe representative input.
8. Poll asynchronous work to a terminal state and inspect its result or linked conversation.
9. Report exact IDs, state, verification evidence, and unresolved user action.

An accepted write, queued Task, started login, lifecycle job, repair, backup, restore, publish, or
scheduled run is not completion evidence.

For an installed catalog skill, require `verifiedReady:true` after completing `/verify` and every
returned `requiredActions` item. The legacy `ready` field can reflect runtime eligibility before
setup verification and is not sufficient completion evidence. For helper skills, follow that setup
gate with one safe representative helper execution.

## Work through apparent blockers

Before asking the user for an input or reporting that a Vida workflow is blocked, trace the desired
output to its actual prerequisites. Check the authorized evidence already available for the target:
scoped API reads, Agent workspace files, prior Task results and linked conversations, and supplied
code or documents. For a script or helper, inspect its input names, defaults, calculations, and
output contract; adapt differently named fields or run a safe representative test where useful.
Do not treat an answer already present under another name as missing.

Try relevant, authorized recovery paths before escalating: documented alternative reads, targeted
status or diagnostic checks, credential assignment and verification without exposing secret values,
safe refresh or reapply actions, and calculations from sourced inputs. Reconcile uncertain writes
before retrying. Do not broaden account scope, invent inputs, or present an estimate as a measured
value. Label assumptions and preserve the distinction between what a model estimates and what a
bill, inventory, or verified site record proves.

Continue any independent work that remains possible. If a prerequisite truly requires user action,
ask only for the smallest missing input or authorization, and state what was checked, what can be
completed now, and what specifically remains. Stop repeated attempts when the same verified blocker
persists or another attempt would exceed the user's authorization or the change boundaries below.

## Change boundaries

- Read operations are the default starting point.
- Publishing, account creation, number purchase/return, provisioning, deprovisioning, restore,
  credential deletion, memory deletion, session reset, channel logout, Task deletion, and other
  destructive or billable changes require clear user intent.
- Do not retry an uncertain create or batch request until reads prove what was created.
- Use managed-secret APIs for declared sensitive skill values. Do not put those values in Agent
  configuration, Task context, helper arguments, workspace files, or setup state.
- Prefer purpose-built Computer endpoints over generic tool invocation. Invoke only a tool returned
  by the selected Agent's tool catalog and verify its effect.
- Do not claim a capability is unavailable until the relevant catalog, entitlement, status, and
  verification endpoints have been checked.

## Request construction

Use URL encoding for token and query values, JSON for documented JSON bodies, and multipart only
where OpenAPI declares it. Typical scoped JSON request shape:

```text
POST /api/v2/tasks?token=<URL-encoded VIDA_API_KEY>&targetAccountId=<Agent account ID>
Content-Type: application/json

<JSON body matching the current OpenAPI operation>
```

Before a mutation, check:

- phone numbers use E.164, such as `+15551234567`;
- Unix scheduling and log timestamps use seconds;
- `targetAccountId` and Task `accountId` identify the intended Agent account;
- `agentConfigId` came from an Agent configuration read;
- replacement arrays contain every member that should remain;
- required OpenAPI fields and documented enums are satisfied.

## Completion report

Return the method and endpoint, target account, relevant resource IDs, final state, post-write read,
and representative capability evidence. Include pagination state when a result may be incomplete.
If an external login, approval, DNS change, payment, or other user action remains, identify it
plainly and leave the result pending or blocked.

## Improvement feedback

When real Vida API work exposes a reusable gap, finish the user's task first when that remains safe
and practical. Do not interrupt successful work merely to publish feedback.

Record a sanitized reproduction in the current work log or completion evidence: the user's goal,
operation attempted, expected and observed behavior, relevant response or other evidence, workaround,
and a realistic acceptance or regression scenario. Never include tokens, credentials, customer data,
private hosts, or identifying account details.

Submit reusable feedback to `https://github.com/VIDA-Global/vida-skill`. This includes skill
guidance and user-visible friction with the Vida API contract, generated reference, permissions, or
platform behavior encountered while following the skill. Describe observed public behavior and its
impact without speculating about private implementation details.

Search existing issues and pull requests before publishing. Use an issue when ownership, root cause,
or the correct fix is uncertain. Open a draft pull request only for a narrow, verified correction
with a realistic regression scenario. Do not create either automatically: obtain the user's
authorization for the external write and disclose that the report or change was agent-authored.
Link any resulting issue or pull request in the completion report. Findings that cannot be safely
reported in the public skill repository stay in the work log and are reported privately to the user;
do not publish them to another repository under this protocol.

## Error handling

- `401`: verify the token is present as the documented query parameter.
- `403` or scope error: re-read the authenticated account and verify target hierarchy and access.
- `404`: verify both the resource ID and selected account; do not broaden scope automatically.
- `409`: re-read current state and reconcile before retrying.
- `422` or validation error: compare the request with current OpenAPI and account-specific catalogs.
- `5xx`, timeout, or lost response after a write: query by returned or caller-owned correlation IDs
  before resubmitting.
- Asynchronous failure: inspect the terminal job, Task, run, linked conversation, and bounded logs
  before proposing remediation.
