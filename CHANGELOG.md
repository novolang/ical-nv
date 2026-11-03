# Changelog

All notable changes to ical-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.0 — 2026-11-03

### Fixed

- `icalparse.parse` refuses components nested more than 32 deep with `IcalMalformedLine`.

This release requires novo 0.23.0 or later.

## 0.1.0 — 2026-10-11

**The bodies, and every suite green.** The interface release published
the design; this release is that design with nothing left as a
`todo()`. No signature, effect row or doc block moved, and the five
suites — 43 tests — pass, in the directory run and one file at a time.

### Added

- `icalerror` — `message`, `code`, `is_fatal` and `line_of`, over all
  ten refusals. `line_of` answers the logical line for the two faults
  that have one and zero for every other, which is what lets a caller
  print a complaint about a file rather than about a line.
- `icalline` — `parse_line`, `print_line`, `param`, `line` and
  `param_value`; `fold` counting octets and cutting only on a
  character boundary; `unfold` accepting a bare LF as a line break,
  because half the files in the world are written with one;
  `escape_text` and `unescape_text`, both byte scans that keep a
  backslash before anything else as written; and `split_values`
  splitting on unescaped commas only.
- `icalvalue` — all fourteen types parsed and printed, the three
  DATE-TIME forms kept as written rather than normalised, the `VALUE`
  parameter honoured and checked, and the RFC property tables behind
  `default_kind` and `allowed_kinds`. An absent or refused text is
  `IcalBadValue("", kind, raw)` — a complaint, not a refusal.
- `icalcomp` — the tree, with `value_of` beside `raw_of`: a property
  read from a file carries the typed value AND the text it was
  written with, which is what keeps an `X-` property's value intact
  through a round trip. `with_property` and `with_child` clone, so
  they are "the same component with one more" rather than an append
  into the caller's list.
- `icalevent` — the five typed views, with the component each was read
  from travelling inside it; `end_exclusive` computing RFC 5545
  § 3.6.1's default (one day for a date-valued start, zero for a timed
  one) and refusing only the `DTEND`-and-`DURATION` pair; `last_day`
  converting for the renderer; and `recurrence_of` assembling
  `DTSTART`, `RRULE`, `RDATE` and `EXDATE` into an rrule-nv set in the
  order § 3.8.5 fixes.
- `icalparse` — `parse`, which builds the tree, keeps a property whose
  value did not parse with its text, and answers the calendars beside
  every complaint; `parse_strict`, which answers the first complaint as
  the refusal; `print`, deterministic and CRLF-separated, folding at
  the width it is given; `check`, running the required properties of
  every component, the `VERSION` value, the `DTEND`/`DURATION` rule and
  the end-before-start rule over a built tree; and `calendar`, which
  starts a conformant one.
- `tests/ical_edge_tests.nv` — the supplementary suite, 24 tests, for
  the arms the four suites beside it leave unvisited: every refusal's
  sentence and code, both halves of each of the fourteen value types,
  the fold that cuts only on a character boundary, the arithmetic that
  runs off the calendar, and the five faults that stop a parse.
  `publish` measures 99% of 942 instrumented lines over the five.

### Changed

- The six `x == false` comparisons in the suites are `not x`. They are
  pre-existing — the same count on every file before this release — and
  `novo.lint`'s `redundant-bool` suggested each one; no predicate
  changed.

### Known

- **`check` does not require `DTSTART` in a `VEVENT`.** RFC 5545
  § 3.6.1 makes it required unless the enclosing object carries
  `METHOD`, and that condition lives on the parent component, which
  `check` does not thread through its recursion. `UID` and `DTSTAMP`,
  which are unconditional, are checked.
- **`icalparse.parse` refuses a property line that sits outside any
  component** (`IcalMalformedLine`, "a property outside any component")
  rather than complaining: there is no component to keep it on, and
  dropping it silently is how a headerless file loses its first line.
  The `parse` doc comment's list of fatal faults names the other three.
- **No time zone is resolved**, unchanged from the interface release: a
  `TZID` is carried as written and a `VTIMEZONE` as its components.
- **A component with no `DTSTART` reads `start` as the empty text
  value**, and its length is zero. Nothing invents a date for it, and
  `end_exclusive` answers the same empty value back.
- **A value that parsed prints canonically**, so a `RECUR` written with
  lower-case names comes back upper-cased and a fold point may move.
  This is the round trip the README's rule 17 states; a caller that
  must reproduce the original keeps the original.
- **Eight lines under `src/` cannot be reached and are excused** with
  `// cov: skip` and the reason beside each: the three `arith.between`
  overflow arms, which need two instants further apart than any pair of
  `CivilDateTime`s can be, and five arms — in `default_end`,
  `one_datetime` and `one_period` — that the call above them has
  already decided. The publish lists them rather than hiding them.

## 0.0.2 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- calendar-nv: `^0.0.2` to `^0.2.0`.
- rrule-nv: `^0.0.1` to `^0.1.0`.

## [0.0.1] — 2026-09-17

**The interface, published before anyone implements it.** Every public
type and function carries its full signature, its effect row and its
doc comment; every body is `todo()`; the release is recorded
`implemented = false`.

### Added

- `icalvalue` — the load-bearing interface, and it is that **a
  property value is not a string**. RFC 5545 section 3.3 defines
  fourteen value types and section 3.2.20 lets a `VALUE` parameter say
  which of them a property carries. The property everybody meets is
  `DTSTART`: `DTSTART;VALUE=DATE:20260105` is an all-day event on the
  5th and `DTSTART:20260105T090000` is an event at nine in the
  morning. A library that kept both as `Str`, or widened both to a
  date-time at midnight, cannot tell them apart — and the two are
  rendered differently, sorted differently, and have different end
  dates. So `IcalValue` is an enum with one arm per type, the `VALUE`
  parameter is honoured, and a property carrying a type it may not
  carry is `IcalValueKindMismatch` rather than a coercion. A DATE-TIME
  carries its FORM as well, because section 3.3.5 gives it three —
  floating, UTC, and a local wall time with a `TZID` — distinguished
  in the text by one letter and a parameter, which is why every
  calendar implementation has read one as another.
- `icalevent` — **`DTEND` is exclusive, and `end_exclusive` is the
  name of the call.** RFC 5545 section 3.6.1 makes it the
  non-inclusive end, and for an all-day event that is the single most
  common bug in calendar software: a one-day event on 2026-01-05 is
  written `DTEND;VALUE=DATE:20260106`. A reader that renders `DTEND`
  as the last day shows the event on two days; a writer that emits the
  last day produces an event everybody else shows one day short.
  Neither raises anything, because each round-trips its own mistake.
  So the name says which convention it answers, `last_day` is
  published beside it for the renderer that wants the other one, and
  section 3.6.1's default for an event with neither `DTEND` nor
  `DURATION` is computed here rather than left to every caller. A
  component carrying both is not refused — the events still want
  reading — but `end_exclusive` and `duration_of` are, because
  answering either would be choosing for the caller.
  `recurrence_of` assembles `DTSTART`, `RRULE`, `RDATE` and `EXDATE`
  into an rrule-nv set in the order section 3.8.5 fixes, so nobody
  re-implements it and nobody forgets that exclusion comes last.
- `icalline` — folding is counted in OCTETS and cut only on character
  boundaries. A character count produces lines of up to 300 octets,
  which a strict reader refuses; an octet count that cuts anywhere
  splits a UTF-8 character in half. `unfold` is deliberately not the
  inverse of `fold`: it removes a CRLF and one space wherever it finds
  them, so a value refolded at a different width unfolds to the same
  text, which is what makes the round trip value-preserving rather
  than byte-preserving. The escaping of section 3.3.11 is a separate
  call from the parse, and `split_values` comes BEFORE `unescape_text`
  because the other order cannot tell an escaped comma from a
  separator — an unescaped comma does not corrupt the file, it turns
  one description into two with nothing raised.
- `icalcomp` — the component tree is published, and every property
  keeps its raw text beside its typed value. A caller that only ever
  saw `IcalEvent` could not read the property its server puts the
  meeting URL in, and dropping `X-` properties is how a round trip
  loses somebody's data.
- `icalparse` — a read answers the calendars AND the complaints.
  Almost every `.ics` file in the world is wrong about something; a
  reader that refused all of them would be unusable and one that
  reported none would leave its caller unable to tell a clean import
  from a lossy one. `Err` is kept for the three faults that stop the
  parse, and `parse_strict` is the other reader, for a caller checking
  its own output. `IcalRead.calendars` is a LIST, because a stream may
  hold more than one iCalendar object and a parser that returned the
  first drops the time-zone definition that came with the invitation.
- `icalerror` — ten refusals, with `is_fatal` dividing what stops a
  read from what is merely non-conformant, and both the logical and
  the physical line number on the faults that have one.

### Known

- `novo test` is red, and that is the release's expected state: every
  assertion in the API suite reaches `not implemented:
  ical-nv.<module>.<fn>`, and the suites that build a date reach
  calendar-nv's own `todo()` first, because calendar-nv 0.0.2 is an
  interface too.
- **`rrule-nv` is a PATH dependency in this staged tree.** `novo pkg
  publish` refuses a path — a tarball carrying one sends every
  consumer to a directory that is not on their machine — so the
  manifest line becomes `rrule-nv = "^0.0.1"` before the publish, and
  rrule-nv is published first. Under the caret rule `^0.0.1` pins
  exactly 0.0.1.
- **No time zone is resolved.** A `TZID` is carried as the identifier
  the calendar was written with, and a `VTIMEZONE` is carried as its
  components. Turning a zoned wall time into an instant is tz-nv's
  job, and folding it in would make this package untestable without a
  zone database.
- **Nothing here reads a clock.** A `DTSTAMP` is a value the caller
  supplies, which is what makes a generated calendar byte-identical
  between two runs of a test.
