# Client Hunter

A Claude skill for freelancers. Give it a business type and a city, for example `/client-hunter Find bakeries in Bengaluru with good reviews but no website.`

1. **Find.** Claude browses Google Maps in the Claude desktop app's built-in browser and keeps listings with good ratings and no website of their own.
2. **Pick.** It asks which lead to build for.
3. **Build.** It makes a mobile-first demo site from public listing details only, with labelled stock photos, an original placeholder logo and a simulated chat assistant.
4. **Write.** It drafts a short, low-pressure outreach message. It never sends anything.

## Install (Claude Code / Claude desktop app, Code tab)

```
/plugin marketplace add yashrootent/client-hunter-skill
/plugin install client-hunter@client-hunter
```

Or copy `plugins/client-hunter/skills/client-hunter/` into `~/.claude/skills/`. The folder must keep both `SKILL.md` and `chat-widget.html`.

Then start a new session and run `/client-hunter Find <business type> in <city> with good reviews but no website.`

## Needs
- The Claude desktop app, for the built-in browser pane.
- Optional: Google Sheets and Gmail connectors if you want to log leads and create drafts. Draft first, and only send emails you have read.

## Ground rules built into the skill
- Public listing information only. No invented reviews, prices or claims.
- Every demo is labelled as an unofficial concept that is not the business's site.
- The chat assistant is scripted and says so. No AI runs in it.
- Never copy a business's logo or photos. Check how the business wants to be contacted, and follow the anti-spam rules where you work.

MIT licensed.
