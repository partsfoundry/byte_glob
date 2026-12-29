# byte_glob

[![check](https://github.com/partsfoundry/byte_glob/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/partsfoundry/byte_glob/actions/workflows/ci.yml?query=branch%3Amain)
[![proofs](https://github.com/partsfoundry/byte_glob/actions/workflows/proofs.yml/badge.svg?branch=main)](https://github.com/partsfoundry/byte_glob/actions/workflows/proofs.yml?query=branch%3Amain)
[![license](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](https://github.com/partsfoundry/byte_glob#license)
[![minimum Rust version](https://img.shields.io/badge/rust-1.85%2B-blue.svg)](https://github.com/partsfoundry/byte_glob/blob/main/Cargo.toml)

An `fnmatch(3)`-style matcher for one file name. A pattern and a name go in, a `bool` comes out. It
is a total function on two byte strings: `no_std`, no allocation, no `unsafe`, no dependency, a cost
bound a caller can compute before matching, and seven Kani proofs of its corners.

Three things a caller does not guess:

- Bytes, not characters. The match follows `fnmatch(3)` in the C locale with `FNM_PERIOD`, so
  `?` matches one byte, which is half of a two-byte UTF-8 character. With case significant, it
  differs from glibc's `fnmatch(3)` in these known ways:
  - No POSIX (Portable Operating System Interface) character classes: `[[:digit:]]` does not
    match `7`.
  - No collating symbols: `[[.a.]]` does not match `a`.
  - No equivalence classes: `[[=a=]]` does not match `a`.
  - A trailing backslash is a literal byte: `a\` matches `a\`, where glibc matches nothing.
  - Inside brackets, `[.` and `[=` are ordinary members: `[a[.]` and `[a[=]` match `a`, where
    glibc does not.
  - An unterminated `[` stays literal before a final `-`: `[a-` matches `[a-`, where glibc
    matches nothing.
  - After a leading `*?`, a bracket expression can match a `.` that is the second byte of the
    name: `*?[.]txt` matches `a.txt`, where glibc with `FNM_PERIOD` does not.
- One name, not a path. `/` is an ordinary byte, so `matches(b"*.txt", b"dir/notes.txt")` is
  `true`. A caller that matches a path splits it first. Recursive descent (`**`) belongs to the
  layer that walks directories, because descending is an authority, not a match.
- A leading `.` needs a literal `.` by default (`LeadingDot::Special`), the reading that grants less.
  `*` does not match `.config`; `[.]config` does not either, because a bracket expression is a
  wildcard however few members it has. `.` and `..` are ordinary names to the matcher, so `.*`
  matches both. The layer that enumerates a directory decides whether to offer them.

A malformed pattern means itself: an unterminated `[` is a literal `[`, and a trailing `\` is a
literal `\`. There is no error case, because a pattern comes from outside and an error path for
every typo is a cost. There are no `**`, no zsh-style qualifiers (they need type, time and size per
candidate, which is more authority than listing a directory) and no POSIX classes.

## The contract

- `matches(pattern, name)` and `matches_with(pattern, name, options)`: does the pattern match the
  name. `MatchOptions` holds the rules, and `MatchOptions::new()` and `MatchOptions::default()` are
  both what `matches` uses. `with_leading_dot(LeadingDot::Ordinary)` treats a leading `.` as any
  other byte, and `with_case(Case::AsciiInsensitive)` lets an ASCII letter match either case.
- `Pattern::new(pattern)`: a pattern prepared once for many names. `Pattern::matches` and
  `Pattern::matches_with` give the same answers as the functions above. The part after the last
  `*` matches a fixed number of bytes, so a prepared pattern tests it against the end of the name
  before any backtracking.
- `has_magic(pattern)`: is the word a pattern at all. False means the pattern names exactly one
  file.
- `match_steps(pattern, name, options)` and `step_bound(pattern_length_bytes, name_length_bytes)`:
  the cost of a match, and the most it can be, computed from the two lengths alone. `match_steps`
  returns a `MatchOutcome` whose `matched` is the answer and whose `steps` is at most `step_bound`;
  the exact count is not promised across versions.

Syntax: `*` any run of bytes, `?` one byte, `[abc]` a set, `[a-z]` a range, `[!abc]` or `[^abc]` the
complement, `\x` the byte `x`, anything else itself.

## EXAMPLES

```rust
use byte_glob::{matches, matches_with, has_magic, Case, LeadingDot, MatchOptions, Pattern};

assert!(matches(b"*.txt", b"notes.txt"));
assert!(!matches(b"*", b".hidden"));
let ordinary = MatchOptions::new().with_leading_dot(LeadingDot::Ordinary);
assert!(matches_with(b"*", b".hidden", ordinary));
assert!(matches(b"*.txt", b"dir/notes.txt")); // one name: `/` is a byte

let folded = MatchOptions::new().with_case(Case::AsciiInsensitive);
assert!(matches_with(b"*.txt", b"NOTES.TXT", folded));

let logs = Pattern::new(b"*.log"); // one pattern, many names
assert!(logs.matches(b"server.log"));
assert!(!logs.matches(b"server.txt"));

assert!(has_magic(b"*.txt"));
assert!(!has_magic(br"a\*b"));
```

## What is proven

Seven Kani harnesses (`src/verification.rs`), each with a falsification patch that turns it red.
They quantify over every byte value of patterns and names up to three bytes (2^48 pairs per
harness) but not over length: four bytes each did not finish. Matching is total under both dot
rules. The step count never exceeds `step_bound`. A pattern with no magic matches exactly itself.
`*` and `?` have their base meanings. The dot rule touches only names that start with a dot. A
negated class is the exact complement of its class. Under the case fold, every element of up to
five pattern bytes reads a name byte and its lowercase alike. The length-independent claims are
host tests. One is an exhaustive cross-check against a naive matcher over every pattern of up to
five bytes and every name of up to three. Another holds a 100,000-byte adversarial run under the
bound. A third checks that a prepared `Pattern` gives `matches_with`'s answer for every pattern of
up to four bytes and every name of up to three, under every rule.

## How it avoids blowup

The matcher keeps exactly one backtrack point, the most recent `*`, which is the algorithm
`fnmatch` implementations use to avoid the exponential split a recursive matcher tries. A retry
position advances monotonically, so a match makes at most `name_length_bytes + 1` backtracks, and
between two of them the name position plus the pattern position strictly increases. The work is
polynomial in the two lengths with no term in the number of `*`s. `has_magic` and `Pattern::new` are not
counted by `match_steps` or `step_bound`: each decodes a `[` by scanning to its closing `]`, so `n`
unterminated brackets cost about `n * n / 2` byte reads, about 8.4 million for 4,096 of them. A
caller that budgets work by `step_bound` alone also caps the pattern's length.

`cargo bench` runs the three shapes that make a backtracking matcher blow up (ten stars and no
match across 4,096 bytes, a star before a 63-byte tail, 256 unterminated brackets) and one
ordinary pattern. For each it prints the time a match takes, its step count beside `step_bound`,
and the time a step takes, so a step that got slower shows where the count cannot. It then prints
the time the same match takes through a `Pattern` prepared beforehand. The times
belong to the machine that runs it, so this README states none.

## Corners

Every row is a place a real implementation has been wrong, and a test pins it.

| input | answer | why |
|---|---|---|
| `[foo` | literal `[foo` | no closing `]`, so it was never a bracket expression |
| `[]]` | matches `]` | `]` right after `[` or `[!` is a member |
| `[a-]` | matches `a` and `-` | a `-` with nothing after it is a member, not a range |
| `[-a]` | matches `-` and `a` | the same rule at the other end |
| `[z-a]` | matches nothing | a reversed range is empty, the answer that cannot grant more |
| `[\]]` | matches `]` | a backslash escapes inside brackets too: POSIX.1-2024 Shell and Utilities 2.14.1 leaves that unspecified for the shell only, and OpenBSD `fnmatch.c` honors it |
| `a\` | matches `a\` | a trailing backslash has nothing to escape |
| empty pattern | matches only the empty name | |
| `[[:alpha:]]` | matches `a]`, `:]`, ... | no POSIX classes: the class `[[:alpha:]` then a literal `]` |

## Building and testing

You need a Rust toolchain at or above the minimum version at the foot of this page (`rustup` is the
usual way to get one) and a git checkout. From the crate root:

- `cargo build` and `cargo test` run on the host and need nothing else. The tests are unit tests
  and doctests.
- The crate also builds for bare metal. Add the three targets with `rustup target add
  x86_64-unknown-none aarch64-unknown-none-softfloat riscv64imac-unknown-none-elf`. Then run
  `cargo build --lib --target <target>` for each.
- To check the minimum Rust version, install it with `rustup toolchain install 1.85` and run
  `cargo +1.85 test`.
- `cargo bench` runs the shapes described under "How it avoids blowup".

### Proofs

The proofs need Kani 0.68.0, which `rustup` does not install. Run `cargo install --locked
kani-verifier --version 0.68.0`, then `cargo kani setup`. The setup step downloads a model checker,
so it needs network access.

`cargo kani` runs the seven harnesses one after the other. It takes about 17 minutes on one core
and needs 8 to 9 gigabytes of memory at its peak. `cargo kani -j 3 --output-format=terse` runs three at a
time; Kani accepts `-j` only with the terse output, and each harness running adds to the memory
peak. To run one harness, name it by its path in the crate, `verification::<harness>`, as in
this example.

```sh
cargo kani --harness verification::star_matches_anything_and_question_matches_one_byte
```

The table lists the harnesses and the time each takes alone.

| harness | time |
|---|---|
| `matching_is_total` | about 3 minutes |
| `the_cost_never_exceeds_the_bound` | about 4 minutes |
| `no_magic_means_the_pattern_is_its_own_only_match` | about 1 minute |
| `star_matches_anything_and_question_matches_one_byte` | a few seconds |
| `the_dot_rule_only_touches_names_that_start_with_a_dot` | about 6 minutes |
| `a_negated_class_is_the_exact_complement_of_the_class` | about 3 minutes |
| `the_case_fold_ignores_the_case_of_the_name` | about 10 seconds |

A passing run ends with `VERIFICATION:- SUCCESSFUL` for each harness and then `Complete - 7
successfully verified harnesses, 0 failures, 7 total.` Before that it prints the following, all
of which are expected on a passing run:

- `warning: use of an unstable feature`, about `#![feature(register_tool)]`, which Kani requests
  itself on the command line.
- `warning: Found the following unsupported constructs:` naming `caller_location` and `foreign
  function`, and adding that verification will fail if one of them is reachable. Neither is
  reachable from these harnesses; if one were, the run would end in failure, not success.
- A list of checks, some with `Status: UNREACHABLE`, and lines such as `aborting path on assume(false)`. They are the solver's own reports.
- Passing checks whose descriptions name a failure, such as `attempt to multiply with overflow`.
  The description says what the check rules out, and `SUCCESS` says it cannot happen.

### Falsification records

Each harness has a falsification patch in `falsifications/`, named after the harness's path with
dots: `verification.<harness>.patch`. The patch breaks the code the harness checks, and its opening
text says how and which assertion should fail. To check one:

1. Apply it from the crate root: `git apply
   falsifications/verification.star_matches_anything_and_question_matches_one_byte.patch`.
2. Run that harness alone, as above.
3. The run ends `VERIFICATION:- FAILED`, and among the failed checks is the harness assertion the
   patch names, printed with its message, for example
   `` `?` did not match exactly the one-byte names ``. The patch that makes matching loop forever fails an unwinding assertion instead, as
   its text says.
4. Revert it with `git checkout -- src` before the next.

### Fuzzing

The fuzz target `byte_glob_matches` checks the matcher against a separately written one. It needs
a nightly toolchain and cargo-fuzz (`cargo install --locked cargo-fuzz`). The repository tracks the
starting inputs in `fuzz/corpus/byte_glob_matches`. A run writes the new inputs it finds into the
first directory it is given, so give it a scratch directory first and the tracked corpus second.
Bound the run with libFuzzer's `-max_total_time`, in seconds:

```sh
mkdir -p "$TMPDIR/byte_glob"
cargo +nightly fuzz run byte_glob_matches "$TMPDIR/byte_glob" fuzz/corpus/byte_glob_matches -- -max_total_time=60
```

The run then leaves the tracked corpus as it was. A crash input lands in `fuzz/artifacts/`, which git
ignores, and the run prints its path. A run given no directory writes into the tracked corpus;
`git clean -n fuzz/corpus` lists what it added and `git clean -f fuzz/corpus` removes it.

## BUGS

- The harnesses do not quantify over length.
- `Pattern` has no Kani proof. Comparing it with the plain match ran out of memory past 28
  gigabytes even with patterns and names of two bytes. It rests on an exhaustive host test of
  every pattern up to four bytes and every name up to three, under every rule, and on the fuzz
  target.

## Minimum Rust version

Rust 1.85, the first release with the 2024 edition, which the crate uses.

## License

Licensed under either of MIT (LICENSE-MIT) or Apache-2.0 (LICENSE-APACHE), at your option.
