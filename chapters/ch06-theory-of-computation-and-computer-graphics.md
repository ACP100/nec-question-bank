# Chapter 6: Theory of Computation and Computer Graphics

**Total New Questions:** 264 *(deduplicated against your existing 100-question study notebook)*

---

### 1. What are the types of perspective projection? `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** One-point and two-point perspective
- **B.** Two-point and three-point perspective
- **C.** One-point, two-point, and three-point perspective
- **D.** Only one-point perspective

**Answer:** **C** (One-point, two-point, and three-point perspective)

> **Explanation:** Perspective projection can be classified into **one-point**, **two-point**, and **three-point perspectives**, depending on how many vanishing points are present.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0001`*

### 2. Representation of composition of two TM languages: `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** (TM_1) \cup (TM_2)
- **B.** TM_1 + TM_2
- **C.** TM_1 \* TM_2
- **D.** TM_1 \wedge TM_2

**Answer:** **B** (TM_1 + TM_2)

> **Explanation:** The composition of two **Turing Machine languages** is represented as TM_1 + TM_2.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0002`*

### 3. 2D transformations require: `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** 1D plane
- **B.** 2D plane
- **C.** 3D plane
- **D.** 4D plane

**Answer:** **B** (2D plane)

> **Explanation:** **2D transformations** are performed on a **2D plane** involving operations like translation, scaling, and rotation.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0003`*

### 4. Which of the following strings can be derived from the given CFG? Given the CFG: S \rightarrow aS \ | \ Sb \ | \ AB \ | \ \epsilon A \rightarrow aA \ | \ a B \rightarrow bB \ | \ b `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** aababb
- **B.** aaabbb
- **C.** ababab
- **D.** aabb

**Answer:** **A** (aababb)

> **Explanation:** Starting with the start symbol S:

* S \rightarrow aS
* S \rightarrow aSb
* Then, use S \rightarrow AB:\
  aSb \rightarrow aABb
* Now apply A \rightarrow aa and B \rightarrow bb:\
  aABb \rightarrow aababb.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0004`*

### 5. What are the types of perspective projections? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** Parallel projection, Orthographic projection, Isometric projection
- **B.** One-point perspective, Two-point perspective, Three-point perspective
- **C.** Linear perspective, Aerial perspective, Forced perspective
- **D.** Vanishing point, Horizon line, Ground line

**Answer:** **B** (One-point perspective, Two-point perspective, Three-point perspective)

> **Explanation:** Perspective projections are classified into one-point, two-point, and three-point perspectives, based on the number of vanishing points used in the representation.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0005`*

### 6. What is the purpose of the volatile keyword in Java? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** To make a variable constant
- **B.** To indicate that a variable's value can be changed by multiple threads simultaneously
- **C.** To improve variable access speed
- **D.** To prevent variable initialization

**Answer:** **B** (To indicate that a variable's value can be changed by multiple threads simultaneously)

> **Explanation:** The `volatile` keyword in Java is used to ensure that updates to a variable are visible to all threads and to prevent caching of the variable by threads.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0006`*

### 7. What type of grammar is a PDA (Pushdown Automaton) associated with? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Type 0 grammar
- **B.** Type 1 grammar
- **C.** Type 2 grammar
- **D.** Type 3 grammar

**Answer:** **C** (Type 2 grammar)

> **Explanation:** A Pushdown Automaton (PDA) is associated with Type 2 grammar, which corresponds to context-free languages.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0007`*

### 8. What is a key characteristic of a Universal Turing Machine? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Programmable
- **B.** Fixed function
- **C.** Analog
- **D.** Quantum

**Answer:** **A** (Programmable)

> **Explanation:** A Universal Turing Machine is programmable, meaning it can simulate any other Turing machine by reading and executing an appropriate program.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0008`*

### 9. What does distance vector routing depend on? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Hop counts
- **B.** Bandwidth
- **C.** Latency
- **D.** IP addresses

**Answer:** **A** (Hop counts)

> **Explanation:** Distance vector routing relies on hop counts (the number of routers a packet must pass through) to determine the best path.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0009`*

### 10. Which transformation resizes an object? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Translation
- **B.** Rotation
- **C.** Scaling
- **D.** Shearing

**Answer:** **C** (Scaling)

> **Explanation:** Scaling is the transformation that resizes an object by changing its dimensions.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0010`*

### 11. What is the primary purpose of a special processor? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** General computation
- **B.** Special function
- **C.** Data storage
- **D.** Network communication

**Answer:** **B** (Special function)

> **Explanation:** Special processors are designed for specific tasks, such as signal processing, graphics rendering, or cryptographic operations.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0011`*

### 12. What technique is used to check if a language is regular? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Turing test
- **B.** Pumping lemma
- **C.** Halting problem
- **D.** Church-Turing thesis

**Answer:** **B** (Pumping lemma)

> **Explanation:** The pumping lemma is used to prove that certain languages are not regular by demonstrating that they cannot be "pumped."

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0012`*

### 13. Which routing algorithm is used by the Open Shortest Path First (OSPF) protocol? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** Distance vector
- **B.** Link state
- **C.** Path vector
- **D.** Hierarchical

**Answer:** **B** (Link state)

> **Explanation:** * **OSPF** uses the **link-state** routing algorithm.
* It maintains a map of the network topology and updates routing tables based on the state of the network links. This helps to determine the shortest path between routers.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0013`*

### 14. For a plane wave propagation in an unbound medium (free space), the minimum angle between electric field and magnetic field vector is ….. `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** 0°
- **B.** 30°
- **C.** 90°
- **D.** 180°

**Answer:** **C** (90°)

> **Explanation:** * In free space, the electric and magnetic field vectors in a plane wave are always perpendicular to each other.
* Therefore, the minimum angle between them is **90°**.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0014`*

### 15. There are …………. software interrupt types in 8086 microprocessors. `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** 128
- **B.** 256
- **C.** 200
- **D.** 512

**Answer:** **B** (256)

> **Explanation:** The **8086 microprocessor** supports **256 software interrupt types** (interrupt vectors 00h to FFh), which are used to handle various system-level and application-level interrupt requests.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0015`*

### 16. Which of the following method does not fall into CRUD operation? `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** create
- **B.** delete
- **C.** update
- **D.** init

**Answer:** **D** (init)

> **Explanation:** **init()** is a method in servlets for initialization, not a CRUD (Create, Read, Update, Delete) operation. CRUD operations involve managing data, while init() initializes the servlet.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0016`*

### 17. Let R_1 and R_2 be regular sets defined over alphabet \sum then

- **A.** R_1 \cup R_2 is regular
- **B.** \sum \cap R_2is not regular
- **C.** R_1 \cap R_2 is not regular
- **D.** R_2 is not regular

**Answer:** **A** (R_1 \cup R_2 is regular)

> **Explanation:** * The union of two regular sets is also regular.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0017`*

### 18. Expansion of CRT is:

- **A.** Cathode Ray Tube
- **B.** Common Reflection Tube
- **C.** Computer Related Tube
- **D.** Common Reflection Tube

**Answer:** **A** (Cathode Ray Tube)

> **Explanation:** * CRT stands for Cathode Ray Tube, which is a technology used in older television and computer monitors.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0018`*

### 19. In the Chomsky hierarchy of formal languages, which type of grammar corresponds to Context-Free Languages (CFL) and what automaton recognizes them?

- **A.** Type 0, recognized by Turing Machines
- **B.** Type 1, recognized by Linear Bounded Automata
- **C.** Type 2, recognized by Pushdown Automata (PDA)
- **D.** Type 3, recognized by Finite Automata

**Answer:** **C** (Type 2, recognized by Pushdown Automata (PDA))

> **Explanation:** Context-Free Languages are Type-2 in the Chomsky hierarchy, generated by Context-Free Grammars (A -> gamma) and recognized by Pushdown Automata (PDA) using a stack.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0019`*

### 20. Which of the following problems is known to be undecidable according to the Church-Turing thesis?

- **A.** Determining if a regular grammar generates an empty language
- **B.** The Halting Problem for Turing Machines
- **C.** Checking equivalence of two DFAs
- **D.** Parsing an LL(1) context-free grammar

**Answer:** **B** (The Halting Problem for Turing Machines)

> **Explanation:** Alan Turing proved in 1936 that the Halting Problem (determining whether an arbitrary program halts on a given input) is undecidable.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0020`*

### 21. In Bresenham's line algorithm for a line with slope 0 < m < 1, what is the initial decision parameter p0?

- **A.** p0 = 2Δy - Δx
- **B.** p0 = 2Δx - Δy
- **C.** p0 = Δy - 2Δx
- **D.** p0 = 2Δy + Δx

**Answer:** **A** (p0 = 2Δy - Δx)

> **Explanation:** In Bresenham's line drawing algorithm, the initial decision parameter is p0 = 2Δy - Δx, using only fast integer arithmetic.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0021`*

### 22. In Cohen-Sutherland line clipping algorithm, what does a bitwise logical AND of the region codes (outcodes) of two endpoints being non-zero signify?

- **A.** The line is completely inside the clipping window
- **B.** The line is completely outside the clipping window and can be trivially rejected
- **C.** The line must be clipped at all 4 boundaries
- **D.** The line is parallel to the horizontal axis

**Answer:** **B** (The line is completely outside the clipping window and can be trivially rejected)

> **Explanation:** If code(P1) & code(P2) != 0, both endpoints lie outside on the same side of the clipping boundary, allowing trivial rejection.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0022`*

### 23. In 3D computer graphics, how many vanishing points can perspective projection have?

- **A.** Only 1
- **B.** Up to 3 (One-point, Two-point, and Three-point)
- **C.** Exactly 4
- **D.** Infinite vanishing points simultaneously

**Answer:** **B** (Up to 3 (One-point, Two-point, and Three-point))

> **Explanation:** Depending on the number of principal coordinate axes intersected by the projection plane, perspective projections are categorized into 1-point, 2-point, and 3-point perspective.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0023`*

### 24. Which property defines a deterministic finite automaton (DFA) compared to an NFA?

- **A.** DFA allows epsilon (null) transitions
- **B.** For each state and input symbol, there is exactly one next transition state
- **C.** DFA can recognize languages that NFA cannot
- **D.** DFA has an infinite number of states

**Answer:** **B** (For each state and input symbol, there is exactly one next transition state)

> **Explanation:** By definition, in a DFA the transition function delta: Q x Sigma -> Q maps each state and input symbol to exactly one unique state. DFA and NFA have equal computational power.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0024`*

### 25. What is the Pumping Lemma for regular languages primarily used for?

- **A.** To prove that a given language is regular
- **B.** To prove by contradiction that a given language is NOT regular
- **C.** To minimize the number of states in a DFA
- **D.** To convert an NFA into an equivalent DFA

**Answer:** **B** (To prove by contradiction that a given language is NOT regular)

> **Explanation:** The Pumping Lemma provides a necessary property of all regular languages and is used as a proof by contradiction to establish that a language is not regular (e.g. L = {a^n b^n}).

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0025`*

### 26. Which of the following normal forms for context-free grammars requires all production rules to be of the form A -> BC or A -> a?

- **A.** Greibach Normal Form (GNF)
- **B.** Chomsky Normal Form (CNF)
- **C.** Backus-Naur Form (BNF)
- **D.** Operator Precedence Form

**Answer:** **B** (Chomsky Normal Form (CNF))

> **Explanation:** In Chomsky Normal Form (CNF), every production rule is either of the form A -> BC (two non-terminals) or A -> a (single terminal).

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0026`*

### 27. What is the transformation matrix for 2D reflection about the line y = x?

- **A.** [[0, 1, 0], [1, 0, 0], [0, 0, 1]]
- **B.** [[-1, 0, 0], [0, 1, 0], [0, 0, 1]]
- **C.** [[1, 0, 0], [0, -1, 0], [0, 0, 1]]
- **D.** [[0, -1, 0], [-1, 0, 0], [0, 0, 1]]

**Answer:** **A** ([[0, 1, 0], [1, 0, 0], [0, 0, 1]])

> **Explanation:** Reflecting about y = x swaps x and y (x' = y, y' = x), represented by [[0, 1, 0], [1, 0, 0], [0, 0, 1]] in homogeneous coordinates.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0027`*

### 28. In visible surface detection, the Z-buffer (depth buffer) algorithm compares depth values across which buffer?

- **A.** Frame buffer storing pixel intensity and Z-buffer storing depth z for each pixel (x, y)
- **B.** Stencil buffer only
- **C.** Vertex buffer only
- **D.** Shadow map accumulator buffer only

**Answer:** **A** (Frame buffer storing pixel intensity and Z-buffer storing depth z for each pixel (x, y))

> **Explanation:** Z-buffer algorithm maintains two buffers: a frame buffer for color/intensity and a depth (z) buffer storing the smallest z-value (closest to viewer) for each (x, y) coordinate.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH06-0028`*

### 29. Which of the following is NOT a type of finite automaton?

- **A.** Deterministic Finite Automaton (DFA)
- **B.** Non-deterministic Finite Automaton (NFA)
- **C.** Pushdown Automaton (PDA)
- **D.** Mealy Machine

**Answer:** **C** (Pushdown Automaton (PDA))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0029`*

### 30. In a DFA, each state has exactly one transition for each input symbol.

- **A.** True
- **B.** False
- **C.** Depends on the alphabet size
- **D.** Depends on the number of states

**Answer:** **A** (True)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0030`*

### 31. The pumping lemma for regular languages is used to:

- **A.** Prove a language is regular
- **B.** Prove a language is not regular
- **C.** Convert NFA to DFA
- **D.** Minimize DFA

**Answer:** **B** (Prove a language is not regular)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0031`*

### 32. The regular expression (a|b)* represents:

- **A.** Any string of a's followed by b's
- **B.** Any string of a's and b's
- **C.** Any string with equal number of a's and b's
- **D.** Any string with alternating a's and b's

**Answer:** **B** (Any string of a's and b's)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0032`*

### 33. Which of the following is NOT a regular language?

- **A.** All strings ending with 'ab'
- **B.** All strings with equal number of a's and b's
- **C.** All strings with even length
- **D.** All strings containing the substring 'aba'

**Answer:** **B** (All strings with equal number of a's and b's)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0033`*

### 34. State minimization in DFA is done to:

- **A.** Increase the language recognition capability
- **B.** Reduce the number of states without changing the language
- **C.** Convert NFA to DFA
- **D.** Make the automaton non-deterministic

**Answer:** **B** (Reduce the number of states without changing the language)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0034`*

### 35. Which of the following is true about NFAs and DFAs?

- **A.** NFAs are more powerful than DFAs
- **B.** DFAs are more powerful than NFAs
- **C.** NFAs and DFAs have equivalent computational power
- **D.** NFAs can recognize context-free languages but DFAs cannot

**Answer:** **C** (NFAs and DFAs have equivalent computational power)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0035`*

### 36. Which of the following can recognize the language {a^n b^n | n ≥ 1}?

- **A.** DFA
- **B.** NFA
- **C.** PDA
- **D.** Regular Expression

**Answer:** **C** (PDA)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0036`*

### 37. A context-free grammar is ambiguous if:

- **A.** It has multiple production rules
- **B.** It can generate strings not in the language
- **C.** It has multiple parse trees for some string
- **D.** It has recursive production rules

**Answer:** **C** (It has multiple parse trees for some string)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0037`*

### 38. Which parsing technique builds the parse tree from bottom to top?

- **A.** Top-down parsing
- **B.** Bottom-up parsing
- **C.** Recursive descent parsing
- **D.** Predictive parsing

**Answer:** **B** (Bottom-up parsing)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0038`*

### 39. Chomsky Normal Form (CNF) restricts production rules to:

- **A.** A → BC or A → a
- **B.** A → aB or A → a
- **C.** A → a or A → ε
- **D.** A → B or A → a

**Answer:** **A** (A → BC or A → a)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0039`*

### 40. The pumping lemma for context-free languages is used to:

- **A.** Prove a language is context-free
- **B.** Prove a language is not context-free
- **C.** Convert CFG to PDA
- **D.** Minimize CFG

**Answer:** **B** (Prove a language is not context-free)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0040`*

### 41. A Universal Turing Machine can:

- **A.** Solve the halting problem
- **B.** Simulate any other Turing machine
- **C.** Recognize only regular languages
- **D.** Recognize only context-free languages

**Answer:** **B** (Simulate any other Turing machine)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0041`*

### 42. A Turing machine can:

- **A.** Read only
- **B.** Write only
- **C.** Both read and write
- **D.** Neither read nor write

**Answer:** **C** (Both read and write)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0042`*

### 43. A Turing machine consists of:

- **A.** Finite control, input tape, and stack
- **B.** Finite control, infinite tape, and read/write head
- **C.** Infinite control, finite tape, and read/write head
- **D.** Finite control, finite tape, and multiple heads

**Answer:** **B** (Finite control, infinite tape, and read/write head)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0043`*

### 44. Which of the following is NOT a property of context-free languages?

- **A.** Closure under union
- **B.** Closure under intersection
- **C.** Closure under concatenation
- **D.** Closure under Kleene star

**Answer:** **B** (Closure under intersection)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0044`*

### 45. Time complexity of a Turing machine is measured by:

- **A.** Number of states
- **B.** Number of transitions
- **C.** Number of steps to halt
- **D.** Length of the input tape

**Answer:** **C** (Number of steps to halt)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0045`*

### 46. P is the class of problems that can be solved in:

- **A.** Polynomial time
- **B.** Exponential time
- **C.** Logarithmic time
- **D.** Constant time

**Answer:** **A** (Polynomial time)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0046`*

### 47. NP is the class of problems that can be:

- **A.** Solved in polynomial time
- **B.** Verified in polynomial time
- **C.** Solved in exponential time
- **D.** Not solved by any algorithm

**Answer:** **B** (Verified in polynomial time)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0047`*

### 48. An NP-complete problem is:

- **A.** Easy to solve but hard to verify
- **B.** Hard to solve but easy to verify
- **C.** Both easy to solve and verify
- **D.** Both hard to solve and verify

**Answer:** **B** (Hard to solve but easy to verify)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0048`*

### 49. The basic unit of a raster display is:

- **A.** Line
- **B.** Pixel
- **C.** Vector
- **D.** Polygon

**Answer:** **B** (Pixel)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0049`*

### 50. Which of the following is a raster display technology?

- **A.** Vector display
- **B.** CRT display
- **C.** Random scan display
- **D.** Calligraphic display

**Answer:** **B** (CRT display)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0050`*

### 51. Graphics standards are important for:

- **A.** Hardware compatibility
- **B.** Software portability
- **C.** Both A and B
- **D.** Neither A nor B

**Answer:** **C** (Both A and B)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0051`*

### 52. Vector displays are characterized by:

- **A.** Drawing images pixel by pixel
- **B.** Drawing images line by line
- **C.** Refreshing the entire screen
- **D.** Low resolution

**Answer:** **B** (Drawing images line by line)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0052`*

### 53. Which of the following is NOT an input device for computer graphics?

- **A.** Mouse
- **B.** Joystick
- **C.** Printer
- **D.** Trackball

**Answer:** **C** (Printer)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0053`*

### 54. OpenGL is an example of:

- **A.** Graphics hardware
- **B.** Graphics API
- **C.** Display technology
- **D.** Input device

**Answer:** **B** (Graphics API)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0054`*

### 55. The 2D translation transformation:

- **A.** Changes the size of an object
- **B.** Changes the position of an object
- **C.** Changes the orientation of an object
- **D.** Changes the shape of an object

**Answer:** **B** (Changes the position of an object)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0055`*

### 56. The 2D rotation transformation rotates an object around:

- **A.** X-axis
- **B.** Y-axis
- **C.** Z-axis
- **D.** Origin

**Answer:** **D** (Origin)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0056`*

### 57. The 2D scaling transformation:

- **A.** Changes the position of an object
- **B.** Changes the size of an object
- **C.** Changes the orientation of an object
- **D.** Changes the color of an object

**Answer:** **B** (Changes the size of an object)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0057`*

### 58. Which transformation changes the shape of an object?

- **A.** Translation
- **B.** Rotation
- **C.** Scaling
- **D.** Shear

**Answer:** **D** (Shear)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0058`*

### 59. A composite transformation is:

- **A.** A single transformation
- **B.** Multiple transformations applied in sequence
- **C.** A transformation that cannot be represented by a matrix
- **D.** A transformation that changes color

**Answer:** **B** (Multiple transformations applied in sequence)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0059`*

### 60. The 2D viewing pipeline converts:

- **A.** World coordinates to device coordinates
- **B.** Device coordinates to world coordinates
- **C.** World coordinates to 3D coordinates
- **D.** 3D coordinates to 2D coordinates

**Answer:** **A** (World coordinates to device coordinates)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0060`*

### 61. The Cohen-Sutherland algorithm is used for:

- **A.** Line clipping
- **B.** Polygon clipping
- **C.** Circle clipping
- **D.** Text clipping

**Answer:** **A** (Line clipping)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0061`*

### 62. Clipping in computer graphics is:

- **A.** Removing parts of objects outside the viewing window
- **B.** Joining multiple objects
- **C.** Changing object colors
- **D.** Rotating objects

**Answer:** **A** (Removing parts of objects outside the viewing window)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0062`*

### 63. The Liang-Barsky algorithm for line clipping is based on:

- **A.** Region codes
- **B.** Parametric line equations
- **C.** Midpoint subdivision
- **D.** Scan conversion

**Answer:** **B** (Parametric line equations)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0063`*

### 64. 3D translation moves an object along:

- **A.** X and Y axes only
- **B.** X, Y, and Z axes
- **C.** Z axis only
- **D.** A circular path

**Answer:** **B** (X, Y, and Z axes)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0064`*

### 65. 3D rotation can be performed around:

- **A.** X-axis only
- **B.** Y-axis only
- **C.** Z-axis only
- **D.** X, Y, or Z axes

**Answer:** **D** (X, Y, or Z axes)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0065`*

### 66. In 3D scaling, if all scaling factors are equal, the transformation is:

- **A.** Non-uniform scaling
- **B.** Uniform scaling
- **C.** Reflection
- **D.** Shear

**Answer:** **B** (Uniform scaling)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0066`*

### 67. The 3D viewing pipeline converts:

- **A.** 3D world coordinates to 2D device coordinates
- **B.** 2D device coordinates to 3D world coordinates
- **C.** 3D world coordinates to 3D device coordinates
- **D.** 2D world coordinates to 3D device coordinates

**Answer:** **A** (3D world coordinates to 2D device coordinates)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0067`*

### 68. In orthographic projection:

- **A.** Parallel lines converge at a vanishing point
- **B.** Parallel lines remain parallel
- **C.** Objects appear larger as they get closer
- **D.** Objects appear smaller as they get closer

**Answer:** **B** (Parallel lines remain parallel)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0068`*

### 69. In perspective projection:

- **A.** Parallel lines remain parallel
- **B.** Parallel lines converge at a vanishing point
- **C.** All objects appear the same size regardless of distance
- **D.** There is no distortion of objects

**Answer:** **B** (Parallel lines converge at a vanishing point)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0069`*

### 70. Which of the following is NOT a type of projection?

- **A.** Orthographic
- **B.** Perspective
- **C.** Parallel
- **D.** Translational

**Answer:** **D** (Translational)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0070`*

### 71. The minimum number of states required for a DFA to recognize the language of all strings ending with '01' is:

- **A.** 2
- **B.** 3
- **C.** 4
- **D.** 5

**Answer:** **B** (3)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0071`*

### 72. Which of the following languages can be recognized by a DFA but not by a regular expression?

- **A.** All strings ending with 'ab'
- **B.** All strings with even number of a's
- **C.** All strings with equal number of a's and b's
- **D.** None, DFAs and regular expressions are equivalent

**Answer:** **D** (None, DFAs and regular expressions are equivalent)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0072`*

### 73. Which of the following is NOT decidable for a Turing machine?

- **A.** Whether it accepts a specific input
- **B.** Whether it halts on a specific input
- **C.** Whether it accepts all inputs
- **D.** Whether it has a specific number of states

**Answer:** **B** (Whether it halts on a specific input)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0073`*

### 74. Which of the following is true about context-free grammars and regular grammars?

- **A.** All regular grammars are context-free
- **B.** All context-free grammars are regular
- **C.** Regular and context-free grammars are equivalent
- **D.** Regular and context-free grammars are disjoint

**Answer:** **A** (All regular grammars are context-free)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0074`*

### 75. A grammar with productions S → aSb | ε generates the language:

- **A.** a^n b^n for n ≥ 0
- **B.** a^n b^m for n, m ≥ 0
- **C.** a^n b^n for n > 0
- **D.** a^n b^m for n > m ≥ 0

**Answer:** **A** (a^n b^n for n ≥ 0)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0075`*

### 76. The resolution of a raster display is measured in:

- **A.** Dots per inch (DPI)
- **B.** Pixels
- **C.** Refresh rate
- **D.** Color depth

**Answer:** **B** (Pixels)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0076`*

### 77. Which of the following is NOT a property of a Turing-recognizable language?

- **A.** It can be recognized by a Turing machine
- **B.** It is recursively enumerable
- **C.** It is decidable
- **D.** It may not be decidable

**Answer:** **C** (It is decidable)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0077`*

### 78. The halting problem is:

- **A.** Decidable
- **B.** Undecidable
- **C.** NP-complete
- **D.** In P but not in NP

**Answer:** **B** (Undecidable)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0078`*

### 79. Which color model is based on light addition?

- **A.** RGB
- **B.** CMYK
- **C.** HSV
- **D.** YUV

**Answer:** **A** (RGB)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0079`*

### 80. The frame buffer in a graphics system stores:

- **A.** Display processor instructions
- **B.** Pixel color values
- **C.** Transformation matrices
- **D.** Input device data

**Answer:** **B** (Pixel color values)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0080`*

### 81. Which of the following is NOT a primitive in computer graphics?

- **A.** Point
- **B.** Line
- **C.** Polygon
- **D.** Algorithm

**Answer:** **D** (Algorithm)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0081`*

### 82. In computer graphics, a transformation matrix for 2D transformations is of size:

- **A.** 2×2
- **B.** 3×3
- **C.** 4×4
- **D.** Depends on the transformation

**Answer:** **B** (3×3)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0082`*

### 83. The homogeneous coordinate system is used in computer graphics to:

- **A.** Represent colors
- **B.** Represent 3D points with 4 coordinates
- **C.** Simplify transformation calculations
- **D.** Both B and C

**Answer:** **D** (Both B and C)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0083`*

### 84. The z-buffer algorithm is used for:

- **A.** Line clipping
- **B.** Hidden surface removal
- **C.** Color interpolation
- **D.** Texture mapping

**Answer:** **B** (Hidden surface removal)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0084`*

### 85. Anti-aliasing techniques are used to:

- **A.** Increase rendering speed
- **B.** Reduce jagged edges in raster images
- **C.** Compress image data
- **D.** Enhance image brightness

**Answer:** **B** (Reduce jagged edges in raster images)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0085`*

### 86. Bezier curves are used in computer graphics for:

- **A.** Representing straight lines
- **B.** Representing smooth curves
- **C.** Hidden surface removal
- **D.** Color interpolation

**Answer:** **B** (Representing smooth curves)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0086`*

### 87. Ray tracing is a technique for:

- **A.** 2D rendering
- **B.** Realistic 3D rendering
- **C.** Animation
- **D.** Image compression

**Answer:** **B** (Realistic 3D rendering)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0087`*

### 88. Which of the following is NOT a characteristic of a Mealy machine?

- **A.** Output depends on current state and input
- **B.** Output depends only on current state
- **C.** It is a type of finite state machine
- **D.** It can be converted to a Moore machine

**Answer:** **B** (Output depends only on current state)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0088`*

### 89. A Moore machine differs from a Mealy machine in that:

- **A.** Output depends only on current state
- **B.** Output depends on current state and input
- **C.** It has fewer states
- **D.** It cannot be minimized

**Answer:** **A** (Output depends only on current state)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0089`*

### 90. A pushdown automaton (PDA) differs from a finite automaton by having:

- **A.** Multiple states
- **B.** Multiple transitions
- **C.** A stack
- **D.** Multiple input tapes

**Answer:** **C** (A stack)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0090`*

### 91. Backus-Naur Form (BNF) is used for:

- **A.** Describing regular languages
- **B.** Describing context-free grammars
- **C.** Minimizing DFAs
- **D.** Converting NFA to DFA

**Answer:** **B** (Describing context-free grammars)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH06-0091`*

### 92. What is a Finite Automata?

- **A.** A model used to represent regular languages
- **B.** A machine used to compute complex arithmetic operations
- **C.** A machine used for graphical rendering
- **D.** A machine with infinite states

**Answer:** **A** (A model used to represent regular languages)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0092`*

### 93. What is the key difference between DFA (Deterministic Finite Automaton) and NDFA (Nondeterministic Finite Automaton)?

- **A.** DFA allows multiple transitions for a single input
- **B.** NDFA does not allow multiple transitions for a single input
- **C.** DFA has exactly one transition per input symbol in each state
- **D.** DFA is slower than NDFA

**Answer:** **C** (DFA has exactly one transition per input symbol in each state)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0093`*

### 94. Which of the following is true about the equivalence of DFA and NDFA?

- **A.** DFA is more powerful than NDFA
- **B.** NDFA can represent more languages than DFA
- **C.** Every NDFA can be converted into an equivalent DFA
- **D.** DFA cannot simulate NDFA behavior

**Answer:** **C** (Every NDFA can be converted into an equivalent DFA)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0094`*

### 95. What is the purpose of minimizing a finite state machine?

- **A.** To reduce the number of input symbols
- **B.** To reduce the number of states without changing the language it recognizes
- **C.** To increase the number of transitions
- **D.** To increase the language recognition power

**Answer:** **B** (To reduce the number of states without changing the language it recognizes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0095`*

### 96. Which of the following correctly defines a regular expression?

- **A.** A sequence of symbols and operators to describe a set of strings
- **B.** A machine with finite states
- **C.** A grammar used to describe context-free languages
- **D.** A mathematical model for Turing machines

**Answer:** **A** (A sequence of symbols and operators to describe a set of strings)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0096`*

### 97. Which theorem helps to prove that a language is not regular?

- **A.** Church-Turing thesis
- **B.** Pumping lemma for regular languages
- **C.** Cook-Levin theorem
- **D.** Kleene's theorem

**Answer:** **B** (Pumping lemma for regular languages)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0097`*

### 98. What is the relationship between regular expressions and finite automata?

- **A.** Regular expressions are weaker than finite automata
- **B.** Regular expressions and finite automata are equivalent in expressing regular languages
- **C.** Finite automata are more powerful than regular expressions
- **D.** Regular expressions cannot be converted into finite automata

**Answer:** **B** (Regular expressions and finite automata are equivalent in expressing regular languages)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0098`*

### 99. What is the basic difference between a finite state machine (FSM) and a Turing machine?

- **A.** FSM can read input from both ends of the tape, Turing machine cannot
- **B.** FSM has no memory, while Turing machine has infinite memory
- **C.** FSM can perform arithmetic operations, Turing machine cannot
- **D.** Both are equivalent in computational power

**Answer:** **B** (FSM has no memory, while Turing machine has infinite memory)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0099`*

### 100. Which of the following is true for a deterministic finite automaton (DFA)?

- **A.** DFA can have multiple transitions for the same input symbol from a state
- **B.** DFA can be in multiple states at the same time
- **C.** DFA has exactly one transition for each input symbol in every state
- **D.** DFA is not suitable for recognizing regular languages

**Answer:** **C** (DFA has exactly one transition for each input symbol in every state)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0100`*

### 101. How does an NDFA differ from a DFA in terms of accepting input strings?

- **A.** NDFA accepts strings in a more restrictive manner
- **B.** NDFA uses multiple computational paths to process input
- **C.** NDFA rejects input strings faster than DFA
- **D.** NDFA can recognize non-regular languages

**Answer:** **B** (NDFA uses multiple computational paths to process input)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0101`*

### 102. What does the minimization of a DFA typically involve?

- **A.** Increasing the number of states to recognize more patterns
- **B.** Combining equivalent states to reduce the total number of states
- **C.** Removing unnecessary input symbols
- **D.** Converting DFA into NDFA

**Answer:** **B** (Combining equivalent states to reduce the total number of states)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0102`*

### 103. Which of the following is an example of a regular language?

- **A.** The set of prime numbers
- **B.** The set of binary strings with an equal number of 0's and 1's
- **C.** The set of strings that end with '01' over {0, 1}
- **D.** The set of palindromes over {0, 1}

**Answer:** **C** (The set of strings that end with '01' over {0, 1})

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0103`*

### 104. What does the pumping lemma for regular languages help to prove?

- **A.** That a given language is regular
- **B.** That a given language is not regular
- **C.** That a regular language can be pumped into infinite loops
- **D.** That finite automata can solve all computational problems

**Answer:** **B** (That a given language is not regular)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0104`*

### 105. Which of the following statements is false about regular expressions?

- **A.** Regular expressions can describe context-free languages
- **B.** Regular expressions are used to describe regular languages
- **C.** Every regular expression can be converted into a finite automaton
- **D.** Regular expressions use operators like union, concatenation, and Kleene star

**Answer:** **A** (Regular expressions can describe context-free languages)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0105`*

### 106. Which of the following operations is not a part of regular expressions?

- **A.** Union
- **B.** Intersection
- **C.** Concatenation
- **D.** Kleene star

**Answer:** **B** (Intersection)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0106`*

### 107. What does Kleene's theorem state regarding regular languages?

- **A.** Regular languages cannot be described by DFA
- **B.** Regular languages can be described using either regular expressions or finite automata
- **C.** Regular languages cannot be described by NDFA
- **D.** Regular languages are equivalent to context-free languages

**Answer:** **B** (Regular languages can be described using either regular expressions or finite automata)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0107`*

### 108. In a regular language, which of the following is always true?

- **A.** It can be represented by a context-free grammar
- **B.** It can be recognized by a finite automaton
- **C.** It requires a Turing machine to recognize
- **D.** It cannot be represented by a regular expression

**Answer:** **B** (It can be recognized by a finite automaton)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0108`*

### 109. What is a Context-Free Grammar (CFG)?

- **A.** A grammar that generates regular languages
- **B.** A grammar with rules where the left-hand side is a single non-terminal
- **C.** A grammar used to describe finite automata
- **D.** A grammar that cannot be converted into a pushdown automaton

**Answer:** **B** (A grammar with rules where the left-hand side is a single non-terminal)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0109`*

### 110. In context-free grammars (CFGs), what is a 'derivation tree'?

- **A.** A tree that shows how a string can be derived from a CFG
- **B.** A tree that shows the computation of a finite automaton
- **C.** A tree that represents regular expressions
- **D.** A tree that only applies to regular languages

**Answer:** **A** (A tree that shows how a string can be derived from a CFG)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0110`*

### 111. What is the key difference between top-down and bottom-up parsing?

- **A.** Top-down parsing starts from the leaves of the tree, bottom-up starts from the root
- **B.** Top-down parsing starts from the root of the parse tree, bottom-up starts from the leaves
- **C.** Bottom-up parsing does not use a grammar, while top-down parsing does
- **D.** There is no difference

**Answer:** **B** (Top-down parsing starts from the root of the parse tree, bottom-up starts from the leaves)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0111`*

### 112. In a leftmost derivation, which non-terminal is expanded first?

- **A.** The leftmost non-terminal
- **B.** The rightmost non-terminal
- **C.** Any non-terminal
- **D.** The non-terminal closest to the root

**Answer:** **A** (The leftmost non-terminal)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0112`*

### 113. What is an ambiguous grammar?

- **A.** A grammar that cannot generate any strings
- **B.** A grammar that produces more than one parse tree for a string
- **C.** A grammar that produces a single parse tree for every string
- **D.** A grammar that cannot generate any language

**Answer:** **B** (A grammar that produces more than one parse tree for a string)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0113`*

### 114. How do you construct a parse tree for a string generated by a CFG?

- **A.** Start by deriving the string from the non-terminal symbols of the grammar
- **B.** Start by using a DFA to process the input
- **C.** Construct a regular expression from the CFG
- **D.** Parse trees are not related to CFGs

**Answer:** **A** (Start by deriving the string from the non-terminal symbols of the grammar)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0114`*

### 115. What is Chomsky Normal Form (CNF) in a CFG?

- **A.** A CFG where each production rule has at most one terminal on the right-hand side
- **B.** A CFG where each production rule is of the form A -> BC or A -> a
- **C.** A CFG with only regular expressions
- **D.** A CFG with no ambiguity

**Answer:** **B** (A CFG where each production rule is of the form A -> BC or A -> a)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0115`*

### 116. What is Greibach Normal Form (GNF)?

- **A.** A CFG where every production has a single terminal symbol at the leftmost position
- **B.** A CFG where every rule has a terminal and a non-terminal
- **C.** A CFG that generates regular languages
- **D.** A CFG that cannot be ambiguous

**Answer:** **A** (A CFG where every production has a single terminal symbol at the leftmost position)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0116`*

### 117. What does Backus-Naur Form (BNF) represent?

- **A.** A notation used to express context-free grammars
- **B.** A method for transforming regular expressions into CFGs
- **C.** A technique for parsing finite automata
- **D.** A method for proving a language is regular

**Answer:** **A** (A notation used to express context-free grammars)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0117`*

### 118. Which of the following describes a pushdown automaton (PDA)?

- **A.** An automaton that uses a stack to recognize context-free languages
- **B.** An automaton with finite states and no memory
- **C.** An automaton that recognizes only regular languages
- **D.** An automaton with infinite memory and states

**Answer:** **A** (An automaton that uses a stack to recognize context-free languages)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0118`*

### 119. What is the equivalence between context-free languages (CFL) and pushdown automata (PDA)?

- **A.** Every CFL can be recognized by a PDA
- **B.** Only regular languages can be recognized by a PDA
- **C.** PDAs cannot recognize any context-free languages
- **D.** PDAs are only used for regular languages

**Answer:** **A** (Every CFL can be recognized by a PDA)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0119`*

### 120. Which of the following properties is true for context-free languages?

- **A.** They are closed under intersection
- **B.** They are closed under union
- **C.** They are not closed under concatenation
- **D.** They are not closed under Kleene star

**Answer:** **B** (They are closed under union)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0120`*

### 121. How many states are needed in a pushdown automaton to recognize the language L = {a^n b^n | n ≥ 0}?

- **A.** 2
- **B.** 3
- **C.** 1
- **D.** Infinite

**Answer:** **A** (2)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0121`*

### 122. What does the term 'leftmost derivation' refer to in context-free grammars?

- **A.** Replacing the rightmost non-terminal first
- **B.** Replacing the leftmost non-terminal first
- **C.** A method used only in regular expressions
- **D.** A technique that only applies to ambiguous grammars

**Answer:** **B** (Replacing the leftmost non-terminal first)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0122`*

### 123. In a parse tree, what do the leaves represent?

- **A.** Non-terminal symbols
- **B.** Terminal symbols
- **C.** Production rules
- **D.** The start symbol

**Answer:** **B** (Terminal symbols)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0123`*

### 124. Which of the following operations is context-free language NOT closed under?

- **A.** Union
- **B.** Concatenation
- **C.** Intersection
- **D.** Kleene star

**Answer:** **C** (Intersection)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0124`*

### 125. Given the context-free grammar G: S -> AB, A -> aA | ε, B -> bB | ε. What is the language generated by G?

- **A.** { a^n b^m | n, m ≥ 0 }
- **B.** { a^n b^n | n ≥ 0 }
- **C.** { a^n b^n c^n | n ≥ 0 }
- **D.** { a^n b^m c^k | n, m, k ≥ 0 }

**Answer:** **A** ({ a^n b^m | n, m ≥ 0 })

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0125`*

### 126. What is the use of a stack in a pushdown automaton (PDA)?

- **A.** To store the current state of the automaton
- **B.** To store symbols that help recognize context-free languages
- **C.** To simulate transitions of a Turing machine
- **D.** To store regular expressions

**Answer:** **B** (To store symbols that help recognize context-free languages)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0126`*

### 127. If a context-free grammar is in Chomsky Normal Form, what is the maximum length of the right-hand side of a production rule?

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** No limit

**Answer:** **B** (2)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0127`*

### 128. Which of the following properties is NOT a property of context-free languages?

- **A.** Closure under Kleene star
- **B.** Closure under reversal
- **C.** Closure under complementation
- **D.** Closure under homomorphism

**Answer:** **C** (Closure under complementation)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0128`*

### 129. How can ambiguity in a CFG be resolved?

- **A.** By converting the CFG to Chomsky Normal Form
- **B.** By converting the CFG to a deterministic pushdown automaton
- **C.** By introducing new non-terminal symbols and rewriting rules
- **D.** Ambiguity cannot be resolved in a CFG

**Answer:** **C** (By introducing new non-terminal symbols and rewriting rules)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0129`*

### 130. What is the primary limitation of the pumping lemma for context-free languages?

- **A.** It cannot be used to prove that a language is regular
- **B.** It cannot be used to prove that a language is context-free
- **C.** It can only be used to prove that a language is not context-free
- **D.** It can only be used with deterministic PDAs

**Answer:** **C** (It can only be used to prove that a language is not context-free)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0130`*

### 131. Which of the following languages is NOT context-free?

- **A.** { a^n b^n | n ≥ 0 }
- **B.** { a^n b^n c^n | n ≥ 0 }
- **C.** { a^n b^m | n, m ≥ 0 }
- **D.** { (a^n b^n)^2 | n ≥ 0 }

**Answer:** **B** ({ a^n b^n c^n | n ≥ 0 })

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0131`*

### 132. Which one of the following can be accepted by a deterministic pushdown automaton?

- **A.** { a^n b^n c^n | n ≥ 0 }
- **B.** { a^n b^m | n, m ≥ 0 }
- **C.** { a^n b^n | n ≥ 0 }
- **D.** { a^n b^n c^n d^n | n ≥ 0 }

**Answer:** **C** ({ a^n b^n | n ≥ 0 })

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0132`*

### 133. In context-free languages, what is 'pumping length' referring to in the pumping lemma?

- **A.** The length beyond which strings can be pumped
- **B.** The maximum number of characters in a string
- **C.** The number of states in a PDA
- **D.** The number of terminals in the CFG

**Answer:** **A** (The length beyond which strings can be pumped)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0133`*

### 134. What does 'pumping' mean in the context of the pumping lemma for context-free languages?

- **A.** Repeating a section of the string an arbitrary number of times
- **B.** Rewriting non-terminal symbols
- **C.** Removing ambiguity from the grammar
- **D.** Constructing a parse tree

**Answer:** **A** (Repeating a section of the string an arbitrary number of times)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0134`*

### 135. What is a Turing Machine?

- **A.** A theoretical model of computation that manipulates symbols on a strip of tape according to a set of rules
- **B.** A physical machine used to solve algebraic problems
- **C.** A machine used to perform graphical rendering
- **D.** A device used for sorting algorithms

**Answer:** **A** (A theoretical model of computation that manipulates symbols on a strip of tape according to a set of rules)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0135`*

### 136. Which of the following is true about the acceptance of a string by a Turing Machine?

- **A.** A string is accepted if the Turing Machine reaches a halting state
- **B.** A string is accepted if the Turing Machine loops infinitely
- **C.** A string is accepted if the Turing Machine visits each state at least once
- **D.** A string is accepted only if the tape is full

**Answer:** **A** (A string is accepted if the Turing Machine reaches a halting state)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0136`*

### 137. How does a Turing Machine act as a Language Recognizer?

- **A.** By accepting or rejecting strings based on their membership in a language
- **B.** By outputting a translation of the input string
- **C.** By computing the number of characters in the input string
- **D.** By generating random strings from the language

**Answer:** **A** (By accepting or rejecting strings based on their membership in a language)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0137`*

### 138. What does a Turing Machine with Multiple Tracks mean?

- **A.** A Turing Machine with multiple heads for reading and writing
- **B.** A Turing Machine with a single tape divided into multiple tracks
- **C.** A Turing Machine with multiple tapes, each with its own head
- **D.** A Turing Machine that can switch between different computation modes

**Answer:** **B** (A Turing Machine with a single tape divided into multiple tracks)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0138`*

### 139. What is the significance of the Church-Turing Thesis?

- **A.** It formalizes the concept of algorithmic computation and states that any problem solvable by an algorithm can be solved by a Turing Machine
- **B.** It describes the physical limitations of computers
- **C.** It proves that no machine can solve all computational problems
- **D.** It establishes that all programming languages are equivalent

**Answer:** **A** (It formalizes the concept of algorithmic computation and states that any problem solvable by an algorithm can be solved by a Turing Machine)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0139`*

### 140. What is a Universal Turing Machine?

- **A.** A Turing Machine that can simulate any other Turing Machine
- **B.** A Turing Machine that can solve any computational problem
- **C.** A Turing Machine with infinite memory
- **D.** A Turing Machine with multiple heads

**Answer:** **A** (A Turing Machine that can simulate any other Turing Machine)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0140`*

### 141. How does a Non-Deterministic Turing Machine differ from a Deterministic Turing Machine?

- **A.** A Non-Deterministic Turing Machine can have multiple possible moves from the same configuration
- **B.** A Non-Deterministic Turing Machine can never halt
- **C.** A Deterministic Turing Machine is faster than a Non-Deterministic one
- **D.** A Non-Deterministic Turing Machine uses multiple tapes

**Answer:** **A** (A Non-Deterministic Turing Machine can have multiple possible moves from the same configuration)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0141`*

### 142. What is reducibility in the context of Turing Machines?

- **A.** The ability to reduce one problem to another such that solving one problem helps in solving the other
- **B.** The ability to reduce the number of steps in a computation
- **C.** The reduction of the number of tapes used in a Turing Machine
- **D.** Reducing the input size to make computation faster

**Answer:** **A** (The ability to reduce one problem to another such that solving one problem helps in solving the other)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0142`*

### 143. What does it mean for a problem to be intractable?

- **A.** It means the problem cannot be solved efficiently (i.e., it requires more than polynomial time)
- **B.** It means the problem cannot be solved by any machine
- **C.** It means the problem can be solved only with multiple Turing Machines
- **D.** It means the problem requires infinite tape to solve

**Answer:** **A** (It means the problem cannot be solved efficiently (i.e., it requires more than polynomial time))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0143`*

### 144. What is the time complexity of a Turing Machine?

- **A.** The number of transitions the machine makes before halting
- **B.** The amount of space required by the tape
- **C.** The size of the input
- **D.** The number of states the Turing Machine enters during computation

**Answer:** **A** (The number of transitions the machine makes before halting)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0144`*

### 145. What is the purpose of encoding a Turing Machine?

- **A.** To represent the Turing Machine in a format that a Universal Turing Machine can simulate
- **B.** To reduce the size of the Turing Machine
- **C.** To translate the Turing Machine into a high-level programming language
- **D.** To simplify the design of the Turing Machine

**Answer:** **A** (To represent the Turing Machine in a format that a Universal Turing Machine can simulate)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0145`*

### 146. How does a Turing Machine with multiple tapes function?

- **A.** It uses several tapes, each with its own read/write head, to perform multiple operations simultaneously
- **B.** It divides one tape into multiple sections for different operations
- **C.** It duplicates the input onto multiple tapes for redundancy
- **D.** It runs faster by copying data between the tapes

**Answer:** **A** (It uses several tapes, each with its own read/write head, to perform multiple operations simultaneously)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0146`*

### 147. What is space complexity in the context of a Turing Machine?

- **A.** The amount of tape required to perform a computation
- **B.** The number of states the machine has
- **C.** The length of the input
- **D.** The number of transitions made during computation

**Answer:** **A** (The amount of tape required to perform a computation)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0147`*

### 148. What is the role of a Turing Machine as a Computing Function?

- **A.** To compute a function from its input to its output based on specific rules
- **B.** To process strings based on their grammar
- **C.** To divide the input string into tokens
- **D.** To generate random numbers

**Answer:** **A** (To compute a function from its input to its output based on specific rules)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0148`*

### 149. How does a Turing Machine enumerate strings of a language?

- **A.** By generating all strings that belong to the language one by one
- **B.** By randomly generating strings and checking their validity
- **C.** By using multiple tapes to store different strings
- **D.** By accepting only the shortest strings

**Answer:** **A** (By generating all strings that belong to the language one by one)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0149`*

### 150. In CFG, terminal symbols are denoted by _____.

- **A.** Lowercase letter
- **B.** Upper case letter
- **C.** Camel case letter
- **D.** Special characters

**Answer:** **A** (Lowercase letter)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0150`*

### 151. How do we denote the non-terminal symbol?

- **A.** Lowercase letter
- **B.** Upper case letter
- **C.** Camel case letter
- **D.** Numeric digit

**Answer:** **B** (Upper case letter)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0151`*

### 152. The input is scanned and replaced with the production rule from left to right in the ____ derivation.

- **A.** Rightmost derivation
- **B.** Leftmost derivation
- **C.** Bidirectional derivation
- **D.** Random derivation

**Answer:** **B** (Leftmost derivation)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0152`*

### 153. How do we read the input string in the rightmost derivation?

- **A.** From right to left
- **B.** From left to right
- **C.** From top to bottom
- **D.** Randomly

**Answer:** **A** (From right to left)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0153`*

### 154. The derivation tree is also known as ____.

- **A.** Comprehend tree
- **B.** Deviated tree
- **C.** Decipher tree
- **D.** Parse tree

**Answer:** **D** (Parse tree)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0154`*

### 155. In a parse tree, the root node always represents a ____ symbol.

- **A.** T (the final set of a terminal symbol)
- **B.** V (the final set of a non-terminal symbol)
- **C.** P (a set of production rules)
- **D.** S (the start symbol)

**Answer:** **D** (S (the start symbol))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0155`*

### 156. In a parse tree, the leaf node always contains ____.

- **A.** Non-terminal node
- **B.** Terminal node
- **C.** Both terminal and non-terminal nodes
- **D.** None of the above

**Answer:** **B** (Terminal node)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0156`*

### 157. A grammar is said to be ambiguous if ____.

- **A.** There exists more than one leftmost derivation
- **B.** More than one rightmost derivation
- **C.** More than one parse tree for the given input string
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0157`*

### 158. What do you mean by CNF?

- **A.** Chomsky's normal form
- **B.** Chimpken normal form
- **C.** Campbell's normal form
- **D.** None of the above

**Answer:** **A** (Chomsky's normal form)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0158`*

### 159. The extra memory in pushdown automata is known as ____.

- **A.** Heap
- **B.** Array
- **C.** Stack
- **D.** Queue

**Answer:** **C** (Stack)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0159`*

### 160. Among PDA and FA which is more powerful?

- **A.** PDA
- **B.** FA
- **C.** Both are equally powerful
- **D.** None of the above

**Answer:** **A** (PDA)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0160`*

### 161. Which of the following statement is True?

- **A.** Any language which can be acceptable by FA can also be acceptable by PDA
- **B.** Any language which can be acceptable by FA cannot be acceptable by PDA
- **C.** Only some languages are acceptable by PDA
- **D.** None of the above

**Answer:** **A** (Any language which can be acceptable by FA can also be acceptable by PDA)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0161`*

### 162. The CFG that accepts deterministic PDAs also allows non-deterministic PDAs?

- **A.** False
- **B.** True
- **C.** Depends on the grammar
- **D.** Not applicable

**Answer:** **B** (True)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0162`*

### 163. Which is more powerful NPDA (non-deterministic PDA) and DPDA (deterministic PDA)?

- **A.** NPDA
- **B.** DPDA
- **C.** Both are equally powerful
- **D.** None of the above

**Answer:** **A** (NPDA)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0163`*

### 164. According to Chomsky's hierarchy which of the following represents unrestricted grammar?

- **A.** TYPE 3
- **B.** TYPE 2
- **C.** TYPE 1
- **D.** TYPE 0

**Answer:** **D** (TYPE 0)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0164`*

### 165. According to Chomsky's hierarchy which of the following represents context-free grammar?

- **A.** TYPE 3
- **B.** TYPE 2
- **C.** TYPE 1
- **D.** TYPE 0

**Answer:** **B** (TYPE 2)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0165`*

### 166. According to Chomsky's hierarchy which of the following represents Regular grammar?

- **A.** TYPE 3
- **B.** TYPE 2
- **C.** TYPE 1
- **D.** TYPE 0

**Answer:** **A** (TYPE 3)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0166`*

### 167. According to Chomsky's hierarchy which of the following represents context-sensitive grammar?

- **A.** TYPE 3
- **B.** TYPE 2
- **C.** TYPE 1
- **D.** TYPE 0

**Answer:** **C** (TYPE 1)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0167`*

### 168. Which of the following automatons is the most powerful?

- **A.** Finite Automaton
- **B.** Pushdown Automaton
- **C.** Turing Machine
- **D.** None of the above

**Answer:** **C** (Turing Machine)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0168`*

### 169. Context-free grammar can be recognized by ____.

- **A.** Finite Automaton
- **B.** Pushdown Automaton
- **C.** Turing Machine
- **D.** None of the above

**Answer:** **B** (Pushdown Automaton)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0169`*

### 170. What is a Finite automaton?

- **A.** An automaton having an infinite number of states
- **B.** An automaton having a finite number of states
- **C.** An automaton that cannot accept any strings
- **D.** An automaton that accepts only empty strings

**Answer:** **B** (An automaton having a finite number of states)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0170`*

### 171. An automaton is made up of ____.

- **A.** States
- **B.** Transitions
- **C.** Both States & Transitions
- **D.** Actions

**Answer:** **C** (Both States & Transitions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0171`*

### 172. In the theory of automation, how do we represent states?

- **A.** Rectangle
- **B.** Arrow
- **C.** Circles
- **D.** Squares

**Answer:** **C** (Circles)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0172`*

### 173. In the theory of automation, how do we represent transitions?

- **A.** Triangle
- **B.** Circles
- **C.** Double circles
- **D.** Arrows

**Answer:** **D** (Arrows)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0173`*

### 174. ____ are entities or single objects that can be any letter, alphabet, or picture.

- **A.** Objects
- **B.** Transitions
- **C.** Symbols
- **D.** Characters

**Answer:** **C** (Symbols)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0174`*

### 175. What are the alphabets in the theory of computations?

- **A.** Alphabets are a finite set of symbols
- **B.** Alphabets are an infinite set of symbols
- **C.** Alphabets are a set of numbers
- **D.** Alphabets are a collection of characters

**Answer:** **A** (Alphabets are a finite set of symbols)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0175`*

### 176. Which of the following is used to denote alphabets?

- **A.** W
- **B.** ∑
- **C.** |W|
- **D.** A

**Answer:** **B** (∑)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0176`*

### 177. ____ is a finite collection of symbols from the alphabet.

- **A.** Switch
- **B.** String
- **C.** State
- **D.** Symbols

**Answer:** **B** (String)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0177`*

### 178. The string is denoted by ____.

- **A.** w
- **B.** A
- **C.** G
- **D.** s

**Answer:** **A** (w)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0178`*

### 179. A string with zero occurrences of symbols is known as an ____ string.

- **A.** Unfilled string
- **B.** End string
- **C.** Empty string
- **D.** Null string

**Answer:** **C** (Empty string)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0179`*

### 180. Empty string is denoted by ____.

- **A.** 0
- **B.** E
- **C.** $
- **D.** ε

**Answer:** **D** (ε)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0180`*

### 181. Length of a string is represented by ____.

- **A.** Null
- **B.** L
- **C.** |Length|
- **D.** |w|

**Answer:** **D** (|w|)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0181`*

### 182. Suppose w= 110. So, what would be the length of a string?

- **A.** 2
- **B.** 0
- **C.** 3
- **D.** 4

**Answer:** **C** (3)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0182`*

### 183. How many states do finite automata have?

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 4

**Answer:** **B** (2)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0183`*

### 184. A finite automaton is a collection of how many tuples?

- **A.** 5
- **B.** 4
- **C.** 3
- **D.** 2

**Answer:** **A** (5)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0184`*

### 185. How many types of finite automata are there?

- **A.** 4
- **B.** 3
- **C.** 5
- **D.** 2

**Answer:** **D** (2)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0185`*

### 186. In the ____, the machine only goes to one state for each input character.

- **A.** DFA
- **B.** NFA
- **C.** ENFA
- **D.** PFA

**Answer:** **A** (DFA)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0186`*

### 187. Does DFA accept null moves?

- **A.** Yes
- **B.** No
- **C.** Only in some cases
- **D.** Depends on the state

**Answer:** **B** (No)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0187`*

### 188. Does NFA accept null moves?

- **A.** Yes
- **B.** No
- **C.** Only in some cases
- **D.** Depends on the state

**Answer:** **A** (Yes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0188`*

### 189. In both NFA and DFA, several end states are possible.

- **A.** True
- **B.** False
- **C.** Only in NFA
- **D.** Only in DFA

**Answer:** **A** (True)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0189`*

### 190. Which of the following is utilized in Lexical Analysis in Compiler?

- **A.** DFA
- **B.** NFA
- **C.** Both
- **D.** None

**Answer:** **A** (DFA)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0190`*

### 191. Which of the following indicates accepting or final states?

- **A.** Double circles
- **B.** Triangle
- **C.** Double dash
- **D.** Square

**Answer:** **A** (Double circles)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0191`*

### 192. A transition diagram or state transition diagram is a ____ graph?

- **A.** Undirected
- **B.** Directed
- **C.** Bipartite
- **D.** Weighted

**Answer:** **B** (Directed)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0192`*

### 193. For specified input, there can be how many paths from the current state to the next state in DFA?

- **A.** Many
- **B.** None
- **C.** One
- **D.** Zero

**Answer:** **C** (One)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0193`*

### 194. DFA Transition function can be defined as ____.

- **A.** δ: Q x ∑→Q
- **B.** W: Q x ∑→Q
- **C.** δ: Q x ∑→W
- **D.** δ: Q x ∑→F

**Answer:** **A** (δ: Q x ∑→Q)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0194`*

### 195. In a ring topology, data flows in a ____ manner.

- **A.** Anti-clockwise
- **B.** Clockwise
- **C.** Random
- **D.** Bi-directional

**Answer:** **B** (Clockwise)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0195`*

### 196. NFA has how many states?

- **A.** 2
- **B.** 3
- **C.** 4
- **D.** 5

**Answer:** **D** (5)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0196`*

### 197. How do you define a transition function of NFA?

- **A.** δ: Q x ∑ →3Q
- **B.** δ: Q x ∑ →2Q
- **C.** δ: Q x ∑ →4Q
- **D.** δ: Q x ∑ →FQ

**Answer:** **B** (δ: Q x ∑ →2Q)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0197`*

### 198. The language accepted by finite automata can be easily described by simple expressions called ____.

- **A.** Constant expression
- **B.** Frequent expression
- **C.** Regular expression
- **D.** Conventional expression

**Answer:** **C** (Regular expression)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0198`*

### 199. A language can be defined as a set of ____.

- **A.** Strings
- **B.** Arrays
- **C.** Characters
- **D.** Numbers

**Answer:** **A** (Strings)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0199`*

### 200. How many types of grammars exist?

- **A.** 2
- **B.** 4
- **C.** 3
- **D.** 5

**Answer:** **B** (4)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0200`*

### 201. Which is the simplest type of grammar?

- **A.** Regular grammar
- **B.** Context-sensitive grammar
- **C.** Context-free grammar
- **D.** Phrase-structure grammar

**Answer:** **A** (Regular grammar)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0201`*

### 202. Which of the following is used to describe a regular language?

- **A.** BNF
- **B.** CFG
- **C.** Regular expression
- **D.** All of the above

**Answer:** **C** (Regular expression)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0202`*

### 203. Which machine can only accept regular languages?

- **A.** DFA
- **B.** NFA
- **C.** Both
- **D.** None

**Answer:** **A** (DFA)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0203`*

### 204. Q. What is the primary difference between raster graphics and vector graphics?

- **A.** Raster graphics are resolution-dependent, while vector graphics are resolution-independent.
- **B.** Vector graphics are always smaller in file size than raster graphics.
- **C.** Raster graphics can only display 2D images.
- **D.** Vector graphics use pixels for rendering.

**Answer:** **A** (Raster graphics are resolution-dependent, while vector graphics are resolution-independent.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0204`*

### 205. What is the role of the GPU in computer graphics rendering?

- **A.** To execute general-purpose computing tasks.
- **B.** To manage and process graphic data efficiently.
- **C.** To store images in memory.
- **D.** To output audio signals.

**Answer:** **B** (To manage and process graphic data efficiently.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0205`*

### 206. In computer graphics, what is 'aliasing' and how can it be minimized?

- **A.** Aliasing is the result of image compression; it can be minimized by using lower compression.
- **B.** Aliasing is the appearance of jagged edges; it can be minimized by using anti-aliasing techniques.
- **C.** Aliasing is the loss of detail; it can be minimized by increasing resolution.
- **D.** Aliasing is a type of graphic distortion; it can be minimized by adjusting brightness.

**Answer:** **B** (Aliasing is the appearance of jagged edges; it can be minimized by using anti-aliasing techniques.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0206`*

### 207. What is the purpose of texture mapping in 3D graphics?

- **A.** To add depth to flat images.
- **B.** To enhance the visual detail of 3D surfaces by applying images.
- **C.** To increase the frame rate of animations.
- **D.** To simplify the rendering process.

**Answer:** **B** (To enhance the visual detail of 3D surfaces by applying images.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0207`*

### 208. Which algorithm is commonly used for hidden surface determination in 3D rendering?

- **A.** Bresenham's Line Algorithm
- **B.** Z-buffer Algorithm
- **C.** Flood Fill Algorithm
- **D.** DDA Line Algorithm

**Answer:** **B** (Z-buffer Algorithm)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0208`*

### 209. What is a 'framebuffer' in graphics systems?

- **A.** A memory area used to hold data for input devices.
- **B.** A region of memory that stores pixel data for images being displayed.
- **C.** A type of storage for 3D models.
- **D.** A software component that processes graphics commands.

**Answer:** **B** (A region of memory that stores pixel data for images being displayed.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0209`*

### 210. What is the significance of the 'viewport' in computer graphics?

- **A.** It defines the area of the window where graphics are rendered.
- **B.** It is the process of projecting 3D objects into 2D space.
- **C.** It is a type of rendering pipeline.
- **D.** It refers to the maximum resolution of the display.

**Answer:** **A** (It defines the area of the window where graphics are rendered.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0210`*

### 211. In the context of computer graphics, what does 'shading' refer to?

- **A.** The technique of adding color to images.
- **B.** The process of calculating the color of surfaces based on light and material properties.
- **C.** The method of arranging graphics in layers.
- **D.** The technique of adjusting image contrast.

**Answer:** **B** (The process of calculating the color of surfaces based on light and material properties.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0211`*

### 212. Which of the following describes the 'rendering pipeline' in graphics processing?

- **A.** The sequence of steps taken to convert 3D models into 2D images.
- **B.** The method for compressing graphic files.
- **C.** The process of storing graphics in memory.
- **D.** The technique for displaying images on screens.

**Answer:** **A** (The sequence of steps taken to convert 3D models into 2D images.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0212`*

### 213. What is the role of a 'shader' in graphics programming?

- **A.** To create 3D models.
- **B.** To control the rendering process and determine the appearance of surfaces.
- **C.** To store graphic data in memory.
- **D.** To manage input from devices.

**Answer:** **B** (To control the rendering process and determine the appearance of surfaces.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0213`*

### 214. Which coordinate system is commonly used for representing 3D objects?

- **A.** Cartesian coordinate system
- **B.** Polar coordinate system
- **C.** Cylindrical coordinate system
- **D.** Spherical coordinate system

**Answer:** **A** (Cartesian coordinate system)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0214`*

### 215. What does the term 'ray tracing' refer to in computer graphics?

- **A.** A method of rasterization.
- **B.** A rendering technique for simulating realistic lighting effects by tracing the path of rays of light.
- **C.** A technique for creating vector graphics.
- **D.** A way of compressing graphic files.

**Answer:** **B** (A rendering technique for simulating realistic lighting effects by tracing the path of rays of light.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0215`*

### 216. What is 'normal mapping' used for in 3D graphics?

- **A.** To define the shape of a 3D object.
- **B.** To simulate detailed surface texture on 3D models without adding more polygons.
- **C.** To create animated graphics.
- **D.** To optimize rendering speed.

**Answer:** **B** (To simulate detailed surface texture on 3D models without adding more polygons.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0216`*

### 217. Which of the following describes 'bump mapping'?

- **A.** A technique to create 3D models.
- **B.** A method to simulate small surface details without increasing geometric complexity.
- **C.** A way to apply colors to 3D objects.
- **D.** A rendering technique for shadows.

**Answer:** **B** (A method to simulate small surface details without increasing geometric complexity.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0217`*

### 218. What does 'depth testing' accomplish in rendering?

- **A.** It determines the color of pixels.
- **B.** It checks whether a pixel is visible based on its depth value.
- **C.** It enhances the resolution of images.
- **D.** It manages memory allocation.

**Answer:** **B** (It checks whether a pixel is visible based on its depth value.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0218`*

### 219. Which algorithm is used for line drawing in computer graphics?

- **A.** Bresenham's Line Algorithm
- **B.** DDA Algorithm
- **C.** Midpoint Circle Algorithm
- **D.** Both A and B

**Answer:** **D** (Both A and B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0219`*

### 220. What is 'anti-aliasing' in computer graphics?

- **A.** A method to reduce the color depth of images.
- **B.** A technique to smooth out jagged edges in raster graphics.
- **C.** A process for compressing graphic files.
- **D.** A way to increase rendering speed.

**Answer:** **B** (A technique to smooth out jagged edges in raster graphics.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0220`*

### 221. Which of the following is a common data structure used for representing scene graphs in 3D graphics?

- **A.** Binary Tree
- **B.** Linked List
- **C.** Graph
- **D.** Stack

**Answer:** **C** (Graph)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0221`*

### 222. What is the purpose of a 'lighting model' in computer graphics?

- **A.** To determine the best display settings.
- **B.** To simulate how light interacts with surfaces.
- **C.** To compress graphics files.
- **D.** To process user input.

**Answer:** **B** (To simulate how light interacts with surfaces.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0222`*

### 223. What does 'Phong shading' achieve in rendering?

- **A.** It applies a uniform color across surfaces.
- **B.** It simulates the interaction of light with surfaces, providing smooth shading.
- **C.** It reduces the number of polygons in a model.
- **D.** It enhances image resolution.

**Answer:** **B** (It simulates the interaction of light with surfaces, providing smooth shading.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0223`*

### 224. Which of the following refers to the technique of creating a 3D illusion on a 2D surface?

- **A.** Texturing
- **B.** Perspective projection
- **C.** Rasterization
- **D.** Anti-aliasing

**Answer:** **B** (Perspective projection)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0224`*

### 225. What is 'particle systems' used for in computer graphics?

- **A.** To create complex 3D models.
- **B.** To simulate fuzzy or chaotic effects like fire, smoke, or rain.
- **C.** To optimize rendering performance.
- **D.** To store image data.

**Answer:** **B** (To simulate fuzzy or chaotic effects like fire, smoke, or rain.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0225`*

### 226. In computer graphics, what does 'keyframing' refer to?

- **A.** The process of storing images.
- **B.** A method of animating by setting specific frames at key intervals.
- **C.** A technique for compressing graphics.
- **D.** A way to improve image quality.

**Answer:** **B** (A method of animating by setting specific frames at key intervals.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0226`*

### 227. What is the primary advantage of using shaders in graphics programming?

- **A.** They allow for static image rendering.
- **B.** They enable more flexible and complex visual effects.
- **C.** They simplify the rendering process.
- **D.** They reduce memory usage.

**Answer:** **B** (They enable more flexible and complex visual effects.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0227`*

### 228. Which rendering technique is used for creating realistic images by simulating light transport?

- **A.** Rasterization
- **B.** Ray casting
- **C.** Ray tracing
- **D.** Scanline rendering

**Answer:** **C** (Ray tracing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0228`*

### 229. What is the primary purpose of a two-dimensional translation transformation?

- **A.** To change the size of an object.
- **B.** To rotate an object around a point.
- **C.** To move an object from one location to another.
- **D.** To reflect an object across a line.

**Answer:** **C** (To move an object from one location to another.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0229`*

### 230. In 2D graphics, what does a scaling transformation do?

- **A.** Changes the position of an object.
- **B.** Alters the size of an object.
- **C.** Rotates an object around the origin.
- **D.** Reflects an object over the x-axis.

**Answer:** **B** (Alters the size of an object.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0230`*

### 231. Which of the following describes the effect of a rotation transformation?

- **A.** It moves an object in a straight line.
- **B.** It changes the object's shape.
- **C.** It turns an object around a specified pivot point.
- **D.** It creates a mirror image of an object.

**Answer:** **C** (It turns an object around a specified pivot point.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0231`*

### 232. What type of transformation is used to flip an object over a specific axis?

- **A.** Scaling
- **B.** Translation
- **C.** Reflection
- **D.** Shearing

**Answer:** **C** (Reflection)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0232`*

### 233. In a shear transformation, what happens to an object?

- **A.** Its dimensions are altered proportionally.
- **B.** It is distorted along a particular axis.
- **C.** It is rotated to a different angle.
- **D.** It is moved to a new location.

**Answer:** **B** (It is distorted along a particular axis.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0233`*

### 234. What is a composite transformation?

- **A.** A transformation that involves only scaling.
- **B.** A combination of multiple transformations applied in sequence.
- **C.** A transformation that reflects an object.
- **D.** A process of rotating an object around multiple axes.

**Answer:** **B** (A combination of multiple transformations applied in sequence.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0234`*

### 235. What does the 2D viewing pipeline refer to?

- **A.** The process of rendering 3D objects on a 2D display.
- **B.** The method of scaling images.
- **C.** The sequence of transformations for viewing 2D objects.
- **D.** The technique for clipping polygons.

**Answer:** **A** (The process of rendering 3D objects on a 2D display.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0235`*

### 236. Which transformation is involved in converting world coordinates to screen coordinates?

- **A.** Reflection
- **B.** Viewing transformation
- **C.** Shear transformation
- **D.** Scaling

**Answer:** **B** (Viewing transformation)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0236`*

### 237. What is the purpose of clipping in computer graphics?

- **A.** To remove unnecessary objects from the scene.
- **B.** To enhance image quality.
- **C.** To optimize rendering speed.
- **D.** To transform coordinates.

**Answer:** **A** (To remove unnecessary objects from the scene.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0237`*

### 238. Which algorithm is known as the Cohen-Sutherland line clipping algorithm?

- **A.** A method for polygon clipping.
- **B.** A technique for clipping lines against rectangular clipping windows.
- **C.** An algorithm for anti-aliasing.
- **D.** A way to perform transformations.

**Answer:** **B** (A technique for clipping lines against rectangular clipping windows.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0238`*

### 239. What is the Liang-Barsky line clipping algorithm primarily used for?

- **A.** To clip polygons.
- **B.** To efficiently clip lines against rectangular boundaries.
- **C.** To apply transformations.
- **D.** To render 3D models.

**Answer:** **B** (To efficiently clip lines against rectangular boundaries.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0239`*

### 240. What is the main effect of a translation transformation on an object's coordinates?

- **A.** It increases the size of the object.
- **B.** It adds a fixed value to the object's coordinates.
- **C.** It rotates the object around its center.
- **D.** It reflects the object across a line.

**Answer:** **B** (It adds a fixed value to the object's coordinates.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0240`*

### 241. How does a scaling transformation affect the aspect ratio of an object?

- **A.** It maintains the aspect ratio.
- **B.** It always changes the aspect ratio.
- **C.** It can either change or maintain the aspect ratio, depending on the scaling factors.
- **D.** It has no effect on the aspect ratio.

**Answer:** **C** (It can either change or maintain the aspect ratio, depending on the scaling factors.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0241`*

### 242. In terms of matrix representation, how are 2D transformations typically expressed?

- **A.** Using 3x3 matrices.
- **B.** Using 4x4 matrices.
- **C.** Using 2x2 matrices.
- **D.** Using 1x1 matrices.

**Answer:** **A** (Using 3x3 matrices.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0242`*

### 243. What happens to the coordinates of a point (x, y) during a reflection transformation across the x-axis?

- **A.** The coordinates become (-x, y).
- **B.** The coordinates become (x, -y).
- **C.** The coordinates remain the same.
- **D.** The coordinates become (-x, -y).

**Answer:** **B** (The coordinates become (x, -y).)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0243`*

### 244. Which transformation can cause an object's dimensions to change while preserving its shape?

- **A.** Rotation
- **B.** Scaling
- **C.** Translation
- **D.** Reflection

**Answer:** **B** (Scaling)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0244`*

### 245. What type of transformation does a shearing operation perform?

- **A.** It distorts the object by shifting its parts in a direction parallel to a specific axis.
- **B.** It changes the object's size uniformly.
- **C.** It rotates the object around a specified point.
- **D.** It flips the object over a given axis.

**Answer:** **A** (It distorts the object by shifting its parts in a direction parallel to a specific axis.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0245`*

### 246. What is the result of applying a composite transformation involving translation followed by rotation?

- **A.** The object is only translated.
- **B.** The object is rotated around the origin.
- **C.** The object is rotated around its original position.
- **D.** The object is reflected.

**Answer:** **C** (The object is rotated around its original position.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0246`*

### 247. What is the primary purpose of a three-dimensional translation transformation?

- **A.** To change the size of a 3D object.
- **B.** To move a 3D object from one position to another.
- **C.** To rotate a 3D object around an axis.
- **D.** To reflect a 3D object across a plane.

**Answer:** **B** (To move a 3D object from one position to another.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0247`*

### 248. In 3D graphics, what does a scaling transformation do?

- **A.** Alters the orientation of a 3D object.
- **B.** Changes the dimensions of a 3D object.
- **C.** Moves a 3D object to a different location.
- **D.** Creates a mirror image of a 3D object.

**Answer:** **B** (Changes the dimensions of a 3D object.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0248`*

### 249. What is the effect of a rotation transformation in 3D graphics?

- **A.** It translates an object along a specified axis.
- **B.** It changes the object's size.
- **C.** It turns an object around a specified axis.
- **D.** It flips the object over a plane.

**Answer:** **C** (It turns an object around a specified axis.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0249`*

### 250. What type of transformation is used to create a mirror image of a 3D object?

- **A.** Scaling
- **B.** Translation
- **C.** Reflection
- **D.** Shearing

**Answer:** **C** (Reflection)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0250`*

### 251. In a shear transformation in 3D, what happens to an object?

- **A.** Its dimensions are altered uniformly.
- **B.** It is distorted along a specified plane.
- **C.** It is rotated around a specific axis.
- **D.** It is moved to a new location.

**Answer:** **B** (It is distorted along a specified plane.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0251`*

### 252. What is a composite transformation in the context of 3D graphics?

- **A.** A transformation that applies only scaling.
- **B.** A sequence of multiple transformations combined into one.
- **C.** A method to reflect an object in 3D space.
- **D.** A process that rotates an object about multiple axes.

**Answer:** **B** (A sequence of multiple transformations combined into one.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0252`*

### 253. What does the 3D viewing pipeline refer to?

- **A.** The process of rendering 2D images from 3D models.
- **B.** The sequence of transformations for viewing 3D objects.
- **C.** The technique for clipping 3D polygons.
- **D.** The method of projecting 3D objects onto a screen.

**Answer:** **B** (The sequence of transformations for viewing 3D objects.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0253`*

### 254. In perspective projection, what happens to objects as they move further away from the camera?

- **A.** They appear larger.
- **B.** They appear smaller.
- **C.** They maintain their size.
- **D.** They are distorted.

**Answer:** **B** (They appear smaller.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0254`*

### 255. Which of the following describes orthographic projection?

- **A.** Objects are projected onto the view plane along lines that converge at a single point.
- **B.** It preserves the dimensions and angles of objects.
- **C.** It simulates depth perception.
- **D.** It distorts the size of objects based on distance.

**Answer:** **B** (It preserves the dimensions and angles of objects.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0255`*

### 256. What is the main characteristic of parallel projection?

- **A.** Lines of projection converge at a point.
- **B.** Lines of projection are parallel.
- **C.** It uses a perspective view.
- **D.** It is not suitable for technical drawings.

**Answer:** **B** (Lines of projection are parallel.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0256`*

### 257. In terms of matrix representation, how are 3D transformations typically expressed?

- **A.** Using 3x3 matrices.
- **B.** Using 4x4 matrices.
- **C.** Using 2x2 matrices.
- **D.** Using 1x1 matrices.

**Answer:** **B** (Using 4x4 matrices.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0257`*

### 258. What happens to the coordinates of a point (x, y, z) during a reflection transformation across the xy-plane?

- **A.** The coordinates become (x, y, -z).
- **B.** The coordinates become (-x, y, z).
- **C.** The coordinates remain the same.
- **D.** The coordinates become (-x, -y, z).

**Answer:** **A** (The coordinates become (x, y, -z).)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0258`*

### 259. Which transformation can cause a 3D object's dimensions to change while maintaining its proportions?

- **A.** Rotation
- **B.** Scaling
- **C.** Translation
- **D.** Reflection

**Answer:** **B** (Scaling)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0259`*

### 260. What is the main goal of applying a composite transformation in 3D graphics?

- **A.** To simplify complex shapes.
- **B.** To apply multiple transformations simultaneously.
- **C.** To enhance color representation.
- **D.** To create realistic shadows.

**Answer:** **B** (To apply multiple transformations simultaneously.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0260`*

### 261. In the context of 3D transformations, what does the term 'local transformation' refer to?

- **A.** Transformations that affect the entire scene.
- **B.** Transformations applied to individual objects.
- **C.** Transformations that only affect the camera view.
- **D.** Transformations applied after rendering.

**Answer:** **B** (Transformations applied to individual objects.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0261`*

### 262. How is a 3D object typically rotated around the x-axis?

- **A.** By changing the y and z coordinates.
- **B.** By changing the x and z coordinates.
- **C.** By changing the x and y coordinates.
- **D.** By translating the object.

**Answer:** **A** (By changing the y and z coordinates.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0262`*

### 263. Which projection method is most commonly used in CAD applications for technical drawings?

- **A.** Perspective projection
- **B.** Orthographic projection
- **C.** Parallel projection
- **D.** Isometric projection

**Answer:** **B** (Orthographic projection)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0263`*

### 264. What does the term 'depth cueing' refer to in perspective projection?

- **A.** The technique of adjusting colors based on distance.
- **B.** The method of clipping objects based on their depth.
- **C.** The process of translating objects in the z-direction.
- **D.** The adjustment of object dimensions in projection.

**Answer:** **A** (The technique of adjusting colors based on distance.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH06-0264`*
