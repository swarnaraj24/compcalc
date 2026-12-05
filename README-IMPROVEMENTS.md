# CompCalc – improvement pass

This package preserves the existing static HTML/CSS/JavaScript architecture and URL paths.

## What changed
- Repositioned the homepage around sales compensation and commission education.
- Expanded the sales commission page with flat-rate, progressive-tier, accelerator, draw and plan-rule explanations.
- Expanded the OTE page with pay-mix, quota-to-OTE, attainment and job-offer comparison guidance.
- Expanded the hourly pay page with annualization assumptions, pay frequency and variable earnings examples.
- Expanded the margin/markup page with discount impact, target-margin pricing and revenue-vs-gross-profit commission examples.
- Expanded About with purpose, audience, methodology, editorial and correction information.
- Corrected gross-profit wording on the margin calculator (the calculator does not calculate net profit).
- Added non-negative input guards to calculator calculations and improved small-screen content layouts.
- Added canonical URLs and corrected sitemap URLs to match the actual `.html` files and directory index routes.

## Important assumptions and limitations
- Calculator outputs are estimates, not payroll, tax, legal or employer-plan determinations.
- The commission tier calculator currently models progressive/marginal tiers; it does not provide a retroactive tier switch.
- The OTE scenario model is straight-line up to 100% attainment and applies the selected multiplier to incremental attainment above 100%.
- The hourly calculator does not calculate overtime premiums, taxes or jurisdiction-specific deductions.
- The margin calculator calculates gross profit from the entered cost and selling price; it does not calculate net profit or operating expenses.
- The 12 standalone educational article URLs discussed in the plan have not been created in this pass. This pass expands the existing calculator and About pages first.

## Before deployment
1. Test each calculator in the browser using zero, boundary, negative-pasted and high-value inputs.
2. Confirm that the contact form works with the current Web3Forms configuration.
3. Verify the live canonical host and all sitemap URLs.
4. Check the rendered pages on mobile and desktop.
5. Review Privacy Policy wording against the actual analytics, advertising, hosting and contact-form services enabled on the live site.
6. Submit the updated sitemap in Search Console after deployment.
7. Reapply for AdSense only after reviewing the deployed site as a complete visitor experience.

No AdSense approval is guaranteed by these changes.
