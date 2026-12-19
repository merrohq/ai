---
name: merro
description: Use when the user mentions Merro or wants to sell online from a link in bio: digital products (e-books, PDFs, templates), online courses, 1:1 consultations, a link-in-bio or sales page, or promo codes. Triggers in English and Polish: "what can I do with Merro", "set up my Merro store", "sell my e-book online", "co mogę zrobić z Merro", "jak zacząć z Merro", "sprzedaż online", "link w bio", "produkty cyfrowe", "kurs online", "konsultacje online".
---

# Merro

Merro is a creator platform: link-in-bio and sales pages, digital products, online courses and 1:1 consultations, run from an AI assistant through the Merro connector (https://mcp.merro.link/mcp).

## First call

When the user asks what they can do with Merro, what Merro can do or how to start, call the Merro tool `what_can_i_do_with_merro` with `language` "pl" or "en" (the user's language) and show its text as written: keep the quoted requests (and any example link) unchanged and add no use case it does not list.

## Then the playbook

When the user picks a use case, call the playbook for it and follow its steps:

- a new look for your page: `get_creator_playbook` with playbook "restyle-site"
- one style for all your pages: `get_creator_playbook` with playbook "restyle-site"
- shared header and footer: `get_creator_playbook` with playbook "restyle-site"
- own domain (Pro) and UTM: `get_creator_playbook` with playbook "store-settings"
- Digital product: `get_creator_playbook` with playbook "create-digital-product"
- 1:1 consultations: `get_creator_playbook` with playbook "create-consultation"
- Online course: `get_creator_playbook` with playbook "create-course"
- packages of consultation sessions: `get_creator_playbook` with playbook "create-consultation"
- a product that unlocks courses: `get_creator_playbook` with playbook "create-course"

A use case without a playbook (promo codes, order bumps, pricing options) goes straight to the tool the answer names.

## Before you write

- Write tools take mode "validate" first; fix what it reports, then call again with mode "apply".
- Ask the user before publishing a page, a product, a course or a consultation, and before anything that replaces or deletes.
- Never invent a price, a date, weekly availability or a tax or legal setting: ask the user.
- Answer in the user's language; write store copy in the language of the page it goes on.

## Only in the Merro dashboard

The assistant cannot do these yet. Send the user to the dashboard (path after the Merro address):

- managing bookings: /admin/appointments
- adding a student by hand: /admin/courses
- orders and buyers: /dashboard/shop/orders
- invoices: /dashboard/settings
- tracking pixels: /dashboard/settings
- e-mail list and broadcasts: /dashboard/funnel/subscribers
- Instagram auto-replies (Pro): /admin/automations
- affiliate program: /admin/affiliate
- seller details, tax and payouts: /dashboard/settings

## When the connector is missing

If no Merro tool is available, tell the user to add the Merro connector (https://mcp.merro.link/mcp), sign in, and ask again.
