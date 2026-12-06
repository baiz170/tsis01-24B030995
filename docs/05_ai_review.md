# AI Workflow and Agentic Review

## 1. Context Given to the Agent

The AI agent was given information about the personal portfolio project, its purpose, technologies and assignment requirements.

Project context:
- Personal portfolio website for a KBTU Informatics and Software Engineering student.
- Technologies: HTML, CSS and JavaScript.
- Three supported languages: Kazakh, Russian and English.
- Main sections: Home, About, Education, Subjects, Skills, Projects, Activities, Future Plans, Contact and Privacy.
- Frontend-only architecture without authentication or a database.
- Responsive layout for desktop and mobile devices.

The AI agent was used during planning, implementation, testing, debugging, refactoring and final review.

The student reviewed the generated suggestions, selected relevant improvements and manually verified the implemented changes.

## 2. Review Findings

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
|---|---|---|---|---|
| R-01 | Use textContent instead of inserting translated text through innerHTML | Accepted | Safer handling of translated text and reduced risk of HTML injection | Exchange 04; src/script.js; grep check for innerHTML |
| R-02 | Preserve the highlighted author name using DOM element creation | Accepted | Keeps the visual formatting without inserting an HTML string | Exchange 04; src/script.js; manual Safari verification |
| R-03 | Add browser feature detection and defensive checks | Accepted | Makes the JavaScript more reliable when browser features or page elements are unavailable | Exchange 05; src/script.js; node --check |
| R-04 | Add reduced-motion support | Accepted | Improves accessibility for visitors who prefer reduced animations | Exchange 05; src/script.js and src/style.css |
| R-05 | Replace the highlighted author name with plain text only | Corrected | Removing the HTML string was appropriate, but removing the visual highlight was unnecessary. DOM element creation preserved the styling safely | Exchange 04; src/script.js; manual Safari verification |
| R-06 | Add optional interactive features outside the assignment scope | Rejected | Additional features were not necessary for the required portfolio functionality and could increase implementation and testing work | Project scope in docs/01_requirements.md |

## 3. Human Review and Verification

AI-generated suggestions were not accepted automatically.

The student checked the code and tested the website locally in Safari on macOS.

Verification included:
- Checking JavaScript syntax with `node --check src/script.js`.
- Checking that `innerHTML` was no longer used in the JavaScript file.
- Checking formatting with `git diff --check`.
- Testing language switching in English, Russian and Kazakh.
- Testing mobile navigation and section navigation.
- Testing scroll reveal and scroll progress.
- Testing language persistence after page reload.
- Checking the responsive layout at a 375px viewport width.

## 4. Limitations of AI Assistance

AI-generated content may contain incorrect assumptions or suggestions that do not match the actual implementation.

The student remained responsible for:
- Reviewing generated code before using it.
- Checking that the existing website features and approved public contact information were preserved.
- Running the website locally.
- Performing manual tests.
- Updating documentation to reflect actual results.
- Avoiding fabricated test results and protecting private personal information.

## 5. Conclusion

AI assistance supported the development process by helping with requirements, implementation, testing, debugging, refactoring and documentation.

The most useful suggestions improved code safety, browser compatibility, accessibility and maintainability.

Human review remained essential because some suggestions required correction or were not relevant to the project scope.

The final implementation and testing decisions were made by the student.