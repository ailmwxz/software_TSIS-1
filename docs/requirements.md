# Requirements baseline and Agile plan

**Status:** prototype prepared using the profile information supplied by the student; instructor review and release evidence remain pending.

## Audience, goals and boundaries
**Audience:** classmates, instructors, internship or project collaborators, and other visitors interested in the student's learning path.
**Goals:** introduce the student; present education, selected subjects, interests, achievements, activities, projects and future direction; provide a privacy-conscious contact path; make the portfolio usable in Kazakh, Russian and English on desktop and mobile.
**Scope:** one static, accessible portfolio page; language switching; public, student-approved content; responsive presentation; documentation and traceable checks.
**Exclusions:** grades, documents, home address, personal phone, private photos, authentication, user accounts, analytics, server-side storage, or claims not verified by the student.
**Constraints:** InfinityFree hosting and a free InfinityFree subdomain; HTTPS after launch; no paid host or domain; individual authorship and an explainable AI-assisted workflow.

## Functional requirements
- **FR-01** Show a concise introduction and prominent language selector.
- **FR-02** Present KBTU, the student's actual major and previous high school.
- **FR-03** List only completed subjects the student confirms.
- **FR-04** Present interests, extracurricular activities and achievements using verified content.
- **FR-05** Present selected projects or skill evidence with safe links and truthful descriptions.
- **FR-06** State future study or career plans if the student chooses to share them.
- **FR-07** Provide a professional contact path only if the student approves a safe public destination; otherwise omit it.
- **FR-08** Allow visitors to switch between Kazakh, Russian and English on the main page.
- **FR-09** Keep the same section structure when language changes and remember the visitor's choice.
- **FR-10** Provide clear navigation to the main content sections and a return-to-top path.

## Non-functional requirements
- **NFR-01 Responsiveness:** content reflows without horizontal scrolling on narrow phone screens and remains readable on desktop.
- **NFR-02 Usability:** section labels and navigation make the student's information easy to scan.
- **NFR-03 Accessibility:** semantic landmarks, keyboard access, skip link, visible focus, descriptive labels, contrast-aware colors, reduced-motion support and meaningful alt text for non-decorative images.
- **NFR-04 Privacy:** publish only student-approved public information; do not collect visitor data.
- **NFR-05 Security:** static site, HTTPS hosting, no secrets, no authentication, no unvalidated user input or unnecessary scripts.
- **NFR-06 Performance:** avoid heavy frameworks and large media; check hosted assets and loading on a mobile connection.
- **NFR-07 Maintainability:** separate content, translation strings, behavior and styles; document structure and acceptance criteria.
- **NFR-08 Compatibility:** verify a current Chromium browser and at least one additional browser after deployment.
- **NFR-09 Language quality:** essential copy and metadata are complete and reviewed in all three languages.

## User stories and acceptance criteria
- **US-01** As a visitor, I want to understand who the student is. **AC-01:** Given any supported locale, when the home section loads, then it displays the approved name/alias and a concise introduction in that language.
- **US-02** As a visitor, I want to understand the student's education. **AC-02:** Given the education section, when I read it, then KBTU, the confirmed major, previous school and completed subjects appear accurately.
- **US-03** As a visitor, I want to explore projects. **AC-03:** Given a listed project, when I follow its link, then it opens the intended public destination and its description states the student's actual contribution.
- **US-04** As a visitor, I want to change language. **AC-04:** Given the page in any locale, when I select another locale, then essential copy, controls, metadata and document language update and the page structure stays consistent.
- **US-05** As a phone visitor, I want to read and navigate the site. **AC-05:** Given a 360 px-wide viewport, when I scroll and use navigation, then text and controls remain readable without horizontal scrolling.
- **US-06** As a privacy-conscious student, I want contact without oversharing. **AC-06:** Given the contact section, when I inspect the page, then it shows only a student-approved public profile or professional address and no private identifier.
- **US-07** As a keyboard user, I want to reach content and controls. **AC-07:** Given the page, when I navigate by keyboard, then the skip link, language selector and section links are reachable and focus is visible.
- **US-08** As a visitor, I want confidence that claims are credible. **AC-08:** Given any achievement or credential, when it is published, then it is verified by the student and has evidence or is omitted.

## Prioritized backlog and iterations
| Priority | Item | Iteration | Status |
|---|---|---|---|
| P0 | Confirm public content, language preference, requirements and risks | 1 | Core profile supplied; student and instructor review pending |
| P0 | Build semantic responsive page and three language dictionaries | 1 | Prototype prepared |
| P1 | Review sitemap, wireframes, architecture and diagrams | 1 | Draft prepared; checkpoint 02 pending |
| P1 | Review supplied facts and translations | 2 | Student and fluent-speaker review pending |
| P1 | Run mapped checks, fix defects and obtain one other person's manual test | 2 | Not run / pending |
| P0 | Create InfinityFree account/subdomain, deploy over HTTPS and verify | 2 | Student action pending |
| P1 | Archive release and record URL, commit, screenshots and limitations | 2 | Pending deployment |
| P1 | Complete report, AI-use evidence and 400–600 word reflection | 2 | Report prepared; six complete AI records and personal reflection remain incomplete |

## Supervision checkpoints
Record instructor feedback and resulting changes after each review. Checkpoints 01–05 are not yet evidenced in this draft.
