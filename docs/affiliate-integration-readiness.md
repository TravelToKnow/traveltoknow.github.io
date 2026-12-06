# Affiliate integration readiness

This document tracks the provider inputs required before enabling monetized outbound links.
Do not merge or deploy this work until each provider's tracking has been validated in its partner dashboard.

## Current repository state

- KAYAK: `app.js` currently builds an ordinary KAYAK flight-search URL. No KAYAK Affiliate Network deeplink or tracking configuration is present.
- Agoda: `affiliate-config.js` contains CID `1979603`. Agoda hotel/flight outbound URLs add this CID. The site owner must confirm that `traveltoknow.com.bd` is registered and active for tracking in Agoda Partner Center.
- Booking.com: `affiliate-config.js` still contains `YOUR_BOOKING_AID`. The URL builder only adds an `aid` parameter after a real AID is configured.

## Required partner inputs

### KAYAK

1. Affiliate Network approval for Travel To Know.
2. A portal-generated flight deeplink or the exact integration instructions / tracking template supplied by KAYAK.
3. Confirmation of which flight search URL formats and parameters are supported for pre-filled routes, dates, passengers and cabin.

Do not guess KAYAK tracking parameters or use an ordinary KAYAK URL as proof of attribution. KAYAK's official process is approval followed by generating deeplinks in its Affiliate Portal.

### Agoda

1. Confirm CID `1979603` is the active CID assigned to Travel To Know.
2. Confirm `https://traveltoknow.com.bd` is registered/activated as the affiliate domain in Agoda Partner Center.
3. Supply a Partner Center-generated/tested destination link for any additional city IDs before adding them to the code.

The current code already appends the configured CID to Agoda outbound hotel and flight URLs. A successful redirect alone does not prove that a booking is attributed; validate through Agoda reporting / its approved test procedure.

### Booking.com

1. Supply the numeric Affiliate ID (AID) from Booking.com Affiliate Partner Centre.
2. Confirm the account is approved and the Travel To Know domain is registered if the programme requires it.
3. Validate that generated links contain the assigned `aid` parameter and that clicks/bookings appear in Partner Centre reporting.

Never provide a Partner Centre password, session cookie, API secret, or other login credential in chat or commit it to this repository.

## Acceptance checks before release

- Every monetized provider link uses the exact approved provider-generated tracking identifier or deeplink.
- Search criteria are retained only where the provider's documented deeplink format supports them.
- External links use HTTPS and approved provider hosts.
- Affiliate disclosures accurately describe which links are tracked.
- Click/booking attribution is verified in the provider dashboard or by the provider's approved test process.
- No production deployment occurs without explicit owner approval.
