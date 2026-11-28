# Why Must I Fight to Belong?

A memoir website for **Why Must I Fight to Belong?** by Bradley Hobbs.

## Design direction

The site palette is based on the book's banner artwork: deep navy, gold, ivory, and warm cream. The website uses a responsive layout, shared navigation, accessible controls, and page-specific styles while maintaining a consistent visual identity.

## Homepage

The homepage (`index.html`) serves as the landing page, not as a table of contents.

- The banner artwork carries the book title and subtitle. These are not repeated below the banner.
- A short introductory paragraph follows the banner.
- The homepage provides **About the Book** and **Explore the Contents** navigation buttons.
- Featured cards introduce selected themes and link to the Introduction and Chapter Five.

The full table of contents is maintained separately in `contents.html`.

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

- `css/index.css` — homepage layout, banner, introduction, action buttons, and featured cards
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

- Homepage banner: `images/6472683E-1852-402D-B143-0A24D5F2DA06.png`
- About the Book cover: `images/EEEAD64A-D70A-4F82-8959-C3CFECAB9456.png`
- About the Author portrait remains sourced from the author's About page.

## Deployment

Static GitHub Pages website. Publish from the `main` branch and repository root. The reader uses query links to display the original manuscript text files without altering their text.

## Author

Bradley Hobbs
