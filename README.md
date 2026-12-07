# Logistify for Unleashed: Claude connector for Unleashed Software

**Logistify for Unleashed is a custom connector for Claude. It lets Claude read customers, products, sales orders, suppliers, purchase orders and warehouses in an Unleashed account connected to Logistify. With your permission, it can also create new sales orders and push them to Unleashed, and import Unleashed customers, products and sales orders into Logistify. You add it to Claude by its web address, and it then works in Claude, Claude Desktop and Cowork.**

This repository holds documentation only: how to add and use the connector. It's maintained by [Logistify AI](https://logistify.ai/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-claude-readme). Last checked December 7, 2026.

## Contents

- [Add it to Claude](#add-it-to-claude)
- [What you need](#what-you-need)
- [What it can read and change](#what-it-can-read-and-change)
- [All 16 tools](#all-16-tools)
- [Questions to try](#questions-to-try)
- [Other assistants](#other-assistants)
- [Data, disconnecting and limits](#data-disconnecting-and-limits)
- [FAQ](#faq)

## Add it to Claude

The connector isn't listed in Claude's connectors directory yet, so you add it as a custom connector at this address:

```
https://mcp.logistify.ai/unleashed/mcp
```

Anthropic's help says custom connectors work on Claude's Free, Pro, Max, Ultra, Team and Enterprise plans, and that Free plans can have only one. Once added, a connector works in Claude on the web, Claude Desktop, Cowork and the mobile apps (Anthropic's help, checked December 7, 2026).

**Pro, Max and Ultra:**

1. In Claude, open **Customize**, then **Connectors**, select **+ Add**, then **Add custom connector**.
2. Enter the address above and select **Continue**.
3. Name the connector `Logistify for Unleashed`.
4. Under **Sign-in method**, choose **OAuth**, then **Automatic registration (DCR)**. Leave extra headers empty, and select **Add**.
5. Select **Connect**, then sign in with your Logistify login and choose your company.
6. On Logistify's connect page, tick **Allow changes** only if Claude should be able to make the changes listed below. Left unticked, Claude can read but can't change anything.

**Team and Enterprise:** an Owner or Primary Owner opens **Organization settings**, then **Connectors**, selects **Add**, hovers over **Custom** and selects **Web**, then follows steps 2 to 4. Each member then opens **Customize**, then **Connectors**, finds the connector and selects **Connect** (steps 5 and 6). Each person signs in with their own Logistify login.

To use it in a chat, select **+** at the lower left of the message box, then **Connectors**, and make sure the connector is switched on.

## What you need

- A Logistify account with your Unleashed account already connected to Logistify. Unleashed is cloud software, so there's no computer to keep on.
- A company admin turns on **Assistant Connectors** in Logistify, under Settings, Features. This allows the company's Unleashed data to be sent to Anthropic when its people use the connector.
- For now, people with the Admin or Customer Success Manager role in Logistify can connect. Each kind of data follows the role rules of the Logistify screen that shows it.
- A plan that includes the connector: **Starter is $99 a month per company**, and the connector is included at no extra cost in Logistify's Core, Business and Enterprise plans. There's no free trial. Your Claude subscription is separate.
- To get set up, [talk to Logistify](https://logistify.ai/get-started/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-claude-readme).

## What it can read and change

**It can read** customers, products, sales orders, suppliers, purchase orders and warehouses in Unleashed, plus Logistify's own sales orders and push results.

**It can make five changes**, the same ones Logistify's own screens make, and only these:

1. Create a new sales order from your chat request and push it to Unleashed.
2. Push sales orders already saved in Logistify to Unleashed as new sales orders.
3. Import Unleashed customers into Logistify.
4. Import Unleashed products into Logistify.
5. Import Unleashed sales orders into Logistify.

Changes happen only when the connection has **Allow changes** ticked, and before each one Claude tells you exactly what will happen and waits for a clear yes. Changes are queued, so Claude checks the push or import result before telling you it's done.

Claude also asks your approval the first time it uses a tool. Choose **Allow always** only for tools you're happy to have run without asking. Anthropic's help notes that Research mode runs connector tools without asking for approval, and suggests turning off tools that make changes before using it.

It can't change any other record in Unleashed: no quotes, customers, products, purchase orders, stock or suppliers, and no edits or deletes.

## All 16 tools

11 read and 5 make changes. The tool names are as Claude shows them.

| Tool | Reads or changes | What it reads or changes |
|---|---|---|
| Find Unleashed customers | Reads | Customers, by text in the customer code or name |
| Import Unleashed customers into Logistify | **Changes** | Unleashed customers, brought into Logistify |
| Find Unleashed products | Reads | Products, by product code or description |
| Import Unleashed products into Logistify | **Changes** | Unleashed products, brought into Logistify |
| List Unleashed sales orders | Reads | A customer's sales orders, or one order by number |
| Find sales orders in Logistify | Reads | Sales orders saved in Logistify |
| Create a sales order and push it to Unleashed | **Changes** | A new sales order you ask for in chat, created in Logistify and pushed to Unleashed |
| Push sales orders to Unleashed | **Changes** | Orders saved in Logistify, created in Unleashed as new sales orders |
| Check Unleashed push results | Reads | The result of a push, so Claude can tell when an order is in Unleashed |
| Import Unleashed sales orders into Logistify | **Changes** | Unleashed sales orders, brought into Logistify |
| Find Unleashed suppliers | Reads | Suppliers, by browsing or by the start of the supplier code (Unleashed can't search suppliers by name) |
| List Unleashed purchase orders | Reads | A supplier's purchase orders, or one by number |
| List Unleashed warehouses | Reads | The warehouses in the Unleashed account |
| Check what is already in Logistify | Reads | Whether records are already in Logistify |
| List Unleashed connections | Reads | The company's Unleashed connections in Logistify |
| Show the connected Logistify account | Reads | The Logistify account and company the connection uses |

Good to know:

- For a new sales order, the customer and products must already be linked to Unleashed (import them first if they aren't) and are matched by exact code. A line with no price anywhere is refused, and a retry doesn't create a second order.
- Orders already in Unleashed are left out of a push, and an order with no customer is refused.
- Results come one page at a time, so a page isn't the full list or a company total.

## Questions to try

- Find our customer Harbor Supply in Unleashed and show their latest sales orders.
- Find products with bracket in the code or description.
- Create an order for Harbor Supply: 12 of product BRK-200, delivered next Friday.
- Push order SO-1002 to Unleashed, then tell me when it's there.
- Import our Unleashed customers and products into Logistify.
- Show our open purchase orders with a supplier whose code starts with HAR.
- Which warehouses do we have in Unleashed?

(Customer, product and supplier names are examples.)

## Other assistants

The same connector works in ChatGPT, Microsoft 365 Copilot (a package Logistify sends and your Microsoft 365 admin deploys), Gemini (the consumer Gemini app) and Perplexity. In ChatGPT it's listed in the plugin directory as Logistify for Unleashed. Setup pages:

- [Claude](https://logistify.ai/plugins/unleashed/claude/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-claude-readme)
- [ChatGPT](https://logistify.ai/plugins/unleashed/chatgpt/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-claude-readme), and its [GitHub docs](https://github.com/logistify-ai/logistify-unleashed-chatgpt-plugin)
- [Microsoft 365 Copilot](https://logistify.ai/plugins/unleashed/microsoft-copilot/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-claude-readme)
- [Gemini](https://logistify.ai/plugins/unleashed/gemini/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-claude-readme)
- [Perplexity](https://logistify.ai/plugins/unleashed/perplexity/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-claude-readme)

## Data, disconnecting and limits

- What Claude reads through the connector is sent to Anthropic. Results leave out addresses, email addresses, phone numbers, notes and bank details. Each connection covers one company.
- To disconnect, open **Customize**, then **Connectors** in Claude and disconnect or remove it, or open the company in Logistify and press **Disconnect** under Settings, then ChatGPT and Claude, then Connected assistants. That list shows every assistant connected to the company. Removal takes effect on the next request, and an admin who turns off Assistant Connectors stops every connection.
- What Logistify keeps, and for how long, is in the [privacy policy](https://logistify.ai/privacy/). See also the [terms](https://logistify.ai/terms/) and [support](https://logistify.ai/support/).

## FAQ

**Is there a Claude connector for Unleashed?** Yes. Logistify for Unleashed is added to Claude as a custom connector with the address `https://mcp.logistify.ai/unleashed/mcp`. It isn't in Claude's connectors directory yet.

**Does Unleashed make its own Claude connector?** We found none. Claude's connectors directory returned no matches for "Unleashed", "Access Evo" or "Access Group" on October 23, 2026, and Unleashed's help center had no articles about MCP. Unleashed's own assistant, Evo Copilot, works inside Unleashed, not from outside assistants.

**Can Claude create a sales order in Unleashed?** Yes, with Allow changes ticked and your yes. Claude reads the whole order back first, then Logistify creates it and pushes it to Unleashed.

**Does a computer need to be on for it to work?** No. Unleashed is cloud software, and the connector works through the Unleashed connection Logistify already has.

**Does it work on Claude's Free plan?** Yes. Free plans can add one custom connector.

## Related

- [Logistify for Unleashed plugin page](https://logistify.ai/plugins/unleashed/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-claude-readme)
- [Can ChatGPT, Claude, Gemini or Copilot connect to Unleashed?](https://logistify.ai/guides/unleashed/use-chatgpt-claude-with-unleashed/?utm_source=github&utm_medium=offsite&utm_campaign=unleashed-claude-readme)
- [Logistify for QuickBooks Desktop (Claude connector for QuickBooks Desktop)](https://github.com/logistify-ai/logistify-quickbooks-desktop-claude-connector)

---

Claude and Anthropic are trademarks of Anthropic, PBC. Unleashed is a trademark of its owner. Logistify AI is an independent company and isn't affiliated with or endorsed by Anthropic or Unleashed.
