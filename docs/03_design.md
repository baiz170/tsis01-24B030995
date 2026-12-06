# Software Design

## 1. Design Concept

The website is a modern personal portfolio for Mukhammad Baizakov.

The main design goals are:
- Clean and modern visual style.
- Easy navigation.
- Responsive layout for desktop, tablet and mobile devices.
- Consistent design across all supported languages.
- Clear presentation of education, skills and projects.

### Visual Style

- Background: dark navy.
- Main text: white and light grey.
- Accent colors: cyan and blue.
- Typography: modern sans-serif fonts.
- Layout: centered content with consistent spacing.
- Cards: dark surfaces with subtle borders.
- Buttons: clear visual states and hover effects.

## 2. Sitemap and Wireframes

### Sitemap

The website uses a single-page portfolio structure with the following sections:

1. Home
2. About
3. Education
4. Subjects
5. Skills
6. Projects
7. Activities
8. Future Plans
9. Contact
10. Privacy

The navigation menu allows visitors to move between sections using links.

### Desktop Layout

The desktop layout consists of:
- Header with the author's name, navigation and language selector.
- Hero section with the author's introduction.
- About and Education sections.
- Skills section with skill cards.
- Projects section with project cards.
- Activities and Future Plans sections.
- Contact section.
- Footer with privacy information.

### Mobile Layout

The mobile layout uses:
- Compact header.
- Collapsible navigation menu.
- Language selector accessible from the header.
- Adapted content grids.
- Stacked cards where necessary.
- Touch-friendly navigation controls.
- Simplified footer layout.

## 3. UML Diagrams

Editable Mermaid source files are stored in `docs/diagrams/`.

The diagrams include:
- `sitemap.mmd` — website structure and navigation.
- `use_case.mmd` — visitor interactions.
- `component.mmd` — main website components and their relationships.

## 4. Architecture

The website uses a frontend-only architecture.

Technologies:
- HTML for website structure.
- CSS for styling and responsive layout.
- JavaScript for navigation, language switching and interactive elements.

There is no backend, database or authentication system.

The website is organized into reusable sections and interface components.

## 5. Navigation

The website uses section-based navigation.

Visitors can:
- Navigate to sections using the header menu.
- Return to the Home section.
- Open external project and GitHub links.
- Access privacy information through the footer.

Navigation is designed to work on desktop and mobile devices.

## 6. Language Switching

The website supports:
- Kazakh (KK)
- Russian (RU)
- English (EN)

A language selector is available in the header.

JavaScript manages translations through a centralized translation object. The selected language is saved in localStorage so that the preference can persist after a page reload.

## 7. Storage

The website does not require a server database.

- Website content is stored in the project source files.
- Translation text is stored in JavaScript.
- The selected language preference is stored in the browser using localStorage.
- No authentication credentials or sensitive data are required.

## 8. Design Decisions and Trade-offs

| Decision | Reason | Trade-off |
|---|---|---|
| Single-page layout | Simple navigation and presentation | Longer page scrolling |
| Dark navy and cyan theme | Consistent modern visual identity | Requires careful contrast management |
| Three languages | Supports visitors with different language preferences | More translation work |
| Frontend-only architecture | Simple deployment and maintenance | No dynamic backend features |
| Reusable cards and sections | Consistent visual design | Requires initial component planning |
| localStorage for language | Remembers visitor preference | Preference is stored only in the browser |

## 9. Reusable Components

The website includes:
- Header with navigation and language selector.
- Mobile navigation menu.
- Section headings.
- Skill cards.
- Project cards.
- Language selector.
- Footer with contact and privacy links.

## 10. Design Validation

The design is evaluated using the following criteria:

- All required sections are present.
- Navigation links lead to the correct sections.
- Language switching updates visible interface text.
- Desktop and mobile layouts remain readable.
- No horizontal scrolling appears at a 375px viewport width.
- Cards and sections use consistent visual styling.
