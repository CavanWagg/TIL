# Compare JSON values without depending on object key order

Date: 2026-12-11
Topics: JSON, JavaScript, browser, comparison, JSON Pointer

## Problem

Two API responses can contain the same JSON values with different object key
orders or whitespace. A text comparison reports these differences even when
the data is equal. A structural comparison can report only changed values.

Use the [JSON comparison tool](../docs/tools/json-diff.html) to compare two
small JSON values. Open the file directly in a browser, or use the local
preview steps in [README.md](../README.md).

## Technique

Parse both inputs with `JSON.parse`, then compare their structure:

1. If the values are equal, stop at that path.
2. For two objects, visit the union of their own keys in sorted order.
3. For two arrays, compare each index. Array order matters.
4. For different types or scalar values, report one change at the current path.

Use a unique `Symbol` for a missing property. This keeps a missing value
distinct from JSON `null`. Use `Object.hasOwn` to check properties, including
keys such as `__proto__` and `constructor`, without reading inherited values.

Do not compare `JSON.stringify` output directly: object key order can still
produce a text difference. For example, these inputs have no structural
differences:

```json
{"name":"TIL","active":true}
```

```json
{"active":true,"name":"TIL"}
```

The tool reports paths using JSON Pointer notation: `/tags/1` identifies the
second item of `tags`. In a key, `~` becomes `~0` and `/` becomes `~1`. The
display label `(root)` identifies a change to the whole value. An empty key
uses `/`.

Render user content with `textContent`. JSON values that contain HTML must
appear as text in the result.

## Verification

Checked on 2026-12-11 in the Codex in-app browser, using the local HTTP preview:

```sh
python3 -m http.server 8000 --directory docs --bind 127.0.0.1
```

Opened `http://127.0.0.1:8000/`, followed **Open tool**, and checked these results:

| Check | Observed result |
| --- | --- |
| Initial sample and Load sample | Three differences at `/draft`, `/published`, and `/tags/1` |
| Same object with reordered keys | No differences |
| Nested value change | One change at `/a/b` |
| Missing property versus `null` | Added `null`, distinct from `(missing)` |
| Array order and removal | Changes by index; removed `null` stays distinct from `(missing)` |
| Object-to-array and scalar type changes | One change at `(root)` |
| Keys with `/`, `~`, and an empty key | Escaped paths `/a~1b~0c` and `/` |
| `__proto__` and `constructor` keys | Own keys compared without inherited values |
| HTML in a JSON string | Displayed as text; no image element created |
| Empty Before input and invalid After input | Error identifies and focuses the input; old results hidden |
| Keyboard | Tab from After input reaches Compare; Enter runs the comparison |
| 375-pixel viewport | Inputs stack in one column; page has no horizontal overflow |
| TIL index return link | Opens the local index |
| Browser console | No warnings or errors during these checks |

Static checks passed for 15 file links, the embedded JavaScript syntax, the
full MIT license notice, and the absence of external assets.

The source has no external assets, network calls, or storage calls. Direct
`file://` use was not verified: browser policy blocked that navigation. HTTP
preview checks passed. Offline browser behavior and assistive technology output
were not checked directly.

To repeat the main check, open the tool and select **Load sample**. Expect
three differences: `/draft` removed, `/published` added, and `/tags/1` changed
from `"tools"` to `"browser"`.

## Limits

- Object key order and formatting are ignored. Array order is significant.
- Array insertion is compared by index; it can cause multiple changes. This
  tool does not find moved elements or produce a JSON Patch document.
- Added or removed containers and type changes produce one row at their path.
- JavaScript number precision applies. Large integers can lose precision.
  Duplicate object keys retain only the last value from `JSON.parse`.
- Large or deeply nested input can exceed browser memory or call-stack limits.
- The tool needs a current browser with `Object.hasOwn` support and JavaScript
  enabled. It has no external dependencies. It works offline and makes no
  network requests. It does not store input.

## Sources

- [RFC 8259: JSON](https://www.rfc-editor.org/rfc/rfc8259) defines objects as
  unordered collections and arrays as ordered sequences.
- [RFC 6901: JSON Pointer](https://www.rfc-editor.org/rfc/rfc6901) defines path
  segments and their escaping.
- [MDN: JSON.parse](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse)
  documents parsing and number precision.
- [MDN: Object.hasOwn](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwn)
  documents own-property checks.

The tool is original code for this repository. No third-party code was copied.
