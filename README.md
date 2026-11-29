# ALMA Interferometry Primer

An interactive, single-page primer on how a radio interferometer such as ALMA turns the millimeter waves of a galaxy into an image cube and a measured line flux. Every step has a live figure that you can change.

**Open it:** https://hou-physics.github.io/alma-interferometry-primer/

Available in English (default), German and Chinese: pick a language from the menu in the top bar, or open [`de.html`](https://hou-physics.github.io/alma-interferometry-primer/de.html) or [`zh.html`](https://hou-physics.github.io/alma-interferometry-primer/zh.html) directly.

## What it covers

1. Antenna and primary beam
2. Baselines and fringes
3. uv coverage and the synthesized beam
4. Maximum recoverable scale
5. Correlator, spectral windows and channels
6. Aperture synthesis: the dirty image and CLEAN
7. The data cube
8. Units: Jy, Jy/beam and Jy km/s
9. Primary-beam correction
10. Noise in an aperture
11. Continuum subtraction and baseline fitting
12. Sensitivity: from integration time to an upper limit
13. Mosaics and single pointings
14. ALMA bands and spectral lines

The figures marked "Schematic" use simulated data or random antenna positions. They show the principle, not a real observation.

## Use

Each language is one self-contained HTML file (`index.html`, `de.html`, `zh.html`). Open it in any modern browser, or serve the folder with any static server. It loads fonts from Google Fonts and needs no build step. Light and dark themes are available from the button in the top bar.

## License

- The text and figures (the teaching content) are licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0), see `LICENSE-CC-BY-4.0.txt`. You may copy, adapt and use them in teaching, including in course material, as long as you credit the source.
- The code (the HTML, CSS and JavaScript that draw the interactive figures) is licensed under the MIT License, see `LICENSE`.

Suggested credit: "ALMA Interferometry Primer by Zhengxu Hou, https://github.com/hou-physics/alma-interferometry-primer, CC BY 4.0".
