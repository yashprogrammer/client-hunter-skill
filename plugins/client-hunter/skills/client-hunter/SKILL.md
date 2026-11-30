---
name: client-hunter
description: Find local businesses with good reviews and no website on Google Maps, build demo sites for the top 2 without asking which, and draft the outreach messages. Use when the user says "client hunter", "find bakeries/salons/etc. in <city> with no website", or "/client-hunter".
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

## 2. Pick the top 2 (never ask)
Always build for the top 2 leads. Do not ask which lead to build for, and do not wait for a go-ahead between finding the leads and building.
- Top 2 means the two highest review counts among the leads that passed the filter. On a tie, take the higher rating.
- Show the table, say in one line which two you are building and why, then start building at once.
- If only one lead passed, build that one. If none passed, say so and stop.
- If a top lead already has a demo, do not make a second page for it: give the existing link and update it only if needed.
- If the user names other businesses or a different number, follow that instead.
- Do not pause the build for choices you can make from these rules. If downloading photos needs the user's yes and you do not have it, finish and publish both pages using images you may already use (or original inline SVG art), then ask once at the end, covering both pages, and add the photos after a yes.

## 3. Build
Do this for each of the two leads. Build a one-page, mobile-first site for the business (use the frontend-design skill if available) and publish it as an Artifact so there is a link to open on a phone. Each business gets its own page, colours, facts and link.

For facts about the business, only use public listing details: name, address, hours, rating and review count, item names visible on the listing, the business phone number for the call button, plus listing photos only where the permission rules below allow them. Cost and time estimates follow the rules in the customer action section.
Never invent reviews, prices, awards, history or owner names. Leave any unknown section out.
Put a footer line: "Demo made for the owner of <name> using public listing details. Not yet approved."

### Customer action section (mandatory on every demo page)
A page that only describes the business is not finished. Every demo has at least one interactive section that helps its customer get something done.

**Think as the customer first.** Before building, write three lines and show them to the user: who opens this page and what has just happened to them, the questions they need answered (usually which option, how much, how long, when and where), and the action they take next. Design the section from those answers, for this business type. Do not reuse another trade's section.

**Shape of the flow:** the customer chooses a few things, sees an estimated cost and time that update as they choose, reads that the final figure comes from the business, then taps the call button right below. Keep it to 2 to 4 choices.

Starting points. Adapt them to what this business really offers:

| Business | Customer chooses | Summary shows |
| --- | --- | --- |
| Laptop or device repair | device, problem, visit day | estimated repair cost and time, hours that day, what can change them, what to do before coming |
| Car or bike rental | vehicle, number of days, pick-up location, start date | estimated total, how it was worked out, what the business must confirm |
| Bakery or cake shop | occasion, item, size, date needed | estimated price, usual notice needed, hours that day |
| Salon or spa | services, day, preferred time | estimated price and duration, hours that day |
| Clinic | reason for visit as general categories, day | consultation fee estimate, hours that day, what to bring. No diagnosis, treatment prices or medical advice |
| Coaching or classes | course, learner level, preferred timing | estimated fee and course length |

**Estimated cost and time (always show them)**
- Take each figure from the first of these that has it: (1) the owner; (2) figures the business has published (listing, menu, price list); (3) typical prices and times that other businesses or guides publish for the same job, in the same city if possible, otherwise the same country.
- For (3), research online and open each source page to confirm the figure is really on it: search summaries often get this wrong. Skip pages that contradict themselves, look auto-generated or are about a different job. Use ranges, not single prices, and say what a range assumes (for example "standard Full HD screen").
- Record every figure with its source link and the date checked in an `estimates-<trade>.md` file in the project. Tell the user which figures are market ones and how weak the sources are.
- Never make up a figure, recall one from memory or take one from a review. With no checked figure, or for "something else or not sure", show "Told when you visit" in that place only.
- Next to the figure say that it is only an estimate and that the final price is told when the customer visits (reword to fit the trade, for example "confirmed at pick-up"). For (3), also say there that it is not <Business>'s price list, and repeat that in the footer. Never present a market figure as this business's figure. Figures from (1) or (2) are still labelled as estimates, with their source.
- Keep the figures in one rates table in the page script, so the owner's own can replace them.
- Offer only vehicles, services or items the listing or the owner shows. If the list is unknown, ask what the customer needs and say the business confirms availability.
- General tips (what to do before a visit, what can change a cost) are fine when marked as general guidance. They must not claim anything about this business.

**Call to action, and no draft messages**
- Put the call to action directly under the estimate and its final-price line, before any tips: a call button (a `tel:` link to the business phone number on the public listing) and a directions button. Show the number as text too. Check the digits against the listing. Never use a number from anywhere else. With no listed number, use directions only.
- Do not put a draft message, call script, "what to say" box or copy-message button on the page.

**Make it useful**
- Use the listing's hours. Warn when the chosen day is closed or its hours are unclear.
- The section sends and stores nothing, and asks for no name, phone number or other personal detail.
- Make the page's main hero button lead to this section. It must work by touch and keyboard on a phone-width screen.
- The chat assistant's price and time answer points to this estimate and repeats that the final price is told at the visit.

**Before publishing**, try every choice: check each estimate against the sources file, any calculation, the final-price line, a closed day, the number in the call link and the directions link.

### Website proposals always include the chatbot
- Whenever the offer is a new website, the demo page also includes the simulated chat assistant. A website-only demo is not finished.
- Use `chat-widget.html` in this skill folder. Fill `{{VARS}}` with the page's own colours (all prefixed `--cb-`) and `{{CONFIG}}` with the business's facts, then paste it at the end of the page. Every class and id in it is prefixed `cb-`, so it cannot clash with the page.
- The assistant answers only from public facts used on the page (menu, hours, address, delivery, price range if public). Anything else goes to the fallback and a handoff card. Never invent prices, policies or lead times. For price or time questions, point to the page's estimate (see the customer action section).
- Include a "Play demo chat" scripted playback of 3 to 4 questions, ending with at least one handoff.
- Say it is simulated in the page's top strip, the assistant's header note and the footer ("no AI is running").
- Offer in the pipeline is "New website + AI chatbot". The outreach message mentions the assistant. Sites that already exist and have no assistant get the chatbot-only concept demo (a styled mock page plus the same widget).

### Logos (every demo page)
- Never copy or embed a business's real logo, wordmark artwork or other brand assets into a published demo page, even when the business has one. A page carrying the shop's exact logo reads as their official site, which these demos must never do. (Photos are covered separately under "Google Maps listing photos".)
- Instead make a small original placeholder mark as inline SVG (under 1 KB) in the shop's public colours, next to the shop's name in plain text. Keep it clearly different from the shop's real logo.
- Say so in the footer: "The logo is an original placeholder made for this demo, not the shop's own logo." Give the SVG a `role="img"` and an aria-label that says it is a placeholder.
- Do not use online logo makers: they need accounts, and their licence terms and downloads are not worth the risk for a demo. If the owner likes the demo and sends their own logo, swap it in for the final build.

### Google Maps listing photos (only with permission)
Use stock images by default. A listing photo may go on a demo page only when the user confirms permission for it first:
- A photo the business uploaded (the "By owner" tab, or credited to the business's name): the business owner's permission.
- A photo a customer posted: permission from both the business owner and the customer who took it.

Without that confirmation, do not download or embed listing photos. Do not ask the business or the customer yourself, and do not delay the build to get permission: publish with stock images. If the listing has photos worth asking about, tell the user after the build.

When permission is confirmed:
- Use 1 or 2 good photos (sharp, well lit, clearly this business), never more than 3. If none are good enough, use stock only. Do not use Street View images.
- Put each photo where it fits: a shop front next to the address and directions, an interior or work area in the hero or about section, a product or finished-work photo on the matching tile. Claim nothing the photo does not plainly show.
- Skip any photo with a recognisable face, phone number, document, screen showing personal details, vehicle number plate or someone else's watermark. Skip logo graphics and posters, and never crop a logo out of a photo: the placeholder-logo rule still applies.
- Only crop and resize. Never retouch or AI-alter a photo.
- Ask the user before downloading: say how many photos, from which listing and about what size. Save them in their own new folder, and size and embed them like stock images.
- Give each one alt text ending in "(photo from the shop's Google listing)" and a small visible "From Google listing" tag.
- Add a footer sentence that says who posted them. Shop photos: "Photos tagged From Google listing were uploaded by the shop to its Google Maps listing. They are used with permission and will be removed on request." Customer photos: "Photos tagged From Google listing were posted by customers on the shop's Google Maps listing. They are used with permission and will be removed on request." If the page has both, say so.
- These photos are not free-licence. Before the link is shared, tell the user which ones are on the page and which came from customers. Before a final build, check that the permission covers it.

### Stock images (every slot without a listing photo)
- Add appropriate stock photos so the page does not look empty: one hero or lead image plus an image for each main product or service tile (3 to 5 images in total, counting any listing photos).
- Source: Unsplash only (free licence). Find them by running the search in the browser pane, for example `https://unsplash.com/s/photos/<topic>`, and read the `images.unsplash.com/photo-...` URLs from the page. Pick photos whose subject matches the business (a cake for a cake shop, not a generic cafe).
- Download each one at about 640 to 800 px wide, JPEG quality about 60 (`?w=800&q=62&fm=jpg&fit=crop`), into its own new folder. Never run or open anything in it other than as an image. Keep every image under about 130 KB.
- Embed them in the page as base64 `data:image/jpeg;base64,...` URIs. Artifact pages block external image hosts, so a hot-linked image shows nothing. Keep the page well under 1 MB so it can still be previewed locally.
- Give every image meaningful alt text ending in "(stock photo)" and a small visible "Stock photo" tag on the image.
- Add this sentence to the page footer: "Photos are free-licence stock images from Unsplash, used for illustration. They are not the shop's own products." If the page also has listing photos, start it with "Photos tagged Stock photo are" in place of "Photos are".
- Never present a stock photo as the business's own product, staff, shop front or work. Never copy photos, logos or text from the business's own site or social accounts (the only business photos allowed are listing photos used with permission, as above). Otherwise take only the shop's brand colours and tone.
- When the exact item has no good stock photo (for example a regional sweet), use the closest honest match, or no photo, and never claim a match.
- For a chatbot demo, the same rules apply to the page behind the assistant.

## 4. Write the messages
For each demo, draft a short, personal message (email version and a short chat version) that links the preview site, mentions the real rating and review count, and offers to put it on their own web address. Plain tone, no pressure, easy to say no. If the page uses listing photos, say so and offer to remove them. Say in one line what the customer action section lets their customers do. If any estimate is a typical market figure, say it is not their price and ask for their prices and timings.

Show the draft only. NEVER send anything.

## Rules
- Public information only. No scraping of personal phone numbers or emails beyond what the listing publicly shows, and do not contact anyone.
- Keep the demo moving. If a build runs long, say so, and if a pre-built site exists, share it while you finish.
