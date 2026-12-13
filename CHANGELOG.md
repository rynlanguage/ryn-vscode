# Changelog

## 0.1.2

- Ryn icon (from ryn-lang.xyz) for the extension and for the `ryn` language, plus a **Ryn** file
  icon theme so `.ryn` files show the Ryn icon in the Explorer (select it under
  Preferences: File Icon Theme).
- Completion, hover and signature help for the built-in `Vec` methods, including the combinators
  `map`, `filter`, `fold`, `any`, `all`, `for_each`, `find`, `take_first`, `skip`, `take_while`,
  `enumerate`, `zip`, `sum`, `min_by`, `max_by` and `sort_by`; combinators are also highlighted
  as built-ins, and lambda parameters (`x => ...`, `(a, x) => ...`) are highlighted as parameters.
- Lazy iterators: `v.iter()` with `next()`/`collect()` and the lazy adapters `map`, `filter`,
  `take_while`, `take_first`, `skip`, `enumerate` and `zip` complete, hover and show signature
  help like the eager combinators.

## 0.1.0

- Syntax highlighting, snippets, completion, hover, signature help, go to definition, outline, and `ryn check` diagnostics for Ryn 0.1.0 and Rynix 0.2.0.
