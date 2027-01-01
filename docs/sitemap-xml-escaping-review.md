# Sitemap XML Escaping Review

Use this check when a sitemap generator starts receiving URLs that contain query parameters or other characters with a special meaning in XML. Collect representative URLs from the same source inventory used by the production build.

## Procedure

Parse the generated file with an XML parser and inspect decoded location values. Compare them with the intended URLs, character for character. Check that URL percent encoding survives serialization and that XML escaping happens once. Test at least one URL containing more than one query parameter if those URLs are intentionally canonical.

## Example

A raw ampersand between two query parameters must be serialized as an XML entity. An XML parser should return the original ampersand as part of the decoded URL.

## Record the result

Keep the input URL, serialized entry, and decoded value together in the test record. Require a clean parse and an exact match for every selected value.
