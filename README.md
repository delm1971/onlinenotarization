# OnlineNotarization.org — GitHub Pages website

This is a static HTML/CSS/JavaScript website package for GitHub Pages.

## What's included
- Modern responsive homepage and navigation
- 10 state-specific landing pages: TX, FL, NY, PA, IL, OH, AZ, NV, MI, VA
- State directory
- Document guides: power of attorney, affidavits, wills/estate documents, business documents
- Educational guides: how RON works, cost factors, ID requirements, acceptance, online vs. in-person
- Informational pages: About, Contact, Affiliate Disclosure, Privacy Policy, Terms
- Interactive informational readiness checklist (not a legal eligibility checker)
- XML sitemap, robots.txt, CNAME, favicon
- Proof affiliate referral links and outbound click event hooks

## Important before publishing
1. This package uses the Proof referral URL found on the existing live homepage:
   `https://app.proof.com/referral?campaign=ec0b8b62-8a6d-4934-b09a-ab64bf447554`
2. Confirm the referral URL is still active and belongs to your affiliate account.
3. Replace the GA4 placeholder in `assets/js/config.js` with your own GA4 Measurement ID. Then add the Google tag snippet as described below or use your preferred consent-aware analytics implementation.
4. Replace `REPLACE_WITH_YOUR_SEARCH_CONSOLE_TOKEN` in the HTML meta tag on every page with your Google Search Console verification token (or use DNS verification instead).
5. Replace the contact placeholder with a monitored email or contact endpoint.
6. Review the privacy policy to match the analytics and hosting tools you actually enable.
7. Have state-specific legal copy reviewed and verify every linked official state resource before launch. This site is informational, not legal advice.
8. Verify all claims, fees, supported document types, availability and identity requirements with Proof before publishing promotional promises.

## Publish to GitHub Pages
1. Download and unzip this package.
2. Open your GitHub repository for the site.
3. Back up the existing files.
4. Upload the contents of this folder to the repository root (not the enclosing folder).
5. Commit to the branch/folder configured for GitHub Pages.
6. In repository Settings → Pages, confirm the publishing source and custom domain.
7. Keep the `CNAME` file and confirm DNS records at your domain registrar.
8. Enable Enforce HTTPS after GitHub verifies the domain.
9. Visit `https://onlinenotarization.org/` and test mobile navigation, every internal link and all Proof CTAs.
10. Submit `https://onlinenotarization.org/sitemap.xml` in Google Search Console.

## GA4 click tracking
All Proof referral anchors are marked with `data-affiliate="true"`. They push an `affiliate_click` event to `dataLayer`; if GA4's `gtag` is installed, the event is also sent to GA4.
Set your Measurement ID in `assets/js/config.js` and add your approved Google tag code in the page head (or implement it through your consent manager). Do not enable analytics without updating your privacy disclosure and any required consent controls.

## Affiliate link handling
Outbound Proof links use `rel="sponsored nofollow noopener"` and open in a new tab. The existing referral URL is kept intact. No unverified sub-ID parameters are appended.

## Legal and editorial notes
- No page claims that a particular document is guaranteed eligible.
- No page guarantees that a recipient will accept a remote notarization.
- State pages link to official state notary resources and the National Notary Association's platform information.
- The readiness checklist is not a legal decision engine.
- Update the legal references and reviewed dates regularly.
