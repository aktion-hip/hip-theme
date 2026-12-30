# Proposal

## Why

Comments already render on single posts, but the comment section drops WordPress's legacy markup into the HTML5UP theme reset with no dedicated styling. Typed text in the comment form is nearly unreadable (white text on the light `#a1e1f7` field background), the unchecked consent checkbox is practically invisible, and the comment list shows raw numbered-list defaults that don't match the rest of the HIP theme. The post overview also gives no indication of which posts have comments.

## What Changes

- Make the comment form legible: dark text on the light form fields, readable placeholder text, a visible unchecked consent checkbox, and a clear focus treatment.
- Style the single-post comment list and form to fit the HIP theme: remove legacy ordered-list numbering, separate comments, style author/date/avatar/content/reply link, indent threaded replies, and tidy section headings and form layout.
- Show a comment count link in each post's overview subtitle metadata (after the author) pointing to the post's comments; omit it for posts with no comments.
- Keep the single-post template's existing `wp:post-comments` block and legacy comment markup; the change is styling plus an overview metadata block (and a small filter to omit the zero-comment link).
- No changes to the comment submission flow, threading logic, or WordPress Discussion settings.

## Capabilities

### New Capabilities

- `post-comments`: presentation of post comments to blog readers — a legible comment form and styled comment list on single posts, and a comment count link in the post overview.

### Modified Capabilities

<!-- None: no main specs exist yet. -->

## Impact

- Affected code: `assets/css/hip.css`, `parts/post-list.html`, and `functions.php` (small filter to hide the comment link when a post has no comments).
- No dependency or data model changes.
