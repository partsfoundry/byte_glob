# Changelog

Dates are UTC. One line per release, what changed and why, so a reader of the diff has the
sentence beside it.

## 0.1.0-pre.3

- Every count of bytes puts a quantity word before `_bytes`. The parameters of `step_bound`, `pattern_bytes` and `name_bytes`, are now `pattern_length_bytes` and `name_length_bytes`: each is a number of bytes in one particular pattern or name, not a slice, so the extent of that run takes `length`. No behavior changes.

## 0.1.0-pre.2

- No change to the library's behavior. The source differs from `0.1.0-pre.1` only in comments and one added test. The comments now cite the Portable Operating System Interface (POSIX) standard of 2024 and OpenBSD `fnmatch.c` for the matching rules. The test pins how a folded range of mixed case is read.

## 0.1.0-pre.1

- First version.
- Removed the public function `literal`. Nothing outside the crate's own tests, proofs and fuzz target called it. `has_magic` still tells a caller whether a pattern names exactly one file. An item removed before the first release costs no user, while one removed after it would break users. The proof of that property now reads the name through a private helper that exists only under test and Kani.
- `matches_with` and `match_steps` take a `MatchOptions` value in place of a `LeadingDot`, so a later rule is a new field rather than a new function. `MatchOptions::new()` and `MatchOptions::default()` are what `matches` uses; `with_leading_dot` and `with_case` change one rule.
- The fields of `MatchOptions` are private. `MatchOptions::leading_dot()` and `MatchOptions::case()` read the two rules, beside `with_leading_dot` and `with_case`, which change them. A later version can add a rule or store one differently without breaking a caller.
- Added `Case`, with `Case::AsciiInsensitive` for a case-insensitive match of ASCII letters, as `fnmatch(3)` does with `FNM_CASEFOLD` in the C locale. A reader of a volume that folds case needs it.
- Added `Pattern`, a pattern decoded once for matching many names. It tests the part after the last `*` against the end of the name before any backtracking, and gives the same answers as `matches_with`.
- `LeadingDot` and `Case` are `#[non_exhaustive]`, so a later rule is not a breaking change. `LeadingDot` and `MatchOutcome` derive `Hash`, so a caller can key a map on them.
- Named the struct `match_steps` returns `MatchOutcome` in place of `Outcome`, so the name says what it holds when a caller imports it alone. There is no alias of the old name, because no release carries it.
- The crate page opens with a summary and examples, and the README's examples run as doctests. The manifest names the documentation and the `no-std::no-alloc` and `filesystem` categories.
- The minimum Rust version is 1.85, the first release with the 2024 edition, which the crate uses; 1.88 asked for more than the crate needs.
- The rustdoc says that a literal under `Case::AsciiInsensitive` matches every case of its letters, and that the `Debug` output of `Pattern` is not stable. It says that `Pattern::new` and `has_magic` cost about `n * n / 2` byte reads, which `step_bound` does not count. The `step_bound` rustdoc gives its argument in full.
- The README says how to add the bare-metal targets, install Kani, run one proof, read a passing run, check a falsification patch, bound a fuzz run without touching the tracked corpus, and check the minimum Rust version.
- The proof harnesses assert with `kani::assert` and a fixed message, so a failing run names the
  property; Kani prints a placeholder for an `assert!` message in a `no_std` crate.

## BUGS

- The template's lag check guards the CI pin, not this file; a change that matters to a user of
  the crate belongs in a release line here.
