# Software design

## Sitemap
```text
Home (#home)
├── About (#about)
├── Education (#education)
├── Selected work (#work)
├── Interests and optional future plans (#interests)
└── Contact and privacy note (#contact)
```

## Low-fidelity wireframes

**Desktop (approx. 1440 px):**
```text
┌ mark ───── About Education Work Interests ───── language Contact ┐
│ introduction, name, short lead │ abstract CSS illustration        │
│ primary and secondary actions  │ country / portfolio / scroll cue  │
├───────────────────────────────────────────────────────────────────┤
│ section number │ heading             │ concise explanatory copy   │
├───────────────────────────────────────────────────────────────────┤
│ education timeline and confirmed programme / school               │
├───────────────────────────────────────────────────────────────────┤
│ reported award card + creative interests                           │
├───────────────────────────────────────────────────────────────────┤
│ interests and optional future direction                             │
├───────────────────────────────────────────────────────────────────┤
│ contact status and privacy statement                                │
└───────────────────────────────────────────────────────────────────┘
```

**Mobile (approx. 390 px):**
```text
┌ mark ───────────────────────────── language Contact ┐
│ eyebrow                                             │
│ Hello, I'm                                          │
│ Name                                                │
│ short lead                                          │
│ action links                                        │
│ illustration                                        │
│ location / scroll cue                               │
├─────────────────────────────────────────────────────┤
│ section heading                                     │
│ full-width text                                     │
├─────────────────────────────────────────────────────┤
│ timeline (status | education item)                  │
├─────────────────────────────────────────────────────┤
│ reported award card                                 │
│ creative interests card                            │
├─────────────────────────────────────────────────────┤
│ interests, future, contact and privacy              │
└─────────────────────────────────────────────────────┘
```

## Architecture and storage
The release is a static client-side website. `index.html` defines semantic sections, `styles.css` handles presentation and responsive breakpoints, `app.js` handles locale selection and metadata, and `content.js` holds the student's personal data. The browser reads static files from the host. There is no server-side data store, account, form submission, analytics or visitor tracking. Language choice is stored in local storage on the visitor's device; if storage is unavailable, the page still starts in the browser's default language.

## Language switching
The selector is available in the sticky site header. Choosing EN, RU or ҚАЗ updates translated strings, the document `lang` attribute, page title and description, and personal fields. The current page is a single-page portfolio, so section context remains in place. The visitor's selection is remembered locally.

## Design decisions and trade-offs
1. **Static site instead of a server-backed app.** This reduces attack surface, hosting complexity and data collection. Trade-off: there is no authenticated private area, dynamic form, or server-side content management.
2. **One-page section navigation.** This keeps the portfolio quick to browse and keeps language switching in one persistent header. Trade-off: the page is longer, and very large future content may need separate pages.
3. **CSS illustration instead of personal photography.** This avoids image consent and licensing questions while keeping a distinctive visual identity. Trade-off: it is decorative and does not communicate the student's actual appearance.
4. **Local storage for language preference.** It improves continuity without an account or server. Trade-off: the choice is device-specific and can be cleared by the visitor.

## Component diagram (Mermaid)
```mermaid
flowchart LR
  Visitor[Visitor] --> HTML[index.html: semantic sections]
  HTML --> CSS[styles.css: responsive layout]
  HTML --> JS[app.js: locale and UI behavior]
  JS --> Dict[Translation dictionaries]
  JS --> Data[content.js: approved profile data]
  JS --> Store[(Browser localStorage: locale only)]
  HTML --> Host[InfinityFree static hosting over HTTPS]
```

## Use-case diagram (PlantUML)
```plantuml
@startuml
left to right direction
actor Visitor
rectangle "Personal Portfolio" {
  usecase "Read introduction" as U1
  usecase "Browse education and work" as U2
  usecase "Switch language" as U3
  usecase "Read contact privacy note" as U4
  usecase "Navigate by keyboard" as U5
}
Visitor --> U1
Visitor --> U2
Visitor --> U3
Visitor --> U4
Visitor --> U5
@enduml
```

## Reuse and licensing
The illustration and layout are original CSS/HTML in this project. Google Fonts (Manrope, DM Mono, Playfair Display) are loaded from Google Fonts under their respective open font licenses; replace with system fonts or document local copies before deployment if third-party requests are not desired. No photos, icons, component libraries or copied site code are included.
