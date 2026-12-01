# Stranger run, 2026-12-01

The first run of this repository's stranger test, before the crate's first publication. This page
records what the stranger did, what it found, and what the README and the crate now say as a
result.

## How it was run

- A fresh agent session. Its instructions said that any project-instruction or memory text in its
  context concerned other projects and that it should ignore that text.
- Its working directory held a fresh clone of `main` from GitHub at `153bf2c`. Its instructions
  confined it to that directory and the scratch crates it wrote, and forbade reading anything
  else.
- The operator withheld the answer key by deleting `docs/stranger-test.md` and committing the
  deletion in the clone.
- Its guides were the README and the rustdoc (from `cargo doc`), and it had to report as a finding
  every other file it read. It opened no source file. It listed the repository's files to find the
  falsification patches, which the README did not locate, and ran `git apply --stat` on one.
- Task text, in short: get the crate building and its tests and proofs passing from the README;
  then, in a separate crate with a path dependency on the clone, write a program that exercises
  what the docs claim; then write up what the crate is. They also told it to say whenever it
  guessed and to write down every question it would have asked a person.
- Every cargo and Kani command ran under a 12 GiB memory cap.

## Result

| Measure | Outcome |
|---|---|
| Build | passed, `cargo build` |
| Tests | passed: 28 unit tests and 12 doctests |
| Documentation | `cargo doc --no-deps` passed, no warnings |
| Bare metal | `cargo build --lib --target <target>` passed for `x86_64-unknown-none`, `aarch64-unknown-none-softfloat` and `riscv64imac-unknown-none-elf` |
| Proofs | passed: `cargo kani`, 7 of 7 harnesses, in 17 minutes 20 seconds on one core at 7.7 gigabytes of peak memory |
| One falsification | the `?` patch applied, `cargo kani --harness verification::star_matches_anything_and_question_matches_one_byte` ended `VERIFICATION:- FAILED` with 1 of 307 checks failed, and `git apply -R` left a clean tree that verified again |
| Minimum Rust version | 1.88 passed; 1.87 was refused by the manifest; with the manifest's check overridden, 1.87 and 1.85 built and passed every test, and 1.84 could not read the manifest |
| Fuzzing | `cargo +nightly fuzz run byte_glob_matches -- -max_total_time=30`: 149,495 runs, no crash, about 200 new untracked files in the tracked corpus |
| Benches | `cargo bench` printed the four shapes the README describes |
| Its own program | 120 checks, among them every row of the corners table, an exhaustive cross-check of short patterns and names under all four option combinations, 300,000 random pairs and a 100,000-byte adversarial name; none disagreed with the docs. A `no_std` library using the crate built for the three bare-metal targets |
| Files read beyond README and rustdoc | a listing of the repository's files, to find the falsification patches, and `git apply --stat` on one |
| Installed by the stranger | nothing: Kani 0.68.0, cargo-fuzz and the three targets were already present, so the run did not test the install path |

Kani printed two warnings and still reported success: `use of an unstable feature`
(`#![feature(register_tool)]`), and `Found the following unsupported constructs: caller_location
(1), foreign function (1)`, with the note that verification fails if either is reachable.

One mistake of the stranger's own: after fuzzing it took the corpus for untracked output and
deleted `fuzz/corpus/`, 796 tracked files with it, then restored them with `git checkout`. The
README had not said that the repository tracks the corpus.

## Questions, from its write-up

1. Where are the falsification patches, and what is the procedure: apply, run which harness, expect
   what, revert?
2. How does one harness run alone, and what are the harness names?
3. Which lines of a passing `cargo kani` run can a reader ignore?
4. How long does `cargo kani` take, how much memory does it need, and can the harnesses run in
   parallel?
5. Which Kani version is the crate checked with?
6. Why 1.88 as the minimum version, when the crate builds and tests cleanly on 1.85?
7. How does one bound a fuzz run, and should one commit the inputs it writes into the tracked
   corpus or throw them away?
8. Does `has_magic` returning false ("names exactly one file") still hold under
   `Case::AsciiInsensitive`, where `a` also matches `A`?
9. Is the `Debug` output of `Pattern` stable or internal?
10. A falsified run fails with Kani's placeholder for a message formatted at run time. How does one
    tell which property broke?

## Findings, and what changed

1. The README said each harness has a falsification patch but gave no path, name, procedure or
   expected result. It now gives the directory, the naming rule and the four steps: apply, run
   that harness, what fails, revert.
2. The README did not say how to run one harness or name any. It now gives the command and lists
   all seven, with the time each takes.
3. The README did not say what a passing Kani run prints. It now lists the two warnings, the
   unreachable checks, the passing checks whose descriptions name a failure and the solver lines,
   and says why none of them means failure.
4. The README gave no cost for the proofs. It now gives the time and memory of the full run, how to
   run harnesses side by side, and that Kani then needs the terse output.
5. The README named no Kani version or install step. It now names 0.68.0 and gives the install and
   setup commands.
6. The fuzz command assumed cargo-fuzz, ran without a bound and wrote new inputs into the tracked
   corpus. The README now gives the install, a bounded run that writes into a scratch directory
   and reads the tracked corpus second, which leaves the corpus as it was, and how to clean up after
   a run that wrote into it. Crash inputs land in `fuzz/artifacts/`, which git now ignores.
7. The minimum Rust version was 1.88, though nothing in the crate needs more than 1.85, the first
   release with the 2024 edition the crate uses. It is now 1.85, checked with `cargo +1.85 test`,
   and the README gives that check and the reason.
8. The bare-metal command assumed the targets were present. The README now gives
   `rustup target add` for all three.
9. The `has_magic` rustdoc said a pattern without magic names exactly one file, which holds only
   for case-sensitive matching. It now says what such a pattern matches under
   `Case::AsciiInsensitive`.
10. Neither the crate's opening line nor `step_bound` said that `has_magic` and `Pattern::new` cost
    work outside the bound. The stranger measured 23 milliseconds for `has_magic` and 17 for
    `Pattern::new` on 4,096 `[` bytes. The rustdoc of `has_magic`, `Pattern`, `step_bound` and the
    crate, and the README, now give that cost, about `n * n / 2` byte reads for `n` unterminated
    brackets, and say a caller budgeting by `step_bound` alone also caps the pattern's length.
11. The `Pattern` rustdoc did not say whether its `Debug` output, which shows the prepared fields,
    is stable. It now says the form may change in any release.
12. The `step_bound` rustdoc deferred its argument to the README. It now gives the argument in
    full: what a step is, the number of backtracks, the work between two of them, and what the
    bound leaves out.

Question 10 needed no finding of its own. In a `no_std` crate Kani 0.68.0 prints that placeholder
even for `assert!` with a fixed message, so the harnesses now assert with `kani::assert` and a
fixed message, which Kani prints, and each falsification patch names the message its run should
fail with.
