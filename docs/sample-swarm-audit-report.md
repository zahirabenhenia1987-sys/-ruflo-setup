Still waiting on the agents; their completion notifications will arrive automatically.

I'm not allowed to run code here: writing the timing script to `/tmp` and running `node` were both blocked. So the ReDoS claims stay unverified, and I'll label them that way in the report. Still waiting on the test-coverage, docs and architecture agents.

Correction to the docs agent: `test.js:712` already asserts `slugify('foo & bar', {transliterate: false}) === 'foo-bar'`. So skipping the defaults is intentional and tested, not a bug. It's only missing from the docs, so I'm downgrading it from High to Medium. The tester's claim checks out: nothing in `test.js` exercises the non-string `TypeError`. Waiting on the architecture agent.

I'm done with the audit. Four agents ran in parallel against commit `99b35c2` and nothing in the repo was changed. This is a small, carefully written library and none of the four found a serious problem.

I couldn't run any code: Bash was blocked for every agent and for me, so no tests, coverage or timing checks ran. Everything below comes from reading the code. I re-read the key claims against `index.js` and `test.js` myself. One claim was wrong and is corrected below; the timing (ReDoS) concerns couldn't be confirmed or ruled out.

Agent choice: `.claude/agents/sparc/architecture` did the architecture review. The security agent in `.claude/agents` is built for distributed-consensus protocols, the testing agents are for writing mock-driven tests, and there is no documentation agent. So security used `ruflo-core:reviewer`, and test coverage and docs used `general-purpose`.

---

## 1. Security (`ruflo-core:reviewer`)
The defaults are safe: `.` and `/` are stripped, regex input is escaped, and `$` in separators is inserted literally.

- **Medium, unconfirmed — no input length limit (`index.js:76-78`).** The code comments show several slow-regex cases were already fixed one by one. Inputs like `'A'.repeat(n)`, `'AA'+'1'.repeat(n)` and `'As'.repeat(n)` against the camel-case-splitting regexes (`index.js:10-12`) have never been timed.
- **Medium — the 100-combining-mark limit only applies when `transliterate` is on (`index.js:25, 98`).** With `transliterate: false` that check never runs.
- **Medium — options can produce slugs that are unsafe as paths.** `separator` isn't checked, so `/`, `\`, `.` or `../` are inserted as-is. `preserveCharacters: ['.', '/']` lets `a/../b` through. These options should be documented as trusted-input only.
- **Low:**
  - An empty `customReplacements` key inserts the value between every character, which can blow up output size.
  - Replacement values interpret `$&` patterns, so untrusted values can copy surrounding text into the slug.
  - With `transliterate: false`, look-alike characters (Cyrillic `а`, fullwidth letters) can produce slugs that collide with ASCII slugs.
- **Low — CI and supply chain.** `main.yml` has no `permissions:` block, actions are pinned to tags rather than commit SHAs, and there's no lockfile (`.npmrc` turns it off), so CI isn't reproducible.
- **Info:** `.github/security.md` has no supported-versions or disclosure section.

## 2. Test coverage (`general-purpose`)
The estimates are about 98% of lines, 100% of functions and about 95% of branches; none of these could be measured. No coverage tool is set up.

| Gap | Where |
|---|---|
| Non-string input (`TypeError`) never tested (I confirmed this) | `index.js:77-79` |
| Passing `options = null` never tested | `index.js:91` |
| Unreachable `\|\| 2` fallback | `index.js:176` |
| Counter with a custom `separator` never tested | `index.js:43, 177, 183` |
| `separator: '__'` with `preserveCharacters: ['_']` doesn't throw; untested | `index.js:61-66` |
| 101+ combining marks with `transliterate: false` untested | `index.js:25, 71` |
| No timing test for `slugify()` itself; the only one covers the counter | `test.js:737` |
| No type tests (`tsd` / `index.test-d.ts`) | — |
| Edge inputs never asserted: `''`, `'---'`, tab, newline and non-breaking-space whitespace | — |

Test quality:
- Several assertions are duplicated (lines 13/400, 19/112, 114/395, 15/722).
- Some assertions check nothing: `test.js:391` uses no capitals in a `lowercase: false` test, and `test.js:677` is a "Turkish locale" test with no Turkish-specific behaviour.
- The `counter` test is about 30 steps that depend on each other, so one failure hides the rest.

## 3. Documentation (`general-purpose`)
Every example output in `readme.md` and `index.d.ts` matches what the code does.

- **Medium — the built-in replacements (`&`→and, `♥`→love, `🦄`) are skipped when `transliterate: false`.** The docs agent called this High and untested, but `test.js:712` asserts it, so it's intended. It just isn't in the readme or the JSDoc.
- **Medium — errors aren't documented.** The code throws `TypeError`, `RangeError` (more than 100 combining marks) and `Error` (`preserveCharacters` contains the separator); none of these is mentioned.
- **Medium — readme gaps:**
  - It doesn't say the package is ESM-only and needs Node 22 or later.
  - It doesn't explain how the counter handles collisions or that matching is case-insensitive.
  - It doesn't say `locale` controls lowercasing when `transliterate: false`.
  - It doesn't say replacement values interpret `$` patterns.
- **Medium — `slugifyWithCounter` has no JSDoc on the function itself (`index.d.ts:291`).** Editor hover shows nothing.
- **Low:**
  - The readme types `customReplacements` as `Array<string[]>`; it should be `Array<[string, string]>`.
  - `separator` has no description.
  - The decamelize description is inaccurate: `fooBar` becomes `foo Bar`, not `foo bar`.
  - The `### slugify.reset()` heading is misleading, since `reset` belongs to the counter.
  - Typo: "`id`'s" should be "`id`s".
  - There's no changelog link.

## 4. Architecture (`architecture`)
The processing order is deliberate and explained in comments; no ordering bugs were found.

- **Medium — work is redone on every call (`index.js:99-102, 129, 37-38`).** Each call re-merges, re-normalizes and re-sorts the built-in replacements, and builds 3 regexes, even with no options. Precompute or cache these. This hasn't been benchmarked.
- **Medium — the counter suffix is always `-` (`index.js:43, 177, 183`).** `{separator: '_'}` gives `foo_bar-2`. Changing it would break existing output, so it belongs in a major release.
- **Low/Medium — odd counter numbering (`index.js:173-177`).** After four `foo`s, `foo-2` becomes `foo-2-1` (`test.js:549`) and a new `foo-11` becomes `foo-11-1` (`test.js:553`), which breaks "counting starts at 2". The set of already-returned slugs (`returned`) already keeps results unique, so the `numberless > 2` branch is probably no longer needed.
- **Low — `null` options aren't handled.** `separator: null` turns `'a b'` into `'anullb'` (traced through `index.js:91, 144, 146`). Treat `null` like `undefined`, or throw a `TypeError`.
- **Low — types:**
  - `preserveCharacters` should be `readonly string[]`.
  - Every option should accept `| undefined`, since the code already treats `undefined` as the default.
  - Nothing checks the type definitions.
- **Low — duplicated limits.** The 100-mark limit and the longest-key-first ordering are copied by hand from `@sindresorhus/transliterate`. They could drift apart within `^3` without any error.
- **Low — Node versions.** `engines` should be `>=22.12`, and the CI matrix should add Node 24 LTS.

---

## Top fixes, in priority order
1. **Settle the slow-regex question.** Add timing tests for long uppercase runs, mark runs, long separator runs and contractions, and apply the 100-mark limit on the `transliterate: false` path too. It's the only possible high-severity issue, and it's currently unconfirmed.
2. **Validate options where they come in.** Treat `null` like `undefined`, and throw a `TypeError` for a non-string `separator` or an empty replacement key. This fixes `'anullb'` and the size blow-up.
3. **Add the missing tests:** non-string input, `options = null`, counter with a custom separator, `'__'` versus `preserveCharacters: ['_']`, and edge inputs. Turn on `--experimental-test-coverage` in CI.
4. **Document the existing behaviour:** default replacements skipped with `transliterate: false`, thrown errors, ESM-only on Node 22+, counter rules, trusted-only options, and JSDoc on `slugifyWithCounter`.
5. **Tighten CI:** add `permissions: contents: read`, pin actions by SHA, add Node 24, and set `engines` to `>=22.12`.
6. **Fix the types and add `tsd` tests:** `readonly string[]` and `| undefined` on every option.
7. **Precompute the built-in replacements and cache the regexes,** benchmarked before and after.
8. **For the next major:** use the configured separator for counter suffixes and remove the `numberless > 2` branch.

To get measured numbers, allow Bash for a scratch copy under `/tmp`. I can then run the tests with coverage and time the slow-regex inputs without touching the repo.
