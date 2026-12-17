# Source QA — kashf-al-ghumma (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 117 |
| blocks | 23417 |
| source → extracted chars | 2,423,638 → 2,458,277 (0.0% lost) |
| print page markers | 2667 |
| footnote refs / bodies | 8989 / 8989 |

## Blocking (0)

- none

## Warnings (5)

- duplicate chapter title x2: فهرس الموضوعات
- duplicate chapter title x4: تعريف مرکز
- 1066 paragraph(s) shorter than 12 chars — check for fragments
- 2 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست کشف الغمة; تعريف مرکز; تعريف مرکز

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
