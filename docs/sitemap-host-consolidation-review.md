# Sitemap Host Consolidation Review

Run this review when legacy and current hostnames coexist during a site migration. List the approved origin and the intended disposition of each legacy hostname before sampling the sitemap.

## Procedure

Fetch the generated sitemap and inspect the origin of every location. Verify protocol, hostname, and port against the approved origin. Sample paths that moved from old subdomains and compare their final landing URLs with their canonical tags. If separate sitemaps are intentional, review each host against its own inventory.

## Example

If a help article moves from a support subdomain to the primary site, its sitemap entry should use the target origin and the final article path approved for that release.

## Record the result

Save counts by origin and a short list of exceptions. Each unexpected legacy host should have an owner and a decision before publication.
