# Online Portfolio Builder

## Live site and project report

- [Open the live Vercel website](https://online-portfolio-builder-two.vercel.app/)
- [Download the Word project report](./docs/Online%20Portfolio%20Builder.docx?raw=true)

Developed by Mr E HEMANATHAN

Build a portfolio with a guided form, local photo upload, three layouts, HTML export, and a portable read-only share link.

[Open the GitHub Pages preview](https://technovalabsx.github.io/Online-Portfolio-Builder/)

## Modules and functionality

- **Editor:** Guided sections for profile, skills, projects, layouts, and visibility.
- **Preview:** Live preview, profile image resizing, project reordering, and readiness checks.
- **Export and backup:** Standalone HTML export, validated JSON import/export, and a shareable read-only snapshot.

## Stack and tools

- HTML5 (page structure), CSS3 (responsive design), and vanilla JavaScript (behavior).
- Browser DOM, localStorage, Canvas, JSON, Blob downloads, and URL fragments.
- GitHub for source control and GitHub Pages for this preview. No package installation or build is needed for the main frontend.

## Source files

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and accessible controls |
| `style.css` | Layout, component styles, and responsive rules |
| `script.js` | Input handling, user interface logic, and feature modules |

## Functions and classes

| Key function | Responsibility |
| --- | --- |
| `normalize()` | Cleans editor data before preview or export. |
| `readiness()` | Checks whether important portfolio sections are filled. |
| `redraw()` | Updates the live preview. |
| `compressPhoto()` | Resizes a supported photo in the browser. |
| `portfolioHTML()` | Builds a standalone portfolio HTML export. |
| `encodeShare()` | Encodes selected visible content in a portable link. |

**CSS classes:** `.preview`, `.portfolio`, `.portrait`. **JavaScript:** the main app uses functions and browser events, not custom JavaScript classes.

<details>
<summary>Named functions in script.js</summary>

`safeLink()`, `normalize()`, `readiness()`, `portfolioHTML()`, `visibleSnapshot()`, `encodeShare()`, `decodeShare()`, `imageType()`, `getData()`, `redraw()`, `label()`, `updateOrder()`, `add()`, `load()`, `invalidateShare()`, `download()`, `draftFromJSON()`, `compressPhoto()`

</details>

## Flow diagram

```mermaid
flowchart TD
    A["Enter details and optional photo"] --> B
    B["Choose layout and visible sections"] --> C
    C["Preview and check readiness"] --> D
    D["Export HTML or create snapshot link"] --> E
    E["Share only the content you intend to reveal"]
```

## Run locally

1. Clone this repository or use **Code → Download ZIP** and extract it.
2. Open the folder in VS Code. Serve it with a local static server (for example, VS Code Live Server or Python's built-in server if Python is installed).
3. Open the local address in a modern browser; no API key is required for the main frontend.

```bash
git clone https://github.com/TechNovaLabsX/Online-Portfolio-Builder.git
cd Online-Portfolio-Builder
python3 -m http.server 8000
```

For the Python command, open `http://localhost:8000`. Python serves the files only; it is not an application backend.

## How to use

1. Complete the guided profile and add projects; optionally select a supported image.
2. Choose a layout and check the preview. Hide any sections you do not want to share.
3. Download HTML or deliberately create a read-only snapshot link. For oversized snapshots, use HTML export.

## Scope and data notes

The portable link contains the selected portfolio content, may be forwarded, and does not create a separate hosting deployment. Do not place private information in a shared snapshot.
