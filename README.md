<p align="left">
  <img src="assets/favicon.svg" alt="CookieShift Logo" width="48" height="48" />
</p>

# CookieShift Consent Mode — GTM Community Template

Integrates **CookieShift CMP** with **Google Consent Mode v2**, automatically synchronizing visitor consent preferences (`analytics_storage`, `ad_storage`, `ad_user_data`, `ad_personalization`) with Google tags to support privacy-conscious measurement.

---

## Overview

The **CookieShift Consent Mode** Google Tag Manager Community Template loads CookieShift's CMP runtime (`cmp.js`) and connects visitor consent decisions directly to Google Tag Manager's Consent Mode APIs (`setDefaultConsentState` and `updateConsentState`).

- **Default-denied initialization:** Establishes `denied` defaults for optional storage before Google tags fire.
- **Real-time synchronization:** Updates Consent Mode v2 signals immediately when visitors accept, reject, or change preferences.
- **Least-privilege sandbox:** Fixed to `https://cookieshift.com/cmp.js` with no arbitrary URLs, no cookie reads, and no `dataLayer` clutter.

## Requirements

- A **Google Tag Manager (Web)** container.
- An active **CookieShift** account and your **CookieShift Site ID (UUID)**.
- No duplicate `gtag('consent', 'default', ...)` scripts on the same page.

## Installation

1. In Google Tag Manager, open **Templates → Tag Templates → Search Gallery** and add **CookieShift Consent Mode**.
2. Go to **Tags → New → Tag Configuration** and select **CookieShift Consent Mode**.
3. Enter your **CookieShift Site ID (UUID)** from the CookieShift dashboard.
4. Optionally adjust **Consent wait_for_update (ms)** (default: `1500`).
5. Set **Triggering** to **Consent Initialization – All Pages**.
6. Open **GTM Preview** and **Google Tag Assistant** to verify:
   - `consent` `default` fires on **Consent Initialization** with `analytics_storage`, `ad_storage`, `ad_user_data`, and `ad_personalization` set to `denied`.
   - `consent` `update` fires after a banner decision.
7. **Publish** the GTM container.

### Loading Order & Avoiding Duplicates

- Always fire this tag on **Consent Initialization – All Pages** (never **All Pages**) so default consent states are set before GA4, Google Ads, or other tags execute.
- Do **not** install the CookieShift WordPress, Shopify, or standalone `<script>` snippet separately on the same page unless configured with `gcmOwner: "gtm"` (`data-gcm-owner="gtm"`), as this template owns Google Consent Mode (`?gcm_owner=gtm`).

## Configuration

| Field | Required | Default | Description |
|---|---|---|---|
| **CookieShift Site ID** | Yes | — | Your CookieShift property UUID. Validated against UUID v1–v5 format. |
| **Consent wait_for_update (ms)** | No | `1500` | Milliseconds Google tags wait for CookieShift to update Consent Mode after defaults. |

## Consent Mode v2

### Supported Consent Signals

| CookieShift Category | Google Consent Mode v2 Signal(s) | Default |
|---|---|---|
| `analytics` | `analytics_storage` | `denied` |
| `marketing` | `ad_storage`, `ad_user_data`, `ad_personalization` | `denied` |
| `preferences` | `functionality_storage`, `personalization_storage` | `denied` |
| `necessary` | `security_storage` | `granted` |

> **Note:** Google Enhanced Conversions (`user_provided_data`) is not currently implemented in CookieShift.

### Basic Consent Mode

In **Basic Consent Mode** (default), Google tags are blocked from loading until the visitor grants the required consent category.

### Advanced Consent Mode

In **Advanced Consent Mode**, Google Consent Mode–compatible tags (`gtag.js`, `gtm.js`, `/g/collect`) may load while storage signals remain `denied` (with `ads_data_redaction` enabled). Non-Google marketing pixels remain blocked until consent is granted.

## Consent Updates & Withdrawal

- **Consent Updates:** When a visitor accepts or customizes preferences, CookieShift notifies the template via `CookieShift.registerConsentListener`, which immediately calls `updateConsentState`.
- **Consent Withdrawal:** When a visitor withdraws consent via the CookieShift revisit button/preferences modal, affected signals immediately transition back to `denied` for subsequent hits.

## Troubleshooting

- **Google tags fire before consent:** Verify the trigger is **Consent Initialization – All Pages**, not **All Pages**.
- **Duplicate `consent` commands in Tag Assistant:** Ensure no other CMP script or custom HTML tag is calling `gtag('consent', 'default', ...)`.
- **Banner or updates not appearing:** Confirm your **Site ID (UUID)** is valid and `https://cookieshift.com/cmp.js` is allowed by your site's Content Security Policy (CSP).

## Privacy Considerations

- `injectScript` loads only `https://cookieshift.com/cmp.js?site_id=<UUID>&gcm_owner=gtm`.
- The template does not read cookies, does not collect personal data, and does not push arbitrary `dataLayer` events.

## Frequently Asked Questions

**Can I use this with GA4 and Google Ads?**
Yes. Both GA4 (`analytics_storage`) and Google Ads (`ad_storage`, `ad_user_data`, `ad_personalization`) respect the Consent Mode v2 signals managed by this template.

**Does this template support Enhanced Conversions?**
No. Enhanced Conversions (`user_provided_data`) is not currently implemented in CookieShift.

## Support & Documentation

- **Website:** [https://cookieshift.com](https://cookieshift.com)
- **Documentation:** [https://cookieshift.com/docs](https://cookieshift.com/docs)
- **Issues:** [https://github.com/getcookieshift/cookieshift-gtm-template/issues](https://github.com/getcookieshift/cookieshift-gtm-template/issues)

## Version History

- **1.0.0** (`84d2bc7`): Initial CookieShift Consent Mode Community Template (Consent Initialization, Site ID UUID, Consent Mode v2 sync).

## License

Apache License 2.0 — see [LICENSE](LICENSE).
