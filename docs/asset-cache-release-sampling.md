# Asset Cache Release Sampling

Use this guide when a static site's scripts, styles, or shared images change. A small sample of published pages can reveal when visitors receive a mixture of old and new assets after deployment.

## Review steps

1. Before the release, record the asset names referenced by a homepage and two representative pages. Choose at least one shared stylesheet or script.
2. After publishing, compare the visible page and asset paths with the approved build. Open the exact assets referenced by the published HTML.
3. Repeat the sample in a fresh session and in a session used before the release. Note differences that may be explained by stored responses.
4. For an outdated sample, identify the layer producing it before changing shared settings. Record the final asset URL and the build it should represent.

## Worked example

A page names the new stylesheet, but the rendered layout still follows the earlier version. Confirm the actual response matches the expected build and note whether the old data was served by the browser or by the hosting layer.

## Acceptance and follow-up

A passing release shows matching HTML and asset versions in the agreed sample. Keep the observation date and the tested routes in the release log.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit whitelistaccount.com](https://whitelistaccount.com/)
<!-- github-publisher:resources:end -->
