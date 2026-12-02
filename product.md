# How Run OSS works

[العربية](product.ar.md) · [Workspace connector guide](README.md) · [Public solution catalogue](https://runoss.com/en/solutions.md)

Run OSS gives a business a workspace where staff can follow a customer’s work from intake through fulfilment and follow-up. Think of a branch receiving an order: the sales team identifies the customer, the branch prepares the order, and the delivery team tracks the handoff. Staff work with related records rather than passing a different spreadsheet to each team. Which steps are available depends on the workspace’s enabled solutions, configured integrations and the staff member’s permissions.

## What a team can do

| If the question is about… | What to explain | Read more |
| --- | --- | --- |
| Customers and service | A customer record connects interactions across channels. Loyalty adds points, tiers and rewards where enabled. | [Loyalty](https://runoss.com/en/solution/customer-loyalty-system.md) |
| Selling and fulfilling | Staff work through orders from connected channels; point of sale supports in-store transactions. A payment or shipment requires its own configured service. | [Orders](https://runoss.com/en/solution/centralized-order-management.md) · [Point of sale](https://runoss.com/en/solution/point-of-sale.md) |
| Items and branches | A catalogue describes what is sold; inventory tracks stock by location. Creating an item is different from receiving stock or booking a shipment. | [Logistics and inventory](https://runoss.com/en/solution/multi-carrier-shipping.md) |
| Forms and approvals | A request form captures information. A workflow defines who acts next and how the request moves between statuses. Designing a workflow does not mean publishing it. | [Requests and workflows](https://runoss.com/en/solution/workflow-and-request-automation.md) |
| Communication | Connected WhatsApp Business accounts support templates, campaigns and chatbots. Drafting a message is not permission to send it. | [WhatsApp Business](https://runoss.com/en/solution/whatsapp-business.md) |
| People and finance | Workforce covers attendance and shifts. Accounting covers invoices, journals and reports. Access to sensitive records is separate from access to general workspace tools. | [Workforce](https://runoss.com/en/solution/employee-attendance-management.md) · [Accounting](https://runoss.com/en/solution/accounting.md) |

For industries and integrations not listed here, use the [industry guide](https://runoss.com/en/industries.md) and [integration catalogue](https://runoss.com/en/integrations.md). Use the [pricing page](https://runoss.com/en/pricing.md) or [ask the team](https://runoss.com/en/demo/request) for commercial questions; don't infer a price or promise a delivery date from a feature description.

## Answering a question is different from doing the work

- **“What does OSS do?”** Read this file and the linked public pages. No sign-in, workspace data, tool execution or OSS model call is needed. Link to the page that supports the answer.
- **“Can my role do this?”** Product documentation is not a permissions list. Use the authenticated connector, ask which workspace the person means, and respect its feature and permission checks.
- **“Create an item in my training workspace.”** Follow the [connector guide](README.md). First discover the live tools, select a workspace and read its item configuration. Show the proposed fields before creating. Read the returned record back; do not change stock or publish to another channel unless separately requested and allowed.
- **“Create a location or invite a user.”** Do not infer tool support from the existence of an admin page. Check the live tool list and the person's permissions. If a suitable operation isn't offered, point them to Tenant Admin. Never collect passwords in chat or assign broader roles as a workaround.

Start public discovery at [the site’s llms.txt](https://runoss.com/llms.txt). For an authenticated client, the source of truth is its live `tools/list`, not this guide or a fixed tool count. These files do not register a user, grant access, or authorize changes.
