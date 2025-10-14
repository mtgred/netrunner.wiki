We don't (currently) have any specifically streamlined tools for translations, so most of this will have to be done manually. You should have a strong command of both english, and the language you want to translate to, and a slightly higher than basic level of technical proficiency.

## Getting Started
You will need to set up a local instance of jinteki. You can do this by following the instructions on the front page.

Once you've done this, the next step is to look at the following files:
* `resources/public/i18n/en.ftl`
* `resources/public/i18n/[language-im-proficient-in].ftl`

Currently, we have support for the following languages:
| Language | File |
|---------|--------|
| Catalan | `ca.ftl` |
| German | `de.ftl` |
| English | `en.ftl` |
| Spanish |`es.ftl`
| French |`fr.ftl`
| Italian | `it.ftl`
| Japanse | `ja.ftl`
| Korean | `ko.ftl`
| Pig Latin | `la-pig.ftl`
| Polish | `pl.ftl`
| Portuguese | `pt.ftl`
| Russian | `ru.ftl`
| Simplified Chinese |`zh-simp.ftl`
| Traditional Chinese |`zh-trad.ftl`

If you want a language added, have a chat and we can probably do that.

## Fluent format
https://projectfluent.org/fluent/guide/index.html

Have a read through this: https://projectfluent.org/fluent/guide/index.html 
Have a play around with the fluent playground here: https://projectfluent.org/play/

## Special Markup
In some instances, we need to render icons in text, including translated text.
These are usually things like the credit or click symbols, but can include faction logos, all the game icons, etc. 99% of the time, if you need to do this, the english translation for that blob will have that already, so you can just copy it from there.

A few examples: 
* `[Credits]` -> credit
* `[Click]` -> click
* `[Adam]` -> Adam's logo
* `[Criminal]` -> Criminal logo