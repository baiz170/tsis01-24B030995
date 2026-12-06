---
id: 3
date: 2026-12-06
tool: ChatGPT
model: GPT-6
stage: testing
---

## Prompt summary

Create a practical testing plan for the personal portfolio website with at least 12 test cases covering functionality, multilingual support, navigation, responsiveness, accessibility and basic security and privacy. Include test objectives, preconditions, steps, expected results and test statuses. Use only previously confirmed test results and do not mark untested cases as passed.

## Exact prompt

I am developing a personal portfolio website for my Software Engineering TSIS assignment using HTML, CSS and JavaScript.

The website supports English, Russian and Kazakh and includes Home, About, Education, Subjects, Skills, Projects, Activities, Future Plans, Contact and Privacy sections.

I need to prepare the testing documentation for my project. Please create a practical testing plan with at least 12 test cases. Include functional testing, multilingual testing, navigation testing, responsive testing, accessibility testing and basic security/privacy testing.

For each test case, provide:
- Test ID
- Test objective
- Preconditions
- Test steps
- Expected result

The website has already been tested locally in Safari on macOS. Language switching, navigation, the Education and Projects sections, scrolling, the GitHub link and the mobile layout at 375px have been checked successfully.

Do not mark untested cases as passed. Include a separate status column with Not tested as the default status. Do not invent test results or claim that testing has been completed.

## Complete response

# Personal Portfolio Website — Testing Plan

**Project:** Personal Portfolio Website
**Technology:** HTML, CSS, JavaScript
**Testing environment:** Safari on macOS
**Purpose:** To verify the functionality, usability, compatibility, accessibility, and basic security and privacy of the portfolio website.

## 1. Test Cases

| Test ID | Test objective | Preconditions | Test steps | Expected result | Status |
|---|---|---|---|---|---|
| TC-01 | Verify language switching | Website is open in Safari. | 1. Select English. 2. Select Russian. 3. Select Kazakh. 4. Check the displayed content after each selection. | Website content changes to the selected language. The language selection works correctly. | Passed |
| TC-02 | Verify main navigation | Website is open. | 1. Click the navigation links. 2. Navigate to Home, About, Education, Subjects, Skills, Projects, Activities, Future Plans, Contact and Privacy. | Each navigation link leads to the correct section of the page. | Passed |
| TC-03 | Verify the Education section | Website is open. | 1. Navigate to Education. 2. Review the section content. | The Education section is displayed correctly and its content is readable. | Passed |
| TC-04 | Verify the Projects section | Website is open. | 1. Navigate to Projects. 2. Review the project cards and their content. | The Projects section is displayed correctly. Project information is visible. | Passed |
| TC-05 | Verify page scrolling | Website is open. | 1. Scroll down through the page. 2. Scroll back to the top. | The page scrolls smoothly and all sections can be reached. | Passed |
| TC-06 | Verify the GitHub link | Website is open and internet access is available. | 1. Find the GitHub link. 2. Click it. 3. Check the destination. | The link opens the intended GitHub page. | Passed |
| TC-07 | Verify language persistence after page reload | Website supports saving the selected language. | 1. Select Russian. 2. Reload the page. 3. Check the selected language. 4. Repeat with Kazakh. | The website restores the previously selected language after reloading, if this feature is implemented. | Not tested |
| TC-08 | Check translation completeness | Website is available in all three languages. | 1. Select English. 2. Review every section. 3. Repeat in Russian and Kazakh. 4. Check headings, buttons, navigation and other interface text. | All interface text is translated. No missing translations, unexpected language mixing or broken text is displayed. | Not tested |
| TC-09 | Verify responsive layout on mobile | Website is open in Safari. | 1. Open responsive design mode. 2. Set the viewport to 320px. 3. Repeat at 375px and 768px. 4. Check the layout and navigation. | Content fits the viewport. Text remains readable, navigation is usable and horizontal scrolling is not required. | Passed — 375px only |
| TC-10 | Verify desktop layout | Website is open in Safari. | 1. Set the viewport to 1366px. 2. Review all sections. 3. Check alignment, spacing and content width. | The desktop layout is displayed correctly without overlapping elements or unexpected spacing. | Not tested |
| TC-11 | Verify keyboard navigation | Website is open. | 1. Use Tab to move through interactive elements. 2. Use Shift+Tab to move backwards. 3. Press Enter or Space on appropriate controls. | Interactive elements can be reached and operated using the keyboard. Focus is visible. | Not tested |
| TC-12 | Verify accessibility of images and controls | Website is open. | 1. Inspect images for meaningful alternative text where needed. 2. Check buttons and links for accessible names. 3. Check heading order. | Images have appropriate alternative text where necessary. Interactive controls have understandable names and headings follow a logical structure. | Not tested |
| TC-13 | Verify mobile menu accessibility | Website is open at a mobile viewport. | 1. Open the mobile navigation menu. 2. Check its expanded state. 3. Try closing it using the close control and Escape key, if supported. | The menu opens and closes correctly. Its expanded state is communicated to assistive technology. | Not tested |
| TC-14 | Verify Privacy section availability | Website is open. | 1. Open the Privacy section. 2. Read the information. 3. Check whether it accurately describes the website's data handling. | The Privacy section is accessible and its information is clear and consistent with the website's actual behaviour. | Not tested |
| TC-15 | Check external links for safe behaviour | Website is open. | 1. Inspect external links. 2. Check links that open new tabs. 3. Verify that links using `target="_blank"` also use appropriate `rel` attributes, such as `noopener`. | External links lead to their intended destinations. Links opening new tabs do not expose the original page to unnecessary reverse-tab access. | Not tested |
| TC-16 | Check browser storage and privacy | Website is open. | 1. Open Safari Web Inspector. 2. Inspect Local Storage. 3. Check what information the website saves. 4. Reload the page and review the stored values. | Only necessary information is stored. No passwords, sensitive personal information or unnecessary data are saved. | Not tested |
| TC-17 | Check for broken links and missing resources | Website is open and internet access is available. | 1. Open each internal and external link. 2. Check that images, fonts and other resources load. 3. Inspect the browser console for loading errors. | Links work correctly and required resources load without unexpected errors. | Not tested |
| TC-18 | Check layout with long translated text | Website is open. | 1. Select Russian. 2. Review navigation, buttons and cards. 3. Repeat in Kazakh. 4. Look for text overflow and overlapping elements. | Longer translations fit their containers. Text does not overlap other elements or break the layout. | Not tested |

## 2. Testing Summary

The following tests have already been reported as successfully completed in Safari on macOS:

- TC-01 — Language switching
- TC-02 — Main navigation
- TC-03 — Education section
- TC-04 — Projects section
- TC-05 — Page scrolling
- TC-06 — GitHub link
- TC-09 — Mobile layout at 375px only

The remaining tests have not yet been performed and are marked **Not tested**.

## 3. Testing Environment

| Item | Environment |
|---|---|
| Operating system | macOS |
| Browser | Safari |
| Development technologies | HTML, CSS, JavaScript |
| Development environment | Visual Studio Code |
| Website type | Responsive personal portfolio |
| Supported languages | English, Russian, Kazakh |

## 4. Conclusion

The testing plan covers the main functional requirements of the personal portfolio website, including navigation, multilingual support, responsive design, accessibility, and basic security and privacy checks.

Some initial tests have already been completed successfully in Safari on macOS. Additional tests are required to verify accessibility, privacy, browser storage, different screen sizes and other conditions.

The status of each test case should be updated only after the corresponding test has actually been performed.

## Output used

The generated testing plan provides 18 test cases covering functional behavior, language switching, navigation, responsive layout, accessibility, security and privacy.

It provides a structured basis for updating the project's testing documentation and checking which requirements have been verified.

## Problems found

The testing plan identified several areas that still require verification:

- Language persistence after reloading the page.
- Completeness of translations in all three languages.
- Responsive layout at 320px and 768px.
- Desktop layout at 1366px.
- Keyboard navigation and visible focus.
- Accessibility of images, links and buttons.
- Mobile menu accessibility.
- Privacy section behavior and content.
- External link security attributes.
- Browser storage and saved information.
- Broken links and missing resources.
- Layout behavior with longer translations.

The test plan also requires checking that every test marked Passed corresponds to an actual completed test.

## Changes made

This exchange focused on preparing the testing plan.

No website source code was changed during this exchange.

The generated test cases can be used to improve `docs/04_testing.md` and `docs/tests.csv` after the relevant checks have been performed.

## Verification sources

- Existing website files: `src/index.html`, `src/script.js` and `src/style.css`.
- Existing testing documentation: `docs/04_testing.md`.
- Existing test case records: `docs/tests.csv`.
- Previously confirmed local testing in Safari on macOS.
- TSIS #01 Software Engineering assignment requirements.