# Sitemap Index Child Response Review

The top-level sitemap index can look healthy while a child file has moved or become unavailable. Build a checklist from the child locations in the published index and mark which children are required for the release.

## Procedure

Request each child location and track the status, final URL, and type of document returned. Parse the XML root to verify that the response is a sitemap rather than a branded error page. Look for duplicate child destinations after redirects and compare the results with the expected partition inventory. Report unauthorized cross-host redirects to the owner of the routing configuration.

## Example

If two child links redirect to the same sitemap, both requests can succeed while an entire section is absent from the resulting index.

## Record the result

Record one result per child and explain every redirect or intentional omission. Recheck affected children after the next deployment.
