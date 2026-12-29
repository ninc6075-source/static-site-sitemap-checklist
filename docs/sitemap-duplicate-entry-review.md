# Sitemap Duplicate Entry Review

Review a generated sitemap when multiple route sources, collections, or templates can reference the same page. The goal is to distinguish exact repeated entries from different URLs that refer to one preferred page. Review the parsed addresses and the intended publication policy before changing the generation logic.

## Review steps

1. Parse the deployed or candidate sitemap and count exact repeated URLs. Record the generating sources if the build exposes them.
2. Group likely variants, including trailing-slash differences and tracking parameters, for editorial review. Keep legitimate distinct pages separate.
3. Compare each investigated group against the preferred URL in the release inventory. Check how redirecting or alternate routes behave in a small sample.
4. Fix duplicate inclusion in the route inventory or generator. Where a variant is intentional, document why it belongs in the sitemap.
5. Regenerate and parse the result. Check that the number of unique entries matches the approved sample before deploying.

## Worked example

A detail page enters the sitemap through both a category export and a standalone route list. Consolidate the generation rule and confirm the preferred URL appears once while the category itself remains present if intended.

## Acceptance and follow-up

Record the duplicate group, intended address, correction, and rerun date so a later release can reproduce the comparison.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit panalobetdownloadapk.org](https://panalobetdownloadapk.org/)
<!-- github-publisher:resources:end -->
