# Link Hub (Blank Template)

# Some Notes

Let me know if you have any questions it should work I ran the program through Claude to clean it up and to add the comments and other things that hopefully make it easier to read. Believe it or not after 5 year of edits it does look good before it was cleaned up. Everything that you would need to edit is in ProjectBoot/sidebars/index.html. Good Luck!

# Other Notes

A personal start page made with Bootstrap 5. It has five columns of collapsible link sections on a black textured background. Open it in a browser and set it as your home page or new-tab page.

## Folder layout

```
Link Hub 6 (Blank)/
├── README.md
├── ProjectBoot/
│   ├── assets/dist/
│   │   ├── css/bootstrap.min.css        Bootstrap styles
│   │   └── js/bootstrap.bundle.min.js   Bootstrap scripts (open/close sections)
│   └── sidebars/
│       ├── index.html                   The link hub page
│       ├── sidebars.css                 Column layout, toggle arrows, hover colours
│       └── sidebars.js                  Bootstrap tooltip setup
└── Strap/                               A separate Bootstrap practice page (not part of the hub)
    ├── Strap.html
    └── Discs.png
```

## Getting started

1. Open `ProjectBoot/sidebars/index.html` in a browser.
2. Edit it in any text editor (VS Code works well).
3. Save the file and refresh the browser to see your changes.

## Customising the page

### Add a logo to a column

Put the image in `ProjectBoot/sidebars/`. Then replace the column's placeholder:

```html
<div class="BasketDG logo-placeholder rounded">Logo 1</div>
```

with:

```html
<img src="your-image.png" alt="Column 1" class="rounded BasketDG">
```

### Rename a section

Change the text inside the `<button>`:

```html
<button ... data-bs-target="#c1s1-collapse" ...>
  Section 1        <!-- change this -->
</button>
```

### Add a link

Copy a line and change the address and the name:

```html
<li><a href="https://example.com" target="_blank" class="link-light rounded">Link Name</a></li>
```

### Add a section

Copy a whole `<li class="mb-1"> … </li>` block and give it a new ID. The ID appears in two places and they must match:

```html
data-bs-target="#c1s4-collapse"   <!-- on the button (with #) -->
id="c1s4-collapse"                <!-- on the collapse div (without #) -->
```

**ID pattern:** `c{column}s{section}`. For example, `c3s2` is column 3, section 2. Each ID must appear only once on the page. If two sections share an ID, clicking one opens the wrong section.

Ready-to-copy versions of these snippets are in a comment at the bottom of `index.html`.

### Tab icon

The page looks for `personal.png` in `ProjectBoot/sidebars/`. Add an image with that name, or change the `<link rel="icon">` line in `index.html` to point at a different file.

## Changing colours

The colours are set at the top of `sidebars.css`:

```css
:root {
  --accent-blue-dark: #0d1c70;   /* hover background */
  --accent-blue: #17318f;
  --accent-blue-light: #24479e;  /* hover edge line and toggle arrow */
  --off-white: #eeeCE3;          /* text colour */
}
```

The black backgrounds are set in the `<style>` block in `index.html` (`body` and `.bg-costem`).

## Notes

- **Screen sizes:** each column takes 20% of the screen width and scrolls on its own. On screens narrower than 768px, the columns stack vertically.
- **Internet connection:** the background textures load from transparenttextures.com, so without an internet connection the background is plain black.
- **Bootstrap version:** Bootstrap 5 is stored locally in `assets/dist/`, so the page doesn't need a connection to load it.
