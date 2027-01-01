# Sitemap Coverage for Retired Pages

A retired page can stay in a generated sitemap when the inventory and routing rules are maintained separately. Make a worksheet of pages scheduled for retirement, with their expected responses and any replacement URLs.

## Procedure

Generate the sitemap from the release candidate and search its parsed location values for each retired URL. Test the old paths against the routing plan. For a redirect, compare the replacement's canonical URL with the entry in the sitemap. For a page intentionally removed without replacement, confirm there is no entry for the old URL.

## Example

If a support article is replaced by a broader guide, check that the new guide is listed under its final URL and the old article is removed from the inventory used to generate the sitemap.

## Record the result

Record the retirement disposition beside each checked URL and send any recurring stale entries to the owner of the inventory feed.
