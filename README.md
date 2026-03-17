# Telegram Group Members Scraper — Apify Actor

> Extract **all members** from any Telegram supergroup — phone, bio, premium status, last seen, language code and more.
> **Pay-per-use · No monthly fee · MCP/AI Agent compatible**

[![Run on Apify](https://apify.com/ext/run-on-apify-button.svg)](https://apify.com/opportunity-biz/telegram-group-scraper)

---

## 📊 Real Output Sample

![Telegram Group Scraper — output sample](https://i.imgur.com/4wzl4Ib.jpeg)

*500+ members extracted in a single run — username, phone, bio, premium status, last seen.*

---

## ✨ Why This Actor

Most Telegram scrapers on Apify use the **Bot API** — which cannot access member lists or profile data. This Actor uses the **Telegram User API (MTProto)**, the same protocol used by the official Telegram app.

| Capability | Bot API scrapers | **This Actor** |
|---|---|---|
| Full member list | ❌ | ✅ |
| `phone` number | ❌ | ✅ |
| `bio` / profile description | ❌ | ✅ |
| `lastSeenStatus` | ❌ | ✅ |
| `isPremium` / `isVerified` / `isScam` | ❌ | ✅ |
| `accessHash` (for direct messaging) | ❌ | ✅ |
| MCP / AI Agent compatible | ❌ | ✅ |
| Actively maintained (2026) | ❌ | ✅ |

---

## 🚀 Use Cases

- **Lead generation** — export members of niche crypto, trading or marketing groups
- **Community analysis** — understand group demographics and activity levels
- **Sales outreach** — find premium and verified accounts in your industry
- **AI Agent workflows** — MCP-compatible, plug directly into Claude, n8n, Make, LangChain
- **Research** — track group growth over time

---

## 📦 Output Fields

```json
{
  "id": "202577853",
  "firstName": "Pavel",
  "lastName": "T.",
  "username": "@user_****",
  "phone": "+39 *** *** ****",
  "langCode": "it",
  "lastSeenStatus": "UserStatusRecently",
  "bio": "Crypto trader | Telegram signals",
  "isBot": false,
  "isPremium": true,
  "isVerified": false,
  "isScam": false,
  "groupTitle": "Crypto Live Feed",
  "groupMembersCount": 4821,
  "scrapedAt": "2026-03-12T09:42:00Z"
}
```

---

## 💳 Pricing

| | Cost |
|---|---|
| Per 1,000 members extracted | **$1.00** |
| Actor start | $0.00005 |

> Much cheaper than flat-rate competitors charging $25/month regardless of usage.

---

## 🔗 Integrations

### n8n Workflow

Use this Actor inside **n8n** with a ready-made workflow that handles the full pipeline: start the Actor, poll for completion, and return all members as structured JSON items.

**What the workflow does:**
1. Takes a Telegram group URL and your session string as input
2. Starts this Actor via the Apify API
3. Polls every 10 seconds until the run completes
4. Fetches all results from the dataset
5. Splits members into individual n8n items for further processing

**How to use:**
1. Import the workflow JSON below into your n8n instance
2. In the **"Prepare Input"** node, replace `YOUR_TELEGRAM_SESSION_STRING` and `https://t.me/YOUR_GROUP_NAME` with your values
3. In the **"Start Apify Actor Run"**, **"Poll Run Status"** and **"Fetch Results"** nodes, replace `YOUR_APIFY_API_TOKEN` with your Apify API token
4. Click **Execute workflow**

<details>
<summary>📋 Click to expand n8n workflow JSON</summary>

```json
{
  "name": "Apify Telegram Group Scraper",
  "nodes": [
    {
      "parameters": {},
      "id": "2a3fee4f-80f5-4e7c-bdcc-313fdae9e5f0",
      "name": "Start",
      "type": "n8n-nodes-base.manualTrigger",
      "typeVersion": 1,
      "position": [240, 208]
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {"id": "1", "name": "groupUrl", "value": "https://t.me/YOUR_GROUP_NAME", "type": "string"},
            {"id": "2", "name": "sessionString", "value": "YOUR_TELEGRAM_SESSION_STRING", "type": "string"}
          ]
        },
        "options": {}
      },
      "id": "883c6373-1b06-4318-abf6-7901297792df",
      "name": "Prepare Input",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [464, 208]
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.apify.com/v2/acts/opportunity-biz~telegram-group-scraper/runs",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [{"name": "Authorization", "value": "Bearer YOUR_APIFY_API_TOKEN"}]
        },
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "={{ { \"groupUrl\": $json.groupUrl, \"sessionString\": $json.sessionString, \"maxMembers\": 100 } }}",
        "options": {}
      },
      "id": "522fa726-97a7-4525-b329-c08ea2ec5d96",
      "name": "Start Apify Actor Run",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [688, 208]
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {"id": "1", "name": "runId", "value": "={{ $json.data.id }}", "type": "string"},
            {"id": "2", "name": "datasetId", "value": "={{ $json.data.defaultDatasetId }}", "type": "string"}
          ]
        },
        "options": {}
      },
      "id": "4088f728-0fbb-49fa-b28c-4cd4f04f1c38",
      "name": "Extract Run ID",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [912, 208]
    },
    {
      "parameters": {"amount": 10},
      "id": "45102349-2fae-44ab-84dc-3293b450c48b",
      "name": "Wait 10 Seconds",
      "type": "n8n-nodes-base.wait",
      "typeVersion": 1.1,
      "position": [1136, 208]
    },
    {
      "parameters": {
        "url": "={{ \"https://api.apify.com/v2/actor-runs/\" + $json.runId }}",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [{"name": "Authorization", "value": "Bearer YOUR_APIFY_API_TOKEN"}]
        },
        "options": {}
      },
      "id": "c92ad7aa-3e39-40f4-b335-500f55215389",
      "name": "Poll Run Status",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [1360, 208]
    },
    {
      "parameters": {
        "jsCode": "const status = $input.first().json.data.status;\nconst runId = $input.first().json.data.id;\nconst datasetId = $input.first().json.data.defaultDatasetId;\n\nif (status === 'SUCCEEDED') {\n  return [{ json: { status: 'SUCCEEDED', runId, datasetId } }];\n} else if (status === 'FAILED' || status === 'ABORTED' || status === 'TIMED-OUT') {\n  throw new Error('Actor run failed with status: ' + status);\n} else {\n  return [{ json: { status: 'RUNNING', runId, datasetId } }];\n}"
      },
      "id": "321e2301-d217-4f6c-a583-92b89454a857",
      "name": "Check Status",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [1584, 208]
    },
    {
      "parameters": {
        "jsCode": "const status = $input.first().json.status;\n\nif (status === 'SUCCEEDED') {\n  return [{ json: $input.first().json }];\n} else {\n  return [null, { json: $input.first().json }];\n}"
      },
      "id": "5cccde73-f7a7-48f9-ba01-871098776f92",
      "name": "Route By Status",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [1808, 208]
    },
    {
      "parameters": {
        "url": "={{ \"https://api.apify.com/v2/datasets/\" + $json.datasetId + \"/items?format=json\" }}",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [{"name": "Authorization", "value": "Bearer YOUR_APIFY_API_TOKEN"}]
        },
        "options": {}
      },
      "id": "603c2ed4-3984-4e7d-8333-617033c9ddc3",
      "name": "Fetch Results",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [240, 432]
    },
    {
      "parameters": {
        "fieldToSplitOut": "$json",
        "options": {}
      },
      "id": "ba249227-c91c-4763-8b21-960ee6c27123",
      "name": "Split Results",
      "type": "n8n-nodes-base.splitOut",
      "typeVersion": 1,
      "position": [464, 432]
    }
  ],
  "pinData": {},
  "connections": {
    "Start": {"main": [[{"node": "Prepare Input", "type": "main", "index": 0}]]},
    "Prepare Input": {"main": [[{"node": "Start Apify Actor Run", "type": "main", "index": 0}]]},
    "Start Apify Actor Run": {"main": [[{"node": "Extract Run ID", "type": "main", "index": 0}]]},
    "Extract Run ID": {"main": [[{"node": "Wait 10 Seconds", "type": "main", "index": 0}]]},
    "Wait 10 Seconds": {"main": [[{"node": "Poll Run Status", "type": "main", "index": 0}]]},
    "Poll Run Status": {"main": [[{"node": "Check Status", "type": "main", "index": 0}]]},
    "Check Status": {"main": [[{"node": "Route By Status", "type": "main", "index": 0}]]},
    "Route By Status": {"main": [[{"node": "Fetch Results", "type": "main", "index": 0}]]},
    "Fetch Results": {"main": [[{"node": "Split Results", "type": "main", "index": 0}]]}
  },
  "active": false,
  "settings": {"executionOrder": "v1"},
  "tags": []
}
```

</details>

---

## 🤖 MCP / AI Agent Ready

This Actor is fully compatible with **Model Context Protocol (MCP)**. Use it directly inside:
- **Claude** (via Apify MCP server)
- **n8n** (native Apify node)
- **Make** (via Apify HTTP module)
- **LangChain / LlamaIndex** (via Apify toolkit)

```
Tool: opportunity-biz/telegram-group-scraper
Input: { groupUrl, sessionString, maxMembers }
Output: Array of member objects
```

---

## ▶️ Run It Now

👉 **[apify.com/opportunity-biz/telegram-group-scraper](https://apify.com/opportunity-biz/telegram-group-scraper)**

Full documentation and setup guide available on the Apify Store page.

---

## 🤝 Support

Maintained by [opportunity-biz](https://apify.com/opportunity-biz). Open an issue here for bugs or feature requests — answered within 24 hours.
