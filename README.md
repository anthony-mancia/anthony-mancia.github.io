# anthony-mancia.github.io

My portfolio site: projects, work and background. Live at https://anthony-mancia.github.io

It's plain HTML and CSS with no build step. The home page is drawn as a floor plan, because I manage construction projects, and each room links to a section.

## Run it locally

```
python3 -m http.server
```

Then open http://localhost:8000.

## Add a project

In `index.html`, copy an `<article class="project wide">` block inside the Projects section, replace the text, and put the strongest project first.

## Files

- `index.html`: all page content
- `style.css`: layout and colors
- `fonts/`: Archivo, used under the SIL Open Font License (see `fonts/LICENSE`)
