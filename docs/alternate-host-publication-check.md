# Alternate Host Publication Check

Review how readers reach the preferred static site when an alternate hostname, preview address, or migration host is also present. List the intended behaviour of every hostname before touching routing or search files. A review should record both the path requested and the content eventually served.

## Review steps

1. Build a table with each hostname and the expected handling for its root and one nested guide.
2. Open each sample and record the first response, final URL, and visible page. Compare the observed route with the approved host policy.
3. Inspect internal links, sitemap locations, and preferred URL declarations on the production host. Check that they agree on the addresses intended for public use.
4. If an alternate host is meant to be restricted, ask the host owner to verify the intended access behaviour using an approved signed-out test.
5. Recheck after changing DNS or hosting rules and record when the expected behaviour became visible.

## Worked example

The alternate homepage leads to production, but an old nested guide remains accessible under the previous host. Record the two outcomes and have the owner align the nested path with the approved migration plan.

## Acceptance and follow-up

Log hostname, route, expected outcome, actual outcome, and reviewer for each sample.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit hawkplaybackup.net](https://hawkplaybackup.net/)
<!-- github-publisher:resources:end -->
