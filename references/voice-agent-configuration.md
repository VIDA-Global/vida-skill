# Voice Agent Configuration

Read this reference when creating, editing, publishing, versioning, or experimenting with a Vida Agent configuration. The live OpenAPI at `https://vida.io/docs/apiv2.json` remains authoritative for exact request and response schemas.

## Identity and scope

- `targetAccountId` is the stable Vida account that owns the agent. Use it to scope requests.
- `agentConfigId` is the ID of a staging, live, or saved agent configuration record. Staging and live normally have different IDs.
- `versionId` identifies a saved snapshot.

Never use an `agentConfigId` as `targetAccountId`. Public requests and explanations must use `agentConfigId`; do not introduce alternate configuration-ID terminology.

## Read, change, verify, publish

1. Read `GET /api/v2/agentEventRules/staging?targetAccountId=...`.
2. Read `GET /api/v2/agentEventRules/default?targetAccountId=...` for live configuration. Use it as
   the editing base if staging is empty; otherwise identify any preexisting staging/live differences.
3. Save the original response before editing.
4. Discover dynamic values and account eligibility:
   - `GET /api/v2/models/supported?targetAccountId=...`
   - `GET /api/v2/agent/voices?targetAccountId=...`
   - `GET /api/v2/agent/functions?targetAccountId=...`
   - `GET /api/v2/apps?targetAccountId=...`
5. For prompt changes, follow [Write compact instructions](#write-compact-instructions) before
   sending intended writable settings to `POST /api/v2/agent?targetAccountId=...`. Omitted settings
   retain their staging values.
6. Re-read staging and compare every intended field.
7. Test staging when the change affects conversations or tool behavior. If no test operation is exposed, read `references/app-assistance.md` for the existing app staging preview, guide an authorized customer test and inspect actual messages. A prompt read-back alone is not a runtime test.
8. Confirm the intended release includes all staging/live differences, then publish with explicit
   intent using `POST /api/v2/agent/publish?targetAccountId=...`. Publishing releases the staged
   configuration, not just this edit. Preserve unrelated staged work and do not release it unless
   it is within the authorized scope.
9. Re-read `/agentEventRules/default` and verify the live values.

Arrays such as `actions`, `apps`, `skills`, and `reportingFields` are complete authored arrays when supplied. Read and preserve members the user did not ask to remove. Do not write calculated response fields such as function `allowed`, `reason`, or `missingRequirement`, `activeEventRules`, or `effectiveReportingFields`.

## Write compact instructions

- **Start with Vida's baseline.** Use current product guidance or verified staging behavior for the
  selected channel, speech mode, and phase. Let Vida handle standard behavior it already supplies,
  such as conversation mechanics. Write the business workflow and intentional overrides. Keep a
  required behavior until its coverage by the baseline is verified.
- **Write decisions and fallbacks.** State the trigger, next action, and outcome for missing or
  uncertain information. Express restrictions as eligibility conditions or a safe alternative.
  Preserve safety, consent, and write safeguards. For example: “Use the existing open ticket when
  one is found. Create a ticket only after confirming the location and finding no open ticket. If
  either check is inconclusive, collect the details for staff review.”
- **Review the full configuration before editing.** Read the main prompt, action instructions
  (including Pre Answer and Post Convo), reporting field instructions, and relevant linked knowledge.
  Update the section that owns each affected decision. Consolidate related duplicate rules and
  examples within the requested scope. Where phases cannot read the same instructions, give each
  phase the shortest contract it needs to enforce the rule and pass the result to the next phase.
- **Keep tool instructions focused.** Specify when to call, the arguments, the usable result, and
  failure handling. Give each phase its own trigger and handoff. Use existing tools or integrations
  for deterministic validation, formatting, and templates when they support it. Retain a knowledge
  link when it supplies distinct information the workflow uses. Reference data from its
  authoritative source and keep longer examples in test fixtures when examples are needed there.

For a material prompt rewrite, compare character counts before and after for the main instructions
and each affected action. Review growth that spreads one decision across sections. Replay matching
staging scenarios with the same model and channel, including success, a relevant edge case, and a
tool failure. Check the outcome and tool calls, and compare input and cached input tokens when
available. Character counts measure configured text. Use runtime measurements to assess token use.

## Intelligence

- `agentModel` is the primary model for voice, messaging, and Computer Agent work.
- With `agentS2SEngine:"openai-live"`, `agentModel` selects the OpenAI delegation model used for
  reasoning and tool decisions while GPT Live handles the real-time audio conversation.
- `agentFastMode` requests OpenAI Fast processing only when the selected model reports
  `supportsFastMode:true`. It is disabled by default, and billing follows the service tier OpenAI
  actually returns. Confirm the target account's product plan before enabling it.
- `agentThinking` configures supported reasoning on the primary model.
- `agentThinkingModel` selects the model used by Pause & Think and optional post-conversation reasoning.
- `postConvoForceThinking` uses that thinking model for post-conversation work when appropriate.

Always select exact model IDs from the account-aware supported-model response. Do not rely on a copied model list.

## Voice and language

Select the exact `agentVoice` from `/agent/voices`. Check `accountAvailability.available`, `languages`, `compatibleS2SEngines`, and `supportsStandardTts` before saving it.

- `agentS2SEngine: null` uses separate speech recognition and synthesis. Configure `agentSttEngine` and select the exact `agentVoice`; Vida selects the matching text-to-speech provider from that voice.
- `agentS2SEngine:"openai-live"` uses OpenAI GPT Live, `"gemini"` uses Google Gemini Live, and
  `"openai"` uses the older OpenAI Realtime integration. Use only a compatible voice and language
  returned by discovery.
- `agentLang` is the Vida language mode. Follow the OpenAPI enum and the selected voice's advertised languages.

Do not migrate the frontend's hard-coded catalog or invent voice IDs. The API catalog is the integration source of truth.

Keep the authenticated requester separate from `targetAccountId`: developer API eligibility
belongs to the requester, while voice availability is evaluated for the selected account.
An empty catalog or a failed read is not proof that payment is required. An empty `languages`
list supplies no verified language metadata; use documented provider support or an authorized
preview to verify the requested language rather than inventing a language list.

## Phone and SIP setup

An Agent configuration defines conversation behavior; phone-number or SIP setup connects that agent to telephony. Complete only the path the user needs, and verify account eligibility in OpenAPI before changing anything because provider and number-management operations may require reseller, partner, or developer access.

For a Vida-managed phone number:

1. Read `GET /api/v2/numberingProviders` and confirm the organization has an appropriate provider. Reseller or partner administrators can add or update one with `POST` or `PUT /api/v2/numberingProvider?targetOrganizationId=...` using the provider's documented configuration fields.
2. Search available numbers with one of `/api/v2/phoneNumber/search/local/locality`, `/phrase`, or `/prefix`, including `targetAccountId` for the agent account.
3. Present the exact number and any expected purchase or recurring impact to the user. Assign it only with explicit approval using `POST /api/v2/phoneNumber/assign?targetAccountId=...`.
4. For an already-owned number, use `POST /api/v2/phoneNumber/byo/assign?targetAccountId=...` instead of purchasing another number.
5. Verify assignment with `GET /api/v2/phoneNumbers?targetAccountId=...` and run an authorized inbound or outbound test. Returning a number with `POST /api/v2/phoneNumber/return` disconnects it and requires explicit confirmation.

For high-volume outbound Task workflows, Vida can optionally configure a managed pool of assigned
numbers for the organization. This requires contacting Vida; there is no public self-service pool
management API. After enablement, verify the Agent's assigned inventory with
`GET /api/v2/phoneNumbers?targetAccountId=...` and test representative call or text Tasks before
increasing volume.

For SIP connectivity:

Choose the topology first; these resources are not interchangeable:

- **Agent registration to an external PBX:** check the address with
  `POST /api/v2/sip/registration/available?targetAccountId=...`, create or update it with
  `POST /api/v2/sip/registration?targetAccountId=...`, then verify it with
  `GET /api/v2/sip/registration?targetAccountId=...` and representative inbound/outbound calls.
- **Direct inbound SIP to Vida:** read `GET /api/v2/sip/ipWhitelist?targetAccountId=...`, then add
  each approved source signaling IP with `POST /api/v2/sip/ipWhitelist?targetAccountId=...`.
  Re-read the list and test the Agent's SIP URI from an allowed source.
- **Direct outbound SIP from Vida:** read `GET /api/v2/sip/outboundRoutes?targetAccountId=...`, add
  the exact approved destination with `POST /api/v2/sip/outboundRoutes?targetAccountId=...`, then
  re-read and place a representative outbound call.

Follow OpenAPI for registration address, authentication, proxy, port, transport, and subscription
fields, and for the exact whitelist/route payloads. IP allowlist and outbound-route operations require
developer API access. Do not configure both a registration and a direct route unless the intended
PBX topology needs both. Deleting a registration, whitelist entry, or outbound route can interrupt
calls; require explicit confirmation and verify the resulting state.

## Functions

Read `/agent/functions` before editing `actions`.

- Store the returned `name` exactly in `actions[].name`.
- Check `allowed` and resolve `missingRequirement` before publishing.
- Use `placeholder` and the function's `docsPage` to write focused `instructions`.
- `limit` is the maximum supported instances when present.
- `hasSettings` means the function also uses related root-level configuration.

For a stable operation that is not already a built-in function, create and verify an exact helper
on a provisioned Computer Agent. Use `@computer_function(...)` for API, file, or data work that does
not need Browser access, and `@browser_function(...)` only when the helper requires the live Browser.
Configure the exact `computer` action returned by the catalog and map conversation values to the
registered helper's exact argument names. A Computer Agent uses its own Computer automatically; set
`computerDelegateAccountId` only when it must use another Agent's Computer. The `browser` action is
for ad hoc live-Browser exploration during construction, not registered helpers. For a delivered
Computer workflow, follow [computer-agent-build-standard.md](computer-agent-build-standard.md):
put multi-step procedures in an owning skill that composes registered helpers. General Computer
delegation can help investigate novel work during construction; it must not replace that structure.

For Computer helpers used during live calls, read
[conversational-helper-design.md](conversational-helper-design.md) and apply it to helper selection,
conversation pacing, retained IDs, and response-time acceptance. For Computer calls that can leave
the caller waiting, instruct the Agent to include top-level `announceProgress:true` in the `computer`
function call, following the [progress announcement guidance](conversational-helper-design.md#keep-callers-informed-while-computer-work-runs).
This is a function argument, not a root Agent configuration setting or a helper business input.

The API intentionally does not add function-specific validation beyond the current Agent update behavior. Use the function guide and current configuration shape; do not infer unsupported fields.

Root-level relationships include transfer confirmation/monitoring/attended-transfer controls, recording notice settings, speech timing, the thinking model for Pause & Think, and typed reporting fields. Read the OpenAPI `AgentConfigurationWrite` schema for the complete approved writable set.

### Webhook actions and Secrets

Agent webhook actions can use values saved in **Settings → Secrets**. Keep the saved secret ID
in the action configuration with `{{secrets.SECRET_ID}}`; Vida resolves the value immediately
before sending. For example, configure the webhook's Authorization header as:

```text
Authorization: Bearer {{secrets.api-key}}
```

Placeholders work in URL strings, header values, and body string values, including nested objects
and arrays, for JSON or form-encoded requests. IDs containing hyphens or slashes are supported,
such as `{{secrets.skills/entries/example/password}}`; whitespace inside the delimiters, as in
`{{ secrets.api-key }}`, is also accepted. Object keys are not substituted. URL substitutions are
literal, so prefer headers for credentials rather than relying on automatic URL encoding.

Resolution uses the sending Agent account's managed-secret hierarchy. Ensure the saved secret is
available to that account; a caller-supplied account ID in function arguments does not change this
scope. Values are resolved for each request without secret-value caching. If a referenced secret
is missing or lookup fails, the webhook fails before sending.

Configure secret references rather than copying resolved values into Agent configuration,
instructions, or function arguments. Returned webhook request/response data and network errors
mask resolved values, including URL/form-encoded forms, back to secret placeholders. Do not
manually retrieve a secret merely to populate the webhook.

After configuring staging, test against an authorized endpoint to confirm authentication and the
expected response, and check that returned webhook data keeps secret values masked. These are
Agent function webhook actions; event webhooks and inbound provider relays are covered in
[Platform Administration](platform-administration.md#webhooks-and-relays).

## Apps

Use the app lifecycle API to discover and prepare an app before assigning it to an agent:

- `GET /api/v2/apps?targetAccountId=...`
- `GET /api/v2/apps/{appId}/{appVersion}?targetAccountId=...`
- `POST /api/v2/apps/{appId}/{appVersion}?targetAccountId=...`
- `PUT /api/v2/apps/{appId}/{appVersion}?targetAccountId=...`
- `DELETE /api/v2/apps/{appId}/{appVersion}?targetAccountId=...`

Read dependency/setup state first, make the smallest change, and re-read it. Then assign the app in staging with `apps[]` using its exact `appId`, `version`, instructions, and enabled state. Test before publishing. Do not use internal app execution routes as a setup API.

## Reporting fields

`reportingFields` contains agent-authored typed fields. Each field has a stable `key`, display `label`, precise `instructions`, and `values.kind` of `boolean`, `choices`, `number`, or `text`. A choices field also supplies `values.choices`.

Define when a result is `null`; do not turn unknown or inconclusive outcomes into `false`. Reads may include `effectiveReportingFields`, the final reseller → organization → agent merge. Each effective field reports its winning `source`. Treat that list as read-only; write only the agent's own `reportingFields`.

## Saved versions

Use the live `agentConfigId` in saved-version paths:

- `GET /api/v2/agent/{agentConfigId}/versions`
- `POST /api/v2/agent/{agentConfigId}/versions`
- `POST /api/v2/agent/{agentConfigId}/versions/{versionId}`
- `DELETE /api/v2/agent/{agentConfigId}/versions/{versionId}`
- `POST /api/v2/agent/{agentConfigId}/versions/{versionId}/restore`
- `PUT /api/v2/agent/{agentConfigId}/versions/{versionId}/title`

A new version snapshots staging by default; use the documented `source` value when saving live instead. Replacing changes the named snapshot, not staging or live. Restore targets staging by default; publish afterward if the restored configuration should become live. A version referenced by an active experiment or Task may not be deletable.

## Experiments

Experiments distribute new work deterministically across saved versions of one live agent configuration. Use `agentConfigId` consistently:

- `GET /api/v2/experiments?targetAccountId=...&agentConfigId=...`
- `POST /api/v2/experiments?targetAccountId=...`
- `GET /api/v2/experiments/{experimentId}?targetAccountId=...`
- `PUT /api/v2/experiments/{experimentId}?targetAccountId=...`
- `POST /api/v2/experiments/{experimentId}/status?targetAccountId=...`
- `DELETE /api/v2/experiments/{experimentId}?targetAccountId=...`

Create candidate saved versions first. Each variant uses a numeric `versionId` and positive `weight`, with at least two distinct versions. Variants can change only while draft. Only one experiment may be active for the agent configuration. Pause or end it before deletion. Preserve the same reporting-field definitions across variants and report sample size and denominator with every comparison.

Define the experiment's hypothesis, primary metric, denominator, and guardrails before activation.
Where practical, change one behavior at a time between candidate versions. Establish a baseline and
verify that every variant emits the same measurement fields before routing live work. Compare only
like-for-like populations and time ranges, use event counts with metric values, and avoid declaring a
winner from small or operationally different samples. Conversation and Task-attempt logs retain
`experiments.id`, `experiments.variant`, and `experiments.versionId`; use those fields to inspect and
filter variant results through the Logs and time-series APIs.

## Completion evidence

For a configuration change, record:

- `targetAccountId`
- staging and live `agentConfigId` values used
- exact fields changed
- staging re-read evidence
- publish response, if published
- live re-read evidence
- any saved `versionId` or `experimentId`

An accepted write is not verification. Do not claim the live agent changed until the live read proves it.

For a complete account-through-production sequence, use
`https://vida.io/docs/api-reference/cookbooks/launch-an-agent` with this reference and current
OpenAPI schemas.
