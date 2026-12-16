# OTA & Brand Consistency Checker

[**Open the interactive demo ↗**](https://pperezalves.github.io/ota-consistency-checker/)

A guest sees breakfast included on a hotel's website and an extra charge on a booking platform. Before asking anyone to change the listing, check whether both offers cover the same dates, room and rate.

This browser tool helps hotel teams review six policies across two online travel agencies (OTAs) against the official site. All sample data is fictional.

## Try it in 30 seconds

1. Open the demo. The 12 comparisons start with **3 conflicts, 2 missing values and 7 matches**.
2. Under Breakfast, change OTA A from Extra charge to Included. Conflicts drop to 2 and matches rise to 8.
3. Filter by Missing to see which policies need more evidence. Both channels remain visible for context.
4. Export the CSV to keep all 12 comparisons, including those outside the filter.

## How to use it for a review

Start a blank audit. Record the property and stay details, then manually select the published terms for each channel. Keep the original source links and screenshots separately. A missing reference makes both comparisons for that policy incomplete. A conflict signals a difference, not which source is correct.

The categories are intentionally limited. Check-in times use whole hours. If a term does not fit, leave it unlisted and review it separately. Confirm changes with the property.

## Implementation

One self-contained HTML file with CSS and vanilla JavaScript. Open index.html locally in a browser. No build step, live scraping, external APIs or persistent storage. Export before refreshing.

[Patricia Perez](https://github.com/pperezalves) · SEO & AI Search
