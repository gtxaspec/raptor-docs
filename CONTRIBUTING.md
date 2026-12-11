# Contributing to Raptor

Raptor is one streaming system across many SoCs: the daemons know
nothing of the vendor, and the HAL hides it. A change is judged by
whether it keeps that true and by the evidence behind it, not by its
size or how long it has been open. The standards are in
[99-dev-guide.md](99-dev-guide.md); this page is what a pull request
must carry.

## A pull request has

1. **The problem.** What goes wrong, on which camera (SoC, sensor,
   board), and how to see it.
2. **One logical change** per commit, prefixed with the component
   (`rvd:`, `ric:`, `hal:` ...).
3. **A test that fails without the change.** Behavior changes come
   test-first: unit, integration, the ric harness or a suite under
   `tests/`. Say which test fails on `main` and passes with the change.
   A new warning or counter needs a test that forces it to fire.
4. **Evidence for every claim.** Commands and their output, the
   hardware and the firmware build it ran on. A hardware result names
   the camera. If something was not tested, say so.
5. **A clean run:** zero build warnings, `clang-format` applied,
   `tests/test-all.sh` passing under ASan and TSan.
6. **The docs change** in raptor-docs for any new key, command or
   behavior (`23-rss-config.md`, `29-raptorctl-reference.md`, the
   design docs), in a pull request linked from this one.

## Design fit

- **The HAL stays vendor-neutral.** SDK types and quirks stay inside
  raptor-hal; a daemon never branches on the SoC.
- **Config is validated where it is read:** out-of-range values are
  clamped or refused with a log line naming the key, never used as is.
- **Networking is IPv6-first,** through the `rss_net.h` helpers.
- **No new daemon, ring or config owner** without a design note in
  raptor-docs first. Open an issue to agree on it before the code.

## What gets declined

A pull request may be declined even when it works: when it does not fit
the design, duplicates something on `main`, carries claims without
evidence, or adds code whose cost outweighs its use. A decline names the
reason. Generated code is held to the same bar as any other: every line
and every claim in the description is the author's responsibility.
