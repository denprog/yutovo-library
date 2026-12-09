# Agent Instructions for Yutovo Library

## Project Overview

Yutovo library is a documentation system consisting of `.yut` files — a JSON-based document format. The library provides help articles, scientific articles, calculators, examples and other info for the Yutovo calculator app.

**Creating or editing `.yut` documents:** use the `yutovo-doc` skill (`.agents/skills/yutovo-doc/`). It contains the authoring workflow, template documents, verbatim element examples, formula child layouts, and procedures for `.order`/navigation updates. This file remains the schema reference (type tables, field meanings, translation rules).

## File Format: `.yut`

- `.yut` files are **JSON documents** with a specific schema.
- Top-level fields:
  - `file_guid`: unique UUID per file (must **not** be shared across translations)
  - `config`: document-specific settings
  - `string_formats`: text formatting definitions
  - `paragraph_formats`: paragraph formatting definitions
  - `block_formats`: legacy field — never present in this repository's files; omit it entirely
  - `text`: document body (root element)
  - `caret`: caret state
  - `selection`: selection state

### `config`

Document-specific part of the editor config:

| Field | Meaning |
|-------|---------|
| `language` | `Language` enum value: `English = 1`, `Russian = 2`, `Spanish = 3`, `BrazilianPortuguese = 4`, `German = 5`, `French = 6`, `Italian = 7` |
| `use_tabs` | Indent with tabs (`true`) or spaces (`false`) |
| `tab_spaces` | Number of spaces per tab |
| `scale` | Document UI scale factor |
| `real_result` | Default real-number result settings (`precision`, `exp`, `default_angle_measure`, `result_angle_measure`, `show_angle_measure`) |
| `integer_result` | Default integer result settings (`result_notation`, `default_notation`, `show_notation`) |
| `rational_result` | Default rational result settings (`fraction_form`) |
| `complex_result` | Default complex result settings |
| `auto_result` | Auto-result settings and the ordered list of result types |
| `include_documents` | List of included documents (`{ file_name: "..." }`) |

Optional fields (both variants occur in help articles and calculators — copy `config` from a template document of the same type): `scale` (UI scale factor) and the syntax-highlight colors `code_block_border_color`, `numbers_color`, `variables_color`, `functions_color`, `units_color`, `shapes_color`, `error_marks_color`, `formula_bg_color`, `bg_selection_color` (signed 32-bit ints).

### `string_formats`

Each entry defines a reusable character style:

| Field | Meaning |
|-------|---------|
| `id` | UUID referenced by `format_id` in text elements |
| `family` | Font family (e.g. `Arial`, `Courier New`, `FreeMono`) |
| `size` | Font size in points |
| `bold`, `italic`, `underline`, `strikethrough` | Boolean flags |
| `subscript`, `superscript` | Boolean flags |
| `text_color` | Text color as a 32-bit ARGB integer |
| `text_bg_color` | Background color as a 32-bit ARGB integer |
| `text_bg_selection_color` | Selection background color as a 32-bit ARGB integer |

### `paragraph_formats`

Each entry defines a reusable paragraph style. The editor recognizes the canonical English names and translates them on load according to `config.language`, but the JSON stores the localized name.

| Field | Meaning |
|-------|---------|
| `name` | Paragraph format name (must be translated; see table below) |
| `alignment` | `0 = Left`, `1 = Right`, `2 = Center`, `3 = Justify` |
| `word_wrap` | `0 = None`, `1 = Normal` |
| `line_spacing` | Line spacing value |
| `indent_before`, `indent_after` | Paragraph indentation |
| `indent_first_line` | First-line indent |
| `spacing_before`, `spacing_after` | Spacing before/after paragraph |
| `default_string_format` | UUID of the default `string_format` for this paragraph style |
| `marker` | Optional list marker glyph — bullets (`•`, `●`, `♦`, `■`) or a numbered-list variant constant (`1.`, `1)`); an entry with a `marker` is a list variant of the same-named format |

### `text`

The `text` object is the root element of the document tree.

| Field | Meaning |
|-------|---------|
| `id` | Hierarchical element id (e.g. `"0,0"`) |
| `type` | Always `1` (`ElementType::TEXT`) for the root |
| `level` | Superscript/subscript level |
| `elements` | Array of child elements |

## Document Structure

The `text.elements` array contains paragraphs (`type: 2`). Each paragraph has `elements` which can be:

| Type | Enum name | Meaning |
|------|-----------|---------|
| `type: 0` | `NONE` | Unused placeholder value |
| `type: 1` | `TEXT` | Document root element |
| `type: 2` | `PARAGRAPH` | Paragraph; has `format_name` (and optionally `format_alignment`, `marker`, `marker_format_id`) |
| `type: 3` | `ROW` | Inline group / span; may have `format_name` |
| `type: 4` | `STRING` | Plain text — `elements` is a **single string** (not an array of characters); this is the only text that should be translated |
| `type: 5` | `CODE_BLOCK` | Block of code paragraphs; has integer `code_id` (see "Code blocks and formulas") |
| `type: 6` | `CODE_PARAGRAPH` | A line inside a code block |
| `type: 7` | `CODE_ROW` | Row inside a code paragraph |
| `type: 8` | `CODE_STRING` | Literal characters inside code; has `can_merge` flag |
| `type: 9` | `CODE_COLUMN` | Column inside code (rare) |
| `type: 10` | `SHAPE` | Empty placeholder / shape element |
| `type: 11` | `PLUS` | Plus operator |
| `type: 12` | `MINUS` | Minus operator |
| `type: 13` | `MULTIPLY` | Multiplication operator |
| `type: 14` | `DIVISION` | Division / fraction |
| `type: 15` | `POWER` | Superscript (power) |
| `type: 16` | `SQUARE_ROOT` | Square root |
| `type: 17` | `NTH_ROOT` | N-th root |
| `type: 18` | `EQUATION` | Equation / result container; has `result_type` |
| `type: 19` | `OPEN_ROUND_BRACKET` | Opening round bracket `(` |
| `type: 20` | `CLOSE_ROUND_BRACKET` | Closing round bracket `)` |
| `type: 21` | `REAL_RESULT` | Real-number result |
| `type: 22` | `INTEGER_RESULT` | Integer result |
| `type: 23` | `RATIONAL_RESULT` | Rational result |
| `type: 24` | `COMPLEX_RESULT` | Complex result |
| `type: 25` | `AUTO_RESULT` | Auto result marker (`=`); carries inline result configs |
| `type: 26` | `ERROR_RESULT` | Error result |
| `type: 27` | `ASSIGNMENT` | Assignment operator; may have `auto_solve` |
| `type: 28` | `SUBSCRIPT` | Subscript |
| `type: 29` | `EXCLAMATION` | Factorial `!` |
| `type: 30` | `AND` | Logical AND `∧` |
| `type: 31` | `OR` | Logical OR `∨` |
| `type: 32` | `XOR` | Logical XOR `⊕` |
| `type: 33` | `PERCENT` | Percent `%` |
| `type: 34` | `IMAGE` | Inline image; `elements: []` plus `image_base64` (PNG) |
| `type: 35` | `SUM` | Summation |
| `type: 36` | `PRODUCT` | Product (∏) |
| `type: 37` | `UNIT` | Unit element; may have `auto_solve` |
| `type: 38` | `COMMA` | Comma separator |
| `type: 39` | `LINK` | Hyperlink (`url` field contains the target path) |
| `type: 40` | `OPEN_SQUARE_BRACKET` | Opening square bracket `[` |
| `type: 41` | `CLOSE_SQUARE_BRACKET` | Closing square bracket `]` |
| `type: 42` | `ARRAY_REAL_RESULT` | Array-of-reals result |
| `type: 43` | `GRAPH_LINE` | Graph line element |
| `type: 44` | `CODE_PARAGRAPHS_BLOCK` | Multi-paragraph code block |
| `type: 45` | `SYMBOLIC_REAL_RESULT` | Symbolic real result |
| `type: 46` | `SYMBOLIC_RATIONAL_RESULT` | Symbolic rational result |
| `type: 47` | `SYMBOLIC_COMPLEX_RESULT` | Symbolic complex result |
| `type: 48` | `NOT` | Logical NOT `¬` |
| `type: 49` | `DEFINITE_INTEGRAL` | Definite integral |
| `type: 50` | `INDEFINITE_INTEGRAL` | Indefinite integral |
| `type: 51` | `CODE_ROW_ASSIGNMENT` | Assignment row variant inside nested code constructs (rare) |
| `type: 52` | `CODE_PARAGRAPH_ASSIGNMENT` | Assignment paragraph variant (rare) |
| `type: 53` | `CODE_PARAGRAPHS_BLOCK_ASSIGNMENT` | Assignment block variant (rare) |
| `type: 54` | `EVALUATION_BAR_SUBSCRIPT` | Evaluation bar with subscript (e.g. derivative at a point) |
| `type: 55` | `TEXT_BLOCK` | Code block variant in which equations and assignments are not solved |
| `type: 56` | `TEXT_EQUATION` | Equation inside a `TEXT_BLOCK` (not solved) |
| `type: 57` | `TEXT_ASSIGNMENT` | Assignment inside a `TEXT_BLOCK`; identifiers are not registered in the solver |
| `type: 58` | `GRAPH_SURFACE` | 3D surface graph; carries `graph_format`, per-surface `plots` (with `style`), `rot_x`, `rot_z` |
| `type: 59` | `GRAPH_HISTOGRAM` | Histogram graph; carries `graph_format` and per-array `plots` (with `style`); no rotation |
| `type: 60` | `MATRIX` | Matrix |
| `type: 61` | `DETERMINANT` | Determinant |
| `type: 62` | `LIMIT` | Limit (`lim` with a `variable → value` condition row) |
| `type: 63` | `VECTOR_REAL_RESULT` | Vector-of-reals result |
| `type: 64` | `VECTOR_RATIONAL_RESULT` | Vector-of-rationals result |
| `type: 65` | `VECTOR_COMPLEX_RESULT` | Vector-of-complexes result |
| `type: 66` | `VECTOR` | Vector |
| `type: 67` | `EQUAL` | Comparison "equal" `=` (serialized to the solver as `==`) |
| `type: 68` | `GREATER` | Comparison "greater" `>` |
| `type: 69` | `LESS` | Comparison "less" `<` |
| `type: 70` | `GREATER_EQUAL` | Comparison `⩾` (serialized as `>=`) |
| `type: 71` | `LESS_EQUAL` | Comparison `⩽` (serialized as `<=`) |
| `type: 72` | `NOT_EQUAL` | Comparison `≠` (serialized as `<>`) |
| `type: 73` | `OPEN_MODULE_BRACKET` | Opening module bar `\|` (absolute value / modulus / determinant) |
| `type: 74` | `CLOSE_MODULE_BRACKET` | Closing module bar `\|` |

The authoritative source is `enum class ElementType` in `yutovo-editor/src/editor_utils.h` (sibling repo `../yutovo-editor`).

Notes:
- Operators and brackets (`PLUS`, `MINUS`, `MULTIPLY`, `COMMA`, brackets) contain one `SHAPE` placeholder plus a `symbol` string field (`+`, `-`, `·`, `,`, `(`, `)`, `[`, `]`, `|`). Older saved files may carry several `SHAPE`s — the editor trims them to one on load; write one. `MULTIPLY` serializes to the solver as `·` (U+00B7), not `*`; a `*` must not appear inside a `CODE_STRING`.
- **Module / absolute value = native module brackets (types 73–74).** Wherever a formula means the absolute value of a number, the modulus of a complex number, the norm of a vector or the determinant of a matrix written as a symbol (`|A|`, `|A−λE|`), use the `OPEN_MODULE_BRACKET`/`CLOSE_MODULE_BRACKET` elements — the same layout as round brackets (one `SHAPE` child, `"symbol": "|"`). Do **not** call the `abs()` or `norm()` functions in formulas, and do **not** put `|` inside a `CODE_STRING`: the bar is an element. The calculator parses `|expr|` natively and picks the meaning automatically (abs / modulus / vector norm / determinant). Functions like `sin`, `dot`, `cross`, `normalize` keep round brackets — only the module has bar notation.
- **Roots = native radical elements (types 16/17).** The square root is the `SQUARE_ROOT` element (`[SHAPE, CODE_ROW radicand]`), the n-th root is `NTH_ROOT` (`[CODE_ROW degree, SHAPE, CODE_ROW radicand]`); both serialize to the solver as `sqrt(…)`/`root(…)` calls themselves. Never spell `sqrt` as a `CODE_STRING` with bracket elements, and never use the `√` character in prose — a root formula in prose is restructured into a `TEXT_BLOCK` with the native element. See `references/document-format.md` in the `yutovo-doc` skill.
- **Vectors and matrices are declared in round brackets** (calculator change of 26 Nov 2026): a vector literal is `(1, 2, 3)` — elements 19/20 with `COMMA`s — and a matrix literal is `((1, 2), (3, 4))` or the native `MATRIX` element (60), which serializes to that form itself. Square brackets (40/41) are no longer vector/matrix syntax; they remain only the *real array* literal syntax (result type 6, `Справка/Вычисления/Массивы.yut`). Vector/matrix equations use `result_type` 10–12.
- **Formulas in code blocks are native end-to-end**: every bracket, comma, `+`, `-`, `·`, assignment and comparison is an element; `CODE_STRING`s hold only identifiers and numbers (e.g. `f(2)` is `"f"`, `(`, `"2"`, `)`; a negative literal is `MINUS` + `"5"`). Whole-formula strings like `"for(i=1,i<=5,…)"` are the legacy form and a syntax error for the current solver — see `Справка/Вычисления/Управляющие конструкции/` for the native pattern.
- Comparison elements (`EQUAL`–`NOT_EQUAL`, types 67–72) have the same children as `EQUATION` — `[CODE_ROW left, SHAPE, CODE_ROW right]` — but no `result_type` and no `symbol` field (the sign is drawn from the element type; `EQUAL` is drawn bold). Both operand rows must be non-empty. The serializer wraps every comparison in parentheses and emits the two-character parser sign where needed: `x=5` → `(x==5)`, `x⩾1` → `(x>=1)`, `x≠2` → `(x<>2)` — this is how comparisons must reach the solver; a `<`/`>`/`==`/`<=`/`>=`/`<>` typed inside a `CODE_STRING` is a syntax error for the calculator. In prose (Arial) write comparisons with `≤ ≥ ≠` — the sign glyphs `⩽` (U+2A7D) and `⩾` (U+2A7E) exist in FreeMono (code) but not in Arial.
- The `marker` field has three distinct uses. (1) **List markers** on `PARAGRAPH`s (`type: 2`): unordered `"marker": "•"` (valid glyphs `•`, `●`, `♦`, `■`) or numbered `"marker": "1."` / `"1)"` (the constant variant selector — the shown item number `2.`, `3)` … is **computed** by the editor from the paragraph position, never stored) plus `marker_format_id` (normally the `default_string_format` UUID of the paragraph format); the marker text is not repeated in the item text, and `paragraph_formats` carries a variant of the format with the same localized `name` and a `"marker"` field. Consecutive same-marker paragraphs form one list: bullets export as one `<ul>`, numbered ones as one `<ol>` (a plain paragraph or a variant change closes the list and starts a new one — numbering restarts). (2) A cursor placeholder (`"█"`) on ordinary `CODE_PARAGRAPH`s from saved editor state — do not add it by hand. (3) Colored `marker` + `marker_format_id` on expression paragraphs inside graph elements (`GRAPH_LINE`, `GRAPH_SURFACE`, `GRAPH_HISTOGRAM`) matching the plot color (the click target for the plot-format dialog).
- `level` (superscript/subscript level) is optional per element; whole documents omit it.

### Formula element child layouts

Child layouts for building formula elements by hand, with verbatim examples, are in the `yutovo-doc` skill: `references/document-format.md`.

`CODE_STRING` (`type: 8`) must always be placed inside a `CODE_BLOCK` (`type: 5`) hierarchy so the editor can resolve its code context.

## Hand-authoring `.yut` documents

When creating or editing `.yut` files by hand (e.g., for library articles), follow these rules. The editor and desktop app are strict; deviations usually cause `document not parsed` or a crash.

### Top-level structure

```json
{
  "file_guid": "<new-uuid>",
  "config": { "language": 2, ... },
  "string_formats": [...],
  "paragraph_formats": [...],
  "text": { "id": "0", "type": 1, "elements": [...] },
  "caret": { "id": "0,0,0,0" },
  "selection": []
}
```

- `file_guid` must be unique per file. Never reuse it across translations. UUIDs inside `string_formats` are document-local and **may** be copied between documents.
- `config.language` must match the folder language (`English = 1`, `Russian = 2`, `Spanish = 3`, `BrazilianPortuguese = 4`, `German = 5`, `French = 6`, `Italian = 7`).
- `block_formats` is legacy — omit it entirely.
- The root `text` element must have `type: 1` and must **not** have a `level` field.
- There is **no title paragraph**: the app shows the file name as the title, and documents start with ordinary body text. Use `Заголовок 4` for in-document section headings; `Заголовок 1`–`Заголовок 3` are declared but unused. Paragraph alignment in the library is always `0`.

### Element IDs

Use hierarchical IDs: `"0"`, `"0,0"`, `"0,0,0"`, etc. They must reflect the actual tree position. After regenerating a tree, reassign all IDs from the root. `caret.id` must point to an existing element.

Paragraph indices start at `0`. Exception: documents with `config.include_documents` — the included documents' paragraphs are prepended to the document, so the numbering of the document's own paragraphs starts at the total paragraph count of all included documents (e.g. a document that includes one 10-paragraph document numbers its own paragraphs `0,10`, `0,11`, …). Only the second id component (the paragraph index) is affected; deeper components are numbered within the paragraph as usual.

### String and code elements

- `type: 4` (`STRING`) `elements` must be a single string, not an array of characters.
- `type: 39` (`LINK`) `elements` must be a single string; `url` is a string.
- `type: 8` (`CODE_STRING`) `elements` must be a single string and must live inside a `CODE_BLOCK` (`type: 5`) hierarchy.

### Paragraph formats

- `paragraph_formats` must contain every format name referenced in `text.elements`.
- Names must be localized to match `config.language` (e.g., Russian names for `language: 2`). The canonical English names are recognized by the editor, but storing localized names is safer and avoids ambiguity.
- For code/formula blocks, include a `Код` / `Code` / `Código` / `Código` / `Code` / `Codice` paragraph format and reference a monospace `string_format`.

### String formats and references

- Every `format_id` in `type: 4` and `type: 8` elements must match an existing UUID in `string_formats`.
- Every `default_string_format` in `paragraph_formats` must match an existing UUID in `string_formats`.

### Code blocks and formulas

- `CODE_BLOCK` (`type: 5`) must have an integer `code_id`. Blocks with the **same** `code_id` form one calculation space: assignments are shared between them and a change re-solves all blocks of that id. Use `code_id: 1` for all blocks in a document unless calculations must be isolated (then use a new id).
- `CODE_BLOCK` must be placed inside a `ROW` (`type: 3`) inside a `PARAGRAPH` (`type: 2`).
- `CODE_PARAGRAPH` (`type: 6`) must have `format_name` pointing to the code paragraph format.
- `CODE_ROW` (`type: 7`) contains `CODE_STRING` and/or formula elements.
- `CODE_STRING` (`type: 8`) has a `can_merge` flag: `true` for numbers and identifiers, `false` for unit suffixes (`"ч"`, `"Гц"`, `"мм"`, …).
- Solved code blocks are written **native end-to-end** (see the Notes above): `CODE_STRING`s hold only identifiers and numbers; brackets, commas, `+`/`-`/`·`, assignments and comparisons are elements. Whole-formula strings like `"if(x>0,(x),(-x))"` or `"2*x"` are the legacy form. Display `TEXT_BLOCK`s are exempt — flat operand strings are the corpus style there.
- Write infinite values with the infinity sign `∞`, never the word `infinity` — e.g. the limit element's value row (`x → ∞`) and the built-in function call `limit(f, x, ∞)`. Negative infinity is a `MINUS` element followed by `∞`.
- Do not mix `type: 4` (`STRING`) and code/formula elements in the same `ROW`.

### Equations with results

- `EQUATION` (`type: 18`) must have `result_type`.
- Structure: `[CODE_ROW left, SHAPE, CODE_ROW right]`.
- The right `CODE_ROW` must contain exactly one result element.
- `EQUATION` must be inside a `CODE_BLOCK` so the result element can resolve its `code_id`.
- `result_type` uses the solver's `ResultType` enum — the values are **not** element type numbers:

| `result_type` | Meaning | Result element |
|---------------|---------|----------------|
| 1 | REAL | `REAL_RESULT` (21) |
| 2 | INTEGER | `INTEGER_RESULT` (22) |
| 3 | RATIONAL | `RATIONAL_RESULT` (23) |
| 4 | COMPLEX | `COMPLEX_RESULT` (24) |
| 5 | AUTO | `AUTO_RESULT` (25) — the default |
| 6 | ARRAY_REAL | `ARRAY_REAL_RESULT` (42) |
| 7 | SYMBOLIC_REAL | `SYMBOLIC_REAL_RESULT` (45) |
| 8 | SYMBOLIC_RATIONAL | `SYMBOLIC_RATIONAL_RESULT` (46) |
| 9 | SYMBOLIC_COMPLEX | `SYMBOLIC_COMPLEX_RESULT` (47) |
| 10 | VECTOR_REAL | `VECTOR_REAL_RESULT` (63) |
| 11 | VECTOR_RATIONAL | `VECTOR_RATIONAL_RESULT` (64) |
| 12 | VECTOR_COMPLEX | `VECTOR_COMPLEX_RESULT` (65) |

- `AUTO_RESULT` carries a full inline copy of the result configs (`real_config`, `integer_config`, `rational_config`, `complex_config`, `results_order`, `result_auto_advance`) overriding the document defaults — see `references/document-format.md` in the `yutovo-doc` skill for a verbatim example.
- **`results_order` depends on the section.** Only documents in the **Векторы** chapter (all locales) list vector result types (10–12) before symbolic ones: `[1, 2, 3, 4, 6, 10, 11, 12, 7, 8, 9]` — there vector/matrix AUTO expressions otherwise resolve to a symbolic result and never reach the vector display. Every other document keeps the standard order with vector types last: `[1, 2, 3, 4, 6, 7, 8, 9, 10, 11, 12]`. Apply the order both in `config.auto_result.results_order` and in the inline `results_order` copy of every `AUTO_RESULT` element (the inline copy wins over the document config).
- If you only need to display a formula (without solving), use a `CODE_BLOCK` with `CODE_ROW` directly instead of `EQUATION`.

### Validation workflow

1. Write the JSON.
2. Validate it with any JSON parser.
3. Open it with `yutovo-desktop` (or `yutovo-editor`) to confirm it loads without `document not parsed`.
4. Check the log for `Parser exception` — those are formula/solver errors, not loading errors.
5. For whole language trees run `python3 test/validate_library.py <locale>` (JSON validity,
   `config.language`, `file_guid` uniqueness, no source-language leftovers, link/`.order`
   consistency, tree shape parity with `ru`).

### Storage

- The editor saves `.yut` as gzip-compressed JSON by default.
- Files in this repository are stored as plain JSON for git diffability. Both formats load successfully.

### Embedded figures

Figures are matplotlib PNGs embedded as base64 (`type: 34`). Builders: `tools/images.py` (ru figures, `v_*`/`m_*`) and `tools/trans/fig_matrices.py` (localized matrix figures `mat_<loc>_*`); the rendered PNGs are cached in `tools/img_cache/` (`tools/` is gitignored).

- **Labels must not sit on the drawing.** Place every text label clear of vector lines, arrows, curves and other labels; where a label cannot avoid crossing grid lines, give it a white backing (`bbox=dict(boxstyle='square,pad=0.15', facecolor='white', edgecolor='none')` — the corpus style, `_lbl` in `tools/trans/fig_geom.py`). A label resting on its own vector line is a defect.
- **Vector values in figures are comma-separated**, exactly as the calculator prints them: `a = (3, 2)`, never `a = (3; 2)` — in every locale. Geometric points keep the locale point notation to match the prose (`(3; 2)` in ru, `(3, 2)` in en).
- **Matrices in figures use round brackets** like the rest of the corpus: `A = ((2, 1), (0,5, 1,5))`, not the MATLAB-style `[[2, 1], [0,5; 1,5]]`.
- `images.img(name)` returns the cached PNG without invalidation: after editing a builder, delete the stale `tools/img_cache/<name>.png`, regenerate, then re-embed by swapping the base64 in the documents (a textual replace of the old base64 string preserves formatting; a JSON round-trip rewrites the file).

## Library Directory Structure

```
library/
├── ru/          # Russian (language=2)
├── en/          # English (language=1)
├── es/          # Spanish (language=3)
├── pt_BR/       # Portuguese (Brazil) (language=4)
├── de/          # German (language=5)
├── fr/          # French (language=6)
└── it/          # Italian (language=7)
```

Each language directory mirrors the same logical structure (7 top-level sections):

| Russian | English | Spanish | Portuguese (pt_BR) | German | French | Italian | Content |
|---------|---------|---------|--------------------|--------|-------|--------|---------|
| Справка | Help | Ayuda | Ajuda | Hilfe | Aide | Guida | Help articles (with subsections: Введение, Начало работы, Вычисления, Редактирование, Пользователи) |
| Калькуляторы | Calculators | Calculadoras | Calculadoras | Rechner | Calculateurs | Calcolatrici | Calculator documents (Алгебра, Финансы, Электротехника) |
| Математика | Mathematics | Matemáticas | Matemática | Mathematik | Mathématiques | Matematica | Scientific articles (Планиметрия, Стереометрия) |
| Физика | Physics | Física | Física | Physik | Physique | Fisica | Physics articles (Динамика, Термодинамика, Электричество, Электродинамика) |
| Финансы | Finance | Finanzas | Finanças | Finanzen | Finances | Finanze | Deposit/bond calculators |
| Размерности | Units | Unidades | Unidades | Maßeinheiten | Unités de mesure | Unità di misura | Unit reference documents |
| Другое | Others | Otros | Outros | Sonstiges | Divers | Altro | "First page" and misc documents |

Directory and file names are localized — file names are human-readable document titles (spaces, commas allowed).

Structure notes:

- New documents are added to `ru/` first; translations into other languages are separate tasks.
- Finance sections are **not** duplicates: `Финансы/Вклады|Облигации` hold the source articles (description + formulas), and `Калькуляторы/Финансы/Вклады|Облигации` hold thin calculator documents that include the corresponding article via `config.include_documents: [{ "file_name": "/Финансы/<sub>/<Name>.yut" }]` (path is absolute from the language tree root). A new finance calculator therefore consists of a pair: the article in `Финансы` and the including calculator in `Калькуляторы/Финансы` (name-for-name, own `file_guid` each).
- 42 `.yut.in` files exist (6 per language: First page, System requirements, User interface, and the three Users documents) — see "`.in` Preprocessor Files".
- Some folders have no `.order` (e.g. `Другое`, `Размерности`, `Физика/Динамика`); their children are unordered in the app.

## Build and Packing Scripts

- `make_library.sh <output_dir> [WEB] [ZIP]` — generates the deployable library: recursively copies `library/`, preprocessing `*.in` files with `cpp -P -x c` (`-DWEB` when `WEB` is passed) into their `.in`-less names, and optionally gzips every `.yut` (`ZIP`).
- `pack.sh` / `pack.bat` — gzip all `library/**/*.yut` in place. `unpack.sh` — reverse (skips files that are not gzip).
- The editor loads both plain JSON and gzipped `.yut`. The repository keeps plain JSON for git diffability; never commit gzipped files.

## `.order` Files

Each directory may contain a `.order` file listing folder/document names in display order:
- Folder names are listed without extension
- Document names are listed **with** `.yut` extension
- Order matters — it defines the navigation sequence in the app
- Folder names inside `.order` must use the localized names of the target language

## Translation Rules

1. **Translate only human-readable text.**
   - `type: 4` (`STRING`) `elements` is a single string containing the actual text to translate.
   - `type: 39` (`LINK`) `elements` is also a single string and must be translated.
2. **Preserve JSON structure, IDs, formats, and all numeric values exactly.**
3. **Update `config.language`** to match the target language code.
4. **Generate a new `file_guid`** for every translated file — never reuse the source UUID.
   - Place the translated file into the corresponding language directory (`en/`, `ru/`, `es/`, `pt_BR/`, `de/`, `fr/`, `it/`) and update `config.language` accordingly.
5. **Translate navigation paths:** type 39 `url` fields must point to the translated document names.
   - Leave external URLs (starting with `http://`, `https://`) unchanged; only translate their link text.
6. **Translate `paragraph_formats` names** and corresponding `format_name` values in `text.elements` to the target language.
   - The canonical English names are translated by the editor on load, but the JSON must contain the localized name for the target `config.language`.
7. **Keep `format_id` values unchanged.** They reference `string_formats` entries by UUID.
8. **Preserve `caret` and `selection` fields** as-is or reset them to a simple empty state if the source has active selections.
9. **Use the correct imaginary unit symbol.** In Russian documents the imaginary unit is written as `j`; in non-Russian documents (`en`, `es`, `pt_BR`, `de`, `fr`, `it`) it must be changed to `i`. Update any literal `j` in `CODE_STRING` or text content that represents the imaginary unit when translating.

## Navigation Style

Navigation links are `type: 39` elements appended at the end of `text.elements` (after an empty paragraph). The verbatim JSON shape of the navigation paragraph, the insertion procedure for a new document, and link-verification commands are in the `yutovo-doc` skill: `references/navigation.md`.

- **Within-section links**: use `./Document.yut` or `./Folder/Document.yut`
- **Cross-section links**: use `../Section/Document.yut`

Navigation text format:
- Previous doc: `<- Document name` or `<- Section/Document name`
- Next doc: `Document name ->` or `Section/Document name ->`

### Navigation rules

1. **Link order must follow `.order`.** The previous link must point to the document listed immediately before the current document in the containing directory's `.order` file, and the next link must point to the document listed immediately after it.
2. **Middle documents must have two navigation links** (previous and next). Only the first and the last document in a section may have a single link — the first has only "next", the last has only "previous".
3. **All help documents must be reachable through navigation links.** Every help article must link to its predecessor and successor (except section boundaries), forming a connected navigation chain through the whole help tree. There must be no gaps in the chain.
4. **Preserve formatting when editing navigation links.** When updating navigation link text or `url`, keep the original `format_id`, `level`, `format_name`, paragraph alignment, and the exact spacing (whitespace) between links. Change only the `elements` text and the `url` of the `type: 39` link elements.
5. **Special order consistency.** If `.order` lists `Terms of use` before `Privacy policy` (or their localized equivalents), the navigation links between them must reflect that order: `Terms of use` is the previous document and `Privacy policy` is the next.
6. **Middle documents always have two links.** A document that is neither the first nor the last in its section (for example, `Calculator block`) must have both a previous and a next navigation link.
7. **Internal links must target ordered documents.** Any internal `type: 39` link (not starting with `http://` or `https://`) should point to a document that is listed in the `.order` file of the target directory. Documents that are not listed in `.order` should be removed or added to `.order` after review.

### Paragraph Format Translations

| Russian | English | Spanish | Portuguese (pt_BR) | German | French | Italian |
|---------|---------|---------|-------------------|--------|-------|--------|
| Основной текст | Text body | Cuerpo de texto | Corpo do texto | Standardtext | Corps de texte | Corpo del testo |
| Заголовок 1 | Header 1 | Encabezado 1 | Cabeçalho 1 | Überschrift 1 | Titre 1 | Titolo 1 |
| Заголовок 2 | Header 2 | Encabezado 2 | Cabeçalho 2 | Überschrift 2 | Titre 2 | Titolo 2 |
| Заголовок 3 | Header 3 | Encabezado 3 | Cabeçalho 3 | Überschrift 3 | Titre 3 | Titolo 3 |
| Заголовок 4 | Header 4 | Encabezado 4 | Cabeçalho 4 | Überschrift 4 | Titre 4 | Titolo 4 |
| Пример | Example | Ejemplo | Exemplo | Beispiel | Exemple | Esempio |
| Моноширинный | Monospace | Monoespaciado | Monoespaçado | Monospace | Monospace | Monospace |
| Код | Code | Código | Código | Code | Code | Codice |

## `.in` Preprocessor Files

When merging documents from the `web` branch into `library`, use `.yut.in` files to keep both variants in a single file. A `.yut.in` file is a plain-text JSON document with C-style preprocessor directives (`#ifdef WEB`, `#else`, `#endif`). The consumer chooses one branch at build/load time and removes the other.

### Rules for creating `.yut.in` files

1. **Base the file on the `library` version.**
   - `file_guid` comes from `library` (differences in `file_guid` are ignored).
   - `config`, `string_formats`, `paragraph_formats`, `caret`, and `selection` come from `library`.
2. **Wrap only paragraph-level differences.**
   - Compare `text.elements` paragraph by paragraph (ignoring element `id` values).
   - For each paragraph that differs, replace it with:
     ```json
     #ifdef WEB
     { ... paragraph as it appears in web ... }
     #else
     { ... paragraph as it appears in library ... }
     #endif
     ```
   - Paragraphs that are identical (ignoring `id`) are kept unchanged from `library`.
3. **Different paragraph counts.**
   - If `web` and `library` have a different number of paragraphs in `text.elements`, wrap the whole `text.elements` array as a single block instead of individual paragraphs.
4. **Broken JSON in `web`.**
   - If a file in `web` is not valid JSON (e.g. duplicated lines), repair it before generating the `.in` file.
5. **Replace the original `.yut`.**
   - The original `File.yut` is removed and replaced by `File.yut.in`.

### Preprocessor semantics

- `#ifdef WEB` keeps the block that follows when building for `web`.
- `#else` keeps the block that follows for any non-web build (i.e. `library`).
- `#endif` ends the conditional block.
- The resulting file after preprocessing must be valid JSON.

## Workflow Rules

- **Never run `git commit`, `git push`, `git reset`, `git rebase` or any git mutations unless explicitly asked to do so.** Always ask for confirmation before committing.
- **After modifying documents, verify all internal links.** Any `type: 39` (`LINK`) element whose `url` does not start with `http://` or `https://` must point to an existing `.yut` file (or `.yut.in` file) relative to the document's location. Report or fix broken links before finishing.
- **Internal links must target documents that are listed in the corresponding `.order` file.** When adding or updating a link, ensure the destination document appears in the `.order` file of its containing directory. If a referenced document is missing from `.order`, report it.
- **Disable the update check when running documents through the desktop.** Every `yutovo-desktop` launch reads `System/check_for_updates` from QSettings (default `true`): it POSTs to the updates server on startup and on a timer, and may pop an "update available" dialog — unwanted network noise and delays during batch validation runs. Always launch the app through `tools/desktop_run.sh <file.yut>` (it uses an isolated HOME `/tmp/yutovo-test-home` with `check_for_updates=false` forced in `~/.config/Yutovo/*.conf` there). This applies to offscreen batch runs and GUI/screenshot runs alike. Never modify the user's real `~/.config` settings.

## Code Style

- Function definitions in a .cpp file must follow exactly the same order as their declarations in the corresponding header.

## Language Codes Reference

| Language | Code |
|----------|------|
| English (en) | 1 |
| Russian (ru) | 2 |
| Spanish (es) | 3 |
| Portuguese Brazil (pt_BR) | 4 |
| German (de) | 5 |
| French (fr) | 6 |
| Italian (it) | 7 |
