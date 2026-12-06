---
id: 6
date: 2026-12-06
tool: ChatGPT
model: GPT-6
stage: review
---

## Prompt summary

Requested a final review of the personal portfolio website repository and its documentation against the Software Engineering TSIS assignment requirements.

## Exact prompt

I have completed the main implementation of my personal portfolio website for the Software Engineering TSIS assignment.

The project uses HTML, CSS and JavaScript and supports Kazakh, Russian and English.

The repository includes:
- Website source files.
- Requirements and testing documentation.
- Software design documentation and Mermaid diagrams.
- Content, privacy and ethics documentation.
- AI interaction records.
- Deployment and reflection documents.
- Submission folder.

Please perform a final Software Engineering review of the project based on the repository structure and the information provided.

Identify:
1. Missing or incomplete documentation.
2. Requirements and testing gaps.
3. AI workflow evidence requirements.
4. Deployment and HTTPS tasks.
5. Final submission files that still need to be prepared.

Do not claim that the website has been deployed or that unperformed tests have passed. Distinguish completed work from pending work and provide a practical order for finishing the assignment.

## Complete response

The repository has a good initial structure and contains the main website source files, documentation folders, Mermaid diagrams, requirements and test tables, and six AI exchange records.

However, the repository is not yet ready for final submission.

The review identified the following areas requiring further work:

1. README.md contains incomplete sections and needs project information, repository links, scope and instructions for running the website.

2. submission.json contains empty student information and incomplete project links. It must be completed after deployment.

3. Requirements documentation needs clearly defined functional requirements, non-functional requirements, user stories and acceptance criteria.

4. Design documentation should describe the actual website implementation rather than only the original design plan.

5. Testing documentation must reflect the tests that were actually performed. Tests that have not been completed must remain pending.

6. The AI review document needs a record of accepted, corrected and rejected AI suggestions, with reasons and evidence.

7. Deployment documentation must include the real hosting platform, public HTTPS URL, release tag, launch date, hosting limitations and verification results.

8. The reflection document must describe the development process, verification, limitations and possible future improvements.

9. The supervision checkpoint document should record the project's progress through requirements, design, prototype, quality and launch.

10. The final submission package still requires the report PDF, AI evidence PDF and presentation.

Recommended completion order:

- Finish requirements and testing documentation.
- Complete the AI review and exchange records.
- Finish README and project documentation.
- Deploy the website and verify HTTPS.
- Prepare the final report, AI evidence and presentation.
- Perform a final repository check and create the v1.0 release tag.

The website must not be described as deployed until a public hosting URL has been tested successfully.

## Output used

The review findings were used to identify incomplete documentation and organize the remaining submission tasks.

## Problems found

Several documentation files contained only headings or incomplete templates.

The deployment status was not yet documented.

The final submission package was missing three required files.

Some testing documentation did not reflect the latest manual verification results.

## Changes made

Updated the testing documentation and test table.

Updated the requirements table.

Completed the AI review document with decisions and reasons.

Identified the remaining deployment and submission tasks.

## Verification sources

- Repository file listing using `find . -maxdepth 3 -type f | sort`.
- Contents of README.md and submission.json.
- Requirements and testing CSV files.
- Documentation files in docs/.
- AI exchange records in ai/.
- Manual website verification in Safari on macOS.