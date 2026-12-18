<p align="center">
  <img src="docs/assets/images/ods_stickers.jpg" alt="" style="display: block; margin: 0 auto 6px auto;">
  <sub>Image source: <a href="https://ods.ai" target="_blank">Open Data Science community (ods.ai)</a></sub>
</p>

<h1 align="center" style="margin-bottom: 0px;">OpenNotesHub</h1>

<p align="center" style="margin-top: 0px">
  A curated digital garden for AI Engineering, Course Notes and Technical Knowledge.
</p>

<div align="center">

[![Website](https://img.shields.io/badge/website-live-0EA5E9?style=flat-square&labelColor=1E293B&logo=googlechrome&logoColor=white)](https://nthaihoc.github.io/open-notes-hub/)
[![Build](https://img.shields.io/github/actions/workflow/status/nthaihoc/open-notes-hub/ci.yml?style=flat-square&label=build&labelColor=1E293B&logo=githubactions&logoColor=white)](https://github.com/nthaihoc/open-notes-hub/actions)
[![Zensical](https://img.shields.io/badge/zensical-powered-4F46E5?style=flat-square&labelColor=1E293B&logo=markdown&logoColor=white)](https://zensical.org/)
[![Python](https://img.shields.io/badge/python-3.12%2B-3B82F6?style=flat-square&labelColor=1E293B&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-10B981?style=flat-square&labelColor=1E293B&logo=opensourceinitiative&logoColor=white)](LICENSE)
[![Stars](https://img.shields.io/github/stars/nthaihoc/open-notes-hub?style=flat-square&label=stars&labelColor=1E293B&color=6366F1&logo=github&logoColor=white)](https://github.com/nthaihoc/open-notes-hub/stargazers)

</div>

## Overview

**OpenNotesHub** is an open-source digital garden where I systematize and document my continuous learning journey in Artificial Intelligence (AI). It serves as a centralized repository for structured lecture notes, mathematical foundations, and practical software engineering references. Whether you are exploring Machine Learning, diving into Computer Vision, or building LLM applications, you will find valuable resources to support your own journey.

## Installation

#### Step 1 - Clone the repository

```bash
git clone https://github.com/nthaihoc/open-notes-hub.git
cd open-notes-hub
```

#### Step 2 - Create a virtual environment and install dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate 
# On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

#### Step 3 - Start the local development server

```bash
zensical serve
```

Once the server is running, open ([http://localhost:8000/](http://localhost:8000/)) in your browser to preview the site with **hot-reload** enabled.

To produce a clean static build locally, the generated output will be written to the build directory.

```bash
zensical build --clean
```

## Contributing

Contributions from the community are warmly welcomed. Whether you are fixing a typo, clarifying a mathematical derivation, adding code examples, or expanding an existing topic - every improvement helps make this resource better.

#### How to contribute

1. **Fork** the repository to your own GitHub account.
2. **Clone** your fork locally and create a dedicated branch:

   ```bash
   git checkout -b docs/your-topic-name
   ```

3. **Make your edits** inside the `docs/` directory.
4. **Verify** how they render locally:

   ```bash
   zensical serve
   ```

5. **Commit** your changes with a clear, descriptive message.
   Following [Conventional Commits](https://www.conventionalcommits.org/) is encouraged, for example:

   ```bash
   git commit -m "docs(cv): fix typo in convolution formula"
   ```

6. **Push** your branch to your fork and open a **Pull Request** against the `main` branch.

#### Contribution guidelines

- Keep changes focused and scoped to a single topic or issue.
- Follow the existing writing style and formatting conventions.
- Verify that your changes render correctly with `zensical serve` before submitting.
- Reference any related issue in your Pull Request description.

## Reporting Issues

Found a broken link, a rendering bug, or have a request for a new lecture topic? Please open a **[GitHub Issue](https://github.com/nthaihoc/open-notes-hub/issues)** with a brief description so we can discuss it.

When reporting an issue, please include:

- A clear and descriptive title
- Steps to reproduce the problem (for bugs)
- The expected vs. actual behavior
- Screenshots or logs, if applicable

## Acknowledgments

This project is made possible thanks to the incredible open-source tools and maintainers in the Python and documentation ecosystem:

- **[Zensical](https://zensical.org/)** — Modern static site generator and documentation framework by [@squidfunk](https://github.com/squidfunk) and the Material for MkDocs team.
- **[markdown-exec](https://pawamoy.github.io/markdown-exec/)** — Live Python code execution and visual output rendering inside Markdown blocks.
- **[KaTeX](https://katex.org/)** — Fast math typesetting for mathematical derivations and equations.
- **Open-Source Contributors** — Everyone who takes the time to read, share feedback, and submit pull requests.

## License

This repository is licensed under the **[MIT License](LICENSE)**. You are free to use, copy, modify, and distribute the content and source code for personal or educational purposes, provided that proper attribution is given to the original author.

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/nthaihoc"><b>Thai Hoc Nguyen</b></a></sub>
</div>
