# 📖 epub2md

Even though the package is primarily intended for CLI is to convert EPUB to Markdown, but it can be used programmatically.

### Main Functions

- Convert EPUB to Markdown: By default, convert and output numbered markdown files in sequence.
- Autocorrection: Have option to Handle spaces and punctuation between Chinese and English as You Need.
- Merge Chapters: Optionally merge all markdown files into a single Markdown file, Support link jumping.
- Image Processing:
    - Retain the original online image links.
    - Download and localize online images (save remote images locally).
- View Information: Easy to View the basic information, structure, and chapters of the EPUB.
- Extraction Function: Dont need convert, just extract the useful contents of the EPUB file.

### Development Install

```bash
# for node
$ npm install epub2md

# for deno
$ deno add @xw/epub2md

# from GitHub Packages Registry
$ npm install @uxiew/epub2md
```

### CLI

```bash
# Show usage help
$ epub2md -h

# Convert directly to markdown format
$ epub2md ../../fixtures/zhihu.epub
```
