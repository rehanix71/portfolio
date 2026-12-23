# How this site works

## Page sections, in order

```mermaid
flowchart TD
    A["Header and menu (id: top)"] --> B["Intro with circuit animation (no id)"]
    B --> C["Key numbers (no id)"]
    C --> D["Case studies (id: projects)"]
    D --> E["More projects (id: more-projects)"]
    E --> F["Stack (id: stack)"]
    F --> G["Education (id: education)"]
    G --> H["Contact and copyright line (id: contact)"]
```

The menu links to `#projects`, `#stack`, `#education` and `#contact`.
The name on the left links to `#top`.

## From code to live site

```mermaid
flowchart LR
    A["git push to main"] --> B["GitHub: rehanix71/portfolio"]
    B --> C["Vercel"]
    C --> D["Live site: rehanix71.vercel.app"]
```

There is no build step. Vercel serves the files as they are.

## What each file does

| File | Job |
| --- | --- |
| `index.html` | The whole site: text, styles and script |
| `resume.pdf` | The file behind the "Download resume" button |
| `og-image.png` | Preview image shown when the link is shared |
| `.gitignore` | Lists files that git must skip |
| `README.md` | Short introduction to the project |
| `FLOW.md` | This file |
| `PROGRESS.md` | What is done, what is left, known limits |
| `CLAUDE.md` | Rules for AI coding tools working in this folder |
| `LICENSE` | MIT license |

## Copy email button

The code is in the `<script>` at the bottom of `index.html`.

| Name | What it is |
| --- | --- |
| `EMAIL` | Constant that holds the public email |
| `#email` | The `<span>` that shows the email |
| `#copy-email` | The button |
| `btn` | Variable that holds the button |

1. When the page loads, the script writes `EMAIL` into `#email`.
2. A click on `#copy-email` runs an unnamed `async` function, added with `btn.addEventListener("click", ...)`.
3. The function calls `navigator.clipboard.writeText(EMAIL)`.
4. If the copy works, the button says "Copied!".
5. If the browser blocks it, the button shows the email so the visitor can read it.
6. After 2 seconds, `setTimeout` changes the button back to "Copy email".

To change the email, edit `EMAIL`. Also edit the text inside `#email`,
which is what visitors see if JavaScript is off.

## Circuit animation

This is an inline SVG in the intro section. It uses only CSS, no JavaScript.

- **Wires:** 24 grey `<path>` lines come out of a chip marked "ML". Each ends in a small circle.
- **Moving light:** 24 blue paths with the class `pulse` lie exactly on top of the grey ones.
- **One short dash:** `.pulse` sets `stroke-dasharray: 22 1500`, a dash of 22 units followed by a long gap. Only one small piece of each blue line can show at a time.
- **Movement:** `@keyframes flow` changes `stroke-dashoffset` from 1522 to 0, which slides the dash along the wire. 1522 is 22 + 1500, so the loop has no jump.
- **Different timing:** each path has its own `animation-duration` (3.2s to 6.9s) and a negative `animation-delay`, so the lights do not move together.
- **Reduced motion:** with `prefers-reduced-motion: reduce`, the animation is off and the blue dashes stay still.
