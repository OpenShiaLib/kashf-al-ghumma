# Source QA — kashf-al-ghumma (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 117 |
| blocks | 16722 |
| source → extracted chars | 3,607,244 → 3,670,585 (0.0% lost) |
| print page markers | 2667 |
| footnote refs / bodies | 9120 / 8715 |

## Blocking (0)

- none

## Warnings (6)

- duplicate chapter title x2: فهرس الموضوعات
- duplicate chapter title x4: تعريف مرکز
- 542 paragraph(s) shorter than 12 chars — check for fragments
- 3 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست کشف الغمة; تعريف مرکز; تعريف مرکز
- 330 footnote reference(s) with no body (first: ch-004: ['3'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
