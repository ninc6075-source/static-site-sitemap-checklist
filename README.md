# Static Site Sitemap Checklist

Use this checklist before submitting a static website sitemap. It also works as a release check after adding or retiring pages.

## Checklist

- [ ] Build the sitemap from the published site tree. If your project includes `build_sitemap.py`, run `py -3 build_sitemap.py` on Windows from the project root.
- [ ] Resolve every entry to an absolute HTTPS URL on the production hostname.
- [ ] Compare each listed URL with the canonical URL declared on the page.
- [ ] Exclude redirects, missing pages, and URLs you deliberately keep out of search.
- [ ] Open the deployed `sitemap.xml` and spot-check one homepage and one newly published page.

## Example

If `/guide/index.html` redirects to `/guide/`, list only `/guide/` when that is the preferred canonical URL.

## Further reading

[Static site sitemap setup guide]((http://ggpanalocasino.org/)))

<!-- github-publisher:index:start -->
## Documentation

- [Documentation Version Alias Review](docs/documentation-version-alias-review.md)
- [HTTP Response Regression Check](docs/http-response-regression-check.md)
- [Query Parameter Route Review](docs/query-parameter-route-review.md)
- [Asset Cache Release Sampling](docs/asset-cache-release-sampling.md)
- [Risk Disclosure Page Release Audit](docs/risk-disclosure-page-release-audit.md)
- [Static Build Output Inventory](docs/static-build-output-inventory.md)
- [Alternate Host Publication Check](docs/alternate-host-publication-check.md)
- [Public Download Index Maintenance](docs/public-download-index-maintenance.md)
- [Sitemap Resource Retirement Log](docs/sitemap-resource-retirement-log.md)
- [Sitemap Error Triage Worksheet](docs/sitemap-error-triage-worksheet.md)
- [Sitemap Publication Drift Review](docs/sitemap-publication-drift-review.md)
- [Sitemap XML Escaping Test](docs/sitemap-xml-escaping-test.md)
- [Page Inventory Diff Before Sitemap Generation](docs/page-inventory-diff-before-sitemap-generation.md)
- [Sitemap Duplicate Entry Review](docs/sitemap-duplicate-entry-review.md)
- [Sitemap Partition Planning Guide](docs/sitemap-partition-planning-guide.md)
- [Sitemap Coverage for Retired Pages](docs/sitemap-coverage-for-retired-pages.md)
- [Sitemap Host Consolidation Review](docs/sitemap-host-consolidation-review.md)
- [Sitemap XML Escaping Review](docs/sitemap-xml-escaping-review.md)
- [Compressed Sitemap Delivery Review](docs/compressed-sitemap-delivery-review.md)
- [Sitemap Image URL Parity Review](docs/sitemap-image-url-parity-review.md)
- [Sitemap Index Child Response Review](docs/sitemap-index-child-response-review.md)
<!-- github-publisher:index:end -->
