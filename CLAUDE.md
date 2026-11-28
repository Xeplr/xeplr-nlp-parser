# @xeplr/nlp-parser — map

Isomorphic parser + evaluator for a one-condition rule DSL:
`if <$.path> <op> <value> then <action> [targets]` or `... then return 'value'`.
No package in xeplr-os or the analytics suite depends on it today. It is NOT the
formula language — that is `@xeplr/expression-handler`.

## Where things are
- `index.js` — public API: `parseNLP()` (= `parse`), `applyNLP()` (parse + evaluate, returns the action or `null`), re-exports `evaluate`, `evaluateCondition`, `evaluateWhen`, `parseCondition`, `resolvePath`
- `lib/tokenizer.js` → `tokenize()` — PATH (`$...`), OP (`> >= < <=`), ACTION (`<word>`), ARRAY (`[a, b]`, split on commas, no quoting), STRING, NUMBER, KEYWORD (`KEYWORDS` set), IDENTIFIER; unknown chars are skipped
- `lib/parser.js` → `parse()` (full rule), `parseCondition()` (bare condition), `parseConditionTokens()` (operator grammar, builds `{ lhs, op, rhs, rhsTo? }`), `createWalker()`
- `lib/evaluator.js` → `evaluateWhen()` (the `switch` over op names), `resolvePath()`, `toComparable()` (numeric strings become numbers)
- `test.js` — print-only smoke script

## Flow
`applyNLP(rule, data)` → `parse()` → `tokenize()` → `parseConditionTokens()` → `{ action: { name, when, applyOn | value } }` → `evaluate()` → `evaluateWhen(when, data)` → `resolvePath(when.lhs, data)`

## To change X, edit Y
- New operator → parse it in `lib/parser.js → parseConditionTokens()` (emit an op name) AND handle that name in `lib/evaluator.js → evaluateWhen()`; a new word must also go in `lib/tokenizer.js → KEYWORDS`
- Comparison / coercion rules → `lib/evaluator.js → toComparable()`
- What `then` accepts → `lib/parser.js → parse()`
- Path syntax (e.g. array indexes) → `lib/evaluator.js → resolvePath()` and the PATH branch of `tokenize()`
- New public export → `index.js` (README → API too)

## Rules and traps
- Behaviour limits (single condition, trailing tokens ignored, no `=`/`==`, `<word>` always an action) are listed in README → Limits to know; keep that table true when changing the grammar.
- `and`/`or` are keywords but only `and` is used (for `between X and Y`).
- An unknown op silently evaluates `false` (`evaluateWhen` default) — e.g. `typeof_>`.
- String ops (`contains`, `starts_with`, …) are case-insensitive; `is`/`in` are strict after `toComparable()`.
- Must stay dependency-free and browser-safe (no Node APIs).

## Test
- `node test.js` — no env needed. It has no assertions: it fails only when a rule throws, so read the printed output. There is no `npm test` script.
