# Browser extension architecture

> [!TIP]
> **In short:** Steam page access, browser APIs and network requests live in
> separate execution contexts. Each one receives only what its role needs, and
> every value crossing a boundary is validated before it is used.

The extension separates Steam page access, browser APIs and network requests
into distinct execution contexts. Each context receives only the data needed
for its role.

```mermaid
flowchart LR
  steam[Steam game page, wishlist, front page or search]
  main[Wishlist bridge in MAIN world<br/>Chrome and Firefox]
  isolated[Isolated extension scripts<br/>validate DOM and message fields]
  worker[Service worker or background<br/>settings, session, bounded fetch]
  api[https://api.stan-key.com<br/>extension comparison response]
  steamapi[https://api.steampowered.com<br/>public GetItems read]
  action[Stan offer action link]

  steam -->|six projected wishlist fields and country codes| main
  main -->|same-window message| isolated
  steam -->|visible game purchase context| isolated
  isolated -->|visible tile App IDs, no cookies| steamapi
  isolated -->|bounded app/package/price/market request| worker
  worker -->|HTTPS, no credentials, no redirects| api
  api -->|bounded response| worker
  worker --> isolated
  isolated -->|user selects an offer| action
```

## Wishlist bridge

The page-world bridge reads the loaded wishlist item data needed to identify
the package. It projects only the schema in
[`security/main-world-schema.json`](./security/main-world-schema.json), then
posts to `window.location.origin`. Besides the item fields it publishes the
two-letter country codes the page declares for the store, account and wallet,
because Steam removes the server-rendered script that carried them. It does not copy the complete Steam object,
URL, credential or access token. It has no network, cookie, storage or
extension API access. If it cannot find the data, it stops after bounded
attempts and emits no item.

The isolated script treats each message as untrusted page input. It checks the
message type and origin, validates field types and limits, then confirms the
IDs and formatted price against the row displayed by Steam before requesting
offers. A malformed, stale or mismatched row fails closed.

## Network response handling

The service worker uses the single API origin in
[`security/network-allowlist.json`](./security/network-allowlist.json). Its
requests omit credentials and refuse redirects. The default bounds are a
five-second timeout and a 128 KiB response. The market index manifest and
grouped prices have ten seconds and 128 KiB; the market index file has ten
seconds and 4 MiB. The audit fails if a package contains a Stan API path that
the allowlist does not declare. Action and provider-logo URLs are
checked against the documented origins before use. The extension contains no
remote executable scripts.

Safari uses the provider-specific manifest in `extension/safari/`. Its
declared Steam host permission is documented separately from the API
destination; see [`SAFARI.md`](./SAFARI.md).
