# An order support agent on Amazon Bedrock AgentCore

This repo holds a small AI agent that answers customers' questions about their own orders and starts returns. It runs on Amazon Bedrock AgentCore Runtime, keeps the conversation in AgentCore Memory, and reads orders from Amazon DynamoDB. We wrote it in TypeScript with Strands Agents, and the AWS Cloud Development Kit (CDK) deploys it.

The agent itself is short. Most of the code deals with production questions: who may call it, what the model can reach, what a conversation costs. The tests run the deployable file the way AgentCore runs it.

## Architecture

![Backend calls AgentCore Runtime, which reads Memory, calls Nova 2 Lite and queries the orders table](docs/architecture.png)

## What it does

A customer types a question in your app. Your backend, signed in as an IAM role, sends it to the agent:

```json
{ "prompt": "Can I return the shoes from last month?", "customerId": "cus_alice0001" }
```

The agent has three tools:

| Tool | What it does |
|---|---|
| `list_recent_orders` | Lists the customer's latest orders |
| `lookup_order` | Gets one order's status by order ID |
| `request_return` | Starts a return if the order was delivered in the last 30 days |

It answers in JSON with `reply`, `stopReason` and token `usage`.

## How it fits together

1. Your backend calls `InvokeAgentRuntime` with a session ID. AgentCore checks the IAM signature and starts a microVM for that session, or reuses the one that's running.
2. AgentCore starts `index.js` with the `NODE_22` managed runtime. The server (from the `bedrock-agentcore` SDK) listens on port 8080 and serves `POST /invocations` and `GET /ping`.
3. The agent loads earlier turns for this customer and session from AgentCore Memory.
4. Strands runs the agent loop. The model is Amazon Nova 2 Lite on Amazon Bedrock, through the `us.` cross-Region inference profile.
5. Tools read and write the orders table. They take the customer ID from the request, not from the model.
6. The agent saves the new turn to AgentCore Memory and replies.

## The security model in four lines

- Only IAM principals with the `InvokeAgentPolicy` managed policy can call the agent. Attach it to your backend's role and nothing else.
- Your backend sets the customer ID, and the tools capture it. The model chooses order IDs, but every lookup runs inside the signed-in customer's partition, so a prompt injection can't reach another customer's orders.
- The runtime role can call one model through one inference profile, use three DynamoDB actions on one table, and read and write events in one memory.
- Errors reach the caller as a generic message. AWS error text and table names stay in the logs.

[docs/security.md](docs/security.md) explains each one and what we chose not to add.

## Deploy

You need Node.js 22.12 or later (CI uses 24), Docker (for DynamoDB Local, which the tests use), AWS credentials, and a CDK-bootstrapped account in a US Region: us-east-1, us-east-2 or us-west-2. The model goes through the `us.` inference profile, and synth stops with an error in any other Region. Those three are where the profile keeps requests in the US and AgentCore has both Runtime and Memory. The profile also works from us-west-1, but Memory isn't available there. The stack deploys to your AWS profile's Region, or `AWS_REGION` if you set it, and to us-east-1 if neither is set.

```bash
npm ci
docker run -d --name ddb-local -p 8019:8000 amazon/dynamodb-local:3.3.2
export AWS_ENDPOINT_URL_DYNAMODB=http://localhost:8019   # only for the tests; unset it before deploy, seed and smoke
npm run check     # type check, lint, bundle, tests, synth with cdk-nag
unset AWS_ENDPOINT_URL_DYNAMODB
npm run deploy
npm run seed      # sample orders for two customers
npm run smoke     # three real calls to the deployed agent
```

Bedrock enables Amazon Nova models for an account by default. To change the model, pass `-c modelId=<inference profile ID>` and add the profile, with the Regions it can be called from, to `infra/lib/models.ts`, so the stack can grant it.

## Tests

| Command | What runs | Needs |
|---|---|---|
| `npm test` | Unit, flow, CDK template, cdk-nag and bundle tests | DynamoDB Local |
| `npm run test:contract` | The deployable `index.js` as its own process, over HTTP | DynamoDB Local |
| `npm run smoke` | Calls to your deployed agent | A deploy |

Start DynamoDB Local first:

```bash
docker run -d --name ddb-local -p 8019:8000 amazon/dynamodb-local:3.3.2
export AWS_ENDPOINT_URL_DYNAMODB=http://localhost:8019
```

The flow tests run the real Strands agent loop with a scripted model in place of Bedrock. The contract tests start `build/agent/index.js` and call `/ping` and `/invocations` the way AgentCore does. A fake Bedrock (HTTP/2, real Converse format) and a fake AgentCore Memory stand in for AWS, reached through the standard `AWS_ENDPOINT_URL_<SERVICE>` variables, so the code under test has no test-only branches. CI runs the contract tests on Node.js 22 on Linux arm64, which matches the managed runtime.

We broke each safeguard on purpose once and checked that a test failed. The list of safeguards and their tests is in [CONTRIBUTING.md](CONTRIBUTING.md).

## Cost

AgentCore and Bedrock have no free monthly allowance. In the example in [docs/cost.md](docs/cost.md), 10,000 conversations of three questions each cost about $77 a month in us-east-1. The model is about $74 of that. Runtime compute and memory together are about $2.25.

## Failure modes and when not to use this

This is a small, deliberately narrow sample. It fails closed in a few places, and some shapes of problem need a different design rather than a tweak here:

| Situation | What happens | What to do instead |
|---|---|---|
| Deploy outside us-east-1, us-east-2 or us-west-2 | Synth stops with an error. The `us.` inference profile and AgentCore Memory are not both available elsewhere (Memory is not in us-west-1) | Pick one of the three Regions, or rework the model profile and memory choice first |
| Caller lacks the invoke policy, or the model is not enabled / not in `infra/lib/models.ts` | `AccessDeniedException` from `InvokeAgentRuntime` or on Bedrock | Attach `InvokeAgentPolicy` to the backend role only; check model access and the profile mapping ([docs/runbook.md](docs/runbook.md)) |
| Payload fails the schema (prompt not 1–4,000 characters, or unknown fields) | HTTP 424 `RuntimeClientError`, with a 400 in the runtime logs | Fix the payload; the schema is strict on purpose ([docs/security.md](docs/security.md)) |
| Any other handler error | The caller gets the generic `The agent could not complete this request.`; AWS error text stays in the logs | Read the `invocation failed` log line for the real error |
| A looping or long conversation hits 6 model turns or 20,000 tokens | The agent stops with a polite reply instead of finishing | Check `stopReason` in the logs; raise the limits only if real conversations need it |
| Return requested for an order not delivered, delivered more than 30 days ago, or already returned | The conditional DynamoDB write refuses it; two concurrent requests cannot both succeed | This is the rule working as designed — handle the refusal in your app |
| Prompt injection asking for another customer's order | The lookup runs in the signed-in customer's partition and returns "not found" | Nothing — but note there are no Bedrock Guardrails, so there is no content filtering on what the model says |
| Transient `409 RetryableConflictException` | The call fails | Retry with backoff |

Do not use this as-is when:

- **End users call the agent directly.** Inbound auth is IAM only, and the backend sets the trusted `customerId` and owns the session-to-user mapping. Direct user access needs a JWT authorizer, with the customer ID taken from a validated token claim.
- **Tools need private resources.** The runtime uses `PUBLIC` network mode and only calls AWS APIs. Private resources need VPC mode.
- **You need long-term memory, streaming, or outside services.** Raw memory events expire after 30 days with no long-term strategies, replies do not stream, and the role has no AgentCore Identity actions for calling external services.
- **Compliance needs a customer managed KMS key or content filtering.** Memory uses the default AWS owned key (changing it later replaces the memory) and no guardrail is attached. Add both if your rules ask for them.
- **Cost must be zero while idle or per conversation.** AgentCore and Bedrock have no free monthly allowance; Runtime memory bills for the whole session including idle time, and every model call resends the prompt, tool definitions and history. See [docs/cost.md](docs/cost.md).

## More docs

- [docs/security.md](docs/security.md): who can call the agent, what the agent can reach, and why
- [docs/cost.md](docs/cost.md): the pricing model with a worked month
- [docs/runbook.md](docs/runbook.md): logs, common errors and how to clean up
- [docs/local-test-report.md](docs/local-test-report.md): the latest local test run, labelled local / not live

## Part of an AgentCore series

- [InfraTales/agentcore-mcp-gateway](https://github.com/InfraTales/agentcore-mcp-gateway): the MCP gateway companion in this AgentCore series
- [InfraTales/agent-evals-ci](https://github.com/InfraTales/agent-evals-ci): evaluating an agent in CI, the companion for checking agent behaviour before deploy

## License

The code is MIT-0 licensed, as the [LICENSE](LICENSE) file states.

---

Created by [Rahul Ladumor](https://rahulladumor.com) / [InfraTales](https://github.com/InfraTales)
