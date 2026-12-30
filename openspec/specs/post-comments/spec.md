# post-comments Specification

## Purpose

Presents post comments to blog readers: the comment form and comment list on single posts, and a comment count link in the post overview.

## Requirements

### Requirement: Comment form fields are legible
The comment form SHALL render typed text and controls with sufficient contrast against their field backgrounds, and the unchecked consent checkbox SHALL be visibly distinguishable from the page background.

#### Scenario: Typed text is readable
- **WHEN** a visitor types into the comment, name, email, or website fields
- **THEN** the entered text is clearly legible against the light field background

#### Scenario: Unchecked consent checkbox is visible
- **WHEN** the comment form is displayed with the "Save my name, email, and website" checkbox unchecked
- **THEN** the empty checkbox control is visibly distinguishable from the page background

#### Scenario: Focused field is indicated
- **WHEN** a visitor focuses a comment form field or the checkbox
- **THEN** a visible focus indicator surrounds the field

### Requirement: Comment list styled for the HIP theme
On the single post view, comments SHALL be presented as a visually separated list without legacy ordered-list numbering, showing each comment's author, date, avatar, content, and reply link; threaded replies SHALL be indented beneath their parent comment.

#### Scenario: Post with comments
- **WHEN** a visitor views a single post that has one or more approved comments
- **THEN** each comment shows its author, date, avatar, content, and reply link, is separated from adjacent comments, and has no list number

#### Scenario: Threaded reply
- **WHEN** an approved comment has a nested reply
- **THEN** the reply is displayed indented beneath its parent comment

#### Scenario: Post without comments
- **WHEN** a visitor views a single post that has no approved comments
- **THEN** the comment form is displayed without an empty comment list

### Requirement: Overview shows linked comment count
The post overview SHALL display a link to the post's comments with the comment count in the post's metadata row when the post has at least one approved comment, and SHALL omit the comment link when the post has no approved comments.

#### Scenario: Post with one comment
- **WHEN** the overview lists a post that has one approved comment
- **THEN** the post metadata row shows a link to the post's comments labelled with the count (for example "1 comment") after the author

#### Scenario: Post with multiple comments
- **WHEN** the overview lists a post that has several approved comments
- **THEN** the comment link shows the number of comments (for example "3 comments")

#### Scenario: Post with no comments
- **WHEN** the overview lists a post that has no approved comments
- **THEN** no comment link or comment count is shown for that post
