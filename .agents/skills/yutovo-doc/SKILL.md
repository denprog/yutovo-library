---
name: yutovo-doc
description: Create, edit, translate and validate Yutovo `.yut` documents (help articles, calculators) in the yutovo-library repository. Use whenever the task involves creating a new document or calculator, editing paragraphs/formulas/navigation links inside a .yut or .yut.in file, adding a document to a .order file, or translating documents between library languages (ru/en/es/pt_BR/de/fr/it) — even if the user just says "add an article", "add a calculator" or "fix the links".
---

# Yutovo document authoring

This skill produces `.yut` files — strict JSON documents for the Yutovo editor.
The editor and desktop app are strict: deviations usually cause `document not parsed`
or a crash. When in doubt, copy from an existing document rather than inventing.

The format schema (top-level fields, element type table, translation rules) lives in
`AGENTS.md` at the repo root and is always in context. This skill adds the
construction knowledge: templates, verbatim examples, procedures.

## Workflow

1. **Decide the document type** (see "Document types" below) and pick a template
   document of the same type from the same language tree.
2. **Copy the boilerplate** from the template: `config`, `string_formats`,
   `paragraph_formats`. Generate a fresh `file_guid` (the only UUID that must be
   unique per file — `string_formats` UUIDs are document-local and may be copied
   verbatim). Set `config.language` to match the target folder
   (ru=2, en=1, es=3, pt_BR=4, de=5, fr=6, it=7).
3. **Write the body** following the conventions in "Conventions" below.
   For formulas, code blocks and equations, read `references/document-format.md`.
4. **Add navigation links** if this is a help article, and update the section's
   `.order` file and the neighbors' links. Read `references/navigation.md`.
5. **Renumber element ids** from the root after the tree is final
   (see "Element ids" below). Set `caret` to `{"id": "0,0,0,0"}` and
   `selection` to `[]`.
6. **Validate** (see "Validation").

## Document types

| Type | Template (ru) | Notes |
|------|---------------|-------|
| Help article | `library/ru/Справка/Ютово.yut` (minimal), `library/ru/Справка/Начало работы/Блок калькулятора.yut` (typical, with formulas and images) | Ends with navigation links; participates in the help navigation chain |
| Calculator | `library/ru/Калькуляторы/Электротехника/Однофазный ток/Частота генератора.yut` | Intro paragraph + one or more code blocks with assignments/equations; **no navigation links** |
| First page | `library/ru/Другое/Первая страница.yut.in` | `.yut.in` (web/library variants merged); edit carefully, keep `#ifdef` blocks intact |

Language policy: new documents are created in `ru/` first; translations into
`en/`, `es/`, `pt_BR/`, `de/`, `fr/`, `it/` are separate tasks (follow the
Translation Rules in `AGENTS.md` and "Locale-dependent formulas and units"
below).

Finance calculators are **pairs of documents** (name-for-name, own `file_guid`
each):
- `library/ru/Финансы/<sub>/<Name>.yut` — the source article: description +
  formulas (e.g. `library/ru/Финансы/Вклады/Простой процент.yut`).
- `library/ru/Калькуляторы/Финансы/<sub>/<Name>.yut` — a thin calculator that
  includes the article via
  `config.include_documents: [{ "file_name": "/Финансы/<sub>/<Name>.yut" }]`
  (path is absolute from the language tree root) and adds its own interactive
  code block (e.g. `library/ru/Калькуляторы/Финансы/Вклады/Простой процент.yut`).

Because the included article's paragraphs are prepended, the stub's own
paragraph ids start at the article's paragraph count (see "Element ids").
When adding a new finance calculator, create both documents.

## Conventions

These come from how every existing document is built; follow them for new ones.

### Math notation (hard rules)

The editor has a fixed notation set. Documents must not invent alternatives:

- **Every solved block gets `code_id: 1`** — one document, one calculation
  space. Never isolate blocks with fresh ids; a name conflict between
  examples is resolved by renaming variables (see the `code_id` section in
  `references/document-format.md` for the verified solver semantics — in
  particular, an assigned `x` breaks derivative fractions `d(…)/dx` below,
  while `LIMIT` and cross-block reassignments are safe).

- **Variable names must not collide with unit names.** The calculator
  registers units as reserved identifiers
  (`yutovo-calculator/src/parser.h`, tables `si_units`/`other_units`/
  `russian_units`/`us_units`); the single letters `a` (ар), `l` (литр),
  `g` (грамм), `m` (метр), `s` (секунда), `A` (ампер), `K` (кельвин),
  `S` (сименс), `V`, `F`, `H`, `T`, `W`, `C`, `J`, `N` are taken — in any
  app locale (the English unit set stays active even for Russian
  documents). An assignment to such a name is silently rejected: its
  references report «Неизвестный идентификатор», and calls on it like
  `normalize(a)` report «Некорректная операция» (verified 30 Nov 2026:
  `a/l/m/s` fail identically, `b/v/av` work). Use non-unit names —
  `av`, `b`, `v`, `x`, `vec`, …

- **Derivative = Leibniz fraction.** Write derivatives as the `d/dx` fraction
  (`DIVISION` with `d` tokens, higher order `d²/dx²` — see
  `references/document-format.md`). Do **not** use the `derivative(...)` function
  call in documents when the fraction exists, and do **not** use prime/stroke
  notation (`f'`, `y'`, `U+2032`) anywhere — the app has no such notation.
- **Limits = native `LIMIT` element (type 62).** Display limits use the
  `LIMIT` element — the big `lim` with a `variable → value` condition row
  underneath — exactly as `Справка/Вычисления/Пределы.yut` does (the shipped
  help corpus uses type 62 in every language). Do **not** fake it with `lim` +
  `SUBSCRIPT`, and never write a limit inline in prose (`lim_{x→2} x² = 4`) —
  put it in a `TEXT_BLOCK`. In *solved* equations build the left row as
  `[LIMIT element, body…]`: the `CODE_ROW` serializer emits the
  `limit(body, var, value)` call itself; a one-sided limit is a trailing
  `POWER` with exponent `+`/`-` in the value row (serialized as the 4th
  argument). Compatibility: desktop builds before Nov 2026 do not parse
  type 62 — the library has already crossed that line (help files ship it),
  so new documents target the newer builds; do not "fix" a type 62 document
  back to lim+subscript.
- **Comparisons = native comparison elements (types 67–72).** An `=`, `>`, `<`,
  `⩾`, `⩽`, `≠` between two operands is a comparison element with children
  `[CODE_ROW left, SHAPE, CODE_ROW right]` (like `EQUATION`, but no
  `result_type` and no `symbol` field) — see `references/document-format.md`.
  Never leave comparison operators inside `CODE_STRING`s (`"if(x>0,…)"`): the
  calculator parses a comparison only in parentheses, and the element
  serializer is what parenthesizes it (`x>0` → `(x>0)`, `x=5` → `(x==5)`,
  `x≠2` → `(x<>2)`); a string operator reaches the solver unparenthesized and
  is a syntax error. Display signs: `= < > ⩾ ⩽ ≠` (U+2A7E/U+2A7D for the
  or-equal signs — FreeMono has them); in prose (Arial) write `≤ ≥ ≠`
  instead, Arial lacks U+2A7D/U+2A7E.
- **Module / absolute value = native module brackets (types 73–74).** The
  absolute value of a number, the modulus of a complex number, the norm of
  a vector and the determinant of a matrix *named by a symbol* (`|A|`,
  `|A−λE|`) are written with the `OPEN_MODULE_BRACKET`/`CLOSE_MODULE_BRACKET`
  elements — round-bracket layout with `"symbol": "|"` (see
  `references/document-format.md`). Never call `abs()` or `norm()` in a
  formula — that is the legacy spelling the bars replace — and never put
  `|` inside a `CODE_STRING`: the bar is an element like every other
  bracket. A literal written-out matrix keeps the `DETERMINANT` element
  (61); only matrices denoted by a symbol take the bars. Ordinary functions
  (`sin`, `dot`, `cross`, `normalize`, …) keep round brackets.
- **Function arguments are always bracketed.** A call is written as the
  identifier followed by the native round bracket elements (19/20) with the
  argument inside: `sin(x)`, `dot(a, b)`. Never write a function with a bare
  unbracketed argument (`sin x`) — the calculator's grammar accepts
  arguments only in brackets, so the bare form is a syntax error (and in
  display it is notation the app cannot round-trip).
- **Roots = native radical elements (types 16/17).** The square root is the
  `SQUARE_ROOT` element — `[SHAPE, CODE_ROW radicand]` — and the n-th root
  is `NTH_ROOT` (`[CODE_ROW degree, SHAPE, CODE_ROW radicand]`); see
  `references/document-format.md`. The elements serialize to `sqrt(…)` /
  `root(…)` themselves, so never spell the call as a `CODE_STRING "sqrt"` +
  brackets — in solved equations **and in display `TEXT_BLOCK`s** alike.
  The `√` character is equally forbidden in prose: a sentence that needs a
  root formula is restructured — prose announces → `TEXT_BLOCK` with the
  native element → prose continues (or the formula is phrased in words,
  «корень из 13», when a block would be overkill).
- **Vectors and matrices are declared in round brackets.** Since 26 Nov 2026
  the calculator parses vector literals as `(1, 2, 3)` — `OPEN_ROUND_BRACKET`
  (19) + operands with `COMMA` (38) + `CLOSE_ROUND_BRACKET` (20) — and matrix
  literals as `((1, 2), (3, 4))` or the native `MATRIX` element (60), which
  serializes to that form itself. Square-bracket elements (40/41) are **not**
  vector syntax anymore; they remain valid only for *real arrays*
  (`Array<Real>`, result type 6 — see `Справка/Вычисления/Массивы.yut`).
  Vector/matrix equations use `result_type` 10–12; the norm of a vector and
  the determinant of a symbol-named matrix are module bars `|a|`, `|A|`
  (types 73–74), never `norm()`/`abs()`/`det()` bars spelled as calls. The
  `VECTOR` element (66) is **not** a vector constructor — it is the
  decorative arrow-over-row notation (a⃗) that serializes to its row
  content; never wrap a literal in it, the bracket row is the literal
  itself. Vector result types: `normalize` and most vector arithmetic
  produce irrational **real** vectors — `result_type` 11
  (`VECTOR_RATIONAL`) then fails with «Некорректная операция» (verified
  30 Nov 2026); use 10 (`VECTOR_REAL`) or 5 (`AUTO`), reserve 11 for
  exactly rational results. **`results_order` (auto-result pick order) is
  section-dependent**: only Векторы-chapter documents (all locales) list
  vector types (10–12) before symbolic (7–9) —
  `[1, 2, 3, 4, 6, 10, 11, 12, 7, 8, 9]`, otherwise vector/matrix AUTO
  expressions resolve to a symbolic result; every other document keeps
  vector types last — `[1, 2, 3, 4, 6, 7, 8, 9, 10, 11, 12]`. The order
  applies in `config.auto_result` and in
  every inline `AUTO_RESULT` copy alike. Prose
  follows the same spelling: «вектор (3, 4)», «матрица ((1, 2), (3, 4))»;
  the semicolon form `(a₁; a₂)` is geometric coordinate notation, not
  calculator input. When a vector is output to a string, its values are
  enumerated comma-separated as well: `Vector::ToString()` /
  `Vector::ToStdString()` (`yutovo-calculator/src/vector.h`) produce
  `(3,4,5)` — round brackets around, a comma between the values, never a
  semicolon.
- **Formulas are native end-to-end.** Inside code blocks every bracket,
  comma, `+`, `-`, multiplication, assignment and comparison is an element;
  `CODE_STRING`s carry **only identifiers and numbers** (a call is `["if",
  "(", …]`, a product `[a, MULTIPLY, b]` — MULTIPLY's symbol is `·` U+00B7
  and it serializes to the solver as `·`). A negative literal is `[MINUS,
  "5"]`, never `"-5"`. Whole-formula strings like `"for(i=1,i<=5,…)"` are the
  legacy form — do not write them in new documents (see
  `Справка/Вычисления/Управляющие конструкции/` for the fully native
  pattern and `references/document-format.md` for the split rules).
- **`CODE_PARAGRAPH` always contains a `CODE_ROW`.** The formula (equation,
  assignment, plain row) sits *inside* a `CODE_ROW` (7), never directly in
  the `CODE_PARAGRAPH` (6): the chain is `6 → 7 → 18/27/…`, one row per code
  paragraph. A bare formula under (6) loads without errors but is broken at
  runtime. Most severe: a bare **assignment** is silently never sent to the
  solver — `Assignment::IsPartOfFormula()`
  (`yutovo-editor/src/formulas/assignment.cpp`) requires the
  parent-`CODE_ROW`-inside-`CODE_PARAGRAPH` chain for a standalone
  statement, so `6 → 27` is classified as part of a formula and skipped:
  its variable is never registered, every reference in the block reports
  «Неизвестный идентификатор», while identifier-free equations of the same
  block still compute, masking the cause (verified 30 Nov 2026 on
  `Векторы.yut`: `6 → 27` never computes, adding only the `7` wrapper makes
  the identical block compute). Two further defects of the same shape: the
  code paragraph then has no row context, the current format inside the
  block resolves to Arial (the outer «Основной текст»), so anything typed
  there — including a newly entered formula — comes out Arial; and deleting
  the «=» of such an equation splits the content across paragraphs instead
  of collapsing the row. Canonical shape:

  ```json
  { "type": 6, "format_name": "Код", "format_alignment": 0,
    "elements": [ { "type": 7, "elements": [ { "type": 18, … } ] } ] }
  ```

  Verify in existing documents before shipping: every child of a type-6
  element must be a type-7 row.
- **Everything inside a code block is FreeMono.** `CODE_STRING`s under a
  `CODE_BLOCK` reference a FreeMono string format — normally FreeMono 14
  (the default of the «Код» paragraph format); `MATRIX`/`DETERMINANT` cells
  use the smaller FreeMono 12 with `level: 2` (the style the editor itself
  writes). An Arial `format_id` anywhere inside code is a defect: the wrong
  font shows around the formulas and leaks into newly typed input.
- **Subscripts in formulas are `SUBSCRIPT` elements** (type 28), never
  `x_0`-style strings with underscores inside `CODE_STRING`s.
- **Prose super/subscripts are character formats, not elements and not
  Unicode chars.** The «Верхний индекс»/«Нижний индекс» toolbar buttons
  create a *string format* with `superscript: true` / `subscript: true`
  (`Document::SetSuperscript` → a format differing from the body format only
  in that flag) — the only correct way to raise/lower text in prose. Never
  use Unicode super/subscript characters (`⁻⁶`, `ⁿ`, `₀`) — the font lacks
  most of them and they render as boxes (plain `²`/`³` do exist but are
  converted too, for consistency). A prose index is a base STRING + a
  subscript-format STRING (`a` + `n`), never `a_n`. A `POWER` element must
  not be placed inside a text `ROW` — the release build segfaults on it.
- **Compound math lives in `TEXT_BLOCK`s, not in prose.** A compound
  fraction (`(x²−9)/(x−3)`), a function definition carrying a fraction or an
  exponent (`f(x) = …`, `s(t) = …`, `a_(n+1) = …`), and any inline limit
  expression are written as: prose announces → `TEXT_BLOCK` with native
  elements → prose continues («Функция» → block → «в точке 3 не
  определена…»). Simple mentions (`x → 0`, `1/2`, `x²` as a format run) may
  stay in prose; when a definition block already exists above, prose refers
  to it («первая последовательность») instead of repeating the formula.
- **No empty or padded `CODE_STRING`s**: a `CODE_STRING` must contain visible
  content; never emit `" "`, `""`, `" = "`, `"k = "` (leading/trailing spaces).
  Put equalities into `TEXT_EQUATION`/`TEXT_ASSIGNMENT` instead of hand-made
  `=` strings.
- **Minimal brackets**: fraction operands and power exponents never need
  grouping brackets — the fraction bar and the superscript slot group visually.
  A hand-authoring parser must drop redundant parentheses: `(x^2+1)/(x-2)` is a
  `DIVISION` with plain rows, `e^(sin(2*x))` a `POWER` whose exponent row is
  `sin(2·x)` (built natively: `"sin"`, `(`, `"2"`, `·`, `"x"`, `)`). Keep
  brackets only where precedence truly requires them (a sum inside a product,
  a sum as power base).
- **Formula blocks stay formulas**: prose annotations («при любом n») belong in
  body paragraphs, not in code strings.

### Locale-dependent formulas and units (translations)

Translating a document is not prose-only: the calculator registers different
identifiers per `config.language` (`yutovo-calculator/src/parser.h` — the
`si_units`/`other_units`/`russian_units`/`us_units` maps; `parser.cpp` —
angle identifiers; `giac_utils.cpp` — symbolic output renaming). A Cyrillic
unit or the wrong log spelling left in a translation is an unknown identifier
or wrong rendering in the target build, not a style slip. Beyond the
Translation Rules in `AGENTS.md`:

- **Units are localized.** Russian documents write units in Cyrillic
  (`5 км`, `12 В`, `20 Ом`); every other language uses the Latin symbols —
  the same Latin set for en/es/pt_BR/de/fr/it (only the time words differ,
  see below). The unit stays a separate `CODE_STRING` with
  `can_merge: false` after the number. Common mapping (ru → all others):

  | Quantity | ru → others |
  |----------|-------------|
  | Length | м→m, км→km, см→cm, мм→mm, дм→dm, нм→nm, мкм→mcm |
  | Time (symbol) | с→s, мс→ms, мкс→mcs, нс→ns, пс→ps |
  | Mass | г→g, мг→mg, мкг→mcg, кг→kg, тонна→ton |
  | Current | А→A, мА→mA, кА→kA, МА→MA, мкА→mcA |
  | Frequency | Гц→Hz, кГц→kHz, МГц→MHz, ГГц→GHz |
  | Force / Energy / Power | Н→N, Дж→J, Вт→W (+ к→k, М→M, м→m, мк→mc) |
  | Pressure / Light | Па→Pa, Кд→cd, лм→lm, лк→lx |
  | Charge / Voltage | Кл→C, В→V (пВ→pV, нВ→nV, мкВ→mcV, мВ→mV, кВ→kV, МВ→MV) |
  | Resistance | Ом→Ohm (мкОм→mcOhm, мОм→mOhm, кОм→kOhm, МОм→MOhm) |
  | Capacitance | Ф→F (пФ→pF, нФ→nF, мкФ→mcF, мФ→mF) |
  | Magnetic | Вб→Wb, Тл→T, Гн→H (пГн→pH, нГн→nH, мкГн→mcH, мГн→mH) |
  | Conductance / Radiation | См→S, Гр→Gy |
  | Other | К→K, моль→mol, ср→sr, бит→bit, байт→byte, кбайт→kbyte, л→l, мл→ml, дл→dl, дал→dal, гл→hl, ар→a, га→ha, анг→ang |

  Prefixes: п→p, н→n, **мк→mc** (never `µ` or `u`: мкм→mcm, мкс→mcs,
  мкФ→mcF), м→m, к→k, М→M, Г→G.

- **Time units are words and differ per language** (the one Latin-set
  exception):

  | | minute | hour | day | week | year |
  |---|---|---|---|---|---|
  | ru | мин | час | сутки | неделя | год |
  | en | min | hour | day | week | year |
  | es | min | hora | día | semana | año |
  | pt_BR | min | hora | dia | semana | ano |
  | de | min | stunde | tag | woche | jahr |
  | fr | min | heure | jour | semaine | an |
  | it | min | ora | giorno | settimana | anno |

- **Angle units**: ru `рад` / `град`, all others `rad` / `deg` (and `grad`);
  the degree sign `°` and the arc minute/second `'` / `''` are
  locale-independent.
- **Natural logarithm: `ln(…)` in Russian, `log(…)` in every other
  language.** This mirrors what the solver itself prints for symbolic
  results (non-Russian output renames `ln(` → `log(`, `giac_utils.cpp`).
  The logarithm **with a base** is `log(a, x)` — display: `log` with a
  subscript base — in *all* languages; only the natural log changes name.
  (`lg` for the decimal log exists in numeric contexts only and is unused
  in the corpus.)
- **Trigonometric short forms are Russian-only.** Russian documents write
  `tg`, `ctg`, `sh`, `ch`, `th`, `cth`, `arctg`, `arcctg`, `cosec`; every
  other language uses the international spellings — `tan`, `cot`, `sinh`,
  `cosh`, `tanh`, `coth`, `arctan`, `arccot`, `csc` (`sec` is `sec`
  everywhere). Convert them when translating, like units. Both spellings
  parse in every locale, so this is a notation convention, not a parser
  constraint — and unlike `ln`/`log` and `j`/`i` the solver does *not*
  rename trig functions per locale, the documents carry the convention.
  (Inverse hyperbolic forms are unused in the corpus and unevenly
  registered — `arsh`/`arsinh` in numeric contexts vs `asinh` in symbolic —
  check `parser.cpp` before writing any.)
- **Imaginary unit**: `j` in ru, `i` elsewhere — also what the editor
  inserts into symbolic results based on `config.language`
  (`formulas/result.cpp`).
- **Identity matrix: `E` in Russian texts, `I` in every other language** — in
  prose, in display `TEXT_BLOCK` formulas and in solved `CODE_STRING`s alike
  (ru `|A−λE|` → en `|A−λI|`; `A−2·E` → `A−2·I`, identity matrices `E` → `I`).
  Convert it when translating, like units and `ln`/`log`.
- **Labels inside embedded images are part of the translation.** A `type 34`
  picture whose bitmap carries text (figure titles, curve labels, legends) must
  not be copied verbatim into another language: regenerate the picture with
  localized labels in the corpus matplotlib style and embed the new
  `image_base64` (working example: `tools/trans/fig_geom.py`, which regenerates
  the seven «Геометрический смысл» figures per locale). Keep the canvas size and
  the corpus colors/grid; translated labels are longer than the Russian ones, so
  place them where they cannot cross axes, curves or other labels (figure
  titles go above the axes frame, equation labels on a white backing).
  Notation inside figures follows the calculator: vector values are always
  comma-separated (`a = (3, 2)`, never `(3; 2)` — every locale); points keep
  the locale notation (`(3; 2)` ru, `(3, 2)` en); matrices in round brackets
  `((2, 1), (0,5, 1,5))`. Figure builders live in `tools/images.py` /
  `tools/trans/fig_matrices.py` with the PNG cache in `tools/img_cache/`;
  `img(name)` does not invalidate the cache — delete the stale PNG before
  regenerating, then swap the base64 in documents.
- Locale-independent identifiers: `pi`/`π`, `e`, `∞` (never `infinity`),
  `nan`, and the currency symbols `₽ $ € ¥ ₹ R$` — valid units in every
  locale (ru additionally `Р`, `коп`, `доллар`, `цент`; non-ru `kop`,
  `cent`, `ct`, `dollar`, `eurocent`). Finance examples localize the
  currency to the audience (₽ in ru, `$` in en, `€` in es/de/fr/it) — an
  editorial choice, since every symbol parses everywhere.
- **The `Размерности` (Units) reference documents list the units
  themselves**: translating them means rewriting each unit row with the
  target locale's unit set (`1 мкс` → `1 mcs`, `1 сутки` → `1 day` /
  `1 tag` / `1 jour` / …), not translating unit names as words. The full
  authoritative tables — including the per-language archaic Russian/US
  units (`верста`→`versta`/`werst`/…) and the physical constants, whose
  identifiers differ by language (`c`/`ск_св`/`v_l` for the speed of light,
  `g_a`/`a_g` for gravity) — are the maps in
  `yutovo-calculator/src/parser.h`; consult them before using anything
  beyond the tables above.
- Run `python3 test/validate_library.py <locale>` after a translation
  batch — check 4 flags leftover Cyrillic in code strings.

### Examples and cross-links

- An example starts with a paragraph of format `Пример` (localized) whose whole
  text is `Пример:`; the description follows in ordinary body paragraphs.
- When an article mentions a topic covered by another library document, add an
  inline `LINK` element to that document (link format, `url` relative to the
  current file; from depth two use `../../Section/...`). Verify the target is
  listed in the target directory's `.order`.

- **No title paragraph.** The app shows the file name as the document title.
  The first paragraph is ordinary body text (`Основной текст` /
  `Text body` / …). Do not use `Заголовок 1`–`Заголовок 3` — they are declared
  in every document but never used. Use `Заголовок 4` for in-document section
  headings.
- **Alignment is always `0`** (left) on every paragraph in the library.
- **Unordered lists use paragraph markers.** A list item is an ordinary
  paragraph carrying `"marker": "•"` (valid glyphs: `•`, `●`, `♦`, `■`) and
  `"marker_format_id"` — normally the same UUID as the paragraph format's
  `default_string_format`. The bullet glyph must NOT be repeated in the text.
  `paragraph_formats` holds a marker variant of the format (same localized
  `name`, same fields, plus `"marker": "•"`) — this same-name pair is the one
  sanctioned "duplicate"; see the duplicate check in "Validation". Do not
  confuse these with the
  `"█"` cursor placeholder on `CODE_PARAGRAPH`s in saved files — never add
  that one by hand.
- **"Пример" paragraphs** are ordinary paragraphs with format `Пример` whose
  text starts with `Пример:` (localized).
- **Wording: «кликните «Показать результат»», never «нажмите кнопку
  «Показать результат»»** — «Показать результат» is not a button.
- **The instruction sentence is written once per document.** If the text
  already contains «Вычислите ответ самостоятельно, а затем кликните
  «Показать результат», чтобы свериться.», do not duplicate this phrase before
  later interactive blocks — the first occurrence covers the whole document;
  subsequent tasks get a plain lead-in (or none).
- **One paragraph usually has one `ROW`** with all its strings. Multiple `ROW`s
  inside a paragraph correspond to hard line breaks — allowed, but not needed
  for new text (the editor re-wraps automatically).
- **A text paragraph's own row is a `ROW` (3), never a `CODE_ROW` (7).** A
  `CODE_ROW` placed as the paragraph's row loads and solves fine, but the
  renderer drops the spaces on the paragraph's *first wrapped line*: the text
  comes out visually glued («Пределотвечаетнавопрос…»), and copying
  reproduces the gluing. `CODE_ROW` belongs inside `CODE_BLOCK`/`TEXT_BLOCK`
  hierarchies only.
- **`level` is optional.** Some documents carry `"level": 1` on every element,
  others omit it entirely. Either works; omitting is simpler.
- **`block_formats` is never present** in repository files — omit it.

## Element ids

Hierarchical: `"0"` (root), `"0,0"`, `"0,0,0"`, … Paragraph indices start at `0`.
Ids must be dense and match the actual tree position — after building or editing
the tree, reassign all ids from the root.

Exception: documents with non-empty `config.include_documents` — the included
documents' paragraphs are prepended, so the document's own paragraphs start at
the total paragraph count of the included documents (e.g. including one
10-paragraph document → own paragraphs are `0,10`, `0,11`, …). Only the second
id component (paragraph index) shifts.

`caret.id` must point to an existing element (a `STRING` path like `"0,0,0,0"`).

## Validation

1. `jq empty <file>.yut` — must parse.
2. Check for duplicate format entries. In `paragraph_formats` a name may
   appear **at most twice** — the plain format plus one marker variant of it
   (same fields plus `"marker"`); this pair is the sanctioned list mechanism,
   not a duplicate. Anything else (identical marker-less entries repeated,
   same name with different fields, several marker variants) is editor-save
   junk — collapse it to one plain entry (+ one marker variant if the document
   has bullet lists). In `string_formats` every `id` must be unique.
   Visually identical entries with different UUIDs are normal corpus style
   and not duplicates.

   ```bash
   python3 - <file>.yut <<'EOF'
   import json, sys, collections
   doc = json.load(open(sys.argv[1]))
   by_name = collections.defaultdict(list)
   for f in doc["paragraph_formats"]:
       by_name[f["name"]].append(f)
   for name, group in by_name.items():
       plain = [f for f in group if "marker" not in f]
       marked = [f for f in group if "marker" in f]
       assert len(plain) == 1 and len(marked) <= 1, \
           f"paragraph_formats '{name}': {len(group)} entries"
   ids = [f["id"] for f in doc["string_formats"]]
   assert len(ids) == len(set(ids)), "string_formats: duplicate id"
   EOF
   ```

3. Check every internal link target exists (see `references/navigation.md`).
4. Open the file with `yutovo-desktop` headless — it must load without
   `document not parsed`, and ideally solve without `Solver error`:

   ```bash
   QT_QPA_PLATFORM=offscreen timeout 12 <desktop> <file.yut> 2>&1 |
       grep -iE "not parsed|Solver error"
   ```

   Batch/validation runs must disable the update check: launch through
   `tools/desktop_run.sh <file.yut>` (isolated HOME with
   `System/check_for_updates=false`); see "Workflow Rules" in `AGENTS.md`.

   - The desktop opens **one** document per launch (pass a single file, one
     run per file); the log names the file only for load errors, not solver
     errors.
   - **An empty log is a meaningless pass.** The desktop is single-instance
     (`/tmp/yutovo_instance` local socket): launched right after a previous
     instance was killed (e.g. by `timeout`), the new process hands the file
     to the dying one and exits instantly with an empty log. Wait ≥3 s
     between runs and require the log to be non-empty (> ~50 bytes) before
     trusting "0 errors".
   - **Offscreen solver verdicts are unreliable for structural limits.**
     `QT_QPA_PLATFORM=offscreen` produces spurious `Unknown identifier` /
     `Syntax error` on native `LIMIT` equations — including in shipped help
     articles. If such a document reports solver errors headless, re-check
     in a real GUI (Xvfb + screenshot) before treating it as a defect.
   - **Solved if/for equations report `Unknown identifier` / `Syntax error`
     until the if/for solver lands** (work in progress in the editor repo as
     of 19 Nov 2026). Native comparison elements themselves solve (all 9
     `SolverAutoTest.comparison*` tests pass, variables included); only the
     call evaluation is missing. The «Управляющие конструкции» documents are
     structurally final — see the compatibility notes in
     `references/document-format.md`.
   - Validate against **both** binaries if available:
     `deploy/bin/yutovo-desktop` (release, Oct 2026 — predates type 62, so
     documents using the native `LIMIT` element legitimately fail there) and
     the freshest `deploy/bin/yutovo-desktopd` / debug build (newest
     features). The compatibility baseline is the **newest shipped corpus**
     (help files already use type 62), not the old release binary.
   - The debug solver is nondeterministic under load: judge a document by its
     blocks (split each `CODE_BLOCK` into a one-block document and run those),
     and treat a whole-document error that does not reproduce across runs as
     build noise.
5. For `.yut.in` files: `cpp -P -x c <file>.yut.in /tmp/out.json && jq empty /tmp/out.json`
   must produce valid JSON (run twice, with and without `-DWEB`). Run the
   duplicate check (step 2) on each preprocessed variant, not on the `.in`
   source — both branches carry their own copy of `paragraph_formats`.

## Final checklist

- [ ] `file_guid` is a fresh UUID; `config.language` matches the folder
- [ ] `paragraph_formats` contains every `format_name` referenced in the text,
      with localized names
- [ ] no duplicate formats: each `paragraph_formats` name at most twice
      (plain + marker variant), `string_formats` ids unique
- [ ] every `format_id` matches a `string_formats` UUID
- [ ] ids dense and matching the tree; `caret` points to an existing STRING
- [ ] `selection` is `[]`
- [ ] internal links resolve to existing `.yut`/`.yut.in` files listed in `.order`
- [ ] (help articles) `.order` updated; previous/next documents' links updated
- [ ] (translations) imaginary unit is `j` in ru, `i` elsewhere; units
      converted to the target locale (км→km, Ом→Ohm, мк→mc, рад→rad;
      time words per language: час→hour/stunde/heure/ora/hora,
      сутки→day/tag/jour/giorno/día, год→year/jahr/an/anno/año);
      natural log `ln`→`log` outside ru (binary `log(a, x)` unchanged);
      trig short forms converted outside ru (`tg`→`tan`, `ctg`→`cot`,
      `sh`→`sinh`, `ch`→`cosh`, `th`→`tanh`, `arctg`→`arctan`,
      `cosec`→`csc`);
      identity matrix `E`→`I` outside ru; labels inside embedded images
      localized (pictures regenerated, not copied);
      new `file_guid`
- [ ] notation: derivatives as d/dx fractions (no `derivative()` where a
      fraction exists, no primes), limits as native `LIMIT` elements
      (no lim+subscript, never inline in prose), roots as native
      `SQUARE_ROOT`/`NTH_ROOT` elements (no `sqrt`/`root` strings, no `√`
      character in prose), function arguments always in native round
      brackets (`sin(x)` — never the bare `sin x` form),
      vectors/matrices in round brackets `(1, 2, 3)` /
      `((1, 2), (3, 4))` or the `MATRIX` element (square brackets 40/41 are
      real-array syntax only), subscripts as `SUBSCRIPT`
      elements, comparisons as native comparison elements 67–72
      (no `== < > <= >= <>` inside `CODE_STRING`s), module/absolute value as
      native module brackets 73–74 (no `abs()`/`norm()` calls, no `|` inside
      `CODE_STRING`s), formulas native
      end-to-end (brackets/commas/`+ - ·`/assignments as elements,
      `CODE_STRING`s only identifiers and numbers)
- [ ] prose: text paragraphs' rows are `ROW` (3); no Unicode
      super/subscript chars (⁻⁶, ₀ — use format runs); no `a_n` underscore
      indices (use subscript-format runs); no `√` character (root formulas
      go to `TEXT_BLOCK`s); compound fractions, function
      definitions with fractions/exponents and inline limits are in
      `TEXT_BLOCK`s; calculator-syntax mentions of vectors/matrices use
      round brackets, not square ones
- [ ] code blocks: every `CODE_PARAGRAPH` (6) wraps its formula in a
      `CODE_ROW` (7) — no bare equations/assignments under (6) (a bare
      assignment silently never registers its variable → «Неизвестный
      идентификатор» on every reference, while identifier-free equations
      still compute); all `format_id`s under code are FreeMono (14;
      matrix/determinant cells FreeMono 12 with `level: 2`) — no Arial
      inside code
- [ ] variables do not collide with unit names (`a`, `l`, `g`, `m`, `s`,
      `A`, `K`, `S`, `V`, `F`, `H`, `T`, `W`, `C`, `J`, `N` — any locale);
      vector equations use `result_type` 10/5 unless the result is exactly
      rational; no `VECTOR` (66) wrapper around literals
- [ ] no empty/padded `CODE_STRING`s, no redundant grouping brackets in
      fractions and exponents, no prose inside formula strings
- [ ] examples open with a `Пример`-format paragraph reading `Пример:`;
      topic mentions link to the covering document when one exists
- [ ] document loads in the newest desktop build (see Validation for the
      release-binary caveat on type 62)
