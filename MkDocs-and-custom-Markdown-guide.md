ConsenSys documentation is written using [Markdown](https://daringfireball.net/projects/markdown/) syntax.

## Table of contents

- [Documentation website](#documentation-website)
  - [`docs` directory](#docs-directory)
  - [MkDocs configuration](#mkdocs-configuration)
  - [Preview the documentation](#preview-the-documentation)
- [Formatting Markdown for documentation](#formatting-markdown-for-documentation)
- [Installed Markdown extensions](#installed-markdown-extensions)
  - [Table of contents](#table-of-contents)
  - [Include](#include)
  - [Admonition](#admonition)
  - [Footnotes](#footnotes)
  - [Definitions list](#definitions-list)
  - [Extra data variables](#extra-data-variables)
  - [Abbreviations](#abbreviations)
  - [Math](#math)
  - [Plant UML](#plant-uml)
  - [Better emphasis](#better-emphasis)
  - [Keyboard shortcuts](#keyboard-shortcuts)
  - [Folding details blocks](#folding-details-blocks)
  - [Emojis](#emojis)
  - [Magic links](#magic-links)
  - [Highlight content](#highlight-content)
  - [Strikethrough](#strike-through)
  - [Symbols](#symbols)
  - [Task lists](#task-lists)
  - [Code samples and examples with SuperFences](#code-samples-and-examples-with-superfences)
    - [Format the code](#format-the-code)
    - [Including code in the documentation](#including-code-in-the-documentation)
    - [Tabbed code blocks](#tabbed-code-blocks)
    - [Line numbers on long code samples](#line-numbers-on-long-code-samples)
    - [Code syntax highlight](#code-syntax-highlight)


## Documentation website

ConsenSys documentation websites are maintained by ConsenSys from the content of the `docs` directory of each documentation repository.

### `docs` directory

The `docs` directory in the ConsenSys doc repository contains all the documentation that
is generated into a static HTML website using [MkDocs] and the [Material for MkDocs] theme and hosted by [Read the Docs].

The documentation is automatically updated using [WebHooks](https://docs.readthedocs.io/en/stable/webhooks.html)
linking GitHub to the readthedocs sites when you merge a pull-request in the master branch of the Pegasys doc repos.

The system also detects tags in the Github repository and takes care of making the latest stable release
and previous versions available.

If any issues occur, contact the maintainers of the documentation project.

### MkDocs configuration

[MkDocs] is a Python tool that generates the static HTML website that is published.

Our [MkDocs] setup uses a [Mkdocs Material] theme to render the html pages. It also comes with a number of useful extensions.

[MkDocs] in configured in the [mdkocs.yml](./mkdocs.yml) file.

This file configures:

* Site meta data and variables
* Theme configuration
* Page navigation
* Extensions
* Plugins
* Page redirects

**If you add pages to the documentation** (rather than updating existing pages), update the "nav" section
to add your page and specify the page name.

**If you move an existing page to another location or rename it**, the public path will change. Create a redirection in the configuration file (see instructions after the `redirects` plugin section at the end of the mkdocs.yml file).

### Preview the documentation

We recommended previewing your work locally before pushing your changes within a pull-request.
As the final documentation is build with [MkDocs], you have to build your docs locally with this tool
to ensure the Markdown is correctly understood and displayed.

#### Preview documentation for your PR on Read the Docs

When creating a PR on the doc repository, checks will trigger to verify links, markdown syntax, writing style and some more.
It will also build the doc on [readthedocs.com] as a PR preview.

You can find the link to this preview in the check list at the bottom of your PR page.

[[images/rtd_pr_preview.png]]

#### Preview documentation locally

* [Install Python 3](https://www.python.org/downloads/)
* Create a virtual environment for the project running:

  ```bash
  python3 -m venv env
  ```

  This will add an env dir in your project. Never commit it, it should be ignored by git but if not, ignore it
  and commit the changes in the .gitignore file.
* Activate the virtual environment:

  ```bash
  source env/bin/activate
  ```

  Notice the `(env)` at the beginning of your prompt now, you activated the virtual environment.
* Install all the required dependencies in this virtual environment:

  ```bash
  pip install -r common/build_tools/requirements.txt
  ```
* Run the following command in the project directory:

  ```bash
  mkdocs serve
  ```

* Follow the link displayed on the output of this command that
  looks like `[I 190206 18:48:47 server:298] Serving on http://127.0.0.1:8000`,
  here connect to http://127.0.0.1:8000

You can let this doc server run while you work on the doc, it updates the local website
automatically when you save changes in your Markdown files.

_Note: Deactivate the virtual environment if you work on another Python project. To do so, run: `deactivate`
See [Python 3 virtual environment doc](https://docs.python.org/3/library/venv.html) for more details._  

>**Important**
>
> Run `python --version` to make sure you are using version indicated in
> [readthedocs.yml](common/build_tools/readthedocs.yml) file.
>
> If you are updating from a previous Python version you will also have to run pip3 install again and
check your path.

## Formatting Markdown for documentation

Final documentation rendering is essential, but the format of the Markdown files is also important.

Formatting the Markdown code helps reviewers and writers to navigate in the code and review your changes.

A few basic rules:

* Each file must contain a header composed of [meta-data](https://squidfunk.github.io/mkdocs-material/extensions/metadata/)
  and limited by 3 dashes `---`.
    Ex:

  ```markdown
    ---
    title: Installation overview
    description: Overview and requirements to install the software
    ---
  ```

* [As for other code](https://google.github.io/styleguide/javaguide.html#s4.4-column-limit),
  each line of Markdown code should (not an error but just a warning) be limited to 100 columns long to be readable on any editor.
  Lines have to be wrapped without cutting the line in the middle of a word. A line break displays as a space.
* No HTML markup can be used inside a Markdown document.
  We provide [a lot of extensions](#installed-markdown-extensions) that are able to do the same thing
  without HTML. If you think one is missing, just discuss it with the team on [Discord] and we'll
  decide together if it's worth adding an extension.
  Only one specific case where HTML is tolerated: Tables that are too complex and already exist. If possible, use another way to display your content and keep the table simple without any other elements than TABLE, TR and TD.
* Only one first level title can be present on a page.
* If using Markdown tables, format them so they are also readable in the source code.
  You can quickly achieve this by using a tool like http://markdowntable.com/ or create tables from scratch with https://www.tablesgenerator.com/markdown_tables
* Code blocks require the language type.
* Code examples can be copied and pasted and work directly without modifying it.

## Installed Markdown extensions

>**Important**
> Extensions are only available for the docs under [/docs] directory.

As markdown can be a bit limited when it comes to some specific rendering of code, TOCs, and other documentation
elements, we configured some extensions for these items.
Extensions enable you to use simple Markdown syntax to achieve some complex rendering.

>**Important**
> Never use HTML tags directly in the Markdown files to try to render content.
For consistency reasons we only allow the specific renderings available in the extensions.

Here is a list of the available extensions:

### Table of contents

This extension automatically displays a table of contents of the current page on the right side of the page.
It displays titles to the third level (`###`).
After the third level, titles won't be displayed in the table of contents.

This extension also displays a link on the right of any title called `permalink`.
This link can be used to point directly to the title from another website.

### Include

If you have content to be repeated on multiple pages, you can create it in a common page in and include it in all required pages.

> Example:
> 
> To include the content of the "test_accounts.md" page in the "/docs/global" directory in another page, use:
>
> ```markdown
> {!global/test_accounts.md!}
> ```

> **Important:**
> An [exclude plugin](https://github.com/apenwarr/mkdocs-exclude) is installed (see [mkdocs.yml](mkdocs.yml) file for the config of exclusions).
> It excludes pages from the final rendered site as otherwise every .md file is rendered and copied.
> Pages will still be in the source repository but they won't be copied in the final site and won't appear in the search results even if you did not link them from the navigation.
> It's handy to prevent include files to be reachable as standalone pages as they are intended to be included in other pages.

### Admonition

The [Admonition](https://squidfunk.github.io/mkdocs-material/extensions/admonition/#admonition) extension enables information, warning, and danger blocks.

> Example:
>
> ````markdown
> !!! note
>
>     This is a multi-line note
>     in the EthSigner documentation.
> ````

The four spaces indentation is required for the content to be part of the admonition.

We use the following [types](https://squidfunk.github.io/mkdocs-material/extensions/admonition/#types) in our documentation:

* **Note**: Used to add information about a subject that doesn't directly need to be taken in account to use this specific part.
  For example, "Available since version 0.8.0."

* **Important**:

* **Example**: used to display an example. We usually use it with a single or tabbed code-block.

    > Example of an example admonition: 
    >
    > ````markdown
    > !!! example
    >
    >     This example shows how to use the `net_listening` RPC method.
    >
    >     === "curl HTTP request"
    >
    >         ```bash
    >         curl -X POST --data '{"jsonrpc":"2.0","method":"net_listening","params":[],"id":53}' <JSON-RPC-http-endpoint:port>
    >         ```
    >
    >     === "wscat WS request"
    >
    >         ```json
    >         {"jsonrpc":"2.0","method":"net_listening","params":[],"id":53}
    >         ```
    >
    >     === "JSON result"
    >
    >         ```json
    >         {
    >           "jsonrpc" : "2.0",
    >           "id" : 53,
    >           "result" : true
    >         }
    >         ```
    > ````

* **Info**: Used to provide detail about a specific part of the documentation.
  For example, "The miner coinbase account is one of the accounts defined in the genesis file."

* **Tip**: Used to provide information that could help improve the use of the tool, make it faster.
  For example, "To restart the private network in the future, start from 4. Restart First Node as Bootnode."

* **Caution**:

* **Warning**: Used to warn the users about something important.
  For example, "This will be deprecated in next version."

* **Danger**: Used to alert the user about a potential dangerous effect such as a risk of destroying
  something or losing assets.
  For example, "Never use the development private keys for production use."

* **Critical**:

### Footnotes

The [Footnotes extension](https://squidfunk.github.io/mkdocs-material/extensions/footnotes/) enables
adding footnotes.

Footnotes display content at the end of the page and a numbered link inside the text to go to this content.
The extension also adds a link at the end of the footnote back to the text.

### Definitions List

The [def_list extension](https://python-markdown.github.io/extensions/definition_lists/) enables listing definitions
directly in the Markdown.

### Extra data variables

Lets you use values from the `mkdocs.yml` `extra` section as variables in the markdown code.

See [MkDocs Markdown extra data plugin](https://pypi.org/project/mkdocs-markdownextradata-plugin/)

If you have for example the following in `mkdocs.yml`

```yml
extra:
  support:
    email: quorum@consensys.net
```
You can display the email in any pages with the following code:

```markdown
{{support.email}}
```

### Abbreviations

Avoid the use of abbreviations but some like "PoW" for proof-of-work or "dApp" for
decentralized application are now part of the Ethereum jargon. The [Abbreviation extension](https://python-markdown.github.io/extensions/abbreviations/)
enables a tool tip hint to be provided for abbreviations.

Place abbreviations at the end of the Markdown file just before the end of file blank line.

Example:

```markdown
---
description: This is an example page
---

# My Example

This page explains PoA networks.

... more text

*[PoA]: Proof of Work

```

### Math

[Arithmatex extension](https://squidfunk.github.io/mkdocs-material/extensions/pymdown/#arithmatex-mathjax )
uses [MathJax](https://www.mathjax.org/) to enables math formulas in the documentation using [the provided syntax](https://www.mathjax.org/#demo).

Example:

```markdown
$\sigma=\displaystyle\prod_{k=1}^t\sigma_{i_k}^{L_{i_k}(0)}$

Constructing the threshold signature $\sigma$ from $t$ individual
signatures $\sigma_{i_k}$, $k=1,\dots,t$ and the Lagrange polynomials
$L_{i_1}, \dots,L_{i_t}$ associated to the set $I=\{i_1,\dots,i_t\}$ of signers.
```

will render as the following math formulas:

![Math formula rendered by MathJax](images/mathjax.png)

### Plant UML

You can add diagrams using [Plant UML](https://plantuml.com/) syntax.

````markdown
```plantuml format="svg" alt="Plantum diagram example" title="My super diagram"
Actor1 ->  Actor2: calls
Actor1 <-- Actor2: responds
```
````

### Better Emphasis

The [Betterem extension](https://facelessuser.github.io/pymdown-extensions/extensions/betterem/) is
automatically applied to your bold and italic content.

### Keyboard Shortcuts

The [Keys syntax](https://facelessuser.github.io/pymdown-extensions/extensions/keys/) extension enables
displaying keyboard shortcuts.

Example:

```markdown
++ctrl+C++
```

### Folding Details Blocks

You can use a folding block to hide content. The block can be closed by default or open.
This pattern helps reduce the content length and enables a faster overview of the whole page.

Ex:

```markdown
???+ note "Folding details"
    This is the detail of my content.
    The plus sign makes it unfolded by default.
    Remove the plus sign and it will be folded by default.
```

### Emojis

Emojis are fun, but they can also be useful to draw the reader's attention.
Try to use only neutral emojis like :warning:

Refer to a [supported full list of available emojis](https://www.webfx.com/tools/emoji-cheat-sheet/)
to find the suitable code.

Example:

`:warning:` displays :warning:

### Magic Links

If you want a URL to be displayed as a link, simply write it and this extension automatically displays it as
a link. You don't need to surround it with Markdown links syntax.

### Highlight Content

The [Mark extension](https://facelessuser.github.io/pymdown-extensions/extensions/mark/) enables highlighting of
content.

Text surrounded by double equals is highlighted in yellow.

Example:

```markdown
==This is highlighted text==
```

### Strikethrough

The [Tilde](https://facelessuser.github.io/pymdown-extensions/extensions/tilde/) extension enables text strikethrough to be displayed.

> Example:
>
> ```markdown
> ~~This text will be struck through~~
> ```

### Symbols

The [SmartSymbols](https://facelessuser.github.io/pymdown-extensions/extensions/smartsymbols/) extension enables the inclusion of symbols.

> Example:
>
> `-->` draws a nice right arrow.

### Task lists

The [Tasklist](https://squidfunk.github.io/mkdocs-material/reference/lists/#using-task-lists) extension enables displaying a list as a checklist.

### Code samples and examples with SuperFences

#### Format the code

For writing code examples inside the documentation, refer to the developer style guides:

- [Java](https://github.com/ConsenSys/ethsigner/blob/master/CODING-CONVENTIONS.md)
- [JSON](https://jsonformatter.curiousconcept.com/)
- [TOML](https://toml.io/en/v1.0.0)
- [JavaScript](https://google.github.io/styleguide/jsguide.html)

#### Including code in the documentation

We use code blocks provided by the [SuperFences] extension to present code samples and examples in the documentation.

A basic code block uses triple back ticks (`) and the language name to [enable syntax highlighting](#code-syntax-highlighting).

> Example of how to write a JSON result:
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

[SuperFences] enables additional functionality such as the tabbed code-block.

> Example grouping usage syntax and an example in different tabs in the same block:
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

Always surround code blocks with blank lines.
Code blocks also always have to be [defined with the language type](#code-syntax-highlight), for example `bash`.

#### Line numbers on long code samples

[SuperFences] can also add [line numbers](https://facelessuser.github.io/pymdown-extensions/extensions/superfences/#showing-line-numbers)
to the code sample which makes it easier when discussing the code the sample.

The line numbers only appear on the code block that uses the `linenums="1"` parameter.

> Example:
>
> ````markdown
> ```javascript linenums="1"
> // A very long javascript sample code
> ```
> ````

#### Code syntax highlight

Codehilite extension enables automatic syntax highlighting of code blocks.
Define the language after the code block delimiter to ensure correct highlighting.
If you don't provide the language name, the extension attempts to automatically discover it but this can lead to errors.

> Example:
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

Pygments is the implementation for this extension, refer to [Pygments website](https://pygments.org/) for a list of the supported languages.

[MkDocs]: https://www.mkdocs.org/
[Read the Docs]: https://readthedocs.org/
[Material for MkDocs]: https://squidfunk.github.io/mkdocs-material/
[Discord]: https://discord.gg/6cfyqRGbzq
[SuperFences]: https://squidfunk.github.io/mkdocs-material/setup/extensions/python-markdown-extensions/#superfences
