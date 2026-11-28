# Shopmonkey API integration and MCP server: connect Shopmonkey to ChatGPT, Claude and any AI agent

**Shopmonkey API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Shopmonkey account.** Shopmonkey has no official MCP server and no ChatGPT or Claude app; a third-party server from usefulapi is listed in the MCP Registry (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Shopmonkey account to any AI agent, so you ask in plain words and the AI helps you find finished jobs that were never invoiced, chase estimates with no answer and check card totals.

## What you can ask

> Which repair orders have the work finished but are not invoiced or paid? List them by technician and age, and tell me the next status for each.

> Which estimates were sent more than 2 days ago and not approved? Draft a follow-up text to each customer. Send after my OK.

> Take the parts from this approved estimate and prepare a purchase order for each vendor. Show them before I send.

> List last month's invoices and payouts with their QuickBooks status. Flag double invoices, double payments and discounts that did not transfer.

> In the last 30 days, which invoices have an item with no sales tax charged? List the invoice, item and amount.

## What owners and service advisors of independent auto repair shops ask their AI to do in Shopmonkey

From owners and service advisors of independent auto repair shops' posts on Reddit, forums, review sites and the Shopmonkey help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Finished but not invoiced | "Which repair orders have the work finished but are not invoiced or paid? List them by technician and age, and tell me the next status for each." | Daily |
| Estimates with no answer | "Which estimates were sent more than 2 days ago and not approved? Draft a follow-up text to each customer. Send after my OK." | Daily |
| Parts typed twice | "Take the parts from this approved estimate and prepare a purchase order for each vendor. Show them before I send." | When you ask |
| QuickBooks sync check | "List last month's invoices and payouts with their QuickBooks status. Flag double invoices, double payments and discounts that did not transfer." | Monthly |
| Sales tax not collected | "In the last 30 days, which invoices have an item with no sales tax charged? List the invoice, item and amount." | Weekly |
| Labor rate for the heavy duty fleet | "Find open estimates for fleet vehicles where the labor line still has the normal rate instead of the heavy duty rate. List the lines to correct." | When you ask |
| Card totals against invoices | "Compare this week's card payments in the Transactions report with the invoices marked paid. List the ones where the amounts differ, for example after a cash discount." | Weekly |
| My data in a sheet, no API quota | "Put all customers with their vehicles and last visit date in a sheet." | Your own endpoint, called from a sheet or n8n |
| Numbers for buying or valuing a shop | "Put the sales summary and the profit and loss for the last 3 months side by side by month, with the invoice count." | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Shopmonkey API

Shopmonkey has an open REST API on every plan, and an admin creates the key under Settings, Integration, API Keys; rate limits apply and Shopmonkey gives them on request (checked 26 Nov 2026). Docs: https://shopmonkey.dev/ . Cotlet.dev needs no API key: your AI agent works in your own signed-in Shopmonkey account.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Shopmonkey tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"shopmonkey":{"command":"uvx","args":["shopmonkey-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t shopmonkey-mcp .
docker run -i --rm -e COTLET_API_KEY shopmonkey-mcp
```

Tools: `shopmonkey_guide`, `shopmonkey_status`, `shopmonkey_open`, `shopmonkey_read`, `shopmonkey_click`, `shopmonkey_type`, `shopmonkey_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install shopmonkey-mcp        # or run it once: uvx shopmonkey-mcp connect
shopmonkey-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 shopmonkey_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 shopmonkey_agent.py status    # is Shopmonkey ready in your Cotlet.dev account
python3 shopmonkey_agent.py guide     # Shopmonkey screens and sign-in link
python3 shopmonkey_agent.py read      # open Shopmonkey, read the page, close the browser
python3 shopmonkey_agent.py tools     # list Cotlet.dev tools
python3 shopmonkey_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Shopmonkey

These are real jobs Shopmonkey users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Shopmonkey account.

### Orders and estimates

#### Can ChatGPT or Claude find repair orders in Shopmonkey that are finished but not invoiced?

Yes. With Cotlet, your agent reads the repair orders in your signed-in Shopmonkey account and lists those with finished work that are not invoiced or paid, by technician and age. It tells you the next status for each. Nothing changes until you say yes.

Ask your agent: "Which Shopmonkey repair orders have the work finished but are not invoiced or paid? List them by technician and age and give the next status."

As an API endpoint: Yes. Do the check once with your agent in Cotlet and save it as an endpoint, then call it every morning from n8n, Make or Zapier.

#### Can ChatGPT or Claude chase the estimates with no answer in Shopmonkey?

Yes. With Cotlet, your agent reads the All Estimates Report in your signed-in Shopmonkey account, lists estimates sent more than 2 days ago and not approved, and drafts a follow-up text for each customer. Nothing is sent until you say yes.

Ask your agent: "Which Shopmonkey estimates were sent more than 2 days ago and not approved? Draft a follow-up text to each customer. Send after my OK."

As an API endpoint: Yes. Save the unapproved estimate list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier.

#### Can ChatGPT or Claude check the labor rate for my heavy duty fleet in Shopmonkey?

Yes. With Cotlet, your agent opens the open estimates for fleet vehicles in your signed-in Shopmonkey account and lists the labor lines still on the normal rate instead of the heavy duty rate. Changing a line waits until you say yes.

Ask your agent: "Find open Shopmonkey estimates for fleet vehicles where the labor line still has the normal rate instead of the heavy duty rate. List the lines to correct."

### Parts and purchase orders

#### Can ChatGPT or Claude stop me typing parts twice in Shopmonkey by preparing purchase orders from an estimate?

Yes. With Cotlet, your agent reads the parts on an approved estimate in your signed-in Shopmonkey account and prepares a purchase order for each vendor. Nothing is sent until you say yes.

Ask your agent: "Take the parts from this approved Shopmonkey estimate and prepare a purchase order for each vendor. Show them before I send."

### QuickBooks and money checks

#### Can ChatGPT or Claude check that Shopmonkey invoices and payouts reached QuickBooks correctly?

Partly. Shopmonkey sends invoices to QuickBooks on its own. With Cotlet, your agent reads last month's invoices and payouts in Shopmonkey, checks them against QuickBooks signed in in the same Cloud Browser and flags double invoices, double payments and discounts that did not transfer.

Ask your agent: "List last month's Shopmonkey invoices and payouts with their QuickBooks status. Flag double invoices, double payments and discounts that did not transfer."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier.

#### Can ChatGPT or Claude find invoice items in Shopmonkey where sales tax was not collected?

Yes. With Cotlet, your agent reads the Sales Summary Report and the invoices in your signed-in Shopmonkey account and lists items from the last 30 days with no sales tax charged, with invoice, item and amount.

Ask your agent: "In the last 30 days, which Shopmonkey invoices have an item with no sales tax charged? List the invoice, item and amount."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every week from n8n, Make or Zapier.

#### Can ChatGPT or Claude compare card totals against invoices in Shopmonkey?

Yes. With Cotlet, your agent reads this week's card payments in the Transactions Report in your signed-in Shopmonkey account and compares them with the invoices marked paid. It lists where the amounts differ, for example after a cash discount.

Ask your agent: "Compare this week's Shopmonkey card payments with the invoices marked paid and list the ones where the amounts differ."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

### Your data and the books

#### Can ChatGPT or Claude put my Shopmonkey data in a sheet without an API quota?

Yes. Shopmonkey's API needs a key an admin creates and has rate limits it gives only on request. With Cotlet, your agent reads the customers and vehicles in your signed-in account and gives you a sheet with the last visit date, with no key.

Ask your agent: "Put all my Shopmonkey customers with their vehicles and last visit date in a sheet."

As an API endpoint: Yes. Save the customer read as an endpoint in Cotlet that returns JSON, and call it from n8n, Make or a script to fill your sheet.

#### Can ChatGPT or Claude pull the Shopmonkey numbers I need to buy or value a shop?

Yes. With Cotlet, your agent reads the Sales Summary Report and the accounting reports in your signed-in Shopmonkey account and puts sales and profit and loss for the last 3 months side by side by month, with the invoice count.

Ask your agent: "Put the Shopmonkey sales summary and the profit and loss for the last 3 months side by side by month, with the invoice count."

## Questions from Shopmonkey users

**Does Shopmonkey have an API?**

Yes. Shopmonkey has an open REST API on every plan, and an admin creates the key under Settings, Integration, API Keys; rate limits apply and Shopmonkey gives them on request; the developer docs are at https://shopmonkey.dev/ (checked 26 Nov 2026). Cotlet.dev needs no key: it works in your own signed-in Shopmonkey account.

**How do I connect Shopmonkey to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Shopmonkey once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Shopmonkey API key.

**Is there a way to use Claude with Shopmonkey?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Shopmonkey account.

**Is there a Shopmonkey MCP server?**

Shopmonkey has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Shopmonkey account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Shopmonkey have an official MCP server?**

No (checked 26 Nov 2026). A third party, usefulapi, lists its own Shopmonkey connector in the MCP Registry, and it is not from Shopmonkey. Cotlet.dev works in your own Shopmonkey account in a browser.

**Do I need the Shopmonkey API key to use AI with my shop?**

No. AI works in your Shopmonkey account in the browser on the screens you use. The open API key is for developers who build their own integrations.

## Find it on

- [Shopmonkey on Cotlet.dev](https://cotlet.dev/integrations/mcp/shopmonkey?utm_source=github&utm_medium=readme&utm_campaign=shopmonkey&utm_content=find)
- [PyPI package shopmonkey-mcp](https://pypi.org/project/shopmonkey-mcp/)
- [Odel](https://odel.app/modules/cotlet/shopmonkey)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/shopmonkey/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/shopmonkey?utm_source=github&utm_medium=readme&utm_campaign=shopmonkey

Start free: https://cotlet.dev/signup?app=shopmonkey&utm_source=github&utm_medium=readme&utm_campaign=shopmonkey
