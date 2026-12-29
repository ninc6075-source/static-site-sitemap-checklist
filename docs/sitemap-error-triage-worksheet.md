# Sitemap Error Triage Worksheet

Use this worksheet when a sitemap cannot be read or a set of URLs is reported as problematic. Separate failures of the sitemap file from failures of individual entries. Work with a small representative sample before making changes that affect the whole site.

## Review steps

1. Record the sitemap URL, hostname, observation time, and the exact reported error or affected path.
2. Open the sitemap directly and record the visible format and response status. Confirm that redirects, fallback pages, or access restrictions do not change what the reviewer receives.
3. Parse the file and check a few representative entries against the current public route inventory. Distinguish malformed entries from valid URLs that lead to an unexpected response.
4. Record whether the issue belongs to hosting, generation, or the destination page. Assign it to the corresponding owner.
5. Repeat the original test after the fix. Save the response, sample URL results, and any follow-up submission date.

## Worked example

A sitemap route returns a successful response but serves an HTML fallback rather than XML. Correct the deployment path and reopen the file before investigating individual page entries.

## Acceptance and follow-up

Close the issue when the reported failure is reproducible before the correction and absent from the same sample afterward.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit nustardownloadapk.com](https://nustardownloadapk.com/)
<!-- github-publisher:resources:end -->
