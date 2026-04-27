## Why This Document Exists

[PR #195](https://github.com/w3c/geolocation/pull/195) adds approximate location support to the Geolocation API. After extensive discussion between the Chromium team (antosart, alvinjiooo, reillyeon) and the spec editor (marcoscaceres), we've converged on most of the design but remain split on one question: whether `"geolocation-approximate"` should be queryable via the Permissions API.

Both sides have strong arguments. Rather than continue debating in a PR thread, we're presenting both models side by side so that privacy reviewers and other implementers can weigh in with fresh eyes.

**What we're asking you to do:** Read the two models, consider the divergence scenarios, and tell us which privacy properties matter most for this API. The open questions at the end are the specific points where your input would be most valuable. We are not asking you to pick a winner; we are asking you to help us understand the privacy trade-offs so the working group can make an informed decision.

This document was drafted to be neutral. It was reviewed by both sides before distribution, and the appendix describes exactly how it was generated (including the prompt template) so you can verify the framing is fair.

---

## Problem Statement

Both approaches agree that the Geolocation API should support `PositionOptions.accuracyMode` to let sites declare whether they need `"precise"` or `"approximate"` location. They also agree on backward compatibility and on `"geolocation-approximate"` as a Permissions Policy token for iframe restriction. Both sides' most recent proposals omit `GeolocationPermissionStatus` and `coords.accuracyMode`.

The remaining disagreement centers on whether `"geolocation-approximate"` should be queryable via `permissions.query()`, allowing sites a two-permission model with independent states and `onchange` events, or if only `"geolocation"` should be queryable, meaning the site would learn the accuracy of received positions but not the user's specific underlying preference for approximate vs. precise.

---

## Chromium Model

### Core Mechanism

A new `accuracyMode` member on `PositionOptions` accepts `"precise"` (default) or `"approximate"`. A new `"geolocation-approximate"` permission name is queryable via `navigator.permissions.query()`. No new attributes on `GeolocationCoordinates` or `GeolocationPermissionStatus` (both were dropped during negotiation).

The user agent maintains six internal states representing combinations of precise and approximate grants. These map onto the standard `"granted"`, `"prompt"`, and `"denied"` values for each queryable permission name.

### What the Site Learns (Passive)

Without any user gesture, `permissions.query()` returns standard `PermissionStatus` objects for both `"geolocation"` and `"geolocation-approximate"`. The six internal states produce these results:

| Internal State | `query("geolocation")` | `query("geolocation-approximate")` |
|---|---|---|
| denied/denied | denied | denied |
| prompt/denied | prompt | prompt |
| granted/denied | granted | granted |
| prompt/prompt | prompt | prompt |
| granted/prompt | **prompt** | granted |
| granted/granted | granted | granted |

State 5 is the critical case: a user who granted approximate-only. Here `"geolocation"` returns `"prompt"` (not `"granted"`), while `"geolocation-approximate"` returns `"granted"`. A site querying both names can distinguish "no decision yet" from "user chose approximate-only." (Note: the PR comment table shows `"prompt"` for State 5 query("geolocation-approximate"); the [explainer](https://github.com/explainers-by-googlers/approximate-geolocation/blob/main/permission-states.md) shows `"granted"`, consistent with the stated invariant. The table above uses the explainer's values.)

Regarding w3c/permissions#52: this model adds a second queryable permission name, which does increase the information passively available to sites. However, each query returns only the standard three-value enum, no user-preference metadata.

### What the Site Learns (Active)

After `getCurrentPosition()` returns, the site receives coordinates with `coords.accuracy` (a number in meters). On Android, the [LocationFudger](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/core/java/com/android/server/location/fudger/LocationFudger.java) quantizes approximate positions to a grid via `Math.round`, with random offsets to mitigate boundary detection. The grid cell size is caller-determined (antosart estimates ~2000m for coarse location). This can make the approximate/precise distinction detectable from coordinate patterns.

### Key Invariant

**`permissions.query()` returns `"prompt"` / `"denied"` / `"granted"` if and only if `getCurrentPosition()` would prompt / throw / return.** Proponents consider this essential because it preserves the existing semantic contract of `permissions.query()`: the query result reliably predicts the API's runtime behavior. Breaking this invariant would make `"geolocation"` the first permission where `query()` returns `"granted"` but the API still prompts.

### Developer Ergonomics

Approximate-only site:

```js
const status = await navigator.permissions.query(
  { name: "geolocation-approximate" }
);
status.onchange = () => { /* user changed setting */ };
if (status.state === "granted" || status.state === "prompt") {
  navigator.geolocation.getCurrentPosition(onSuccess, onError,
    { accuracyMode: "approximate" });
}
```

The `onchange` handler fires when a user grants approximate permission via browser UI (e.g., Chrome's omnibox chip), allowing the site to react without polling. A legacy site using only `query({name: "geolocation"})` works unchanged.

### Trade-offs Acknowledged by Proponents

The proponents acknowledge that the model's six internal states require careful consideration (antosart, 2026-04-24). They have already dropped two originally proposed features to reduce surface area. The `onchange` scenario for state 5 is the specific case motivating the second queryable name: without it, a user granting approximate-only would not trigger any observable event for a site that only queries `"geolocation"`.

---

## WebKit Model

### Core Mechanism

The site-facing API adds one new member: `accuracyMode` on `PositionOptions`, accepting `"precise"` or `"approximate"` (default: `"precise"` for backward compatibility). This lets a site declare what it needs when calling `getCurrentPosition()` or `watchPosition()`.

For iframe control, `"geolocation-approximate"` exists as a Permissions Policy token.

No new permission result type is created. No new queryable permission name is registered. The only valid name for `permissions.query()` remains `"geolocation"`.

### What the Site Learns (Passive)

Nothing new. `permissions.query({name: "geolocation"})` returns the same states it does today. A site cannot pre-detect whether the browser supports approximate location or what the user previously chose.

This directly addresses w3c/permissions#52: no new queryable surface is added. The model preserves this opacity for any UA that adopts it.

### What the Site Learns (Active)

After `getCurrentPosition()` returns, the site gets `coords.accuracy` (a number in meters), as it does today. It does not get a flag indicating whether the accuracy reflects a user privacy choice, a poor GPS signal, or WiFi-only positioning.

That ambiguity is intentional. A `coords.accuracy` of 3000m could mean any of those things, and the site cannot distinguish between them.

### Key Invariant

**The site never learns whether the user chose approximate or the hardware delivered it.** Proponents argue this prevents a class of upgrade-nagging dark patterns: without a definitive signal, a site cannot reliably distinguish "user chose privacy" from "bad reception," so a persistent "tap here for better location" prompt cannot be targeted at privacy-choosing users specifically. This follows the precedent of `enableHighAccuracy`, which is a hint with no report-back.

### Developer Ergonomics

```js
// Site that only needs approximate location
const pos = await new Promise((resolve, reject) =>
  navigator.geolocation.getCurrentPosition(resolve, reject, {
    accuracyMode: "approximate"
  })
);
// Use coords.accuracy to decide UX
if (pos.coords.accuracy < 5000) showNeighborhoodResults(pos);
else showCityResults(pos);
```

A legacy site (no `accuracyMode`) behaves exactly as today: requests precise, user may still grant approximate if the UA supports it.

### Trade-offs Acknowledged by Proponents

Proponents acknowledge that two permission states genuinely can differ and that the `onchange` flow is a real use case (marcoscaceres, 2026-04-24). They acknowledge progressive upgrade is a legitimate need but argue `coords.accuracy` already serves that purpose. They also acknowledge Android's grid snap makes approximate inferable in practice but argue the spec should push UAs toward adding entropy rather than codifying detectability.

---

## Where the Two Models Diverge

#### Scenario 1: Passive Query on Page Load

A third-party script calls `permissions.query({name: "geolocation-approximate"})` on page load. **Chromium:** returns `"granted"`, `"prompt"`, or `"denied"`, potentially revealing the user made a location privacy decision. **WebKit:** throws or returns `"prompt"` (no such queryable name). **Question:** What are the implications of a second queryable name on passive information availability?

#### Scenario 2: Disambiguating Accuracy Values

A site receives `coords.accuracy` of 2000m after requesting precise. **Chromium:** the site can query both permission names and infer the user chose approximate-only. **WebKit:** the site cannot determine whether 2000m reflects user choice, bad GPS, or WiFi positioning. **Question:** How does disambiguation balance developer needs against concerns about identifying privacy-choosing users?

#### Scenario 3: Permission Change via Browser UI

A user grants approximate location through browser settings (not a prompt). **Chromium:** `onchange` fires on `"geolocation-approximate"`, the site reacts immediately. **WebKit:** if `"geolocation"` state didn't change, no `onchange` fires; the site doesn't detect the grant until reload. **Question:** How do `onchange` differences impact responsiveness to user-initiated permission changes?

#### Scenario 4: Upgrade from Approximate to Precise

A mapping app needs precise after starting with approximate. **Chromium:** the app can check `query("geolocation")` to predict whether a prompt will appear. **WebKit:** the app calls `getCurrentPosition({accuracyMode: "precise"})` and cannot predict whether the UA will prompt. **Question:** How does prompt predictability influence consent experiences and access to prior privacy decisions?

---

## Open Questions for Reviewers

**1.** The Chromium model adds `"geolocation-approximate"` as a second queryable permission name. w3c/permissions#52 raised concerns about the existing queryable surface over a decade ago. Does a second name compound that concern, or is the additional information (approximate-only grant vs. full grant) sufficiently constrained by the three-value enum?

**2.** The Chromium model's `onchange` event for `"geolocation-approximate"` enables a flow where the UA auto-rejects, then the user grants from browser UI, and the page reacts without reload. Can this flow be preserved with a single queryable permission (where `onchange` fires for any grant tier), or does collapsing two distinct states into one `"granted"` value make `onchange` unreliable?

**3.** Both models deliver approximate positions through `coords.accuracy`. Android's LocationFudger currently snaps to a detectable grid. Should the spec include normative guidance for UAs to add entropy to approximate positions, or is that an implementation concern outside the spec's scope?

**4.** `enableHighAccuracy` is a `PositionOptions` hint with no separate queryable permission and no result attribute reporting what the UA did. Should `accuracyMode` follow this precedent, or is the approximate/precise distinction (which involves a user privacy choice rather than a hardware capability) categorically different from `enableHighAccuracy`?

**5.** Should the spec mandate a single permission model, or should it leave the queryability of `"geolocation-approximate"` as UA discretion, letting implementations choose the trade-off between the Chromium invariant (query predicts API behavior) and the WebKit invariant (site never learns what the user chose)?

---

## Appendix: How This Document Was Generated

Two independent AI agents each presented one model using the identical prompt template below (differing only in `{{MODEL_NAME}}` and source material). Source material was assembled from verbatim PR #195 comments and the Chromium explainer, attributed by author and date.

### Prompt Template

> You are a technical writer producing one section of a neutral comparison document about approximate geolocation permissions for the W3C Devices and Sensors Working Group. The audience is privacy reviewers (W3C Privacy WG) and Mozilla engineers.
>
> YOUR TASK: Present the {{MODEL_NAME}} approach to approximate geolocation permissions. You are NOT arguing for this approach. You are explaining it clearly so that privacy reviewers who have not followed the PR discussion can understand what it proposes, why it proposes it, and what properties it achieves.
>
> TONE: Clear, direct human voice. Not encyclopedic/Wikipedia. Not advocacy.
>
> STRUCTURE: Core Mechanism, What the Site Learns (Passive), What the Site Learns (Active), Key Invariant, Developer Ergonomics, Trade-offs Acknowledged by Proponents.
>
> CONSTRAINTS: 400-word cap. Do not reference the other approach. Do not use "simple", "complex", "leak", "expose", "better", "superior". Use "the site learns" / "is available to the site" for information flow. Every claim must trace to source material.
