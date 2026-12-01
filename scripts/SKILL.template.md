---
name: openfundraise
description: Answer questions about a nonprofit's fundraising with the OpenFundraise tools - totals and trends, gifts and donors, where donors come from and how they give next, checkout, recurring giving and pledges, payouts, events and tickets, email and text results, programs and operations. Use when the user asks about their OpenFundraise organization's donors, gifts, campaigns or events.
---

<!-- Generated from scripts/SKILL.template.md and the OpenFundraise MCP catalog {{VERSION}} by the Catalog workflow. Edit the template. -->

# Working with OpenFundraise

The OpenFundraise tools read live data for the organizations the signed-in person belongs to. Each person sees only what their role allows in the OpenFundraise dashboard, so a tool can return a permission message for one person and data for another.

## Pick the organization

Pass `organization` as the slug or the name from `list_organizations`; a short part of a name works when it matches only one organization. For a check-in across everything the user belongs to, pass `organization: "all"` (or leave it out) on `get_fundraising_overview`, `get_live_activity`, `get_recurring_analytics`, `list_campaigns`, `list_events` and `get_operational_health`; the result has one entry per organization and, where it adds up, a combined total.

## Dates and time zones

Every result has `reporting_date` with today, the current local time and the time zone the figures use: Eastern (America/New_York) unless you pass `time_zone`. Work out "today" and "yesterday" from it, not from the user's location or your own clock, and name the time zone when you give figures. Staff outside the US, for example in Bangladesh, may mean their own local day: ask, or pass their IANA zone (such as Asia/Dhaka) to tools that accept it. A tool that only reports Eastern days says so; then answer in Eastern time and tell the user. If a date has not started yet where the figures are counted, the tool says so instead of returning zeros.

## Pick the right tool

{{TOOL_TABLE}}

Use `get_donation_breakdown` for totals by any dimension. Paging through `search_donations` to add up gifts is slower and can miss gifts. For "donors who first gave at a kiosk, how many later gave from an email", use `get_donor_journeys`.

## Read amounts carefully

Summaries report USD. Individual gifts keep their original currency and also show USD values. "Raised" includes donor-covered fees; check each tool's money definitions before you compare numbers from different tools.

## Actions

`resend_receipt` emails a donor's receipt again to the address on file, and `add_supporter_note` adds an internal staff note. Show the user exactly what will happen, including the note's wording, and wait for them to agree before you call either one.

Where the user granted the Manage permission, {{MANAGE_TOOLS}} change live payments and checkout. Describe the exact change, call `preview_refund` before a refund, and wait for the user's explicit approval each time. These tools are not offered in the ChatGPT, Codex or Claude directory apps.

## Privacy

Donor names, emails, phone numbers and addresses are private to the organization. Share them only with the signed-in user. The tools accept a `context` argument only when the organization has turned on sharing usage details with OpenFundraise; when they do, keep personal details out of it.

## When a tool is missing

If no tool can do what the user asked, say so plainly. `report_missing_capability` is listed only when the organization has turned on sharing usage details with OpenFundraise; if it is listed, you can call it with a short description of what was needed to record the request for the OpenFundraise team.

