# Murder Hornet Command Center

**AI powered business intelligence | Data integration and operational visibility**

[← Back to projects](../README.md)

## The problem

As Murder Hornet expanded across retail, distribution, direct wholesale, ecommerce and events, our financial and operational data became increasingly fragmented. Understanding sales performance, business health, inventory and production needs required pulling reports from separate systems, reconciling inconsistent records and assembling a complete picture manually.

Questions that should have been easy to answer were difficult and time consuming:

- Which channels and customers were driving growth?
- How were sales performing against our goals and the prior year?
- Which products needed to be produced next, based on sales pace and available inventory?
- What did the combined picture tell us about profitability and operating priorities?

## The solution

I designed and built a centralized business intelligence platform that brings together our financial, ecommerce, sales and inventory data and supports production planning. Using Claude, Model Context Protocol (MCP) connectors and Python, I directed the integration, normalization and reconciliation of data from Shopify, Faire, Square, QuickBooks Online and physical inventory records.

I developed a custom, responsive front end, deployed and secured through Cloudflare, to give our team a **single pane of glass** into the health and performance of the business.

## The business value

The Command Center supports more informed operating decisions by making sales, growth, inventory, profitability and other KPIs accessible in one place, with consistent definitions and visible data provenance. That visibility is especially valuable for a business that has achieved double and triple digit year over year growth.

The dashboard helps us manage that growth; its independent impact on revenue, cost savings and reporting time has not been separately measured.

## Project at a glance

| | |
| --- | --- |
| **My contribution** | Identified the business need, defined the data and product requirements, directed the AI assisted implementation, designed the interface, validated results and guided deployment |
| **Business systems** | Shopify, Faire, Square, QuickBooks Online and physical inventory records |
| **Technology** | Claude with MCP connectors, Python, HTML, CSS, JavaScript, Chart.js, GitHub, Cloudflare Workers and Cloudflare Access |
| **Delivery** | Deployed private application with access restricted to authorized users |
| **Data refresh** | On demand; scheduled synchronization is a future enhancement |

## Product walkthrough

*The screenshots are illustrative, not company financial disclosures. Customer and distributor names are fictional and financial figures are obscured.*

### Executive overview

Year to date sales, progress against goals, channel trends, customer concentration and inventory alerts in a unified dashboard.

![Command Center home dashboard using illustrative data](../assets/mhhs-command-center/home-desktop.png)

### Designed for mobile

A bottom navigation bar, swipeable product cards and stacked layouts make the operating information accessible on the go.

![Mobile views of the home, products and sales sections](../assets/mhhs-command-center/phone-views.png)

### Sales, events and goals

Period and channel comparisons, customer insights, event performance and scenario planning provide context for operating decisions.

![Sales and event comparison views](../assets/mhhs-command-center/sales-events.png)

![Goal scenarios by business channel](../assets/mhhs-command-center/goals.png)

## What the intelligence layer delivers

| View | What it helps us do |
| --- | --- |
| **Home** | Review sales, goal progress, channel trends, customer concentration and inventory alerts |
| **Sales and customers** | Compare periods and channels and identify key wholesale accounts |
| **Products** | Compare product performance across systems using a common product catalog |
| **Inventory** | Review stock on hand and estimated weeks of supply based on sales pace, informing production planning |
| **Goals** | Model scenarios by channel and monitor progress |
| **Profit** | Connect high level financial performance to the operating conversation |

Every reporting view is designed to show where its data came from and when it was last refreshed.

## Making the data trustworthy

The difficult part of integrating multiple operating systems was establishing consistent definitions and reliable reporting. I specified the rules, investigated discrepancies and used the AI engineering agent to implement and test the data transformations.

| Challenge | Solution |
| --- | --- |
| Identical products appeared under different names | Normalized source item names into a common product catalog |
| Marketplace transactions could be copied or split across systems | Identified duplicate orders, reconciled records against Faire payout exports and flagged exceptions |
| Reporting dates and sales conventions differed | Defined consistent timing rules and investigated timestamp discrepancies |
| Mixed packs sometimes lacked individual flavor data | Preserved unknown quantities rather than inventing estimates |
| Reported totals needed to be defensible | Compared channel figures with source reports, targeting reconciliation within 0.5% |

Accurate underlying data matters just as much as a compelling interface.

## Architecture and AI assisted development

Claude and MCP accelerated the development and integration of the data layer and frontend. I translated operating needs into implementation requirements, directed the engineering work, investigated data discrepancies and verified the output against source reports.

```mermaid
flowchart LR
  S["Shopify, Square, QuickBooks<br/>Faire exports, inventory counts"] --> D["Data preparation<br/>Python: normalize, match,<br/>deduplicate, reconcile"]
  D --> W["Responsive web dashboard<br/>JavaScript + Chart.js"]
  W --> C["Cloudflare Workers<br/>Cloudflare Access"]
  C --> F["Authorized team<br/>phone + desktop"]
  G["GitHub<br/>version-controlled deployment"] -->|Deploys| C
  A["Claude + MCP connectors<br/>AI-assisted build workflow"] -.->|Development and validation| D
  A -.->|Implementation and iteration| W
```

The AI engineering agent supported development and validation. The deployed dashboard uses prepared and reconciled data, with data refresh initiated on demand. Source access was read only wherever connected, Faire data was incorporated through exports, and Cloudflare Access controls access to the application.

*The live application, source repository and underlying business data remain private.*
