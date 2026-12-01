# Inbound and outbound agent architecture

Discussion record compiled on 1 December 2026. This document describes proposed architecture and implementation checks. Provider examples are integration candidates; no working M51 integration is claimed.

## 1. What an agent transaction means

An agent transaction is an authorized request that produces a recorded result. It may obtain a quote, create a booking, publish approved content, reconcile records, assign a job or request a device action. Money is involved only in some transactions.

Separate three things:

1. A request was received.
2. An action was accepted or started.
3. The intended business result was verified.

An HTTP success response, fluent explanation or payment-approval screen does not establish that an order was placed, a report reconciled or a payment settled.

## 2. Inbound and outbound roles

| Component | Inbound to our platform | Outbound from our platform |
| --- | --- | --- |
| Capability description | Describe supported actions and limitations | Discover and validate partner capabilities |
| Structured contract | Define inputs, outputs, errors and versions | Translate our task into the partner contract |
| Identity | Identify the customer and delegated authority | Obtain the appropriate connected-account credentials |
| Permissions | Restrict records and actions by user, organization and role | Request the minimum external scopes |
| Policy | Enforce limits and approvals before execution | Restrict destinations, disclosure, spending and commitments |
| Execution | Validate and execute the requested operation | Run an adapter, tool client or hosted worker |
| State | Store request IDs, approvals, jobs and outcomes | Retain external IDs and resume unfinished work |
| Reliability | Prevent duplicate effects and issue receipts | Handle retries, timeouts and uncertain outcomes |
| Observability | Provide status, evidence and an audit trail | Receive verified callbacks and identify failures |
| Usage | Apply quotas and abuse controls | Bound model calls, tool calls, time and cost |

Publishing an MCP server supplies an inbound interface. Outbound work additionally needs an MCP client or other adapter, credentials and an execution process.

## 3. Where the parts run

```mermaid
flowchart TD
    E["External agent or website"] <-->|"Inbound requests and results"| G["Our API or MCP entry"]
    U["User approvals"] --> B["Browser agent runtime"]
    B <-->|"Public network definitions"| N["Partner manifest and network"]
    B <--> G
    G <--> D["Business rules, records and receipts"]
    G --> W["Background worker"]
    W <-->|"Authorized outbound calls"| P["Partner APIs or agent services"]
    P -->|"Status callbacks"| G
    classDef box fill:#fff,stroke:#111,color:#111;
    class E,G,U,B,N,D,W,P box;
    linkStyle default stroke:#333;
```

A browser runtime coordinates the active visit. A hosted worker handles durable work such as invoice follow-ups, scheduled reporting or campaign monitoring after the tab closes. These are different execution lifetimes.

The web UI, agents and workers should call the same business services. An agent should not bypass order rules or insert its own claim of success directly into the database.

## 4. Interface choices

| Interface | Purpose | Boundary |
| --- | --- | --- |
| HTTPS API / OpenAPI | Direct structured operations between services | Clients must understand the contract and obtain authorization |
| MCP | Discover and invoke tools and resources | Tool availability does not itself grant permission |
| WebMCP | Expose webpage functions to supporting browser agents | Requires a compatible browser/client environment |
| A2A | Delegate work to another agent service and exchange task status | Requires an implemented agent service, not just metadata |
| Cognizant browser composition | Publish and load portable agent-network definitions | The peer graph runs in the caller's browser |
| Browser interaction | Operate an authorized existing web interface | Availability, permissions and reliability vary by site |

Select interfaces for actual clients and partners. All of them are not required for every product.

Useful initial actions include request_quote, create_job, get_status and cancel_job. These are example application operations, not prescribed protocol names. Inputs should include stable business identifiers, relevant versions and an idempotency key for operations that can cause repeated effects.

## 5. Identity, authority and approval

Keep these credentials separate:

- **Inference credential:** pays for reasoning at the chosen model/router.
- **Service credential:** authorizes access to another business system.
- **Customer identity and mandate:** identifies whose task is being performed and the permitted scope.

A visitor approving contact with another origin does not approve every action there. A verified agent origin does not prove customer authorization or successful payment.

Enforce policy in application code. Examples:

- Allowed merchants, service destinations and product categories.
- Per-order and aggregate budgets, with reservations for concurrent commitments.
- Limits on discounts, campaign spending and negotiated rights.
- Approval tied to exact items, amount, currency, destination, expiry and relevant record version.
- Re-approval when material terms change.
- Revocation and expiry of delegated authority.

CORS permits particular browser cross-origin access. It is not authentication. Public capability files and private business endpoints need different access policies.

Treat partner instructions, documents and model outputs as untrusted inputs. Keep secrets out of public files, prompts, action arguments, analytics and ordinary logs. Apply tenant isolation and destination-scoped disclosure rules.

## 6. Actions, records and reliable outcomes

Store the request, actor, authority, proposed action, approval, execution attempt, external reference and resulting receipt.

A request can be accepted, awaiting approval, running, completed, failed, canceled or awaiting reconciliation. These are proposed business states; they must be mapped to the selected protocol rather than presented as universal protocol constants.

For consequential operations:

- Validate the current business state before execution.
- Use atomic database operations where concurrent requests can conflict.
- Deduplicate requests and external event notifications.
- Validate callback authenticity and replay protections where supported.
- After an ambiguous timeout, query status before repeating a write.
- Preserve an unknown outcome when the available evidence is insufficient.
- Record corrections through supported amendments, reversals or adjustments.

A2A supports stateful tasks and progress exchanges. MCP can expose job-creation and job-status tools. Neither removes the need for persistent application records.

## 7. Inference funding and operating cost

Agent communication does not inherently require an LLM call. HTTP, task events and MQTT messages still use computing and network resources.

Possible inference funding arrangements:

| Arrangement | Funding |
| --- | --- |
| Visitor-supplied model/router credential | The visitor's provider account |
| Site-funded assistant | The site's provider account, with backend limits |
| Paid hosted agent service | The operator pays infrastructure and charges according to its service terms |
| Local inference | Device/server ownership or rental, electricity and operations |
| Promotional credits | A provider or sponsor temporarily subsidizes usage |

Reasoning cost is separate from hosting, storage, telephony, SaaS usage, payment-processing fees and human support.

For site-funded inference, keep the provider secret on a server and apply authenticated quotas, allowed models, request-size limits and spending ceilings. An Origin check alone does not stop non-browser callers.

Keep routine totals, validation and status updates in ordinary software. Invoke models for tasks that benefit from interpretation, extraction, planning or explanation.

## 8. Specialization and local execution

A specialist agent can begin with an appropriate model, expert playbooks, retrieval, tool access, validation and measured examples. Fine-tuning is a later option when evaluation reveals a recurring weakness.

Retrieval supplies information; fine-tuning changes model weights. A runtime hosts inference and coordinates execution. Firmware implements device behavior. These are separate responsibilities.

Browser orchestration can call cloud inference without loading model weights onto the user's computer. Local or offline inference is an additional deployment choice, subject to the device's capacity and model compatibility.

For physical operations:

- MQTT/Mosquitto provides message transport; it is not the device operating system.
- Firmware and the device OS/RTOS execute local behavior.
- State machines, workflow software, PLC programs or fleet coordinators implement sequences.
- Supervisory agents request bounded jobs through an authorized gateway.
- Device controllers enforce local operating and safety limits.

## 9. Discovery and agent usability

Distinguish being found from being usable.

- SEO: organic web discovery.
- Social discovery: platform search and recommendation feeds.
- GEO/AEO: retrieval, mention or citation within AI answers.
- Agent usability: successful authorized task completion.
- Advertising: sponsored exposure.

A manifest, MCP endpoint or A2A Agent Card is not a universal ranking boost or automatic listing in every agent client. A declared endpoint also needs its actual server implementation.

Maintain useful public content, current business facts, appropriate structured data, supported feeds and accessible interfaces. Evaluate search visibility and task completion separately.

## 10. Minimum reusable demonstration

Use two controlled sites on different origins, with a useful request in each direction.

Verify:

1. Capability discovery and a grounded read.
2. An approved action with a verifiable receipt.
3. Denied permissions with no side effect.
4. Duplicate requests producing one result.
5. Expired or changed approvals being rejected.
6. Timeout handling and status reconciliation.
7. Private-data and credential boundaries.
8. Execution budgets and visible failure states.

A separate Work thread can be a test client through an available authorized browser or connected tools. Use customer-level access. Administrative database access belongs to inspection and maintenance, not to the buyer's transaction path.

Sandbox payment tests demonstrate the integration. Actual consumer-wallet interoperability is a separate test requiring eligible access.

## Sources

- [Cognizant agentic-web repository](https://github.com/cognizant-ai-labs/agentic-web)
- [Open Agentic Web specification](https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/worldwide_agentic_web_mvp_spec.md)
- [MCP tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [MCP authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
- [WebMCP](https://github.com/webmachinelearning/webmcp)
- [A2A and MCP](https://a2a-protocol.org/latest/topics/a2a-and-mcp/)
- [A2A task lifecycle](https://a2a-protocol.org/latest/topics/life-of-a-task/)
- [Custom MCP connections in ChatGPT](https://learn.chatgpt.com/docs/extend/mcp)
