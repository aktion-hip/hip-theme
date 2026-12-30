# post-metadata Specification

## Purpose

Presents a post's tags and categories to blog readers in the post overview and in the single post view.

## Requirements

### Requirement: Single post view displays categories after tags
The single post view SHALL display the post's categories in the post metadata row, positioned after the tags and before the site title.

#### Scenario: Post has tags and categories
- **WHEN** a visitor views a single post that has both tags and categories
- **THEN** the metadata row shows the tags followed by the categories, before the site title

#### Scenario: Post has categories but no tags
- **WHEN** a visitor views a single post that has categories but no tags
- **THEN** the metadata row shows the categories after the author and before the site title

### Requirement: Categories render as plain comma-separated links
The single post view SHALL render each category as a link to its category archive, separated by commas, without a label or prefix.

#### Scenario: Multiple categories
- **WHEN** a post belongs to multiple categories
- **THEN** each category is shown as a link and the links are separated by commas with no label

#### Scenario: Default category
- **WHEN** a post's only category is the site's default category
- **THEN** the default category is displayed as a link like any other category

#### Scenario: No categories
- **WHEN** a post has no categories assigned
- **THEN** no category links are rendered and the rest of the metadata row is unchanged
