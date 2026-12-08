# Instagram Comment-to-DM Bot

> Comment a keyword on a reel, get a public reply and a DM, and get the link only after you really follow. Built only on Meta's official Instagram API.
> **This is a project showcase. The source code lives in a private repository.**

---

## The problem

"Comment LINK and we'll DM it to you" campaigns are usually run by hand or through paid third-party tools that need full access to the account. The business wanted its own tool on free tiers, using only Meta's official API, which marketing staff can run from a spreadsheet.

## What it does

1. **Someone comments a reel's keyword.** Upper or lower case and extra spaces are fine, and the keyword can sit inside a longer comment.
2. **Public reply.** The bot replies under the comment with one of a few reply options, picked at random so it doesn't look robotic.
3. **Follow gate.** It sends a private DM asking the person to follow first, with **Visit Profile** and **I'm following ✅** buttons.
4. **Follow check.** When they tap *I'm following ✅*, the bot checks whether they really follow:
   - **Not following:** a friendly "looks like you haven't followed us yet 👀" with the same buttons again.
   - **Following:** the reel's final message, with up to three link buttons.
5. **Log.** Every step is written to a log tab.

## How it works

```text
 Instagram (comment / button tap)
        │  Meta webhook
        ▼
 Vercel serverless function  ── one file, the whole tool
        │  reads keywords, texts and accounts (cached ~1 min)
        │  writes the log
        ▼
 Google Sheet + small Apps Script web app (shared secret)
        │
        └─► Instagram API: public reply · DM with buttons · follow check
```

### Run from a spreadsheet

| Tab | What staff edit |
|---|---|
| **Keywords** | One row per reel: brand, reel link (or empty to match every post), keyword, public replies, follow-gate text, final DM and up to 3 buttons, On/Off |
| **Accounts** | Brand, Instagram account ID, username, On/Off. Never tokens. |
| **Settings** | Default texts used when a row leaves a field empty |
| **Log** | Filled in automatically |

Changes in the sheet are picked up within about a minute, with no redeploy.

### Multi-brand without code changes

A new brand is one row in the Accounts tab, one token in Vercel and its keyword rows. The function picks the right token by Instagram account ID.

## Security

- Access tokens, the app secret and the sheet secret live only in **Vercel environment variables**, never in the sheet, the code or chat.
- The sheet is private. The function talks to it through an Apps Script web app that needs a shared secret.
- The webhook is registered with a verify token known only to Meta and the function.
- Official Meta API only: no scraping and no third-party automation services.

## Platform limits it works within

- Meta allows **one private reply per comment, within 7 days** of the comment.
- Until Meta approves the app (App Review), it works only for people added as testers.
- Long-lived tokens last about 60 days and need refreshing.

## Stack

`JavaScript` · `Vercel serverless functions` · `Instagram Graph API / Messenger webhooks` · `Google Sheets` · `Google Apps Script`

## Related

- [Portfolio](https://z9mb83.github.io/portfolio/) · [GitHub profile](https://github.com/z9mb83)
