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
| Free trial | First 1,000 members free |

> Much cheaper than flat-rate competitors charging $25/month regardless of usage.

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
