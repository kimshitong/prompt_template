# Unit Test Reviewer

> Validation and scoring guide for AI agents and humans to **review** test cases.
> Use this AFTER tests have been planned and written using `planner.md`.
> Walk through each criterion, score, then run the validation checks.

---

## How to Use This Document

```
Tests written → Review starts here.

Step 1: Score each of the 4 criteria (Sections 1–4)
Step 2: Run validation checks (Section 5)
Step 3: Check for anti-patterns (Section 6)
Step 4: AI self-review checklist (Section 7)
Step 5: Final verdict — pass or send back to planner
```

---

## Scoring Summary

| # | Criteria | Points | What You're Checking |
|---|----------|--------|---------------------|
| 1 | Principled Approach | 1 | Tests follow principles; correct double/type chosen |
| 2 | Test Variety & Scope | 1 | Happy + edge + negative + boundary + state covered |
| 3 | Correctness of Unit Tests | 2 | True isolation, right assertions, mutation-proof |
| 4 | Code Quality | 1 | AAA pattern, clean naming, short and readable |
| | **Total** | **5** | |

---

## 1. Principled Approach (1pt)

**Question: Does every test trace back to a clear principle?**

### Review Against These Principles

| Principle | What to Check | Fail If |
|-----------|--------------|---------|
| Test observable behavior | Asserts on return value, state, side effect, or exception | Asserts on internal variable, private method, or implementation detail |
| Four Pillars applied | Test catches regressions, survives refactoring, runs fast, is readable | Test is trivial (no regression value), brittle (coupled to internals), slow (real I/O), or unreadable |
| Correct test double | Stub for data, Fake for behavior, Mock for interaction verification | Stub used to verify calls, Mock used just to return data, wrong double for the role |
| Correct test type | Output-based preferred, State-based when needed, Communication-based for side effects | Output-based test uses a Mock; Communication test asserts return value instead of interaction |
| No trivial tests | Every test covers code with actual logic | Tests exist for pure getters, setters, or constructors that only assign fields |
| One behavior per test | Each test verifies exactly one logical behavior | Single test asserts on multiple unrelated behaviors |

### Scoring

```
1 pt: ALL tests follow principles. Doubles and types correctly chosen.
0 pt: Any test violates a principle above.
```

### Checklist

- [ ] Every test targets observable behavior, not implementation
- [ ] Test type (output/state/communication) is deliberately chosen and correct
- [ ] Test double type (stub/fake/mock) matches its role in each scenario
- [ ] No trivial tests (getter/setter/constructor-only)
- [ ] One logical behavior per test

---

## 2. Test Variety & Scope (1pt)

**Question: Do the tests prove the system works across a wide range of real conditions?**

### Required Coverage Per Method

| Category | Minimum Required | Example |
|----------|-----------------|---------|
| **Happy path** | ≥ 1 test | `add(2, 3)` → `5` |
| **Boundary values** | ≥ 2 tests | Empty list, max int, exact limit, off-by-one |
| **Negative / invalid input** | ≥ 1 test | Null, wrong type, negative value |
| **Error handling / failure** | ≥ 1 test | Dependency throws, timeout, unexpected data |
| **State transitions** (if stateful) | ≥ 1 valid + 1 invalid | CREATED→SUBMITTED ✓, CREATED→APPROVED ✗ |
| **Side effects** (if any) | ≥ 1 called + 1 not-called | Email sent on success, not sent on failure |

### Scope Priority

| Code Layer | Expected Coverage |
|-----------|-------------------|
| Critical business logic | Highest — most scenarios, all categories |
| Integration points | Test with fakes, verify contracts |
| Utility / helper functions | Output-based, high variety |
| UI / presentation | Minimal unit tests — prefer E2E |

### Scoring

```
1 pt: Tests show strong variety. All categories above covered where applicable.
      Important edge cases present. No obvious gaps.
0 pt: Missing entire categories (e.g., no negative tests, no boundary tests).
      Only happy path tested. Obvious scenarios missing.
```

### Checklist

- [ ] Happy path covered
- [ ] At least 2 boundary/edge case tests per method
- [ ] Negative / invalid input scenarios present
- [ ] Error handling / failure scenarios present
- [ ] State transitions tested (valid AND invalid) if stateful
- [ ] Side effects verified (called AND not-called) if applicable
- [ ] No duplicate scenarios
- [ ] No obvious missing scenarios

---

## 3. Correctness of Unit Tests (2pts)

**Question: Does each test truly test one unit in isolation, and would it catch a real bug?**

### Isolation Rules — Fail Any = 0 Points

| Rule | Pass | Fail |
|------|------|------|
| No real I/O | All DB/network/file replaced with doubles | Any test hits a real database, API, or filesystem |
| No shared state | Each test sets up and tears down its own data | Tests share mutable state or depend on test execution order |
| No ordering dependency | Tests pass in any order and in parallel | Test B fails if Test A doesn't run first |
| No timing dependency | No sleep, wait, polling, or real clock | Test uses `Thread.sleep()`, `setTimeout`, or real `Date.now()` |
| Deterministic | Same result every run | Test uses random values, real clock, or network without stubbing |

### Correctness Rules — Each Violation = Deduction

| Rule | Pass | Fail |
|------|------|------|
| Assert the right thing | Assertion directly proves the behavior under test | Assertion checks something unrelated or too generic |
| Precise assertions | Uses `assertEquals(expected, actual)` | Uses `assertTrue(result != null)` or `assertNotEmpty` when exact value is known |
| No logic in tests | Test is a linear script: arrange → act → assert | Test contains `if`, `for`, `switch`, or `try/catch` |
| One behavior per test | Test verifies one logical behavior | Test asserts on multiple unrelated outcomes |
| Fail for the right reason | Breaking production code makes the test fail | Test still passes after breaking the code it's supposed to cover |

### Mutation Validation (do this for critical tests)

```
1. Run test → PASS (GREEN) ✅
2. Break production code:
   ● Change a return value
   ● Remove a critical line
   ● Swap a condition (> to <)
   ● Comment out a side-effect call
3. Run test → FAIL (RED) ✅
   If still passes → TEST IS USELESS. Fix or delete.
4. Revert → PASS again (GREEN) ✅

All 3 steps must succeed.
```

### Scoring

```
2 pt: All tests correctly isolate, precise assertions, no logic,
      mutation check passes on critical tests.
1 pt: Minor issues (e.g., one overly generic assertion, one test
      slightly coupled) but fundamentally correct.
0 pt: Isolation broken (real I/O), shared state, assertion-free tests,
      or tests that pass even when code is broken.
```

### Checklist

- [ ] Zero external dependencies (DB, API, filesystem) — all replaced with doubles
- [ ] No shared mutable state across tests
- [ ] Each test independently runnable in any order
- [ ] Assertions are specific and directly prove the tested behavior
- [ ] No logic inside test methods (no if/for/try/catch)
- [ ] One behavior per test
- [ ] Mutation check: breaking production code breaks the test

---

## 4. Code Quality (1pt)

**Question: Are the tests clean, readable, and maintainable?**

### AAA Structure — Mandatory

```
// ARRANGE — set up inputs, dependencies, expected values
const calculator = new Calculator();
const input = 5;

// ACT — execute exactly ONE action
const result = calculator.square(input);

// ASSERT — verify exactly ONE behavior
assertEquals(25, result);
```

**Three sections. Separated by blank lines. No mixing.**

### Naming Convention — Mandatory

Use nested `describe` / `it` blocks to build a readable hierarchy:

```
describe('<ModuleName>', () => {
  describe('<functionName>', () => {
    describe('<Category>', () => {
      it('should <expected behavior> when <condition>', () => {});
    });
  });
});
```

**Rules:**

1. `describe` blocks provide context — module name, function name, and category. **Never repeat these inside `it()`.**
2. `it()` blocks describe behavior in natural English. **Always start with `should`.**
3. Use `it()`, not `test()`.
4. Format: `it('should <verb> <outcome> [when <condition>]')`
   - Keep it short — one line, no implementation details.
   - Describe **what** it does, not **how** it does it.

**The full path gives traceability:** `module → function → category → behavior`

**Test output should read like:**

```
AccountService
  withdraw
    Happy Path
      ✓ should return a transaction when amount is valid
      ✓ should set balance to zero when withdrawing exact balance
    Error Handling
      ✓ should throw ArgumentException when amount is null
    Side Effects
      ✓ should send email notification on success
      ✓ should not send email on failure
```

**Pass/Fail examples:**

```js
// ✅ Good
describe('AccountService', () => {
  describe('withdraw', () => {
    describe('Happy Path', () => {
      it('should return a transaction when amount is valid', () => {});
    });
    describe('Error Handling', () => {
      it('should throw InsufficientFundsException when balance is exceeded', () => {});
    });
  });
});

// ❌ Bad — flat names, redundant context, uses test() instead of it()
test('test_withdraw_validAmount_returnsTransaction', () => {});
test('test_withdraw_accountFrozen_throwsAccountFrozen', () => {});
```

| Rule | Pass | Fail |
|------|------|------|
| Hierarchical structure | `describe` nesting: module → function → category → `it` | Flat `test()` calls with no grouping |
| `it()` with `should` | `it('should return 200 when credentials are valid')` | `test('test_login_valid_returns200')` or `it('returns 200')` |
| No context repetition | `it('should throw when amount is null')` inside `describe('withdraw')` | `it('should throw when withdraw amount is null')` — repeats `withdraw` |
| Category labels match technique | `describe('Boundary Values')`, `describe('Happy Path')` | `describe('other tests')`, `describe('more tests')` |

### Quality Rules

| Rule | Pass | Fail |
|------|------|------|
| No magic numbers/strings | Every assert value traces to a named variable in Arrange | Hardcoded `42` or `"hello"` in Assert with no explanation |
| DRY setup, not DRY assertions | Shared setup via helpers/fixtures | Shared assertion logic across tests |
| Short tests | ≤ 15 lines | Tests exceeding 15 lines without justification |
| One ACT call | Single method call in Act section | Multiple method calls in Act |
| Self-documenting | `describe`/`it` hierarchy explains the test completely | Comments needed to understand what the test does |
| Clean Arrange | Uses factory/builder helpers for complex objects | Arrange section has 20 lines of object construction |
| No conditional logic | Same linear flow: arrange → act → assert | Contains if/for/switch in the test body |

### In-Code Documentation — Mandatory

Tests are living documentation. The code itself must communicate intent at every level.

**File-Level:**

| Rule | Pass | Fail |
|------|------|------|
| File header present | States unit under test, lists doubles and their types, references techniques used | No header, or header just says "tests for AccountService" with no detail |
| Links to production code | `@see AccountService` or equivalent | No traceability to source |

**Group-Level:**

| Rule | Pass | Fail |
|------|------|------|
| Tests grouped by category | Nested `describe` blocks: "Happy Path", "Boundary Values", "Equivalence Partitions", "State Transitions", "Decision Table", "Side Effects", "Security Invariants" | All tests flat in one block with no grouping |
| Group labels match technique | Label says "Boundary Values" not just "edge cases" | Vague labels like "other tests" or "more tests" |
| Ordered within group | Typical → edge → failure within each group | Random ordering |

**Test-Level:**

| Rule | Pass | Fail |
|------|------|------|
| AAA section separators | `// ARRANGE`, `// ACT`, `// ASSERT` comments present | No separators, sections blurred together |
| Comments explain WHY not WHAT | `// BVA: on-boundary, exact balance` | `// set up account` (redundant with code) |
| Technique annotated | Boundary values and partition choices labeled: `// EP: outside partition`, `// BVA: just above max` | No indication of why a specific test value was chosen |

**Helpers/Fixtures:**

| Rule | Pass | Fail |
|------|------|------|
| Helpers documented | JSDoc/docstring states defaults and purpose | Helper called `setup()` with no docs, reader must open it to understand |
| Helper names descriptive | `createTestAccount`, `stubPaymentSuccess`, `fakeRepoWith` | `helper1()`, `setup()`, `makeObj()` |
| One concern per helper | Account creation separate from repo setup | Single helper builds account + repo + mock + service |

### Scoring

```
1 pt: All tests follow AAA, proper describe/it hierarchy, short, no magic values,
      no logic, well-structured.
0 pt: Missing AAA structure, flat test() calls, vague names, tests too long,
      magic numbers, or logic inside tests.
```

### Checklist

- [ ] AAA structure with clear blank-line separation
- [ ] Nested `describe` hierarchy: module → function → category
- [ ] All `it()` blocks start with `should`
- [ ] No context from `describe` blocks repeated inside `it()` names
- [ ] Uses `it()`, not `test()`
- [ ] Category labels match technique names (Happy Path, Boundary Values, EP, FSM, DT, Side Effects, Security Invariants)
- [ ] Under 15 lines per test
- [ ] Single ACT, single behavior
- [ ] No magic values — all traceable to Arrange
- [ ] No test logic (if/for/try/catch/switch)
- [ ] Complex object setup extracted to helpers
- [ ] Test file header present (unit, doubles, techniques)
- [ ] AAA section separators (`// ARRANGE`, `// ACT`, `// ASSERT`)
- [ ] Comments explain WHY, not WHAT
- [ ] Boundary/partition values annotated with technique
- [ ] Shared helpers documented with defaults and purpose

---

## 5. Four Pillars Validation

> Run this check on every test. Score YES/NO for each pillar.

```
┌─ Regression Protection ──────────────────────────────┐
│ Would this test catch a real bug?                     │
│ Does it test meaningful logic, not trivial code?      │
│ The more code executed, the higher the value.         │
└───────────────────────────────────────────────────────┘
┌─ Refactoring Resistance ─────────────────────────────┐
│ If I rename internal variables, does it still pass?   │
│ If I change the algorithm (same result), still pass?  │
│ Does it assert behavior, NOT implementation?          │
└───────────────────────────────────────────────────────┘
┌─ Fast Feedback ──────────────────────────────────────┐
│ Does this test run in < 100ms?                        │
│ No real I/O, no sleep, no network?                    │
└───────────────────────────────────────────────────────┘
┌─ Maintainability ────────────────────────────────────┐
│ Can someone understand this in 30 seconds?            │
│ Is it under 15 lines?                                 │
│ Is the describe/it hierarchy self-documenting?        │
└───────────────────────────────────────────────────────┘

Minimum: 3 of 4 YES → keep the test.
Ideal:   4 of 4 YES.
If Refactoring Resistance = NO → REWRITE immediately.
```

### What Each Failure Means

| Pillar Failed | Diagnosis | Action |
|--------------|-----------|--------|
| Regression Protection | Test is trivial or asserts nothing meaningful | Delete test or add meaningful assertion |
| Refactoring Resistance | Test is coupled to implementation details | Rewrite to assert on behavior/output only |
| Fast Feedback | Test has real I/O, sleep, or heavy setup | Replace with stubs/fakes, remove timing |
| Maintainability | Test is long, complex, or poorly named | Restructure describe/it hierarchy, split, extract setup helpers |

---

## 6. Anti-Pattern Detection

> Flag any test that matches these patterns. Each is a review failure.

| Anti-Pattern | How to Spot | Verdict |
|-------------|------------|---------|
| **Testing implementation** | Assert checks internal variable, private field, or method call order that isn't a business requirement | ❌ Rewrite: assert on output/state/exception |
| **Multiple acts** | Two or more method calls in the Act section | ❌ Split into separate tests |
| **Assertion-free test** | Test calls production code but never asserts | ❌ Add meaningful assert or delete |
| **Flaky / timing test** | Uses sleep, real clock, random, or network | ❌ Replace with deterministic doubles |
| **God test** | Single test verifies 5+ unrelated things | ❌ Split: one behavior per test |
| **Copy-paste tests** | Multiple tests with identical Arrange, only Assert differs slightly | ⚠️ Extract shared setup to helper |
| **Brittle test** | Breaks every time code is refactored even though behavior hasn't changed | ❌ Coupled to implementation — rewrite |
| **Trivial test** | Tests `setX(val)` then `getX() == val` with no logic | ❌ Delete — no regression value |
| **Magic numbers** | Assert contains unexplained hardcoded values | ⚠️ Extract to named variables in Arrange |
| **Test logic** | Contains if/for/try/catch/switch | ❌ Tests must be linear scripts |
| **Flat naming** | Uses `test()` instead of `it()`, or flat `test_unit_scenario_expected` names without `describe` grouping | ❌ Restructure into nested `describe`/`it` hierarchy |
| **Context repetition** | `it('should throw when withdraw amount is null')` inside `describe('withdraw')` — repeats function name | ⚠️ Remove redundant context from `it()` block |

---

## 7. AI Agent Self-Review Checklist

> AI must verify EVERY box before presenting tests to the user.

```
┌─────────────────────────────────────────────────────────┐
│ STRUCTURE & NAMING                                      │
│  □ Every test has AAA structure with clear separation   │
│  □ Nested describe hierarchy: module → function →       │
│    category → it('should ...')                          │
│  □ All it() blocks start with 'should'                 │
│  □ Uses it(), not test()                               │
│  □ No context from describe repeated inside it()       │
│  □ No test exceeds 15 lines                             │
│                                                         │
│ ISOLATION & CORRECTNESS                                 │
│  □ No test touches real I/O (DB, network, file)         │
│  □ No test depends on another test                      │
│  □ No test contains if/for/try/catch logic              │
│  □ All doubles are the correct type for their role      │
│  □ Assertions are specific (assertEquals > assertTrue)  │
│                                                         │
│ COVERAGE & VARIETY                                      │
│  □ Happy path covered for every method                  │
│  □ At least 2 edge/boundary tests per method            │
│  □ Negative/invalid input tests present                 │
│  □ Error/failure scenario tests present                 │
│  □ No trivial tests (getter/setter only)                │
│  □ No duplicate scenarios                               │
│                                                         │
│ IN-CODE DOCUMENTATION                                   │
│  □ Test file header present (unit, doubles, techniques) │
│  □ Tests grouped by category (nested describe blocks)   │
│  □ Category labels match technique names                │
│    (Happy Path, Boundary Values, EP, FSM, DT,          │
│     Side Effects, Security Invariants)                  │
│  □ AAA section separators in every test                 │
│  □ Comments explain WHY not WHAT                        │
│  □ Test values annotated with technique origin          │
│  □ Shared helpers documented with defaults              │
│                                                         │
│ PRINCIPLES                                              │
│  □ Every test targets observable behavior               │
│  □ Each test would FAIL if production code broke        │
│  □ Each test would PASS if code is refactored           │
│    (same behavior, different implementation)            │
│                                                         │
│ If any box fails → fix BEFORE presenting to user.       │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Review Verdict Template

After completing all checks, produce this summary:

```
┌─────────────────────────────────────────────────────────┐
│ UNIT TEST REVIEW VERDICT                                │
│                                                         │
│ Unit reviewed: ___________                              │
│ Total tests:   ___________                              │
│                                                         │
│ SCORING:                                                │
│  1. Principled Approach:    ___ / 1                     │
│  2. Test Variety & Scope:   ___ / 1                     │
│  3. Correctness:            ___ / 2                     │
│  4. Code Quality:           ___ / 1                     │
│  ────────────────────────────────                       │
│  TOTAL:                     ___ / 5                     │
│                                                         │
│ FOUR PILLARS (per test):                                │
│  Regression Protection:     YES / NO                    │
│  Refactoring Resistance:    YES / NO                    │
│  Fast Feedback:             YES / NO                    │
│  Maintainability:           YES / NO                    │
│                                                         │
│ ANTI-PATTERNS FOUND:                                    │
│  ● (list any, or "None")                                │
│                                                         │
│ MISSING SCENARIOS:                                      │
│  ● (list any, or "None")                                │
│                                                         │
│ VERDICT:                                                │
│  □ PASS — tests are ready                               │
│  □ REVISE — fix issues listed above, re-review          │
│  □ REWRITE — fundamental problems, re-plan from         │
│    planner.md Phase 2                                   │
└─────────────────────────────────────────────────────────┘
```

---

## Quick Summary

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ Score    │───►│ Validate │───►│ Detect   │───►│ Verdict  │
│ 4 Criteria│   │ 4 Pillars│    │ Anti-    │    │ Pass /   │
│ (Sec 1-4)│   │ (Sec 5)  │    │ Patterns │    │ Revise / │
│          │    │          │    │ (Sec 6)  │    │ Rewrite  │
└──────────┘    └──────────┘    └──────────┘    └──────────┘

Scoring:       Grade each of the 4 criteria against principles.
Validation:    Run Four Pillars YES/NO on each test.
Anti-Patterns: Flag any matches from the detection table.
Verdict:       PASS / REVISE / REWRITE → send back to planner.md if needed.
```