---
name: openfundraise
description: Answer questions about a nonprofit's fundraising with the OpenFundraise tools - totals and trends, gifts and donors, where donors come from and how they give next, checkout, recurring giving and pledges, payouts, events and tickets, email and text results, programs and operations. Use when the user asks about their OpenFundraise organization's donors, gifts, campaigns or events.
---

<!-- Generated from scripts/SKILL.template.md and the OpenFundraise MCP catalog 1.1.0 by the Catalog workflow. Edit the template. -->

# Working with OpenFundraise

The OpenFundraise tools read live data for the organizations the signed-in person belongs to. Each person sees only what their role allows in the OpenFundraise dashboard, so a tool can return a permission message for one person and data for another.

## Pick the organization

Pass `organization` as the slug or the name from `list_organizations`; a short part of a name works when it matches only one organization. For a check-in across everything the user belongs to, pass `organization: "all"` (or leave it out) on `get_fundraising_overview`, `get_live_activity`, `get_recurring_analytics`, `list_campaigns`, `list_events` and `get_operational_health`; the result has one entry per organization and, where it adds up, a combined total.

## Dates and time zones

Every result has `reporting_date` with today, the current local time and the time zone the figures use: Eastern (America/New_York) unless you pass `time_zone`. Work out "today" and "yesterday" from it, not from the user's location or your own clock, and name the time zone when you give figures. Staff outside the US, for example in Bangladesh, may mean their own local day: ask, or pass their IANA zone (such as Asia/Dhaka) to tools that accept it. A tool that only reports Eastern days says so; then answer in Eastern time and tell the user. If a date has not started yet where the figures are counted, the tool says so instead of returning zeros.

## Pick the right tool

| Topic | Use for | Tools |
| --- | --- | --- |
| Totals and trends | how much was raised, compared with before, split any way, today so far, campaign progress, saved reports | `get_fundraising_overview`, `get_donation_breakdown`, `get_live_activity`, `list_campaigns`, `get_campaign_performance`, `run_report` |
| Gifts and donors | finding specific gifts and people, a donor's history, duplicate identities, year-end statements | `search_donations`, `get_donation`, `search_supporters`, `get_supporter`, `list_supporters`, `search_contacts`, `list_donor_profiles`, `get_identity_review_queue`, `get_annual_giving_statement` |
| Where donors come from | marketing channels and UTMs, how first-time donors give next, ads, tracked links and QR codes, page behavior | `get_traffic_attribution`, `get_donor_journeys`, `get_ad_performance`, `list_tracked_links`, `get_site_engagement` |
| Checkout | conversion and drop-off, abandoned-checkout emails, A/B tests, upsells, how a campaign's checkout is set up | `get_checkout_funnel`, `get_checkout_recovery`, `get_experiments`, `get_upsell_performance`, `get_campaign_settings` |
| Recurring giving and pledges | new, renewing, failing and cancelled plans, one donor's plan, pledges and installments | `get_recurring_analytics`, `list_recurring_plans`, `get_recurring_plan`, `list_failed_recurring_payments`, `list_pledges` |
| Payouts, disputes and refunds | money paid out and fees, chargebacks, what a refund would do | `list_payouts`, `list_disputes`, `preview_refund` |
| Events and peer-to-peer | ticket sales, registrations and check-ins, in-person event giving, fundraiser pages | `list_events`, `get_event`, `list_admissions`, `list_p2p_fundraisers` |
| Email and text messages | whether a send went out and how it did, deliverability, text campaigns and replies, audiences | `list_email_campaigns`, `get_email_campaign_report`, `get_email_delivery_log`, `list_sms_campaigns`, `get_sms_campaign_report`, `get_sms_overview`, `get_sms_inbox`, `list_audiences` |
| Funds and programs | designations, matching-gift follow-ups, water well projects and their donors | `list_designations`, `list_matching_gift_followups`, `get_water_well_program`, `search_water_wells`, `get_water_well` |
| Organization and operations | which organizations and role you have, kiosks, readers and integrations, settings, who changed what | `list_organizations`, `get_operational_health`, `get_organization_settings`, `get_audit_log` |
| Files | a downloadable CSV of donations or supporters | `export_donations_csv`, `export_supporters_csv` |
| Actions | resending a receipt, adding a staff note to a supporter | `resend_receipt`, `add_supporter_note` |
| Payments and checkout changes | refunding a gift, changing a recurring plan, editing campaign and donation form settings | `refund_donation`, `update_recurring_plan`, `update_campaign_settings`, `update_donation_form` |

Use `get_donation_breakdown` for totals by any dimension. Paging through `search_donations` to add up gifts is slower and can miss gifts. For "donors who first gave at a kiosk, how many later gave from an email", use `get_donor_journeys`.

## Read amounts carefully

Summaries report USD. Individual gifts keep their original currency and also show USD values. "Raised" includes donor-covered fees; check each tool's money definitions before you compare numbers from different tools.

## Actions

`resend_receipt` emails a donor's receipt again to the address on file, and `add_supporter_note` adds an internal staff note. Show the user exactly what will happen, including the note's wording, and wait for them to agree before you call either one.

Where the user granted the Manage permission, `refund_donation`, `update_recurring_plan`, `update_campaign_settings`, `update_donation_form` change live payments and checkout. Describe the exact change, call `preview_refund` before a refund, and wait for the user's explicit approval each time. These tools are not offered in the ChatGPT, Codex or Claude directory apps.

## Privacy

Donor names, emails, phone numbers and addresses are private to the organization. Share them only with the signed-in user. The tools accept a `context` argument only when the organization has turned on sharing usage details with OpenFundraise; when they do, keep personal details out of it.

## When a tool is missing

If no tool can do what the user asked, say so plainly. `report_missing_capability` is listed only when the organization has turned on sharing usage details with OpenFundraise; if it is listed, you can call it with a short description of what was needed to record the request for the OpenFundraise team.

