# OTA & Brand Consistency Checker

[**Try the live tool ↗**](https://pperezalves.github.io/ota-consistency-checker/)

Does the breakfast policy a guest sees on a booking site match the hotel's own offer? Compare the same room, rate and dates before requesting an update.

## Run a comparison

1. Enter a public English-language hotel FAQ or policy URL and up to two booking page URLs. Use direct links. The tool does not search for listings.
2. Click **Compare sources**. When a site blocks browser access or loads policies dynamically, paste its public policy text and run again. Text overrides URL retrieval. Keep the URL for attribution.
3. Verify suggestions against the excerpts and correct any dropdowns. Add the property, rate and dates. Export to CSV before leaving.

## Reproduce a test

Paste “Check-in: 4:00pm. Pets are not allowed.” as the official text and “Check-in: 3:00pm. Pets are not allowed.” as OTA A. Leave OTA B blank. Expect one conflict, one match and 14 missing comparisons. Consistency is 50% with coverage of 2/16.

## Method and limits

Each listing is compared separately with the official source. Consistency is matches divided by comparable pairs. Missing values are excluded and coverage is shown separately. Priority labels are editorial suggestions. This score does not measure search visibility or AI accuracy.

English pattern matching covers common phrases for eight policies, with whole-hour times and selected ages. It can miss exceptions, combine different offers or confuse guest and check-in ages. Multiple recognized values for a field are left for manual review. Missing means insufficient evidence.

Built with HTML, CSS and JavaScript. No API keys, server or external AI service. Browser requests go directly to supplied URLs without credentials. Pasted text stays in the tab. Use public data only. The CSV contains URLs and excerpts.
