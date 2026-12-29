# Sitemap XML Escaping Test

Use this guide to test a generated XML sitemap after changing a URL builder or page inventory. Parse the file rather than relying on how it looks in a browser. A small test set should cover normal paths and any special characters the publication system allows in an intended URL.

## Review steps

1. List a normal URL, a URL with multiple query parameters if your site intentionally includes it, and a path with percent-encoded characters.
2. Generate the sitemap and open it with an XML parser. Record any parsing error and the source URL associated with that entry.
3. Read the decoded URL value returned by the parser. Check that it matches the intended URL rather than comparing only the visible XML text.
4. Compare the original URL inventory with the parsed entries to find characters that were escaped twice or copied incorrectly.
5. Rerun the same sample after fixing the generator and verify one deployed sitemap response, not only the local file.

## Worked example

A URL contains two query fields separated by an ampersand. The XML uses an entity reference for that separator, and the decoded sitemap entry still contains the intended query string.

## Acceptance and follow-up

A passing test has valid XML and the expected decoded URLs. Keep the fixtures and recorded results alongside the sitemap generator.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit panaloapk.net](https://panaloapk.net/)
<!-- github-publisher:resources:end -->
