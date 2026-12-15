# Source QA — misbah-al-mutahajjad (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 29 |
| blocks | 7354 |
| source → extracted chars | 1,558,395 → 1,558,396 (0.0% lost) |
| print page markers | 926 |
| footnote refs / bodies | 3167 / 3161 |

## Blocking (0)

- none

## Warnings (5)

- 249 paragraph(s) shorter than 12 chars — check for fragments
- 3 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز
- 10 footnote reference(s) with no body (first: ch-006: ['10', '11', '12', '13'])
- 7 orphan footnote body(ies) (first: ch-006: ['3', '4'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
