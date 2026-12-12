# Typing assertions

These files are checked by `mypy` and `pyright`, not run by `pytest`.

`src/coheriq/py.typed` promises downstream type checkers that the decorators
preserve the signature of what they decorate. That promise lives entirely in
`TYPE_CHECKING`-only `@overload` blocks, so no runtime test can observe it --
only a type checker can.

`tox -e lint` is what runs them. The directory is named in `addopts` as
`--ignore`, following the convention already used by `coverage_startup/` and
`spawn_isolation/`, so pytest never collects it.

Two instruments appear here, and the difference matters:

- **Annotated assignment** (`f: Callable[[int], str] = ...`) checks signature
  compatibility structurally. This is what tests signature preservation.
- **`assert_type`** compares types *nominally*. It cannot be used against a
  `Callable[...]` literal, because mypy reports a decorated function as
  `def (xs: list[float]) -> list[float]`, which is not the same type as
  `Callable[[list[float]], list[float]]` even though the two are mutually
  assignable.

Negative cases are spelled as `# type: ignore[code]`. Mypy's
`warn_unused_ignores` and pyright's `reportUnnecessaryTypeIgnoreComment` each
report an ignore that is no longer needed. So if a construct that should fail
stops failing under either checker, lint fails.
