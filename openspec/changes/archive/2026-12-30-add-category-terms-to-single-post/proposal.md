# Proposal

## Why

The post overview lists both tags and categories for each post, but the single post view only shows tags in its metadata row. Readers viewing a post cannot see which categories it belongs to or follow them, which is inconsistent with the overview.

## What Changes

- Add the post's categories to the metadata row of the single post template, positioned after the tags and before the site title.
- Render categories as plain comma-separated links without a label, matching the overview's category display and the existing tag display.
- Display the default category (e.g. *Uncategorized*) like any other category; no special handling or suppression is added.
- No template, CSS, PHP, JavaScript, or block-markup changes elsewhere.

## Capabilities

### New Capabilities

- `post-metadata`: how post metadata (tags, categories, date, author) is presented on the post overview and the single post view.

### Modified Capabilities

<!-- None: no existing capabilities are defined yet. -->

## Impact

- Affected code: `templates/single.html` only.
- No PHP, CSS, JS, or dependency changes.
