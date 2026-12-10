# Proposal: native GitLab pipeline-failure trigger

Status: proposal (design only, no provider code yet). The working system
today is the CI-side dispatch described under "Interim implementation";
this document specifies the native Hub integration that would replace it.

## Problem

Self-hosted Hub users running GitLab CI cannot react to pipeline failures
without hand-rolled glue: a CI job that POSTs to a Hub webhook trigger.
That works, but every project reinvents the payload, the secret handling,
and the enabling rules. Hub already ships provider integrations for
GitHub, Discord, Slack, and Linear; GitLab is the missing peer.

## Interim implementation (what exists today)

A `.post`-stage job in the project's `.gitlab-ci.yml`:

- `when: on_failure`, no `needs:` — it rides stage ordering so it is only
  evaluable once every earlier stage has settled.
- Default-branch pipelines only (`push`, `schedule`, `web` sources).
  `allow_failure: true` jobs upstream count as successful, so report jobs
  cannot spawn agents.
- POSTs a minimal, secret-free JSON payload to the Hub webhook trigger
  with `Authorization: Bearer <PASEO_WEBHOOK_SECRET>` and
  `Idempotency-Key: <pipeline id>`, so a retried pipeline cannot spawn a
  duplicate agent.
- Secrets ride masked+protected CI/CD variables.

Payload (the contract a native trigger should mirror):

```json
{
  "pipeline_url": "https://gitlab.example/group/project/-/pipelines/123",
  "pipeline_id": "123",
  "sha": "<commit sha>",
  "ref": "main",
  "source": "push"
}
```

The Hub side is a declarative trigger
(`.agents/hub/pipeline-failure.yml` in the consuming repo, deployed with
`paseo hub deploy`): on `webhook.received`, spawn an agent on a named
daemon with a structured output schema (`summary`, `diagnosis` enum).

## Native design

### Webhook registration

GitLab has no account-level webhooks for personal accounts: hooks attach
per project (or per group, for group owners). Setup guidance must say so:

1. Project (or group) → Settings → Webhooks.
2. URL: `https://<hub>/api/integrations/gitlab/events`
   (behind a base-path mount, the prefixed form).
3. Tick **Pipeline events** only.
4. Secret token = the Hub-generated `whsec_…` for the GitLab provider.
5. TLS verification on; GitLab retries on non-2xx, which the Hub must
   treat idempotently.

### Event handling

- Verify `X-Gitlab-Token` against the provider secret in constant time.
- Accept `object_kind: "pipeline"` events; ignore all others with 200.
- Filter server-side where possible: `object_attributes.status` in
  `failed`, `ref` equals the watched branch (default branch unless the
  trigger configures one), `source` in `push|schedule|web`.
- Deduplicate on `object_attributes.id` (pipeline id): GitLab may retry
  delivery, and a retry must not spawn a second agent. This mirrors the
  interim flow's `Idempotency-Key: $CI_PIPELINE_ID`.
- Map the event to the same payload shape as the interim POST
  (`pipeline_url`, `pipeline_id`, `sha`, `ref`, `source`) so existing
  trigger YAMLs migrate unchanged.

### Trigger authoring

Proposed `on:` shape:

```yaml
on:
  gitlab.pipeline_failed:
    ref: main
```

with the same `run:` block (target daemon, agent, output schema, prompt)
as webhook triggers today. The prompt receives the mapped payload as
`${{ paseo.prompt }}`, treated as untrusted data.

## Migration path

For projects on the interim CI job: delete the `.post` job and its CI/CD
variables, add the GitLab webhook, and change the trigger's `on:` block.
No prompt or schema changes. The interim payload was deliberately kept
identical to the native mapping for this reason.

## Open questions

- Group-level webhooks vs per-project: one Hub endpoint should accept
  both; per-project secrets may differ. Prefer one secret per Hub
  instance, documented as shared across projects of that instance.
- Self-managed GitLab instances: the provider config needs a base URL
  (default `https://gitlab.com`), following the GitHub provider's
  `webBaseUrl`/`apiBaseUrl` split.
- MR pipelines: explicitly out of scope for the failure trigger; a
  separate `gitlab.merge_request` event can follow the same pattern.
