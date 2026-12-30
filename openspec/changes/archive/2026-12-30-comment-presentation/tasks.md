# Tasks

## 1. Comment Form Legibility

- [x] 1.1 In `assets/css/hip.css`, make comment form fields legible: dark text color (`#242943`) on the `#a1e1f7` field background for text inputs and textarea, readable placeholder color, and a visible focus border; verify on a live single post that typed text and any placeholder contrast with the field background
- [x] 1.2 In `assets/css/hip.css`, make the comment consent checkbox visible when unchecked (visible box/tick styling) and give it a clear focus indicator; verify on a live single post that the unchecked consent box is distinguishable from the page background
- [x] 1.3 Ensure the submit button and existing `.hip-post` form styling are not broken by the new rules; verify the comment form still displays its submit button and fields correctly on a live single post

## 2. Comment List and Form Presentation

- [x] 2.1 In `assets/css/hip.css`, style the single-post comment list: remove ordered-list numbering, add separation between comments, style author/date/avatar/content/reply link, and indent nested replies (`ol.children`); verify on a post with comments (post 15 / post 1 on the dev site) that the markup shows author, date, avatar, content, reply link, no list numbers, and indentation for threaded replies
- [x] 2.2 In `assets/css/hip.css`, style the comment section headings and comment form layout (spacing, labels, notes, reply title) consistent with the HIP theme; verify the comment form looks arranged correctly on a post with comments and on a post without comments

## 3. Overview Comment Link

- [x] 3.1 In `parts/post-list.html`, add `<!-- wp:post-comments-link /-->` to the `.hip-subtitle` row immediately after the post-author block; verify the block order in the template is date, tags, categories, author, comment link
- [x] 3.2 In `functions.php`, add a `render_block_core/post-comments-link` filter that returns empty output when the current post has zero approved comments; verify on the overview that posts with comments show a linked count and posts without comments show no comment link
- [x] 3.3 Verify the overview comment link text and target: count matches the post's approved comments (e.g. "1 comment" / "3 comments") and href points to the post's `#comments` anchor; verify it sits inline with the other `.hip-subtitle` metadata

## 4. Integration Verification

- [x] 4.1 Verify the single post view still shows post metadata (date, author, tags, categories, site title) and comments (list + form) without regressions on posts with and without comments
- [x] 4.2 Verify `git diff --stat` lists only `assets/css/hip.css`, `parts/post-list.html`, and `functions.php` (excluding `openspec/`)

## Workflow follow-up

- Archive the change after the project's review requirements are satisfied.
