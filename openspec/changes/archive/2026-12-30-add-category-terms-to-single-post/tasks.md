# Tasks

## 1. Single Post Metadata

- [x] 1.1 Insert `<!-- wp:post-terms {"term":"category","fontSize":"normal"} /-->` in `templates/single.html` immediately after the `post_tag` terms block and before the site-title block; verify the template contains date, author, tags, categories, site title in that order in `.hip-post-props`
- [x] 1.2 Verify no other files change: `git diff --stat` lists only `templates/single.html` (excluding `openspec/`)

## 2. Verification

- [x] 2.1 View a single post with multiple categories and confirm the metadata row shows tags then comma-separated category links with no label, before the site title
- [x] 2.2 View a single post with only the default category and confirm that category is displayed as a link like any other
- [x] 2.3 View a single post with no categories and confirm no category links render and the rest of the metadata row is unchanged

## Workflow follow-up

- Archive the change after the project's review requirements are satisfied.
