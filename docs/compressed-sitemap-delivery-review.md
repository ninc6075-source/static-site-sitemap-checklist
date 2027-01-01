# Compressed Sitemap Delivery Review

A compressed sitemap must be usable through the public delivery path as well as during the build. Pick a generated compressed sitemap and, where relevant, the sitemap index that references it. Record the filename and expected uncompressed entry count.

## Procedure

Download the published file through the same host listed in the index. Inspect the response headers to distinguish a gzip file from HTTP content compression applied by the server. Decode exactly the compression layers the response actually uses, then parse the resulting XML. Check the first and last location and compare the count to the build output.

## Example

A request can return an HTML error page with a success status when a static host falls back to its home route. Parsing the downloaded payload catches this failure.

## Record the result

Record the byte size, response headers, parsed count, and any failure. Confirm the index references the same compressed file that passed the check.
