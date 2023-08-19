Word Loom is a convention for expressing language text and templates for large-language model-related uses, for example prompt templates. The format is based on [TOML](https://toml.io/), and word looms are meant to be kept in resource directories for use in code invoking LLMs.

Basic principles:

1. Separation of code from natural language
    * Must be a straightforward process to translate any natural language elements
2. Composability of natural language elements
3. Friendliness to mechanical comparisons (i.e. via `diff`)
4. Friendliness to traditional globalization (G11N) techniques

Principle \#3 motivates the choice of TOML format. Principle \#1 makes templating languages such as Jinja2 unsuitable.

An example word loom:

```toml
# Warning: there is a difference between single & double quotes in TOML. Former is not escaped.
# Since in the root table, all prompts in this file will default to English
# Can use more precise values, such as "en_UK"
lang = "en"

[davinci3_instruct_system]
text = """
Obey the instruction below, based on the provided context. If you cannot obey the instruction
based on the provided context, respond: "I don't have enough information to comply".
"""

[i18n_context]
text = """
Internationalization is a corporate strategy that involves making products and services as adaptable as possible, so they can easily enter different national markets. This often requires the assistance of subject matter experts. Internationalization is sometimes shortened to "i18n", where 18 represents the number of characters in the word.
"""
source = "https://www.lionbridge.com/blog/translation-localization/localization-globalization-internationalization-whats-the-difference/"

[write_i18n_advocacy]
text = """
{davinci3_instruct_system}

CONTEXT: {i18n_context}

INSTRUCTION: Write a corporate memo encouraging our company to take i18n seriously
"""
# Declare template vars, for introspection in code. Presence of markers signals that this is a template.
markers = ["davinci3_instruct_system", "i18n_context"]

[translate_request]
text = "Comment dit-on en anglais: {hardcoded_food}?"
lang = "fr"
markers = ["hardcoded_food"]

[hardcoded_food]
text = "pomme de terre"
lang = "fr"
```

The curly braces in text values provide templating ability, and are to be replaced with different text. The string between the curly braces is the marker, and can either be an identifier string or a full URL. Identifiers can refer to named items elsewhere in the same file, in an included file, or provided at runtime by the host system. A URL marker represents a service which can dynamically create the replacement text. This service gets the full word loom (with inclusions) as additional context. This can be used to implement e.g. the ReAct LLM pattern.

Note: This example has multiple languages in one, but traditional i18n generally has a separate file per language. Word loom implementations should support selecting the correct file from a directory full of different language files.

LLM localization can't necessarily be treated as a simple extension of code l10n, though. If you just naively give LLM prompts to translators in, say gettext file format, their translations might result in dramatically different performance from the LLMs used. Prompt management (sometimes called prompt engineering) is not a simple matter of speaking the relevant language, and in fact it opens up a situation where natural language becomes code, with technical implications. It is still best treated separately from traditional coding languages, and yet it's not just simple text to be localized.

One approach would be to generate translation files from word loom files, for an initial, naive translation, reconstruct word looms from those translations, and then work on the localized word looms to meet LLM performance and alignment needs.

**TODO**: Add examples of more complex prompts with e.g. nested loops, such as ReAct loops.

Tips:

* For VS Code users, the [Even Better TOML](https://marketplace.visualstudio.com/items?itemName=tamasfe.even-better-toml) extension is better
* Python users: 3.11 or later builds in `tomllib`; for prior versions you can install [tomli](https://pypi.org/project/tomli/), which is API compatible

---

Some useful resources for prompts in general:

* [The Art of Prompt Design: Use Clear Syntax](https://towardsdatascience.com/the-art-of-prompt-design-use-clear-syntax-4fc846c1ebd5) | [The Art of Prompt Design: Prompt Boundaries and Token Healing](https://towardsdatascience.com/the-art-of-prompt-design-prompt-boundaries-and-token-healing-3b2448b0be38)

Sources of sample prompts

* [awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts/blob/main/prompts.csv)

Other names considered: Prompt Mark (prefer to generalize from "prompt"), Word Flux

Some useful resources for g10n in general (bias to Python):

* [Standard Python i18n tools](https://docs.python.org/3/library/i18n.html)
* [Python gettext](https://docs.python.org/3/library/gettext.html) - std lib facilities based on GNU gettext
* [Python Babel](https://babel.pocoo.org/en/latest/), "utilities that assist in internationalizing and localizing Python applications, with an emphasis on web-based applications."
* [Article on Python localization (touches on Babel, gettext, etc.)](https://phrase.com/blog/posts/python-localization/)
