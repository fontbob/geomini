# Geomini - Compact geometric font

Geomini is a compact geometric font inspired by Swedish traffic signs. With its super high x-height, Geomini is perfect for text, branding and interfaces. This font is published by the FontBob team: FontBob is a font editor focused on making type design more accessible.

<a href="http://fontbob.com/geomini" target="_blank"><img height="45px" src="https://fontbob.com/images/download.svg" alt="Download" /></a>

<a href="https://fontbob.com/app/?remixFontId=49721a3c-9bff-48fa-82c1-d89c2054fadf" target="_blank"><img height="45px" src="https://fontbob.com/images/remix.svg" alt="Remix" /></a>

[Web specimen](https://fontbob.com/geomini)

[Use Geomini via Google Fonts](https://fonts.google.com/specimen/Geomini)

![Sample Image](documentation/figma/Image-1.png)
![Sample Image](documentation/figma/Image-2.png)
![Sample Image](documentation/figma/Image-3.png)
![Sample Image](documentation/figma/Image-4.png)
![Inspiration](documentation/59dba521385d22e3.jpg)

## About

Designed by the FontBob team.

[Learn more about FontBob](https://fontbob.com/home)

[Contact](https://fontbob.com/about-us)

## Building

Fonts are built automatically by GitHub Actions - take a look in the "Actions" tab for the latest build.

If you want to build fonts manually on your own computer:

- `make build` will produce font files.
- `make test` will run FontSpector quality assurance tests.
- `make proof` will generate HTML proof files.

Required before running `make` (example how to install on Ubuntu):

```bash
sudo apt install -y make
sudo apt install -y gcc
sudo apt install -y python3.12-venv
python3 -m venv venv
```

The proof files and QA tests are also available automatically via GitHub Actions - look at https://fontbob.github.io/geomini.

[![][Fontspector]](https://fontbob.github.io/geomini/fontspector/fontspector-report.html)
[![][OpenType]](https://fontbob.github.io/geomini/fontspector/fontspector-report.html)
[![][Universal]](https://fontbob.github.io/geomini/fontspector/fontspector-report.html)
[![][Google Fonts]](https://fontbob.github.io/geomini/fontspector/fontspector-report.html)
[![][Glyphset]](https://fontbob.github.io/geomini/fontspector/fontspector-report.html)

[Fontspector]: https://img.shields.io/endpoint?url=https%3A%2F%2Ffontbob.github.io%2Fgeomini%2Fbadges%2FFontspectorQA.json
[OpenType]: https://img.shields.io/endpoint?url=https%3A%2F%2Ffontbob.github.io%2Fgeomini%2Fbadges%2FOpentypeSpecificationChecks.json
[Universal]: https://img.shields.io/endpoint?url=https%3A%2F%2Ffontbob.github.io%2Fgeomini%2Fbadges%2FUniversalProfileChecks.json
[Google Fonts]: https://img.shields.io/endpoint?url=https%3A%2F%2Ffontbob.github.io%2Fgeomini%2Fbadges%2FFontFileChecks.json
[Outline Correctness]: https://img.shields.io/endpoint?url=https%3A%2F%2Ffontbob.github.io%2Fgeomini%2Fbadges%2FOutlineCorrectnessChecks.json
[Glyphset]: https://img.shields.io/endpoint?url=https%3A%2F%2Ffontbob.github.io%2Fgeomini%2Fbadges%2FGlyphsetChecks.json


## Changelog

When you update your font (new version or new release), please report all notable changes here, with a date.
[Font Versioning](https://github.com/googlefonts/gf-docs/tree/main/Spec#font-versioning) is based on semver.

**7 February 2026. Version 1.000**

- Initial Google Fonts submission.

## License

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is available with a FAQ at https://openfontlicense.org

## Repository Layout

This font repository structure is inspired by [Unified Font Repository v0.3](https://github.com/unified-font-repository/Unified-Font-Repository), modified for the Google Fonts workflow.
