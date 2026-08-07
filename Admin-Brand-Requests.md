[Home](Home) > [Features](Home) > Admin — Brand Requests

# Admin — Brand Requests

The global-admin review screen at `/admin-brands`, where an Admin approves, rejects, or suspends partner-brand requests — now showing which Champion plan each brand signed up on.

## Overview

Partner brands request a vanity URL and co-branding through `/brand-signup`, picking a Champion plan (**Basic**, **Pro**, or **Ultimate**) as part of that request. `/admin-brands` lists every request for review.

Until v1.14.0001 the review table showed the brand, its slug and its owner but not the plan, so an Admin deciding on a request couldn't see what tier that brand had signed up for. A **Plan** column now sits between *Name* and *Owner*.

## Screenshot

![Brand Requests table with the Plan column between Name and Owner, showing Basic, Pro and Ultimate pills plus an em-dash for a brand with no plan.](images/admin-brands-plan-column-2026-08.png)

## Table Columns

| Column | Content |
|---|---|
| Logo | Brand logo, or a dashed placeholder when none was uploaded |
| URL | The brand's vanity slug — click to copy the full `https://play.carkedit.com/<slug>` URL |
| Name | Brand display name |
| Plan | Champion tier pill — Basic / Pro / Ultimate, or `—` |
| Owner | Requesting user's display name and email |
| Requested | Date the request was created |
| Status | Pending / Approved / Rejected / Suspended |
| Actions | Status transitions, plus an Admin Panel link for approved brands |

## Plan Column

Each tier renders as a coloured pill: Basic (blue), Pro (purple), Ultimate (gold).

A muted `—` shows when the brand has no recognised plan. That covers brands created before the plan field existed, requests submitted without choosing a tier, and any value the client doesn't recognise — so an unexpected value degrades to a dash rather than a broken pill.

Tier names come from `js/config/plans.js`, the same catalog the [Champion pricing page](https://play.carkedit.com/champion-pricing) and the signup plan picker read, so the three surfaces can't drift apart. Adding a fourth tier means adding it there plus one CSS colour rule in `admin-brands.html`.

The column is read-only. Admins change a brand's *status* here; the plan is chosen by the brand owner at signup or via the brand edit form.

## Access

`/admin-brands` is gated by `guardPage('admin-brands')` and the API's `requireAdmin()` — see [Roles & Permissions](Roles-and-Permissions). Non-admins get "You do not have admin access."

## Technical Notes

The plan is stored on the `brands` table (`plan TEXT`, values `basic` / `pro` / `ultimate`, nullable). No API change was needed for this column:

```
GET /api/carkedit/brands[?status=<status>]
```

is backed by `listBrandsWithOwner()`, which selects `b.*` joined to the owner's name and email, so `plan` was already in the response payload.

Client rendering lives in `js/admin-brands.js` — `planBadge(plan)` builds the pill and reuses `normalisePlan()` from `js/config/plans.js` for validation, which trims and lower-cases the value and does an own-property check (so a value like `constructor` can't resolve through the prototype chain). Covered by `js/admin-brands.test.js`, including a test asserting the header and body column counts match.

## Related

- [Roles & Permissions](Roles-and-Permissions)
- carkedit-online v1.14.0001 ships the Plan column ([PR #306](https://github.com/bh679/carkedit-online/pull/306)).
