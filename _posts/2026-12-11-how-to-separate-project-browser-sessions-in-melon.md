---
layout: post
title: "How to Separate Project Browser Sessions in Melon"
description: "Set up one Melon Space per project so docs, local previews, tools, and site logins stay in the right working context."
date: 2026-12-11 18:27:59 +0000
categories: [how-to]
tags: [developer-workflow, browser-organization, project-spaces, melon]
canonical_url: ""
image: "/assets/img/posts/2026-12-11-how-to-separate-project-browser-sessions-in-melon/cover-0a09adc44b1c.webp"
---

# How to Separate Project Browser Sessions in Melon

If switching repositories keeps putting the wrong client login, local preview, or documentation tab in front of you, create a separate Melon Space for each project. Point the Space at the project folder, open only that project’s tabs and tools there, and use its separate site data deliberately. You need Melon for macOS on Apple silicon and a local project folder; no Melon account is required for local Spaces.

[Melon](https://melon.surf/) is a Chromium browser organized around Spaces: the project folder, tabs, terminal, editor, Git tools, notes, and agents can live together. Its [open-source project documentation](https://github.com/ybouane/melon) says each Space keeps its own cookies, logins, and site data. That makes a Space useful when a browser profile is too broad but a pile of tabs is too fragile.

![Two separate glass project spaces representing isolated browser sessions](/assets/img/posts/2026-12-11-how-to-separate-project-browser-sessions-in-melon/image-01-0908fe489c29.webp)

## 1. Decide what belongs together before opening tabs

Start with one repository or one bounded client environment—not every task you happen to have today. A good Space has one folder, one deployment context, and one set of web identities. For example, a storefront theme repository can include its preview URL, Shopify admin, issue tracker, design references, and deployment dashboard.

Do not make a Space called “work” and then use it for five unrelated repositories. The boundary is what prevents a staging tab or a client account from silently becoming the context for the next task. If you are exporting a site, first make the same inventory you would use when [testing Framer interactions after a static export](https://how-to.the-lean-ecommerce.com/2026/12/07/how-to-test-framer-interactive-sections-after-a-static-export/): preview, production, source repository, and the services that matter.

| Put in this Space | Keep out of this Space |
| --- | --- |
| Repository folder and local preview | Personal mail and browsing |
| Project documentation and issue tracker | A different client’s admin account |
| Project-specific staging or production tabs | Unrelated experiments and reading tabs |
| Terminal, editor, Git, and agent work for that folder | Commands aimed at another repository |

Expected result: you can name the one project question this Space answers, such as “What do I need to ship the catalog import safely?”

## 2. Create the Space around the real project folder

Create a new Space in Melon and choose the repository’s local folder. The documented behavior is important here: the terminal opens in that folder, Git treats it as the repository, and agents use it as their working directory. That reduces the need to keep checking whether a command window is pointing at the correct checkout.

Give the Space a recognizable name and color, then open the tools you genuinely need. A practical starting layout is a local preview beside the documentation, with the terminal and Git view available when you need to run or review a change. Melon supports saved split layouts, so you do not have to reconstruct the same arrangement after every context switch.

![Project folder connecting code, terminal, preview, and git tools](/assets/img/posts/2026-12-11-how-to-separate-project-browser-sessions-in-melon/image-02-a43804296372.webp)

Expected result: reopening the Space returns you to the same project context instead of a generic browser window.

## 3. Sign in intentionally, then verify the boundary

Open the project’s staging or admin site inside its Space and sign in with the account appropriate to that project. Melon documents separate cookies, logins, and site data per Space, but that is a working boundary—not a reason to stop reviewing access. Confirm the account name, store, organization, or environment in the page before making a change.

Use a small reversible check: open a harmless page in the new Space, then switch to a different Space and confirm that its own site identity is still what you expect. Do not copy session tokens between Spaces, and do not assume that a browser boundary replaces your organization’s authentication or access-control policy.

If the project involves a data handoff, pair this check with a content check. For example, the [catalog-feed handoff guide](https://how-to.the-lean-ecommerce.com/2026/12/08/how-to-prepare-an-etsy-catalog-feed-for-meta-before-you-connect-it/) is a useful reminder that the browser context and the data you are about to submit are separate things to validate.

## 4. Add only the tabs that make the project operable

A Space is most useful when its tabs form a short operating set, not a second inbox. Add the local preview, source-control page, issue or task view, relevant API or platform documentation, and the one or two dashboards you use for release work. Capture a note in the Space if a future you will need a deployment command, test URL, or rollback condition.

For an ecommerce change, this is also a good moment to record the import or export guardrail. If a project includes a product CSV, use a separate verification step such as this guide to [deduplicating a Shopify product CSV before import](https://how-to.the-lean-ecommerce.com/2026/12/08/how-to-deduplicate-a-shopify-product-csv-before-you-import-it/) rather than treating the correct browser Space as proof that the file is safe.

Expected result: someone opening the Space can see the minimum evidence needed to continue the project without searching through unrelated windows.

## 5. Keep agent work in the project context, but review it normally

Melon’s documentation describes Claude and Codex agents as starting in the Space’s project folder and allowing inline approvals and change review. That is a convenience for choosing the right repository; it is not an approval to run broad commands or publish automatically. State the target file or task, review the diff, run the relevant test or preview, and confirm the destination before you accept a change.

![Code review and local preview connected by a completion check](/assets/img/posts/2026-12-11-how-to-separate-project-browser-sessions-in-melon/image-03-76c98fa1a68f.webp)

Use this four-point closeout before leaving the Space:

1. The terminal path and Git repository match the intended project.
2. The browser tab shows the intended account and environment.
3. The diff or generated output was reviewed beside a local or safe preview.
4. Any irreversible action has an explicit destination and a rollback note.

That same “one item, then verify” habit is why a [four-scene trailer workflow](https://how-to.the-lean-ecommerce.com/2026/12/05/how-to-build-a-four-scene-startup-trailer-from-a-landing-page/) works better than a loose pile of launch materials: the context makes the next decision visible.

## When a separate Space is not enough

Use a separate macOS user account, device management, or your organization’s dedicated security controls when policy requires stronger isolation. Also treat remote access separately: Melon documents Remote Spaces as connecting to your own server after SSH setup, with device approval and encrypted connections. That is useful when the project actually lives on a server, but it adds server ownership, connectivity, and access-review responsibilities.

If you want optional cross-device access, review the [Melon sync design](https://github.com/ybouane/melon#your-spaces-on-every-device) first. The project says sync is optional and end-to-end encrypted, with device approval or a recovery key; a Space can also stay local. Choose that only after deciding which project context should travel to another device.

## Keep the boundary small enough to trust

Create one Space for one project folder, sign in deliberately, and keep only the tabs and tools that make that project operable. Melon then gives you a practical context switch: the browser, local work, and review surfaces move together without turning every project into one shared session.

Download [Melon for Mac](https://melon.surf/download) if your machine meets its current macOS and Apple-silicon requirements, then start with a low-risk repository and test the boundary before you move a client or production workflow into it.
