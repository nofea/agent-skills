# Property-based tests and fuzzing

Both generate inputs. A property-based test checks that a rule holds for valid inputs you didn't think of. Fuzzing throws hostile input at code to find crashes and security bugs.

Use them for parsers, serialisers, file formats, network messages, encoders, calculations, data structures and anything that reads untrusted input. Skip them for simple glue code.

## Property-based tests

| Property | Example |
| --- | --- |
| Round trip | `decode(encode(x)) == x` |
| Unchanged on repeat | `normalise(normalise(x)) == normalise(x)` |
| Something always holds | Sorting keeps the same items, and a balance is never negative |
| Two ways agree | The fast version matches a simple, obviously right one |
| Related inputs | Adding a filter never returns more results |
| Sequences of actions | After any series of operations, the store matches a simple model |

- Don't reimplement the code in the test to get the expected value.
- Build valid inputs directly. Filtering out most of what's generated is slow and hides gaps.
- Make sure that generators reach the awkward cases: empty, huge, negative, Unicode, NaN and duplicates.
- When one fails, keep the shrunk input as an ordinary example test, so it's always checked.
- Record the seed, so that the failure can be repeated.

## Fuzzing

1. Write a small target that takes bytes, passes them to the code and returns. It must be fast, repeatable and free of side effects.
2. Start with a corpus of small, valid samples, and add a dictionary for formats with keywords.
3. In C, C++ and unsafe Rust, turn on the address and undefined behaviour sanitizers. Without them, most memory bugs go unnoticed.
4. Look for more than crashes. Assert properties, and set limits on time and memory to catch hangs and runaway allocation.
5. Run for a fixed time, such as 60 seconds, and state how long it ran. Suggest longer runs in a scheduled job.
6. Shrink each crash, save it as a regression test, and group crashes that share a cause.

Fuzz only code and services that the user owns or has permission to test, on a local copy. A crash on untrusted input may be a security hole, so follow the security note in [bug-report.md](bug-report.md#getting-it-right).

Finding nothing in a short run doesn't show that the code is safe. Report the time and the number of runs, not "no bugs".
