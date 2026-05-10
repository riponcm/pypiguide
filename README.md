<img src="https://capsule-render.vercel.app/api?type=venom&color=0:eff6ff,45:dbeafe,100:ffffff&height=220&section=header&text=PyPI%20Guide&fontSize=56&fontColor=0f2f57&fontAlignY=42&desc=Release%20your%20first%20Python%20package%20safely&descAlignY=63&descSize=18&animation=fadeIn" width="100%" alt="PyPI Guide banner" />

<p align="center">
  <a href="https://pypiguide.site">
    <img src="https://img.shields.io/badge/Website-pypiguide.site-0b63ce?style=for-the-badge&logo=vercel&logoColor=white" alt="PyPI Guide website" />
  </a>
  <a href="https://pypi.org/">
    <img src="https://img.shields.io/badge/PyPI-release-3775A9?style=for-the-badge&logo=pypi&logoColor=white" alt="PyPI release" />
  </a>
  <a href="https://test.pypi.org/">
    <img src="https://img.shields.io/badge/TestPyPI-safe%20testing-1f6feb?style=for-the-badge&logo=python&logoColor=white" alt="TestPyPI testing" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-0f766e?style=for-the-badge" alt="MIT license" />
  </a>
</p>

<p align="center">
  <strong>A beginner-friendly guide to releasing Python packages safely.</strong>
</p>

<p align="center">
  This README is the short version. The full interactive guide lives at
  <a href="https://pypiguide.site"><strong>pypiguide.site</strong></a>.
</p>

<p align="center">
  <a href="https://pypiguide.site">
    <img src="https://img.shields.io/badge/Open%20Full%20Guide-pypiguide.site-2563eb?style=for-the-badge" alt="Open full PyPI Guide" />
  </a>
</p>

## Why PyPI Guide Exists

Publishing a Python package looks simple until you hit the real release details:
package names, `pyproject.toml`, TestPyPI, tokens, clean install tests, PyPI
versions, and future updates.

PyPI Guide gives beginners a calm path from idea to public package without
guessing the order.

It is written for searches like:

- how to publish a Python package
- how to upload a package to PyPI
- TestPyPI tutorial for beginners
- `pyproject.toml` package example
- Python package folder structure
- `python -m build` and `twine upload`
- PyPI API token and project-scoped token setup
- how to release a new Python package version

## Roadmap

```mermaid
flowchart LR
    A["Idea"] --> B["Name"]
    B --> C["Package structure"]
    C --> D["Build locally"]
    D --> E["Upload to TestPyPI"]
    E --> F["Clean install test"]
    F --> G["Upload to PyPI"]
    G --> H["Verify live package"]
    H --> I["Secure project token"]
    I --> J["Publish future versions"]
```

## Short Publishing Steps

This is the quick overview. For the full beginner explanation, screenshots,
warnings, Windows notes, and troubleshooting, visit
[pypiguide.site](https://pypiguide.site).

### 1. Prepare the package files

Use a clean package layout with `pyproject.toml`, `README.md`, `LICENSE`,
tests, and a `src/` package folder.

Example:

```text
my-package/
├── pyproject.toml
├── README.md
├── LICENSE
├── CHANGELOG.md
├── src/
│   └── mypackage/
│       ├── __init__.py
│       └── cli.py
└── tests/
    └── test_cli.py
```

More details: [Package structure guide](https://pypiguide.site/#structure)

### 2. Install release tools

```bash
python -m pip install --upgrade build twine pytest
```

More details: [Build locally and run checks](https://pypiguide.site/#workflow)

### 3. Run tests and build fresh files

```bash
python -m pytest -q
rm -rf dist
python -m build
python -m twine check dist/*
```

Expected output includes fresh files inside `dist/`, such as:

```text
dist/
├── mypackage-0.0.1.tar.gz
└── mypackage-0.0.1-py3-none-any.whl
```

More details: [Local build checks](https://pypiguide.site/#workflow)

### 4. Upload to TestPyPI first

```bash
python -m twine upload --repository testpypi dist/*
```

When Twine asks for login:

```text
username: __token__
password: pypi-your-testpypi-token-here
```

More details: [Upload to TestPyPI](https://pypiguide.site/#workflow)

### 5. Install from TestPyPI in a clean folder

Replace `your-exact-package-name` with the exact name on your TestPyPI project
page.

```bash
cd /tmp
python -m venv package-test
source package-test/bin/activate
python -m pip install --upgrade pip
python -m pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ your-exact-package-name
```

More details: [Clean TestPyPI install](https://pypiguide.site/#testing)

### 6. Upload to real PyPI

Only do this after the TestPyPI page looks correct and the clean install works.

```bash
python -m twine upload dist/*
```

When Twine asks for login:

```text
username: __token__
password: pypi-your-real-pypi-token-here
```

More details: [Upload to real PyPI](https://pypiguide.site/#release)

### 7. Verify the live package

```bash
cd /tmp
python -m venv pypi-live-test
source pypi-live-test/bin/activate
python -m pip install --upgrade pip
python -m pip install your-exact-package-name
```

If your package installs a CLI command, test that command too. If it is a
library-only package, test a Python import.

More details: [Verify the live PyPI release](https://pypiguide.site/#release)

### 8. Secure the project token

After the first real PyPI upload succeeds, replace broad upload tokens with a
project-scoped token for safer future releases.

More details: [Token security step](https://pypiguide.site/#updates)

## What The Full Guide Covers

- choosing a clear package name
- checking PyPI, TestPyPI, GitHub, and brand risk
- creating a clean `src/` package layout
- writing `pyproject.toml`
- preparing README, license, and changelog files
- creating GitHub, TestPyPI, and PyPI accounts
- enabling two-factor authentication
- creating the first all-project upload token
- building and checking package metadata
- uploading to TestPyPI first
- testing install in a clean temporary folder
- uploading to real PyPI
- verifying the live package URL
- replacing broad tokens with project-scoped tokens
- publishing future versions safely

## Contributing

Contributions are welcome.

Helpful improvements include clearer beginner wording, better error examples,
screenshots, Windows notes, accessibility improvements, and translations.

If PyPI Guide helps you publish a package, please consider starring the
repository so more beginners can find it.


Created by [Ripon Chandra Malo](https://github.com/riponcm).

Repository: [github.com/riponcm/pypiguide](https://github.com/riponcm/pypiguide)

## Disclaimer

PyPI Guide is an independent beginner guide. It is not affiliated with PyPI, the
Python Software Foundation, or the Python Packaging Authority.

## License

MIT
