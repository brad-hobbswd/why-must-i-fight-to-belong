# Why Must I Fight to Belong?

A memoir website for **Why Must I Fight to Belong?** by Bradley Hobbs.

## Design direction

The site palette is based on the existing Brad Hobbs author-brand banner: deep navy, navy, gold, ivory, and warm cream. The homepage features the author banner. Pages have individual presentation styles while sharing responsive navigation, accessibility, and design tokens.

## Page groups

- Homepage: `index.html`
- Chapters: `chap1.html` through `chap17.html`, presented through the styled reader
- Front matter: dedication, preface, introduction, conclusion
- Contents: `contents.html`
- About the Book: reader page `book.html`
- About the Author: reader page `author.html`
- Acknowledgements: reader page `acknowledgements.html`
- Publication/copyright: reader page `publication.html`

## Stylesheets

`css/base.css` holds the shared design tokens, reset, navigation, footer, and accessibility rules. Page-type stylesheets are loaded separately:

- `css/index.css` — homepage
- `css/reader.css` — reading layout and reader controls
- `css/frontmatter.css` — dedication, preface, introduction, conclusion
- `css/acknowledgements.css` — acknowledgements
- `css/contents.css` — table of contents
- `css/book.css` — book page
- `css/author.css` — author page
- `css/legal.css` — publication/copyright
- `css/chapter.css` — chapter reading progress and chapter-specific presentation

## JavaScript

- `js/site.js` — responsive navigation and dynamic year
- `js/index.js` — homepage initialization
- `js/reader.js` — loads manuscript text, renders the selected page, and applies page-type styling/navigation

## Images

The homepage uses the non-banner image from the author's About page (ChatGPT Image Aug 10, 2026, 07_50_41 AM). The About the Author page uses the same dedicated author portrait. The banner image is not used as the homepage hero image. The final memoir cover image should be added to this repository and linked in the book page.

## Deployment

Static GitHub Pages website. Publish from the `main` branch and repository root. The reader uses query links to display the original manuscript text files without altering their text.

## Author

Bradley Hobbs