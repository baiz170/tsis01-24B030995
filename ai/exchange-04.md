---
id: 4
date: 2026-12-06
tool: ChatGPT
model: GPT-6
stage: debugging
---

## Prompt summary

Investigated the use of innerHTML in the language-switching function and replaced unsafe HTML insertion with textContent and DOM element creation.

## Exact prompt

I am developing a multilingual personal portfolio website using HTML, CSS and JavaScript. My script.js uses innerHTML to insert translated text. Please help me investigate whether this is necessary and how to replace it safely without breaking the highlighted name in the main heading. I need to preserve English, Russian and Kazakh translations and all existing website functionality.

## Complete response

The original language-switching function used innerHTML to insert translation values into elements with the data-i18n attribute.

The investigation showed that most translated values contain plain text. However, the heroTitle translation contained a span element around the author's name in all three languages.

Replacing innerHTML with textContent for every element without additional handling would remove the HTML formatting of the name.

The solution was to use textContent for ordinary translations and create the highlighted name as a separate span element using document.createElement() and textContent.

The updated function also preserves the existing language buttons, aria-label updates, document language attribute and localStorage behavior.

## Output used

Replaced the complete src/script.js file with an updated version.

The language-switching function now:
- Uses textContent for ordinary translations.
- Creates the highlighted name using document.createElement("span").
- Uses textContent for the name.
- Preserves English, Russian and Kazakh translations.
- Keeps localStorage language persistence.
- Preserves mobile navigation, active navigation, scroll reveal and other existing interactions.

## Problems found

The original implementation used innerHTML for every translated element, even when the value was plain text.

The heroTitle value was the only translation containing an HTML span element. This required special handling to preserve its visual formatting.

## Changes made

Removed innerHTML from the translation process.

Added separate DOM element creation for the highlighted name in the main heading.

Kept the remaining website functionality unchanged.

## Verification sources

- `grep -n 'innerHTML' src/script.js` returned no matches.
- `node --check src/script.js` completed without syntax errors.
- The website was opened locally in Safari.
- English, Russian and Kazakh language switching was tested successfully.
- The highlighted name remained correctly formatted.
- Navigation, mobile menu, Education, Projects and scrolling were checked successfully.
