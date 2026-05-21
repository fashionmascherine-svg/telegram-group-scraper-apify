# Telegram Group Members Scraper — Bio, Phone, Premium & More

Extract **all members** from any Telegram supergroup, including **bio, phone number, premium status, last seen, language code, and more**.

This is an **actively maintained** alternative to abandoned Telegram scrapers on the Apify Store. Built with [Telethon](https://github.com/LonamiWebs/Telethon) using the **Telegram User API** — the only API that gives you full access to group members and their complete profiles.

> **Pay-per-result pricing** — no monthly subscription. Pay only for what you use.

> ⚠️ **Important:** This Actor works only with **supergroups** — groups where you can see the member list inside the Telegram app. It does **not** work with broadcast channels (like @telegram or news channels). If you can tap "Members" in the group info screen, it will work.

---

## 📊 Output Example

![Telegram Group Scraper — real output sample](https://i.imgur.com/4wzl4Ib.jpeg)

*Real output from a live run — 500+ members extracted with username, phone, bio, premium status and last seen.*

---

## 🔑 Why User API — Not Bot API

Most Telegram scrapers on the market (including popular ones on this Store) are built on the **Telegram Bot API**. This Actor is fundamentally different: it uses the **Telegram User API** (MTProto), the same protocol used by the official Telegram app.

This is not a minor technical detail — it determines what data you can access:

| Capability | **Bot API** (other scrapers) | **User API** (this Actor) |
|---|---|---|
| List all group members | ❌ Bots cannot see the member list | ✅ Full member list |
| `bio` / profile description | ❌ Not accessible | ✅ Available with `fetchBio: true` |
| `phone` number | ❌ Not accessible | ✅ When visible by the user |
| `lastSeenStatus` | ❌ Not accessible | ✅ 5 distinct statuses |
| `isPremium` | ❌ Not accessible | ✅ |
| `isVerified`, `isScam`, `isFake` | ❌ Not accessible | ✅ |
| `langCode` | ❌ Not accessible | ✅ |
| `accessHash` (for direct messaging) | ❌ Not accessible | ✅ |
| `groupMembersCount` (accurate) | ❌ | ✅ via GetFullChannelRequest |

The Bot API was designed for building chatbots, not for data extraction. Telegram intentionally restricts bots from reading member lists to protect user privacy. The User API, used by the official Telegram clients, has no such restriction — it's how the app itself works.

**The practical result:** with this Actor you get a complete, enriched member dataset. With a bot-based scraper, you get a partial list with almost no profile data.

---

## ✨ What Makes This Different

| Feature | This Actor | Other scrapers |
|---|---|---|
| Based on User API (not Bot API) | ✅ | ❌ Usually Bot API |
| `bio` field (profile description) | ✅ `fetchBio: true` | ❌ Never available |
| `groupTitle` + `groupMembersCount` | ✅ | ❌ Usually missing |
| `lastSeenStatus` | ✅ | ❌ Usually missing |
| `isPremium` / `isVerified` / `isScam` | ✅ | ❌ Usually missing |
| `accessHash` (for direct contact) | ✅ | ❌ Usually missing |
| `scrapedAt` timestamp | ✅ | ❌ Usually missing |
| Exclude bots / deleted accounts | ✅ | ❌ |
| Resume from page (`startPage`) | ✅ | ❌ |
| **Auto-Resume on crash** (checkpoint) | ✅ | ❌ |
| **3 speed modes** (Fast / Balanced / Safe) | ✅ | ❌ |
| **Parallel bio fetching** (up to 10x faster) | ✅ | ❌ |
| **FloodWait auto-handling** | ✅ | ❌ |
| **Run statistics** (speed, elapsed, errors) | ✅ | ❌ |
| SOCKS5 proxy support | ✅ | ❌ |
| Agent layer (webhooks, diff, alerts) | ✅ | ❌ |
| MCP / AI Agent compatible | ✅ | ❌ |
| Clear error for broadcast channels | ✅ | ❌ |
| Actively maintained (2026) | ✅ | ❌ Last updated 7+ months ago |

### Speed Modes

| Mode | Bio speed (500 members) | Concurrency | Risk |
|---|---|---|---|
| ⚡ **Fast** | ~2 min | 10 parallel bios | Low-moderate |
| ⚖️ **Balanced** (default) | ~8 min | 5 parallel bios | Very low |
| 🛡️ **Safe** | ~20 min | 2 parallel bios | Minimal |

Without bio (`fetchBio: false`), all modes complete in roughly the same time (~30 seconds for 500 members).

### Auto-Resume (Checkpoint)

If your run is interrupted (timeout, crash, manual stop), the Actor saves progress every 200 members to Apify's key-value store. On the next run, if `enableResume: true`, it automatically picks up from where it left off — **no data lost, no need to restart from scratch**.

### Competitive Comparison

| Aspect | **data_dino/telegram-group-scraper** | **opportunity-biz/telegram-group-scraper (this Actor)** |
|---|---|---|
| Pricing | $15/month flat fee | Pay-per-result: **~$1 per 1,000 members** |
| Bio field | ❌ Not available | ✅ Parallel fetching, up to 10x faster |
| Phone numbers | ❌ Not available | ✅ When visible |
| Premium/Verified/Scam/Fake | Partial | ✅ All flags |
| Language code | ❌ | ✅ |
| Auto-resume on crash | ❌ | ✅ Checkpoint-based |
| Speed modes | ❌ | ✅ 3 modes (Fast/Balanced/Safe) |
| Flood wait handling | ❌ Crashes on rate limit | ✅ Automatic retry |
| Error messages | Generic | ✅ Detailed (broadcast channel, private group, etc.) |
| Success rate | ~11.5% | ✅ Robust error recovery |
| Agent mode (webhook) | ❌ | ✅ |
| MCP compatible | ❌ | ✅ |
| Last updated | Dec 2025 | Actively maintained |

> 💡 **Our pricing advantage:** At $1/1,000 members, scraping 10,000 members costs ~$9. With data_dino at $15/month, you pay $180/year even if you only run once. Our model is cheaper for low-to-medium frequency use.

---

## 🚀 Use Cases

- **Lead generation** — export members of niche crypto, trading, or marketing groups
- **Community analysis** — understand group demographics and activity levels
- **Sales outreach** — find premium members and verified accounts in your industry
- **AI Agent workflows** — MCP-compatible for use in LangChain, n8n, and similar tools
- **Research** — track group growth over time using `groupMembersCount` + `scrapedAt`

---

## 📋 Input

| Field | Type | Required | Description |
|---|---|---|---|
| `groupUrl` | string | ✅ | Group @username or t.me/... link (**supergroup only**) |
| `sessionString` | string | ✅ | Telethon StringSession (generate locally, see below) |
| `maxMembers` | integer | — | Max members to extract (default: 1000, max: 50000) |
| `startPage` | integer | — | Start page to resume interrupted runs (default: 1). Ignored if `enableResume: true` |
| `enableResume` | boolean | — | Auto-save progress every 200 members and resume on restart (default: true) |
| `scrapingMode` | string | — | Speed/safety trade-off: `fast`, `balanced` (default), or `safe` |
| `fetchBio` | boolean | — | Fetch each member's bio. ⚠️ Slow: ~2–20 min per 500 members depending on mode. Default: false |
| `excludeBots` | boolean | — | Skip bot accounts (default: false) |
| `excludeDeleted` | boolean | — | Skip deleted accounts (default: true) |
| `proxyIp` | string | — | SOCKS5 proxy IP |
| `proxyPort` | integer | — | SOCKS5 proxy port |
| `proxyUsername` | string | — | Proxy username |
| `proxyPassword` | string | — | Proxy password |
| `webhookNotificationUrl` | string | — | [Agent mode] URL for structured JSON webhook after each run |
| `previousRunId` | string | — | [Agent mode] Previous run ID to diff against (detect new members) |
| `alertRules` | array | — | [Agent mode] Custom rules for keyword/trend alerts in webhook |

### fetchBio: performance by scraping mode

| Mode | 500 members w/ bio | Extra API calls | Ban risk |
|---|---|---|---|
| ⚡ Fast | ~2 minutes | 500 | Low-moderate |
| ⚖️ Balanced (default) | ~8 minutes | 500 | Very low |
| 🛡️ Safe | ~20 minutes | 500 | Minimal |
| Bio disabled | ~30 seconds | 0 | None |

Enable `fetchBio` only when you specifically need profile descriptions (e.g. for lead qualification or persona analysis).

### scrapingMode explained

| Mode | Page delay | Bio concurrency | Bio delay | Best for |
|---|---|---|---|---|
| `fast` | 0.5s | 10 | 0.3s | Small groups, low ban risk |
| `balanced` | 1.0s | 5 | 1.0s | Most use cases (default) |
| `safe` | 2.0s | 2 | 2.0s | Large groups, sensitive accounts |

Without `fetchBio`, the mode only affects the delay between pages (0.5s / 1.0s / 2.0s).

---

## 🔐 How to Get Your Credentials (5 minutes, one time only)

This Actor requires three values: `api_id`, `api_hash`, and `sessionString`. You only need to do this **once** — the session string never expires unless you explicitly log out.

### Step 1 — Get your API ID and API Hash (2 minutes)

1. Open [my.telegram.org](https://my.telegram.org) in your browser
2. Log in with your Telegram phone number (you'll receive a confirmation code in the Telegram app)
3. Click **"API development tools"**
4. Fill in the form — App title and Short name can be anything (e.g. `MyApp` / `myapp`)
5. Click **"Create application"**
6. You will see your **`api_id`** (a number like `12345678`) and **`api_hash`** (a string like `a1b2c3d4e5f6...`)

Copy both values and keep them safe. You'll paste them into the script below.

> ⚠️ Do not share your `api_id` and `api_hash` publicly. They are tied to your Telegram account.

### Step 2 — Generate your Session String (2 minutes)

You need Python installed on your machine. If you don't have it, download it from [python.org](https://www.python.org/downloads/) — the installer takes about 2 minutes.

**Install Telethon** (run once in your terminal / command prompt):

```bash
pip install telethon
```

**Create a file** called `gen_session.py` and paste this code:

```python
import asyncio
from telethon import TelegramClient
from telethon.sessions import StringSession

API_ID   = 12345678      # ← replace with your api_id
API_HASH = 'your_hash'   # ← replace with your api_hash

async def main():
    async with TelegramClient(StringSession(), API_ID, API_HASH) as client:
        print("\n" + "="*60)
        print("✅ Your session string (copy everything between the lines):")
        print("="*60)
        print(client.session.save())
        print("="*60 + "\n")

asyncio.run(main())
```

**Run it:**

```bash
python gen_session.py
```

Telegram will ask for your phone number and then send a confirmation code to your Telegram app. After you enter it, the script prints your session string — a long string starting with `1BV...` or similar.

**Copy the entire session string** and paste it into the `sessionString` field in the Actor input.

### Step 3 — Paste into Actor input

- `sessionString` → paste the long string from Step 2
- `groupUrl` → paste the @username or t.me/... link of the group you want to scrape
- All other fields are optional

That's it. Click **Run** and your dataset will be ready in seconds.

> ✅ **The session string never expires.** You generate it once and reuse it for every future run. It only becomes invalid if you manually log out from that session in Telegram Settings → Devices.

### How to check if a group is a supergroup

Open the group in the Telegram app → tap the group name → if you see a **"Members"** section with a list of users, it's a supergroup and this Actor will work. If you only see a subscriber count with no member list, it's a broadcast channel and this Actor cannot scrape it.

---

## 📦 Output Fields

Each item in the dataset contains:

```json
{
  "id": "202577853",
  "accessHash": "-2127225199806290195",
  "firstName": "Pavel",
  "lastName": "Tsyganov",
  "username": "Tsyganov_pro",
  "usernames": [],
  "phone": null,
  "langCode": null,
  "lastSeenStatus": "UserStatusRecently",
  "bio": "Crypto trader | Telegram signals",
  "isBot": false,
  "isPremium": false,
  "isVerified": false,
  "isDeleted": false,
  "isScam": false,
  "isFake": false,
  "isRestricted": false,
  "photoId": "870065253985134518",
  "photoDcId": 2,
  "groupTitle": "Crypto Live Feed",
  "groupMembersCount": 4821,
  "scrapedAt": "2026-03-12T09:42:00Z"
}
```

> **Note:** `bio` is only populated when `fetchBio: true`. All other fields are always present.

### Run Statistics

After every run, the Actor saves performance statistics to the key-value store under the `__STATS__` key. You can retrieve them for monitoring:

```json
{
  "elapsed_seconds": 45.2,
  "speed_members_per_min": 1327.0,
  "total_scraped": 1000,
  "bios_fetched": 0,
  "flood_waits_handled": 0,
  "errors_encountered": 0,
  "speed_mode": "balanced",
  "group_title": "Crypto Live Feed",
  "group_members_count": 4821,
  "scraped_at": "2026-03-12T09:42:00Z",
  "validated_count": 985
}
```

---

## ⚙️ Technical Notes

- Built with **Python 3.11** and **Telethon** — no Apify SDK (avoids SDK conflicts)
- Uses **User API** (MTProto + StringSession), not a bot token — required to read group members and profile data
- `groupMembersCount` fetched via `GetFullChannelRequest` — accurate even as a non-admin member
- Works only on **supergroups**, not broadcast channels
- `bio` is fetched via a separate `GetFullUser` call per member — enable with `fetchBio: true`
- **Parallel bio fetching** — uses `asyncio.Semaphore` for controlled concurrency (up to 10 simultaneous requests in Fast mode)
- **FloodWait handling** — `FloodWaitError` is caught automatically, the Actor waits the required time and retries. No crashes on rate limits.
- **Checkpoint auto-resume** — progress saved every 200 members to Apify KV store. If the run is interrupted, set `enableResume: true` to continue from the last checkpoint.
- **Error messages** — specific errors for broadcast channels, private groups, invalid usernames, expired invite links, and admin-only groups
- Supports **SOCKS5 proxy** for IP rotation or geo-restricted access
- If a group has privacy restrictions, some members may not be visible — this is a Telegram limitation

---

## 💳 Pricing

- **Model:** Pay-per-result (PAY_PER_EVENT)
- **Price:** $1.00 per 1,000 members extracted
- **Example:** Scraping 10,000 members costs ~$9.00

### vs Competitors

| Actor | Model | 10k members cost | Notes |
|---|---|---|---|
| **This Actor** | Pay-per-result | **~$9** | No recurring fees |
| data_dino/telegram-group-scraper | $15/month | $15 (or more if >1 month) | Flat fee regardless of usage |
| i-scraper/telegram-groups-scraper | $0.0003/msg | N/A | Scrapes messages, not members |
| mikolabs/telegram-group-scrapers | $0.02/msg | N/A | Scrapes messages via web preview |

> Much cheaper than flat-rate competitors charging $25/month regardless of usage. Pay only for the data you need.

---

## 🤝 Support & Maintenance

This Actor is **actively maintained** by [opportunity-biz](https://apify.com/opportunity-biz). Issues are answered within 24 hours. If you find a bug or need a feature, open an issue on GitHub.
