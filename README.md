<div align="center">

<a href="https://stan-key.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/brand/stan-lockup-dark.svg">
    <img src="./assets/brand/stan-lockup-light.svg" alt="Stan" width="240">
  </picture>
</a>

### Steam prices. Right where you need them.

Stan compares the price you see on Steam with verified, compatible Steam key
offers, right on supported game pages, wishlists, the front page and search.<br>
No account. No extra tab. A comparison only when it is proven.

<br>

<a href="https://chromewebstore.google.com/detail/ehhomikpbeokopccgmienllpnambnkif?utm_source=github&utm_medium=readme&utm_campaign=extension-source&utm_content=readme_badge"><img src="./assets/badges/chrome-web-store.png" alt="Available in the Chrome Web Store" height="58"></a>&nbsp;
<a href="https://microsoftedge.microsoft.com/addons/detail/mifpmbmnhmjgdmagibinlgmigbabmaml"><img src="./assets/badges/microsoft-edge-add-ons.svg" alt="Get it from Microsoft Edge Add-ons" height="58"></a>&nbsp;
<a href="https://addons.mozilla.org/firefox/addon/stan-steam-price-comparison/"><img src="./assets/badges/firefox-add-ons.svg" alt="Get the add-on for Firefox" height="58"></a>&nbsp;
<a href="https://apps.apple.com/app/stan-steam-price-checker/id6803592430"><img src="./assets/badges/app-store.svg" alt="Download on the App Store" height="58"></a>

<br>

[Website](https://stan-key.com/) ·
[Privacy](https://stan-key.com/privacy) ·
[Verify a release](./AUDIT_GUIDE.md) ·
[Support](./SUPPORT.md) ·
[简体中文](./README.zh-CN.md)

</div>

---

**This is the visible part of Stan.** This repository contains the code that
runs in your browser, so you can inspect it. The API, price collection and
website are developed in a private repository:
**2,659 commits** as of 2026-12-25. You see a
single commit here because each release replaces the previous snapshot.

## What runs behind Stan

| Part | What it does |
| --- | --- |
| **Price collection** | Reads merchant catalogs and Steam editions on a schedule |
| **Offer checks** | Compares an offer only when its key type, edition, activation region, availability and freshness are proven |
| **API** | Answers the extension, then checks the offer again before sending you to the store |
| **Edge delivery** | Serves shared prices from a cache, with no session token |
| **Website** | Compares prices game by game on [stan-key.com](https://stan-key.com/) |
| **Extension** | One codebase, packaged for Chrome, Edge, Firefox and Safari |

Every change must pass its automated tests and package checks before it is
merged. The published packages are [audited in public](https://github.com/stan-key/steam-price-comparison-extension/actions/workflows/audit.yml).

## Private by design.

The code that runs in your browser is published in this repository. Here is
what it promises, and where to check each promise yourself.

**No account.**
Use Stan without signing up or signing in. Nothing you do is tied to a name,
an email address or a profile.

**Only Steam pages.**
Stan runs on Steam game pages, wishlists, the front page and search, and
nowhere else. It never asks
for `<all_urls>`, `history`, `tabs`, `cookies` or `webRequest`.
[See the permissions](./security/permissions.json)

**Nothing private is read.**
Your Steam password, access tokens, checkout fields and payment details are
never read. Stan reads the game, edition and price that Steam already shows
you. [See the data flow](./DATA_FLOW.md)

**One Stan destination.**
The extension talks to Stan at a single origin, `https://api.stan-key.com`,
without cookies or credentials, and refuses redirects. On the front page and
search, it also reads Steam's own public `GetItems` API at
`https://api.steampowered.com`, without cookies or referrer.
[See the network allowlist](./security/network-allowlist.json)

**No remote code.**
Everything that runs ships inside the store-reviewed package. Manifest V3, no
`eval`, no remote scripts. [See the architecture](./SECURITY_ARCHITECTURE.md)

**Quiet when unsure.**
If the edition, activation region, availability, price or freshness of an
offer cannot be proven, Stan shows nothing at all rather than a guess.

## Install in seconds

Install Stan from your browser's official store. Stores review each version and
keep Stan up to date automatically.

| Browser | Official store | Code you can inspect here |
| --- | --- | --- |
| Google Chrome | [Install Stan from the official Chrome Web Store](https://chromewebstore.google.com/detail/ehhomikpbeokopccgmienllpnambnkif?utm_source=github&utm_medium=readme&utm_campaign=extension-source&utm_content=readme_table) | [`extension/chrome/`](./extension/chrome/) |
| Microsoft Edge | [Get Stan from Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/mifpmbmnhmjgdmagibinlgmigbabmaml) | Same Chromium build as Chrome, from the same source: [`extension/chrome/`](./extension/chrome/) |
| Mozilla Firefox | [Install Stan from Mozilla Add-ons](https://addons.mozilla.org/firefox/addon/stan-steam-price-comparison/) | [`extension/firefox/`](./extension/firefox/) |
| Safari on iPhone, iPad and Mac | [Download Stan on the App Store](https://apps.apple.com/app/stan-steam-price-checker/id6803592430) | [`extension/safari/`](./extension/safari/) |

Store availability can vary by country or region. In mainland China, the
[简体中文安装指南](./INSTALL.zh-CN.md) lists the official stores and a verified
manual installation path for Chrome:
[Manual installation guide (Simplified Chinese)](./INSTALL.zh-CN.md).

## Don't take our word for it. Verify it.

One command checks that the package a store distributes matches the code in
this repository, byte for byte:

```sh
./tools/audit-release chrome
```

It needs Node.js 20 or later, has no dependencies and reads the public GitHub
Release. Use `firefox`, `safari` or `all` to check another browser, and add
`--json` for a machine-readable report. Each check reports `PASS`, `FAIL` or
`NOT_CHECKED`; a check that cannot run is never reported as a pass. The
[audit guide](./AUDIT_GUIDE.md) explains every step.

### Current release

| Browser | Version | Package | SHA-256 |
| --- | --- | --- | --- |
| Chrome and Edge | `2.3.5` | `stan-chrome-2.3.5.zip` | `f56ca5ff9fd5de40ad87647254a7cea577cdd580c67ba825486b9628af98f66b` |
| Firefox | `2.3.5` | `stan-firefox-2.3.5.xpi` | `740f4b35860d7789e9dbddc0f003a33a6c6735b98e0641d1a064ebc89571a5e9` |
| Safari | `2.3.5` | `stan-safari-webextension-2.3.5.zip` | `7d4f19448f2dff94c65d42764eebc7804a5b8ce4ed182ff19b73eb6196649ab2` |

Packages and checksum files are attached to the
[latest GitHub Release](https://github.com/stan-key/steam-price-comparison-extension/releases/latest).
[`snapshot.json`](./snapshot.json) records the same values with each
provider's handoff state and provenance.

## Exactly what Stan can access

The audit compares each published manifest with
[`security/permissions.json`](./security/permissions.json).

| Browser | Extension permission | Host permissions | Runs on |
| --- | --- | --- | --- |
| Chrome and Edge | `storage` | `https://api.stan-key.com/*` | Steam game pages, wishlists, front page and search |
| Firefox | `storage` | `https://api.stan-key.com/*` | Steam game pages, wishlists, front page and search |
| Safari | `storage` | `https://api.stan-key.com/*`, `https://store.steampowered.com/*` | Steam game pages, wishlists, front page and search |

Safari declares Steam host access in its provider manifest; its code still
matches only the listed Steam routes ([`SAFARI.md`](./SAFARI.md)). None of the
packages declares `<all_urls>`, `cookies`, `history`, `tabs` or `webRequest`.
On Chrome, Edge and Firefox, a small wishlist bridge runs in the page's `MAIN`
world and emits six bounded fields per row plus the two-letter country codes
the page declares, described in
[`security/main-world-schema.json`](./security/main-world-schema.json).

Extension requests go to `https://api.stan-key.com` and, on the front page and
search, to Steam's public `GetItems` API. Links to official stores and to
Stan's website are navigation you choose, not API destinations. Requests to
Stan omit credentials and reject redirects. They time out after five seconds
and responses are capped at 128 KiB, except for the market index and grouped
prices: ten seconds, and up to 4 MiB for the index file. The
[network allowlist](./security/network-allowlist.json) lists every path and
bound.

## What Stan reads, sends and keeps

| | What happens |
| --- | --- |
| **Reads** | On a Steam game page: the displayed game and package, price, currency, market and page language. On a wishlist: each loaded row's app and package IDs, final price and bundle flags, checked against the row Steam shows. On the front page and search: the App ID and displayed price of each visible store tile, plus market and page language. |
| **Sends** | The bounded comparison request (App ID, Package ID, displayed price, currency, market handle) to `https://api.stan-key.com`. On the front page and search, tile App IDs, country code and language to Steam's public `GetItems` read at `https://api.steampowered.com`, without cookies; tile comparisons go to Stan without a session token or installation identifier. When you hover over, focus, press or open a Stan button, the same comparison goes out again with a session token to get the offer links. The first verified offer shown on a game page or wishlist can trigger one such request on its own, to measure first use. |
| **Keeps** | Your category preferences (browser sync storage when available), a random installation identifier until you clear storage or remove Stan, two one-time markers (first run, first use), a session token that expires within six hours, and the published market index used on the front page and search, replaced by newer versions and expiring after six hours. |
| **Never touches** | Browsing history, cookies, Steam credentials, checkout fields, payment details and unrelated form content. |

Every flow is itemized in [`DATA_FLOW.md`](./DATA_FLOW.md) and, field by field,
in [`security/data-contract.json`](./security/data-contract.json). Website
analytics and campaign measurement happen on the website, not in the
extension; they are described on [Stan's privacy page](https://stan-key.com/privacy).

## How this repository works

`extension/chrome/`, `extension/firefox/` and `extension/safari/` contain the
browser payloads extracted from the packages each store received. Browsers can
be on different versions.

This repository always shows the current release: `main` and the `latest` tag
identify the same commit, and each store update replaces it. Keep a local copy
of any version you want to compare later.

## Honest about limits

- SHA-256 proves that bytes match a recorded digest. It does not say who built
  them; store review, the AMO signature and Apple signing are the provider's
  evidence.
- A passing audit describes the files and metadata observed at audit time.
  Review each new store version before you update.
- Coverage is partial: when Stan shows nothing, an offer may still exist
  elsewhere.

The [threat model](./THREAT_MODEL.md) lists each residual risk and its
mitigation.

## Explore further

| Document | What you will find |
| --- | --- |
| [Audit guide](./AUDIT_GUIDE.md) | The fast audit, the deep audit and every report field |
| [Auditable engineering stack](./AUDITABLE_STACK.md) | Release evidence, contracts and check states |
| [Data flow](./DATA_FLOW.md) | Each flow: what is read, sent, stored and why |
| [Security architecture](./SECURITY_ARCHITECTURE.md) | Execution contexts and how they are isolated |
| [Threat model](./THREAT_MODEL.md) | Risks, mitigations and what remains |
| [Transparency](./TRANSPARENCY.md) | Provenance, store slots and what a passing audit proves |
| [Security](./SECURITY.md) | How to report a security issue |
| [Support](./SUPPORT.md) | Installation help and answers |
| [简体中文说明](./README.zh-CN.md) | Simplified Chinese overview |

## License and trademarks

Copyright © 2026 Stan (SASU, 130 411 804 R.C.S. Paris). All rights reserved.

This code is **source-available, not open source**. [`LICENSE`](./LICENSE) lets
you read it, audit it, do good-faith security research and use the official
packages. It does not allow you to redistribute it, publish a modified version,
reuse it in another product or train machine-learning models on it. For any
other use, write to [contact@stan-key.com](mailto:contact@stan-key.com).

The Stan name and logo identify Stan's official products and are not licensed
for other products. Third-party components
remain under their own terms in
[`THIRD_PARTY_NOTICES.txt`](./THIRD_PARTY_NOTICES.txt).

Stan is independent of Valve Corporation. Steam and Valve are trademarks of
Valve Corporation. Chrome is a trademark of Google LLC, Microsoft Edge of
Microsoft Corporation, Firefox of the Mozilla Foundation, and Safari and App
Store of Apple Inc. Stan is not provided, endorsed or supported by Valve.
