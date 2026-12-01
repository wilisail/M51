# Cognizant entry planning

Discussion record compiled on 1 December 2026. This is a planning checklist, not a claim that M51 is already a conforming submission.

## 1. Rules and timing

The Open Agentic Web Challenge allows multiple submissions when each is unique and substantially different. Existing projects must be significantly updated during the submission period and explain those changes.

- Deadline: **11 January 2027, 23:00 WIB**.
- Deliver a public, working browser website.
- Publish conforming agent-network JSON and a browser runtime.
- Provide an interaction interface.
- Submit a description, screenshots and a public YouTube demo under two minutes.
- Use English or supply an English translation.
- Keep access free and available for judging.

The formal rules refer to the specification as of submission opening. The repository has continued to evolve, so record the specification and runtime commits used.

Sources:

- [Official rules](https://cognizant-agenticweb.devpost.com/rules)
- [Resources and FAQ](https://cognizant-agenticweb.devpost.com/resources)

## 2. Version baseline

The launch-time repository snapshot inspected during the discussion was commit **e4a8727d5c6807233b8976f28494bbdac7bc1c6e**, dated 12 November 2026 at 03:57:53 UTC, immediately before submission opening.

Its specification identifies itself as **MVP Profile 0.2, 6 November 2026**. The subsequently inspected main-branch document identifies itself as **Profile 0.3, 18 November 2026**.

- [Launch-time specification](https://github.com/cognizant-ai-labs/agentic-web/blob/e4a8727d5c6807233b8976f28494bbdac7bc1c6e/docs/worldwide_agentic_web_mvp_spec.md)
- [Current specification](https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/worldwide_agentic_web_mvp_spec.md)

## 3. Publication and execution

| Component | Purpose |
| --- | --- |
| agent-manifest.json | Names networks, entry agents and resolved network locations |
| Resolved network JSON | Portable agent definitions, instructions, callable capabilities and schemas |
| links.json | Default mappings for named peer-network references |
| Browser runtime | Validation, model/tool calls, delegation, consent and limits |
| Site-action bindings | Connect the network to real website functions |
| Backend services | Private records, business operations, inference funding and durable jobs where needed |

The agent-network data model follows Neuro SAN's HOCON profile; JSON can be its resolved browser publication form. The conventional filename is a network name followed by .network.json, but callers use the location declared by the manifest.

The FAQ allows backend services while requiring agents to run in the browser. Neuro SAN, Otari, NANDA and supplied starter tools are optional resources.

Browser execution does not imply browser-local model inference. The browser can orchestrate calls to hosted models.

## 4. Cross-site behavior

A network reference combines the site base and published network name. The caller retrieves the peer manifest, selects the exact network and loads its definition.

The peer network executes in the caller's browser, using the caller's active inference path. A peer must not receive the caller's inference credential.

Loading a network does not automatically grant access to the peer's private business functions. Those require a supported tool, authorized API or origin-checked action bridge.

Public network artifacts need appropriate cross-origin access. Business APIs retain normal authentication and authorization. Scheduled or durable execution requires an additional hosted service.

## 5. Demonstration checks

The launch-time specification's interoperability checks include:

- A two-agent network and public manifest.
- Browser execution using default inference, plus BYOK if offered.
- An internal delegation and grounded tool/site action.
- Approved loading of a named network from a second origin.
- Credential and private-context isolation.
- Visible rejection of invalid definitions, denied origins and excessive execution.

For practical business verification, also check duplicate effects, stale approvals, ambiguous timeouts, receipts and completion status.

A two-origin test can use two controlled hosted deployments. It does not require two purchased domain names. Reverse the call direction to test both inbound and outbound behavior.

## 6. Candidate independent entries

| Entry | User problem | Distinct result |
| --- | --- | --- |
| Merchant/booking service | An agent needs reliable prices, terms and an authorized transaction | Confirmed sandbox order or reservation |
| Creator/campaign operations | A brand and talent need a managed assignment workflow | Approved proposal, assignment, delivery evidence and payment status |
| Finance and controls | A finance team needs reconciliation and repeatable reports | Reconciled data, exceptions, Excel pack and dashboard |
| Physical operations, later option | A workplace needs coordinated inspection or service jobs | Simulated job execution, acknowledgements and status evidence |

Share authentication, policy enforcement, task records, receipts and connectors where appropriate. Give each entry a complete user experience, different workflow and its own demonstration. The organizers determine whether submissions are substantially different.

Marketing optimization can initially be part of the creator entry, unless developed into a materially different product.

## 7. Initial implementation order

1. Select one useful business operation and its source of truth.
2. Define read, proposal, approval, execution and status interfaces.
3. Build the browser network and a controlled peer site.
4. Add scoped inbound access and one outbound integration.
5. Verify business outcomes and failure handling.
6. Deploy and prepare the first entry.
7. Reuse the foundation for another distinct workflow.

Use synthetic or sandbox records where appropriate and label them. Actual payments, publishing, signatures and tax submissions remain distinct live integration milestones.
