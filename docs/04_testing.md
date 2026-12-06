# 04 — Testing, Security and Quality

## 1. Testing Strategy

The portfolio website was tested manually in Safari on macOS using a local Python HTTP server and the deployed website.

Testing covered:
- Homepage content and personal introduction.
- English, Russian and Kazakh language switching.
- Navigation between website sections.
- Education, Projects and Contact sections.
- GitHub profile link.
- Responsive layout at a 375px viewport width.
- Language preference persistence after page reload.
- Availability of the deployed website through HTTPS.

An additional independent usability test with another person is still pending.

## 2. Test Environment

- Operating System: macOS
- Browser: Safari
- Local server: Python HTTP Server
- Local website URL: http://localhost:8000/src/
- Deployed website URL: https://baizakov-portfolio.rf.gd
- Technologies: HTML, CSS and JavaScript
- Hosting: InfinityFree

## 3. Testing Results

Thirteen test cases are documented in `tests.csv`.

T01–T11 and T13 passed during manual testing.

The verified functionality includes:
- Homepage and author introduction display correctly.
- English, Russian and Kazakh translations work.
- Language switching updates the website content.
- The selected language remains saved after reloading the page.
- Education, Projects and Contact sections are accessible.
- Navigation and page scrolling work.
- The GitHub profile link opens successfully.
- The mobile layout works at a 375px viewport width.
- The deployed website opens in Safari using HTTPS.

T12, the independent usability test, has not yet been performed and remains pending.

## 4. Security and Privacy Checks

The website does not require user registration or collect passwords.

The following measures were considered:
- No passwords, API keys or private credentials are included in the source code.
- Only contact information approved for public display is published.
- The public GitHub profile is provided as a contact method.
- Only appropriate public educational and project information is displayed.
- The website does not intentionally collect sensitive user data.
- Translated text is inserted using safe DOM text operations rather than HTML string insertion.

## 5. Known Limitations

- Cross-browser testing has not been completed.
- Independent usability testing with another person is pending.
- Responsive testing has been confirmed at 375px, but additional viewport sizes have not been fully verified.
- The website is static and does not include a backend, database or authentication system.

## 6. Conclusion

Manual testing confirmed that the main website functionality works in Safari on macOS. The deployed website also opens in Safari using HTTPS. All performed test cases passed. Further testing is required, especially independent usability testing, additional responsive checks and cross-browser verification.
