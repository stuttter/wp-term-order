# Changelog

## 2.3.2

- Declare compatibility with WordPress 7.2.

## 2.3.1

- Remove the custom term-order column and schema version during deliberate uninstall on single-site and multisite installations.
- Preserve shared term metadata and stop plugin deletion when database cleanup cannot be completed.

## 2.3.0

- Require PHP 7.4 and WordPress 6.4 or newer.
- Declare compatibility with WordPress 7.1.
- Add hierarchical drag and drop with a live placement preview and horizontal depth selection.
- Add per-post term ordering to the block editor and Classic Editor.
- Preserve explicit term query ordering.
- Correct metadata ordering across nested and consecutive term queries.
- Strengthen hierarchy validation and batched sibling reordering.
- Add automated regression tests and contributor tooling.

## 2.2.0

- Harden term reordering requests with nonce and capability checks.
- Improve validation, escaping, translation, and taxonomy-aware queries.
