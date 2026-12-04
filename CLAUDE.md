# Homesly Stays — GHL CRM

Source: *Homesly GHL Build Handover* (30 Oct 2026). Operator: Mubashir Ahmed (support@homeslystays.com).

## ⚠️ ARCHITECTURE CHANGE — per-hotel sub-accounts (verified in GHL 3 Dec 2026)

**Every hotel now has its OWN GHL sub-account.** Another workstream built this (~early–22 Nov) without updating this file or the status page; the two-sub-account HUB/SPOKE sections below are **historical**. Mubashir's standing rule: **each hotel's workflows, widgets, agents and contacts live in that hotel's own sub-account.** Verify in GHL before building anything anywhere.

Sub-accounts seen in the switcher (3 Dec): The Coach House Otterburn (`jGdmVzEOBkWSarriZNSo`), The Central Hotel Gloucester, The County Hotel Selkirk, The George Hotel Montrose, The Hampton Hotel Llandrindod Wells, The Park Hotel Montrose, The Station Hotel Portsoy, The Woodman Inn Burneston (`CFSpZXchyM7WriZxh7jn`), Homesly Guest Rooms (Berwick), plus: Homesly Hotels – MASTER, the old Homesly Hotels (`TXL1QCJ8…`) and Homesly Stays Ltd (`G6ABU3lQ…`) (still holding old copies), and unrelated accounts (Hull Guest House, Test Hotel CRM, GHL Training, Menetalk, Cold Emails Homesly Properties, Homesly London).

**Coach House sub-account already holds (all Published):** Coach Hotel - Website (41 enrolled, updated 1 Dec); Coach House – Chat Notification; – Chat Lead Details; – **Cloudbeds reservations → GHL (Vamshi webhook)** (0 enrolled — see below); – **Facebook Lead Form (22 enrolled, updated 27 Nov — FB lead-form→GHL plumbing already works)**; – Guest review request; – Low rating review. Woodman's sub-account similarly has its own set (Golf Lead Published 26 Nov, guest auto-reply drafts 4 Nov). Assume every hotel sub-account has a parallel set.

**Per-hotel Cloudbeds webhook URLs (collected 3 Dec from each sub-account's "– Cloudbeds reservations → GHL (Vamshi webhook)" trigger).** All `https://services.leadconnectorhq.com/hooks/<locationId>/webhook-trigger/<id>`:

| Hotel | Location ID | Trigger id | Workflow status |
|---|---|---|---|
| Coach House | `jGdmVzEOBkWSarriZNSo` | `jHFeTJ1HH4sNNFzwQ8Og` | Published, 0 |
| Central | `i7vdHWX4MYQBCL8H7jUz` | `DTv9dfXUhYRD0u6Bf48L` | Published, 0 |
| Park | `EhRN4DwqHUrntZ6hUF3s` | `jw2kNTmeenZxiU2w0zeI` | **Draft**, 0 |
| Station | `XXHsv3hhDTB6L4UvPbZz` | `9c4836bc-893e-439f-aa63-4289f9e515e4` | Published, **2** (got 18 Nov tests — the only new-URL one Vamshi has hit) |
| Woodman | `CFSpZXchyM7WriZxh7jn` | `Ap7sjwIBDEeNLIw17vLa` | Published, 0 |
| County | `U8SPrnsOt5b0m4qqgu1D` | `BGjTzylg1OFimSH0Zn75` | Published, 0 |
| Hampton | `0K5AzFZytBqrBaaj4dmM` | `bEsXseBcLfjgPuvAWFyw` | Published, 0 |
| Berwick ("Homesly Stays –" workflow, Homesly Guest Rooms acct) | `5qFXZ1QCGuJ1MJ4UCM8m` | `DsdHQ2WASNtnwVuhbA84` | Published, 0 |
| George | `TMmNivgQCIUHvz6Jj3En` | — no Cloudbeds workflow in the sub-account | — |

⚠️ Trigger ids transcribed from screen: capital-I vs lowercase-l is ambiguous in GHL's font (risk in Coach House/Park/Woodman ids). Before go-live, copy each URL with the field's copy icon, or have Vamshi verify a test POST returns 200.

**Vamshi's console (chat.homeslygroup.co.uk/dashboard, seen 3 Dec):** conversations bot + Tools: Price Checker, **Stay Extensions** (pulls Cloudbeds live; drafts checkout thank-you / extension-offer emails; *pushes extension-offer + thank-you data to GHL*; its daily automation is **OFF**; hotels mapped: Central, Coach House, County, George, Hampton, **Hull**, Park, Station, Woodman — **no Berwick**), Revenue Insights, **Direct Edge** (direct-vs-OTA rate parity, WhatsApp price alerts, running), Role Play Coach. So his GHL pushes are reservations + extension offers + thank-you — ALL need repointing to per-hotel sub-accounts, not just reservations.

**Vamshi access sheet (Google/Excel, "Stay Extension – GHL access per hotel", prepared 25 Nov, seen 3 Dec):** one row per hotel with GHL account name, Location ID (matches the table above; MASTER = `YNNWf2vi4ed2xtRsWFDd`), a **private integration token per sub-account** (yellow cells, filled by Mubashir, secret — never in this repo), hotel website, and offer-email sender (new pattern `stay@<hotel>.guests.homeslystays.com`; some hotels use reception@bookings.<domain>). Includes Berwick (Homesly Guest Rooms). Instruction in sheet: push every guest into the hotel's own account, never into old Homesly Stays Ltd. ⚠️ Distinction that must be kept straight: the sheet's tokens = **API pushes** (stay-extension/thank-you data; contacts created this way do NOT fire workflows); reservations must go to the **inbound-webhook URLs** (table above) or the Cloudbeds workflows never run. Berwick open point: GHL access exists, but Berwick isn't mapped in Vamshi's Cloudbeds tooling — confirm whether Berwick is on Cloudbeds at all.

**Cloudbeds webhook migration gap (the one real break, 3 Dec):** Vamshi's sender still POSTs to the OLD workflows in Homesly Hotels/Stays Ltd (old Coach House copy got the 18 Nov tests; the new per-hotel workflow has 0 enrolled, "Fetch sample requests"). Needed from Vamshi, one change-set: (1) repoint each hotel's POST to that hotel's own sub-account workflow URL (Coach House: `https://services.leadconnectorhq.com/hooks/jGdmVzEOBkWSarriZNSo/webhook-trigger/jHFeTJ1HH4sNNFzwQ8C…` — copy the exact URL with the field's copy icon; same pattern per hotel from each workflow's Inbound-webhook trigger); (2) add `"promo_code"` to the payload. Payload as of 18 Nov: event, reservation_id, status, property, first_name, last_name, email, phone, check_in, check_out, room_type, adults, children, source, total, currency — **no promo field**. After switchover, retire the old copies.

**Booking→pipeline sync (3 Dec, Coach House pilot):** Vamshi's API import IS live into the per-hotel accounts (contact "Anne Goldie" created 3 Dec, tags incl. `cb-booked`, `booking-rateplan:facebook-campaign` — rate-plan tagging already gives FB-vs-website attribution; 8,602 contacts in Coach House). Gap found: direct bookers never reach the "Coach House – Website Enquiries" pipeline (enquiry workflows create cards; imports don't). Built **"Coach House – Cloudbeds booked → pipeline Booked"** (`36ac031c-5570-406b-afe7-6d2886a66e8e`, **Draft — Mubashir to publish**): trigger Contact Tag added `cb-booked` → Create/update opportunity in Coach House – Website Enquiries / Booked, name "{{contact.name}} - Coach Hotel - Cloudbeds booked", source blank (keeps enquiry source), value blank (no booking-total custom field exists yet — ask Vamshi to add one), status open, no duplicates, no backward moves. Booked guests get NO email yet (welcome-email workflow still unbuilt — next build). Replicate this pattern per hotel once proven.

## Rules

- **Every workflow you build stays as Draft. A human publishes.** Never click Publish or toggle a workflow to Published, even if asked to "finish" or "go live". Tell the user it's ready for review and leave publishing to them.
- Never write API keys, tokens, Cloudbeds keys, Wi-Fi network details/passwords, door/key-safe codes or any other credentials into this repo, this file, chat or agent prompts.
- In every workflow's Settings, set the Sender Domain explicitly. Never leave it on "All domains" (see Tech notes 1 & 3).
- Reply-to for all hotel teams: `support@homeslystays.com`.

## Current focus (4 Dec 2026)

**Park cutover (4 Dec, Mubashir's "yes fix park"):** investigation showed the 20 Nov per-hotel migration cut George over fully (new acct live, site on widget `6b0337cd…`, old Stays Ltd copies drafted) but left Park stranded: old Stays Ltd chat workflows drafted 20 Nov, new acct set never published ("awaiting approval" drafts built 4 Nov, draft-tested 26 Nov w/ test contacts), and the widget snippet REMOVED from theparkhotelmontrose.co.uk → no chat on Park site since ~20 Nov. Fixed 4 Dec: published in Park acct (`EhRN4DwqHUrntZ6hUF3s`): Chat Notification (sender bookings.theparkhotelmontrose.co.uk verified), Chat Lead Details, Website, Website alert emails (reviews + forms), FB Campaign, Low Rating Review Follow-up. Still Draft on purpose: Cloudbeds webhook (Vamshi not repointed), Guest review request (old Stays Ltd copy still Published & serving — flip the pair only after Vamshi stops old-acct pushes, else double emails), guest auto-replies E0–E7 (need content approval). **Next: reinstall widget on Park website** — Live chat widget "Park Hotel Montrose Chat" `6aff20f04c013122e27d6c81`, WPCode site-wide footer, 130px WhatsApp offset (snippet ready in session scratchpad). An unused "Park Hotel – All-in-one (Chat + WhatsApp)" widget also exists (23 Nov). Contact duplication across old/new accts (e.g. Craig Mcmitchell) = Vamshi dual-writing both pipes; ends when he kills the old push.

## Current focus (3 Dec 2026)

- **Coach House Otterburn (Homesly Hotels) is an active workstream again** — Mubashir flagged it 3 Dec; specifics to be confirmed next session. Likely candidates from the build queue: welcome email workflow (item 9, blocked on Vamshi's Cloudbeds sync write-to-HUB) and the unused Stays Ltd Coach House copies awaiting deletion OK.
- **GPT 4.1 retires 15 Dec** — all 10 live agents still run on it; replacement model not yet chosen.
- Mubashir now works across two machines (Windows PC + Mac). Claude Code chats do NOT sync between them; this repo (pushed to GitHub) is the shared state — keep it updated and push after each session.

---

## Sub-accounts & IDs

| Sub-account | Location ID | Role |
|---|---|---|
| Homesly Hotels | `TXL1QCJ8jeWbPLHMRqBL` | HUB: Berwick, Central, Coach House, Hampton |
| Homesly Stays Ltd | `G6ABU3lQJ7pCBvmmZNek` | SPOKE: Station, Woodman, Park, George, County |

**Shared AI Concierge agents** (Auto-Pilot, GPT 4.1, serve the parent site homeslystays.com):
- Homesly Hotels AI Concierge: `uNRNlv4oAycvcNAsQOvj`
- Homesly Stays Ltd AI Concierge: `E22vnUM44PdBMgZ5Ij00`

**Live chat widget on homeslystays.com:** Widget ID `6ae89ac824d3703ff0e12b91` (Live chat type, in Homesly Hotels), WPCode snippet #1110. The old All-in-one widget `6ae25bedaf8e5d4271a08734` is unassigned but kept.

---

## Chat widget deployment (as of 3 Nov 2026)

**Reply style (16 Nov, Mubashir):** no greeting, no self-introduction, no "How can I help?"; answer the question in the first sentence (one short line only if the guest just says hello). Applied to all 10 live agents by replacing the old "Open with: Hi! I'm the Concierge…" and "Use the guest's first name once" rules. The widget's own welcome bubble is unchanged. Note: GHL shows GPT 4.1 "Retires 15 Dec": pick a replacement model before then.

**Chat alerts to support@ (checked 16 Nov):** Central's workflow ran 10 times since 3 Nov; every "Notify team of new chat" step shows Success (To support@homeslystays.com, From noreply@bookings.centralhotel.uk). Repeat chats from the same guest within 24h are deliberately skipped. Mubashir confirmed none reached support@ (not in spam either). A "Send test mail" from the step arrived in mubashir@ but GHL sent it as `noreply@bookings.homeslystays.com`, and Email Services in Homesly Hotels lists only bookings.homeslystays.com. The test DID reach support@ (labelled "GHL Hotels Leads/homeslystays Guest Room" by a Gmail filter). GHL "Send test mail" always uses the default domain, so it doesn't test the hotel domain. Dedicated Domain page shows bookings.centralhotel.uk, coachhouseotterburn and thehamptonhotel all Active (Stage 1 warm-up, SSL issued); public DNS for bookings.centralhotel.uk matches the working homeslystays domain (SPF leadconnector + mailgun, DMARC p=none, mailgun MX). So the real alerts were most likely delivered and filed by a support@ Gmail filter (check All Mail / filters for from:bookings.centralhotel.uk). **Lead-details pilot (Central, 16 Nov):** (1) Central chat alert body now starts with "Guest's message: {{message.body}}" and notes a separate lead-details email follows. (2) New workflow "Central Hotel – Chat Lead Details" (`4c421298-731b-4966-bd43-e4401ab7fc8e`, Published): trigger Contact changed → Email has changed; If tags include `source-central` AND email is not empty → internal email to support@homeslystays.com from "Central Hotel Gloucester" <noreply@bookings.centralhotel.uk> (sender domain bookings.centralhotel.uk), subject "Lead details: {{contact.first_name}} {{contact.last_name}} - Central Hotel website chat". Re-entry allowed. Proven 16 Nov: Mubashir's test chat produced "Lead details: Mub - Central Hotel website chat" from noreply@bookings.centralhotel.uk. **Phone fix (16 Nov):** the phone line was blank because the guest typed an invalid number (09789687687), which GHL refuses to save. Fixes: (a) all 10 live agents have a new prompt section "Contact details (name, email, phone)": ask for the number with its country code, challenge invalid UK numbers, repeat it back in +44 format, and confirm the email; (b) a second trigger "Guest phone added" (Contact changed → Phone has changed) on the Central Lead Details workflow, so a phone saved after the email sends an updated lead-details email (if both are saved at once, the team may get two emails). **Rolled out to all 9 hotels (16 Nov):** every chat alert now includes "Guest's message: {{message.body}}" and mentions the separate lead-details email. Each hotel has a Published "<Hotel> – Chat Lead Details" workflow (triggers Email has changed + Phone has changed; If tags include `source-<hotel>` AND email not empty; email to support@ from the hotel's own name + domain, also set in workflow Settings). IDs: Homesly Hotels: Coach House `b2829755-e06a-4987-b99b-413b1f7595e7`, Hampton `b724281c-7c84-4881-b853-a2fc6c8c9f83`, Homeslystays `5fb6936c-2486-45ef-8745-24ea79c21622`. Stays Ltd: County `7694a352-1f78-407a-894b-0e233e5c20d8`, George `5775d0a2-5796-4565-b6cd-53887e903622`, Park `249a7138-261a-4592-a12b-63fe95303e82`, Station `4a7e8fac-9fa4-40c9-910a-55d2f107ae71`, Woodman `18398482-41af-4105-adc1-952eff3d367f`. Homeslystays alert (`3d36b3fe-…`) had no source tag, so its tag step now also adds a new tag `source-homeslystays`. **County alert fix:** "The County Hotel – Chat Notification" (`9698a31c-…`) was sending as "The Station Hotel Portsoy" from bookings.stationhotelportsoy.co.uk; now "The County Hotel Selkirk" <reception@bookings.countyselkirk.com> in both the step and Settings. Stays Ltd alert senders: George "The George Hotel Montrose" <reception@mail.thegeorge-montrose.co.uk>, Park "The Park Hotel Montrose" <reception@bookings.theparkhotelmontrose.co.uk>, Station "The Station Hotel Portsoy" <reception@bookings.stationhotelportsoy.co.uk>, Woodman "Woodman Inn - Burneston" <enquiries@bookings.woodmaninnpub.com>. Tidy-up done 17 Nov (Mubashir approved): deleted the unused Stays Ltd copies "Central Hotel Gloucester – Chat Notification", "Hampton Hotel – Chat Notification", "The Coach House – Chat Notification" (0 enrolments ever; restorable from GHL's Deleted tab for 30 days). Stays Ltd now has exactly 5 chat alerts (Station, Woodman, Park, George, County). Checked 17 Nov: Stays Ltd still has unused copies of the Homesly Hotels hotels: widgets "Central Hotel Gloucester Chat", "Hampton Hotel Llandrindod Wells Chat", "The Coach House Otterburn Chat"; Conversation AI agents "Central Hotel Gloucester Concierge", "Hampton Hotel Llandrindod Wells Concierge", "The Coach House Otterburn Concierge" (all Auto-Pilot); KBs "Central Hotel Gloucester", "Hampton Hotel Llandrindod Wells", "The Coach House Otterburn". Not deleted yet (awaiting OK). Also a "Homesly Guest Rooms Berwick" KB sits in Stays Ltd (left alone).

**MASTER templates (17 Nov, `YNNWf2vi4ed2xtRsWFDd`):** copied Central's two workflows and made them generic, both left as **Draft**:
- "Chat Notification - Template" (`b2ae3d60-f793-4db8-b20d-2ce93d3768c6`): trigger Customer replied + Live chat + widget "Hotel Chat - Template"; tags `chat-widget-lead` + `source-hotel`; 24h cooldown tag `chat-notified` (condition, set, clear); email to `{{location.email}}`, From blank (step + Settings), subject "New chat on the {{location.name}} website from {{contact.first_name}} {{contact.last_name}}", body includes "Guest's message: {{message.body}}" and link `https://app.gohighlevel.com/v2/location/{{location.id}}/conversations/conversations`.
- "Chat Lead Details - Template" (`4b21dce3-7478-4925-9c47-59db5c275057`): triggers Email has changed + Phone has changed; If tags include `source-hotel` AND email not empty; email to `{{location.email}}`, From blank, subject "Lead details: {{contact.first_name}} {{contact.last_name}} - {{location.name}} website chat".
Per client: rename `source-hotel`/`chat-notified` if wanted, set From name/email on the client's sending domain in step + Settings, then publish. The older MASTER "Website Chat Bot Notification" (`4ba76741-…`, Published, same widget) overlaps with the new alert template; publishing both would double-send. Why: Billy's 15 Nov alert went out as "Guest Visitor Sdsly" because he gave his name later.

**MASTER rollout templates (25 Nov, Sarah: "every functionality must be in MASTER, later rolled out to sub accounts"):** copied from Park/George/County with "Copy to sub-account", made generic, all **Draft**, From blank in step + Settings. New MASTER custom value `{{custom_values.hotel__review_page_url}}` (test value https://homeslystays.com/review/; set per hotel WITH trailing slash, the links append `#r=N&first=…`). New MASTER tags: `low rating`, `booked:cloudbeds`, `cloudbeds:cancelled`, `whatsapp-notified`, `wa_replied`, `fallback_sms_sent`. Opportunities use the MASTER "Guest enquiries" pipeline.
- "Guest review request (check-out day) - Template" (`94ce4e8b-54fd-4414-a926-49f352e4b00c`): Custom date reminder on Check-out Date, wait to 9am-12pm, skip emails containing "example", review email. Hotel name/phone/address = `custom_values.hotel_name` / `hotel__phone` / `hotel__address`; 5 star links + button = `hotel__review_page_url`. Guest wording needs Sudhir's sign-off.
- "Low rating review follow-up - Template" (`4a1161ec-3030-48be-bcb6-f685b0f29b0a`): inbound webhook (new URL per account) → create contact → tag `low rating` → opportunity Guest enquiries/New reply, source "Website review form" → note "Low rating review: N out of 5 - call guest".
- "Website alert emails (reviews + forms) - Template" (`290cc658-9bad-4e6e-9d69-f21424df992d`): inbound webhook → create contact → internal email to `{{custom_values.hotel__reservations_email}}` cc support@, subject/body from webhook `alert_subject`/`alert_body`.
- "Cloudbeds reservations to GHL (webhook) - Template" (`3ea324f6-6cbd-4c38-a189-26c35054be68`): webhook → create contact (name, email, phone, check-in/out) → tag `booked:cloudbeds` → Cancelled? → tag `cloudbeds:cancelled` / else opportunity Guest enquiries/Booked, value = webhook `total`, then remove cancelled tag. **The "Cancelled?" condition is EMPTY** (also in Park's live original `13a73a60-…`, Published, 0 enrolled, trigger has never received a sample), so every booking goes down the Booked path and cancellations are never tagged. Needs a sample webhook from Vamshi before the condition (status = cancelled) can be set.
- "WhatsApp Notification - Template" (`2a50cca6-e2fb-4a48-bc34-1c203e9e4b94`): Customer replied, channel WhatsApp → tags `whatsapp-lead` + `source-hotel` → 24h cooldown `whatsapp-notified` → email to `{{location.email}}` with `{{message.body}}` and `{{location.id}}` conversations link. Own cooldown tag so a website chat doesn't silence a WhatsApp alert.
- "Enquiry reply - WhatsApp first, SMS fallback - Template" (`bbafa147-e1ee-42f2-9f93-d66a8172222a`): wait for reply fixed from George's 2-minute test to **4 hours**; SMS fallback text uses `{{location.name}}`. WhatsApp template step is empty because MASTER has no WhatsApp subscription ($10/month, needs approval). Note the fallback fires when the guest doesn't REPLY within 4h, not when WhatsApp fails to deliver.
- "Website Forms (Table, Golf, Contact) - Template" (`22c04b31-1c95-4e86-b051-7ad2067ea956`): webhook → contact → opportunity Guest enquiries/New reply named "first name - {{location.name}} - form name" → tag `source-hotel` + webhook enquiry/source tags → email to `{{location.email}}`.
- "DUPLICATE (not used) - George review alert…" (`3428c4fb-7fd8-496a-8d08-58608e727656`): George's review alert copy; same job as the website-alert template but emails the contact. Left Draft; safe to delete.

**Per Mubashir: alerts must send from each hotel's own domain.** All three Homesly Hotels alert workflows are set to their own domain (Central noreply@bookings.centralhotel.uk; Coach House reception@bookings.coachhouseotterburn.co.uk; Hampton "The Hampton Hotel" noreply@bookings.thehamptonhotel.co.uk; Hampton's old "Central Hotel Gloucester" sender name fixed).

All active agents: GPT 4.1, Auto-Pilot. Every hotel widget is **Live chat** type (only Live chat widgets can be filtered in the workflow trigger "Live chat is"). Each hotel concierge answers Live chat on its own widget only. Each notification workflow: trigger Customer replied + Reply channel = Live chat + Live chat is = <widget>; tags `chat-widget-lead` + `source-<hotel>`; 24h cooldown tag `chat-notified-<hotel>`; one internal email to support@homeslystays.com; sender domain set explicitly. All Published.

### Homesly Stays Ltd
| Agent | ID | Mode | Channels | Widget | Website / install | Notification workflow (sender) |
|---|---|---|---|---|---|---|
| Station Hotel Portsoy Concierge | `AExXpAulJzc85smtaISK` | Auto-Pilot | Live chat (own widget) | `6ae7a17befad0ef7c0ce34b2` | stationhotelportsoy.co.uk, WPCode #5725 (bubble offset 170px) | Station Hotel – Chat Notification (reception@bookings.stationhotelportsoy.co.uk) |
| Woodman Inn Concierge | `znX22TtRJunsnVc5vUta` | Auto-Pilot | Live chat (own widget) | `6ae7ae5e03d93fc5216a6d5c` | thewoodmaninnburneston.com, WPCode Header & Footer → Footer (snippet #5408 inactive) | Woodman Inn – Chat Notification (enquiries@bookings.woodmaninnpub.com) |
| Park Hotel Montrose Concierge | `mT8MBaGV6eAEDH64KQIe` | Auto-Pilot | Live chat (own widget) | `6ae7b510efad0ef7c0d30013` | theparkhotelmontrose.co.uk, WPCode #2138 | Park Hotel – Chat Notification (reception@bookings.theparkhotelmontrose.co.uk) |
| George Hotel Montrose Concierge | `x1XegJ2TZSERXnUAgnHh` | Auto-Pilot | Live chat (own widget) | `6ae8893f4a1ccfe789be9c30` | thegeorgehotel.uk, WPCode #923 | George Hotel – Chat Notification (reception@mail.thegeorge-montrose.co.uk) |
| Homesly Stays Ltd AI Concierge (shared) | `E22vnUM44PdBMgZ5Ij00` | Auto-Pilot | Facebook, Instagram; Live chat narrowed to "Homesly Stays Website Chat"; **SMS not connected**; Email off | — | — | old shared workflow `bfa0ee8d-…` = Draft |
| Central Booking Assistant (old) | `C6xCNTIOxy7lPvNxeZSD` | Off | none | — | — | — |
| County Hotel Selkirk Concierge | (built 13 Nov) | Auto-Pilot | Live chat (own widget) | `6af71067bb88e6f2bb3273bc` | countyselkirk.com, WPCode site-wide footer + George-style bubble offset (live, checked 16 Nov) | County – Chat Notification (bookings.countyselkirk.com), Published |

### Homesly Hotels
| Agent | ID | Mode | Channels | Widget | Website / install | Notification workflow (sender) |
|---|---|---|---|---|---|---|
| Homesly Hotels AI Concierge (shared) | `uNRNlv4oAycvcNAsQOvj` | Auto-Pilot | Facebook, Instagram; Live chat on `6ae89ac8…` only; **SMS not connected**; Email off | `6ae89ac824d3703ff0e12b91` | homeslystays.com, WPCode #1110 | Homeslystays – Chat Notification `3d36b3fe-…` (noreply@bookings.homeslystays.com) |
| Central Hotel Gloucester Concierge | `4AhoUB3kFQUbYb1JJHDJ` | Auto-Pilot | Live chat (own widget) | `6ae8c1a2e1c22f053e09727f` | centralhotel.uk, WPCode #518 | Central Hotel – Chat Notification `f8208e8d-…` (noreply@bookings.centralhotel.uk) |
| Coach House Otterburn Concierge | `PJeiIUZeTbRZqhTCyfWf` | Auto-Pilot | Live chat (own widget) | `6ae99c57395ef6b4892784c6` | coachhouseotterburn.co.uk, WPCode Header & Footer → Footer (snippet #5516 inactive). GHL bubble hidden; the site's own launcher (#hm-chat) "Chat via Live Chat" opens it. Old chat.homeslygroup.co.uk bot unlinked 3 Nov (launcher `WEBCHAT_IFRAME_URL = ""`); WhatsApp option kept | Coach House – Chat Notification `20acb890-…` (reception@bookings.coachhouseotterburn.co.uk) |
| Berwick Concierge | `32Wkg2MakTnA1VNf0mX0` | Off (decided 10 Nov, Option A: Berwick is covered by the shared concierge on homeslystays.com) | none | none | — | — |
| Homesly Hotels Booking Assistant (old) | `EXMyNXYc11xWdhA7lqMk` | Off | none | — | — | — |
| Hampton Hotel Llandrindod Wells Concierge | (built 13 Nov) | Auto-Pilot | Live chat (own widget) | `6af73a5ff31f8c02e67c3761` | thehamptonhotel.co.uk, WPCode site-wide footer + George-style bubble offset (live, checked 16 Nov) | Hampton – Chat Notification (bookings.thehamptonhotel.co.uk), Published |

Note: the 11 Nov session first built Hampton, Central and Coach House copies in Stays Ltd as well; those Stays Ltd copies are unused (tidy-up item).

**Install snippet pattern:** GHL loader script + a Shadow DOM `<style>` injected into `chat-widget` that lifts `.lc_text-widget--bubble` above the site's WhatsApp button (WhatsApp height + 70px) and drops it to 20px when `.lc_text-widget--active`. Coach House instead hides the bubble and calls `window.leadConnector.chatWidget.openWidget()`.

**WPCode quirk:** on thewoodmaninnburneston.com and coachhouseotterburn.co.uk a normal snippet's location reverts to Site Wide Header and does not output. Use Code Snippets → Header & Footer → Footer instead.

**Notification email link:** each email's "Open the conversation" link must point at the workflow's own sub-account (`…/v2/location/<locationId>/conversations/conversations`).

### Open chat-rollout items (3 Nov 2026)
| Item | Needed | Owner |
|---|---|---|
| ~~Berwick~~ ✅ 10 Nov | Decided Option A: the shared concierge stays on homeslystays.com and the Berwick concierge stays Off | Mubashir |
| ~~Berwick check-out time~~ ✅ 16 Nov | Confirmed 11:00 AM. FAQ added to the Berwick KB; test retrieval returns it as the top strong match. The uploaded .docx still says "10:00 PM" and contains the Wi-Fi password: replace the file with a cleaned version | Mubashir |
| Live chat test on County + Hampton | Widget spam check blocked the automated test; send one real chat on each site and confirm the support@ email arrives | Mubashir |
| MASTER template (`YNNWf2vi4ed2xtRsWFDd`) | Cleaned 16 Nov (approved by Mubashir): deleted 10 hotel/brand agents and 12 KBs (8 hotel-named, plus a Central FAQ copy, a homeslygroup.co.uk crawl and 2 empty). Now holds: agent "Hotel Concierge - MASTER Template" (`tSKt14ElBeG4Ax6lC8W9`, Off) with KB "[TEMPLATE] Hotel Knowledge Base" (placeholder rich text) attached; empty default "Existing knowledge base"; generic workflows incl. "Website Chat Bot Notification" (Published). Also 16 Nov (approved): the 9 hotel/brand chat widgets and the 2 "[Admin] ZZ" test workflows were deleted; new neutral Live chat widget "Hotel Chat - Template" (`6afa286390f7860d29f80825`) is connected to the template concierge. "Website Chat Bot Notification" (`4ba76741-…`, Published) made generic 16 Nov: trigger = Customer replied + Reply channel Live chat + Live chat is "Hotel Chat - Template"; email To = `{{location.email}}` (was support@homeslystays.com); From name/email and workflow default sender left blank (were Park Hotel); sign-off "— Website chat automation". Per client: set the From address on their sending domain (never "All domains") | — |
| ~~George check-out time~~ ✅ 10 Nov | FAQ "Check-out time is 11:00 AM." added to the George KB (Stays Ltd); tested | — |
| Central family rooms | Details not available yet (16 Nov) | Mubashir |
| ~~Coach House restaurant~~ ✅ 16 Nov | Restaurant confirmed. FAQ added from the website: restaurant Wed–Sat 5–8.30pm, Sun 12–4pm, Mon–Tue private hire; bar Wed 3pm–late, Thu–Sat 12pm–late, Sun 12–10pm; breakfast 8–10am; non-residents welcome; book on +44 1830 520803. Bot tested | — |
| ~~homeslystays.com widget title~~ ✅ 10 Nov | Title "Homesly Stays Concierge" plus the new intro saved on `6ae89ac8…`; checked live | — |
| George & Park festive questions | Holding FAQ added 10 Nov (via the KB gap "Add answer"); GHL saved it into both the George and Park KBs, and the Park preview gives the holding answer. Replace it in both with real festive hours, menus and prices once confirmed | to confirm |
| ~~Open KB gaps, Stays Ltd~~ ✅ 16 Nov | Archived on Mubashir's instruction (Woodman VAT, Station commission, Berwick/Existing shared gap); all Stays Ltd KBs show 0 gaps | — |
| ~~Second George KB in Homesly Hotels~~ ✅ 16 Nov | Deleted (not used by any Homesly Hotels agent; shared concierge triggers checked first) | — |
| Real-phone check | Mobile tested at 390px in desktop Chrome only. Mubashir mentioned real phone numbers exist for George, Park and Berwick: clarify whether this item means testing on a phone or connecting those numbers | Mubashir |
| Homesly Hotels Facebook / Instagram | Mubashir to check which pages are connected | Mubashir |
| Opportunities pipeline (handover #15) | ✅ 16 Nov: "Guest enquiries" (8 stages) copied from Stays Ltd to Homesly Hotels via Pipelines → ⋮ → Copy to sub-accounts. GHL copies stages only: the automations that create/move opportunities and the bookings monetaryValue automation still need building in Homesly Hotels | Claude (next) |
| SMS | Not connected in either sub-account; decide whether to connect an LC phone number, then add the SMS channel to the shared concierges | Mubashir (decision) |
| Homesly Hotels Facebook / Instagram | Confirm the pages connected to the shared concierge `uNRNlv4oAycvcNAsQOvj` | to confirm |
| Opportunities pipeline for leads | Handover #15 | to confirm |
| Welcome email workflows | Handover #8–11 (blockers as in the Build queue table) | to confirm |
| Test contacts | "Guest Visitor" test contacts must be deleted by a human (permanent delete) | Mubashir |

### How to add a new hotel (chat widget pattern)
1. **Sub-account:** use the one that holds the hotel's sending domain. Widget, agent and workflow all live there.
2. **KB:** upload the hotel KB doc there (snapshots don't copy KB files).
3. **Concierge:** GPT 4.1, Auto-Pilot, its own KB trigger, one-property rule, and opening line "Hi! I'm the Concierge for <Hotel>. How can I help with your stay?"
4. **Branding:** dark primary that keeps white text readable, plus an accent, both from the site or logo. Avatar is 300×300 from the logo.
5. **Widget:** Sites → Chat Widget → New → **Live chat**. Confirm the Agent tab exists; if not, it's the SMS/Email type. Name it "<Hotel> Chat", set a custom theme (swatch indexes: 0 bubble, 2 header, 3 button, 5 avatar border, 6 visitor message), set the welcome message plus Chat window → Title & intro, upload the avatar, then Save.
6. **Deploy:** Agent → Deploy → Live chat → this widget only → Add channel (saves instantly).
7. **Workflow:** duplicate a "<Hotel> – Chat Notification" in the same sub-account. Change:
   - the trigger widget
   - `source-<hotel>`
   - `chat-notified-<hotel>`, in three places: the condition, set cooldown and clear cooldown
   - From name and email, subject, site line, conversation-link location ID
   - Settings sender domain explicitly, plus the sender name and email

   Leave it **Draft**; a human publishes.
8. **Install:** WPCode HTML snippet, Site Wide Footer, Active. Bubble bottom = WhatsApp button top-from-bottom + 10px (usually 130px); active window 20px. Reload to confirm the location saved; if it reverts to Header, use Code Snippets → Header & Footer → Footer. If the site has its own launcher, hide `.lc_text-widget--bubble` and call `window.leadConnector.chatWidget.openWidget()` from it.
9. **Test:** desktop and 390px wide. Check:
   - one loader on the page and the right widget ID
   - the bubble sits above WhatsApp
   - the hotel-specific answer comes from the right bot
   - only this hotel's workflow ran, with one email from the hotel's sender
10. **Tidy:** a human deletes the test contact. Update this file and the status page (https://claude.ai/artifact/1Gov8jHewZ9uGWfdCBa1ah).

---

## Facebook ads tracking (3 Dec 2026, Coach House pilot)

**FINAL STRATEGY (decided 3 Dec, Mubashir+Dhana):** one campaign type per hotel — **Website Conversions**. Ad → hotel website → offer popup → form captures guest details into GHL → redirect to Cloudbeds with the promo auto-applied. **ONE promo code — GRAB28 for everyone** (decided 3 Dec evening; the site shows one popup, DEC25 retired for this funnel). Channel revenue split lives in GHL, not Cloudbeds coupons: form leads are tagged facebook/website from the UTM at submit, Vamshi's sync matches bookings by email → booked contacts per tag = revenue per channel. Ads keep optimizing `book_direct_form_lead` (fires on the website form). No direct-to-Cloudbeds ad links, no separate lead campaign, no Purchase campaign. UTMs label source + select the popup's code; forms capture identity. (The direct-link approach and Purchase-switch discussion below are historical.)

Ad account **Homesly_Main** (`act=671844319036797`, Business `1361344708797354`). Campaign "Coach House – Dec_26 Events Escape – Website Conversions": 4 ad sets (Kielder, Cragside & Alnwick, Hexham, Newcastle), ads land directly on the Cloudbeds booking engine `us2.cloudbeds.com/reservation/bH1k0r` with `#promo=grab28` (promo pre-fills; Cloudbeds preserves UTM query params placed before the `#`).

- **Promo = channel:** GRAB28 is Facebook-only; the website promo (sheet "Coach House" column) is website-only. Never cross-publish, or attribution breaks.
- **Per-hotel Meta pixels/datasets** exist in the business (Coach House = `775457222249070`, plus George, Park, Hampton, Station, County, Central, Woodman). Coach House pixel ID re-saved in Cloudbeds → Booking Engine → Analytics on 3 Dec; its booking-engine events (BookingEngineLoad, Initiate checkout, Purchase) had stopped ~6–10 Nov. Verified 3 Dec: fbq loads on the booking engine again. GA4 field in Cloudbeds is still empty.
- **UTMs (Dhana's convention, fixed 3 Dec):** all 4 ads had `utm_source=fb+website` — changed to `utm_source=facebook` and published (this also pushed the drafted Kielder ad live with the campaign queue). Full string: `utm_source=facebook&utm_medium=paid_social&utm_campaign=coach_house_dec26_events_website_conversions&utm_term=<ad set>&utm_content=static`. Website links must use `utm_source=website`.
- **Known gap:** the 4 ad sets optimize for `book_direct_form_lead` (fires on the hotel website's form), which can never fire for ad traffic landing on Cloudbeds — hence blank Results. Decision pending: switch optimization to a Cloudbeds event (Purchase, low volume ~2/mo; or Initiate checkout).
- **Lead capture reality:** anonymous bounce-offs can't become GHL leads; only a retargeting audience (Initiate checkout minus Purchase, 14 days) can reach them. Contactable leads require an Instant Form ad set (→ GHL via Meta integration, ~£12/lead per golf-campaign history). Completed bookings reach GHL via the Cloudbeds webhook — promo code in payload → `promo-grab28` / website-promo tags (needs Vamshi; Coach House write-to-Homesly-Hotels still pending, handover item 4).

---

## Nine-hotel portfolio map (internal: agents must never recite it)

### Scotland
- **Angus / East Coast** (Montrose, Arbroath, Lunan Bay)
  - Park Hotel Montrose, 61 John Street, Montrose DD10 8RJ
  - The George Hotel Montrose, 22 George Street, Montrose DD10 8EW
- **Aberdeenshire / Moray Coast** (Portsoy, Banff, Cullen)
  - The Station Hotel Portsoy, 22 Seafield Street, Portsoy AB45 2QT
- **Scottish Borders** (Selkirk, Melrose, Jedburgh)
  - The County Hotel Selkirk, 3-5 High Street, Selkirk TD7 4BZ

### North East England
- **Northumberland** (Otterburn, Kielder, Hadrian's Wall)
  - The Coach House Otterburn, Otterburn Hall Estate, Otterburn NE19 1HE
- **Northumberland Coast / Berwick-upon-Tweed**
  - Homesly Guest Rooms Berwick, Berwick-upon-Tweed TD15

### North Yorkshire
- **Yorkshire Dales / Bedale / Northallerton**
  - The Woodman Inn Burneston, Burneston, Bedale DL8 2HX

### South West England
- **Gloucestershire / Cotswolds**
  - Central Hotel Gloucester, 14-18 Clarence Street, Gloucester GL1 1EA

### Wales
- **Powys / Mid Wales / Llandrindod Wells**
  - The Hampton Hotel, Temple Street, Llandrindod Wells LD1 5HF

---

## Sending domains → sub-account

### Homesly Hotels
| Domain | Dedicated Header name | Warmup |
|---|---|---|
| bookings.homeslystays.com (default) | Homeslystays guest Rooms | Stage 1, 3/1000 |
| bookings.centralhotel.uk | Central Hotel Gloucester | Stage 1, 4/1000 |
| bookings.coachhouseotterburn.co.uk | The Coach House Otterburn | Stage 1, 2/1000 |
| bookings.thehamptonhotel.co.uk | (The Hampton Hotel) | Stage 1 |

### Homesly Stays Ltd
| Domain | Dedicated Header name |
|---|---|
| bookings.theparkhotelmontrose.co.uk | The Park Hotel Montrose |
| bookings.woodmaninnpub.com | The Woodman Inn Burneston |
| mail.thegeorge-montrose.co.uk | George Hotel Montrose |
| bookings.countyselkirk.com | The County Hotel Selkirk |
| bookings.stationhotelportsoy.co.uk | The Station Hotel Portsoy |
| mail.homeslystays.com | (parent domain fallback) |
| mg.centralhotel.uk | (secondary) |

Hotel email workflows must run in the sub-account that holds that hotel's sending domain.

---

## Pending items & owners (as of 30 Oct 2026)

### Immediate
| # | Item | Owner |
|---|---|---|
| 1 | Rotate API keys (GHL + 4 Cloudbeds) | ✅ Mubashir (done 29/30 Oct) |
| 2 | Hampton Hotel KB content doc | ⏳ Hrithik |
| 3 | County Hotel Selkirk KB content doc | ⏳ Hrithik |
| 4 | Brief Vamshi to extend Cloudbeds sync (Berwick + Central + Hampton → write to Homesly Hotels; add duplicate Coach House write to Homesly Hotels) | ⏳ Mubashir |
| 5 | Share per-hotel website URL list for widget deployment | ⏳ Mubashir |
| 6 | Sign off on per-hotel agent names | ⏳ Mubashir |

### Build queue (approved, not started)
| # | Item | Blocked on |
|---|---|---|
| 7 | 7 per-hotel dedicated agents (all except Hampton, County) | Naming sign-off |
| 8 | Welcome email workflow: Central Hotel Gloucester | 🟡 Built 16 Nov as **Draft**: "Welcome Email — Central (Booking Confirmed)" (`9f18888f-d324-4509-b5e0-3e789318fd7b`, Homesly Hotels), copied from Berwick. Trigger: tag `booking-confirmed-central`. Sender domain bookings.centralhotel.uk, From "Central Hotel Gloucester" <noreply@bookings.centralhotel.uk>. Body from the Central KB (check-in 2pm/out 10am, early/late fees, 24h reception, Kings Walk parking, no food/pets, nearby). Wi-Fi password deliberately left out ("available at reception"). Not yet tested or published. **Nothing adds `booking-confirmed-central` yet** (needs Vamshi's Cloudbeds sync to write Central bookings into Homesly Hotels, item 4). Berwick welcome email (`4d7f3184-…`, Published) check-out corrected to 11:00 AM on 16 Nov; it still includes the Wi-Fi password (Mubashir handling) |
| 9 | Welcome email workflow: Coach House Otterburn | Item 4 (sync write-to-HUB) |
| 10 | Welcome email workflow: Hampton Hotel | Item 2 (KB) |
| 11 | Welcome email workflows: Woodman, County, Station, Park, George (Homesly Stays Ltd) | Item 3 (County KB) |
| 12 | KB build for Hampton + County | Items 2 and 3 |
| 13 | Abandoned booking follow-up workflow (48h wait) | — |
| 14 | Post-stay review request workflow (24h after `checked_out`) | — |
| 15 | Opportunity pipeline + monetaryValue automation (bookings lifecycle) | Replicate "Guest enquiries" pipeline in Homesly Hotels |
| 16 | Per-hotel chat widgets deployed on each hotel website | ✅ Done 3 Nov 2026 for Station, Woodman, Park, George, Central, Coach House + homeslystays.com (see "Chat widget deployment"). County + Hampton done 13 Nov (aligned 15 Nov). Berwick: covered by homeslystays.com (Option A, 10 Nov) |
| 17 | `check_availability` custom webhook action | Vamshi endpoint |
| 18 | ✅ 16 Nov: Berwick check-out confirmed 11:00 AM; FAQ added (overrides the file's "10:00 PM") | — |

### Optional / later
| # | Item |
|---|---|
| 19 | Popup Maker "OCTOBER 25% OFF" homepage overlay still covering the hero on homeslystays.com |
| 20 | Clean up "Homeslystays guest Rooms" Dedicated Header typo (lowercase g) |

---

## Tech notes & gotchas (hard-won)

1. **GHL Dedicated Header override:** A workflow email action's FROM name/email gets overridden by GHL's dedicated header for the sender domain, but ONLY IF Settings → Sender domain is set to "All domains". Fix: always explicitly select the specific sending domain in each workflow's Settings tab.

2. **Snapshot copying is structural only:** KB file uploads do NOT transfer with a snapshot. Agents clone, but their attached KBs are empty. All Oct 29 clones needed re-uploading.

3. **"All domains" fallback behaviour:** With "All domains" selected, GHL falls back to the alphabetically-first warmed domain. That caused the Berwick → Hampton bug: a Berwick welcome email went out as "The Hampton Hotel <noreply@bookings.thehamptonhotel.co.uk>".

4. **Marketing emails via API:** NEVER send marketing emails through `POST /conversations/messages`. It ignores `emailFrom` and sends from the default domain (currently George's `mail.thegeorge-montrose.co.uk`). Use GHL campaigns, which honour `mail.homeslystays.com`.

5. **GHL 403 without User-Agent:** Cloudflare returns 403 to API scripts that don't send a browser User-Agent, even with a valid token. Always send `Mozilla/5.0 (Macintosh) Chrome/130`.

6. **Agency vs sub-account tokens:** Tokens made at the agency level can't read contacts, tags or workflows. Create tokens inside the sub-account.

7. **Duplicate phone contact creation fails** with *"This location does not allow duplicated contacts"*. Retry without the phone field. ~900 guests exist as the same person under two emails.

8. **Cloudbeds error shape guard:** Errors come back as JSON without a `data` key. Check for `success: true` AND the presence of `data` before treating a response as empty.

9. **Cloudbeds `modifiedFrom`/`modifiedTo`:** These use UK local time, NOT UTC. Run scripts with `TZ=Europe/London`.

10. **Cloudbeds OTA emails:** ~84% of guest emails are Booking.com/Expedia/Airbnb forwarding addresses. Never treat them as mailable; store them with DND blocked.

11. **Browser automation stall:** When typing a very long prompt into the GHL agent instructions textarea, the CDP `type` call sometimes times out with "renderer may be frozen", but the content did get in. Always re-screenshot before concluding it failed.

12. **AI Concierge trigger instructions:** When multiple KBs attach via one trigger, the "Instructions (Optional)" field accepts a routing rule telling the agent how to choose between them. Agents can also "autonomously decide" without instructions, but explicit routing instructions are safer.
