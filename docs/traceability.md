# Requirements traceability and test record

**Status:** test plan only. Results below are `Not run` until the check is actually performed. Add date, browser/device, evidence reference, defect and correction for each executed test. For the manual test, record the tester's consent and use no unnecessary personal data.

| Criterion | Requirement | Test | Result | Evidence / defect |
|---|---|---|---|---|
| AC-01 | FR-01, FR-02 | T01: inspect introduction and approved identity in EN/RU/KK | Not run | |
| AC-02 | FR-02, FR-03 | T02: compare education and subjects with student-confirmed source | Not run | |
| AC-03 | FR-05 | T03: open each project link and verify description / contribution | Not run | |
| AC-04 | FR-08, FR-09 | T04: switch all language pairs; inspect strings, title, meta description and `html[lang]` | Not run | |
| AC-05 | NFR-01 | T05: inspect at 360, 390, 768 and 1440 px; check horizontal overflow | Not run | |
| AC-06 | FR-07, NFR-04 | T06: inspect contact destination and search for private identifiers | Not run | |
| AC-07 | NFR-03 | T07: keyboard-only pass for skip link, selector and anchors; verify visible focus | Not run | |
| AC-08 | FR-04, FR-05, NFR-04 | T08: verify achievement/project claims against student-approved evidence | Not run | |
| — | FR-10 | T09: navigate every anchor and use back-to-top link | Not run | |
| — | NFR-03 | T10: check heading order, labels, contrast, reduced motion and screen-reader landmarks | Not run | |
| — | NFR-08 | T11: inspect in Chromium and a second browser | Not run | |
| — | NFR-06 | T12: inspect network requests, load behavior and missing assets on mobile connection | Not run | |
| — | NFR-05 | T13: confirm HTTPS, no secrets, no form input, graceful behavior if localStorage is disabled | Not run | |
| — | FR-08 | T14: manually test by another person in a language they know; record feedback and fixes | Not run | |
| — | FR-01..10 | T15: after deployment, repeat essential navigation, locale, asset and mobile checks at public HTTPS URL | Not run | |

## Defect log
| ID | Found in test | Description | Severity | Correction | Retest |
|---|---|---|---|---|---|
| — | — | No results recorded yet | — | — | — |

## Review record
Code review against requirements, security, accessibility and maintainability: pending. Record each finding, whether it was accepted, corrected or rejected, its reason, and evidence after a real review. Do not infer reviewer findings from this template.
