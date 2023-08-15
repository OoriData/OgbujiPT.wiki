Word Loom is a convention for expressing language text and templates for large-language model-related uses, for example prompt templates. The format is TOML, and word looms are meant to be kept in resource directories for use in code invoking LLMs.

Basic principles:

1. Separation of code from natural language
    * Must be a straightforward process to translate any natural language elements
2. Composability of natural language elements
3. Friendliness to mechanical comparisons (i.e. via `diff`)

Principle \#3 motivates the choice of TOML format. Principle \#1 makes templating languages such as Jinja2 unsuitable.

An example word loom:

```toml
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
template = """
{davinci3_instruct_system}

CONTEXT: {i18n_context}

INSTRUCTION: Write a corporate memo encouraging our company to take i18n seriously
"""

[translate_request]
template = "Comment dit-on en anglais: {hardcoded_food}?"
lang = "fr"

[hardcoded_food]
text = "pomme de terre"
lang = "fr"
```

The curly braces in text values provide templating ability, and are to be replaced with different text. The string between the curly braces is the marker, and can either be an identifier string or a full URL. Identifiers can refer to named items elsewhere in the same file, in an included file, or provided at runtime by the host system. A URL marker represents a service which can dynamically create the replacement text. This service gets the full word loom (with inclusions) as additional context. This can be used to implement e.g. the ReAct LLM pattern.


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