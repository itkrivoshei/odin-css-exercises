<div align="center">

# CSS Layout Collection

Static HTML/CSS layout practice covering selectors, spacing, Flexbox, Grid, and simple animation states.

[![Static checks](https://img.shields.io/github/actions/workflow/status/itkrivoshei/odin-css-exercises/static-check.yml?branch=main&style=for-the-badge&label=static%20checks&logo=githubactions&logoColor=white&labelColor=0f172a)](https://github.com/itkrivoshei/odin-css-exercises/actions/workflows/static-check.yml)
[![HTML](https://img.shields.io/badge/HTML-static-e34f26?style=for-the-badge&logo=html5&logoColor=white&labelColor=0f172a)](foundations)
[![CSS](https://img.shields.io/badge/CSS-layouts-1572b6?style=for-the-badge&logo=css3&logoColor=white&labelColor=0f172a)](flex)
[![License](https://img.shields.io/github/license/itkrivoshei/odin-css-exercises?style=for-the-badge&labelColor=0f172a)](LICENSE)

</div>

## Catalog

| Folder                                      | Focus                                                          | Count |
| ------------------------------------------- | -------------------------------------------------------------- | ----- |
| [`foundations/`](foundations)               | Selectors, cascade, grouping, chaining, descendant combinators | 6     |
| [`margin-and-padding/`](margin-and-padding) | Box model and spacing                                          | 2     |
| [`flex/`](flex)                             | Centering, headers, modal, page layouts                        | 7     |
| [`grid/`](grid)                             | Grid page compositions                                         | 3     |
| [`animation/`](animation)                   | Hover and pop-up transitions                                   | 2     |

Each entry includes source HTML/CSS, expected visual assets, and a solution folder for comparison.

## Run Locally

No package install or build step is required.

```bash
git clone https://github.com/itkrivoshei/odin-css-exercises.git
cd odin-css-exercises
python3 -m http.server 8000
```

Open `http://localhost:8000` and browse to any folder, or open an `index.html` file directly.

## Static Checks

[`.github/workflows/static-check.yml`](.github/workflows/static-check.yml) validates local stylesheet references and rejects generated local files such as `.DS_Store`, `Thumbs.db`, and log files.

Run a quick local generated-file check:

```bash
find . \( -name ".DS_Store" -o -name "Thumbs.db" -o -name "*.log" \)
```

Expected output: no files.

## Repository Layout

```text
animation/
flex/
foundations/
grid/
margin-and-padding/
.github/workflows/static-check.yml
```

## License

[MIT](LICENSE)
