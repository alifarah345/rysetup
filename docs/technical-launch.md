# Technical launch checklist

## English and Arabic production release

1. In Sanity Studio, review the published page entries. Confirm the home page, the service offers and the packages. Publish the approved English and Arabic title and intro for every fixed route. Publish complete body text for the Privacy Policy and Terms. The build requires website approval, and service entries also require owner confirmation. Remove any copied Markdown fences from the Sanity fields. The website strips standalone triple-backtick lines at render time as a fallback.
2. Update the policy to describe optional mobile number collection for inquiry follow-up through Web3Forms. The form still requires email for Reply-To. The number is only sent with the inquiry and is excluded from the analytics event.
3. Verify a production-mode build with the existing Sanity read settings and Web3Forms access key. When ready for launch, use `RY_PUBLIC_RELEASE=true` in the Hostinger environment for rysetup.com and rebuild the approved Git commit. Keep `RY_EXTRA_LOCALES` unset for the initial English and Arabic indexing release if the new translations are still in review.
4. Check robots.txt, sitemap.xml, the language alternates and page-level indexing on both languages. Verify that confirmed service labels and stray fences are gone, each contact form reaches the inbox, and the analytics notice leaves the page usable on mobile. Submit the sitemap in Google Search Console after the live checks pass.

## Simplified Chinese and Russian

1. Rebuild and deploy the updated Sanity Studio separately so editors can use the Simplified Chinese and Russian fields for pages and FAQs. The website routes are `/zh-Hans/` and `/ru/`. A shared language menu keeps visitors on matching pages when a translation is available.
2. Use `RY_EXTRA_LOCALES=true` in a private review build. The built-in UI and short starter copy are translated. Review the translated CMS bodies, legal pages, and FAQ answers with fluent reviewers. Published articles appear at an additional language URL only if its title, intro and body are available in that language.
3. After translation approval, enable the locale flag in the production build and verify titles, URLs, language alternates, phone submissions, and analytics consent in all four languages. A production build fails if a required page translation is missing.

The live site is configured independently of this checkout. Changes here do not alter Sanity entries or Hostinger settings.
