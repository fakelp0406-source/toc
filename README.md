# toc

# THEORY OF COMPUTATION - COMPLETE MATHEMATICAL DEFINITIONS

## UNIT-I: AUTOMATA & FINITE AUTOMATA

### 1. CENTRAL CONCEPTS OF AUTOMATA THEORY

#### 1.1 Alphabet (Σ)
**Definition:** A finite, non-empty set of symbols.

**Notation:** Σ = {a, b, c, ...}

**Examples:**
- Binary alphabet: Σ = {0, 1}
- English lowercase: Σ = {a, b, c, ..., z}

#### 1.2 String (w)
**Definition:** A finite sequence of symbols from an alphabet.

**Notation:** w = a₁a₂...aₙ where aᵢ ∈ Σ

**Properties:**
- Length of string w: |w| = number of symbols
- Empty string: ε (epsilon), |ε| = 0
- Concatenation: If w = abc and x = def, then wx = abcdef

#### 1.3 Language (L)
**Definition:** A set of strings over an alphabet Σ.

**Notation:** L ⊆ Σ*

**Examples:**
- L₁ = {0, 1, 00, 11, 000, ...} - all binary strings of length ≥ 1
- L₂ = {aⁿbⁿ | n ≥ 0} - equal a's and b's
- ∅ - empty language (no strings)
- {ε} - language containing only empty string

#### 1.4 Operations on Strings

**Concatenation:** w · x or wx
- If w = ab, x = cd, then wx = abcd

**Power:** wⁿ
- w⁰ = ε
- w¹ = w
- wⁿ = w · wⁿ⁻¹

**Reverse:** wᴿ
- If w = abc, then wᴿ = cba
- εᴿ = ε

#### 1.5 Operations on Languages

**Union:** L₁ ∪ L₂ = {w | w ∈ L₁ or w ∈ L₂}

**Concatenation:** L₁ · L₂ = {w₁w₂ | w₁ ∈ L₁ and w₂ ∈ L₂}

**Kleene Star:** L* = L⁰ ∪ L¹ ∪ L² ∪ ...
- L⁰ = {ε}
- Lⁿ = L · Lⁿ⁻¹

**Kleene Plus:** L⁺ = L¹ ∪ L² ∪ L³ ∪ ...
- L⁺ = L · L*

---

### 2. CHOMSKY HIERARCHY OF LANGUAGES

#### 2.1 Type 0: Recursively Enumerable Languages
**Grammar Form:** α → β where α, β ∈ (V ∪ Σ)* and α contains at least one variable

**Recognized by:** Turing Machine (TM)

**Production Rules:** No restrictions
- Example: AB → ε, S → aSb

**Power:** Most powerful, can express any computable language

#### 2.2 Type 1: Context-Sensitive Languages (CSL)
**Grammar Form:** α₁Aα₂ → α₁βα₂ where |α₁βα₂| ≥ |α₁Aα₂|

**Recognized by:** Linear Bounded Automaton (LBA)

**Production Rules:** |LHS| ≤ |RHS| (non-contracting)
- Exception: S → ε allowed if S doesn't appear on RHS

**Example:**
```
S → aSBC | aBC
CB → BC
aB → ab
bB → bb
bC → bc
cC → cc
```
Language: {aⁿbⁿcⁿ | n ≥ 1}

#### 2.3 Type 2: Context-Free Languages (CFL)
**Grammar Form:** A → β where A ∈ V, β ∈ (V ∪ Σ)*

**Recognized by:** Pushdown Automaton (PDA)

**Production Rules:** LHS must be a single variable
- A → aB | ε | abc

**Example:**
```
S → aSb | ε
```
Language: {aⁿbⁿ | n ≥ 0}

#### 2.4 Type 3: Regular Languages (RL)
**Grammar Form:** A → aB | a | ε

**Recognized by:** Finite Automaton (FA)

**Production Rules:** 
- Right-linear: A → aB or A → a
- Left-linear: A → Ba or A → a

**Example:**
```
S → aS | bS | a | b | ε
```
Language: (a + b)*

**Hierarchy Relationship:**
```
Type 3 ⊂ Type 2 ⊂ Type 1 ⊂ Type 0
RL ⊂ CFL ⊂ CSL ⊂ REL
```

---

### 3. DETERMINISTIC FINITE AUTOMATA (DFA)

#### 3.1 Formal Definition
A DFA is a 5-tuple M = (Q, Σ, δ, q₀, F) where:

**Q** - Finite set of states
- Q = {q₀, q₁, q₂, ...}

**Σ** - Finite input alphabet
- Σ = {a, b, c, ...}

**δ: Q × Σ → Q** - Transition function
- δ(qᵢ, a) = qⱼ means "from state qᵢ on input a, go to qⱼ"

**q₀ ∈ Q** - Start state (initial state)

**F ⊆ Q** - Set of accepting/final states

#### 3.2 Extended Transition Function δ*
**Definition:** δ*: Q × Σ* → Q

**Base case:** δ*(q, ε) = q

**Recursive case:** δ*(q, wa) = δ(δ*(q, w), a)
where w ∈ Σ*, a ∈ Σ

#### 3.3 Language Accepted by DFA
**Definition:** L(M) = {w ∈ Σ* | δ*(q₀, w) ∈ F}

A string w is accepted if δ*(q₀, w) reaches a final state.

#### 3.4 Example: DFA for Binary Strings Ending in "01"

**DFA M = (Q, Σ, δ, q₀, F)**

- Q = {q₀, q₁, q₂}
- Σ = {0, 1}
- q₀ = starting state
- F = {q₂}

**Transition Table:**
```
δ     | 0    | 1
------|------|------
→q₀   | q₁   | q₀
 q₁   | q₁   | q₂
*q₂   | q₁   | q₀
```

**Transition Function:**
- δ(q₀, 0) = q₁
- δ(q₀, 1) = q₀
- δ(q₁, 0) = q₁
- δ(q₁, 1) = q₂
- δ(q₂, 0) = q₁
- δ(q₂, 1) = q₀

**Language:** L(M) = {w ∈ {0,1}* | w ends with 01}

---

### 4. NONDETERMINISTIC FINITE AUTOMATA (NFA)

#### 4.1 Formal Definition
An NFA is a 5-tuple N = (Q, Σ, δ, q₀, F) where:

**Q** - Finite set of states

**Σ** - Finite input alphabet

**δ: Q × Σ → 2^Q** - Transition function returning set of states
- 2^Q is the power set of Q

**q₀ ∈ Q** - Start state

**F ⊆ Q** - Set of accepting states

#### 4.2 Key Differences from DFA

| Property | DFA | NFA |
|----------|-----|-----|
| Transition | δ: Q × Σ → Q | δ: Q × Σ → 2^Q |
| Next state | Exactly one | Zero or more |
| Determinism | Deterministic | Nondeterministic |
| Epsilon moves | Not allowed | Allowed (ε-NFA) |

#### 4.3 Extended Transition Function for NFA
**Definition:** δ*: Q × Σ* → 2^Q

**Base case:** δ*(q, ε) = {q}

**Recursive case:** 
δ*(q, wa) = ⋃_{p∈δ*(q,w)} δ(p, a)

#### 4.4 Language Accepted by NFA
**Definition:** L(N) = {w ∈ Σ* | δ*(q₀, w) ∩ F ≠ ∅}

A string is accepted if **at least one** path leads to a final state.

#### 4.5 Example: NFA for Strings Containing "01"

**NFA N = (Q, Σ, δ, q₀, F)**

- Q = {q₀, q₁, q₂}
- Σ = {0, 1}
- F = {q₂}

**Transition Table:**
```
δ     | 0      | 1
------|--------|--------
→q₀   | {q₀,q₁}| {q₀}
 q₁   | ∅      | {q₂}
*q₂   | {q₂}   | {q₂}
```

**Language:** L(N) = {w ∈ {0,1}* | w contains substring "01"}

---

### 5. EQUIVALENCE OF DFA AND NFA

#### 5.1 Theorem
**Statement:** For every NFA N, there exists a DFA M such that L(N) = L(M).

**Proof Strategy:** Subset Construction (Powerset Construction)

#### 5.2 Subset Construction Algorithm

**Input:** NFA N = (Q_N, Σ, δ_N, q₀, F_N)

**Output:** DFA M = (Q_M, Σ, δ_M, {q₀}, F_M)

**Construction:**

**Step 1:** Q_M = 2^Q_N (all subsets of Q_N)

**Step 2:** δ_M(S, a) = ⋃_{q∈S} δ_N(q, a) for S ⊆ Q_N, a ∈ Σ

**Step 3:** Start state = {q₀}

**Step 4:** F_M = {S ⊆ Q_N | S ∩ F_N ≠ ∅}

#### 5.3 Example: Converting NFA to DFA

**Given NFA:**
```
States: {q₀, q₁, q₂}
δ_N(q₀, 0) = {q₀, q₁}
δ_N(q₀, 1) = {q₀}
δ_N(q₁, 1) = {q₂}
δ_N(q₂, 0) = {q₂}
δ_N(q₂, 1) = {q₂}
F_N = {q₂}
```

**Equivalent DFA:**
```
States: {∅, {q₀}, {q₁}, {q₂}, {q₀,q₁}, {q₀,q₂}, {q₁,q₂}, {q₀,q₁,q₂}}

Reachable states from {q₀}:
- δ_M({q₀}, 0) = {q₀, q₁}
- δ_M({q₀}, 1) = {q₀}
- δ_M({q₀,q₁}, 0) = {q₀, q₁}
- δ_M({q₀,q₁}, 1) = {q₀, q₂}
- δ_M({q₀,q₂}, 0) = {q₀,q₁,q₂}
- δ_M({q₀,q₂}, 1) = {q₀,q₂}
...

F_M = all states containing q₂
```

---

### 6. EPSILON-NFA (ε-NFA)

#### 6.1 Formal Definition
An ε-NFA is a 5-tuple E = (Q, Σ, δ, q₀, F) where:

**δ: Q × (Σ ∪ {ε}) → 2^Q** - Transition function including ε-moves

#### 6.2 Epsilon Closure
**Definition:** ε-closure(q) = {p | p is reachable from q using only ε-transitions}

**Computation Algorithm:**
```
ε-closure(q):
1. Initialize: result = {q}
2. Stack S = {q}
3. While S not empty:
     Pop state p from S
     For each state r where δ(p, ε) contains r:
         If r not in result:
             Add r to result
             Push r onto S
4. Return result
```

**Example:**
If δ(q₀, ε) = {q₁}, δ(q₁, ε) = {q₂}
Then ε-closure(q₀) = {q₀, q₁, q₂}

#### 6.3 Extended Transition with ε-moves

**Definition:** δ̂: Q × Σ* → 2^Q

**Base case:** δ̂(q, ε) = ε-closure(q)

**Recursive case:** 
δ̂(q, wa) = ε-closure(⋃_{p∈δ̂(q,w)} ⋃_{r∈δ(p,a)} r)

#### 6.4 Eliminating Epsilon Transitions

**Theorem:** For every ε-NFA E, there exists an NFA N without ε-transitions such that L(E) = L(N).

**Construction Algorithm:**

**Input:** ε-NFA E = (Q, Σ, δ_E, q₀, F_E)

**Output:** NFA N = (Q, Σ, δ_N, q₀, F_N)

**Steps:**

1. **Compute ε-closures** for all states:
   - For each q ∈ Q, compute ε-closure(q)

2. **New transition function:**
   - δ_N(q, a) = ⋃_{p∈ε-closure(q)} ε-closure(δ_E(p, a))

3. **New final states:**
   - F_N = {q | ε-closure(q) ∩ F_E ≠ ∅}

**Example:**

**ε-NFA:**
```
δ_E(q₀, ε) = {q₁}
δ_E(q₁, a) = {q₂}
δ_E(q₂, b) = {q₃}
F_E = {q₃}
```

**ε-closures:**
```
ε-closure(q₀) = {q₀, q₁}
ε-closure(q₁) = {q₁}
ε-closure(q₂) = {q₂}
ε-closure(q₃) = {q₃}
```

**Equivalent NFA (no ε):**
```
δ_N(q₀, a) = ε-closure(δ_E(q₁, a)) = ε-closure({q₂}) = {q₂}
δ_N(q₁, a) = {q₂}
δ_N(q₂, b) = {q₃}
F_N = {q₃}
```

---

### 7. REGULAR EXPRESSIONS

#### 7.1 Formal Definition
A regular expression over alphabet Σ is defined recursively:

**Base cases:**
1. ∅ is a regular expression denoting the empty language
2. ε is a regular expression denoting {ε}
3. For each a ∈ Σ, a is a regular expression denoting {a}

**Recursive cases:**
If r and s are regular expressions, then:
1. (r + s) is a regular expression denoting L(r) ∪ L(s)
2. (r · s) or (rs) is a regular expression denoting L(r) · L(s)
3. (r*) is a regular expression denoting (L(r))*

#### 7.2 Operator Precedence
1. Kleene star (*) - highest
2. Concatenation (·)
3. Union (+) - lowest

**Example:** ab* + c = (a(b*)) + c

#### 7.3 Regular Expression Identities

**Identity Laws:**
- r + ∅ = r
- r · ε = r
- ε · r = r

**Commutative Law (Union only):**
- r + s = s + r
- r · s ≠ s · r (concatenation not commutative)

**Associative Laws:**
- (r + s) + t = r + (s + t)
- (r · s) · t = r · (s · t)

**Distributive Laws:**
- r(s + t) = rs + rt
- (r + s)t = rt + st

**Idempotent Law:**
- r + r = r

**Kleene Star Properties:**
- ε* = ε
- ∅* = ε
- r** = r*
- r* = ε + r⁺
- r⁺ = r · r*

#### 7.4 Common Regular Expressions

**All strings over {0,1}:** (0 + 1)*

**Strings with even length:** ((0 + 1)(0 + 1))*

**Strings ending with 01:** (0 + 1)*01

**Strings containing "abc":** (0 + 1)*abc(0 + 1)*

**Identifiers (programming):** letter(letter + digit)*

**Decimal numbers:** digit⁺(ε + .digit⁺)

---

### 8. CONVERTING REGULAR EXPRESSIONS TO AUTOMATA

#### 8.1 Thompson's Construction (RE to ε-NFA)

**Base Cases:**

**For ε:**
```
→(q₀)--ε-->(qf)*
```

**For a ∈ Σ:**
```
→(q₀)--a-->(qf)*
```

**For ∅:**
```
→(q₀)    (qf)*
(no transition)
```

**Recursive Cases:**

**For r + s (Union):**
```
         ε→[NFA for r]→ε
        /                \
→(q₀)                      (qf)*
        \                /
         ε→[NFA for s]→ε
```

**For rs (Concatenation):**
```
→(q₀)→[NFA for r]→[NFA for s]→(qf)*
```

**For r* (Kleene Star):**
```
        ┌────────ε────────┐
        ↓                 │
→(q₀)─ε→[NFA for r]─ε→(qf)*
  └──────────ε─────────┘
```

#### 8.2 Example: (a + b)*abb to ε-NFA

**Step 1:** Build NFA for a
```
q₀ --a--> q₁
```

**Step 2:** Build NFA for b
```
q₂ --b--> q₃
```

**Step 3:** Union (a + b)
```
     ε→ q₀ --a--> q₁ →ε
    /                   \
q₄                        q₅
    \                   /
     ε→ q₂ --b--> q₃ →ε
```

**Step 4:** Kleene star (a + b)*
```
    ┌─────────ε──────────┐
    ↓                    │
q₆ ─ε→ [NFA from step 3] →ε q₇
└─────────────ε──────────┘
```

**Step 5:** Concatenate with a, b, b
```
→ q₆ → [(a+b)* NFA] → qa --a--> qb --b--> qc --b--> qd*
```

---

### 9. CONVERTING DFA TO REGULAR EXPRESSION

#### 9.1 State Elimination Method

**Algorithm:**

**Input:** DFA M = (Q, Σ, δ, q₀, F)

**Steps:**

1. **Modify DFA:**
   - Add new start state q_start with ε-transition to old start
   - Add new final state q_accept with ε-transitions from all old final states
   - Now have exactly one start and one final state

2. **Label transitions with regular expressions:**
   - If multiple transitions a, b from p to q, replace with (a + b)

3. **Eliminate states one by one (except q_start and q_accept):**
   - For state q_rip being eliminated:
     - For all pairs (q_i, q_j) where q_i →(R1) q_rip →(R2) q_j
     - And q_rip →(R3) q_rip (self-loop)
     - And q_i →(R4) q_j (direct path)
     - Replace with: q_i →(R1R3*R2 + R4) q_j

4. **Final expression:** Expression on edge from q_start to q_accept

#### 9.2 Arden's Theorem

**Statement:** If X = RX + S where R and S are regular expressions and ε ∉ L(R), then X = R*S.

**Application:** Solve systems of equations representing automaton states.

**Example:**

DFA with states {q₀, q₁}:
- δ(q₀, 0) = q₀
- δ(q₀, 1) = q₁
- δ(q₁, 0) = q₁
- δ(q₁, 1) = q₀
- F = {q₁}

**Equations:**
- q₀ = 0q₀ + 1q₁ + ε (starting state)
- q₁ = 1q₀ + 0q₁ (final state)

**Solve using Arden's theorem:**
- q₁ = 0q₁ + 1q₀
- q₁ = 0*1q₀ (by Arden's theorem)
- q₀ = 0q₀ + 1(0*1q₀) + ε
- q₀ = 0q₀ + 10*1q₀ + ε
- q₀ = (0 + 10*1)q₀ + ε
- q₀ = (0 + 10*1)*ε
- q₀ = (0 + 10*1)*

**Substitute back:**
- q₁ = 0*1q₀
- q₁ = 0*1(0 + 10*1)*

**Regular expression:** 0*1(0 + 10*1)*

---

### 10. PUMPING LEMMA FOR REGULAR LANGUAGES

#### 10.1 Statement
Let L be a regular language. Then there exists a constant n (pumping length) such that for every string w ∈ L with |w| ≥ n, we can write w = xyz satisfying:

1. **|y| > 0** (y is non-empty)
2. **|xy| ≤ n** (xy is within first n symbols)
3. **For all i ≥ 0, xy^iz ∈ L** (can pump y any number of times)

#### 10.2 Proof Sketch
- Regular language L is accepted by DFA with n states
- String w with |w| ≥ n must repeat a state (pigeonhole principle)
- The cycle can be repeated (pumped) any number of times

#### 10.3 Using Pumping Lemma (Proof by Contradiction)

**To prove L is NOT regular:**

1. Assume L is regular
2. Let n be the pumping length
3. Choose a specific string w ∈ L with |w| ≥ n
4. Consider all possible divisions w = xyz with |xy| ≤ n and |y| > 0
5. Show that for some i, xy^iz ∉ L
6. Contradiction! L is not regular

#### 10.4 Example 1: L = {0^n1^n | n ≥ 0} is not regular

**Proof:**
1. Assume L is regular with pumping length n
2. Choose w = 0^n1^n, clearly w ∈ L and |w| = 2n ≥ n
3. By pumping lemma, w = xyz where |xy| ≤ n and |y| > 0
4. Since |xy| ≤ n, both x and y consist only of 0's
5. So y = 0^k for some k > 0
6. Consider xy²z = 0^n+k1^n
7. This has more 0's than 1's, so xy²z ∉ L
8. Contradiction! L is not regular. ∎

#### 10.5 Example 2: L = {ww | w ∈ {0,1}*} is not regular

**Proof:**
1. Assume L is regular with pumping length n
2. Choose w = 0^n1^n0^n1^n ∈ L (clearly ww where w = 0^n1^n)
3. By pumping lemma, w = xyz where |xy| ≤ n and |y| > 0
4. Since |xy| ≤ n, y consists only of 0's in the first block
5. Let y = 0^k where k > 0
6. Consider xy²z = 0^n+k1^n0^n1^n
7. This cannot be written as ww for any w
8. Contradiction! L is not regular. ∎

---

### 11. CLOSURE PROPERTIES OF REGULAR LANGUAGES

#### 11.1 Union
**Theorem:** If L₁ and L₂ are regular, then L₁ ∪ L₂ is regular.

**Proof:** 
- Let M₁ = (Q₁, Σ, δ₁, q₁, F₁) accept L₁
- Let M₂ = (Q₂, Σ, δ₂, q₂, F₂) accept L₂
- Construct NFA N for L₁ ∪ L₂:
  - Add new start state q₀
  - ε-transitions from q₀ to q₁ and q₂
  - Final states = F₁ ∪ F₂

#### 11.2 Concatenation
**Theorem:** If L₁ and L₂ are regular, then L₁ · L₂ is regular.

**Proof:**
- Connect all final states of M₁ to start state of M₂ with ε-transitions
- Final states = F₂ only

#### 11.3 Kleene Star
**Theorem:** If L is regular, then L* is regular.

**Proof:**
- Add new start state q₀ (also final)
- ε-transition from q₀ to old start
- ε-transitions from all old final states to old start

#### 11.4 Complement
**Theorem:** If L is regular, then L̄ (complement) is regular.

**Proof:**
- Let M = (Q, Σ, δ, q₀, F) accept L
- Construct M' = (Q, Σ, δ, q₀, Q \ F)
- Swap final and non-final states
- L(M') = L̄

#### 11.5 Intersection
**Theorem:** If L₁ and L₂ are regular, then L₁ ∩ L₂ is regular.

**Proof 1 (DeMorgan's Law):**
- L₁ ∩ L₂ = (L̄₁ ∪ L̄₂)̄
- Since regular languages closed under complement and union

**Proof 2 (Product Construction):**
- M₁ = (Q₁, Σ, δ₁, q₁, F₁) accepts L₁
- M₂ = (Q₂, Σ, δ₂, q₂, F₂) accepts L₂
- Construct M = (Q₁ × Q₂, Σ, δ, (q₁, q₂), F₁ × F₂)
- δ((p, q), a) = (δ₁(p, a), δ₂(q, a))
- Accept if both M₁ and M₂ accept

#### 11.6 Difference
**Theorem:** If L₁ and L₂ are regular, then L₁ \ L₂ is regular.

**Proof:**
- L₁ \ L₂ = L₁ ∩ L̄₂
- Closed under intersection and complement

#### 11.7 Reversal
**Theorem:** If L is regular, then L^R = {w^R | w ∈ L} is regular.

**Proof:**
- Reverse all transitions in DFA
- Make old start state the only final state
- Make old final states start states (NFA)

#### 11.8 Homomorphism
**Theorem:** If L is regular and h is a homomorphism, then h(L) is regular.

**Definition:** h: Σ* → Γ* where h(ε) = ε and h(wa) = h(w)h(a)

**Proof:**
- Replace each transition labeled a with transitions for h(a)

---

### 12. DECISION PROPERTIES OF REGULAR LANGUAGES

#### 12.1 Membership Problem
**Problem:** Given DFA M and string w, is w ∈ L(M)?

**Algorithm:** Simulate M on w
- Time complexity: O(|w| · |Q|)

**Decidable:** YES (linear time)

#### 12.2 Emptiness Problem
**Problem:** Given DFA M, is L(M) = ∅?

**Algorithm:** 
- Check if any final state is reachable from start state
- Use BFS/DFS from start state

**Time Complexity:** O(|Q| + |Σ| · |Q|)

**Decidable:** YES

#### 12.3 Finiteness Problem
**Problem:** Given DFA M, is L(M) finite?

**Algorithm:**
1. Find all states reachable from start
2. Find all states from which a final state is reachable
3. Check if there's a cycle in the intersection of these sets
4. If yes, L(M) is infinite; otherwise finite

**Alternatively:**
- L(M) is infinite iff M accepts some string w with n ≤ |w| < 2n
  where n = |Q|

**Decidable:** YES

#### 12.4 Equivalence Problem
**Problem:** Given DFA M₁ and M₂, is L(M₁) = L(M₂)?

**Algorithm:**
- Check if (L(M₁) \ L(M₂)) ∪ (L(M₂) \ L(M₁)) = ∅
- Construct DFA for symmetric difference
- Test for emptiness

**Decidable:** YES

#### 12.5 Containment Problem
**Problem:** Given DFA M₁ and M₂, is L(M₁) ⊆ L(M₂)?

**Algorithm:**
- Check if L(M₁) \ L(M₂) = ∅
- Construct DFA for L(M₁) ∩ L̄(M₂)
- Test for emptiness

**Decidable:** YES

---

## UNIT-II: CONTEXT-FREE GRAMMARS & PUSHDOWN AUTOMATA

### 1. CONTEXT-FREE GRAMMARS (CFG)

#### 1.1 Formal Definition
A CFG is a 4-tuple G = (V, Σ, R, S) where:

**V** - Finite set of variables (non-terminals)
- Example: {S, A, B}
- Usually uppercase letters

**Σ** - Finite set of terminals (alphabet)
- Example: {a, b, 0, 1}
- Σ ∩ V = ∅

**R** - Finite set of production rules
- Form: A → α where A ∈ V, α ∈ (V ∪ Σ)*

**S ∈ V** - Start symbol

#### 1.2 Derivation
**Definition:** α ⇒ β (α derives β in one step) if:
- α = γAδ
- β = γβ'δ  
- A → β' is a production rule

**Notation:**
- ⇒ : derives in one step
- ⇒* : derives in zero or more steps
- ⇒⁺ : derives in one or more steps
- ⇒ₙ : derives in exactly n steps

#### 1.3 Language of Grammar
**Definition:** L(G) = {w ∈ Σ* | S ⇒* w}

The set of all strings of terminals derivable from start symbol.

#### 1.4 Example: Balanced Parentheses

**Grammar G:**
```
S → SS
S → (S)
S → ε
```

**Derivation of ((())):**
```
S ⇒ (S)
  ⇒ ((S))
  ⇒ (((S)))
  ⇒ ((()))
```

**Language:** All strings of balanced parentheses

#### 1.5 Leftmost and Rightmost Derivations

**Leftmost derivation (⇒ₗₘ):** Always replace leftmost variable

**Rightmost derivation (⇒ᵣₘ):** Always replace rightmost variable

**Example:** S → AB, A → a, B → b

Leftmost: S ⇒ₗₘ AB ⇒ₗₘ aB ⇒ₗₘ ab
Rightmost: S ⇒ᵣₘ AB ⇒ᵣₘ Ab ⇒ᵣₘ ab

---

### 2. PARSE TREES

#### 2.1 Definition
A parse tree for CFG G = (V, Σ, R, S) is a tree where:

1. **Root** is labeled with start symbol S
2. **Internal nodes** are labeled with variables from V
3. **Leaves** are labeled with symbols from Σ ∪ {ε}
4. If node has label A and children with labels X₁, X₂, ..., Xₙ (left to right),
   then A → X₁X₂...Xₙ must be a production in R

#### 2.2 Yield of Parse Tree
**Definition:** Concatenation of leaves from left to right

**Example:**
```
       S
      /|\
     S + S
     |   |
     a   b
```
Yield = a + b

#### 2.3 Relationship to Derivations
- Each parse tree corresponds to many derivations
- Each parse tree corresponds to exactly one leftmost derivation
- Each parse tree corresponds to exactly one rightmost derivation

---

### 3. AMBIGUITY

#### 3.1 Ambiguous Grammar
**Definition:** A CFG G is ambiguous if there exists a string w ∈ L(G) that has:
- Two or more distinct parse trees, OR
- Two or more distinct leftmost derivations, OR
- Two or more distinct rightmost derivations

#### 3.2 Example: Arithmetic Expressions

**Ambiguous Grammar:**
```
E → E + E | E * E | (E) | id
```

**String:** id + id * id

**Parse Tree 1:**
```
       E
      /|\
     E + E
     |  /|\
    id E * E
       |   |
      id  id
```
Meaning: id + (id * id)

**Parse Tree 2:**
```
       E
      /|\
     E * E
    /|\  |
   E + E id
   |   |
  id  id
```
Meaning: (id + id) * id

#### 3.3 Unambiguous Grammar
**Corrected Grammar with precedence and associativity:**
```
E → E + T | T
T → T * F | F
F → (E) | id
```

This enforces:
- * has higher precedence than +
- Both operators are left-associative

**Unique parse tree for id + id * id:**
```
         E
        /|\
       E + T
       |  /|\
       T T * F
       |  |   |
       F  F  id
       |  |
      id id
```

#### 3.4 Inherent Ambiguity
**Definition:** A CFL L is inherently ambiguous if every CFG for L is ambiguous.

**Example:** L = {aⁱbʲcᵏ | i = j or j = k}
- Proven to be inherently ambiguous

#### 3.5 Ambiguity Decision Problem
**Problem:** Given CFG G, is G ambiguous?

**Result:** UNDECIDABLE (no algorithm exists)

---

### 4. PUSHDOWN AUTOMATA (PDA)

#### 4.1 Formal Definition
A PDA is a 7-tuple M = (Q, Σ, Γ, δ, q₀, Z₀, F) where:

**Q** - Finite set of states

**Σ** - Finite input alphabet

**Γ** - Finite stack alphabet

**δ: Q × (Σ ∪ {ε}) × Γ → 2^(Q × Γ*)** - Transition function
- δ(q, a, X) = {(p₁, α₁), (p₂, α₂), ...}
- From state q, reading a, popping X, can go to state pᵢ and push αᵢ

**q₀ ∈ Q** - Start state

**Z₀ ∈ Γ** - Initial stack symbol

**F ⊆ Q** - Set of final states

#### 4.2 Instantaneous Description (ID)
**Definition:** (q, w, γ) where:
- q ∈ Q (current state)
- w ∈ Σ* (remaining input)
- γ ∈ Γ* (stack contents, top at left)

#### 4.3 Move Relation (⊢)
(q, aw, Xβ) ⊢ (p, w, αβ) if (p, α) ∈ δ(q, a, X)

**Notation:**
- ⊢ : one move
- ⊢* : zero or more moves
- ⊢⁺ : one or more moves

#### 4.4 Acceptance by Final State
**Definition:** L(M) = {w ∈ Σ* | (q₀, w, Z₀) ⊢* (q, ε, γ) for some q ∈ F, γ ∈ Γ*}

#### 4.5 Acceptance by Empty Stack
**Definition:** N(M) = {w ∈ Σ* | (q₀, w, Z₀) ⊢* (q, ε, ε) for any q ∈ Q}

#### 4.6 Equivalence of Acceptance Modes
**Theorem:** For every PDA accepting by final state, there exists a PDA accepting by empty stack for the same language, and vice versa.

#### 4.7 Example: PDA for {0ⁿ1ⁿ | n ≥ 0}

**PDA M = (Q, Σ, Γ, δ, q₀, Z₀, F)**

- Q = {q₀, q₁, q₂}
- Σ = {0, 1}
- Γ = {Z₀, X}
- F = {q₂}

**Transitions:**
```
δ(q₀, 0, Z₀) = {(q₀, XZ₀)}  // Push X for first 0
δ(q₀, 0, X) = {(q₀, XX)}    // Push X for each 0
δ(q₀, 1, X) = {(q₁, ε)}     // Start popping on first 1
δ(q₁, 1, X) = {(q₁, ε)}     // Pop X for each 1
δ(q₁, ε, Z₀) = {(q₂, Z₀)}   // Accept when Z₀ reached
```

**Trace for "0011":**
```
(q₀, 0011, Z₀)
⊢ (q₀, 011, XZ₀)
⊢ (q₀, 11, XXZ₀)
⊢ (q₁, 1, XZ₀)
⊢ (q₁, ε, Z₀)
⊢ (q₂, ε, Z₀) ✓ ACCEPT
```

---

### 5. EQUIVALENCE OF PDA AND CFG

#### 5.1 Theorem
A language L is context-free if and only if it is accepted by some PDA.

**Part 1:** CFG → PDA
**Part 2:** PDA → CFG

#### 5.2 CFG to PDA Construction

**Input:** CFG G = (V, Σ, R, S)

**Output:** PDA M accepting L(G) by empty stack

**Construction:**
```
M = ({q}, Σ, V ∪ Σ, δ, q, S, ∅)

where δ is defined as:

1. For each variable A:
   δ(q, ε, A) contains (q, β) for each production A → β

2. For each terminal a:
   δ(q, a, a) = {(q, ε)}
```

**Intuition:** 
- Stack initially contains S
- Nondeterministically apply productions to variables on stack
- Match terminals with input

**Example:** S → 0S1 | ε

```
δ(q, ε, S) = {(q, 0S1), (q, ε)}
δ(q, 0, 0) = {(q, ε)}
δ(q, 1, 1) = {(q, ε)}
```

#### 5.3 PDA to CFG Construction

**Input:** PDA M = (Q, Σ, Γ, δ, q₀, Z₀, F)

**Output:** CFG G with L(G) = N(M)

**Variables:** [q, X, p] for all q, p ∈ Q, X ∈ Γ
- Intuition: [q, X, p] generates strings that take PDA from state q with X on stack to state p with X popped

**Productions:**

1. **Start symbol:** S → [q₀, Z₀, q] for each q ∈ Q

2. **For each transition** δ(q, a, X) containing (r, Y₁Y₂...Yₖ):
   - Add production: [q, X, rₖ] → a[r, Y₁, r₁][r₁, Y₂, r₂]...[rₖ₋₁, Yₖ, rₖ]
   - For all possible states r, r₁, r₂, ..., rₖ

3. **For each transition** δ(q, a, X) containing (r, ε):
   - Add production: [q, X, r] → a

**Theorem:** L(G) = N(M)

---

### 6. DETERMINISTIC PUSHDOWN AUTOMATA (DPDA)

#### 6.1 Definition
A PDA M = (Q, Σ, Γ, δ, q₀, Z₀, F) is deterministic if:

1. **At most one choice:**
   - For every q ∈ Q, a ∈ Σ ∪ {ε}, X ∈ Γ:
   - |δ(q, a, X)| ≤ 1

2. **No ε-choice when input available:**
   - If δ(q, a, X) ≠ ∅ for some a ∈ Σ, then δ(q, ε, X) = ∅
   - If δ(q, ε, X) ≠ ∅, then δ(q, a, X) = ∅ for all a ∈ Σ

#### 6.2 DPDA vs NPDA
**Theorem:** DPDA languages ⊂ CFL (proper subset)

**Languages accepted by DPDA:**
- {0ⁿ1ⁿ | n ≥ 0}
- {wcwᴿ | w ∈ {0,1}*}
- All regular languages

**Languages NOT accepted by DPDA:**
- {wwᴿ | w ∈ {0,1}*} (palindromes)
- {aⁱbʲcᵏ | i = j or i = k}

#### 6.3 Closure Properties of DPDA Languages

**Closed under:**
- Complement
- Inverse homomorphism

**NOT closed under:**
- Union
- Intersection
- Concatenation
- Kleene star
- Reversal

---

## UNIT-II (Continued): TURING MACHINES

### 1. TURING MACHINE

#### 1.1 Formal Definition
A Turing Machine is a 7-tuple M = (Q, Σ, Γ, δ, q₀, B, F) where:

**Q** - Finite set of states

**Σ** - Finite input alphabet (Σ ⊂ Γ)

**Γ** - Finite tape alphabet

**δ: Q × Γ → Q × Γ × {L, R}** - Transition function
- δ(q, X) = (p, Y, D)
- In state q, reading X, write Y, move direction D, go to state p

**q₀ ∈ Q** - Start state

**B ∈ Γ \ Σ** - Blank symbol

**F ⊆ Q** - Set of final/accepting states

#### 1.2 Instantaneous Description
**Definition:** (q, uXv) where:
- q ∈ Q (current state)
- uXv ∈ Γ* (tape contents)
- X (head position, X is being scanned)

#### 1.3 Move Relation
**Left move:** 
(q, uaXv) ⊢ (p, uYav) if δ(q, X) = (p, Y, L)

**Right move:**
(q, uXav) ⊢ (p, uYav) if δ(q, X) = (p, Y, R)

#### 1.4 Language Accepted
**Definition:** L(M) = {w ∈ Σ* | (q₀, w) ⊢* (q, uXv) for some q ∈ F, u, v ∈ Γ*}

#### 1.5 Example: TM for {0ⁿ1ⁿ | n ≥ 1}

**Strategy:**
1. Replace leftmost 0 with X
2. Move right to find first 1, replace with Y
3. Move left to find X
4. Repeat until all 0's matched
5. Check only Y's remain

**Transitions:**
```
δ(q₀, 0) = (q₁, X, R)  // Mark first 0
δ(q₁, 0) = (q₁, 0, R)  // Skip 0's
δ(q₁, Y) = (q₁, Y, R)  // Skip Y's
δ(q₁, 1) = (q₂, Y, L)  // Mark first 1
δ(q₂, Y) = (q₂, Y, L)  // Go back
δ(q₂, 0) = (q₂, 0, L)
δ(q₂, X) = (q₀, X, R)  // Start next iteration
δ(q₀, Y) = (q₃, Y, R)  // All matched, verify
δ(q₃, Y) = (q₃, Y, R)
δ(q₃, B) = (q₄, B, R)  // Accept
```

---

### 2. TYPES OF TURING MACHINES

#### 2.1 Multi-Tape Turing Machine
**Definition:** TM with k tapes, k heads

**Formal:** M = (Q, Σ, Γ, δ, q₀, B, F)
- δ: Q × Γᵏ → Q × Γᵏ × {L, R, S}ᵏ

**Theorem:** Every k-tape TM can be simulated by a single-tape TM.

#### 2.2 Non-Deterministic Turing Machine (NTM)
**Definition:** δ: Q × Γ → 2^(Q × Γ × {L,R})

**Acceptance:** w is accepted if ANY computation path leads to accept state.

**Theorem:** Every NTM can be simulated by a deterministic TM.

#### 2.3 Universal Turing Machine
**Definition:** A TM U that:
- Takes as input ⟨M, w⟩ (encoding of TM M and input w)
- Simulates M on w
- Accepts if M accepts w

**Significance:** Basis of modern computers

---

### 3. CHURCH-TURING THESIS

**Informal Statement:** Any computation that can be carried out by mechanical means can be performed by a Turing Machine.

**Implications:**
- TM = algorithm
- Recursively enumerable = Turing-recognizable
- Recursive = Turing-decidable

**Evidence (not proof):**
- All computational models equivalent to TM:
  - Lambda calculus
  - Partial recursive functions
  - Post systems
  - RAM machines

---

### 4. UNDECIDABILITY

#### 4.1 Decidable vs Undecidable
**Decidable (Recursive):** A language L is decidable if there exists a TM M that:
- Halts on all inputs
- Accepts w ∈ L
- Rejects w ∉ L

**Undecidable:** A language L is undecidable if no such TM exists.

#### 4.2 Halting Problem
**Problem:** Given TM M and input w, does M halt on w?

**Formal:** H = {⟨M, w⟩ | M is a TM that halts on input w}

**Theorem:** H is undecidable.

**Proof (by diagonalization):**

Assume H is decidable, with decider D.

Construct TM C:
```
C(⟨M⟩):
  1. Run D on ⟨M, ⟨M⟩⟩
  2. If D accepts (M halts on ⟨M⟩):
       loop forever
  3. If D rejects (M doesn't halt):
       halt
```

What does C do on input ⟨C⟩?
- If C halts on ⟨C⟩, then C loops forever on ⟨C⟩ (contradiction)
- If C loops on ⟨C⟩, then C halts on ⟨C⟩ (contradiction)

Therefore, D cannot exist. H is undecidable. ∎

#### 4.3 Acceptance Problem
**Problem:** A_TM = {⟨M, w⟩ | M is a TM that accepts w}

**Theorem:** A_TM is undecidable but recognizable (semi-decidable).

**Proof:** Reduction from H.

#### 4.4 Emptiness Problem
**Problem:** EMPTY_TM = {⟨M⟩ | L(M) = ∅}

**Theorem:** EMPTY_TM is undecidable.

#### 4.5 Equivalence Problem
**Problem:** EQ_TM = {⟨M₁, M₂⟩ | L(M₁) = L(M₂)}

**Theorem:** EQ_TM is undecidable.

---

### 5. POST'S CORRESPONDENCE PROBLEM (PCP)

#### 5.1 Problem Statement
**Given:** Set of dominos, each with top and bottom strings:
- D = {[t₁/b₁], [t₂/b₂], ..., [tₙ/bₙ]} where tᵢ, bᵢ ∈ Σ⁺

**Question:** Is there a sequence i₁, i₂, ..., iₖ such that:
- tᵢ₁tᵢ₂...tᵢₖ = bᵢ₁bᵢ₂...bᵢₖ

(Dominos can be repeated)

#### 5.2 Example - YES Instance
```
D = {[b/ca], [a/ab], [ca/a], [abc/c]}

Solution: [2,1,1,3]
Top: a·b·b·ca = abbca
Bottom: ab·ca·ca·a = abcaa... wait

Correct solution: [1,3,2,3]
Top: b·ca·a·ca = bcaaca
Bottom: ca·a·ab·a = caaaba... 

Let me fix:
D = {[ab/aba], [b/a], [aba/b]}
Solution: [1,2,3]
Top: ab·b·aba = abbaba
Bottom: aba·a·b = abaab...

Correct Example:
D = {[ab/ab], [b/ba], [a/a]}
Solution: [1,3,2]
Top: ab·a·b = abab
Bottom: ab·a·ba... no

Simple YES:
D = {[a/a], [b/b]}
Solution: [1,2,1]
Top: aba
Bottom: aba ✓
```

#### 5.3 Example - NO Instance
```
D = {[ab/b], [b/ba]}

Impossible - top always has more symbols than bottom initially
```

#### 5.4 Theorem
**Statement:** PCP is undecidable.

**Proof Sketch:** Reduction from A_TM (acceptance problem for TM)

Given TM M and input w, construct PCP instance such that:
- Solution exists ⟺ M accepts w

#### 5.5 Modified PCP (MPCP)
**Problem:** Like PCP but must start with specific domino.

**Theorem:** MPCP is undecidable.

**Reduction:** PCP reduces to MPCP

---

## UNIT-III: INTRODUCTION TO COMPILERS

### 1. COMPILER STRUCTURE

#### 1.1 Definition
**Compiler:** A program that translates source code (high-level language) to target code (low-level language, typically machine code).

**Input:** Source program (e.g., C code)
**Output:** Target program (e.g., assembly or machine code)

#### 1.2 Phases of a Compiler

```
Source Code
    ↓
[1. Lexical Analysis] ← Symbol Table
    ↓ (tokens)
[2. Syntax Analysis]
    ↓ (parse tree)
[3. Semantic Analysis]
    ↓ (annotated tree)
[4. Intermediate Code Generation]
    ↓ (intermediate representation)
[5. Code Optimization]
    ↓ (optimized IR)
[6. Code Generation]
    ↓
Target Code
```

---

### 2. PHASE 1: LEXICAL ANALYSIS (SCANNER)

#### 2.1 Purpose
Convert source code (character stream) into tokens.

#### 2.2 Token
**Definition:** A token is a pair ⟨token-name, attribute-value⟩

**Token Categories:**
1. Keywords: if, while, int, return
2. Identifiers: variable names, function names
3. Operators: +, -, *, /, ==, !=
4. Literals: 123, "hello", 3.14
5. Punctuation: ;, {, }, (, )

#### 2.3 Example
**Input:**
```c
int sum = 0;
```

**Tokens:**
```
<KEYWORD, int>
<ID, "sum">
<ASSIGN, =>
<NUM, 0>
<SEMICOLON, ;>
```

#### 2.4 Implementation
- Based on Regular Expressions
- Implemented using Finite Automata (DFA)

**Pattern for identifier:** letter(letter|digit)*

**Pattern for integer:** digit⁺

---

### 3. PHASE 2: SYNTAX ANALYSIS (PARSER)

#### 3.1 Purpose
Check if token sequence conforms to grammar and build parse tree.

#### 3.2 Parse Tree
**Definition:** Tree representation of syntactic structure.

**Example:**
```
Expression: a + b * c

Parse Tree:
        E
       /|\
      E + T
      |  /|\
      T T * F
      |  |   |
      F  F   c
      |  |
      a  b
```

#### 3.3 Types of Parsers

**Top-Down Parsers:**
- Recursive Descent
- LL(1) Parser

**Bottom-Up Parsers:**
- LR(0), SLR(1), LALR(1), LR(1)
- More powerful than LL

#### 3.4 Implementation
- Based on Context-Free Grammars
- Uses Pushdown Automaton concepts

---

### 4. PHASE 3: SEMANTIC ANALYSIS

#### 4.1 Purpose
Check semantic consistency:
- Type checking
- Scope resolution
- Declaration checking

#### 4.2 Type Checking
**Example:**
```c
int x = 5;
float y = 3.14;
x = y;  // Type mismatch or coercion?
```

**Actions:**
- Check if types are compatible
- Insert implicit type conversions if needed

#### 4.3 Symbol Table
**Definition:** Data structure storing information about identifiers:
- Name
- Type
- Scope
- Memory location

**Operations:**
- insert(name, type, scope)
- lookup(name)
- delete(scope)

---

### 5. PHASE 4: INTERMEDIATE CODE GENERATION

#### 5.1 Purpose
Generate machine-independent intermediate representation (IR).

#### 5.2 Three-Address Code (TAC)
**Form:** x = y op z

**Example:**
```
Source: a = b + c * d

TAC:
t1 = c * d
t2 = b + t1
a = t2
```

#### 5.3 Other IR Forms
- Abstract Syntax Tree (AST)
- Directed Acyclic Graph (DAG)
- Quadruples
- Triples

---

### 6. PHASE 5: CODE OPTIMIZATION

#### 6.1 Purpose
Improve intermediate code:
- Reduce execution time
- Reduce memory usage
- Maintain semantic equivalence

#### 6.2 Types of Optimization

**Local Optimization (Basic Block):**
- Constant folding: x = 2 + 3 → x = 5
- Common subexpression elimination
- Dead code elimination

**Global Optimization (Control Flow):**
- Loop optimization
- Code motion
- Strength reduction

**Example:**
```
Before:
x = 2
y = 3
z = x + y
w = 2 + 3

After:
x = 2
y = 3
z = 5
w = 5
```

---

### 7. PHASE 6: CODE GENERATION

#### 7.1 Purpose
Generate target machine code from optimized IR.

#### 7.2 Tasks
1. Instruction selection
2. Register allocation
3. Instruction ordering

#### 7.3 Example
**TAC:**
```
t1 = c * d
t2 = b + t1
a = t2
```

**Assembly (x86):**
```assembly
MOV R1, c
MUL R1, d    ; R1 = c * d
MOV R2, b
ADD R2, R1   ; R2 = b + R1
MOV a, R2
```

---

### 8. SYMBOL TABLE

#### 8.1 Information Stored
For each identifier:
- Name (lexeme)
- Type (int, float, array, function)
- Scope (global, local, block)
- Memory location (address/offset)
- Size (for arrays)
- Parameters (for functions)

#### 8.2 Implementation
**Data Structures:**
- Hash table (fast lookup)
- Binary search tree
- List per scope

**Operations:**
```
insert(name, info): add new entry
lookup(name): find entry
delete(scope): remove scope
update(name, info): modify entry
```

---

### 9. ERROR HANDLING

#### 9.1 Types of Errors

**Lexical Errors:**
- Invalid characters
- Malformed tokens

**Syntax Errors:**
- Missing semicolon
- Unbalanced parentheses

**Semantic Errors:**
- Type mismatch
- Undeclared variable
- Multiple declarations

**Logical Errors:**
- Division by zero (runtime)
- Infinite loop

#### 9.2 Error Recovery Strategies

**Panic Mode:**
- Skip tokens until synchronizing token (e.g., semicolon)

**Phrase Level:**
- Local correction (insert/delete token)

**Error Productions:**
- Add error-handling productions to grammar

**Global Correction:**
- Find minimal change to parse successfully

---

## SUMMARY OF KEY THEOREMS

### Regular Languages
1. **Kleene's Theorem:** L is regular ⟺ L is accepted by FA ⟺ L is denoted by RE
2. **Pumping Lemma:** Every regular language has a pumping length
3. **Closure:** Regular languages closed under ∪, ∩, ∼, ·, *, reversal
4. **Decision:** Membership, emptiness, finiteness, equivalence all decidable

### Context-Free Languages
1. **CFL = PDA:** L is CFL ⟺ L is accepted by PDA
2. **Pumping Lemma:** Every CFL has pumping properties (uvxyz form)
3. **Closure:** CFL closed under ∪, ·, *, NOT under ∩, ∼
4. **Ambiguity:** Undecidable whether CFG is ambiguous

### Turing Machines
1. **Church-Turing Thesis:** TM = effective computation
2. **Undecidability:** Halting problem, acceptance, emptiness, equivalence all undecidable
3. **PCP:** Post's Correspondence Problem is undecidable
4. **Hierarchy:** Regular ⊂ CFL ⊂ Recursive ⊂ RE

---

This completes the comprehensive mathematical definitions and theory for all three units.
