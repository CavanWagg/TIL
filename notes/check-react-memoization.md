# Check React memoization across a parent render

Date: 2026-12-11
Topics: React, memoization, React DevTools, Object.is, JavaScript

## Problem

A parent component calculates an array or object and passes it to a child.
Check whether the child receives the same reference after the parent renders
with unchanged calculation inputs. Equal contents alone do not show that the
reference was reused.

In this example, `EdiTable` supplies `columnDefs` to `ConfiguredTable`.
The `loading` prop does not determine the column definitions. Change that prop
to request a parent render, then compare the references before and after.

## Technique

Open the application with React DevTools available. Keep the same page and
component instance mounted throughout the check. Do not reload the page or edit
the source during the check.

1. In the **Components** tree, select the EDI `ConfiguredTable`.
2. Under **Props**, open the context menu for the `columnDefs` value. Select
   **Store as global variable**. Use the variable name shown in the Console;
   this example calls it `temp1`.
3. Select its parent, **`EdiTable`**, in the Components tree.
4. Under **Props**, edit `loading` from `false` to `true`. This requests an
   `EdiTable` render and may show the grid's loading overlay. Confirm that
   `EdiTable` rendered, for example with a React DevTools Profiler recording.
5. Select the same `ConfiguredTable` again. Store its current `columnDefs`
   value as another global variable, called `temp2` in this example.
6. Compare the two values in the Console:

   ```js
   Object.is(temp1, temp2)
   ```

7. Restore `EdiTable`'s `loading` prop to `false` after the comparison.

Use the actual variable names from DevTools if they differ from this example.
Store the values themselves. Do not copy them as JSON or create copies with
spread syntax.

With effective column memoization and unchanged dependencies, expect `true`:
both variables refer to the same array. A result of `false` means the array
reference changed. Check for a new array calculation or a changed memo
dependency, including object or function dependencies created during render.

Edit `EdiTable`'s prop to exercise the component that calculates the columns.
Editing `ConfiguredTable`'s props directly only exercises the child and does
not test the parent's calculation.

For objects and arrays, `Object.is` compares references. Two separate arrays
with equal contents return `false`. This small example shows the distinction:

```js
const temp1 = [{ field: 'ediId' }];
const temp2 = temp1;
const temp3 = [{ field: 'ediId' }];
console.log(Object.is(temp1, temp2)); // true
console.log(Object.is(temp1, temp3)); // false
```

React's `useMemo` returns the cached result when its dependencies are unchanged.
React also uses `Object.is` to compare each dependency with its previous value.

## Verification

Checked on 2026-12-11 in Node.js v26.15.0. Ran the reference example above with
this exact command from the repository root:

```sh
node <<'JS'
const temp1 = [{ field: 'ediId' }];
const temp2 = temp1;
const temp3 = [{ field: 'ediId' }];
console.log(Object.is(temp1, temp2));
console.log(Object.is(temp1, temp3));
JS
```

Observed output: `true`, then `false`.

Static checks passed for the required note sections, entry order in both
indexes, local index links, and the GitHub note URL targets. The diff review
found no whitespace errors.

The `EdiTable` application was not available in this session. The DevTools
procedure, parent render, loading overlay, and application reference result
remain unverified. To complete the application check, perform the Technique
steps and record the browser, React and DevTools versions, confirmed parent
render, and `Object.is` result.

## Limits

- The application must expose the component props in React DevTools and allow
  prop editing. DevTools labels and generated variable names can differ.
- `loading` must be independent of the column calculation. All actual memo
  dependencies must remain unchanged during the check.
- A `true` result shows reference stability for the observed render. It does
  not prove that `useMemo` caused it, that the calculation was skipped, or that
  the array contents were not mutated. It does not measure render speed.
- A remount, reload, or source edit can invalidate the comparison. React can
  discard a `useMemo` cache; it is a performance optimization.
- This check needs the running application and React DevTools. Network access
  depends on the application. The Console comparison makes no network request.

## Sources

- User-supplied EDI debugging notes provide the `EdiTable`, `ConfiguredTable`,
  `loading`, and `columnDefs` example and the parent prop change procedure.
- [React: useMemo](https://react.dev/reference/react/useMemo) documents cached
  results, dependency comparison, and cache limits.
- [React Developer Tools](https://react.dev/learn/react-developer-tools)
  documents component inspection, prop editing, and the Profiler panel.
- [MDN: Object.is](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/is)
  documents reference comparison for objects.

The reference example was written for this note. No third-party code was copied.
