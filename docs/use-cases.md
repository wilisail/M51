# Use cases and product directions

Discussion record compiled on 1 December 2026. These are candidate products and demonstrations, not a list of implemented M51 features.

## 1. Portfolio

| Direction | Inbound task | Outbound task | Verifiable result |
| --- | --- | --- | --- |
| Merchant commerce | Find products, obtain a quote, place an authorized order | Payment, fulfillment or supplier service | Order and payment status with receipts |
| Bookings | Request availability, quote, reservation or cancellation | Property, ticketing or other booking service | Confirmed reservation and terms |
| Marketing operations | Request an audit, content plan or bounded campaign | Analytics, publishing and advertising tools | Approved publication, change log and measured outcomes |
| Finance and controls | Request reconciliation, close support or reports | Accounting SaaS and reporting connectors | Reconciled records, exceptions and reporting pack |
| Creator management | Submit a brand brief or request talent availability | Talent representation, contracts, publishing and payouts | Agreed assignment, delivery evidence and financial records |
| Personal administration | Submit an account, document or household task | Authorized utilities, support and administrative services | Case status and evidence of completion |
| Enterprise administration | Request employee, customer or operational assistance | HR, CRM, support and document systems | Updated records and completed workflow |
| Logistics | Request dispatch, delivery status or exception resolution | Carrier, warehouse and customer systems | Accepted job, status history and completion evidence |
| Education and public administration | Prepare records, forms and supporting documents | Authorized reporting and administrative systems | Reviewed output and submission acknowledgement |
| Field/public-health operations | Submit observations and request review | Data services and approved operational workflows | Traceable evidence, uncertainty and human decision |
| Connected physical operations | Request inspection, replenishment or maintenance | Device gateway, local controller and service provider | Device/job status and verified completion |

## 2. Merchant and booking services

A merchant can accept requests from an external personal agent or another website. Expose authoritative products, availability, prices, quotes and order status through narrow actions.

The initial test buyer can be a separate Work thread or a controlled agent client. Consumer agents such as Muse, Instinct or Dots are later interoperability candidates; their funding credentials, regional access and supported interfaces require separate verification.

Keep browsing, quoting, reservation, purchase approval, payment and fulfillment distinct.

Merchant safeguards include server-calculated prices, short reservations, limits on outstanding unpaid checkouts, per-customer quotas, idempotency, verified provider events and fulfillment only after appropriate payment confirmation.

A marketplace serving multiple merchants or creators may need onboarding, platform-fee and payout capabilities beyond a single-store checkout.

## 3. Marketing operations and demand generation

An agent can coordinate a repeatable agency workflow:

1. Read the business brief, permitted claims, audience and commercial objectives.
2. Consult an expert playbook and current platform guidance.
3. Analyze search, site, campaign and lead/sales data.
4. Prepare content, landing-page improvements or campaign changes.
5. Publish or execute through authorized interfaces.
6. Measure results and propose the next change.

The knowledge base guides strategy and style. Code enforces account access, spending, approved destinations and commitments.

Potential integrations discussed include Google Ads and Analytics MCP, Search Console, Meta Ads MCP, Instagram publishing and TikTok for Business MCP. Their tool coverage, permissions and approval requirements differ.

Organic posting follows its own requirements. In particular, TikTok's public Direct Post guidelines restrict unaudited publishing and exclude private upload utilities for a team's own managed accounts. Select a supported integration route; content preparation remains useful while access is arranged.

Maintain separate measures for web SEO, social distribution, AI-answer visibility, paid advertising and agent task completion. Purchasing ChatGPT advertising does not purchase higher organic placement in ChatGPT answers.

A practical demonstration can use one merchant, one playbook, one publishing destination and one analytics source. Demonstrating an authorized workflow is distinct from proving long-term ranking or conversion improvement.

## 4. Finance, bookkeeping and reporting

Build one cloud portal around a validated accounting record.

| Function | Proposed capability |
| --- | --- |
| Bookkeeping | Import transactions and documents; propose account and dimension mappings |
| Reconciliation | Match invoices, payments, processor fees, refunds and bank records |
| Management reporting | Calculate results, cash movements and budget variances |
| Internal control | Detect missing evidence, duplicates, limit breaches and inconsistent records |
| Audit support | Trace balances to entries, approvals and source evidence |
| Tax preparation | Map reviewed records to supported schedules and export formats |
| Owner/investor reporting | Assemble approved financial and operational results with explanations |

The model interprets and explains. Accounting logic calculates and validates. A balanced journal is not proof of correct classification, and cash collection is not always the point at which revenue is recognized.

For an initial paying project, use an existing accounting ledger and add our workflow and reporting layer. Xero, QuickBooks and ERPNext are potential backend/integration routes. Building our own ledger is a larger responsibility.

Outputs:

- Downloadable Excel workbooks with consistent company, period, currency and approval metadata.
- Management dashboards using the same reporting data.
- Accounting SaaS connectors and supported tax exports.
- Controlled evidence access for external reviewers.

Edits returned from Excel become proposed adjustments rather than silently overwriting approved records. Close periods, preserve evidence and separate preparation from approval.

For Indonesia, begin with one current Coretax XML format and reviewed schedules. Extend to authorized PJAP integration where available. File generation, submission and official acceptance are different states. Tax treatment and remittance require the relevant facts, current rules and authorized review.

Anomaly detection supports investigation. It is not an automatic fraud conclusion or independent audit opinion.

## 5. Hybrid assistant for creators and talents

Each creator receives a persistent digital assistant profile backed by a named human manager or shared support team. A separate trained model for every signup is unnecessary.

The profile can hold rates, availability, portfolio, preferences, rights limits and delegated authority. Private records and negotiation limits remain isolated by client.

| Stage | Digital work | Human role |
| --- | --- | --- |
| Inquiries | Receive calls/email, retrieve context and prepare replies | Handle sensitive relationships and escalations |
| Negotiation | Prepare offers within approved commercial boundaries | Decide exceptions and important commitments |
| Contract | Populate approved templates and check terms | Authorized approval/signature |
| Assignment | Track milestones, reminders and approval history | Resolve ambiguity and creative disputes |
| Content | Assist with scripts/assets and supported publishing | Review claims and approve where required |
| Optimization | Analyze performance and execute permitted changes | Set strategy and material spending decisions |
| Verification | Collect publication records, permitted analytics and attributed outcomes | Review disputed evidence |
| Finance | Invoice, reconcile, track payouts and prepare tax records | Approve exceptions and remittances |

The creator's assistant represents the creator. Brand representation and platform brokerage require separate roles, permissions and visible fees.

Distinguish three evidence layers:

1. Delivery: the agreed work was produced, approved and published.
2. Audience response: authorized analytics show what happened.
3. Business outcome: attributable inquiries, trials, orders or implementations occurred.

A publication or view count alone does not prove sales. Payment milestones should specify the agreed deliverables and evidence.

Initial scope: a small roster, one campaign category and an inquiry-to-payment workflow. A broader marketplace can grow from completed paid collaborations.

## 6. Creator distribution for AI products and services

| Offer | Useful creator demonstration | Next commercial step |
| --- | --- | --- |
| Personal digital assistant | A real household or professional task | Trial/subscription |
| Enterprise digital agent | A reporting, support or administrative workflow | Consultation and paid pilot |
| Single AI device | A device completing a useful bounded task | Purchase, installation or service |
| Coordinated hardware | Devices exchanging status and completing a workplace process | Site assessment and implementation |

Domain practitioners can be creators: accountants, teachers, kitchen operators, warehouse supervisors or technicians showing real work. Enterprise campaigns can lead to diagnostics and pilots; consumer campaigns can lead to self-service purchase.

With permission, completed implementations can provide evidence for future campaigns. This links content, demand generation, delivery and measured results.

Candidate revenue streams include managed-service subscriptions, campaign-management fees, disclosed transaction commissions and implementation/support services. Validate actual customer demand and the human operating cost before scaling.

## 7. Embedded AI and coordinated physical work

Possible settings include tables, kitchens and POS systems; racks, storage rooms and checkout; conveyors and inspection stations; buildings and field operations.

Keep responsibilities separate:

- Sensors produce observations.
- Local AI can interpret images, speech or notes when appropriate.
- Firmware/controller logic executes bounded device behavior.
- A local coordinator handles sequences and device status.
- A site application maintains jobs, permissions and records.
- External agents request authorized services through a gateway.

MQTT is a communication option. RTOS, QNX, PLC software and robotics frameworks occupy different roles; none is automatically a substitute for every other layer.

A supervisor can request a replenishment or maintenance job while local controllers enforce permitted operating limits. Real-time control and safety decisions stay with appropriately designed controllers.

For cloud-first learning, a simulated conveyor or device network can demonstrate command/acknowledgement, sequencing, failures and status. A working simulation is different from a validated physical installation.

## 8. Shared foundation and staged exposure

| Learning/build layer | Reusable capability |
| --- | --- |
| Full-stack and payments | Identity, records, permissions, checkout, webhooks and deployment |
| Local/cloud inference | Interpretation, retrieval, model routing and evaluation |
| Firmware and industrial concepts | Device input/output, state machines, sequencing and gateway design |
| Agent interoperability | Published capabilities, tool calls, delegation and authorization |
| Finance and reporting | Reconciliation, controls, workbooks and evidence |
| Distribution and service operations | Creator workflows, demonstrations, customer acquisition and support |

Start with a narrow workflow that produces a useful result. Share infrastructure, then deepen each vertical as real projects reveal its accounting, operational and integration requirements.

## Sources and examples

These were consulted in the discussion; recheck live eligibility, scopes and pricing before implementation.

- [Google Search guidance for generative search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [Google Ads MCP](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server)
- [Google Analytics MCP](https://developers.google.com/analytics/devguides/MCP)
- [Meta Ads MCP](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-overview)
- [Instagram publishing](https://developers.facebook.com/documentation/instagram-platform/content-publishing)
- [TikTok publishing guidelines](https://developers.tiktok.com/docs/en/content-sharing-guidelines)
- [TikTok for Business MCP](https://ads.tiktok.com/resources/help/article/about-tiktok-for-business-mcp-server)
- [ChatGPT advertising](https://help.openai.com/en/articles/20001047-ads-in-chatgpt)
- [Xero Remote MCP](https://developer.xero.com/documentation/guides/remote-mcp/overview)
- [QuickBooks developer documentation](https://developer.intuit.com/app/developer/qbo/docs/)
- [ERPNext accounting reports](https://docs.frappe.io/erpnext/accounting-reports)
- [Coretax XML templates](https://www.pajak.go.id/id/reformdjp/coretax/template-xml-dan-converter-excel-ke-xml)
- [Coretax e-Faktur routes](https://www.pajak.go.id/coretaxpedia/skema-umum-pembuatan-efaktur)
- [Twilio human handoff](https://www.twilio.com/docs/conversations/agent-connect/escalate-to-human-agent)
- [Stripe Connect](https://docs.stripe.com/connect)
- [PayPal Platforms](https://developer.paypal.com/platforms/overview)
- [Passionfroot collaboration workflow](https://help.passionfroot.me/en/articles/11552787-the-collaboration-flow)
- [Agentio creator workflow](https://www.agentio.com/creators)
