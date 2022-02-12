ConsenSys documentation is written using [Markdown](https://daringfireball.net/projects/markdown/) syntax.
The following guide explains the Markdown tools, configuration, standards, and custom extensions used.

## Table of contents

- [Documentation site](#documentation-site)
- [MkDocs configuration](#mkdocs-configuration)
- [Preview documentation locally](#preview-documentation-locally)
- [Preview documentation on Read the Docs](#preview-documentation-on-read-the-docs)
- [Format Markdown for documentation](#format-markdown-for-documentation)
- [Installed Markdown extensions](#installed-markdown-extensions)
  - [Abbreviations](#abbreviations)
  - [Admonitions](#admonitions)
  - [Code samples](#code-samples)
  - [Definitions](#definitions)
  - [Emojis](#emojis)
  - [Extra variables](#extra-variables)
  - [Folding details blocks](#folding-details-blocks)
  - [Footnotes](#footnotes)
  - [Highlight](#highlight)
  - [Include](#include)
  - [Keyboard shortcuts](#keyboard-shortcuts)
  - [Magic links](#magic-links)
  - [Math](#math)
  - [Plant UML](#plant-uml)
  - [Strikethrough](#strike-through)
  - [Symbols](#symbols)
  - [Table of contents](#toc)
  - [Task lists](#task-lists)

## Documentation site

The `docs` directory at the root of each ConsenSys documentation repository contains all the site documentation, which is generated into a static HTML website using [MkDocs] and the [Material for MkDocs] theme, and hosted by [Read the Docs].

The documentation is automatically updated using [WebHooks](https://docs.readthedocs.io/en/stable/webhooks.html) linking GitHub to the Read the Docs site when you merge a pull request (PR) in the master branch of the ConsenSys documentation repository.

The system also detects tags in the GitHub repository and makes the latest stable release and previous versions available.

## MkDocs configuration

[MkDocs] is a Python tool that generates the static HTML website that is published.

The ConsenSys documentation MkDocs setup uses the [Material for MkDocs] theme to render the HTML pages.
It also comes with useful [extensions](#installed-markdown-extensions).

MkDocs in configured in the `mdkocs.yml` file at the root of the documentation repository.
This file configures:

- Site metadata and variables.
- Theme.
- Page navigation.
- Extensions.
- Plugins.
- Page redirects.

**If you add pages to the documentation** (rather than updating existing pages), update the `nav` section to add your page and specify the page name.

**If you move an existing page to another location or rename it**, the public path changes.
Create a redirect in the configuration file (see instructions after the `redirects` plugin section at the end of the `mkdocs.yml` file).

## Preview documentation locally

We recommend previewing your work locally before pushing your changes in a PR.
Since the final documentation is built with MkDocs, you must build the documentation locally with MkDocs to ensure the Markdown is correctly rendered.
To preview the documentation locally:

1. [Install Python 3](https://www.python.org/downloads/).

1. Create a virtual environment for the project:

    ```bash
    python3 -m venv env
    ```

1. Activate the virtual environment:

    ```bash
    source env/bin/activate
    ```

    An `(env)` now appears at the beginning of your prompt.

1. Install all the required dependencies in this virtual environment:

    ```bash
    pip install -r common/build_tools/requirements.txt
    ```

1. Run the following command in the project directory:

    ```bash
    mkdocs serve
    ```

1. In the output of this command, follow the link displayed on the line that looks like the following:

    ```bash
    [I 190206 18:48:47 server:298] Serving on http://127.0.0.1:8000
    ```

    In this case, go to `http://127.0.0.1:8000`.

    You can let this server run while you work on the documentation.
    It updates the local website automatically when you save changes in your Markdown files.

1. Deactivate the virtual environment if you work on another Python project, by running `deactivate`.
  You can preview the same documentation site locally starting from step 3 and skipping step 4, until you update Python.

## Preview documentation on Read the Docs

When you create a PR on a documentation repository, the PR triggers [CircleCI](https://circleci.com/) checks to verify links, Markdown syntax, writing style, and more.
The documentation is also built on [Read the Docs] as a PR preview.

You can find the link to this preview in the checklist at the bottom of your PR page.

[[images/rtd_pr_preview.png]]

## Format Markdown for documentation

Having a standard for formatting Markdown helps writers and reviewers navigate the code and review changes.
The following are rules for formatting Markdown in ConsenSys documentation:

- Each Markdown file must contain a header composed of [metadata](https://squidfunk.github.io/mkdocs-material/extensions/metadata/) and limited by three dashes (`-`).

    > **Example:**
    >
    > ```markdown
    > ---
    > title: Installation overview
    > description: Overview and requirements to install the software
    > ---
    > ```

- For the rest of the Markdown code, each line should be (roughly) [limited to 100 columns long](https://google.github.io/styleguide/javaguide.html#s4.4-column-limit) to be readable on any editor.
  You'll receive a warning, not an error, if you exceed 100 columns.
  Lines must be wrapped without cutting the line in the middle of a word.
  One line break displays as a space.

    > **Example:**
    >
    > ```markdown
    > In this example, this first sentence exceeds 100 characters, so we recommend wrapping it into
    > multiple lines.
    > One line break displays as a space, so this Markdown renders as one paragraph without line breaks.
    > We also recommend starting each new sentence on a new line, even if the previous line didn't reach
    > 100 columns, for easy reviewing.
    > You can set a column marker in your text editor as a heuristic.

- Use only one first level title (prefixed with a single `#`) on a page.

- No HTML markup can be used inside a Markdown document.
  There are many [extensions](#installed-markdown-extensions) you can use that have similar capabilities without HTML.

  There's one exception where HTML is tolerated: tables that are too complex and already exist.
  If possible, keep the table simple without any elements other than `table`, `tr`, and `td`.

- If using Markdown tables, format them so they're also readable in the source code.
  For example, add an appropriate number of spaces to align the columns in the source code.

    > **Example:**
    >
    > ```markdown
    > | Syntax    | Description |
    > | --------- | ----------- |
    > | Name      | Title       |
    > | Paragraph | Text        |
    > ```

    You can quickly formate tables by using [Markdown Table Formatter](http://markdowntable.com/) or create tables from scratch using [Tables Generator](https://www.tablesgenerator.com/markdown_tables).

- Code examples should be written so that readers can copy and paste them and have them work without modifying them.

## Installed Markdown extensions

> **Important:** Extensions are only available for the Markdown files under the `docs` directory.

Extensions allow you to use simple Markdown syntax to achieve some complex rendering.
The following are the available extensions.

### Abbreviations

We recommend avoiding the use of abbreviations, but some such as "PoW" for "proof of work" or "dapp" for "decentralized application" have become part of the Ethereum jargon.
The [Abbreviations](https://python-markdown.github.io/extensions/abbreviations/) extension enables defining abbreviations, so that the full form displays when you hover over the abbreviation.

Define abbreviations at the end of the Markdown file.

> **Example:**
>
> ```markdown
> ---
> description: This is an example page
> ---
>
> # My example
>
> This page explains PoA networks.
>
> ... more text ...
>
> *[PoA]: proof of authority
> ```

### Admonitions

The [Admonition](https://squidfunk.github.io/mkdocs-material/reference/admonitions/) extension enables nested call-out blocks.
Begin each admonition with three exclamation points and the [admonition type](https://squidfunk.github.io/mkdocs-material/reference/admonitions/#supported-types).
You can [change the admonition title](https://squidfunk.github.io/mkdocs-material/reference/admonitions/#changing-the-title) by adding it in quotes.

> **Example:**
>
> ```markdown
> !!! note "Note title"
>
>     This is a multi-line note in the ConsenSys documentation.
>     You can replace `note` with a different admonition type.
>     If you omit the custom note title, the default title is `Note`.
>     Each line in the admonition content must be indented by four spaces in order to be included in the
>     admonition.
> ```

Supported types include:

* **Note**: Used to add information about a subject that doesn't always need to be taken into account.
  For example, "When running on localhost, include 127.0.0.1 as a listed IP address."

* **Important**: Used to add important information about a subject that should always be taken into account.
  For example, "Allow Docker up to 6G of memory."

* **Example**: Used to display an example.
  This is often used with a [code sample](#code-samples).

    > **Example of an example admonition:**
    >
    > ````markdown
    > !!! example "Example JSON result"
    >
    >     ```json
    >     {
    >       "jsonrpc" : "2.0",
    >       "id" : 53,
    >       "result" : true
    >     }
    >     ```
    > ````

* **Info**: Used to provide non-essential detail about a subject.
  For example, "The miner coinbase account is one of the accounts defined in the genesis file."

* **Tip**: Used to provide information that could help improve the use of a tool.
  For example, "To restart the private network in the future, start from step 4."

* **Caution**: Used to warn the users to proceed with caution.
  For example, "Configuring alternative elliptic curves is an experimental feature."

* **Warning**: Used to warn the users about something important.
  For example, "This will be deprecated in the next version."

* **Critical**: Used to alert the user about a potential dangerous effect such as a risk of destroying something or losing assets.
  For example, "Never use the development private keys for production use."

#### Collapsible admonitions

The [Details](https://squidfunk.github.io/mkdocs-material/setup/extensions/python-markdown-extensions/#details) extension enables collapsible admonitions by replacing the exclamation points with question marks.
The admonition can be open or collapsed by default.
This helps reduce the content length and enables a faster overview of the whole page.

> **Example:**
>
> ```markdown
> ???+ note "Collapsible note"
>
>     This is a collapsible note.
>     The plus sign makes it open by default.
>     Remove the plus sign and it will be collapsed by default.
> ```

### Code samples

#### Format the code

When writing code samples in the documentation, refer to the developer style guides:

- [Java](https://github.com/ConsenSys/ethsigner/blob/master/CODING-CONVENTIONS.md)
- [JSON](https://jsonformatter.curiousconcept.com/)
- [TOML](https://toml.io/en/v1.0.0)
- [JavaScript](https://google.github.io/styleguide/jsguide.html)

#### Code blocks

The [SuperFences] extension enables using code blocks to present code samples in the documentation.
A basic code block uses triple back ticks (`) and the language name to enable [syntax highlighting](#code-syntax-highlighting).
Always surround code blocks with blank lines.

> **Example:**
>
> ````markdown
> ```json
> {
>   "jsonrpc": "2.0",
>   "id": 1,
>   "result": true
> }
> ```
> ````

#### Tabbed code blocks

[SuperFences] also enables tabbed code blocks.
The following example groups usage syntax and an example in different tabs in the same block.

> **Example:**
>
> ````markdown
> === "Syntax"
>
>     ```bash
>     ethsigner --chain-id=<chainId>
>     ```
>
> === "Example"
>
>     ```bash
>     ethsigner --chain-id=1337
>     ```
> ````

#### Line numbers

[SuperFences] also enables adding [line numbers](https://facelessuser.github.io/pymdown-extensions/extensions/superfences/#showing-line-numbers)
to long code samples, which makes it easier when discussing the sample.
The line numbers only appear in a code block that uses the `linenums="1"` parameter.

> **Example:**
>
> ````markdown
> ```javascript linenums="1"
> // A long JavaScript code sample
> ```
> ````

#### Code syntax highlight

The [Highlight](https://squidfunk.github.io/mkdocs-material/setup/extensions/python-markdown-extensions/#highlight) extension enables automatic syntax highlighting of code blocks.
Define the code language after the code block delimiter to ensure correct highlighting.
If you don't provide the language name, the extension attempts to automatically discover it, but this can lead to errors.

> **Example:**
>
> ````markdown
> ```json
> {
>   "jsonrpc" : "2.0",
>   "id" : 51,
>   "result" : {
>     "startingBlock" : "0x5a0",
>     "currentBlock" : "0xad9",
>     "highestBlock" : "0xad9"
>   }
> }
> ```
> ````

Refer to the [full list of support languages](https://pygments.org/languages/).

### Definitions

The [Definition List](https://python-markdown.github.io/extensions/definition_lists/) extension enables listing definitions.
This may be useful for creating glossaries.

> **Example:**
>
> ```markdown
> Consensus layer
> :   The layer of the Ethereum network that enforces network rules, and generates and verifies blocks.
>     Also known as "Ethereum 2.0" or "Eth2."
>
> Execution layer
> :   The layer of the Ethereum network that contains and executes smart contracts.
>     Also known as "Ethereum 1.0" or "Eth1."
> ```

### Emojis

You can use emojis in the Markdown.
Emojis are fun, but they can also be useful to draw the reader's attention.
Use only neutral emojis such as `:warning:`, which displays :warning:.

Refer to a the [full list of available emojis](https://www.webfx.com/tools/emoji-cheat-sheet/).

### Extra variables

The [Extra Variables](https://pypi.org/project/mkdocs-markdownextradata-plugin/) plugin enables using values from the `extra` section in the `mkdocs.yml` file as variables in the Markdown code.

For example, if you have the following in `mkdocs.yml`:

```yml
extra:
  support:
    email: quorum@consensys.net
```
You can display the email in any documentation page with the following code:

```markdown
{{support.email}}
```

### Footnotes

The [Footnotes](https://squidfunk.github.io/mkdocs-material/reference/footnotes/) extension enables adding footnotes at the end of a page.

> **Example:**
>
> ```markdown
> ---
> description: This is an example page
> ---
>
> # My example
>
> You can add a footnote[^1] to provide additional information about a subject.
> The footnote number displays as a clickable superscript that takes the reader to the footnote.
>
> ... more text ...
>
> [^1]:
>    The footnote goes here.
>    A clickable arrow displays that takes the reader back to the original text.
>    When writing multi-line footnotes, indent each line with four spaces.
> ```

### Highlight

The [Mark](https://facelessuser.github.io/pymdown-extensions/extensions/mark/) extension enables highlighting of text.
Text surrounded by double equal signs is highlighted in yellow.

> **Example:**
>
> ```markdown
> ==This is highlighted text==
> ```

### Include

If you have content to be repeated on multiple pages, you can create it in a common page in the `/docs/global` directory and include it in all required pages.

The following example includes the content of the `test_accounts.md` page in another page.

> **Example:**
>
> ```markdown
> {!global/test_accounts.md!}
> ```

> **Note:** The [exclude plugin](https://github.com/apenwarr/mkdocs-exclude) excludes pages in the `/docs/global` directory (configurable in `mkdocs.yml`) from the final rendered site, since otherwise, every Markdown file is rendered and copied.
> It's useful to prevent include files to be reachable as standalone pages, since they're intended to be included in other pages.
>
> Excluded pages are still in the source repository, but they aren't copied in the final site and don't appear in the search results.

### Keyboard shortcuts

The [Keys](https://facelessuser.github.io/pymdown-extensions/extensions/keys/) extension enables styling keyboard shortcuts by surrounding them with double plus signs (`+`).

> **Example:**
>
> ```markdown
> ++ctrl+C++
> ```

### Magic links

The [MagicLink](https://facelessuser.github.io/pymdown-extensions/extensions/magiclink/) extension automatically displays a URL as
a link.
You don't need to surround the URL with Markdown link syntax.

### Math

The [Arithmatex](https://squidfunk.github.io/mkdocs-material/setup/extensions/python-markdown-extensions/#arithmatex) extension enables rendered math formulas in the documentation using [MathJax](https://www.mathjax.org/) syntax.

> **Example:**
>
> ```markdown
> $\sigma=\displaystyle\prod_{k=1}^t\sigma_{i_k}^{L_{i_k}(0)}$
>
> Constructing the threshold signature $\sigma$ from $t$ individual
> signatures $\sigma_{i_k}$, $k=1,\dots,t$ and the Lagrange polynomials
> $L_{i_1}, \dots,L_{i_t}$ associated to the set $I=\{i_1,\dots,i_t\}$ of signers.
> ```
>
> This Markdown renders as the following math formulas:
>
> ![Math formula rendered by MathJax](images/mathjax.png)

### Plant UML

You can add diagrams using [Plant UML](https://plantuml.com/) syntax.

> **Example:**
>
> ````markdown
> ```plantuml format="svg" alt="Plantum diagram example" title="My super diagram"
> Actor1 ->  Actor2: calls
> Actor1 <-- Actor2: responds
> ```
> ````

### Strikethrough

The [Tilde](https://facelessuser.github.io/pymdown-extensions/extensions/tilde/) extension enables displaying text strikethrough by surrounding the text with double tildes (`~`).

> **Example:**
>
> ```markdown
> ~~This text is struck through~~
> ```

### Symbols

The [SmartSymbols](https://facelessuser.github.io/pymdown-extensions/extensions/smartsymbols/) extension enables symbols.
For example, `-->` draws a nice right arrow.

### TOC

The [Table of Contents](https://squidfunk.github.io/mkdocs-material/setup/extensions/python-markdown/#table-of-contents) extension automatically displays a table of contents of the current page on the right side of the page.
It displays titles to the third level (titles prefixed with `###`).

This extension also displays a permalink on the right of any title.
This permalink can be used to point directly to the title from another website.

### Task lists

The [Tasklist](https://squidfunk.github.io/mkdocs-material/reference/lists/#using-task-lists) extension enables displaying an unordered list as a checklist.

> **Example:**
>
> ```markdown
> - [ ] This list item has an unchecked checkbox.
> - [x] This list item has a checked checkbox.

[MkDocs]: https://www.mkdocs.org/
[Read the Docs]: https://readthedocs.org/
[Material for MkDocs]: https://squidfunk.github.io/mkdocs-material/
[Discord]: https://discord.gg/6cfyqRGbzq
[SuperFences]: https://squidfunk.github.io/mkdocs-material/setup/extensions/python-markdown-extensions/#superfences
