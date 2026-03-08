# KUnit patch: list.h missing test coverage

Proposed KUnit tests for `include/linux/list.h` macros that currently
lack coverage in `lib/tests/list-test.c`.

## What's tested

| Test | What it covers |
|------|---------------|
| `list_test_list_next_entry_circular` | Normal advance + wraparound at list tail |
| `list_test_list_prev_entry_circular` | Normal retreat + wraparound at list head |
| `list_test_list_prepare_entry` | Valid pos passthrough + NULL pos edge case |
| `hlist_test_splice_init` | Splice one hlist onto another, verify ordering and source emptied |

## Why these four

These are not trivial one-liner wrappers. Each has a meaningful edge
case that isn't covered by existing tests:

- The `_circular` macros have a conditional branch (wraparound vs.
  normal) that is easy to get wrong if the `list_is_last` /
  `list_is_first` check is inverted.
- `list_prepare_entry` with `NULL` relies on a GCC statement
  expression (`?:`) that could silently break with compiler changes.
- `hlist_splice_init` manipulates `pprev` pointers across two lists
  and has no existing test at all.

## Applying to the kernel

```
cd linux/
git apply /path/to/patch-v1.diff
# or apply the second commit from this repo onto lib/tests/list-test.c
```

## Disclosure

Written with the assistance of [Claude](https://claude.ai) (Anthropic).
The tests were first validated against a standalone userspace reimplementation
of list.h, then verified against the real kernel header via a compatibility shim.
