# Homesly Chatbot Implementation

Per-hotel website chat for the Homesly Stays group in GoHighLevel (GHL).
Status as of **16 Nov 2026**. Operator: Mubashir Ahmed (support@homeslystays.com).
Team status page: https://claude.ai/artifact/1Gov8jHewZ9uGWfdCBa1ah (private until shared).

> This document holds no API keys, tokens, passwords, Wi-Fi details or door/key-safe codes. Keep it that way.

---

## 1. Summary

- **7 websites live**: Station, Woodman, Park, George, Central, Coach House, plus the group site homeslystays.com.
- Each hotel site has its **own Live chat widget**, answered on Auto-Pilot by **that hotel's own concierge**, which uses only that hotel's knowledge base.
- A guest's first chat triggers **one notification email** to support@homeslystays.com, sent from **that hotel's own address**. Repeat chats within 24 hours are suppressed.
- All seven sites passed a desktop test and a phone-width (390px) test: bubble above WhatsApp, chat opens, correct hotel answers.
- **County and Hampton went live on 13 Nov** (bubble aligned like George on 15 Nov), so **9 websites are now live**. Their live-chat email alert still needs one real test chat each.
- **Berwick (decided 10 Nov, Option A):** Berwick guests use homeslystays.com, which the shared Homesly Hotels concierge answers. The dedicated Berwick concierge stays Off.
- **SMS is not connected in either sub-account.** The shared concierges cover Facebook and Instagram only, as configured. Email was deliberately left off.

---

## 2. Sub-accounts

| Sub-account | Location ID | Hotels |
|---|---|---|
| Homesly Stays Ltd | `G6ABU3lQJ7pCBvmmZNek` | Station, Woodman, Park, George, County |
| Homesly Hotels | `TXL1QCJ8jeWbPLHMRqBL` | Berwick, Central, Coach House, Hampton (+ homeslystays.com) |

Rule: a hotel's widget, concierge and notification workflow live in the sub-account that holds that hotel's **sending domain**.

---

## 3. All nine hotels

| # | Hotel | Sub-account | Website | Chat status | Concierge (agent ID) | Widget ID |
|---|---|---|---|---|---|---|
| 1 | The Station Hotel, Portsoy | Stays Ltd | stationhotelportsoy.co.uk | ✅ Live | Station Hotel Portsoy Concierge `AExXpAulJzc85smtaISK` | `6ae7a17befad0ef7c0ce34b2` |
| 2 | The Woodman Inn, Burneston | Stays Ltd | thewoodmaninnburneston.com | ✅ Live | Woodman Inn Concierge `znX22TtRJunsnVc5vUta` | `6ae7ae5e03d93fc5216a6d5c` |
| 3 | The Park Hotel, Montrose | Stays Ltd | theparkhotelmontrose.co.uk | ✅ Live | Park Hotel Montrose Concierge `mT8MBaGV6eAEDH64KQIe` | `6ae7b510efad0ef7c0d30013` |
| 4 | The George Hotel, Montrose | Stays Ltd | thegeorgehotel.uk | ✅ Live | George Hotel Montrose Concierge `x1XegJ2TZSERXnUAgnHh` | `6ae8893f4a1ccfe789be9c30` |
| 5 | The County Hotel, Selkirk | Stays Ltd | countyselkirk.com | ✅ Live 13 Nov | County Hotel Selkirk Concierge | `6af71067bb88e6f2bb3273bc` |
| 6 | Central Hotel, Gloucester | Homesly Hotels | centralhotel.uk | ✅ Live | Central Hotel Gloucester Concierge `4AhoUB3kFQUbYb1JJHDJ` | `6ae8c1a2e1c22f053e09727f` |
| 7 | The Coach House, Otterburn | Homesly Hotels | coachhouseotterburn.co.uk | ✅ Live | Coach House Otterburn Concierge `PJeiIUZeTbRZqhTCyfWf` | `6ae99c57395ef6b4892784c6` |
| 8 | Homesly Guest Rooms, Berwick | Homesly Hotels | (served by homeslystays.com) | ✅ Covered by the shared concierge on homeslystays.com (Option A, 10 Nov); own agent Off | Berwick Concierge `32Wkg2MakTnA1VNf0mX0`, **Off** | — |
| 9 | The Hampton Hotel, Llandrindod Wells | Homesly Hotels | thehamptonhotel.co.uk | ✅ Live 13 Nov | Hampton Hotel Llandrindod Wells Concierge | `6af73a5ff31f8c02e67c3761` |
| — | homeslystays.com (group site) | Homesly Hotels | homeslystays.com | ✅ Live | Homesly Hotels AI Concierge (shared) `uNRNlv4oAycvcNAsQOvj` | `6ae89ac824d3703ff0e12b91` |

---

## 4. Agents

All active agents run **GPT 4.1** on **Auto-Pilot**.

| Agent | ID | Sub-account | Mode | Channels |
|---|---|---|---|---|
| Station Hotel Portsoy Concierge | `AExXpAulJzc85smtaISK` | Stays Ltd | Auto-Pilot | Live chat: Station widget only |
| Woodman Inn Concierge | `znX22TtRJunsnVc5vUta` | Stays Ltd | Auto-Pilot | Live chat: Woodman widget only |
| Park Hotel Montrose Concierge | `mT8MBaGV6eAEDH64KQIe` | Stays Ltd | Auto-Pilot | Live chat: Park widget only |
| George Hotel Montrose Concierge | `x1XegJ2TZSERXnUAgnHh` | Stays Ltd | Auto-Pilot | Live chat: George widget only |
| Homesly Stays Ltd AI Concierge (shared) | `E22vnUM44PdBMgZ5Ij00` | Stays Ltd | Auto-Pilot | Facebook, Instagram; Live chat narrowed to the "Homesly Stays Website Chat" widget. **SMS not connected.** Email off |
| Central Booking Assistant (old) | `C6xCNTIOxy7lPvNxeZSD` | Stays Ltd | Off | none |
| Central Hotel Gloucester Concierge | `4AhoUB3kFQUbYb1JJHDJ` | Homesly Hotels | Auto-Pilot | Live chat: Central widget only |
| Coach House Otterburn Concierge | `PJeiIUZeTbRZqhTCyfWf` | Homesly Hotels | Auto-Pilot | Live chat: Coach House widget only |
| Homesly Hotels AI Concierge (shared) | `uNRNlv4oAycvcNAsQOvj` | Homesly Hotels | Auto-Pilot | Facebook, Instagram; Live chat on the homeslystays.com widget only. **SMS not connected.** Email off |
| Berwick Concierge | `32Wkg2MakTnA1VNf0mX0` | Homesly Hotels | Off (by decision, Option A) | none |
| Homesly Hotels Booking Assistant (old) | `EXMyNXYc11xWdhA7lqMk` | Homesly Hotels | Off | none |

Every hotel concierge prompt follows the same structure:
- Personality, Goal and Core Identity sections
- an opening line of "Hi! I'm the Concierge for <Hotel>. How can I help with your stay?"
- a **one-property rule**: answer only from this hotel's KB, and never list the other hotels unless the guest asks

The internal nine-hotel portfolio map is never recited to guests.

---

## 5. Widgets and installs

All hotel widgets are **Live chat** type. Only Live chat widgets can be selected in the workflow trigger filter "Live chat is"; All-in-one widgets can't be filtered.

| Site | Widget | Branding (primary / accent, avatar) | WordPress install |
|---|---|---|---|
| Station | `6ae7a17befad0ef7c0ce34b2` | #427054 / #C79A56, STATION logo | WPCode snippet #5725, Site Wide Footer; bubble offset 170px (WhatsApp sits higher) |
| Woodman | `6ae7ae5e03d93fc5216a6d5c` | #084A34 / #BF943A, gold leaf & acorn | WPCode Header & Footer → Footer (snippet #5408 inactive) |
| Park | `6ae7b510efad0ef7c0d30013` | #1B2A5C / #C9A54C, building crest | WPCode snippet #2138 |
| George | `6ae8893f4a1ccfe789be9c30` | #333333 / #890B1A, THG monogram | WPCode snippet #923 |
| homeslystays.com | `6ae89ac824d3703ff0e12b91` | #4C1B6B, Homesly logo | WPCode snippet #1110. Old All-in-one widget `6ae25bedaf8e5d4271a08734` unassigned but kept. Title "Homesly Stays Concierge" and Homesly welcome intro set 10 Nov |
| Central | `6ae8c1a2e1c22f053e09727f` | #113D48 / #1CA8CB, building on white | WPCode snippet #518 |
| Coach House | `6ae99c57395ef6b4892784c6` | #4E7F86 / #9BBDC4, stag head on white | WPCode Header & Footer → Footer (snippet #5516 inactive). GHL bubble hidden; the site's own launcher "Chat via Live Chat" opens it. WhatsApp option kept |

**Snippet pattern:**
- The GHL loader script.
- A small script that adds a `<style>` into the widget's Shadow DOM:
  - lifts the bubble (`.lc_text-widget--bubble`) 70px above the site's WhatsApp button (usually `bottom: 130px`)
  - drops it to `bottom: 20px` while the chat window is open (`.lc_text-widget--active`), so the window fits on screen
- **Coach House variant:** hide the GHL bubble, and have the site launcher's "Chat via Live Chat" call `window.leadConnector.chatWidget.openWidget()`.

---

## 6. Notification workflows

All **Published**. Every one has the sender domain set explicitly, never "All domains".

| Workflow | Sub-account | Trigger widget | Tags | Sender (From) |
|---|---|---|---|---|
| Station Hotel – Chat Notification | Stays Ltd | Station | `source-station`, cooldown `chat-notified-station` | reception@bookings.stationhotelportsoy.co.uk |
| Woodman Inn – Chat Notification | Stays Ltd | Woodman | `source-woodman`, `chat-notified-woodman` | Woodman Inn - Burneston <enquiries@bookings.woodmaninnpub.com> |
| Park Hotel – Chat Notification | Stays Ltd | Park | `source-park`, `chat-notified-park` | reception@bookings.theparkhotelmontrose.co.uk |
| George Hotel – Chat Notification | Stays Ltd | George | `source-george`, `chat-notified-george` | reception@mail.thegeorge-montrose.co.uk |
| Homeslystays – Chat Notification (`3d36b3fe-…`) | Homesly Hotels | homeslystays.com | `chat-widget-lead` | Homeslystays Guest Rooms <noreply@bookings.homeslystays.com> |
| Central Hotel – Chat Notification (`f8208e8d-…`) | Homesly Hotels | Central | `source-central`, `chat-notified-central` | Central Hotel Gloucester <noreply@bookings.centralhotel.uk> |
| Coach House – Chat Notification (`20acb890-…`) | Homesly Hotels | Coach House | `source-coachhouse`, `chat-notified-coachhouse` | The Coach House Otterburn <reception@bookings.coachhouseotterburn.co.uk> |

Retired, now set to Draft:
- the old shared Stays Ltd chat workflow `bfa0ee8d-…`
- the old shared Homesly Hotels chat workflow `aaf8593e-…`
- the duplicate "Hampton Hotel – Website" in Stays Ltd `2e398308-…`

**Steps in each workflow:**
1. **Trigger:** Customer replied, where Reply channel = Live chat and Live chat is = <hotel widget>.
2. **Add tags:** `chat-widget-lead` and `source-<hotel>`.
3. **If/else:** continue only if the contact's tags don't include `chat-notified-<hotel>`.
4. **Add tag:** `chat-notified-<hotel>` (starts the 24h cooldown).
5. **Internal notification email** to support@homeslystays.com, from the hotel's address. It contains:
   - the contact's name, email and phone
   - a note that the AI concierge is handling the first replies
   - a link to the conversation in that sub-account
6. **Wait** 24 hours.
7. **Remove tag:** `chat-notified-<hotel>`.

---

## 7. Lead flow

1. A guest opens the chat on a hotel website and sends a message. GHL creates (or matches) a contact, by default named "Guest Visitor xxxxx".
2. That hotel's concierge replies within seconds on Auto-Pilot, from that hotel's KB only. If the KB lacks the answer, it offers to check with the team and asks for the guest's name and email.
3. The hotel's Chat Notification workflow tags the contact `chat-widget-lead` + `source-<hotel>`.
4. If no alert went out for this contact in the last 24 hours, one email reaches support@homeslystays.com from the hotel's own address, with a direct link to the conversation.
5. The team reviews the thread in GHL Conversations. They take over for bookings, prices, special requests, or anything the bot couldn't settle.
6. *(Planned)* Leads become Opportunities in a "Guest enquiries" pipeline (handover #15).

---

## 8. Bugs found and fixed

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | A Woodman chat sent its alert as "The County Hotel Selkirk" | The shared chat workflow had no widget filter, and its sender was "All domains", so GHL fell back to another warmed domain | Built per-hotel workflows filtered on each widget, with explicit sender domains; the old shared workflows are set to Draft |
| 2 | "Open the conversation" link in Homesly Hotels alerts opened the wrong sub-account | Those workflows were copied from Stays Ltd with its location ID in the link | Fixed in Central, Homeslystays and Coach House (now `TXL1QCJ8jeWbPLHMRqBL`) |
| 3 | homeslystays.com chats couldn't be filtered per widget | The old widget was All-in-one type, which the trigger filter doesn't support | New Live chat widget `6ae89ac8…`; the old one is unassigned |
| 4 | The "1." heading was missing from the numbered instructions in the concierge prompts | Formatting error copied into every prompt | Fixed in all 7 concierges |
| 5 | Two widgets were created as SMS/Email type by mistake (Woodman, Homesly Hotels) | Wrong card picked in the "New widget" dialog | Renamed UNUSED and deleted (with approval). Check for the Agent tab when creating a widget |
| 6 | WPCode snippets wouldn't save "Site Wide Footer" on Woodman and Coach House (reverted to Header and didn't output) | Site-specific WPCode quirk (Wordfence was also involved on Woodman) | Installed via Code Snippets → Header & Footer → Footer instead; unused snippets set inactive |
| 7 | Coach House launcher still linked the old chat.homeslygroup.co.uk bot | Pre-existing launcher template configuration | "Chat via Live Chat" rewired to GHL, and the launcher's `WEBCHAT_IFRAME_URL` set to empty (4 Nov) |
| 8 | Woodman greeting didn't save the first time | GHL editor didn't save that field | Re-saved and checked after a reload |
| 9 | Old Booking Assistants could answer the same channels as the new concierges | Legacy agents still on | Switched Off, channels removed |

---

## 9. Open items

| Item | What's needed | Owner |
|---|---|---|
| ~~Berwick~~ ✅ Done 10 Nov | **Decided: Option A.** The shared concierge stays on homeslystays.com and covers Berwick; the Berwick concierge stays Off | Mubashir |
| ~~Berwick check-out time~~ ✅ 16 Nov | Confirmed 11:00 AM; FAQ added and tested (top match). Still replace the uploaded .docx: it says 10:00 PM and contains the Wi-Fi password | Mubashir |
| County & Hampton live-chat test | The widget's spam check blocked the automated test; send one real chat on each site and confirm the support@ email | Mubashir |
| MASTER template cleanup | Done 16 Nov for agents and KBs: only "Hotel Concierge - MASTER Template" plus "[TEMPLATE] Hotel Knowledge Base" remain. The 9 hotel/brand widgets and 2 test workflows were also deleted; one neutral widget "Hotel Chat - Template" is connected to the template concierge. The template's "Website Chat Bot Notification" now triggers on that widget and emails the client's own address (`{{location.email}}`); its Park Hotel sender was removed. For each new client, set the sender on their own domain | — |
| SMS | **Not connected in either sub-account.** Decide whether to buy or connect an LC phone number per sub-account, then add the SMS channel to the shared concierges | Mubashir (decision) |
| Facebook / Instagram in Homesly Hotels | Confirm which pages are connected to the shared concierge `uNRNlv4oAycvcNAsQOvj` | to confirm |
| ~~George check-out time~~ ✅ Done 10 Nov | FAQ "Check-out time is 11:00 AM." added to the George KB; tested in the concierge preview | — |
| Central family rooms | Add to the Central KB (bot couldn't answer) | to confirm |
| Coach House restaurant wording | The bot says "no full restaurant", but the site is branded "Hotel & Restaurant". Confirm, then fix the KB or the site | to confirm |
| ~~homeslystays.com widget title~~ ✅ Done 10 Nov | Title "Homesly Stays Concierge" and the new intro saved; checked on the live site | — |
| George & Park festive questions | Holding FAQ added 10 Nov ("being finalised; please contact the hotel"), which fills the 17-ask KB gap. GHL saved the same FAQ into the **Park** KB too; the Park concierge preview gives the holding answer (checked 10 Nov). Replace it in both KBs with real festive hours, Christmas Day dinner, menus and booking terms once confirmed | to confirm |
| Open KB gaps, Homesly Stays Ltd (checked 10 Nov, none answered) | • Woodman: "company VAT number for tax purposes" (asked 3×)<br>• Station: claiming commission for a group booking, and who to escalate to (3×)<br>• Berwick KB and Existing KB (same gap, 9×): property viewings, B&B pricing for 2 nights, opening hours, Berwick room prices, check-in on 25/26 Dec at the Woodman<br>Decide answers, or archive the gaps that shouldn't be answered (VAT, commission) | to confirm |
| Second George KB in Homesly Hotels | A "The George Hotel Montrose" KB appeared there on 9 Nov. The George concierge uses the Stays Ltd KB, not this one. Confirm its purpose or delete it | Mubashir |
| Real-phone check | Mobile was tested at 390px width in desktop Chrome; check once on an actual phone | to confirm |
| Test contacts | Delete the "Guest Visitor" test contacts created during setup (listed in the 3 Nov session). This is a permanent delete, so a person does it | Mubashir |
| Opportunities pipeline for leads | Handover #15: replicate the "Guest enquiries" pipeline in Homesly Hotels, plus the monetaryValue automation | to confirm |
| Welcome email workflows | Handover #8–11:<br>• Central: ready<br>• Coach House: needs the Cloudbeds sync to write to Homesly Hotels<br>• Hampton: needs its KB<br>• Woodman, County, Station, Park, George: need the County KB | to confirm |

---

## 10. How to add a new hotel

1. **Pick the sub-account** that holds the hotel's sending domain (`bookings.<hotel domain>`). The widget, agent and workflow all go there.
2. **Knowledge base:** upload the hotel's KB document in that sub-account. Snapshots copy structure only, not KB files, so check the KB isn't empty.
3. **Concierge:** create or reuse the hotel's agent:
   - GPT 4.1, Auto-Pilot
   - its own KB trigger
   - the standard prompt with the one-property rule
   - opening line "Hi! I'm the Concierge for <Hotel>. How can I help with your stay?"
4. **Branding:** take a dark primary colour (white text must stay readable on it) and an accent from the hotel's site or logo. Make a 300×300 avatar from the logo on a plain background.
5. **Widget:** Sites → Chat Widget → New → **Live chat**. If there's no Agent tab, you picked SMS/Email by mistake. Then:
   - Name it "<Hotel> Chat".
   - Appearances → custom theme: set the bubble, header, button and visitor-message colours to the primary, and the avatar border to the accent.
   - Set the welcome message, plus Chat window → Title & intro.
   - Widget customization → replace the avatar.
   - **Save.**
6. **Connect the concierge:** Agent → Deploy → Live chat → select only the new widget → Add channel (saves instantly).
7. **Notification workflow:** duplicate an existing "<Hotel> – Chat Notification" in the same sub-account and change:
   - the trigger's "Live chat is" widget
   - the `source-<hotel>` tag
   - the `chat-notified-<hotel>` tag, in **three** places: the If/else, "Set cooldown" and "Clear cooldown"
   - the email From name, From address, subject, site line, and the conversation link's location ID
   - in **Settings**: the sender domain (explicitly, never "All domains"), sender name and sender email

   Leave it as **Draft**; a person publishes it.
8. **Install on WordPress:** add a WPCode HTML snippet, Site Wide Footer, Active, using the snippet pattern in section 5.
   - Set the bubble offset: WhatsApp button height + 70px.
   - Reload the snippet to confirm the location stuck. If it reverts to Header, use Code Snippets → Header & Footer → Footer.
   - If the site has its own chat launcher, use the Coach House variant.
9. **Test, on desktop and at phone width:**
   - One loader on the page, with the right widget ID.
   - The bubble sits above WhatsApp.
   - The chat opens, and a hotel-specific question gets the right hotel's answer.
   - In GHL, only this hotel's workflow ran.
   - support@homeslystays.com received one email, from the hotel's own address.
10. **Tidy up:**
    - A person deletes the "Guest Visitor" test contact.
    - Add the hotel to this document, CLAUDE.md and the status page.
    - Record any KB gaps the test revealed.

---

## 11. Rules that apply throughout

- Workflows are built as Draft. They're published by Mubashir, or only on his explicit instruction for a named workflow.
- Every workflow's Settings must name the sender domain explicitly (see CLAUDE.md tech notes 1 and 3).
- Never put API keys, tokens, Cloudbeds keys, passwords, Wi-Fi details or door codes in this repo, chat or agent prompts.
- Permanent deletes (contacts, conversations) are done by a person, not by automation.

---

## Changes 10 Nov 2026

- **George KB** (Homesly Stays Ltd): added the FAQ "What time is check-out?" → "Check-out time is 11:00 AM." In the George concierge's preview chat, it now answers 11:00 AM.
- **homeslystays.com widget** `6ae89ac8…`:
  - title changed to "Homesly Stays Concierge"
  - intro changed to "Welcome to Homesly Stays - nine characterful hotels and inns across Scotland, England and Wales. Tell us where you're heading and we'll help you find the perfect stay."
  - checked on the live site
- **Berwick KB** (Homesly Hotels): checked only, not changed. The file still reads "10:00 PM as supplied; staff must verify before advising guests".
- **Berwick decision: Option A.** The shared concierge stays on homeslystays.com and the Berwick concierge stays Off.
- **Festive holding FAQ:** added to the George KB from the knowledge gap. GHL also saved it into the Park KB; the Park concierge preview gives the holding answer and offers to take contact details.
- **Open KB gaps** in Homesly Stays Ltd checked (Woodman, Station, Berwick, Existing KB); none answered yet. See section 9.
