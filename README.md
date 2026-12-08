# PaintByChar

![PaintByChar logo](https://raw.githubusercontent.com/jgd10/PaintByChar/main/assets/logo.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.12](https://img.shields.io/badge/python-3.12+-blue.svg)](https://python.org)
[![PyPI version](https://img.shields.io/pypi/v/PaintByChar.svg)](https://pypi.org/project/PaintByChar/)
[![Docs](https://readthedocs.org/projects/paintbychar/badge/?version=latest)](https://paintbychar.readthedocs.io/en/latest/)
[![Tests](https://github.com/jgd10/PaintByChar/actions/workflows/python-tests.yml/badge.svg)](https://github.com/jgd10/PaintByChar/actions/workflows/python-tests.yml)

A tiny Python library for turning ASCII grids into colorful images. It is designed for quick visualizations of mazes, maps, game boards, and Advent of Code-style 2D text puzzles.

## Why PaintByChar?

- Turn a rectangular text grid into a rendered image in a few lines
- Map each character to a color automatically or via your own palette
- Support multiple rendering styles for cells, text, and background-label combinations
- Works well for generative art, puzzle visualizations, and debugging text-based layouts

## Features

- `paint()` for direct text-to-image conversion
- `paint_file()` for processing a text file as a grid
- `string_to_image()` and `file_to_image()` remain available as backward-compatible aliases
- Preset colormaps such as `viridis`, `plasma`, and `terrain`
- Custom `value_colors` dictionaries for full control over mapping
- Render modes: filled cells, colored text, and colored cells with background text
- Comes bundled with `RobotoMono-Regular.ttf`
  - Provide a path to any true type font to use that instead!

## Install

```bash
pip install paintbychar
```

## Quick example

```python
import paintbychar as pbc

grid = """0123
4567
89AB
"""

img = pbc.paint(
    grid,
    preset="viridis",
    cell_size=24,
    render_style=pbc.RenderStyle.COLORED_CELLS,
)

pbc.save_image(img, "output_basic.png")
```

## Example output

![Basic example output](https://raw.githubusercontent.com/jgd10/PaintByChar/main/README_assets/output_basic.png)

### More example images

![Styled text output](https://raw.githubusercontent.com/jgd10/PaintByChar/main/README_assets/style_colored_text.png)

![Preset output](https://raw.githubusercontent.com/jgd10/PaintByChar/main/README_assets/output_preset_plasma.png)

## More examples

The repository includes several runnable examples in the [`examples/`](examples/) folder, including:

- `basic_example.py`
- `file_example.py`
- `styles_example.py`
- `preset_example.py`
- `advent_of_code_example.py`

## API reference

See the [documentation](docs/api.md) for a quick overview of the public functions
and options, or browse the [live docs site](https://paintbychar.readthedocs.io/en/latest/).

There is also documentation on Read the Docs with installation instructions, 
usage examples, and API reference. [Read the Docs](https://paintbychar.readthedocs.io/en/latest/index.html)

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for setup instructions, testing guidance, and the pull request process.

## Code of conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md).

## License

This project is licensed under the [MIT License](LICENSE).

The bundled Roboto Mono font is separately licensed under the SIL Open Font License (OFL). See [`src/fonts/OFL.txt`](src/fonts/OFL.txt) for its license terms.

## Project status

PaintByChar is currently a small, focused library aimed at grid-based text rendering and visualization. It is suitable for personal, educational, and open-source use, and is prepared for broader community contributions as it matures.

## Social preview

A repository preview image is included in [`assets/social-preview.png`](https://github.com/jgd10/PaintByChar/blob/main/assets/social-preview.png) and can be used as a GitHub social preview or banner asset.
