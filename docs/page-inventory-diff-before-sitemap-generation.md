# Page Inventory Diff Before Sitemap Generation

Use this checklist before generating a new sitemap from a changing static site. Compare the previous release inventory with the proposed routes to identify additions, removals, and renames before publishing the sitemap. Use the same hostname and path format in both inventories.

## Review steps

1. Export the previously approved route list and the current candidate list. Record the source revision and date for both.
2. Compare the two sets and classify unexpected differences separately from planned changes. For a rename, identify both the former and current path.
3. Review each retired path with the content owner. Record whether it has a replacement and what the release plan says about its treatment.
4. Check that the current sitemap input includes the new public routes and omits retired or intentionally excluded routes.
5. After generation, compare the parsed sitemap with the approved candidate list and verify a small deployed sample.

## Worked example

A collection rename adds a new landing page but removes an older route still present in the previous sitemap. Record the route pair, confirm the intended handling of the former path, and review the regenerated output.

## Acceptance and follow-up

Retain the two inventory versions, approved differences, and the date the live sitemap was checked.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit nustarapkdownload.com](https://nustarapkdownload.com/)
<!-- github-publisher:resources:end -->
