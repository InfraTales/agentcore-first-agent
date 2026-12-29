# Local test report — local only, not live

> **Local / not live.** This report records a local run on 2026-12-29 against
> commit `8c0ed81`. No AWS credentials were used, nothing was deployed, and no
> live AgentCore, Bedrock, Memory or DynamoDB call was made. It is not proof
> that the deployed agent works; that still needs a real deploy plus
> `npm run smoke` in a supported US Region.

## Environment

| Item | Value |
|---|---|
| Date | 2026-12-29 |
| Commit | `8c0ed81` |
| Node.js | v24.22.1 |
| npm | 10.9.4 |
| Docker | Not available in this sandbox (`docker: command not found`, no Java either), so DynamoDB Local could not be started on port 8019; a probe of `http://localhost:8019/` was refused |
| AWS credentials | None used; credential variables were stripped for synth |

## What ran

| Command | Result |
|---|---|
| `npm ci` | Pass — 297 packages installed |
| `npm run check` | **Did not complete locally.** `npm run build` (`tsc --noEmit`) passed, then `npm run lint` (type-aware ESLint) was OOM-killed (exit 137) in this sandbox. A second attempt linting only `agent infra scripts` with concurrency off was also OOM-killed. No local lint pass is claimed; CI is the authority for lint. Because `check` stops at lint, its test and synth steps were run separately below |
| `npm run bundle` | Pass — `build/agent/index.js` bundled (11,610 KiB with source map) |
| `npx vitest run --maxWorkers=1 test/unit/config.test.ts test/unit/memory.test.ts test/unit/schema.test.ts test/infra/bundle.test.ts test/infra/stack.test.ts` | Pass — 5 test files, 48 tests. This is every test file that does not need DynamoDB Local: config (7), memory (4), schema (9), bundle (4) and CDK stack / cdk-nag (24) |
| `npm run synth` (`AWS_REGION=us-east-1`, credentials stripped) | Pass — `cdk.out/OrderSupportAgent.template.json` synthesized |

## What was skipped, and why

| Command | Why it did not run |
|---|---|
| Full `npm test` | `test/unit/orders.test.ts` and `test/flow/agent-flow.test.ts` need DynamoDB Local (the real engine) on port 8019. Docker is not available in this sandbox, and those tests fail rather than skip when it is missing, so they were not run and no result is claimed for them |
| `npm run test:contract` | Same blocker: the contract tests create their orders table in DynamoDB Local before starting the deployable `index.js` over HTTP with fake Bedrock and fake Memory. Not feasible without Docker here, so it was not run |
| `npm run smoke` | Needs a deployed agent and AWS credentials. Out of scope for a local run |

## What this does not verify

Even a full local pass would not verify, and this partial one certainly does
not: real `InvokeAgentRuntime` behaviour, AgentCore Memory persistence,
Nova 2 Lite responses, latency or cost, IAM policy enforcement in an account,
or the smoke test against a deployed agent. The cost figures in
[docs/cost.md](cost.md) remain a worked example, not a measured bill.

## Reproduce the full local run

With Docker available, the complete local suite is:

```bash
npm ci
docker run -d --name ddb-local -p 8019:8000 amazon/dynamodb-local:3.3.2
export AWS_ENDPOINT_URL_DYNAMODB=http://localhost:8019
npm run check
npm run test:contract
```
