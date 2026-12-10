# Example: real entries from Expense-Book

The real decision log has no ID numbers. A row is found by its date (or
session) and its title, so that is how each entry below is labelled. The
wording is condensed; the source line says where the full entry lives.

## Milestone 5d · Foreign keys are switched on outside a transaction
- **Status:** Settled. Recorded as a lesson in the roadmap and the triggers,
  not as a row in the decision log.
- **Decision:** Run `PRAGMA foreign_keys = ON` for each connection, outside
  any transaction.
- **Why:** SQLite ships with enforcement switched off, so a `REFERENCES`
  clause can sit in the schema doing nothing. The pragma is per connection,
  and inside a transaction it is a silent no-op. Enforcement was verified on
  the Pixel 8 emulator at Session 13.
- **Source:** `roadmap/Milestone.md` § Categories and foreign keys (5d);
  `records/triggers.md` 5d; `session10.md` PART 9; `session13.md`.

## Session 14 (5i) · Deleting a category moves its expenses first
- **Status:** Settled at 5i, with a revisit condition: bulk deletes of huge
  categories become routine.
- **Decision:** In one transaction, `UPDATE` the category's expenses to
  `uncategorised`, then `DELETE` the category.
- **Why:** The foreign key has no `ON DELETE` clause, so `NO ACTION` applies
  and the order is load-bearing. A probe ran the wrong order on purpose, and
  the foreign key rejected it [V]. Changing the clause instead would have
  meant rebuilding the `expenses` table.
- **Measured:** 982 ms to move 20,001 rows, committed (Pixel 8 emulator).
- **Source:** `session14.md` PART 6, row 1; `session10.md` (ON DELETE
  policy); `session16.md` PART 3.

## Session 16 · Count child ids in a LEFT JOIN breakdown
- **Status:** Recorded practice; no decision row found. The breakdown was
  built in Session 11, whose file is not in the project.
- **Decision:** `readCategoryBreakdown` uses a `LEFT JOIN` and `COUNT(e.id)`.
- **Why:** A plain `GROUP BY` over expenses drops a category with no rows; the
  `LEFT JOIN` keeps it. With a `LEFT JOIN`, `COUNT(*)` would count that
  category's empty joined row as 1, while `COUNT(e.id)` counts it as 0. (That
  last point is standard SQL, not written out in the project's files.)
- **Source:** `session16.md` PART 2.

## 2026-09-05 · Index shape for the filtered list
- **Status:** Open. Revisit when inserts become bulk and frequent.
- **Decision:** A composite index, `(category_id, created_at DESC, id DESC)`,
  over a single-column `(category_id)` one.
- **Why:** Worst filtered read on the Pixel 8 emulator: 76 ms with no category
  index, 40 ms with `(category_id)`, 13 ms with the composite. The narrower
  index wins on a category with no rows (1 ms against 3 ms), but a person
  feels their slowest tap, not their average.
- **Source:** `records/decisions.md`, Open table; `session12.md` PART 5 and
  its timing tables.

## Session 10 · Raw SQL on the phone until Milestone 11
- **Status:** Open. Revisit at Milestone 11, the op-sqlite rebuild.
- **Decision:** The phone's database layer stays raw SQL, behind one file,
  `db/index.ts` (at Session 13 it exported `all`, `run` and `tx`). Nothing
  above that file imports the SQLite driver.
- **Why:** Drizzle on the phone would mean paying a migration-baseline cost,
  and the driver is replaced at Milestone 11 anyway. Keeping it behind one
  file makes that swap a one-file change.
- **Source:** `records/decisions.md`, Open table (Session 10 · Local ORM);
  `session3.md`; `session7.md`; `session13.md`.
