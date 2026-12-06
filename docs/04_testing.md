# 04 — Testing, Security and Quality

## 1. Testing Strategy

The portfolio website was tested manually in a local browser environment.

The initial testing focused on:
- Opening the website and checking the homepage.
- Navigation between website sections.
- Language switching (English, Russian and Kazakh).
- Mobile navigation menu functionality.
- Page scrolling and content visibility.

Additional tests are planned for:
- Responsive layout at a 375px viewport width.
- External GitHub link navigation.
- Independent usability testing with another person.

## 2. Test Environment

- Operating System: macOS
- Browser: Safari
- Local server: Python HTTP Server
- Website URL: http://localhost:8000/src/
- Technologies: HTML, CSS and JavaScript

## 3. Testing Results

The initial manual checks confirmed that:
- The website opens successfully.
- English, Russian and Kazakh language switching works.
- The mobile navigation menu opens and closes.
- The Education and Projects sections are accessible.
- Page scrolling works.

Detailed test cases and their results are documented in `tests.csv`.

Tests that have not yet been performed are left without a PASS or FAIL result.

## 4. Security and Privacy Checks

The website does not require user registration or collect passwords.

The following measures were considered:
- No passwords, API keys or private credentials are included.
- Personal contact information is not published.
- External links are checked before publication.
- Only appropriate public educational and project information is displayed.
- The website does not intentionally collect sensitive user data.

## 5. Known Limitations

- The website currently runs in a local development environment.
- Deployment and HTTPS verification are pending.
- Responsive layout at a 375px viewport width has not yet been independently verified.
- Cross-browser testing has not been completed.
- Independent user testing has not been completed.

## 6. Conclusion

The initial manual testing indicates that the main website functionality works as expected in Safari on macOS. Further testing is required before deployment, particularly responsive layout verification, external link checking and independent usability testing.