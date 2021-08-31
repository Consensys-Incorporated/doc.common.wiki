## Purpose of this document

This document contains guidelines to ensure our documentation is consistent and well organised.

This is a living document and will evolve to better suit users and contributors needs.

> **Note:** Although not everything in this style guide is currently followed in the
documentation, these guidelines are intended to be applied when writing new content and revising
existing content.

**The primary audience for this document is:**

* Members of the Consensys doc team
* All developers and technical writers contributing to the Consensys documentation

## Mission statement

The documentation contributes to a consistent and easy to understand experience for end users.
We're focused on creating a great experience for both new and expert users of Ethereum clients.

## General guidelines

The guiding principles for the documentation are:

1. Be consistent
1. Keep it simple but technically correct
1. Be proactive and suggest good practices
1. Be informative and exhaustive.
1. Be inclusive

### 1. Be consistent

Consistency is important to help our end users build a mental model of how our software works.
By being consistent with our word choices, visual formatting, and style of communication it helps
users know what to expect when they refer to or search Consensys documentation.

For instance, always prefer the US version of a word or syntax. Use "color" instead of "colour", [Use US punctuation.](https://www.thepunctuationguide.com/british-versus-american-style.html).

### 2. Keep it simple but technically correct

Avoid technical jargon and always assume our end users may not be Ethereum experts.

This doesn't mean explaining all Ethereum concepts in our documentation. Explain software functionality
and when an understanding of complex Ethereum concepts is required refer users to relevant resources.

For example, to explain how the EVM works, link to ethdocs.org documentation such as
https://github.com/ethereum/wiki/wiki/Ethereum-Virtual-Machine-(EVM)-Awesome-List

Simple explanations must still be technically correct.

### 3. Be proactive and suggest good practices

Being proactive means anticipating user needs and guiding them through a process.
This most often takes the form of notes or tip messages alongside the main explanation.
Put yourself in the user's shoes and consider what questions you would have when reading the documentation.

Do not assume required steps are implied, include them if you are unsure.

Documenting good practices is also important.
For example, instruct users to secure private keys and protect RPC endpoints on production environments.

### 4. Be informative but concise

We seek a balance between providing enough relevant information to help our users develop a solid
mental model of how software works without forcing them to read too much text or redundant detail.

To provide additional detail, use sub-sections.

### 5. Be inclusive

Consider that users who will read the docs are from different background and cultures and that they have different sensitivities.
Avoid potential offensive terms and, for instance, prefer "allow list and deny list" to "white list and black list".

We believe that we all have a role to play to improve our world, and even if writing inclusive doc might not look like a huge improvement, it's a first step in the right direction.

We suggest to refer to [Google inclusive doc writing guide](https://developers.google.com/style/inclusive-documentation) and [Microsoft bias free writing guidelines](https://docs.microsoft.com/en-us/style-guide/bias-free-communication) as starting points.

## Writing Style Guide

We use the [Microsoft Style Guide](https://docs.microsoft.com/en-us/style-guide/welcome/) as our general guide
to writing technical documentation.
We take guidance from it but do not apply every rule.
For example, we use title case rather than sentence case.

The Microsoft Style Guide aims for natural, simple, and clear communication.

[Read the slides about using short sentences, removing passive voice and redundant words.](https://docs.google.com/presentation/d/e/2PACX-1vSwgz7vXVt3uaU5RPglRNBQkJpvOfIw1EGyLWN2f1-EU6Hb5ETp4G0A8CWqdXxeJq5vXSNLJqWbnIbm/pub?start=false&loop=false&delayms=3000)

Here are some important points we follow:

### Active voice

Use active voice. Use _you_ to create a more personal friendly style. Avoid gendered pronouns (_he_ or _she_).

### Contractions

Use contractions. For example, don’t.

Use common contractions, such as it’s and you’re, to create a friendly, informal tone.

### Recommend

It's acceptable to use "we recommend" to introduce a product recommendation.
Don't use "PegaSys recommends" or "it is recommended."

Example: Instead of _This is not recommended for production code_ use _We don't recommend this for production code_.

### Directory vs folder

Use _directory_ over _folder_ because we are writing for technical people.

### Sentence case For headings

Use sentence case for headings.

Note: This is a case where we are not following the Microsoft Writing Style Guide.

### Avoid abbreviations

Try not to use abbreviations [except for well known ones and some jargon](MkDocs-And-Custom-Markdown-Guide#abbreviations).
Don't use "e.g." but use "for example".
Don't use "i.e." but use "that is".

### Code samples

Code samples are very handy to show how it works.
But it's even handier for new users and not very technical users who will not necessarily easily understand exactly how the code works and how to use it or edit it.

Make sure all your code sample are displayed in correctly configured [code blocks](MkDocs-And-Custom-Markdown-Guide#code-samples-and-examples-with-superfences) and that they can be copied and pasted directly (manually or using the copy icon in code blocks) in a console or editor with minimal editing:

- always provide code samples as text, never use screenshots that would force user to type it manually.
- don't include prompt (`>`,`$`,`#`,`%` or full `user@mycomputer Develop %`) or other character that would prevent the command to run in a console when pasted.
- add line breaks `\` if you break lines to make sure it can work directly.
- if values have to be replaced in the sample, use placeholders as `<your IP address here>`.
- do not add line numbers manually.
- if your sample is too long and you need to use an ellipsis `...` in it, make sure it's advertised top the user by a sentence such as "Partial configuration file", "Incomplete configuration file" or similar.