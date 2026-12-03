# Software Design

## 1. Design concept

The website is a modern personal portfolio for Mukhammad Baizakov.

The main design goals are:
- Clean and minimal visual style.
- Easy navigation.
- Responsive layout for desktop, tablet and mobile devices.
- Consistent design across all pages and languages.
- Clear presentation of education, skills and projects.

### Visual style

- Background: white or light grey.
- Main text: dark grey or black.
- Accent color: blue.
- Typography: modern sans-serif font.
- Layout: centered content with sufficient spacing.
- Cards: rounded corners and subtle borders.
- Buttons: simple design with clear hover states.

## 2. Sitemap and wireframes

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

### Desktop wireframe

The desktop layout consists of:
- Header with logo/name, navigation and language selector.
- Hero section with name, introduction and profile visual.
- About and Education sections.
- Skills section with skill cards.
- Projects section with project cards.
- Activities and Future Plans sections.
- Contact section.
- Footer with privacy link.

### Mobile wireframe

The mobile layout uses:
- Compact header.
- Collapsible navigation menu.
- Language selector accessible from the header.
- Single-column content.
- Stacked project and skill cards.
- Buttons large enough for touch interaction.
- Footer with simplified navigation.

## 3. UML diagrams

Editable Mermaid source files are stored in `docs/diagrams/`.

The diagrams include:
- `sitemap.mmd` — website structure and navigation.
- `use_case.mmd` — visitor interactions.
- `component.mmd` — main website components and their relationships.

These diagrams describe the planned design before implementation.

## 4. Architecture and page structure

The initial website will use a frontend-only architecture.

Main technologies planned:
- HTML for website structure.
- CSS for styling and responsive layout.
- JavaScript for navigation and interactive elements.

No backend or database is required for the initial portfolio.

The website is divided into reusable sections and interface components.

## 5. Navigation

The website uses section-based navigation.

Visitors can:
- Navigate to sections using the header menu.
- Return to the Home section.
- Open the GitHub profile through the Contact section.
- Access the Privacy section from the footer.

Navigation should work on both desktop and mobile devices.

## 6. Language switching

The website supports:
- Kazakh (KK)
- Russian (RU)
- English (EN)

A language selector is available in the header.

All navigation labels, headings, descriptions and interface messages must be translated.

JavaScript will manage language switching using a centralized translation object.

The selected language may be saved in localStorage so that it remains selected after refreshing the page.

## 7. Storage

The initial website does not require a server database.

The following approach will be used:
- Website content will be stored in the project source files.
- Translation text will be stored in JavaScript.
- The selected language may be stored in localStorage.
- No sensitive personal information will be stored locally or remotely.

## 8. Design decisions and trade-offs

| Decision | Reason | Trade-off |
|---|---|---|
| Single-page layout | Simple navigation and presentation | Longer page scrolling |
| Light visual theme | Readability and clean appearance | Less visual variety |
| Three languages | Accessibility for different visitors | More translation work |
| Frontend-only architecture | Simple deployment and maintenance | No dynamic backend features |
| Reusable cards and sections | Consistent visual design | Requires initial component planning |
| localStorage for language | Remembers visitor preference | Preference is stored only in the browser |

## 9. Reused components

The following reusable components are planned:

- Header: logo, navigation and language selector.
- Navigation menu: links to website sections.
- Section heading: consistent section titles.
- Skill card: displays a technical skill.
- Project card: displays project information and links.
- Language selector: changes the interface language.
- Footer: contact links and privacy navigation.
- Mobile menu: navigation for smaller screens.

## 10. Design validation

The design will be evaluated using the following criteria:

- All required sections are present.
- Navigation links lead to the correct sections.
- Language switching updates all visible interface text.
- Desktop and mobile layouts remain readable.
- No horizontal scrolling appears on a 375px-wide screen.
- Reusable components have a consistent appearance.
