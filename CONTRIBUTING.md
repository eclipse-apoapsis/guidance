# How to Contribute to Eclipse Apoapsis guidance

First of all, thanks for considering to contribute to Eclipse Apoapsis. We really
appreciate the time and effort you want to spend helping to improve things around here.

In order to get you started as fast as possible we need to go through some organizational issues first, though.

## Eclipse Contributor Agreement

Before your contribution can be accepted by the project team contributors must
electronically sign the Eclipse Contributor Agreement (ECA).

* http://www.eclipse.org/legal/ECA.php

Commits that are provided by non-committers must have a Signed-off-by field in
the footer indicating that the author is aware of the terms by which the
contribution has been provided to the project. The non-committer must
additionally have an Eclipse Foundation account and must have a signed Eclipse
Contributor Agreement (ECA) on file.

For more information, please see the Eclipse Committer Handbook:
https://www.eclipse.org/projects/handbook/#resources-commit

## Code Style Guide
* tbd

## Making Your Changes

* Fork the repository on GitHub.
* Create a new branch for your changes.
* Make your changes following the code style guide (see Code Style Guide section above).
* When you create new files make sure you include a proper license header at the top of the file (see License Header section below).
* When you add, move or rename pages, follow the conventions described in the [Working with the Docusaurus Pages](#working-with-the-docusaurus-pages) section below.
* The Docusaurus website should be tested locally (see [Building and Testing the Website Locally](#building-and-testing-the-website-locally)).
* Commit your changes into that branch.
* Use descriptive and meaningful commit messages. Start the first line of the commit message with the issue number and title e.g. `[#9517] Fixed typo in the description`.
* Squash multiple commits that are related to each other semantically into a single one.
* Make sure you use the `-s` flag when committing as explained above.
* Push your changes to your branch in your forked repository.

## Working with the Docusaurus Pages

The guidance content lives in [`website/docs`](website/docs). The sidebar is generated automatically from
the directory structure (see [`website/sidebars.js`](website/sidebars.js)), so the layout of the files in
the repository *is* the navigation tree of the website.

### Directory Layout

Two simple rules define where a page lives:

1. **A page without sub-pages is a single Markdown file**, named after the page: `<page>.md`.
2. **A page with sub-pages is a directory** containing an overview page named exactly like the directory
   (`<page>/<page>.md`), plus its sub-pages and any images it uses.

Do **not** create `index.md` files, and do not create directories that only contain a single page.
Following these rules, every file has a meaningful name, and browsing the repository looks just like
browsing the website.

Things to keep in mind:

* **File and directory names are part of the URL** (without the `.md` extension). Renaming or moving a file
  changes the URL of the page and breaks external links to it, so choose names carefully and, wherever possible, avoid renaming published pages. Names are case-sensitive.
* **Turning a single page into a page with sub-pages:** move `<page>.md` into a new directory as
  `<page>/<page>.md` and add the sub-pages next to it. The page stays reachable under the same URL
  (Docusaurus only adds a trailing slash to its canonical URL). If the page has a `slug` line in its
  front matter, remove it when moving the page, otherwise the URL breaks.
* **Images and other assets** (e.g. `.jpg` files and their `.drawio` sources) are placed in the directory
  of the page that uses them. Remember to add a `.license` file next to binary files (see
  [REUSE.toml](REUSE.toml) and the License Header section).

### Page Metadata (Front Matter)

Every page starts with a front matter block, placed *before* the license header:

```text
---
title: Elements and Digital Elements
sidebar_position: 1
---

<!--
SPDX-FileCopyrightText: Copyright (C) <year> Contributors to the Eclipse Foundation
...
-->

# Elements and Digital Elements
```

| Field              | Required | Purpose                                                                                                     |
|--------------------|----------|-------------------------------------------------------------------------------------------------------------|
| `title`            | yes      | Page title used in the sidebar, browser tab and previous/next buttons. Required because the license header prevents Docusaurus from picking up the first heading. |
| `sidebar_position` | no       | Position of the page among its siblings in the sidebar (lower numbers first).                               |
| `sidebar_label`    | no       | Overrides the title in the sidebar only, e.g. to use a shorter label.                                       |
| `slug`             | no       | Overrides the URL of the page. Not needed for new pages (see note below).                                   |

**Note on `slug`:** Some existing pages contain a line like `slug: elements/`. These pages used to be
stored as `<page>/index.md`, which gave them a URL ending with a slash. The `slug` keeps their published
URLs unchanged. Do not remove these lines, and do not add them to new pages.

**Ordering in the sidebar:**

* The entries of a directory are sorted by their `sidebar_position`. Pages without a `sidebar_position`
  are listed after the positioned ones. Entries with the same (or no) position are sorted alphabetically by
  file name.
* The position of a page with sub-pages (i.e. of a directory) is set by the `sidebar_position` of its
  overview page `<page>/<page>.md`. The position only applies among the page's siblings, never among its
  own sub-pages.

### Categories without an Overview Page

If a group of pages should appear as a sidebar category *without* its own overview page, use a
`_category_.json` file in the directory instead of an overview page, for example
[`website/docs/tutorial-extras/_category_.json`](website/docs/tutorial-extras/_category_.json):

```json
{
  "label": "Get involved",
  "position": 3,
  "link": {
    "type": "generated-index"
  }
}
```

Prefer an overview page wherever possible. Use `_category_.json` only for this case, and do not combine
it with an overview page in the same directory.

### Links between Pages

* Link to other pages using **relative file paths including the `.md` extension**, e.g.
  `[Product Dashboard](blueprints/ProductDashboard.md)` or `[Distribution Check](A6_distribution_check_and_quality_gate.md)`.
  Docusaurus converts them into the correct URLs and the links also work when browsing the files on GitHub.
* Embed images with relative paths as well, e.g. `![Process High Level](../process_high_level.jpg)`.
* The build fails on broken links. When you move a page, search for links to it (and update the relative
  links inside the moved page) before opening a pull request.

### Building and Testing the Website Locally

Requirements:

```text
node >= 18.0.0
pnpm (the exact version is pinned in website/package.json)
```

In the `/website` subdirectory, install the dependencies from the lock file:

```bash
pnpm install --frozen-lockfile
```

While writing, start a development server with live reload at http://localhost:3000/guidance/:

```bash
pnpm start
```

Before opening a pull request, run a production build (this is also what the CI does) and check the result:

```bash
pnpm build && pnpm serve
```

If the sidebar or URLs look stale after moving files, clear the Docusaurus cache with `pnpm clear`.

## Dependency Management

tbd

### Website dependencies
* tbd

### "External Reference Links" dependencies
* tbd

### Development tools dependencies
* tbd

## License Header

Please make sure any file you newly create contains a proper license header like this:

For content in Markdown / React
```
# SPDX-FileCopyrightText: Copyright (C) <year> Contributors to the Eclipse Foundation
#
# These materials are made available under the
# terms of the Creative Commons Attribution 4.0 International Public License which is available at
# https://creativecommons.org/licenses/by/4.0/legalcode .
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS, WITHOUT
# WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the
# License for the specific language governing permissions and limitations
# under the License.
#
# SPDX-License-Identifier: CC-BY-4.0
```
Please adjust the comment character to the specific file format.

**Note**: Adding a Copyright header intereferes with the way Docusaurus determines the default title of the page.
To set a custom title, use the page metadata functionality with the syntax

```text
---
title: [page-title]
---
```

at the top of the file.

## Submitting the Changes

Submit a pull request via the normal GitHub UI.

## After Submitting

* Do not use your branch for any other development, otherwise further changes that you make will be visible in the PR.