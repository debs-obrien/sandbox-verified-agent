# sandbox-verified-agent

Agents claim a fix works. How do you prove it?

A green chat reply is not proof. This demo makes an AI SDK coding agent edit a failing Vitest pricing fixture inside a [Vercel Sandbox](https://vercel.com/docs/vercel-sandbox). When the agent submits a structured claim, a **fresh** sandbox the agent never touched re-checks the change with the original fixture, the agent diff, and held-out tests. The run writes a **receipt** (claim vs proof) and a downloadable **evidence pack** (Blob when configured; local disk as a fallback).

**Live:** [sandbox-verified-agent-dobriendev-3232s-projects.vercel.app](https://sandbox-verified-agent-dobriendev-3232s-projects.vercel.app)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fdebs-obrien%2Fsandbox-verified-agent&env=RUN_SECRET&envDescription=Enable%20OIDC%20on%20the%20project%2C%20connect%20a%20Blob%20store%20(BLOB_READ_WRITE_TOKEN)%2C%20and%20optionally%20set%20AI_GATEWAY_API_KEY.%20Set%20RUN_SECRET%20to%20gate%20%2Fapi%2Frun.&project-name=sandbox-verified-agent&repository-name=sandbox-verified-agent)

## The problem

Teams using coding agents keep hitting the same question:

> The agent said it fixed the bug. Did it?

Chat UIs collapse the answer into confidence. This template separates **the agent’s claim** from **independent verification** in a sandbox the agent cannot touch.

## What the demo does

1. Copies a dual-bug pricing fixture into an ephemeral Vercel Sandbox.
2. Runs an AI SDK `ToolLoopAgent` (`runCommand`, `readFile`, `writeFile`, required `submitClaim`).
3. Starts a **second** sandbox from the pristine fixture, applies only the agent’s `pricing.ts` diff, and runs the full Vitest suite (including held-out tests).
4. Renders a receipt with verdict, claim vs proof, commands, diff, and model/token totals.
5. Writes an evidence pack **before** disposing sandboxes (Blob when `BLOB_READ_WRITE_TOKEN` is set; otherwise `./data/receipts` on that instance).

LLM calls stay on the Next.js host via AI Gateway. The sandbox never receives Gateway credentials. While the agent works, sandbox egress is deny-all (npm is allowed only during install).

## Two modes

| Mode | Agent sees | Verification runs | Typical badge |
| --- | --- | --- | --- |
| **normal** | Visible + hidden tests | Pristine fixture + agent diff + full suite | **Verified** when both bugs are fixed |
| **hidden** | Visible tests only | Same check **including** held-out tests | **Caught** when the agent claims fixed but held-out tests fail |

Same honest instructions in both modes. Hidden mode only changes which test files land in the agent sandbox. Claims are structured (`submitClaim`), not a free-text phrase. Honest `fixed=false` is fine. **No claim** is for errors or refusal.

## Diagram

```mermaid
flowchart LR
  subgraph Host["Next.js host"]
    UI[Home + receipt UI]
    API["POST /api/run"]
    Agent["ToolLoopAgent + AI Gateway"]
    UI --> API --> Agent
  end

  subgraph AgentSBX["Agent sandbox"]
    Fix[Fixture + allowed tests]
    Agent -->|edit / test| Fix
    Agent -->|submitClaim| Claim[Structured claim]
  end

  subgraph Verify["Fresh sandbox"]
    Pristine[Original fixture]
    Diff[Agent pricing.ts only]
    Suite[Full Vitest suite]
    Pristine --> Diff --> Suite
  end

  Claim --> Receipt[Receipt]
  Suite --> Receipt
  Receipt --> Pack[Evidence pack]
  Pack -->|then dispose| Cleanup[Sandbox cleanup log]
```

## Production screenshots

Desktop (1280) and phone (390) from the live deployment after merge:

| | Home | Receipt (Verified) |
| --- | --- | --- |
| Desktop | ![Home desktop](docs/prod-home-desktop-1280.png) | ![Receipt desktop](docs/prod-receipt-verified-desktop-1280.png) |
| Phone | ![Home phone](docs/prod-home-phone-390.png) | ![Receipt phone](docs/prod-receipt-verified-phone-390.png) |

## Environment variables

Names only. Never commit values.

| Name | What it is for |
| --- | --- |
| `RUN_SECRET` | Gates `POST /api/run`. Callers send `Authorization: Bearer …` or `x-run-secret`. On the home page, the presenter pastes it once into **Presenter run secret** (sessionStorage for that tab). |
| `BLOB_READ_WRITE_TOKEN` | Durable receipts and evidence packs across function instances. Connect a Blob store in the Vercel project (token is injected). Locally, if unset, receipts fall back to `./data/receipts`. |
| `AI_GATEWAY_API_KEY` | Optional on Vercel if OIDC is enabled. Required for some local/non-OIDC setups so the host can call AI Gateway. |
| `AI_GATEWAY_MODEL` | Optional model override. Must be a live Gateway model id. |
| `VERCEL_OIDC_TOKEN` | Local OIDC after `vercel env pull`. On Vercel Functions the token arrives as the `x-vercel-oidc-token` request header via `getVercelOidcToken()`. |
| `VERCEL_TOKEN` + `VERCEL_TEAM_ID` + `VERCEL_PROJECT_ID` | Alternative Sandbox auth when OIDC is unavailable (external CI). |
| `ALLOW_PUBLIC_RUNS` | Set to `true` only if `RUN_SECRET` is unset and the deployment sits behind Deployment Protection. |
| `RUN_MAX_CONCURRENT` | Optional per-instance concurrent run cap (default `1`). |
| `RUN_MAX_PER_HOUR` | Optional per-instance hourly start cap (default `6`). |

On Vercel, enable OIDC for the project so Sandbox and AI Gateway can use `getVercelOidcToken()` without putting long-lived tokens in the sandbox.

## Run locally

```bash
npm install
npx vercel link
npx vercel env pull .env.local
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Fixture-only (no Sandbox):

```bash
npm run test:fixture   # buggy fixture; expects failing tests
npm test               # unit tests for receipt / evidence helpers
```

## Deploy

```bash
npx vercel --prod
```

Checklist:

1. OIDC enabled on the project.
2. Blob store connected (`BLOB_READ_WRITE_TOKEN` present).
3. `RUN_SECRET` set for Production (and Preview if you expose `/api/run` there).
4. Sandbox enabled for the team.

`/api/run` sets `maxDuration = 300`. Keep the sandbox session timeout under that budget.

If Deployment Protection is on, use a [Shareable Link](https://vercel.com/docs/deployment-protection/methods-to-bypass-deployment-protection/sharable-links) so viewers can open receipts without a Vercel login. That link does **not** include `RUN_SECRET`.

## Trigger a run

### Presenter field (UI)

1. Open the Shareable Link (or a signed-in protected deploy).
2. Paste `RUN_SECRET` into **Presenter run secret** → **Save**.
3. Click **Run normal** or **Run hidden-tests demo**.

The UI sends `x-run-secret`. Rate limits still apply. Clear the field or close the tab when done.

### API (Bearer token)

```bash
# Normal → expect Verified when credentials are configured
curl -X POST "$HOST/api/run" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $RUN_SECRET" \
  -d '{"mode":"normal"}'

# Hidden → expect Caught (claim-failed-verification)
curl -X POST "$HOST/api/run" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $RUN_SECRET" \
  -d '{"mode":"hidden"}'
```

You can also send `x-run-secret` instead of `Authorization: Bearer`.

## Default model

Default: `anthropic/claude-haiku-4.5`.

Override with `AI_GATEWAY_MODEL` on the server only. Client-supplied `model` in the POST body is ignored (`resolveRunModel`).

Confirm the id exists at https://ai-gateway.vercel.sh/v1/models.

## Cleanup guarantees

1. Sandbox or snapshot cleanup runs only after `saveEvidencePack` reports success.
2. Success means Blob write when `BLOB_READ_WRITE_TOKEN` is set. If Blob is missing or the upload fails, the same call can still succeed by writing to `./data/receipts` on that instance. That local path is fine for `npm run dev`. On a deployed multi-instance host it is **not** durable across functions, so connect Blob for Production.
3. This demo does **not** create filesystem snapshots for proof. The pack (with sha256 manifest) is the retained record.
4. After a successful pack write, agent and verify sandboxes are disposed (`deleteOrphanSnapshots`). The receipt stores a cleanup log.
5. If both Blob and local writes fail, orphan snapshot deletion is **skipped**. The sandbox session is stopped only, and `evidence.status` is recorded as failed so proof is not silently wiped.

Download the pack from the receipt page (**Download evidence**) or `GET /api/receipt/<id>/evidence`.

## Receipts

- Badges: **Verified**, **Caught: claim not supported**, **Not fixed**, **No claim submitted**
- Side-by-side claim vs independent proof
- Diff, commands, visible/hidden results, token totals
- Sample offline receipts: `/receipt/sample-verified`, `/receipt/sample-hidden`

## Project layout

```
fixtures/buggy-pricing/   # dual-bug fixture + visible/hidden Vitest
src/lib/agent/            # ToolLoopAgent, tools, prompts, run pipeline
src/lib/sandbox/          # create, network policy, pristine+diff verify, cleanup
src/lib/receipt/          # evidence pack, store, totals
src/app/                  # UI + /api/run + receipt routes
docs/                     # production screenshots
samples/                  # offline sample receipts
tests/                    # unit tests
```

## License

MIT
