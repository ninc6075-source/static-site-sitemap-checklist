# Static Build Output Inventory

Use this guide to compare a planned website release with the files that the static build actually produces. Start with the routes and assets the project expects to publish, including entries that should disappear after the release.

## Review steps

1. Export or record the complete output file list before uploading it. Check that the build folder is the one named in the release instructions.
2. Compare a representative sample of generated HTML paths with the publication inventory. Include one nested path and one path that changed in this release.
3. Check each sampled HTML file for required local styles, scripts, and image references. Confirm those files exist in the output tree with the expected spelling.
4. Review paths that should be retired or excluded. After deployment, check the production routes and confirm the relevant stale files were handled.

## Worked example

A relocated help article appears in the output at its new path, but an older file remains in the deployment directory. Decide how the old address should behave and update the release record before publishing.

## Acceptance and follow-up

Record the build reference, sample paths, missing files, and intentional removals. Save enough evidence to rerun the same comparison on the next release.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit tiktokaccount.org](https://tiktokaccount.org/)
<!-- github-publisher:resources:end -->
