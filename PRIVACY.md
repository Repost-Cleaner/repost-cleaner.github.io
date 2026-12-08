# Privacy Policy for Repost Cleaner for TikTok

**Last Updated:** December 2026

Repost Cleaner for TikTok ("the Extension") is an independent browser utility designed with a local-first architecture. This Privacy Policy explains what information the Extension accesses, stores, and transmits when you use it in Google Chrome.

## 1. No TikTok Credentials or Session Cookies Collected

The Extension runs directly inside your active, logged-in TikTok web session (`https://www.tiktok.com/*`) in Chrome. We never ask for, view, record, transmit, or store your TikTok username, password, authentication tokens, or session cookies.

## 2. Local-Only Storage of Cleanup Data (`chrome.storage.local`)

All core cleanup data stays on your own device using Chrome's local storage (`chrome.storage.local`), including:

- Scanned repost metadata (such as video links/IDs, creator handles, captions, and thumbnail URLs displayed while you review and filter items)
- Your selection preferences, batch limits, filter settings, and the "Auto-refresh TikTok when finished" setting
- Your free removal allowance counter (120 free removals per rolling 24 hours) and reset timer
- Active cleanup progress, activity logs, and optional CSV cleanup receipts that you choose to download

To return you to your Reposts tab after an automatic refresh, the Extension briefly sets a temporary flag in the TikTok tab's `sessionStorage`, which it clears as soon as the page reloads.

We do not operate a backend server or cloud database that collects or stores your TikTok reposts or browsing history.

## 3. Optional Pro Subscription (ExtensionPay and Stripe)

The Extension is free to use with 120 removals every 24 hours. If you choose to subscribe to the optional **Pro Monthly** plan ($3.99 per month, cancel anytime), payments and subscription management are handled by **ExtensionPay**, a payment service for browser extensions, with card payments processed by **Stripe**.

- When the Extension is installed, the ExtensionPay library bundled inside it creates an anonymous identifier (API key) with ExtensionPay's servers (`extensionpay.com`) and records the install date. These are used only to link a subscription to your copy of the Extension.
- When you click **Upgrade to Pro**, **Manage / Cancel Subscription**, or **Restore Purchase**, an ExtensionPay page opens in a new tab. There you provide your email address to ExtensionPay, and payment details are entered on Stripe's secure checkout. ExtensionPay keeps your email address and subscription status so it can bill your subscription, let you cancel it, and let you restore it on another device or after reinstalling.
- The Extension checks with ExtensionPay whether your subscription is active. ExtensionPay returns your subscription status, including whether you have paid, when, and any scheduled cancellation date, and may include the email address on your account. The Extension uses this status only to unlock Pro features and to show your subscription state (for example, "PRO ACTIVE" or the date a cancellation takes effect).
- The Extension includes a small script that runs only on ExtensionPay's own checkout pages (`https://extensionpay.com/*`), so the checkout page can tell the Extension when a payment is complete and Pro can unlock right away. It does not run on any other website besides TikTok.
- The ExtensionPay library stores its identifier, install date, and your cached subscription status in Chrome's extension storage (`chrome.storage.sync`). If you have Chrome Sync turned on, Google may sync this data between your signed-in Chrome browsers.
- Your card details are processed by Stripe and are never seen or stored by the Extension or by us.

## 4. Third-Party Services

The only outside services the Extension uses are **ExtensionPay** and **Stripe**, and only for the optional subscription described in Section 3. Their handling of your data is governed by their own policies:

- ExtensionPay: <https://extensionpay.com>
- Stripe Privacy Policy: <https://stripe.com/privacy>

Video thumbnails and other media shown in the Extension are loaded directly from TikTok's servers, in the same way the TikTok website itself loads them. The Extension does not send any of your data to TikTok beyond the normal actions you ask it to perform within your own TikTok session.

## 5. Diagnostics and Support Reports

If a feature or page element stops working and you click **Copy Debug Log** or **Report Issue**, diagnostics (such as recent log lines, current tab URL, extension version, and selector status) are only shared if you manually copy or email them to support. Nothing is sent automatically in the background.

## 6. Data Retention and Deletion

Cleanup data the Extension stores lives only in your browser. You can remove it at any time by uninstalling the Extension, which deletes all of its local data. We do not keep a copy of your cleanup data anywhere else, because we do not operate servers that collect it.

If you subscribed to Pro, ExtensionPay and Stripe keep subscription and billing records (such as your email address and payment history) under their own policies. Uninstalling the Extension does not cancel a subscription, so cancel it first using **Manage / Cancel Subscription**. To ask for those records to be deleted, contact us at the address below or contact ExtensionPay directly.

## 7. No Tracking, Advertising, or Selling Data

- We do not use third-party analytics SDKs, ad trackers, fingerprinting, or data brokers.
- We do not sell, rent, or trade user data to third parties.
- We do not use or transfer user data for purposes unrelated to the Extension's single purpose.
- We do not use or transfer user data to determine creditworthiness or for lending purposes.

## 8. Independent Tool Notice

Repost Cleaner for TikTok is an independent utility and is not affiliated with, endorsed by, sponsored by, or partnered with TikTok or ByteDance Ltd.

## 9. Changes to This Policy

If we update this Privacy Policy, the new version will be posted here with a new "Last Updated" date.

## 10. Contact

For privacy questions, support, or data inquiries, contact: **[YOUR-SUPPORT-EMAIL@DOMAIN.COM]**
