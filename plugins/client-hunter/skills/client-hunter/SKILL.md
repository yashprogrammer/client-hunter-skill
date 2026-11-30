---
name: client-hunter
description: Find local businesses with good reviews and no website on Google Maps, build one of them a demo site, and draft the outreach message. Use when the user says "client hunter", "find bakeries/salons/etc. in <city> with no website", or "/client-hunter".
---

# Client Hunter

Input: a business type and a city (default: bakeries in Bengaluru). If either is missing, use the default.

## 1. Find (visible in the built-in browser pane)
1. Open https://www.google.com/maps/search/<business type>+in+<city> with the built-in browser (`mcp__Claude_Browser__*` tools). Do not use curl or an API: the audience must see the browser work.
2. Scroll the results list. For each listing collect: name, area, rating, review count, and whether a "Website" button exists.
3. Open listings that look promising to confirm there is no website link.
4. Keep only listings with rating >= 4.3, reviews >= 50, and no website. Aim for 3 to 6.
5. Show a table: name, area, rating, reviews, website (yes/no). Save it to `leads.json` in the working directory.
6. If Maps shows a CAPTCHA, consent wall or sign-in wall: stop. Do NOT try to solve it. Say so and load `leads.json` from the last run instead ("here is what it found earlier today").

## 2. Pick
Ask the user which lead to build for. Do not choose silently. If they say "you pick", choose the highest review count.

## 3. Build
Build a one-page, mobile-first site for that business (use the frontend-design skill if available) and publish it as an Artifact so there is a link to open on a phone.

Only use public listing details: name, address, hours, rating and review count, item names visible on the listing.
Never invent reviews, prices, awards, history or owner names. Leave any unknown section out.
Put a footer line: "Demo made for the owner of <name> using public listing details. Not yet approved."

### Website proposals always include the chatbot
- Whenever the offer is a new website, the demo page also includes the simulated chat assistant. A website-only demo is not finished.
- Use `chat-widget.html` in this skill folder. Fill `{{VARS}}` with the page's own colours (all prefixed `--cb-`) and `{{CONFIG}}` with the business's facts, then paste it at the end of the page. Every class and id in it is prefixed `cb-`, so it cannot clash with the page.
- The assistant answers only from public facts used on the page (menu, hours, address, delivery, price range if public). Anything else goes to the fallback and a handoff card. Never invent prices, policies or lead times.
- Include a "Play demo chat" scripted playback of 3 to 4 questions, ending with at least one handoff.
- Say it is simulated in the page's top strip, the assistant's header note and the footer ("no AI is running").
- Offer in the pipeline is "New website + AI chatbot". The outreach message mentions the assistant. Sites that already exist and have no assistant get the chatbot-only concept demo (a styled mock page plus the same widget).

### Logos (every demo page)
- Never copy or embed a business's real logo, wordmark artwork, photos or other brand assets into a published demo page, even when the business has one. A page carrying the shop's exact logo reads as their official site, which these demos must never do.
- Instead make a small original placeholder mark as inline SVG (under 1 KB) in the shop's public colours, next to the shop's name in plain text. Keep it clearly different from the shop's real logo.
- Say so in the footer: "The logo is an original placeholder made for this demo, not the shop's own logo." Give the SVG a `role="img"` and an aria-label that says it is a placeholder.
- Do not use online logo makers: they need accounts, and their licence terms and downloads are not worth the risk for a demo. If the owner likes the demo and sends their own logo, swap it in for the final build.

### Stock images (every demo page, no exceptions)
- Add appropriate stock photos so the page does not look empty: one hero or lead image plus an image for each main product or service tile (3 to 5 in total).
- Source: Unsplash only (free licence). Find them by running the search in the browser pane, for example `https://unsplash.com/s/photos/<topic>`, and read the `images.unsplash.com/photo-...` URLs from the page. Pick photos whose subject matches the business (a cake for a cake shop, not a generic cafe).
- Download each one at about 640 to 800 px wide, JPEG quality about 60 (`?w=800&q=62&fm=jpg&fit=crop`), into its own new folder. Never run or open anything in it other than as an image. Keep every image under about 130 KB.
- Embed them in the page as base64 `data:image/jpeg;base64,...` URIs. Artifact pages block external image hosts, so a hot-linked image shows nothing. Keep the page well under 1 MB so it can still be previewed locally.
- Give every image meaningful alt text ending in "(stock photo)" and a small visible "Stock photo" tag on the image.
- Add this sentence to the page footer: "Photos are free-licence stock images from Unsplash, used for illustration. They are not the shop's own products."
- Never present a stock photo as the business's own product, staff, shop front or work. Never copy photos, logos or text from the business's own site or social accounts. Use the shop's brand colours and tone only.
- When the exact item has no good stock photo (for example a regional sweet), use the closest honest match, or no photo, and never claim a match.
- For a chatbot demo, the same rules apply to the page behind the assistant.

## 4. Write the message
Draft a short, personal message (email version and a short chat version) that links the preview site, mentions the real rating and review count, and offers to put it on their own web address. Plain tone, no pressure, easy to say no.

Show the draft only. NEVER send anything.

## Rules
- Public information only. No scraping of personal phone numbers or emails beyond what the listing publicly shows, and do not contact anyone.
- Finish in about 3 minutes of demo time. If the build runs long, say so and offer the pre-built site.
