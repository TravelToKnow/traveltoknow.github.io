# Travel To Know — Security Audit & Risk Report

**Audit date:** 2026-12-07  
**Repository:** `TravelToKnow/traveltoknow.github.io`  
**Review branch:** `feat/affiliate-integration-20261207`  
**Scope:** Static source/configuration review of the GitHub Pages website. This is not a penetration test, browser runtime test, server/CDN configuration review, or affiliate-account verification.

## Executive summary

The site has several good baseline controls: a restrictive Content Security Policy (CSP) meta policy on the inspected pages, `object-src 'none'`, root-relative assets, external links using `noopener noreferrer` in inspected examples, a `security.txt` disclosure contact, and an API scaffold that is disabled and explicitly keeps secrets on a backend.

The main privacy issue found in the lead-enquiry flow was that submitted enquiry fields were copied into `sessionStorage` before the browser opened a pre-filled email. That local browser persistence was not needed for the visible flow. It has been removed on this development branch only. The existing email-compose flow remains; no email is sent automatically.

**No KAYAK or Booking.com destination link, affiliate URL builder, Agoda CID, provider preference, or live deployment was changed.** KAYAK/Booking.com IDs remain pending. No changes were made to `main`.

## Findings and actions

| ID | Risk | Finding | Action / recommendation |
|---|---|---|---|
| PRIV-01 | Medium | The lead form copied name, phone, email, travel dates, route, budget and notes into `sessionStorage`. | **Fixed on this branch:** removed the unnecessary `travelToKnowLeadDraft` session-storage write. The form still prepares its existing `mailto:` draft. |
| PRIV-02 | Medium | The enquiry is assembled into a `mailto:` URL/body. The browser opens the user's mail application; the website does not itself securely submit it to a backend. | Keep the user-initiated mail flow for now. Before adding backend submission, use HTTPS, server-side validation, rate limiting, access controls, retention limits and a privacy notice. Avoid logging full enquiry payloads. |
| AUTH-01 | Low (current implementation) | Sign-in, sign-up and password recovery handlers explicitly describe themselves as demos and say authentication/OTP are not connected. | This is safer than pretending to authenticate. Do not collect real passwords until a real backend identity provider, secure session handling, CSRF protections where applicable, recovery controls and abuse throttling are implemented. |
| CSP-01 | Medium | CSP is delivered using an HTML meta tag in inspected pages. A meta policy is useful but cannot provide every response-header control; notably, `frame-ancestors` is not supported from a meta policy. | Configure security response headers at the hosting/CDN layer if supported: CSP header, HSTS (after HTTPS/domain readiness), `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, and clickjacking protection via CSP `frame-ancestors` or `X-Frame-Options`. Do not change DNS/CDN settings as part of this code-only branch work. |
| CSP-02 | Low–Medium | The inspected CSP permits `https://davidmegginson.github.io` in `connect-src` for the airport CSV. This is a third-party runtime dependency. | Keep the current fallback. Consider pinning/hosting a reviewed airport dataset locally or adding integrity/availability monitoring in a separately tested change. |
| API-01 | Low (currently disabled) | `api-config.js` has an empty `baseUrl` and `ready: false`; `api-client.js` refuses requests until configured. | Keep disabled until a real HTTPS backend is available. Never put provider API secrets or private credentials in browser JavaScript or repository files. |
| GIT-01 | Not verified | Workflow permissions, deployment triggers, dependency automation, secret scanning and branch protection could not be fully verified from the source files retrieved for this review. | Inspect repository Settings and the actual workflow files before enabling or changing automation. Use least-privilege workflow permissions, pin third-party actions to reviewed immutable SHAs where practical, and enable secret scanning/dependabot where available. |
| SEC-01 | Positive control | `.well-known/security.txt` exists and identifies a security contact and preferred languages. | Keep its canonical URL and expiry current. |
| AFF-01 | Explicitly unchanged | Booking.com AID remains a placeholder; KAYAK affiliate tracking is not confirmed. Agoda CID is configured in the existing affiliate configuration. | Do not guess or insert IDs. Preserve the current KAYAK and Booking.com links exactly; update tracking only after the user's provider-issued ID/deeplink is received and approved. |

## Positive controls observed

- CSP meta policy on the homepage and inspected flight, hotel, contact and request-service pages includes `default-src 'self'`, `base-uri 'self'`, `object-src 'none'`, restricted script/style sources, and a narrow `connect-src`.
- `api-config.js` is disabled by default and documents that secrets belong on a backend.
- `api-client.js` checks the configured API destination and refuses requests while the API is not ready.
- The inspected new-window affiliate navigation uses `noopener,noreferrer`.
- `.well-known/security.txt` is present.
- The flight page currently labels KAYAK as an external search link and does not claim confirmed affiliate attribution.

## Change made on the development branch

File: `app.js`

Removed only this unnecessary operation from the lead form submit handler:

```js
sessionStorage.setItem("travelToKnowLeadDraft", JSON.stringify({ ...data, savedAt: new Date().toISOString() }));
```

The existing form validation/interaction, email subject/body composition, support email addresses, and modal flow were not intentionally changed. No KAYAK, Booking.com, Agoda, flight-search or hotel-search URL logic was changed.

## Verification status and limitations

- Source/configuration review completed for the files listed above.
- The lead-form storage statement was removed by an exact single-occurrence edit.
- The full browser flow, accessibility, mobile behaviour, production response headers, TLS configuration, GitHub Actions workflow permissions, dependency graph, secret history, DNS/CDN settings, and external-provider attribution were **not** dynamically tested.
- No penetration test, vulnerability scan, authenticated test, payment test, or real affiliate booking test was performed.
- No claim is made that the website is fully secure or that all vulnerabilities have been found.

## Next safe work sequence

1. Run the repository's existing regression checks and inspect all deployment workflows without changing their triggers.
2. Add static security regression checks for CSP presence, disabled API defaults, demo-auth disclosure, absence of enquiry PII persistence, and preservation of the provider-link configuration.
3. Perform browser-based smoke tests on the development preview for mobile/desktop navigation, flight/hotel search handoff, forms and external links.
4. Review hosting/CDN response headers and GitHub repository security settings without changing DNS or production deployment.
5. Prepare a reviewable pull request only after checks pass. Do not merge or deploy to the live site without the user's explicit approval.
