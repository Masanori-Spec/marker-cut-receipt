# MarkerCutReceipt 1.0

[配布ZIPをダウンロード](./MarkerCutReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Review context-based text splitting before a report handoff loses a line or
shifts its output file numbering.**

GNU csplit can split a report at named marker lines, copy or skip sections,
apply signed offsets, suppress the line at a boundary, and elide empty
pieces. These settings interact. On GNU coreutils 9.7, an offset of +1 with
--suppress-matched can discard the first payload line after the marker,
even if the user meant to remove only marker lines. A negative offset can
discard a preceding payload line and leave the marker. Empty-file elision
changes the sequence of output filenames.

MarkerCutReceipt accepts explicit original-line membership for every intended
piece, plus an explicit omitted-line list. It predicts the current profile,
searches permitted global flags and marker-specific offset/copy/skip choices
for an exact minimum-change plan, and reports the matched line, actual split
boundary, and suppressed line separately. It writes separate review files,
including the intentionally omitted lines, so the original can be restored
byte for byte. Optional verification uses actual GNU csplit twice: original
bytes and line-tagged synthetic-equivalent input, checking both file contents
and original-line identities (even when payload lines are identical).

No cloud/API/account, no external dependencies for planning, no source edits.
The software does not infer which business lines may be discarded.

## Quick start

Python 3.10+, standard library only. Installed GNU csplit required only for
--native-check and native test fixtures; version 9.7 verified on Linux. Use
the trusted existing GNU implementation in your environment.

    python marker_cut.py inspect examples/01-positive-offset/source.txt
    python marker_cut.py plan examples/01-positive-offset/source.txt examples/01-positive-offset/contract.json --native-check --emit reviewed
    python marker_cut.py plan examples/01-positive-offset/source.txt reviewed/repaired-contract.json --native-check
    python marker_cut.py restore reviewed restored.txt

The first example starts with these seven lines:

    intro
    MARK
    item1
    item2
    MARK
    item3
    trail

The initial +1 offset with suppress enabled yields line IDs [1,2], [4,5],
[7], losing original 3 and 6. The intended pieces are [1], [3,4], [6,7],
omitting only 2 and 5. Changing the marker's offset to zero is sufficient.
The pinned contract reports matches and cost [0,0]. Restore reassembles
both the retained and omitted lines and checks the exact source SHA-256.

Other examples demonstrate negative offsets, empty first piece, terminal
skip to exhaustion, finite skip, required match missing, incomplete final
LF, numerous empty pieces, empty source, literal dots and changed patterns.
All 36 fixtures have invented inputs, an inspection, explicit contract and
plan. Feasible fixtures include generated review pieces, omitted lines,
profile, restoration, and a pinned recheck. Blocked fixtures have no emitted
folder. An empty copy or zero-length file is an actual result, not absent by
definition.

## Contract

Run inspect for exact source SHA-256 and 1-based original line IDs. The
contract has this form (replace the hash with the inspection result):

    {
      "format": 1,
      "source_sha256": "<exact source digest>",
      "current": {"suppress":true,"elide":false},
      "allowed": {"suppress":[true,false],"elide":[false]},
      "patterns": [
        {"id":"Marker","marker":"MARK","repeat":"*",
         "current":{"offset":1,"action":"copy"},
         "allowed":[
           {"offset":1,"action":"copy"},
           {"offset":0,"action":"copy"},
           {"offset":-1,"action":"copy"}]}
      ],
      "expected": {
        "pieces":[[1],[3,4],[6,7]],
        "omitted":[2,5]
      }
    }

- suppress represents --suppress-matched; elide represents -z. Choices
  apply to the entire invocation, not individual patterns. The current
  flag must be in its allowed list.
- Each pattern matches an entire line by a literal, simple ASCII marker.
  Dots are escaped in the generated basic regular expression. The pattern
  order and marker text stay fixed. Options contain a signed integer offset
  (-8..8) and action copy (slash pattern) or skip (percent pattern).
- repeat is the number of extra applications (0 means once), 0..64;
  "*" is permitted only for the last marker and repeats to exhaustion.
  Terminal skip discards the remainder. Finite attempts without a match
  are errors. Repeated or later searches continue from the scanning cursor,
  which can differ from the first unconsumed line after a negative offset.
- expected.pieces is an ordered array of exact 1-based source line ID arrays.
  Each nonempty piece must be contiguous, strictly ordered across pieces.
  [] identifies an empty output slot. expected.omitted lists intentionally
  omitted original line IDs, sorted and unique. Together they must form an
  exact partition of every source line. No implicit loss is allowed.
- ID names are unique simple ASCII identifiers. The digest pins the exact
  original bytes; inspect again after editing the source.

## Algorithm and evidence

The line-preserving input cursor marks the first unconsumed source line.
A separate search cursor is the last examined/removed line. For each
literal marker match at original line m, the split point is m+offset.
Consume the span from the first unconsumed line up to that point
(exclusive). Copy spans become pieces unless emptied by elision; skip spans
become omissions. With suppression enabled, discard the next available line
at that point, if present. Advance the scan cursor according to the offset
and consumed line positions. This model is intentionally limited to the
literal whole-line pattern class. Terminal "*" on exhaustion consumes the
tail according to its final copy/skip action; a finite final tail is copied.

The exact optimizer enumerates allowed common flag pairs and processes
pattern options in order by dynamic programming. Its state is the first
unconsumed line, search cursor and next expected piece index. During a
transition it checks every emitted piece against the exact expected original
IDs and each omission against the explicit omit list. Since all earlier
lines have been consumed, future feasibility and cost depend on this state;
the worse prefix for the same state can be discarded without losing an
optimum. The final expected partition guarantees there are neither extra
lines nor missing unapproved lines.

Objective in order:
1. Number of individual changed knobs (each global flag, each pattern offset,
   each pattern copy/skip action).
2. Sum of absolute changed-offset distances.
3. Deterministic lexicographic flag pair (false before true) and ordered
   (offset, action) options (copy before skip).

The result is exact within the admitted finite choices and documented
line/offset semantics, not a general regular-expression interpreter or a
global optimum over arbitrary csplit commands. Capacity refusal is not
an infeasibility/optimality claim.

Receipt includes baseline/selected predicted statuses, per-pattern concrete
events (matched line, half-open 1-based consumed span, suppressed line,
copy/skip, whether a file is emitted), piece/omission identities, cost,
candidate search statistics, source/contract digests, and optional native
results. Native errors predicted by the model are checked for exit 1 with
no surviving files on both raw and tagged runs. Native success requires
actual file count, byte counts, contents and tagged identities to agree.
Tagged input replaces each original line by a unique index-bearing string
that preserves membership in every literal marker class. It does not claim
to represent arbitrary regex behavior; the separate raw run checks actual
bytes. Large line-buffer-spanning tests change relative tagged byte lengths.

## Output and recovery

New directory only:
- part-NNNN.txt: exact original bytes for each selected output piece (zero
  length is preserved for expected empty slots).
- omitted.txt: exact explicitly omitted original bytes in order.
- manifest.json: source digest, source byte and line counts, part and omitted
  line IDs, byte counts, digests, fixed paths.
- receipt.json: detailed plan, optionally native verification.
- repaired-contract.json: selected current options; allowed choices unchanged.
- profile.json: literal argv vector for actual GNU csplit, using a disposable
  file named input.txt with output prefix part- and four digits. Native
  csplit names do not include .txt; the review's separate files do.
  The optional --native-check executes this equivalent vector locally in
  an isolated temporary directory. Do not run it in a destination containing
  valued part-* files.

restore accepts the review folder, validates fixed piece filenames, no
symlink pieces, exact line counts/unique complete line coverage and hashes,
and creates a new regular output file. It checks the complete reconstructed
source byte hash before writing. This is an integrity receipt, not a digital
signature; if the manifest and its source hash are replaced, compare with
the trusted original receipt. The emitted omitted.txt is part of the
recovery, not an instruction to permanently delete data.

Exit 0: inspect, matches/repair, restore success.
Exit 2: blocked or capacity, no review folder emitted.
Exit 1: invalid/stale input, native mismatch/error, restore tamper or I/O.
Existing output files/directories are refused; originals are never written.

## Scope and limits

UTF-8 input with LF records; incomplete final LF and empty input supported.
CR/NUL, arbitrary binary, lines beyond 8,192 bytes, source >262,144 bytes or
>4,096 lines rejected. Literal ASCII markers 1..64 chars using letters,
digits, underscore, period, colon, hyphen. Pattern IDs 1..64 chars, starting
with a letter. Up to 32 patterns, 12 options per pattern, 64 additional
finite repeats. Only final "*" repeat. Offset -8..8, at most 6,145 expected
pieces. Contract/manifest 2 MiB read cap; 50,000 search states per layer,
1,000,000 transitions and 2,000,000 evaluated events. Only marker patterns:
numeric csplit patterns, unrestricted BRE, locale-sensitive matching,
custom suffix formats, and other csplit implementations/options are
outside this model. Test your own trusted GNU version and application
workflow. Actual tagged test is not a substitute for data-semantic review.

## Primary sources and portfolio difference

- [GNU coreutils manual, csplit chapter/parts of files](https://www.gnu.org/software/coreutils/manual/coreutils.pdf#page=50):
  offsets, skip patterns, repeat, file numbering, cleanup and suppression.
- [Pinned GNU coreutils v9.7 csplit.c](https://github.com/coreutils/coreutils/blob/v9.7/src/csplit.c)
  ([raw source](https://raw.githubusercontent.com/coreutils/coreutils/v9.7/src/csplit.c)):
  process_regexp, separate searched/consumed positions, boundary calculation,
  suppression after write, terminal repeat and empty-file handling. The
  model is independently authored; no upstream source or binaries are
  bundled. Native csplit directly splits files, but doesn't enforce an
  independently declared original-line membership contract, search common
  flags and offsets for a matching authorized profile, or retain omitted
  pieces for reconstruction.
- Existing portfolio:
  [EscapeWindowReceipt](https://github.com/Masanori-Spec/escape-window-receipt)
  frames ISO-2022-JP byte chunks while restoring decoder state;
  [SplitShapeReceipt](https://github.com/Masanori-Spec/split-shape-receipt)
  compares split field vectors across runtimes;
  [SeqFrameReceipt](https://github.com/Masanori-Spec/seq-frame-receipt)
  audits RS-framed JSON sequences;
  [SegmentSeam](https://github.com/Masanori-Spec/segment-seam) reviews GPX
  connectivity. This is line-identity-aware GNU csplit context segmentation
  with suppression/offset/piece numbering and reversible omitted-line
  accounting. The exact topic/name check found no direct existing match.
  No market-wide novelty or universal product comparison is claimed.

## Verification

    python -B tests/oracle.py --pure
    python -B tests/oracle.py
    python -B tests/guards.py

In a clean extraction move the examples aside before regenerating:

    mv examples examples-original
    python -B tests/fixtures.py
    diff -r examples-original examples

Independent explicit queue-consumption reference (not the planner's marker
position calculation), full Cartesian profile enumeration, actual raw and
tagged GNU csplit, and the delivered CLI were checked.

- 331 contracts; 26,156 exhaustive profiles, 619 feasible; 120 repair,
  33 matches, 178 blocked. 484 actual raw/tagged native profiles,
  including 170 expected errors.
- Dense 2,620 profiles (1,168 successful, 1,452 expected errors);
  524 actual native profiles, 298 confirmed errors. All outputs and origin
  identities matched. The 24-pattern fixture's 18,953,525,353,286,467,584
  nominal profiles used 360 DP transitions, two peak states.
- Six actual long input profiles crossing native buffering: 2,400 lines,
  155,357 bytes; 876 pieces, 8,946 returned original-line identities.
- 36 real CLI inspections/plans; 27 ready (18 repair, 9 matches); 9 blocked;
  27 actual emitted argv replays; 62 pieces, 159 emitted and 86 omitted line
  origins; 27 byte-exact restores (573 bytes) and 27 pinned rechecks.
  Guards include malformed inputs, stale hashes, lowered test search cap,
  manifest/path/content tamper and no overwrite.

Exact deterministic reports in verification/. Only the stated GNU version
and synthetic examples verified. Other versions, arbitrary regex/numeric
patterns, production logs, user devices and demand were not verified.

MIT; LICENSE.
