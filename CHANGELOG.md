# Changelog

## 0.2.0

- Read up to five optional named string parameters from the active application profile.

## 0.1.1 — 2026-11-25

- Read the active application profile at startup with a bounded wait and cached fallback.

- Open public HTTPS campaign links across origins and count the browser handoff separately from the notification click. Ignore bundled Android icon names in Web notifications. Update the site's copy of `pushport-sw.js` with the SDK.

## 0.0.2 — 2026-10-14

- Durable batched notification diagnostics with stable event IDs, bounded outbox and retry acknowledgement.
- Consent gating, foreground sessions/usage, direct and estimated influenced returns.
- Confirmed user profiles, verified External ID login/logout, tags, explicit contact/location data and custom events.
- Automatic project image limits (5 MiB by default); safe text fallback when image processing fails.
- Backward-compatible installation identity and native SDK/bridge methods.
- Independent notification picture and icon downloads; sampled to 2000/256 pixels where browser decoding/canvas is available. Browser notification API results do not prove a human view.


## 0.0.1 — 2026-09-13

- Web Push lifecycle, same-origin service worker, durable IndexedDB state and structured diagnostics.
- Immutable application binding, independent permission/subscription state and locale synchronization.
- Documentation, examples, Apache-2.0 notices, verification workflow and publication guide.

Initial public release. Distributed as a public GitHub npm archive; npm registry publication remains separate. See the versioned verification guide for the checks and device/provider limits.
