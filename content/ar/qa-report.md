# Source QA — kashf-al-ghumma (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 123 |
| blocks | 28476 |
| source → extracted chars | 3,669,898 → 3,670,886 (-0.027% lost) |
| print page markers | 2651 |
| footnote refs / bodies | 9354 / 8989 |

## Blocking (0)

- none

## Warnings (7)

- duplicate chapter title x26: اشارة
- duplicate chapter title x2: فهرس الموضوعات
- duplicate chapter title x4: تعريف مرکز
- 1177 paragraph(s) shorter than 12 chars — check for fragments
- 4 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست کشف الغمة; تعريف مرکز; تعريف مرکز
- 365 footnote reference(s) with no body (first: ch-006: ['2'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
