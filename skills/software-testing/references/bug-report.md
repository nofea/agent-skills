# Bug report

Write one for each bug. The reader decides whether and how to fix it from this report alone, so give them enough to do that without repeating your investigation.

Put it in your reply. Write it to a file or an issue tracker only if the user asks.

## Template

```
### BUG: <what goes wrong, and when>

Severity: <critical | high | medium | low>, because <reason>
Requirement: <ID or spec section, or "not specified">
Failing test: <file:line and test name>

**Expected:** <behaviour, and where the spec says so>
**Actual:** <behaviour, with the exact error or output>

**Steps to reproduce**
1. <setup: revision, configuration, data>
2. <exact command or action>
3. <what to look for>
Reproduced: <n of n runs>, on <OS, runtime version, build profile>

**Root cause** (<confirmed | likely>)
<file:line, and how the fault leads to the symptom, step by step>
Evidence: <what proves it: a trace, a value, an experiment>

**Impact**
<who or what is affected, other callers of the same code, any data already damaged>

**Options for fixing it**
1. <change, and where>. Trade-off: <risk or cost>
2. <alternative, including leaving it>. Trade-off: <risk or cost>
Recommended: <option, and why>

**Decision needed:** <the question for the user or calling agent>
```

## Severity

| Level | Meaning |
| --- | --- |
| Critical | Data loss or corruption, a security hole, or the system is unusable |
| High | A main function gives wrong results or fails, with no reasonable workaround |
| Medium | A function fails in some cases, or there's a workaround |
| Low | Cosmetic, or very unlikely |

## Getting it right

- **Root cause is not symptom.** "Null pointer at line 80" is a symptom. "`load()` returns null for an empty file, and line 80 assumes it never does" is a cause.
- **Say "confirmed" only if you tested it**, for example by changing one input or value and seeing the failure go away. Otherwise say "likely", and what would confirm it.
- **Shrink the reproduction** to the smallest input and fewest steps that still fail. Include the seed if the data was random.
- **Check for siblings.** Search for the same mistake elsewhere and list what you find.
- **Remove secrets and personal data** from logs and output.
- **Security bugs:** tell the user directly. Don't post the details in a public issue. Point to the project's `SECURITY.md` if it has one.
- **Several failures with one cause** make one report that lists all the failing tests.
