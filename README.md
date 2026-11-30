# Client Hunter

A Claude skill for freelancers. Give it a business type and a city, for example `/client-hunter Find bakeries in Bengaluru with good reviews but no website.`

1. **Find.** Claude browses Google Maps in the Claude desktop app's built-in browser and keeps listings with good ratings and no website of their own.
2. **Pick.** It takes the top 2 leads by review count without stopping to ask. If you name other businesses or a different number, it follows that.
3. **Build.** For each one it makes a mobile-first demo site with labelled stock photos, an original placeholder logo, a simulated chat assistant and a section for the business's customers: they choose a few options, see an estimated cost and time, then tap to call or get directions.
4. **Write.** It drafts a short, low-pressure outreach message for each demo. It never sends anything.

## Install (Claude Code / Claude desktop app, Code tab)

```
/plugin marketplace add yashprogrammer/client-hunter-skill
/plugin install client-hunter@client-hunter
```

Or copy `plugins/client-hunter/skills/client-hunter/` into `~/.claude/skills/`. The folder must keep both `SKILL.md` and `chat-widget.html`.

Then start a new session and run `/client-hunter Find <business type> in <city> with good reviews but no website.` If it isn't listed, try `/client-hunter:client-hunter`.

Installed it earlier from `yashrootent/client-hunter-skill`? Switch to this repo by running these in a terminal, then start a new session:

```
claude plugin marketplace remove client-hunter
claude plugin marketplace add yashprogrammer/client-hunter-skill
claude plugin install client-hunter@client-hunter
```

## Needs
- The Claude desktop app, for the built-in browser pane.
- Optional: Google Sheets and Gmail connectors if you want to log leads and create drafts. Draft first, and only send emails you have read.

## Ground rules built into the skill
- Facts about the business come from its public listing. No invented reviews, prices or claims.
- Cost and time figures are labelled as estimates. They come from the owner, the business's published figures or checked published sources. Market figures are marked as not the business's price list, and where no checked figure exists the page says "Told when you visit".
- Every demo's footer says it was made from public listing details and is not yet approved.
- The chat assistant is scripted and says so. No AI runs in it.
- Never copy a business's logo. Demos use stock photos. A Google Maps listing photo is used only with the business owner's permission, plus the customer's if a customer took it.
- Check how the business wants to be contacted, and follow the anti-spam rules where you work.

MIT licensed.
