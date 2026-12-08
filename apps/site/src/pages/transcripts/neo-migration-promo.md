---
layout: ../../layouts/Transcript.astro
title: Migrating a page to Neo with one prompt
description: A descriptive transcript of the Neo migration video.
---

<!--
  Descriptive transcript for neo-migration-promo. The video has no narration,
  so its captions in public/videos/neo-migration-promo.en.vtt are only
  “[instrumental music]”. Edit this page if the video's scenes change.
-->

The video has no narration, only instrumental music. This is what’s on screen.

The Vodafone logo appears on a light grey background, with the words “Migrating to Neo is one prompt away.”

“Before: Source Web. An example landing page, built with Source Web components.” The page scrolls at desktop and mobile widths: a red hero offering £1,260 off a Google Pixel 11 Pro, a row of offer cards and a red “Opportunity awaits, on the nation’s biggest network” section.

“One prompt to Claude Code.” The prompt is typed out: “Migrate this page from Source Web to the Neo Design System. Replace every Source Web component and all hand-written UI with Neo components. Keep all content, links and images exactly as they are, and keep the page working at mobile and desktop widths. Remove the Source Web dependencies once nothing uses them. You are done when pnpm typecheck, pnpm lint and pnpm build all pass.”

A screen recording of the real run follows, sped up: Claude Code in a terminal beside the page in a browser, which changes as the agent works. A timer counts up to 19m 31s. Beside it: “Real recording, sped up. Neo provides LLM tooling out of the box to make it easy to migrate”, with three items ticked off one at a time: “A guide written for agents” (llms.txt), “Every component described” (component metadata) and “A Source Web migration guide” (migrating-from-source-web.md). The terminal ends on a table of which Neo components replaced each part of the page.

“After: Neo. Total time: 19m 31s. Built with a single prompt.” The migrated page scrolls at both widths: the same hero, a row of shortcut tiles, offers, a “Discover more” section of links and a list of terms and conditions. Four ticks appear: “All content kept”, “No Source Web components left behind”, “Built from 27 Neo components” and “Typecheck, lint and build pass”.

“Building something new? Start from a Figma design.” A Figma design and the page built with Neo from it in a single prompt scroll side by side, through offer cards, “Opportunity awaits”, “Latest news” and “Handy rewards”. A tick reads “Linked to the Figma designs” (Code Connect).

“Or from a written brief.” A brief is typed into a prompt box: “Build a page where a customer books a broadband engineer visit, using the Neo Design System. The customer gives: the address where the engineer is needed; a preferred date and time slot; their name, phone number and email address. Check what they enter and tell them clearly what to fix. When everything is valid, show a confirmation of the booking. There is no backend, so keep it all in the browser. Make it the home page, and make it work at mobile and desktop widths. You are done when pnpm typecheck, pnpm lint and pnpm build all pass.” The page it built shows a confirmation, “Your engineer visit is booked”, with a booking reference, the date, time slot, address and name, and a “Before your visit” panel. A tick reads “Checks every field: tells customers what to fix”.

It ends on a red screen with the Vodafone logo and the words “Move your pages to Neo today”.
