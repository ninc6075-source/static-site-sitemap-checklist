# Sitemap Publication Drift Review

Run this review when published pages move faster than the sitemap release schedule. Compare the live sitemap with the approved list of public page routes so older additions and retirements remain visible. Review the two inventories using the same hostname, indexing scope, and observation date.

## Review steps

1. Export the expected indexable route inventory from the current publication record.
2. Parse the live sitemap into a list of absolute addresses. Note which hostname and sitemap revision were sampled.
3. Compare the two lists and classify missing new routes, unexpected old entries, and preferred-address differences separately.
4. Verify representative differences against the deployed pages and their intended indexing status. Record any intentional exclusions with a reason.
5. Regenerate or correct the appropriate source, deploy the change, and compare the two lists again.

## Worked example

A new guide is linked from its section but missing from the deployed sitemap because the sitemap was generated before the guide was published. Update the publication order and rerun the comparison.

## Acceptance and follow-up

Keep the sitemap location, inventory revision, discrepancy count, and responsible owner in the release notes.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit okbetdownloadapk.com](https://okbetdownloadapk.com/)
<!-- github-publisher:resources:end -->
