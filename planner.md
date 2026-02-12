# Unit Test Planner

> Step-by-step guide for AI agents and humans to **plan, design, and write** test cases.
> Follow Phase 1 → 2 → 3 → 4 in order. Do NOT write code before Phase 3.
> After writing, hand off to `reviewer.md` for validation and scoring.

---

## PHASE 1: Analyze the Unit Under Test

> Goal: Fully understand WHAT you're testing before writing anything.

---

### STEP 1.1 — Identify the Unit

```
┌─────────────────────────────────────────────────────────┐
│ What is the unit?                                       │
│                                                         │
│ ● A single function/method                              │
│ ● A class with methods                                  │
│ ● A module exposing public API                          │
│                                                         │
│ Write down:                                             │
│   Unit name: ___________                                │
│   Public methods to test: ___________                   │
│   Purpose in one sentence: ___________                  │
└─────────────────────────────────────────────────────────┘
```

**Principle:** Test only the **public interface**. Never test private/internal methods directly — they are tested indirectly through the public API.

**AI Agent Rule:** Read the entire production file first. List every public method and its signature as output of this step.

---

### STEP 1.2 — Classify Complexity (Skip or Test?)

```
┌─────────────────────────────────────────────────────────┐
│ Is this code trivial?                                   │
│                                                         │
│ → YES (trivial): SKIP. Do not write a test.             │
│ → NO (has logic): Continue to Step 1.3                  │
└─────────────────────────────────────────────────────────┘
```

**Principle:** Never test trivial code. A test that can't reveal a regression is waste.

| Code | Skip? | Why |
|------|-------|-----|
| `getName() { return this.name; }` | ✅ Skip | Pure getter, zero logic |
| `setName(n) { this.name = n; }` | ✅ Skip | Pure setter, zero logic |
| `constructor(a, b) { this.a = a; this.b = b; }` | ✅ Skip | Only assigns fields |
| `setAge(a) { if (a < 0) throw; this.age = a; }` | ❌ Test | Has validation logic |
| `getFullName() { return first + " " + last; }` | ❌ Test | Has transformation |
| `isExpired() { return Date.now() > this.expiry; }` | ❌ Test | Has comparison logic |
| `save(user) { repo.insert(user); audit.log(user); }` | ❌ Test | Has side effects |

---

### STEP 1.3 — Map Inputs and Outputs

For **each** non-trivial public method, fill this:

```
┌─────────────────────────────────────────────────────────┐
│ Method: ___________                                     │
│                                                         │
│ INPUTS (what goes in):                                  │
│  ● Parameters (name, type, range/constraints)           │
│  ● Object state before call (preconditions)             │
│  ● External data (from dependencies)                    │
│                                                         │
│ OUTPUTS (what comes out):                               │
│  ● Return value                                         │
│  ● Changed object state (post-conditions)               │
│  ● Side effects (calls to collaborators)                │
│  ● Thrown exceptions                                    │
└─────────────────────────────────────────────────────────┘
```

**Principle:** Test **observable behavior** only — outputs, state changes, side effects, and exceptions. Never assert on how the function internally works.

**Concrete Example:**

```
Method: withdraw(amount)

INPUTS:
  ● Parameters: amount (number, must be > 0, max = balance)
  ● Object state: account.balance, account.status (must be ACTIVE)
  ● External data: transactionRepo (to persist record)

OUTPUTS:
  ● Return: Transaction object
  ● State change: account.balance decreased by amount
  ● Side effects: transactionRepo.save() called, notificationService.send()
  ● Exceptions: InsufficientFundsException, AccountFrozenException
```

---

### STEP 1.4 — Identify Dependencies and Choose Doubles

```
┌─────────────────────────────────────────────────────────┐
│ Does this unit depend on external systems?              │
│                                                         │
│ → NO dependencies: Test directly. Skip to Phase 2.      │
│ → HAS dependencies: List each and assign a double.      │
└─────────────────────────────────────────────────────────┘
```

**Principle:** Unit tests must run in **complete isolation** — no real I/O, no shared state, no network. Use test doubles to replace every external dependency.

**Quick Decision:**
- Need **data from** it → **Stub** (returns fixed/canned data)
- Need **real behavior** but lighter → **Fake** (in-memory DB, local cache)
- Need to **verify it was called** → **Mock** (records interactions)

**Dependency → Double Decision Table:**

| Dependency Type | Stub | Fake | Mock | Rationale |
|----------------|------|------|------|-----------|
| Database / Repository | ✓ | ✓✓ | | Fake = in-memory HashMap |
| HTTP / API client | ✓✓ | | | Stub returns canned JSON |
| Email / notification | | | ✓✓ | Mock verifies send called |
| Payment gateway | ✓ | | ✓✓ | Stub for data, Mock to verify charge |
| Clock / Time | ✓✓ | | | Stub returns fixed timestamp |
| Random / UUID | ✓✓ | | | Stub returns deterministic value |
| File system | | ✓✓ | | Fake with in-memory store |
| Cache | | ✓✓ | | Fake with in-memory HashMap |
| Message queue / Event bus | | | ✓✓ | Mock verifies event published |
| Logger | | | ✓ | Mock only if logging is a business rule |

*(✓✓ = preferred, ✓ = acceptable)*

**Fill for each dependency:**

```
Dependency: ___________
Double type: Stub / Fake / Mock
Returns/Behavior: ___________
```

---

## PHASE 2: Design Test Scenarios

> Goal: Systematically generate ALL scenarios BEFORE writing any code.
> For each public method from Phase 1, walk through every category below.

---

### STEP 2.1 — Happy Path

```
Ask: "What is the normal, expected usage?"

Generate 1–3 tests:
  ● Typical valid input → expected output
  ● Common real-world usage pattern
  ● Standard state transition (if applicable)

Template: When [valid input], then [expected output/state]
```

**Example:** `withdraw(100)` from balance=500 → balance=400, returns Transaction

---

### STEP 2.2 — Equivalence Partitioning

> Divide the input space into classes where all values in a class should produce the same behavior. Test ONE value per class — that's enough.

```
Ask: "What are the distinct groups of inputs that behave the same?"

For each input parameter, identify partitions:

  Single-sided condition (e.g., x < a):
    1. Within interval:  x < a     (valid)
    2. Outside interval: x >= a    (invalid)

  Bounded condition (e.g., b < x < a):
    1. Within interval:  b < x < a (valid)
    2. Above interval:   x >= a    (invalid)
    3. Below interval:   x <= b    (invalid)

  Specific value (e.g., x == 2):
    1. The value:        x == 2    (valid)
    2. All other values: x != 2    (invalid)

  Set membership (e.g., x is even):
    1. In the set:       x % 2 == 0  (valid)
    2. Outside the set:  x % 2 != 0  (invalid)

Pick ONE representative value from each partition.
```

**Principle:** One test per partition is sufficient. If the function handles `age 1–20` the same way, testing age=5 is enough — you don't need age=1, 5, 10, 15, 20.

**Language-specific: JavaScript/TypeScript falsy partitions.** When code uses truthy/falsy checks (e.g., `if (!name)`), the invalid partition contains multiple distinct falsy values that may behave differently. Test each:

```
Falsy partition for a string field (e.g., name):
  ● undefined   (field not present in object)
  ● null        (explicitly set to null)
  ● ""          (empty string — BVA: on-boundary)

Falsy partition for an object field (e.g., address):
  ● undefined   (field missing)
  ● null        (explicitly null)
  ● {}          (empty object — truthy! passes validation. BVA: on-boundary)
```

Pick ONE representative from each **distinct behavior**. If `undefined`, `null`, and `""` all produce the same error message, you can collapse to 2 tests (one missing + one empty string). If they differ, test each.

**Example — `determineTicketCategory(age)`:**

```
Partitions:
  1. age <= 0         → "Invalid" (too young)
  2. age 1–20         → "Child"
  3. age 21–64        → "Adult"
  4. age 65–120       → "Senior"
  5. age > 120        → "Invalid" (too old)

Test cases (one per partition):
  age = -1   → "Invalid"
  age = 10   → "Child"
  age = 35   → "Adult"
  age = 80   → "Senior"
  age = 150  → "Invalid"
```

**For overlapping partitions** (multiple inputs interact), draw out the regions and pick one test per region.

**Example — `compareNumbers(x, y, z)` where conditions overlap:**

```
If conditions are: (x > y) and (x >= y) — these overlap.
Identify distinct regions:
  Region 1: x > y && x >= y   → test: x=5, y=4
  Region 2: x <= y && x >= y  → test: x=4, y=4  (x == y)
  Region 3: x <= y && x < y   → test: x=3, y=4
  Region 4: x > y && x < y    → impossible, skip

One test per valid region.
```

---

### STEP 2.3 — Boundary Value Analysis (BVA)

> Test AT, JUST BELOW, and JUST ABOVE each boundary. Bugs cluster at boundaries.

```
Ask: "Where are the boundary values for each input?"

For each boundary value (BV), generate 3 tests:
  ● Below BV     (BV - 1 or BV - smallest increment)
  ● On BV        (exactly BV)
  ● Above BV     (BV + 1 or BV + smallest increment)
```

**Principle:** If a condition is `10 <= x <= 20`, there are 2 boundaries → 6 test cases.

**Example — input range `10 <= x <= 20`:**

```
Boundary 1 (lower = 10):        Boundary 2 (upper = 20):
  Below BV1:  x = 9  (invalid)    Below BV2:  x = 19 (valid)
  On BV1:     x = 10 (valid)      On BV2:     x = 20 (valid)
  Above BV1:  x = 11 (valid)      Above BV2:  x = 21 (invalid)

Total: 6 test cases
```

**For collections:**

```
  ● Empty                       ([], {}, "")
  ● Single element              ([1], "a")
  ● Two elements                (minimum for ordering)
  ● At max length               (if there's a limit)
  ● Above max length            (should be rejected)
```

**For 2D boundaries** (two inputs interact, e.g., `length(s) <= 100 && a <= s <= b`), test at corners, edges, just inside, and just outside the bounded region.

---

### STEP 2.4 — Negative / Invalid Input

```
Ask: "What inputs should be rejected?"

Test each:
  ● Null / undefined / None
  ● Wrong type (string where number expected)
  ● Negative where positive required
  ● Empty where non-empty required
  ● Malformed data (invalid email, bad date)

For each, decide expected behavior:
  → Throw specific exception? Which one?
  → Return error code/object?
  → Return default value?
```

**Principle:** These often overlap with the "outside" partitions from Step 2.2. That's fine — no need to duplicate. If your equivalence partition already covers `age = -1 → Invalid`, don't add a separate negative test for it.

**Example:** `withdraw(null)` → ArgumentException. `withdraw(-100)` → NegativeAmountException

---

### STEP 2.5 — Error Handling / Failure

```
Ask: "What can go wrong during execution?"

For each dependency:
  ● Returns error/null
  ● Throws exception
  ● Times out
  ● Returns unexpected data shape

For state-dependent operations:
  ● Object in invalid state for this operation
  ● Already processed / duplicate request
```

**Example:** DB save fails → transaction rolled back. Account frozen → AccountFrozenException

---

### STEP 2.6 — State Transitions (FSM)

> Model the unit as a Finite State Machine. Identify all states, valid transitions, and error states.

```
Ask: "Does this unit change state? Map the state machine."

  1. List all states (Q)
  2. Identify initial state (q0)
  3. List valid transitions: State + Input → Next State
  4. Identify final/accepting states (F)
  5. Identify error states (invalid transitions)
  6. Check for unreachable states (can't be reached from q0)
  7. Check for dead states (can't be left once entered)

Test:
  ● Each valid transition
  ● Each invalid transition (should error or be rejected)
  ● Sequences reaching final states
  ● Inputs in error states (if error state has behavior like reset)
```

**Principle:** If you find unreachable or dead states, that's likely a design bug — flag it.

**Example:**

```
Order:
  States: CREATED, SUBMITTED, APPROVED, CANCELLED
  Initial: CREATED
  Final: APPROVED, CANCELLED

  ✓ CREATED   → submit()  → SUBMITTED
  ✓ SUBMITTED → approve() → APPROVED
  ✓ SUBMITTED → cancel()  → CANCELLED
  ✗ CREATED   → approve() → throws InvalidStateException
  ✗ APPROVED  → submit()  → throws InvalidStateException
  ✗ CANCELLED → approve() → throws InvalidStateException  (dead state)
```

---

### STEP 2.7 — Decision Table (Multi-Condition Logic)

> When a method's behavior depends on MULTIPLE conditions combined, use a decision table to ensure all combinations are covered.

```
Ask: "Does this method have multiple conditions (if C1 && C2 && C3...)
      that produce different actions?"

If YES:
  1. List all conditions (C1, C2, C3...)
  2. List all possible actions (A1, A2, A3...)
  3. Build a table of all condition combinations
  4. For each combination, mark which action applies
  5. Write ONE test per column (combination)
```

**Principle:** For N conditions, there are up to 2^N combinations. But many can be collapsed — if a condition is irrelevant (action is the same regardless), mark it as "don't care" and reduce the table.

**Example — ATM withdrawal:**

```
Conditions:
  C1: Account number valid?
  C2: Signature matches?
  C3: Sufficient funds?

Actions:
  A1: Show "invalid account"
  A2: Dispense money
  A3: Show "insufficient funds"
  A4: Call police (signature mismatch)

Decision Table:
        | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
--------|--------|--------|--------|--------|
C1      |   N    |   Y    |   Y    |   Y    |
C2      |   -    |   N    |   Y    |   Y    |
C3      |   -    |   -    |   N    |   Y    |
--------|--------|--------|--------|--------|
A1      |   X    |        |        |        |
A2      |        |        |        |   X    |
A3      |        |        |   X    |        |
A4      |        |   X    |        |        |

"-" = don't care (condition is irrelevant for this rule)

→ 4 test cases, one per rule/column.
```

**When to use:** Methods with 2+ boolean/conditional inputs that combine to determine behavior. Also use for **sequential validation chains** — if the function checks C1, then C2, then C3 in order, build a decision table showing which downstream steps execute for each failure point (see Step 2.8 early-exit chain pattern).

---

### STEP 2.8 — Interactions / Side Effects

```
Ask: "Does this unit trigger actions in other systems?"

If YES, verify with MOCK:
  ● Was the collaborator called?
  ● Called with correct arguments?
  ● Called the correct number of times?
  ● Call order correct (if it matters)?
  ● Was it NOT called when it shouldn't be?
```

**Principle — test both directions:** For every side effect, generate TWO scenarios:
1. **Called:** On success path, verify the side effect fires with correct args.
2. **NOT called:** On failure/early-exit path, verify the side effect does NOT fire.

**Early-exit chain pattern:** When the function has sequential steps (validate → lookup → process → notify), test that each failure point prevents ALL downstream side effects.

```
Example — loginController flow: validate → findUser → comparePassword → generateToken

  Scenario                        | findOne | comparePassword | JWT.sign
  ────────────────────────────────|─────────|─────────────────|─────────
  Missing email (validation fail) | NOT called | NOT called   | NOT called
  User not found                  | called     | NOT called   | NOT called
  Password mismatch               | called     | called       | NOT called
  Success                         | called     | called       | called
```

This table is itself a Decision Table (Step 2.7). For functions with sequential dependency chains, generate this "downstream NOT-called" matrix.

**Example:** Successful withdrawal → `notificationService.sendEmail` called once. Failed withdrawal → `sendEmail` NOT called.

---

### STEP 2.9 — Security Invariants

```
Ask: "Does this function handle sensitive data or enforce security rules?"

If YES, verify:
  ● Sensitive data excluded from response (passwords, tokens, secrets)
  ● Raw passwords never stored — only hashed
  ● Auth tokens scoped correctly (correct payload, expiration)
  ● Failed auth doesn't leak info (same error for "user not found" vs "wrong password"
    if that's the intended design)
  ● Rate-limiting or lockout behavior (if applicable)
```

**Principle:** Security tests are NOT optional edge cases. They are first-class scenarios that go in the test plan. If the function touches passwords, tokens, or PII, add at least one security-specific test.

**Example:**
- `loginController` returns user object → assert `password` field is NOT in the response
- `registerController` → assert `hashPassword` was called with the raw password (not stored raw)

---

### Scenario Output Template

After Steps 2.1–2.9, produce a table like this. **This is your test plan.**

```
Method: withdraw(amount)

#  | Category      | Technique    | Scenario                       | Expected Result
---|---------------|-------------|--------------------------------|---------------------------
1  | Happy         | —           | withdraw(100), balance=500     | balance=400, Transaction
2  | Happy         | —           | withdraw(500), balance=500     | balance=0
3  | Partition     | EP          | amount in valid range (1–500)  | success (representative)
4  | Partition     | EP          | amount > balance               | InsufficientFundsException
5  | Boundary      | BVA         | withdraw(0.01)                 | minimum valid
6  | Boundary      | BVA         | withdraw(balance)              | exact match, balance=0
7  | Boundary      | BVA         | withdraw(balance + 0.01)       | InsufficientFundsException
8  | Negative      | EP (outside)| withdraw(null)                 | ArgumentException
9  | Negative      | EP (outside)| withdraw(-100)                 | NegativeAmountException
10 | Error         | —           | DB save fails                  | transaction rolled back
11 | State         | FSM         | account is FROZEN              | AccountFrozenException
12 | Decision      | DT          | valid acct + sig + funds       | dispense money
13 | Interaction   | —           | success → email sent           | sendEmail called once
14 | Interaction   | —           | failure → email NOT sent       | sendEmail never called
15 | Security      | —           | response after success         | password NOT in response
```

**Technique column key:** EP = Equivalence Partitioning, BVA = Boundary Value Analysis, FSM = Finite State Machine, DT = Decision Table, — = general

**AI Agent enforcement:** Output this table as a code comment or markdown block BEFORE writing any test code. Each row becomes exactly one test. No test without a row. No row without a test.

---

## PHASE 3: Choose Test Type and Double Per Scenario

> Goal: For each scenario in your table, decide HOW to test it.

---

### STEP 3.1 — Pick Test Type

```
What is the PRIMARY thing you're verifying?

  Return value?         → OUTPUT-BASED (preferred)
                          assert(result == expected)

  Object state changed? → STATE-BASED
                          action(); assert(obj.state)

  Called another system? → COMMUNICATION-BASED
                          action(); mock.verify(called)

  Threw exception?      → OUTPUT-BASED (exception variant)
                          assertThrows(ExType, action)
```

**Principle:** Prefer output-based. They are most resistant to refactoring — no coupling to internals. Priority: Output-based > State-based > Communication-based.

---

### STEP 3.2 — Pick Double Per Scenario

```
What role does the dependency play in THIS specific scenario?

  Just provides data?               → STUB
  Needs real behavior but lighter?  → FAKE
  Need to verify it was called?     → MOCK
```

**Principle:** The same dependency can be a Stub in one test and a Mock in another. Decide per scenario, not globally.

---

### Annotated Scenario Table

Update your table:

```
#  | Scenario                   | Test Type        | Doubles
---|----------------------------|------------------|---------------------------
1  | withdraw(100), bal=500     | Output-based     | repo=Fake
2  | withdraw(bal+0.01)         | Output(exception)| repo=Stub
3  | success → email sent       | Communication    | repo=Fake, email=Mock
4  | DB save fails              | Output(exception)| repo=Stub(throws)
```

---

## PHASE 4: Write the Test

> Goal: Translate each planned scenario into clean test code.

---

### STEP 4.1 — Name and Structure the Test

#### Naming Convention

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

**Categories for `describe` blocks** (use these as nested labels to group tests):

| Category | When to use |
|----------|-------------|
| `Happy Path` | Normal expected usage |
| `Response Contract` | Exact response shape and types |
| `Boundary Values` | BVA tests — at, below, above boundaries |
| `Equivalence Partitions` | EP tests — one representative per partition |
| `Error Handling` | Failure scenarios, invalid input, exceptions |
| `Side Effects` | Console logging, external calls, notifications |
| `State Transitions` | FSM tests — valid and invalid state changes |
| `Decision Table` | Multi-condition combination tests |
| `Invariants` | Call order, execution guarantees |
| `Security Invariants` | No sensitive data leakage, auth rules |

**Principle:** The full path from test output gives traceability: `module → function → category → behavior`.

**Test output should read like:**

```
AccountService
  withdraw
    Happy Path
      ✓ should return a transaction when amount is valid
      ✓ should set balance to zero when withdrawing exact balance
    Boundary Values
      ✓ should succeed when withdrawing minimum amount
      ✗ should throw InsufficientFundsException when amount exceeds balance by 0.01
    Error Handling
      ✓ should throw ArgumentException when amount is null
    Side Effects
      ✓ should send email notification on success
      ✓ should not send email on failure
    Security Invariants
      ✓ should not include password in response
```

**Examples:**

```js
// ✅ Good
describe('AccountService', () => {
  describe('withdraw', () => {
    describe('Happy Path', () => {
      it('should return a transaction when amount is valid', () => {});
      it('should set balance to zero when withdrawing exact balance', () => {});
    });
    describe('Error Handling', () => {
      it('should throw InsufficientFundsException when balance is exceeded', () => {});
      it('should throw AccountFrozenException when account is frozen', () => {});
    });
    describe('Side Effects', () => {
      it('should send email notification on success', () => {});
      it('should not send email on failure', () => {});
    });
  });
});

// ❌ Bad — flat names, redundant context, uses test() instead of it()
test('test_withdraw_validAmount_returnsTransaction', () => {});
test('test_withdraw_accountFrozen_throwsAccountFrozen', () => {});
```

---

### STEP 4.2 — Write AAA Structure

```
// ── ARRANGE ──────────────────────────────────
// Set up the unit under test
// Set up dependencies (stubs/fakes/mocks)
// Define input values with meaningful names

// ── ACT ──────────────────────────────────────
// Call EXACTLY ONE method/function
// Store the result (1–2 lines MAX)

// ── ASSERT ───────────────────────────────────
// Verify ONE logical behavior
// Use specific assertions (assertEquals > assertTrue)
```

**Rules:**
- Blank line between each section. No mixing.
- No logic (if/for/try) anywhere.
- No magic numbers. Every assert value traces to a named variable in Arrange.
- Max ~15 lines total.
- One ACT call. Two acts = two tests.

---

### STEP 4.3 — Full Walkthrough Example

**Given:** `OrderService.placeOrder(cart, paymentInfo)`

**Phase 1 output:**
```
Inputs:  cart (items list), paymentInfo (card details)
Outputs: Order (return), inventory updated (state), email sent (side effect)
Deps:    PaymentGateway, InventoryRepo, EmailService
```

**Phase 2 scenarios:** happy, boundary (1 item), negative (empty cart), error (payment declined), state (inventory decremented), interaction (email sent)

**Phase 3 doubles:** PaymentGateway=Stub, InventoryRepo=Fake, EmailService=Mock

**Phase 4 tests:**

```js
describe('OrderService', () => {
  describe('placeOrder', () => {

    describe('Happy Path', () => {
      it('should return a confirmed order when cart and payment are valid', () => {
        // ── ARRANGE ──────────────────────────────────
        const paymentStub = stub(returns: Success);
        const inventoryFake = fakeRepo({ SKU1: qty = 10 });
        const emailMock = mock(EmailService);
        const service = new OrderService(paymentStub, inventoryFake, emailMock);
        const cart = new Cart([new Item('SKU1', qty = 2)]);

        // ── ACT ──────────────────────────────────────
        const order = service.placeOrder(cart, validCard);

        // ── ASSERT ───────────────────────────────────
        assertEquals(OrderStatus.CONFIRMED, order.status);
      });
    });

    describe('Side Effects', () => {
      it('should send confirmation email on success', () => {
        // ── ARRANGE ──────────────────────────────────
        const paymentStub = stub(returns: Success);
        const inventoryFake = fakeRepo({ SKU1: qty = 10 });
        const emailMock = mock(EmailService);
        const service = new OrderService(paymentStub, inventoryFake, emailMock);
        const cart = new Cart([new Item('SKU1', qty = 2)]);

        // ── ACT ──────────────────────────────────────
        service.placeOrder(cart, validCard);

        // ── ASSERT ───────────────────────────────────
        emailMock.verify(send, calledOnce,
          withArgs(customer.email, orderDetails));
      });

      it('should not send email when payment is declined', () => {
        // ── ARRANGE ──────────────────────────────────
        const paymentStub = stub(returns: Declined);
        const inventoryFake = fakeRepo({ SKU1: qty = 10 });
        const emailMock = mock(EmailService);
        const service = new OrderService(paymentStub, inventoryFake, emailMock);

        // ── ACT & ASSERT ─────────────────────────────
        assertThrows(PaymentDeclinedException,
          () => service.placeOrder(cart, badCard));

        // ── ASSERT (side effect NOT triggered) ───────
        emailMock.verify(send, neverCalled);
      });
    });

  });
});
```

---

### STEP 4.4 — In-Code Documentation

> Tests ARE documentation. But they still need structure to be scannable and maintainable at scale.

**Principle:** A well-named, well-structured test should be self-documenting. Comments supplement structure — they never replace it.

#### File-Level: Test File Header

Every test file starts with a brief header describing what's under test and any setup context.

```
/**
 * Unit tests for: AccountService.withdraw()
 *
 * Dependencies stubbed/faked:
 *   - TransactionRepo (Fake: in-memory HashMap)
 *   - NotificationService (Mock: verify email sent)
 *
 * Techniques applied: EP, BVA, FSM, Decision Table
 *
 * @see AccountService
 */
```

**Rules:**
- State the unit under test (class + method or module)
- List all test doubles and their types
- Reference the techniques used (from Phase 2 scenario table)
- Link to the production class with `@see` or equivalent

#### Group-Level: Describe/Context Blocks

Group related tests by scenario category. Use `describe`/`context` blocks with clear labels matching the categories from Step 4.1.

```js
describe('AccountService', () => {
  describe('withdraw', () => {

    describe('Happy Path', () => {
      it('should return a transaction when amount is valid', () => { ... });
      it('should set balance to zero when withdrawing exact balance', () => { ... });
    });

    describe('Boundary Values', () => {
      it('should succeed when withdrawing minimum amount', () => { ... });
      it('should throw InsufficientFundsException when exceeding balance by 0.01', () => { ... });
    });

    describe('Equivalence Partitions', () => {
      it('should succeed when amount is in valid range', () => { ... });
      it('should throw when amount is negative', () => { ... });
    });

    describe('State Transitions', () => {
      it('should throw AccountFrozenException when account is frozen', () => { ... });
    });

    describe('Decision Table', () => {
      it('should dispense money when account, signature, and funds are valid', () => { ... });
      it('should call police when signature is invalid', () => { ... });
    });

    describe('Side Effects', () => {
      it('should send email notification on success', () => { ... });
      it('should not send email on failure', () => { ... });
    });

    describe('Security Invariants', () => {
      it('should not include password in response', () => { ... });
    });

  });
});
```

**Rules:**
- Group by scenario category (matches Phase 2 steps and Step 4.1 categories)
- Within each group, tests are ordered: typical → edge → failure

#### Test-Level: Inline Comments

The test name does the heavy lifting. Inline comments are for **why**, not **what**.

```js
// ── ARRANGE ──────────────────────────────
// Balance is set to exact boundary (BVA: on-boundary)
const account = new Account({ balance: 500.00 });
const withdrawAmount = 500.00;
const repo = fakeRepo(account);

// ── ACT ──────────────────────────────────
const result = service.withdraw(account.id, withdrawAmount);

// ── ASSERT ───────────────────────────────
assertEquals(0.00, account.balance);
assertNotNull(result.transactionId);
```

**When to comment:**
- **WHY** a specific value was chosen: `// BVA: on-boundary, exact balance`
- **WHY** a double behaves a certain way: `// Stub throws to simulate DB outage`
- **WHY** a non-obvious assertion matters: `// Must be 0.00 not null — balance is never null`

**When NOT to comment:**
- ✗ `// Set up account` → the code already says this
- ✗ `// Call withdraw` → the ACT section header already says this
- ✗ `// Check result` → the ASSERT section header already says this

#### Shared Setup: Document Factory/Helper Methods

If you extract shared setup into helpers, document what the helper produces and its defaults.

```js
/**
 * Creates a standard test Account.
 * Defaults: balance=1000, status=ACTIVE, currency=USD
 * Override any field via named parameters.
 */
function createTestAccount(overrides = {}) {
  return new Account({
    balance: 1000,
    status: "ACTIVE",
    currency: "USD",
    ...overrides
  });
}
```

**Rules:**
- Document defaults so readers don't have to open the helper
- Name helpers clearly: `createTestAccount`, `fakeRepoWith`, `stubPaymentSuccess`
- One helper per concern — don't combine account creation with repo setup

#### In-Code Documentation Checklist

- [ ] Test file has a header (unit under test, doubles, techniques)
- [ ] Tests grouped by scenario category with `describe` blocks
- [ ] Group labels match Phase 2 technique names and Step 4.1 categories
- [ ] AAA section separators present (`// ARRANGE`, `// ACT`, `// ASSERT`)
- [ ] Comments explain **why**, not **what**
- [ ] Boundary/partition values annotated with technique (`// BVA: on-boundary`, `// EP: outside partition`)
- [ ] Shared helpers documented with defaults
- [ ] All `it()` blocks start with `should`
- [ ] No context from `describe` blocks repeated inside `it()` names

```
┌─────────────────────────────────────────────────────────┐
│ BEFORE writing any test code:                           │
│                                                         │
│  1. READ the entire production file.                    │
│  2. LIST all public methods and signatures.             │
│  3. COMPLETE Phase 1 (identify, classify, map, deps).   │
│  4. COMPLETE Phase 2 (scenario table for ALL methods).  │
│  5. COMPLETE Phase 3 (annotate with types/doubles).     │
│  6. OUTPUT the scenario table as a comment block.       │
│  7. ONLY THEN write tests (Phase 4).                    │
│                                                         │
│  Analyze first → Plan second → Write third.             │
│                                                         │
│ WHILE writing test code:                                │
│                                                         │
│  ● ONE test = ONE behavior.                             │
│  ● Prefer OUTPUT-BASED. Then state → communication.     │
│  ● NEVER test private methods directly.                 │
│  ● NEVER use sleep/delay/polling.                       │
│  ● NEVER hardcode assert values without named vars.     │
│  ● Keep tests INDEPENDENT. No ordering dependency.      │
│  ● ASSERT something meaningful. No assert = no test.    │
│  ● Use it(), not test(). Always start with 'should'.    │
│  ● Never repeat describe context inside it() names.     │
│                                                         │
│ COLLAPSE REDUNDANT TESTS:                               │
│                                                         │
│  If multiple inputs produce the SAME error via the      │
│  SAME code path, test ONE representative per path,      │
│  not one per input. Examples:                           │
│                                                         │
│  ● If null, undefined, and "" all trigger the same      │
│    `if (!name)` check → test undefined (missing) +      │
│    "" (BVA boundary). Skip null unless it behaves       │
│    differently.                                         │
│  ● If 6 fields each have the same validation pattern    │
│    → test first field fully (missing + empty + null),   │
│    then ONE representative test per remaining field     │
│    (just missing) to prove the pattern repeats.         │
│                                                         │
│  Exception: Always keep separate tests when the error   │
│  message or status code differs between inputs.         │
│                                                         │
│ AFTER writing → hand off to reviewer.md                 │
└─────────────────────────────────────────────────────────┘
```

---

## Quick Summary

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ PHASE 1  │───►│ PHASE 2  │───►│ PHASE 3  │───►│ PHASE 4  │───► reviewer.md
│ Analyze  │    │ Design   │    │ Choose   │    │ Write    │
│ the Unit │    │ Scenarios│    │ Type +   │    │ the Test │
│          │    │          │    │ Doubles  │    │          │
└──────────┘    └──────────┘    └──────────┘    └──────────┘

Phase 1: WHAT am I testing? Inputs, outputs, dependencies.
Phase 2: WHAT scenarios? Happy, EP, BVA, negative, error, FSM, decision table, interaction, security.
Phase 3: HOW to test? Output/State/Communication + Stub/Fake/Mock per scenario.
Phase 4: WRITE it. describe/it hierarchy → AAA → One behavior per test → Max 15 lines.
```