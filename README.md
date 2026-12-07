# JW Digital — studio repositioning
Deploy the contents of this directory as the Netlify publish root. Existing clean URLs, redirects, verification file, project imagery, capability statement and Formspree inquiry endpoint are retained. New /agencies landing page; updated sitemap and contact routing.

## Before publishing
- Verify portfolio examples and permission to display third-party names and images; identify the actual paid client if you want to label it separately.
- Verify current vendor registrations and the existing capability statement; its PDF was retained unchanged. Confirm accessibility scope and resources before accepting projects.
- Send a real test inquiry through Formspree after deployment; no live submissions were made during development.
- Legacy portal was disabled because it fetched project records client-side and used email-only access. Immediately restrict/revoke the old SteinHQ endpoint at the provider and review historical access; removing the frontend does not secure that remote endpoint. Use authenticated server-side access if rebuilding a portal.
- Legacy public intake and direct checkout were replaced with direct support/invoice requests; the previous payment-intent endpoint returns 410. Confirm no active payment/onboarding links depend on the old flow. Use project-specific Stripe invoices or payment links.
- Existing legal terms retained for historical purchases; review with appropriate counsel for the new proposal-based model. Privacy text adjusted to remove outdated portal claims.
- No live deployment or third-party configuration changes have been made.


## SEO expansion (December 7, 2026)
Nine distinct service pages, metadata, organization/service/breadcrumb JSON-LD, internal links, WebP portfolio images, image dimensions and 18-URL sitemap. Existing clean URLs and legacy redirects retained. Formspree receives explicit landing source and UTM parameters if provided on contact URL; successful submissions push a generate_lead event to dataLayer. No analytics provider or measurement ID is configured, so analytics reporting requires a separately configured tag and appropriate privacy disclosure. No ranking guarantees. Verify live URLs, redirects, form submissions and page rendering after deployment.

## Final inquiry-only update
Starting prices added on service pages; agency and public-sector work remains custom quoted. Public portal, payment and onboarding pages removed and redirected to contact; payment function removed. Inquiries retain Formspree and source tracking. Updated prospective terms and privacy wording to reflect private invoices; review with counsel. Earlier agreements unaffected. All 18 sitemap URLs retained. Verify live deployment and submit a real test inquiry. Disable any legacy payment links or SteinHQ access at their providers separately.
