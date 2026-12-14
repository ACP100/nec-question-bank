# Chapter 7: Data Structures, Algorithms, Database and Operating Systems

**Total New Questions:** 533 *(deduplicated against your existing 100-question study notebook)*

---

### 1. In a semaphore problem, what does "18P, xV, ..." represent? `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** 18 signal operations and x wait operations
- **B.** 18 wait operations and x signal operations
- **C.** 18 processes and x variables
- **D.** 18 producers and x consumers

**Answer:** **B** (18 wait operations and x signal operations)

> **Explanation:** In semaphore terminology, **P** represents the wait operation, while **V** represents the signal operation. Therefore, "18P" indicates 18 wait operations.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0001`*

### 2. Iterative Deepening DFS space complexity is: `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** b^{d/2}
- **B.** O(bd)
- **C.** O(d)
- **D.** O(n)

**Answer:** **C** (O(d))

> **Explanation:** The **space complexity** of **Iterative Deepening Depth First Search (IDDFS)** is O(d), where d is the depth of the solution.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0002`*

### 3. Which of the following is a preemptive scheduling algorithm? `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** First-Come, First-Served (FCFS)
- **B.** Shortest Job Next (SJN)
- **C.** Round Robin (RR)
- **D.** Highest Response Ratio Next (HRRN)

**Answer:** **C** (Round Robin (RR))

> **Explanation:** **Round Robin (RR)** is a preemptive scheduling algorithm because it allows for time slicing, where each process is allocated a fixed time slice and can be preempted after its time is up. In contrast, **FCFS**, **SJN**, and **HRRN** are non-preemptive scheduling algorithms.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0003`*

### 4. Construct a binary search tree by using the postorder sequence given below. **Postorder:** 2, 4, 3, 7, 9, 8, 5. ``` `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** 5 / \ 3 8 / \ / \ 2 4 7 9 ``` ```
- **B.** 5 / \ 3 8 / / \ 2 7 9 / 4 ``` ```
- **C.** 5 / \ 3 9 / \ / 2 4 7 ``` ```
- **D.** 5 / \ 3 9 / \ \ 2 4 8 / 7 ```

**Answer:** **B** (5 / \ 3 8 / / \ 2 7 9 / 4 ``` ```)

> **Explanation:** The **postorder** sequence is 2, 4, 3, 7, 9, 8, 5.

To construct the binary search tree, we first take the last element in the postorder sequence (5) as the root. We then look for this root in the **inorder** sequence (which is the ascending order of nodes in a binary search tree), i.e., 2, 3, 4, 5, 7, 8, 9.

The elements to the left of the root in the **inorder** sequence form the left subtree, and those to the right form the right subtree. By recursively applying this approach, we can construct the binary search tree.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0004`*

### 5. In a multiprocessor environment, how is synchronization typically achieved? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** Using semaphores or mutexes
- **B.** Using shared memory
- **C.** Using cache coherence protocols
- **D.** Using message passing

**Answer:** **A** (Using semaphores or mutexes)

> **Explanation:** In a multiprocessor environment, synchronization is typically achieved using semaphores or mutexes. These tools help manage access to shared resources by ensuring that only one process or thread can access a critical section of code at a time, preventing race conditions.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0005`*

### 6. What is the purpose of virtual memory in operating systems? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** To provide an illusion of larger main memory than physically available
- **B.** To enhance the speed of the CPU
- **C.** To increase the security of the system
- **D.** To manage peripheral devices

**Answer:** **A** (To provide an illusion of larger main memory than physically available)

> **Explanation:** Virtual memory allows an operating system to use hard disk space to simulate extra memory, enabling larger programs to run than would be possible with only physical memory.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0006`*

### 7. What does `Ti <A, v1, v2>` typically represent in database systems? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** A table
- **B.** A transaction
- **C.** An attribute
- **D.** A view

**Answer:** **B** (A transaction)

> **Explanation:** In database systems, the notation ( Ti \<A, v1, v2> ) represents a **transaction** where ( A ) is an attribute, and ( v1 ) and ( v2 ) are the old and new values of the attribute.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0007`*

### 8. In a semaphore problem, what do P and V operations represent? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** P represents the signal operation (increment), and V represents the wait operation (decrement)
- **B.** P represents the wait operation (decrement), and V represents the signal operation (increment)
- **C.** Both represent the wait operation
- **D.** Both represent the signal operation

**Answer:** **B** (P represents the wait operation (decrement), and V represents the signal operation (increment))

> **Explanation:** In semaphore operations, ( P ) is used for the **wait** operation (decrement), and ( V ) is used for the **signal** operation (increment).

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0008`*

### 9. What is the purpose of normalization in database design? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** To increase data redundancy
- **B.** To reduce data integrity
- **C.** To reduce data redundancy and improve data integrity
- **D.** To increase database size

**Answer:** **C** (To reduce data redundancy and improve data integrity)

> **Explanation:** Normalization in database design is used to eliminate redundancy and ensure that data is stored in the most efficient way, thereby improving data integrity.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0009`*

### 10. What is the difference between Stack and Queue data structures? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** Stack is FIFO, Queue is LIFO
- **B.** Stack is LIFO, Queue is FIFO
- **C.** Both are FIFO
- **D.** Both are LIFO

**Answer:** **B** (Stack is LIFO, Queue is FIFO)

> **Explanation:** A stack operates on a Last-In-First-Out (LIFO) principle, while a queue operates on a First-In-First-Out (FIFO) principle.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0010`*

### 11. In the demand paging memory, a page table is held in registers. If it takes 1000ms to service a page fault and if the memory access time is 20ms, what is the effective access time for a page fault rate of 0.01? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** 30.8ms
- **B.** 40ms
- **C.** 22ms
- **D.** 29.8ms

**Answer:** **A** (30.8ms)

> **Explanation:** The effective access time (EAT) can be calculated using the formula: EAT = \left( 1 - \text{page fault rate} \right) \times \text{memory access time} + \text{page fault rate} \times \left( \text{page fault service time} + \text{memory access time} \right)

***

Substituting the given values:\
EAT = (1 - 0.01) \times 20 , \text{ms} + 0.01 \times (1000 , \text{ms} + 20 , \text{ms})\
EAT = 0.99 \times 20 , \text{ms} + 0.01 \times 1020 , \text{ms}\
EAT = 19.8 , \text{ms} + 10.2 , \text{ms} = 30.8 , \text{ms}

***

Thus, the effective access time is 30.8ms.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0011`*

### 12. A process refers to 5 pages (A, B, C, D, E) in the order: A, B, C, D, A, B, E, A, B, C, D, E. If the page replacement algorithm is FIFO, and the number of page frames is increased to 4, what happens to the number of page transfers? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** Decreases
- **B.** Increases
- **C.** Remains the same
- **D.** None of the mentioned

**Answer:** **B** (Increases)

> **Explanation:** In the FIFO (First-In-First-Out) page replacement algorithm:

* Pages are replaced in the order they were brought into memory.
* Increasing the number of page frames may sometimes lead to an increase in page faults due to the **Belady's Anomaly**.
* In this case, increasing the number of frames to 4 results in more page transfers as the anomaly occurs.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0012`*

### 13. What is a requirement of a binary tree? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Must be balanced
- **B.** Must be complete
- **C.** Must be sorted
- **D.** Must have at least one child for each node

**Answer:** **C** (Must be sorted)

> **Explanation:** A binary search tree (BST) must be sorted such that the left subtree contains nodes with values less than the root, and the right subtree contains nodes with values greater than the root.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0013`*

### 14. How many 16-bit registers are there in the 8085 microprocessor? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 4

**Answer:** **B** (2)

> **Explanation:** The 8085 microprocessor has two 16-bit registers: the stack pointer (SP) and the program counter (PC).

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0014`*

### 15. What is the purpose of a Wait-for graph? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Process scheduling
- **B.** Memory allocation
- **C.** Deadlock detection
- **D.** File management

**Answer:** **C** (Deadlock detection)

> **Explanation:** A Wait-for graph is used to detect deadlocks in a system by representing processes and the resources they are waiting for.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0015`*

### 16. Which SQL command removes content without altering the table structure? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** DROP
- **B.** TRUNCATE
- **C.** DELETE
- **D.** REMOVE

**Answer:** **C** (DELETE)

> **Explanation:** The `DELETE` command removes rows from a table without changing its structure.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0016`*

### 17. In the demand paging memory, a page table is held in registers. If it takes 1000 ms to service a page fault and if the memory access time is 10 ms, what is the effective access time for a page fault rate of 0.01? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** 12.9 ms
- **B.** 20.9 ms
- **C.** 19.9 ms
- **D.** 0.01 ms

**Answer:** **C** (19.9 ms)

> **Explanation:** The formula for effective access time is:\
\text{EAT} = (1 - \text{page fault rate}) \times \text{memory access time} + (\text{page fault rate}) \times (\text{page fault service time} + \text{memory access time})

Substituting the given values:\
\text{EAT} = (1 - 0.01) \times 10 + 0.01 \times (1000 + 10) = 9.9 + 10.1 = 19.9 , \text{ms}.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0017`*

### 18. What is the hash function used in the division method? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** h(k) = k/m
- **B.** h(k) = k mod m
- **C.** h(k) = m/k
- **D.** h(k) = m mod k

**Answer:** **B** (h(k) = k mod m)

> **Explanation:** * The **division method** of hashing uses the hash function **h(k) = k mod m**, where **k** is the key and **m** is the size of the hash table.
* This method ensures that the key is mapped to an index within the bounds of the table.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0018`*

### 19. Redundancy is reduced in a database table by using the ------------ form. `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** Abnormal
- **B.** Normal
- **C.** Special
- **D.** Exactly

**Answer:** **B** (Normal)

> **Explanation:** * **Normalization** is the process of organizing data in a database to reduce redundancy and dependency.
* By using **normal forms** (like 1NF, 2NF, 3NF), redundancy is minimized, ensuring efficient storage and data integrity.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0019`*

### 20. It is advisable, to store the -------- before applying the actual transaction to the database. `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** Data
- **B.** Logs
- **C.** Receive
- **D.** Record

**Answer:** **B** (Logs)

> **Explanation:** * It is advisable to store **logs** before applying the actual transaction to the database. This helps in tracking and recovering data in case of errors or failures during the transaction.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0020`*

### 21. What does the following function do for a given Linked List with the first node as head? ```c void fun1(struct node* head) { if (head == NULL) return; fun1(head->next); printf("%d ", head->data); } ``` `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** Prints all nodes of linked lists
- **B.** Prints all nodes of linked list in reverse order
- **C.** Prints alternate nodes of Linked List
- **D.** Prints alternate nodes in reverse order

**Answer:** **B** (Prints all nodes of linked list in reverse order)

> **Explanation:** * The function is a recursive function that traverses the linked list from the last node to the first.
* It calls itself for the `next` node before printing the current node's data, which results in printing the nodes in reverse order.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0021`*

### 22. Consider the following three processes in the FCFS. What is the average waiting time? | Process ID | Burst-time | Arrival-time | | ---------- | ---------- | ------------ | | P1 | 3 | 0 | | P2 | 6 | 3 | | P3 | 6 | 9 | `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** 2
- **B.** 3
- **C.** 4
- **D.** 5

**Answer:** **C** (4)

> **Explanation:** * In **First Come, First Serve (FCFS)** scheduling, the processes are executed in the order they arrive.
* The waiting time is the total time a process spends waiting in the ready queue before it starts executing.
* To calculate the average waiting time, first find the waiting time for each process:
  * Waiting time for P1 = 0 (since it is the first process)
  * Waiting time for P2 = 3 (since it arrives after P1 and waits until P1 finishes)
  * Waiting time for P3 = 9 (since it arrives after P2 and waits until P2 finishes)
* Average waiting time = \frac{0 + 3 + 9}{3} = 4

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0022`*

### 23. As a part of memory management, pages are replaced which would not be used for the longest duration of time in the future with ………… algorithm. `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** First in first out
- **B.** Optimal page replacement
- **C.** Least recently used
- **D.** Most recently used

**Answer:** **B** (Optimal page replacement)

> **Explanation:** The **Optimal page replacement** algorithm replaces the page that will not be used for the longest period of time in the future. This algorithm aims to minimize page faults but is not feasible for implementation due to the requirement of future knowledge.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0023`*

### 24. Which searching technique is guaranteed to find the optimal solution in a state space search problem, assuming no path costs? `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** Depth-first search (DFS)
- **B.** Breadth-first search (BFS)
- **C.** Hill climbing
- **D.** A\* search

**Answer:** **B** (Breadth-first search (BFS))

> **Explanation:** **Breadth-first search (BFS)** is guaranteed to find the optimal solution when there are no path costs, as it explores all states level by level.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0024`*

### 25. Which of the following is used to call a stored procedure? `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** Statement
- **B.** PreparedStatement
- **C.** CrudeStatement
- **D.** CallableStatement

**Answer:** **D** (CallableStatement)

> **Explanation:** **CallableStatement** is used to call stored procedures in a database. It allows calling functions or procedures in SQL from a Java application.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0025`*

### 26. What is the difference between a primitive data type and an abstract data type in programming?

- **A.** Primitive data types are basic and cannot be changed, while abstract data types can be modified.
- **B.** Primitive data types are simple, while abstract data types are complex.
- **C.** Primitive data types are defined by the programming language, while abstract data types are defined by the programmer.
- **D.** Primitive data types are stored in memory, while abstract data types are stored on disk.

**Answer:** **C** (Primitive data types are defined by the programming language, while abstract data types are defined by the programmer.)

> **Explanation:** * **Primitive Data Types:** These are the basic data types provided by the programming language itself, such as `int`, `float`, `char`, etc. They are predefined and cannot be broken down into simpler data types.
* **Abstract Data Types (ADTs):** These are data types that are defined by the programmer. They are more complex and can be composed of primitive data types or other ADTs. Examples include stacks, queues, and lists. ADTs are defined by their behavior (operations) rather than their implementation.
* **Conclusion:** The key difference is that primitive data types are built into the language, while ADTs are user-defined and can encapsulate both data and operations.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0026`*

### 27. Which of the following is a property of a relational database?

- **A.** Data is stored in tables
- **B.** Data is stored in a hierarchical structure
- **C.** Data is stored in a network structure
- **D.** Data is stored in a linked list

**Answer:** **A** (Data is stored in tables)

> **Explanation:** * **Relational Database:** A relational database organizes data into one or more tables (or relations) where each table consists of rows and columns. Each row represents a record, and each column represents a field or attribute.
* **Tables:** The primary structure in a relational database is the table, which is why option 1 is correct.
* **Hierarchical and Network Structures:** These are properties of other types of databases, such as hierarchical databases and network databases, respectively.
* **Linked List:** This is a data structure used in programming, not a property of relational databases.
* **Conclusion:** The correct property of a relational database is that data is stored in tables.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0027`*

### 28. Virtual memory is:

- **A.** An extremely large main memory
- **B.** An extremely large secondary memory
- **C.** An illusion of an extremely large main memory
- **D.** A type of memory used in supercomputers

**Answer:** **C** (An illusion of an extremely large main memory)

> **Explanation:** * **Virtual Memory:** Virtual memory is a memory management technique that provides an "illusion" of a larger main memory than physically available. It uses a combination of RAM and secondary storage (like a hard disk) to simulate a larger memory space.
* **How it works:** When the system runs out of physical RAM, it swaps out less frequently used pages of memory to disk and brings in the required pages from disk to RAM. This process is called **paging**.
* **Conclusion:** Virtual memory is not actual physical memory but an abstraction that allows programs to operate as if they have access to a larger memory space.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0028`*

### 29. What is the worst-case time complexity of Quick Sort when selecting the first element as pivot on an already sorted array?

- **A.** O(N log N)
- **B.** O(N^2)
- **C.** O(N)
- **D.** O(log N)

**Answer:** **B** (O(N^2))

> **Explanation:** When the array is already sorted and the first element is chosen as pivot, partitions become completely unbalanced (0 and N-1 elements), resulting in O(N^2) quadratic time.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0029`*

### 30. An AVL tree is a self-balancing binary search tree where the balance factor of every node must be:

- **A.** Strictly 0
- **B.** -1, 0, or +1
- **C.** Between -2 and +2
- **D.** Equal to the node height

**Answer:** **B** (-1, 0, or +1)

> **Explanation:** In an AVL tree, the balance factor (height(left subtree) - height(right subtree)) of every node is constrained to {-1, 0, +1}, guaranteeing O(log N) lookup and insertion.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0030`*

### 31. In relational database design, Boyce-Codd Normal Form (BCNF) strictly requires that for every non-trivial functional dependency X -> Y:

- **A.** Y must be a prime attribute
- **B.** X must be a superkey (candidate key)
- **C.** The table must have no composite primary keys
- **D.** Multi-valued dependencies must be eliminated

**Answer:** **B** (X must be a superkey (candidate key))

> **Explanation:** BCNF is a stricter version of 3NF: for every non-trivial functional dependency X -> Y, the determinant X must be a superkey of the relation.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0031`*

### 32. In operating systems, which CPU scheduling algorithm is completely preemptive and guarantees minimum average waiting time?

- **A.** First-Come First-Served (FCFS)
- **B.** Shortest Remaining Time First (SRTF)
- **C.** Round Robin with large quantum
- **D.** Priority Scheduling without aging

**Answer:** **B** (Shortest Remaining Time First (SRTF))

> **Explanation:** Shortest Remaining Time First (SRTF) is the preemptive version of SJF and provably gives the minimum average waiting time for any set of processes.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0032`*

### 33. Which of the following is NOT one of Coffman's four necessary conditions for a system deadlock to occur?

- **A.** Mutual Exclusion
- **B.** Hold and Wait
- **C.** Preemption of resources by OS
- **D.** Circular Wait

**Answer:** **C** (Preemption of resources by OS)

> **Explanation:** The condition is NO preemption: resources cannot be forcibly seized from a process holding them; they must be released voluntarily.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0033`*

### 34. What is the phenomenon where increasing the number of page frames leads to an increase in the number of page faults under FIFO page replacement?

- **A.** Belady's Anomaly
- **B.** Thrashing
- **C.** Convoy Effect
- **D.** Starvation

**Answer:** **A** (Belady's Anomaly)

> **Explanation:** Belady's anomaly occurs in FIFO page replacement where adding more memory frames unexpectedly increases the total number of page faults.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH07-0034`*

### 35. Which data structure follows the Last-In-First-Out (LIFO) principle?

- **A.** Queue
- **B.** Stack
- **C.** Linked List
- **D.** Tree

**Answer:** **B** (Stack)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0035`*

### 36. The postfix expression for the infix expression A+B*C is:

- **A.** ABC+*
- **B.** AB+C*
- **C.** ABC*+
- **D.** +A*BC

**Answer:** **C** (ABC*+)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0036`*

### 37. Which data structure follows the First-In-First-Out (FIFO) principle?

- **A.** Queue
- **B.** Stack
- **C.** Linked List
- **D.** Tree

**Answer:** **A** (Queue)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0037`*

### 38. An AVL tree is:

- **A.** A binary search tree
- **B.** A balanced binary search tree
- **C.** A complete binary tree
- **D.** A full binary tree

**Answer:** **B** (A balanced binary search tree)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0038`*

### 39. In a singly linked list, each node contains:

- **A.** Data and a pointer to the previous node
- **B.** Data and a pointer to the next node
- **C.** Data and pointers to both previous and next nodes
- **D.** Only data

**Answer:** **B** (Data and a pointer to the next node)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0039`*

### 40. Which notation is used to represent the upper bound of an algorithm's time complexity?

- **A.** Big Oh (O)
- **B.** Omega (Ω)
- **C.** Theta (Θ)
- **D.** Delta (Δ)

**Answer:** **A** (Big Oh (O))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0040`*

### 41. Which of the following is NOT a type of linked list?

- **A.** Singly Linked List
- **B.** Doubly Linked List
- **C.** Circular Linked List
- **D.** Binary Linked List

**Answer:** **D** (Binary Linked List)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0041`*

### 42. The height of a complete binary tree with n nodes is:

- **A.** log₂n
- **B.** n/2
- **C.** ⌊log₂n⌋
- **D.** n-1

**Answer:** **C** (⌊log₂n⌋)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0042`*

### 43. Which sorting algorithm has the best average-case time complexity?

- **A.** Bubble Sort
- **B.** Insertion Sort
- **C.** Quick Sort
- **D.** Selection Sort

**Answer:** **C** (Quick Sort)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0043`*

### 44. Which traversal of a binary tree visits the root node first?

- **A.** In-order
- **B.** Pre-order
- **C.** Post-order
- **D.** Level-order

**Answer:** **B** (Pre-order)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0044`*

### 45. The time complexity of binary search is:

- **A.** O(n)
- **B.** O(log n)
- **C.** O(n log n)
- **D.** O(n²)

**Answer:** **B** (O(log n))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0045`*

### 46. Binary search can be applied to:

- **A.** Any list
- **B.** Sorted list only
- **C.** Linked list only
- **D.** Unsorted list only

**Answer:** **B** (Sorted list only)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0046`*

### 47. A collision in hashing occurs when:

- **A.** Two different keys hash to the same value
- **B.** A key cannot be hashed
- **C.** The hash table is full
- **D.** The hash function returns a negative value

**Answer:** **A** (Two different keys hash to the same value)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0047`*

### 48. Hashing is used for:

- **A.** Sorting data
- **B.** Fast data retrieval
- **C.** Data compression
- **D.** Data encryption

**Answer:** **B** (Fast data retrieval)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0048`*

### 49. Which algorithm finds the shortest path from a single source to all other vertices in a weighted graph?

- **A.** Prim's algorithm
- **B.** Kruskal's algorithm
- **C.** Dijkstra's algorithm
- **D.** Warshall's algorithm

**Answer:** **C** (Dijkstra's algorithm)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0049`*

### 50. Topological sorting can be applied to:

- **A.** Any graph
- **B.** Undirected graph
- **C.** Directed acyclic graph
- **D.** Complete graph

**Answer:** **C** (Directed acyclic graph)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0050`*

### 51. Which traversal of a graph uses a queue?

- **A.** Depth-First Search
- **B.** Breadth-First Search
- **C.** Both A and B
- **D.** Neither A nor B

**Answer:** **B** (Breadth-First Search)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0051`*

### 52. A minimum spanning tree of a graph is:

- **A.** A tree that connects all vertices with minimum total edge weight
- **B.** A tree with the minimum number of edges
- **C.** A tree with the minimum number of vertices
- **D.** A tree with the minimum height

**Answer:** **A** (A tree that connects all vertices with minimum total edge weight)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0052`*

### 53. Data abstraction in database systems refers to:

- **A.** Physical data organization
- **B.** Hiding implementation details
- **C.** Data compression
- **D.** Data encryption

**Answer:** **B** (Hiding implementation details)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0053`*

### 54. In an E-R diagram, an entity is represented by:

- **A.** Rectangle
- **B.** Ellipse
- **C.** Diamond
- **D.** Triangle

**Answer:** **A** (Rectangle)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0054`*

### 55. The primary key of a relation is:

- **A.** Any attribute
- **B.** An attribute that uniquely identifies each tuple
- **C.** The first attribute
- **D.** An attribute with the most values

**Answer:** **B** (An attribute that uniquely identifies each tuple)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0055`*

### 56. A weak entity in an E-R model is one that:

- **A.** Has few attributes
- **B.** Depends on another entity for identification
- **C.** Has no primary key
- **D.** Is not important to the database

**Answer:** **B** (Depends on another entity for identification)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0056`*

### 57. A relation is in First Normal Form (1NF) if:

- **A.** It has no repeating groups
- **B.** It has no partial dependencies
- **C.** It has no transitive dependencies
- **D.** It has no multi-valued dependencies

**Answer:** **A** (It has no repeating groups)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0057`*

### 58. A relation is in Second Normal Form (2NF) if:

- **A.** It is in 1NF and has no repeating groups
- **B.** It is in 1NF and has no partial dependencies
- **C.** It is in 1NF and has no transitive dependencies
- **D.** It is in 1NF and has no multi-valued dependencies

**Answer:** **B** (It is in 1NF and has no partial dependencies)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0058`*

### 59. SQL stands for:

- **A.** Structured Query Language
- **B.** Simple Query Language
- **C.** Standard Query Language
- **D.** System Query Language

**Answer:** **A** (Structured Query Language)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0059`*

### 60. A relation is in Third Normal Form (3NF) if:

- **A.** It is in 2NF and has no repeating groups
- **B.** It is in 2NF and has no partial dependencies
- **C.** It is in 2NF and has no transitive dependencies
- **D.** It is in 2NF and has no multi-valued dependencies

**Answer:** **C** (It is in 2NF and has no transitive dependencies)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0060`*

### 61. Which SQL command is used to modify existing data in a table?

- **A.** MODIFY
- **B.** ALTER
- **C.** CHANGE
- **D.** UPDATE

**Answer:** **D** (UPDATE)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0061`*

### 62. A view in SQL is:

- **A.** A physical table
- **B.** A virtual table based on a query
- **C.** A graphical representation of data
- **D.** A database schema

**Answer:** **B** (A virtual table based on a query)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0062`*

### 63. Which SQL command is used to create a new table?

- **A.** CREATE TABLE
- **B.** NEW TABLE
- **C.** ADD TABLE
- **D.** INSERT TABLE

**Answer:** **A** (CREATE TABLE)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0063`*

### 64. Which SQL command is used to add new data to a table?

- **A.** ADD
- **B.** CREATE
- **C.** INSERT
- **D.** UPDATE

**Answer:** **C** (INSERT)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0064`*

### 65. Relational algebra is:

- **A.** A procedural query language
- **B.** A non-procedural query language
- **C.** A data definition language
- **D.** A data manipulation language

**Answer:** **A** (A procedural query language)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0065`*

### 66. uery optimization in databases aims to:

- **A.** Reduce the size of the database
- **B.** Improve query execution efficiency
- **C.** Simplify query syntax
- **D.** Increase database security

**Answer:** **B** (Improve query execution efficiency)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0066`*

### 67. Serializability in transaction processing ensures:

- **A.** Transactions are executed in a specific order
- **B.** Concurrent transactions produce the same result as if executed serially
- **C.** Transactions are converted to a serial format
- **D.** Transactions are executed as quickly as possible

**Answer:** **B** (Concurrent transactions produce the same result as if executed serially)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0067`*

### 68. ACID properties in transaction processing stand for:

- **A.** Atomicity, Consistency, Isolation, Durability
- **B.** Availability, Consistency, Integrity, Durability
- **C.** Atomicity, Correctness, Integrity, Durability
- **D.** Availability, Consistency, Isolation, Distribution

**Answer:** **A** (Atomicity, Consistency, Isolation, Durability)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0068`*

### 69. A deadlock in database systems occurs when:

- **A.** The database is full
- **B.** Two or more transactions are waiting for each other to release locks
- **C.** A transaction is aborted
- **D.** The database server crashes

**Answer:** **B** (Two or more transactions are waiting for each other to release locks)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0069`*

### 70. Log-based recovery in database systems is used to:

- **A.** Prevent deadlocks
- **B.** Optimize queries
- **C.** Recover from system failures
- **D.** Encrypt data

**Answer:** **C** (Recover from system failures)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0070`*

### 71. Which of the following is NOT a type of operating system?

- **A.** Batch Operating System
- **B.** Time-Sharing Operating System
- **C.** Distributed Operating System
- **D.** Sequential Operating System

**Answer:** **D** (Sequential Operating System)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0071`*

### 72. The main function of an operating system is:

- **A.** To provide a user interface
- **B.** To manage computer resources
- **C.** To run application programs
- **D.** To provide internet connectivity

**Answer:** **B** (To manage computer resources)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0072`*

### 73. A process in an operating system is:

- **A.** A program in execution
- **B.** A program stored on disk
- **C.** A processor
- **D.** A thread

**Answer:** **A** (A program in execution)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0073`*

### 74. The process state when it is ready to run but waiting for the CPU is:

- **A.** Running
- **B.** Ready
- **C.** Blocked
- **D.** Terminated

**Answer:** **B** (Ready)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0074`*

### 75. Which scheduling algorithm gives the CPU to the process with the shortest expected processing time?

- **A.** First-Come-First-Served
- **B.** Shortest Job First
- **C.** Round Robin
- **D.** Priority Scheduling

**Answer:** **B** (Shortest Job First)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0075`*

### 76. A thread is:

- **A.** A heavy-weight process
- **B.** A light-weight process
- **C.** A program
- **D.** An operating system

**Answer:** **B** (A light-weight process)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0076`*

### 77. A critical region in concurrent programming is:

- **A.** A region of memory that cannot be accessed
- **B.** A segment of code that accesses shared resources
- **C.** A region of the disk that contains critical data
- **D.** A part of the operating system that manages critical processes

**Answer:** **B** (A segment of code that accesses shared resources)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0077`*

### 78. A race condition occurs when:

- **A.** Two processes compete for CPU time
- **B.** The outcome depends on the relative timing of events
- **C.** A process is running too fast
- **D.** A process is waiting for an event

**Answer:** **B** (The outcome depends on the relative timing of events)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0078`*

### 79. Mutual exclusion ensures that:

- **A.** All processes can access shared resources simultaneously
- **B.** Only one process can access a shared resource at a time
- **C.** Processes are executed in a specific order
- **D.** Processes are excluded from execution

**Answer:** **B** (Only one process can access a shared resource at a time)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0079`*

### 80. The difference between a mutex and a semaphore is:

- **A.** A mutex can only be used for mutual exclusion, while a semaphore can be used for both mutual exclusion and synchronization
- **B.** A semaphore can only be used for mutual exclusion, while a mutex can be used for both mutual exclusion and synchronization
- **C.** A mutex is faster than a semaphore
- **D.** A semaphore is used in Windows, while a mutex is used in Unix

**Answer:** **A** (A mutex can only be used for mutual exclusion, while a semaphore can be used for both mutual exclusion and synchronization)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0080`*

### 81. The dining philosophers problem is an example of:

- **A.** Deadlock
- **B.** Race condition
- **C.** Starvation
- **D.** All of these

**Answer:** **D** (All of these)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0081`*

### 82. Demand paging is:

- **A.** Loading pages into memory only when they are needed
- **B.** Loading all pages of a process before execution
- **C.** A technique to reduce page faults
- **D.** A page replacement algorithm

**Answer:** **A** (Loading pages into memory only when they are needed)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0082`*

### 83. A page fault occurs when:

- **A.** A page is corrupted
- **B.** A process accesses a page not in memory
- **C.** The page table is full
- **D.** A process terminates abnormally

**Answer:** **B** (A process accesses a page not in memory)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0083`*

### 84. A file in an operating system is:

- **A.** A collection of related records
- **B.** A named collection of related information
- **C.** A physical storage unit
- **D.** A system program

**Answer:** **B** (A named collection of related information)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0084`*

### 85. A directory in a file system is:

- **A.** A file containing other files
- **B.** A special type of file that contains file names and pointers
- **C.** A physical location on disk
- **D.** A memory location

**Answer:** **B** (A special type of file that contains file names and pointers)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0085`*

### 86. File allocation methods include:

- **A.** Contiguous, linked, and indexed allocation
- **B.** Sequential, random, and direct allocation
- **C.** Primary, secondary, and tertiary allocation
- **D.** Fixed, dynamic, and static allocation

**Answer:** **A** (Contiguous, linked, and indexed allocation)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0086`*

### 87. Fragmentation in file systems refers to:

- **A.** Breaking a file into fragments
- **B.** Wasted space due to allocation methods
- **C.** Corrupted files
- **D.** File system errors

**Answer:** **B** (Wasted space due to allocation methods)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0087`*

### 88. Which of the following is NOT a responsibility of a system administrator?

- **A.** User account management
- **B.** System startup and shutdown
- **C.** Application development
- **D.** Backup management

**Answer:** **C** (Application development)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0088`*

### 89. The time complexity of searching in a binary search tree in the worst case is:

- **A.** O(1)
- **B.** O(log n)
- **C.** O(n)
- **D.** O(n²)

**Answer:** **C** (O(n))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0089`*

### 90. The time complexity of insertion in a singly linked list at the beginning is:

- **A.** O(1)
- **B.** O(log n)
- **C.** O(n)
- **D.** O(n²)

**Answer:** **A** (O(1))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0090`*

### 91. Which of the following is NOT a collision resolution technique in hashing?

- **A.** Open addressing
- **B.** Chaining
- **C.** Double hashing
- **D.** Sorting

**Answer:** **D** (Sorting)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0091`*

### 92. Which normal form deals with multi-valued dependencies?

- **A.** 3NF
- **B.** BCNF
- **C.** 4NF
- **D.** 5NF

**Answer:** **C** (4NF)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0092`*

### 93. The time complexity of Prim's algorithm for finding a minimum spanning tree using an adjacency matrix is:

- **A.** O(V²)
- **B.** O(E log V)
- **C.** O(V + E)
- **D.** O(V log E)

**Answer:** **A** (O(V²))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0093`*

### 94. Which SQL clause is used to filter rows?

- **A.** SELECT
- **B.** FROM
- **C.** WHERE
- **D.** GROUP BY

**Answer:** **C** (WHERE)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0094`*

### 95. A trigger in SQL is:

- **A.** A type of query
- **B.** A stored procedure that automatically executes when an event occurs
- **C.** A constraint on a table
- **D.** A type of join

**Answer:** **B** (A stored procedure that automatically executes when an event occurs)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0095`*

### 96. Which of the following is NOT a process state?

- **A.** New
- **B.** Ready
- **C.** Running
- **D.** Idle

**Answer:** **D** (Idle)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0096`*

### 97. The two-phase locking protocol is used for:

- **A.** Deadlock prevention
- **B.** Ensuring serializability
- **C.** Query optimization
- **D.** Data recovery

**Answer:** **B** (Ensuring serializability)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0097`*

### 98. Context switching refers to:

- **A.** Changing the context of a program
- **B.** Switching from user mode to kernel mode
- **C.** Saving the state of one process and loading the state of another
- **D.** Switching between different user interfaces

**Answer:** **C** (Saving the state of one process and loading the state of another)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0098`*

### 99. The worst-case time complexity of Quicksort is:

- **A.** O(n)
- **B.** O(n log n)
- **C.** O(n²)
- **D.** O(n³)

**Answer:** **C** (O(n²))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0099`*

### 100. Which sorting algorithm is based on the divide-and-conquer strategy?

- **A.** Insertion Sort
- **B.** Selection Sort
- **C.** Bubble Sort
- **D.** Merge Sort

**Answer:** **D** (Merge Sort)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH07-0100`*

### 101. Which of the following is an example of a linear data structure?

- **A.** Tree
- **B.** Graph
- **C.** Array
- **D.** Heap

**Answer:** **C** (Array)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0101`*

### 102. In time complexity analysis, what does O(1) signify?

- **A.** Constant time
- **B.** Logarithmic time
- **C.** Linear time
- **D.** Exponential time

**Answer:** **A** (Constant time)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0102`*

### 103. Which of the following is a type of non-linear data structure?

- **A.** Queue
- **B.** Tree
- **C.** Stack
- **D.** Array

**Answer:** **B** (Tree)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0103`*

### 104. Which notation represents the worst-case time complexity?

- **A.** Omega (Î©)
- **B.** Theta (Î˜)
- **C.** Big Oh (O)
- **D.** Small oh (o)

**Answer:** **C** (Big Oh (O))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0104`*

### 105. In an array, how is the time complexity to access an element at a known index?

- **A.** O(log n)
- **B.** O(n)
- **C.** O(1)
- **D.** O(n^2)

**Answer:** **C** (O(1))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0105`*

### 106. Which data structure is based on the Last In, First Out (LIFO) principle?

- **A.** Queue
- **B.** Stack
- **C.** Tree
- **D.** Linked list

**Answer:** **B** (Stack)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0106`*

### 107. What is the best case time complexity of the Bubble Sort algorithm?

- **A.** O(n)
- **B.** O(n^2)
- **C.** O(log n)
- **D.** O(n log n)

**Answer:** **A** (O(n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0107`*

### 108. Which notation represents the best-case time complexity?

- **A.** Big Oh (O)
- **B.** Theta (Î˜)
- **C.** Omega (Î©)
- **D.** Small oh (o)

**Answer:** **C** (Omega (Î©))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0108`*

### 109. What is the time complexity to search for an element in a sorted array using Binary Search?

- **A.** O(n)
- **B.** O(log n)
- **C.** O(n^2)
- **D.** O(n log n)

**Answer:** **B** (O(log n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0109`*

### 110. Which data structure is used for Breadth First Search (BFS) in a graph?

- **A.** Stack
- **B.** Queue
- **C.** Priority Queue
- **D.** Tree

**Answer:** **B** (Queue)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0110`*

### 111. In linked lists, what does each node consist of?

- **A.** Data and a pointer
- **B.** Data only
- **C.** A pointer only
- **D.** Data and an index

**Answer:** **A** (Data and a pointer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0111`*

### 112. What is the space complexity of an algorithm?

- **A.** Amount of memory used by the algorithm
- **B.** Time taken by the algorithm
- **C.** Number of steps in the algorithm
- **D.** Efficiency of the algorithm

**Answer:** **A** (Amount of memory used by the algorithm)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0112`*

### 113. Which of the following is true about time complexity?

- **A.** It measures the space used by the algorithm.
- **B.** It measures the running time of the algorithm.
- **C.** It measures the structure of data.
- **D.** It measures how data is sorted.

**Answer:** **B** (It measures the running time of the algorithm.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0113`*

### 114. What does Theta (Î˜) notation represent in algorithm analysis?

- **A.** Worst case time complexity
- **B.** Average case time complexity
- **C.** Best case time complexity
- **D.** Both best and worst case time complexity

**Answer:** **B** (Average case time complexity)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0114`*

### 115. What is the result of evaluating the postfix expression '34 5 6 +'?

- **A.** 34
- **B.** 132
- **C.** 198
- **D.** 120

**Answer:** **C** (198)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0115`*

### 116. In which scenario would a stack be preferable over a queue?

- **A.** When processing data in order of arrival
- **B.** When implementing function calls
- **C.** When needing to store items for later retrieval
- **D.** When searching for specific elements

**Answer:** **B** (When implementing function calls)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0116`*

### 117. Which of the following is true for the dequeue operation in a queue?

- **A.** It adds an element to the front of the queue
- **B.** It removes an element from the front of the queue
- **C.** It removes an element from the rear of the queue
- **D.** It retrieves the last element in the queue

**Answer:** **B** (It removes an element from the front of the queue)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0117`*

### 118. When converting the infix expression 'A + B * C' to postfix, what is the resulting expression?

- **A.** ABC*+
- **B.** AB+C*
- **C.** A+B*C
- **D.** AB*C+

**Answer:** **A** (ABC*+)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0118`*

### 119. In an array implementation of a list, what is the time complexity of inserting an element at the end if there is space available?

- **A.** O(1)
- **B.** O(n)
- **C.** O(log n)
- **D.** O(n^2)

**Answer:** **A** (O(1))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0119`*

### 120. What is the main characteristic of a stack data structure?

- **A.** Supports random access
- **B.** Follows LIFO (Last In First Out) principle
- **C.** Follows FIFO (First In First Out) principle
- **D.** Can store multiple data types

**Answer:** **B** (Follows LIFO (Last In First Out) principle)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0120`*

### 121. Which data structure is commonly used for backtracking algorithms?

- **A.** Queue
- **B.** Stack
- **C.** Array
- **D.** Linked List

**Answer:** **B** (Stack)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0121`*

### 122. In an array implementation of a list, what is the maximum size determined by?

- **A.** The amount of available memory
- **B.** The maximum number of elements the array can hold
- **C.** The type of data stored
- **D.** The operations performed on the array

**Answer:** **B** (The maximum number of elements the array can hold)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0122`*

### 123. What is the complexity of inserting an element in the front of a doubly linked list?

- **A.** O(1)
- **B.** O(n)
- **C.** O(log n)
- **D.** O(n^2)

**Answer:** **A** (O(1))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0123`*

### 124. What operation is performed by the push method in a stack?

- **A.** Add an element to the top of the stack
- **B.** Remove the top element from the stack
- **C.** Retrieve the top element without removing it
- **D.** Clear the stack

**Answer:** **A** (Add an element to the top of the stack)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0124`*

### 125. Which of the following expressions is a valid postfix expression?

- **A.** AB+C*
- **B.** A B + C *
- **C.** + A B C
- **D.** A + B * C

**Answer:** **B** (A B + C *)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0125`*

### 126. Which of the following is not a stack application?

- **A.** Expression evaluation
- **B.** Undo operations in software
- **C.** Browser history navigation
- **D.** Scheduling tasks

**Answer:** **D** (Scheduling tasks)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0126`*

### 127. How do you represent a queue using two stacks?

- **A.** By reversing the order of elements in the first stack
- **B.** By using one stack for enqueue and one for dequeue
- **C.** By storing elements in a sorted order
- **D.** By adding elements to both stacks simultaneously

**Answer:** **B** (By using one stack for enqueue and one for dequeue)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0127`*

### 128. In a circular queue, what is the main advantage?

- **A.** It allows continuous insertion and deletion of elements
- **B.** It eliminates the problem of wasted space
- **C.** It can grow dynamically
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0128`*

### 129. What is the result of evaluating the postfix expression '5 1 2 + 4 * + 3 -'?

- **A.** 14
- **B.** 10
- **C.** 12
- **D.** 11

**Answer:** **A** (14)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0129`*

### 130. Which data structure is ideal for implementing a recursive algorithm?

- **A.** Array
- **B.** Stack
- **C.** Queue
- **D.** Linked List

**Answer:** **B** (Stack)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0130`*

### 131. In the context of queues, what does the term 'enqueue' refer to?

- **A.** Removing an element from the queue
- **B.** Adding an element to the queue
- **C.** Retrieving an element from the front
- **D.** Clearing all elements from the queue

**Answer:** **B** (Adding an element to the queue)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0131`*

### 132. Which of the following is a characteristic of a linked list compared to an array?

- **A.** Faster access time
- **B.** Dynamic size
- **C.** Contiguous memory allocation
- **D.** Simplicity in implementation

**Answer:** **B** (Dynamic size)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0132`*

### 133. What does the time complexity for searching an element in an unsorted array generally become?

- **A.** O(1)
- **B.** O(n)
- **C.** O(log n)
- **D.** O(n^2)

**Answer:** **B** (O(n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0133`*

### 134. Which of the following best describes a priority queue?

- **A.** Elements are processed based on arrival time
- **B.** Elements are processed in sorted order
- **C.** Elements are processed based on priority
- **D.** All of the above

**Answer:** **C** (Elements are processed based on priority)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0134`*

### 135. In an array-based stack implementation, what happens when the stack is full?

- **A.** The stack automatically expands
- **B.** It leads to a stack overflow error
- **C.** The last element is removed
- **D.** New elements cannot be added until some are removed

**Answer:** **B** (It leads to a stack overflow error)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0135`*

### 136. When using an array to implement a stack, what is the time complexity for the pop operation?

- **A.** O(1)
- **B.** O(n)
- **C.** O(log n)
- **D.** O(n^2)

**Answer:** **A** (O(1))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0136`*

### 137. What is a key characteristic of a static list structure?

- **A.** It can change size dynamically
- **B.** It has a fixed size
- **C.** It uses linked nodes
- **D.** It does not allow duplicates

**Answer:** **B** (It has a fixed size)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0137`*

### 138. Which of the following best describes a dynamic list structure?

- **A.** Size is determined at compile time
- **B.** Can change size during runtime
- **C.** Uses a fixed amount of memory
- **D.** Cannot store null values

**Answer:** **B** (Can change size during runtime)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0138`*

### 139. In a singly linked list, how do you access the last element?

- **A.** Directly by index
- **B.** By traversing the list from the head
- **C.** By using a tail pointer
- **D.** Both B and C

**Answer:** **D** (Both B and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0139`*

### 140. Which operation is not typically associated with linked lists?

- **A.** Insertion
- **B.** Deletion
- **C.** Random access
- **D.** Traversal

**Answer:** **C** (Random access)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0140`*

### 141. What is the primary difference between a singly linked list and a doubly linked list?

- **A.** Memory usage
- **B.** Direction of traversal
- **C.** Number of pointers per node
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0141`*

### 142. How do you insert a node at the beginning of a singly linked list?

- **A.** Create a new node and point its next to the head
- **B.** Change the head to point to the new node
- **C.** Both A and B
- **D.** No insertion is possible

**Answer:** **C** (Both A and B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0142`*

### 143. Which of the following is an application of a doubly linked list?

- **A.** Implementing a stack
- **B.** Navigating a web browser's history
- **C.** Memory management
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0143`*

### 144. What is the time complexity of inserting a node at the end of a doubly linked list?

- **A.** O(1)
- **B.** O(n)
- **C.** O(log n)
- **D.** O(n^2)

**Answer:** **A** (O(1))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0144`*

### 145. In a circular linked list, what happens if you try to access an element at the end?

- **A.** It throws an error
- **B.** It points to the head
- **C.** It points to null
- **D.** It leads to an infinite loop

**Answer:** **B** (It points to the head)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0145`*

### 146. Which of the following linked list operations can lead to memory leaks if not managed properly?

- **A.** Insertion
- **B.** Deletion
- **C.** Traversal
- **D.** None of the above

**Answer:** **B** (Deletion)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0146`*

### 147. When deleting a node from a singly linked list, what must you update?

- **A.** The previous node's next pointer
- **B.** The next node's previous pointer
- **C.** The head pointer
- **D.** Both A and C

**Answer:** **D** (Both A and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0147`*

### 148. How do you represent a queue using linked lists?

- **A.** Use a singly linked list and add at the end
- **B.** Use a doubly linked list and add at the front
- **C.** Use a circular linked list for both ends
- **D.** Both A and C

**Answer:** **D** (Both A and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0148`*

### 149. Which data structure allows you to add and remove elements from both ends?

- **A.** Stack
- **B.** Queue
- **C.** Deque
- **D.** Array

**Answer:** **C** (Deque)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0149`*

### 150. Which of the following is true about a circular doubly linked list?

- **A.** The last node points to null
- **B.** The first node's previous pointer points to the last node
- **C.** Traversal is only one-way
- **D.** It does not allow duplicate values

**Answer:** **B** (The first node's previous pointer points to the last node)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0150`*

### 151. What is the main advantage of using linked lists over arrays?

- **A.** Faster access time
- **B.** Dynamic size
- **C.** Easier to implement
- **D.** Less memory usage

**Answer:** **B** (Dynamic size)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0151`*

### 152. How do you delete the last node in a singly linked list?

- **A.** Directly access it using its index
- **B.** Traverse to the second-to-last node
- **C.** Change the head pointer
- **D.** Use a temporary array

**Answer:** **B** (Traverse to the second-to-last node)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0152`*

### 153. In a doubly linked list, each node contains how many pointers?

- **A.** One
- **B.** Two
- **C.** Three
- **D.** None

**Answer:** **B** (Two)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0153`*

### 154. What is the time complexity for searching an element in a linked list?

- **A.** O(1)
- **B.** O(n)
- **C.** O(log n)
- **D.** O(n^2)

**Answer:** **B** (O(n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0154`*

### 155. Which data structure is typically used for implementing recursion?

- **A.** Queue
- **B.** Stack
- **C.** Linked List
- **D.** Tree

**Answer:** **B** (Stack)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0155`*

### 156. What operation can be performed in O(1) time in a doubly linked list?

- **A.** Deleting the first node
- **B.** Inserting at the end
- **C.** Searching for a node
- **D.** Accessing an element by index

**Answer:** **A** (Deleting the first node)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0156`*

### 157. When performing insertion in a linked list, what is essential to maintain?

- **A.** The order of elements
- **B.** The memory allocation
- **C.** The previous pointer (for doubly linked lists)
- **D.** Both A and C

**Answer:** **D** (Both A and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0157`*

### 158. In a stack implemented using a linked list, which operation is performed in O(1) time?

- **A.** Push
- **B.** Pop
- **C.** Peek
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0158`*

### 159. Which of the following operations requires traversing the entire linked list?

- **A.** Insertion at the end
- **B.** Deletion from the front
- **C.** Searching for a node
- **D.** Insertion at the front

**Answer:** **C** (Searching for a node)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0159`*

### 160. What is the main disadvantage of using linked lists?

- **A.** Requires extra memory for pointers
- **B.** Slower access time compared to arrays
- **C.** Difficult to implement
- **D.** Cannot store multiple data types

**Answer:** **A** (Requires extra memory for pointers)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0160`*

### 161. Which of the following statements is true about linked lists?

- **A.** They can store data of different types
- **B.** They are stored in contiguous memory locations
- **C.** They require less memory than arrays
- **D.** None of the above

**Answer:** **D** (None of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0161`*

### 162. In a stack, what is the result of popping from an empty stack?

- **A.** The top element is returned
- **B.** An error occurs
- **C.** Null is returned
- **D.** The stack remains unchanged

**Answer:** **B** (An error occurs)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0162`*

### 163. Which data structure would you choose to implement a browser's back button?

- **A.** Queue
- **B.** Stack
- **C.** Array
- **D.** Linked List

**Answer:** **B** (Stack)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0163`*

### 164. What is the primary purpose of a queue?

- **A.** Last In First Out (LIFO)
- **B.** First In First Out (FIFO)
- **C.** Random access
- **D.** None of the above

**Answer:** **B** (First In First Out (FIFO))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0164`*

### 165. Which of the following is a common application of stacks?

- **A.** Job scheduling
- **B.** Backtracking algorithms
- **C.** Queue implementations
- **D.** None of the above

**Answer:** **B** (Backtracking algorithms)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0165`*

### 166. How do you reverse a linked list?

- **A.** By swapping adjacent nodes
- **B.** By iterating through the list and changing pointers
- **C.** By creating a new list with the elements in reverse order
- **D.** Both B and C

**Answer:** **D** (Both B and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0166`*

### 167. Which of the following linked list types allows traversing in both directions?

- **A.** Singly linked list
- **B.** Doubly linked list
- **C.** Circular linked list
- **D.** Both B and C

**Answer:** **B** (Doubly linked list)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0167`*

### 168. What happens to the tail pointer when you delete the last node from a doubly linked list?

- **A.** It points to the head
- **B.** It becomes null
- **C.** It points to the second-to-last node
- **D.** It remains unchanged

**Answer:** **C** (It points to the second-to-last node)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0168`*

### 169. What is the maximum number of children a node can have in a binary tree?

- **A.** One
- **B.** Two
- **C.** Three
- **D.** Unlimited

**Answer:** **B** (Two)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0169`*

### 170. In a binary tree, what is the height of a tree with a single node?

- **A.** 0
- **B.** 1
- **C.** 2
- **D.** Undefined

**Answer:** **A** (0)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0170`*

### 171. What is the primary purpose of a binary search tree (BST)?

- **A.** To store data in a sorted manner
- **B.** To provide efficient searching
- **C.** To facilitate insertion and deletion
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0171`*

### 172. Which of the following is a characteristic of a complete binary tree?

- **A.** All levels are completely filled except possibly for the last level
- **B.** Every node has two children
- **C.** All nodes are filled from left to right
- **D.** Both A and C

**Answer:** **D** (Both A and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0172`*

### 173. What traversal method visits the root node first, then the left subtree, and finally the right subtree?

- **A.** In-order
- **B.** Pre-order
- **C.** Post-order
- **D.** Level-order

**Answer:** **B** (Pre-order)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0173`*

### 174. How do you perform a post-order traversal of a binary tree?

- **A.** Visit the left subtree, then the right subtree, and finally the root node
- **B.** Visit the root node, then the left subtree, and finally the right subtree
- **C.** Visit the right subtree, then the left subtree, and finally the root node
- **D.** Visit nodes level by level

**Answer:** **A** (Visit the left subtree, then the right subtree, and finally the root node)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0174`*

### 175. What is the depth of a node in a tree?

- **A.** The number of edges from the root to the node
- **B.** The number of edges from the node to the leaf
- **C.** The height of the node
- **D.** The number of nodes in the tree

**Answer:** **A** (The number of edges from the root to the node)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0175`*

### 176. In a binary tree, what is the level of the root node?

- **A.** 0
- **B.** 1
- **C.** 2
- **D.** Undefined

**Answer:** **A** (0)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0176`*

### 177. Which of the following is true about AVL trees?

- **A.** They are a type of binary search tree
- **B.** They maintain a balance factor
- **C.** They ensure O(log n) time complexity for insertions and deletions
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0177`*

### 178. How do you determine the balance factor of a node in an AVL tree?

- **A.** Height of the left subtree - height of the right subtree
- **B.** Height of the right subtree - height of the left subtree
- **C.** Number of children in the left subtree - number of children in the right subtree
- **D.** Number of nodes in the left subtree - number of nodes in the right subtree

**Answer:** **A** (Height of the left subtree - height of the right subtree)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0178`*

### 179. Which operation is performed to maintain the balance of an AVL tree after insertion?

- **A.** Left rotation
- **B.** Right rotation
- **C.** Double rotation
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0179`*

### 180. What is the worst-case time complexity for searching an element in an AVL tree?

- **A.** O(n)
- **B.** O(log n)
- **C.** O(n log n)
- **D.** O(1)

**Answer:** **B** (O(log n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0180`*

### 181. Which of the following traversals would result in a sorted output for a binary search tree?

- **A.** In-order
- **B.** Pre-order
- **C.** Post-order
- **D.** Level-order

**Answer:** **A** (In-order)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0181`*

### 182. In a binary tree, what is the maximum number of nodes at level 'l'?

- **A.** 2^l
- **B.** 2^(l+1) - 1
- **C.** l^2
- **D.** l + 1

**Answer:** **A** (2^l)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0182`*

### 183. Which traversal method is best suited for evaluating expressions in expression trees?

- **A.** Pre-order
- **B.** In-order
- **C.** Post-order
- **D.** Level-order

**Answer:** **C** (Post-order)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0183`*

### 184. What is a common application of binary trees?

- **A.** Implementing priority queues
- **B.** Storing hierarchical data
- **C.** Compression algorithms
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0184`*

### 185. In a binary tree, which node has no children?

- **A.** Leaf node
- **B.** Internal node
- **C.** Root node
- **D.** All nodes

**Answer:** **A** (Leaf node)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0185`*

### 186. Which of the following statements is true about a binary tree?

- **A.** Each node can have at most two children
- **B.** It can be empty
- **C.** It can be balanced or unbalanced
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0186`*

### 187. What is the main disadvantage of using a binary search tree?

- **A.** Poor search performance in the worst case
- **B.** Requires more memory
- **C.** Difficult to implement
- **D.** Cannot store duplicates

**Answer:** **A** (Poor search performance in the worst case)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0187`*

### 188. What is the height of a perfectly balanced binary tree with 'n' nodes?

- **A.** log(n)
- **B.** n
- **C.** n/2
- **D.** n - 1

**Answer:** **A** (log(n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0188`*

### 189. Which of the following is a valid operation in a binary tree?

- **A.** Inserting a new node
- **B.** Deleting a node
- **C.** Searching for a node
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0189`*

### 190. In which traversal method is the root node visited last?

- **A.** Pre-order
- **B.** In-order
- **C.** Post-order
- **D.** Level-order

**Answer:** **C** (Post-order)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0190`*

### 191. Which of the following trees is not a binary tree?

- **A.** Binary search tree
- **B.** AVL tree
- **C.** Red-Black tree
- **D.** B-tree

**Answer:** **D** (B-tree)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0191`*

### 192. What is the primary purpose of rotations in AVL trees?

- **A.** To change the data in nodes
- **B.** To maintain balance after insertions and deletions
- **C.** To improve search speed
- **D.** None of the above

**Answer:** **B** (To maintain balance after insertions and deletions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0192`*

### 193. What does it mean for a tree to be balanced?

- **A.** All leaves are at the same level
- **B.** The heights of the left and right subtrees differ by at most one
- **C.** Each node has two children
- **D.** All nodes have the same value

**Answer:** **B** (The heights of the left and right subtrees differ by at most one)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0193`*

### 194. Which of the following can be used to represent hierarchical data?

- **A.** Arrays
- **B.** Trees
- **C.** Graphs
- **D.** Both B and C

**Answer:** **D** (Both B and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0194`*

### 195. In a binary search tree, the left subtree contains values that are:

- **A.** Greater than the root
- **B.** Less than the root
- **C.** Equal to the root
- **D.** Randomly arranged

**Answer:** **B** (Less than the root)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0195`*

### 196. Which traversal visits nodes in the order: left subtree, root, right subtree?

- **A.** Pre-order
- **B.** In-order
- **C.** Post-order
- **D.** Level-order

**Answer:** **B** (In-order)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0196`*

### 197. What is the relationship between the number of nodes and the height of a complete binary tree?

- **A.** Height = log(n) + 1
- **B.** Height = n/2
- **C.** Height = n
- **D.** Height = 2^n

**Answer:** **A** (Height = log(n) + 1)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0197`*

### 198. How many rotations are required in the worst case when inserting a node in an AVL tree?

- **A.** One
- **B.** Two
- **C.** Three
- **D.** None

**Answer:** **B** (Two)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0198`*

### 199. What is the primary difference between internal and external sorting?

- **A.** Internal sorting uses more memory
- **B.** External sorting uses external storage
- **C.** Internal sorting is faster
- **D.** All of the above

**Answer:** **B** (External sorting uses external storage)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0199`*

### 200. Which sorting algorithm is known for its simplicity and works by building a sorted array one element at a time?

- **A.** Selection sort
- **B.** Insertion sort
- **C.** Merge sort
- **D.** Quick sort

**Answer:** **B** (Insertion sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0200`*

### 201. What is the time complexity of selection sort in the worst case?

- **A.** O(n)
- **B.** O(n log n)
- **C.** O(n^2)
- **D.** O(log n)

**Answer:** **C** (O(n^2))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0201`*

### 202. Which of the following sorting algorithms is based on the exchange of elements?

- **A.** Insertion sort
- **B.** Bubble sort
- **C.** Merge sort
- **D.** Heap sort

**Answer:** **B** (Bubble sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0202`*

### 203. What is the main advantage of merge sort?

- **A.** It is faster than quick sort
- **B.** It is stable and works well with large datasets
- **C.** It uses less memory
- **D.** It is easier to implement

**Answer:** **B** (It is stable and works well with large datasets)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0203`*

### 204. Which sorting algorithm divides the data into smaller parts, sorts them, and then merges them back together?

- **A.** Quick sort
- **B.** Merge sort
- **C.** Insertion sort
- **D.** Selection sort

**Answer:** **B** (Merge sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0204`*

### 205. What is the time complexity of radix sort?

- **A.** O(n)
- **B.** O(n log n)
- **C.** O(k*n), where k is the number of digits
- **D.** O(n^2)

**Answer:** **C** (O(k*n), where k is the number of digits)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0205`*

### 206. Which sorting algorithm uses a gap sequence to improve efficiency?

- **A.** Insertion sort
- **B.** Shell sort
- **C.** Bubble sort
- **D.** Selection sort

**Answer:** **B** (Shell sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0206`*

### 207. What data structure is used in heap sort?

- **A.** Stack
- **B.** Queue
- **C.** Binary tree
- **D.** Graph

**Answer:** **C** (Binary tree)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0207`*

### 208. What is the primary use of the Big 'O' notation?

- **A.** To measure time complexity
- **B.** To measure space complexity
- **C.** To compare algorithms
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0208`*

### 209. Which of the following is a characteristic of the binary search algorithm?

- **A.** It can only be applied to unsorted arrays
- **B.** It requires the array to be sorted
- **C.** It has a linear time complexity
- **D.** It is less efficient than sequential search

**Answer:** **B** (It requires the array to be sorted)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0209`*

### 210. What is the time complexity of a sequential search in the worst case?

- **A.** O(1)
- **B.** O(n)
- **C.** O(log n)
- **D.** O(n log n)

**Answer:** **B** (O(n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0210`*

### 211. How does a binary search tree support search operations?

- **A.** By using a linear search
- **B.** By comparing values and dividing the search space in half
- **C.** By storing data in sorted order
- **D.** Both B and C

**Answer:** **D** (Both B and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0211`*

### 212. Which search technique works by dividing the data into halves recursively?

- **A.** Sequential search
- **B.** Linear search
- **C.** Binary search
- **D.** Tree search

**Answer:** **C** (Binary search)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0212`*

### 213. In which of the following scenarios is a tree search most useful?

- **A.** When searching for an exact match
- **B.** When searching for ranges of values
- **C.** Both A and B
- **D.** None of the above

**Answer:** **C** (Both A and B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0213`*

### 214. What is the worst-case time complexity of a binary search?

- **A.** O(1)
- **B.** O(n)
- **C.** O(log n)
- **D.** O(n log n)

**Answer:** **C** (O(log n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0214`*

### 215. Which of the following sorting algorithms is not comparison-based?

- **A.** Quick sort
- **B.** Merge sort
- **C.** Radix sort
- **D.** Heap sort

**Answer:** **C** (Radix sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0215`*

### 216. What type of sort is bubble sort?

- **A.** Comparison sort
- **B.** Non-comparison sort
- **C.** Stable sort
- **D.** Both A and C

**Answer:** **D** (Both A and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0216`*

### 217. Which of the following algorithms has the best average-case time complexity for sorting?

- **A.** Bubble sort
- **B.** Insertion sort
- **C.** Quick sort
- **D.** Selection sort

**Answer:** **C** (Quick sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0217`*

### 218. What is the space complexity of merge sort?

- **A.** O(1)
- **B.** O(n)
- **C.** O(log n)
- **D.** O(n log n)

**Answer:** **B** (O(n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0218`*

### 219. Which search technique requires a sorted array and finds an element by repeatedly dividing the search space?

- **A.** Sequential search
- **B.** Binary search
- **C.** Interpolation search
- **D.** Tree search

**Answer:** **B** (Binary search)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0219`*

### 220. What is the primary disadvantage of quicksort?

- **A.** It is not stable
- **B.** It has a high space complexity
- **C.** It requires a sorted array
- **D.** It is slower than merge sort

**Answer:** **A** (It is not stable)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0220`*

### 221. In a heap, what is the relationship between the parent and child nodes?

- **A.** Parent is always less than child (min-heap)
- **B.** Parent is always greater than child (max-heap)
- **C.** Parent can be either less or greater than child
- **D.** Both A and B

**Answer:** **D** (Both A and B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0221`*

### 222. Which of the following algorithms is best suited for sorting linked lists?

- **A.** Quick sort
- **B.** Merge sort
- **C.** Heap sort
- **D.** Selection sort

**Answer:** **B** (Merge sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0222`*

### 223. What is a general search tree?

- **A.** A tree that contains a sequence of keys
- **B.** A tree that allows for more than two children per node
- **C.** A binary tree with additional pointers
- **D.** All of the above

**Answer:** **B** (A tree that allows for more than two children per node)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0223`*

### 224. In selection sort, what is done with the smallest element found in the unsorted portion of the array?

- **A.** It is ignored
- **B.** It is moved to the end
- **C.** It is swapped with the first unsorted element
- **D.** It is placed at the beginning of the sorted portion

**Answer:** **C** (It is swapped with the first unsorted element)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0224`*

### 225. What type of data structure is used to implement a priority queue?

- **A.** Array
- **B.** Linked list
- **C.** Heap
- **D.** Stack

**Answer:** **C** (Heap)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0225`*

### 226. Which sorting algorithm has the worst-case time complexity of O(n log n)?

- **A.** Bubble sort
- **B.** Insertion sort
- **C.** Merge sort
- **D.** Selection sort

**Answer:** **C** (Merge sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0226`*

### 227. What is the main characteristic of a stable sorting algorithm?

- **A.** It sorts elements in ascending order
- **B.** It maintains the relative order of equal elements
- **C.** It is faster than other algorithms
- **D.** It uses less memory

**Answer:** **B** (It maintains the relative order of equal elements)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0227`*

### 228. Which search technique has the best time complexity for large datasets?

- **A.** Sequential search
- **B.** Binary search
- **C.** Tree search
- **D.** All of the above

**Answer:** **B** (Binary search)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0228`*

### 229. What is the primary purpose of shell sort?

- **A.** To sort small datasets quickly
- **B.** To improve the efficiency of insertion sort
- **C.** To sort linked lists
- **D.** To sort large datasets using external memory

**Answer:** **B** (To improve the efficiency of insertion sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0229`*

### 230. In a min-heap, what is the minimum element?

- **A.** The root
- **B.** Any leaf node
- **C.** The rightmost child
- **D.** The leftmost child

**Answer:** **A** (The root)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0230`*

### 231. What is the average-case time complexity of quicksort?

- **A.** O(n)
- **B.** O(n log n)
- **C.** O(n^2)
- **D.** O(log n)

**Answer:** **B** (O(n log n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0231`*

### 232. What is the primary disadvantage of merge sort?

- **A.** It is not stable
- **B.** It requires additional memory
- **C.** It is slower than quicksort
- **D.** None of the above

**Answer:** **B** (It requires additional memory)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0232`*

### 233. In which type of tree does each node have at most two children?

- **A.** General search tree
- **B.** Binary tree
- **C.** AVL tree
- **D.** Both B and C

**Answer:** **D** (Both B and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0233`*

### 234. What is the primary goal of a search algorithm?

- **A.** To sort data
- **B.** To find a specific element or information
- **C.** To modify data
- **D.** To create data

**Answer:** **B** (To find a specific element or information)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0234`*

### 235. What is the space complexity of binary search?

- **A.** O(1)
- **B.** O(log n)
- **C.** O(n)
- **D.** O(n log n)

**Answer:** **A** (O(1))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0235`*

### 236. Which of the following sorting algorithms is not stable?

- **A.** Merge sort
- **B.** Insertion sort
- **C.** Selection sort
- **D.** Bubble sort

**Answer:** **C** (Selection sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0236`*

### 237. In which case is sequential search more efficient than binary search?

- **A.** When the array is sorted
- **B.** When the array is small
- **C.** When the array has duplicate elements
- **D.** All of the above

**Answer:** **B** (When the array is small)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0237`*

### 238. What is the time complexity of insertion sort in the best case?

- **A.** O(n)
- **B.** O(n log n)
- **C.** O(n^2)
- **D.** O(log n)

**Answer:** **A** (O(n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0238`*

### 239. Which sorting algorithm is generally preferred for large datasets?

- **A.** Bubble sort
- **B.** Insertion sort
- **C.** Quick sort
- **D.** Selection sort

**Answer:** **C** (Quick sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0239`*

### 240. What is the primary function of the 'heapify' process in heap sort?

- **A.** To sort elements
- **B.** To convert an array into a heap structure
- **C.** To find the maximum element
- **D.** To remove elements from the heap

**Answer:** **B** (To convert an array into a heap structure)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0240`*

### 241. Which search algorithm is most suitable for searching in a linked list?

- **A.** Binary search
- **B.** Sequential search
- **C.** Tree search
- **D.** None of the above

**Answer:** **B** (Sequential search)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0241`*

### 242. Which of the following is true about tree search?

- **A.** It can only be used in binary trees
- **B.** It is less efficient than linear search
- **C.** It can return multiple values
- **D.** None of the above

**Answer:** **C** (It can return multiple values)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0242`*

### 243. Which of the following is a type of external sorting?

- **A.** Merge sort
- **B.** Quick sort
- **C.** Heap sort
- **D.** All of the above

**Answer:** **A** (Merge sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0243`*

### 244. Which data structure can be implemented using a binary tree?

- **A.** Stack
- **B.** Queue
- **C.** Search tree
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0244`*

### 245. Which sorting algorithm has the worst-case time complexity of O(n^2)?

- **A.** Merge sort
- **B.** Heap sort
- **C.** Bubble sort
- **D.** Quick sort

**Answer:** **C** (Bubble sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0245`*

### 246. In which of the following scenarios is tree search most effective?

- **A.** Searching in an unsorted array
- **B.** Searching for a range of values
- **C.** Searching in a sorted array
- **D.** Searching in a list

**Answer:** **B** (Searching for a range of values)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0246`*

### 247. What type of tree is specifically designed to maintain balance during insertion and deletion?

- **A.** Binary tree
- **B.** AVL tree
- **C.** Red-Black tree
- **D.** Both B and C

**Answer:** **D** (Both B and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0247`*

### 248. What is the average time complexity for searching in an AVL tree?

- **A.** O(1)
- **B.** O(log n)
- **C.** O(n)
- **D.** O(n log n)

**Answer:** **B** (O(log n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0248`*

### 249. Which of the following algorithms uses the divide-and-conquer approach?

- **A.** Insertion sort
- **B.** Merge sort
- **C.** Selection sort
- **D.** Bubble sort

**Answer:** **B** (Merge sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0249`*

### 250. In which case is quicksort inefficient?

- **A.** When the pivot is chosen poorly
- **B.** When the array is small
- **C.** When the array is already sorted
- **D.** Both A and C

**Answer:** **D** (Both A and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0250`*

### 251. What is the primary disadvantage of binary search?

- **A.** It requires a sorted array
- **B.** It is not efficient for small datasets
- **C.** It uses more memory
- **D.** None of the above

**Answer:** **A** (It requires a sorted array)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0251`*

### 252. In which sorting algorithm is a binary search tree used?

- **A.** Merge sort
- **B.** Quick sort
- **C.** Heap sort
- **D.** Tree sort

**Answer:** **D** (Tree sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0252`*

### 253. What is the time complexity of the best case for selection sort?

- **A.** O(n)
- **B.** O(n log n)
- **C.** O(n^2)
- **D.** O(log n)

**Answer:** **C** (O(n^2))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0253`*

### 254. Which of the following is not a characteristic of a binary search tree?

- **A.** Left child is less than parent
- **B.** Right child is greater than parent
- **C.** Each node has at most two children
- **D.** Nodes can be duplicated

**Answer:** **D** (Nodes can be duplicated)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0254`*

### 255. What is the maximum height of a balanced binary tree with n nodes?

- **A.** log n
- **B.** n
- **C.** n log n
- **D.** 2n

**Answer:** **A** (log n)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0255`*

### 256. Which sorting algorithm is based on the concept of partitioning?

- **A.** Bubble sort
- **B.** Selection sort
- **C.** Quick sort
- **D.** Merge sort

**Answer:** **C** (Quick sort)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0256`*

### 257. Which of the following is true about heap sort?

- **A.** It is a stable sorting algorithm
- **B.** It has a time complexity of O(n^2)
- **C.** It can be implemented using a binary tree
- **D.** It is not an in-place sorting algorithm

**Answer:** **C** (It can be implemented using a binary tree)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0257`*

### 258. What is a hash function?

- **A.** A function that maps data of arbitrary size to fixed-size values
- **B.** A function that sorts data
- **C.** A function that compresses data
- **D.** A function that encrypts data

**Answer:** **A** (A function that maps data of arbitrary size to fixed-size values)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0258`*

### 259. What is a collision in hashing?

- **A.** When two different keys hash to the same index
- **B.** When a key is not found in the hash table
- **C.** When a hash table is full
- **D.** When a hash function is slow

**Answer:** **A** (When two different keys hash to the same index)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0259`*

### 260. Which of the following is a common collision resolution technique?

- **A.** Chaining
- **B.** Sorting
- **C.** Linear searching
- **D.** Graph traversal

**Answer:** **A** (Chaining)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0260`*

### 261. In which type of graph are edges directed?

- **A.** Undirected graph
- **B.** Directed graph
- **C.** Weighted graph
- **D.** Unweighted graph

**Answer:** **B** (Directed graph)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0261`*

### 262. Which representation is most commonly used for sparse graphs?

- **A.** Adjacency matrix
- **B.** Adjacency list
- **C.** Edge list
- **D.** Incidence matrix

**Answer:** **B** (Adjacency list)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0262`*

### 263. What does the transitive closure of a graph represent?

- **A.** The number of edges in the graph
- **B.** The direct paths between all pairs of vertices
- **C.** The shortest paths in the graph
- **D.** The maximum spanning tree

**Answer:** **B** (The direct paths between all pairs of vertices)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0263`*

### 264. What algorithm is used to find the transitive closure of a graph?

- **A.** Dijkstra's algorithm
- **B.** Prim's algorithm
- **C.** Warshall's algorithm
- **D.** Kruskal's algorithm

**Answer:** **C** (Warshall's algorithm)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0264`*

### 265. What does Depth First Traversal (DFT) use to remember the nodes to be visited?

- **A.** Queue
- **B.** Stack
- **C.** Array
- **D.** Linked list

**Answer:** **B** (Stack)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0265`*

### 266. Which traversal method visits all the neighbors of a vertex before moving to the next level?

- **A.** Depth First Traversal
- **B.** Breadth First Traversal
- **C.** Dijkstra's algorithm
- **D.** Prim's algorithm

**Answer:** **B** (Breadth First Traversal)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0266`*

### 267. What is topological sorting used for?

- **A.** Sorting numbers
- **B.** Sorting tasks based on dependencies
- **C.** Sorting elements in a binary tree
- **D.** Sorting graphs

**Answer:** **B** (Sorting tasks based on dependencies)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0267`*

### 268. What is the time complexity of Depth First Traversal?

- **A.** O(n)
- **B.** O(n log n)
- **C.** O(n^2)
- **D.** O(log n)

**Answer:** **A** (O(n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0268`*

### 269. In topological sorting, which algorithm can be used to ensure the graph is a Directed Acyclic Graph (DAG)?

- **A.** Dijkstra's algorithm
- **B.** Prim's algorithm
- **C.** Warshall's algorithm
- **D.** Depth First Traversal

**Answer:** **D** (Depth First Traversal)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0269`*

### 270. Which algorithm finds the minimum spanning tree using a greedy approach?

- **A.** Dijkstra's algorithm
- **B.** Kruskal's algorithm
- **C.** Depth First Traversal
- **D.** Breadth First Traversal

**Answer:** **B** (Kruskal's algorithm)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0270`*

### 271. What is the main characteristic of Prim's algorithm?

- **A.** It starts with a vertex and adds the shortest edge to the tree
- **B.** It adds all edges of a vertex to the tree
- **C.** It requires the graph to be sorted
- **D.** It is based on depth-first traversal

**Answer:** **A** (It starts with a vertex and adds the shortest edge to the tree)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0271`*

### 272. What does Round-Robin scheduling ensure?

- **A.** Each process gets a fair share of CPU time
- **B.** Processes are prioritized based on their burst time
- **C.** Processes are executed in a random order
- **D.** Processes are executed in the order they arrive

**Answer:** **A** (Each process gets a fair share of CPU time)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0272`*

### 273. Which of the following is a shortest-path algorithm?

- **A.** Prim's algorithm
- **B.** Dijkstra's algorithm
- **C.** Kruskal's algorithm
- **D.** Warshall's algorithm

**Answer:** **B** (Dijkstra's algorithm)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0273`*

### 274. What is the time complexity of Dijkstra's algorithm using a priority queue?

- **A.** O(n)
- **B.** O(n log n)
- **C.** O(n^2)
- **D.** O(log n)

**Answer:** **B** (O(n log n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0274`*

### 275. In Kruskal's algorithm, what is used to detect cycles?

- **A.** Depth First Traversal
- **B.** Union-Find structure
- **C.** Queue
- **D.** Adjacency list

**Answer:** **B** (Union-Find structure)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0275`*

### 276. Which of the following is not a property of a minimum spanning tree?

- **A.** It contains all vertices of the graph
- **B.** It has the minimum possible total edge weight
- **C.** It can have cycles
- **D.** It is a subgraph of the original graph

**Answer:** **C** (It can have cycles)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0276`*

### 277. What is a directed graph with weighted edges used for?

- **A.** To represent unidirectional relationships
- **B.** To represent bidirectional relationships
- **C.** To calculate distances between vertices
- **D.** Both A and C

**Answer:** **D** (Both A and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0277`*

### 278. Which traversal technique can be used to find all reachable nodes from a given node?

- **A.** Depth First Traversal
- **B.** Breadth First Traversal
- **C.** Both A and B
- **D.** None of the above

**Answer:** **C** (Both A and B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0278`*

### 279. What is the difference between a tree and a graph?

- **A.** Trees have cycles; graphs do not
- **B.** Graphs can have cycles; trees do not
- **C.** Trees can have multiple parents; graphs cannot
- **D.** All of the above

**Answer:** **B** (Graphs can have cycles; trees do not)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0279`*

### 280. What is a unique property of a binary tree?

- **A.** Each node has at most two children
- **B.** Each node can have any number of children
- **C.** It must be balanced
- **D.** It cannot have leaf nodes

**Answer:** **A** (Each node has at most two children)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0280`*

### 281. Which of the following algorithms is used to find the shortest path in an unweighted graph?

- **A.** Dijkstra's algorithm
- **B.** A* algorithm
- **C.** Bellman-Ford algorithm
- **D.** Breadth First Search

**Answer:** **D** (Breadth First Search)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0281`*

### 282. What type of graph has edges that represent relationships without direction?

- **A.** Directed graph
- **B.** Undirected graph
- **C.** Weighted graph
- **D.** Unweighted graph

**Answer:** **B** (Undirected graph)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0282`*

### 283. In which traversal does the algorithm visit the root node before traversing the children?

- **A.** Inorder
- **B.** Postorder
- **C.** Preorder
- **D.** Level order

**Answer:** **C** (Preorder)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0283`*

### 284. Which of the following statements is true about a binary search tree?

- **A.** It allows duplicate values
- **B.** Left child nodes are always greater than the parent
- **C.** Right child nodes are always less than the parent
- **D.** Each node must have at most two children

**Answer:** **D** (Each node must have at most two children)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0284`*

### 285. What is the maximum number of edges in a complete undirected graph with n vertices?

- **A.** n(n-1)/2
- **B.** n(n+1)/2
- **C.** n^2
- **D.** 2n

**Answer:** **A** (n(n-1)/2)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0285`*

### 286. Which graph traversal technique uses a queue data structure?

- **A.** Depth First Search
- **B.** Breadth First Search
- **C.** Both A and B
- **D.** None of the above

**Answer:** **B** (Breadth First Search)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0286`*

### 287. Which algorithm is suitable for finding a minimum spanning tree in a dense graph?

- **A.** Prim's algorithm
- **B.** Kruskal's algorithm
- **C.** Dijkstra's algorithm
- **D.** Bellman-Ford algorithm

**Answer:** **A** (Prim's algorithm)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0287`*

### 288. In which case would Dijkstra's algorithm fail to find the shortest path?

- **A.** When all edges are positive weights
- **B.** When there are negative weight edges
- **C.** When the graph is unconnected
- **D.** When the graph has cycles

**Answer:** **B** (When there are negative weight edges)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0288`*

### 289. What is the primary use of a priority queue in graph algorithms?

- **A.** To store nodes in arbitrary order
- **B.** To keep track of visited nodes
- **C.** To efficiently retrieve the next node to process
- **D.** To store edges

**Answer:** **C** (To efficiently retrieve the next node to process)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0289`*

### 290. Which of the following is not a characteristic of a minimum spanning tree?

- **A.** It connects all vertices
- **B.** It has no cycles
- **C.** It has the maximum total weight
- **D.** It is unique if all edge weights are distinct

**Answer:** **C** (It has the maximum total weight)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0290`*

### 291. In the context of graphs, what does the term 'degree' refer to?

- **A.** The number of edges connected to a vertex
- **B.** The total number of vertices
- **C.** The total number of edges
- **D.** The length of the longest path

**Answer:** **A** (The number of edges connected to a vertex)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0291`*

### 292. What is the best data structure for implementing a graph?

- **A.** Array
- **B.** Linked list
- **C.** Hash table
- **D.** Adjacency list or matrix

**Answer:** **D** (Adjacency list or matrix)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0292`*

### 293. Which of the following traversal methods can be used to detect cycles in a graph?

- **A.** Depth First Search
- **B.** Breadth First Search
- **C.** Both A and B
- **D.** None of the above

**Answer:** **C** (Both A and B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0293`*

### 294. Which algorithm is known for solving the all-pairs shortest path problem?

- **A.** Dijkstra's algorithm
- **B.** Bellman-Ford algorithm
- **C.** Floyd-Warshall algorithm
- **D.** Prim's algorithm

**Answer:** **C** (Floyd-Warshall algorithm)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0294`*

### 295. What is the time complexity of the Floyd-Warshall algorithm?

- **A.** O(n)
- **B.** O(n^2)
- **C.** O(n^3)
- **D.** O(n log n)

**Answer:** **C** (O(n^3))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0295`*

### 296. Which algorithm efficiently finds the shortest path in a weighted graph with non-negative weights?

- **A.** Bellman-Ford algorithm
- **B.** Dijkstra's algorithm
- **C.** Floyd-Warshall algorithm
- **D.** Kruskal's algorithm

**Answer:** **B** (Dijkstra's algorithm)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0296`*

### 297. What type of algorithm is Kruskal's?

- **A.** Greedy algorithm
- **B.** Dynamic programming algorithm
- **C.** Divide and conquer algorithm
- **D.** Backtracking algorithm

**Answer:** **A** (Greedy algorithm)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0297`*

### 298. Which of the following is an example of an undirected graph?

- **A.** A road map
- **B.** A directed flowchart
- **C.** A family tree
- **D.** A sequence diagram

**Answer:** **A** (A road map)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0298`*

### 299. What is the time complexity of the Breadth First Search algorithm?

- **A.** O(n)
- **B.** O(n log n)
- **C.** O(n^2)
- **D.** O(log n)

**Answer:** **A** (O(n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0299`*

### 300. In graph theory, what is a path?

- **A.** A sequence of edges that connect a sequence of vertices
- **B.** The longest route in the graph
- **C.** A closed loop in the graph
- **D.** An edge connecting two vertices

**Answer:** **A** (A sequence of edges that connect a sequence of vertices)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0300`*

### 301. What is a weighted graph?

- **A.** A graph with equal edge lengths
- **B.** A graph where edges have weights assigned
- **C.** A graph with no edges
- **D.** A graph with multiple edges between two vertices

**Answer:** **B** (A graph where edges have weights assigned)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0301`*

### 302. Which traversal technique is most suitable for finding connected components in an undirected graph?

- **A.** Depth First Search
- **B.** Breadth First Search
- **C.** Both A and B
- **D.** None of the above

**Answer:** **C** (Both A and B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0302`*

### 303. What is a back edge in a graph?

- **A.** An edge that connects two nodes in the same component
- **B.** An edge that connects a vertex to its ancestor in a depth-first search
- **C.** An edge that connects a vertex to its descendant
- **D.** An edge that connects two vertices in a cycle

**Answer:** **B** (An edge that connects a vertex to its ancestor in a depth-first search)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0303`*

### 304. What does it mean for a graph to be bipartite?

- **A.** It has two sets of vertices where edges only connect vertices from different sets
- **B.** It has two sets of edges
- **C.** It has two equal-length paths
- **D.** It has two directed cycles

**Answer:** **A** (It has two sets of vertices where edges only connect vertices from different sets)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0304`*

### 305. What is the time complexity of Prim's algorithm using an adjacency matrix?

- **A.** O(n)
- **B.** O(n log n)
- **C.** O(n^2)
- **D.** O(log n)

**Answer:** **C** (O(n^2))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0305`*

### 306. Which traversal technique would you use to find the shortest path in an unweighted graph?

- **A.** Depth First Search
- **B.** Breadth First Search
- **C.** Dijkstra's algorithm
- **D.** Bellman-Ford algorithm

**Answer:** **B** (Breadth First Search)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0306`*

### 307. What is a directed graph?

- **A.** A graph where edges have no direction
- **B.** A graph where edges have a specific direction
- **C.** A graph that is always weighted
- **D.** A graph with a maximum of one edge between any two vertices

**Answer:** **B** (A graph where edges have a specific direction)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0307`*

### 308. Which of the following is a property of trees in graph theory?

- **A.** A tree is a connected graph
- **B.** A tree has no cycles
- **C.** A tree has n-1 edges for n vertices
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0308`*

### 309. What is the difference between a directed graph and a directed acyclic graph (DAG)?

- **A.** A DAG has cycles, while a directed graph does not
- **B.** A directed graph has cycles, while a DAG does not
- **C.** There is no difference; both are the same
- **D.** A directed graph can have edges with no direction

**Answer:** **B** (A directed graph has cycles, while a DAG does not)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0309`*

### 310. In a weighted graph, what does the weight of an edge typically represent?

- **A.** The time required to traverse the edge
- **B.** The distance between the vertices
- **C.** The cost associated with traversing the edge
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0310`*

### 311. Which of the following algorithms can be used to find a minimum spanning tree?

- **A.** Prim's algorithm
- **B.** Kruskal's algorithm
- **C.** Both A and B
- **D.** Dijkstra's algorithm

**Answer:** **C** (Both A and B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0311`*

### 312. What is a cycle in a graph?

- **A.** A path that starts and ends at the same vertex
- **B.** A sequence of edges that connects all vertices
- **C.** A path with at least one vertex repeated
- **D.** An edge that connects two vertices

**Answer:** **A** (A path that starts and ends at the same vertex)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0312`*

### 313. In graph theory, what is the difference between a tree and a forest?

- **A.** A tree has cycles, while a forest does not
- **B.** A tree is a connected component, while a forest consists of disjoint trees
- **C.** There is no difference; both are the same
- **D.** A tree can have more than one root

**Answer:** **B** (A tree is a connected component, while a forest consists of disjoint trees)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0313`*

### 314. What is the time complexity of Kruskal's algorithm?

- **A.** O(m log n)
- **B.** O(n^2)
- **C.** O(n log n)
- **D.** O(m^2)

**Answer:** **A** (O(m log n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0314`*

### 315. Which data structure is commonly used to implement a depth-first search?

- **A.** Queue
- **B.** Stack
- **C.** Linked list
- **D.** Array

**Answer:** **B** (Stack)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0315`*

### 316. In the context of graphs, what is a leaf node?

- **A.** A node with only one edge
- **B.** A node with no children
- **C.** A node that connects to all other nodes
- **D.** A node that is isolated

**Answer:** **B** (A node with no children)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0316`*

### 317. Which of the following is true about a directed acyclic graph (DAG)?

- **A.** It can have cycles
- **B.** It must have at least one vertex
- **C.** It has no directed cycles
- **D.** It has edges that can only be in one direction

**Answer:** **C** (It has no directed cycles)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0317`*

### 318. In a directed graph, what is an out-degree of a vertex?

- **A.** The number of edges leaving the vertex
- **B.** The number of edges entering the vertex
- **C.** The total number of edges in the graph
- **D.** The number of edges connecting to other vertices

**Answer:** **A** (The number of edges leaving the vertex)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0318`*

### 319. What is the time complexity of Depth First Search in a graph?

- **A.** O(n)
- **B.** O(n log n)
- **C.** O(n^2)
- **D.** O(log n)

**Answer:** **A** (O(n))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0319`*

### 320. What is the primary purpose of the Warshall's algorithm?

- **A.** To find the minimum spanning tree
- **B.** To find all pairs shortest paths
- **C.** To determine if there is a path between every pair of vertices
- **D.** To detect cycles in a graph

**Answer:** **C** (To determine if there is a path between every pair of vertices)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0320`*

### 321. Which of the following statements about a minimum spanning tree is true?

- **A.** It is unique if all edge weights are distinct
- **B.** It can have cycles
- **C.** It connects all vertices but not necessarily with the minimum weight
- **D.** It must include all edges of the graph

**Answer:** **A** (It is unique if all edge weights are distinct)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0321`*

### 322. In a directed graph, what does an in-degree represent?

- **A.** The number of edges leaving a vertex
- **B.** The number of edges entering a vertex
- **C.** The total number of edges in the graph
- **D.** The number of edges connecting to other vertices

**Answer:** **B** (The number of edges entering a vertex)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0322`*

### 323. Which algorithm is based on the greedy approach and is used for finding a minimum spanning tree?

- **A.** Dijkstra's algorithm
- **B.** Prim's algorithm
- **C.** Bellman-Ford algorithm
- **D.** Floyd-Warshall algorithm

**Answer:** **B** (Prim's algorithm)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0323`*

### 324. What is the output of Dijkstra's algorithm?

- **A.** The shortest path from a single source to all other vertices
- **B.** The shortest path from all vertices to a single destination
- **C.** The minimum spanning tree
- **D.** The longest path in a graph

**Answer:** **A** (The shortest path from a single source to all other vertices)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0324`*

### 325. Which of the following graph traversal methods can be used to find the minimum spanning tree?

- **A.** Depth First Search
- **B.** Breadth First Search
- **C.** Both A and B
- **D.** None of the above

**Answer:** **D** (None of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0325`*

### 326. What is the characteristic of a strongly connected directed graph?

- **A.** There is a path from every vertex to every other vertex
- **B.** It has no cycles
- **C.** It has multiple components
- **D.** It has at least one directed cycle

**Answer:** **A** (There is a path from every vertex to every other vertex)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0326`*

### 327. Which of the following is not a characteristic of an acyclic graph?

- **A.** It has no cycles
- **B.** It is a tree
- **C.** It can have at least one vertex
- **D.** It can have cycles in a directed version

**Answer:** **D** (It can have cycles in a directed version)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0327`*

### 328. Which of the following algorithms can detect cycles in a directed graph?

- **A.** Depth First Search
- **B.** Breadth First Search
- **C.** Both A and B
- **D.** None of the above

**Answer:** **A** (Depth First Search)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0328`*

### 329. What is the primary use of Kruskal's algorithm?

- **A.** To find the shortest path in a weighted graph
- **B.** To find a minimum spanning tree
- **C.** To detect cycles in a graph
- **D.** To perform topological sorting

**Answer:** **B** (To find a minimum spanning tree)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0329`*

### 330. Which of the following is true about a bipartite graph?

- **A.** It can be colored with two colors without adjacent vertices sharing the same color
- **B.** It contains at least one cycle
- **C.** It must have at least one edge
- **D.** It can have multiple components

**Answer:** **A** (It can be colored with two colors without adjacent vertices sharing the same color)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0330`*

### 331. In graph theory, what does it mean for a graph to be planar?

- **A.** It can be drawn on a plane without any edges crossing
- **B.** It contains a cycle
- **C.** It has a maximum degree of three
- **D.** It can be colored with two colors

**Answer:** **A** (It can be drawn on a plane without any edges crossing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0331`*

### 332. Which of the following is a method for finding strongly connected components in a directed graph?

- **A.** Depth First Search
- **B.** Tarjan's algorithm
- **C.** Both A and B
- **D.** None of the above

**Answer:** **C** (Both A and B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0332`*

### 333. What is the main difference between Prim's and Kruskal's algorithms?

- **A.** Prim's algorithm builds a tree from a single vertex, while Kruskal's algorithm builds it from edges
- **B.** Prim's algorithm is faster than Kruskal's algorithm
- **C.** Kruskal's algorithm can only be used on connected graphs
- **D.** There is no difference; both algorithms are the same

**Answer:** **A** (Prim's algorithm builds a tree from a single vertex, while Kruskal's algorithm builds it from edges)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0333`*

### 334. What is the purpose of topological sorting in a directed acyclic graph?

- **A.** To find the shortest path between two vertices
- **B.** To determine a linear ordering of vertices
- **C.** To detect cycles in the graph
- **D.** To find the minimum spanning tree

**Answer:** **B** (To determine a linear ordering of vertices)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0334`*

### 335. Which of the following statements about trees is false?

- **A.** A tree with n nodes has n-1 edges
- **B.** A tree is a connected graph
- **C.** A tree can have cycles
- **D.** A tree is a special case of a graph

**Answer:** **C** (A tree can have cycles)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0335`*

### 336. What is the time complexity of finding all pairs shortest paths using the Floyd-Warshall algorithm?

- **A.** O(n log n)
- **B.** O(n^2)
- **C.** O(n^3)
- **D.** O(n^4)

**Answer:** **C** (O(n^3))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0336`*

### 337. Which of the following statements about bipartite graphs is true?

- **A.** Every bipartite graph has at least one cycle
- **B.** Every bipartite graph can be colored with three colors
- **C.** A bipartite graph can have two sets of vertices
- **D.** A bipartite graph must be connected

**Answer:** **C** (A bipartite graph can have two sets of vertices)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0337`*

### 338. Which of the following statements about normalization is true?

- **A.** Normalization eliminates all redundancy in a database
- **B.** Normalization is only required for large databases
- **C.** Normalization is a process to minimize redundancy
- **D.** Normalization increases the complexity of a database

**Answer:** **C** (Normalization is a process to minimize redundancy)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0338`*

### 339. In the context of database normalization, what does the 1st Normal Form (1NF) ensure?

- **A.** All data is atomic
- **B.** There are no partial dependencies
- **C.** There are no transitive dependencies
- **D.** All attributes are fully functional

**Answer:** **A** (All data is atomic)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0339`*

### 340. Which of the following is a characteristic of the 2nd Normal Form (2NF)?

- **A.** It must be in 1NF
- **B.** No non-prime attribute should depend on a proper subset of any candidate key
- **C.** It eliminates transitive dependencies
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0340`*

### 341. The Boyce-Codd Normal Form (BCNF) is a stronger version of which normal form?

- **A.** 1NF
- **B.** 2NF
- **C.** 3NF
- **D.** None of the above

**Answer:** **C** (3NF)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0341`*

### 342. What is a functional dependency?

- **A.** A relationship between attributes
- **B.** A set of rules for database operations
- **C.** A method for indexing data
- **D.** A type of normalization

**Answer:** **A** (A relationship between attributes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0342`*

### 343. Which of the following constraints ensures that a value falls within a specific range?

- **A.** Integrity Constraint
- **B.** Domain Constraint
- **C.** Referential Constraint
- **D.** User Constraint

**Answer:** **B** (Domain Constraint)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0343`*

### 344. In relational databases, which of the following operations is not a type of join?

- **A.** Inner Join
- **B.** Outer Join
- **C.** Cross Join
- **D.** Direct Join

**Answer:** **D** (Direct Join)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0344`*

### 345. Which SQL command is used to create a new table in a database?

- **A.** CREATE TABLE
- **B.** ADD TABLE
- **C.** NEW TABLE
- **D.** MAKE TABLE

**Answer:** **A** (CREATE TABLE)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0345`*

### 346. What does DDL stand for in the context of databases?

- **A.** Data Definition Language
- **B.** Data Data Language
- **C.** Database Development Language
- **D.** Data Distribution Language

**Answer:** **A** (Data Definition Language)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0346`*

### 347. Which of the following statements is true regarding views in SQL?

- **A.** Views cannot be updated
- **B.** Views are stored on disk
- **C.** Views can encapsulate complex queries
- **D.** All of the above

**Answer:** **C** (Views can encapsulate complex queries)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0347`*

### 348. What is the primary purpose of an assertion in a database?

- **A.** To create new tables
- **B.** To ensure data integrity
- **C.** To query data
- **D.** To modify existing records

**Answer:** **B** (To ensure data integrity)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0348`*

### 349. In SQL, what does a trigger do?

- **A.** It initiates a database connection
- **B.** It automatically performs actions based on specific events
- **C.** It creates indexes for faster searches
- **D.** It defines the structure of a database

**Answer:** **B** (It automatically performs actions based on specific events)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0349`*

### 350. Which of the following is an operation in relational algebra?

- **A.** Select
- **B.** Project
- **C.** Join
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0350`*

### 351. What is the purpose of query cost estimation in database systems?

- **A.** To determine the best data model
- **B.** To optimize the execution of queries
- **C.** To enforce security policies
- **D.** To define database schemas

**Answer:** **B** (To optimize the execution of queries)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0351`*

### 352. What does query optimization aim to achieve?

- **A.** Reduce the time taken to execute a query
- **B.** Increase the amount of data retrieved
- **C.** Simplify complex queries
- **D.** Change the database structure

**Answer:** **A** (Reduce the time taken to execute a query)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0352`*

### 353. In the context of databases, what is a derived relation?

- **A.** A relation created from another relation using a query
- **B.** A relation that is physically stored on disk
- **C.** A relation that cannot be modified
- **D.** A relation that contains only primary keys

**Answer:** **A** (A relation created from another relation using a query)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0353`*

### 354. Which of the following is an example of DML (Data Manipulation Language)?

- **A.** SELECT
- **B.** CREATE
- **C.** DROP
- **D.** ALTER

**Answer:** **A** (SELECT)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0354`*

### 355. What does the 'HAVING' clause do in SQL?

- **A.** It filters records before aggregation
- **B.** It filters records after aggregation
- **C.** It groups records
- **D.** It sorts records

**Answer:** **B** (It filters records after aggregation)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0355`*

### 356. In SQL, what is the purpose of the 'GROUP BY' clause?

- **A.** To sort records
- **B.** To aggregate records based on one or more columns
- **C.** To create new tables
- **D.** To delete records

**Answer:** **B** (To aggregate records based on one or more columns)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0356`*

### 357. What is the result of executing a query with a 'WHERE' clause?

- **A.** All records are returned
- **B.** Only records that meet specified conditions are returned
- **C.** Records are sorted in ascending order
- **D.** Records are grouped by a specific column

**Answer:** **B** (Only records that meet specified conditions are returned)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0357`*

### 358. Which normal form is designed to eliminate transitive dependencies?

- **A.** 1NF
- **B.** 2NF
- **C.** 3NF
- **D.** BCNF

**Answer:** **C** (3NF)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0358`*

### 359. In the context of E-R diagrams, what does a diamond shape represent?

- **A.** Entity
- **B.** Attribute
- **C.** Relationship
- **D.** Key

**Answer:** **C** (Relationship)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0359`*

### 360. Which SQL statement is used to modify existing records in a table?

- **A.** UPDATE
- **B.** MODIFY
- **C.** CHANGE
- **D.** EDIT

**Answer:** **A** (UPDATE)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0360`*

### 361. What is a primary key in a database?

- **A.** A unique identifier for a record
- **B.** A field that allows null values
- **C.** A foreign key
- **D.** A composite of multiple fields

**Answer:** **A** (A unique identifier for a record)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0361`*

### 362. Which of the following SQL commands is used to remove a table from a database?

- **A.** DELETE TABLE
- **B.** REMOVE TABLE
- **C.** DROP TABLE
- **D.** CLEAR TABLE

**Answer:** **C** (DROP TABLE)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0362`*

### 363. What is the purpose of an index in a database?

- **A.** To store data
- **B.** To speed up query processing
- **C.** To enforce constraints
- **D.** To define relationships

**Answer:** **B** (To speed up query processing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0363`*

### 364. Which SQL clause is used to specify the columns to be retrieved in a query?

- **A.** WHERE
- **B.** SELECT
- **C.** FROM
- **D.** ORDER BY

**Answer:** **B** (SELECT)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0364`*

### 365. What is the purpose of a 'join' in SQL?

- **A.** To combine rows from two or more tables
- **B.** To create a new table
- **C.** To delete records
- **D.** To update records

**Answer:** **A** (To combine rows from two or more tables)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0365`*

### 366. Which of the following is true about a surrogate key?

- **A.** It is derived from application data
- **B.** It is a unique identifier created for an entity
- **C.** It can be a combination of fields
- **D.** It must be a natural key

**Answer:** **B** (It is a unique identifier created for an entity)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0366`*

### 367. In SQL, what does the term 'Cartesian product' refer to?

- **A.** The result of a join operation
- **B.** The result of multiplying two matrices
- **C.** The result of combining every row of one table with every row of another
- **D.** The result of aggregating data

**Answer:** **C** (The result of combining every row of one table with every row of another)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0367`*

### 368. Which type of constraint ensures that a foreign key must match a primary key in another table?

- **A.** Unique Constraint
- **B.** Check Constraint
- **C.** Referential Integrity Constraint
- **D.** Domain Constraint

**Answer:** **C** (Referential Integrity Constraint)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0368`*

### 369. What type of relationship is represented when an entity can have multiple instances of another entity?

- **A.** One-to-One
- **B.** One-to-Many
- **C.** Many-to-One
- **D.** Many-to-Many

**Answer:** **B** (One-to-Many)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0369`*

### 370. In SQL, what does the 'DISTINCT' keyword do?

- **A.** It sorts the results
- **B.** It removes duplicate rows from the results
- **C.** It groups the results
- **D.** It filters the results

**Answer:** **B** (It removes duplicate rows from the results)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0370`*

### 371. What is the purpose of the 'ALTER' command in SQL?

- **A.** To create new records
- **B.** To modify the structure of a database object
- **C.** To remove records
- **D.** To retrieve data

**Answer:** **B** (To modify the structure of a database object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0371`*

### 372. Which SQL statement is used to retrieve data from a database?

- **A.** GET
- **B.** SELECT
- **C.** FETCH
- **D.** RETRIEVE

**Answer:** **B** (SELECT)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0372`*

### 373. Which command is used to add a new row to a table?

- **A.** INSERT INTO
- **B.** ADD ROW
- **C.** NEW ENTRY
- **D.** CREATE ROW

**Answer:** **A** (INSERT INTO)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0373`*

### 374. How can you update an existing record in a table?

- **A.** MODIFY
- **B.** CHANGE
- **C.** UPDATE
- **D.** ALTER

**Answer:** **C** (UPDATE)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0374`*

### 375. Which command is used to delete a record from a table?

- **A.** REMOVE
- **B.** DELETE FROM
- **C.** DROP
- **D.** CLEAR

**Answer:** **B** (DELETE FROM)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0375`*

### 376. Which SQL statement is used to create a new table?

- **A.** MAKE TABLE
- **B.** CREATE TABLE
- **C.** NEW TABLE
- **D.** ADD TABLE

**Answer:** **B** (CREATE TABLE)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0376`*

### 377. What does the SQL command 'DROP DATABASE' do?

- **A.** Deletes the entire database along with all its tables
- **B.** Deletes a specific table
- **C.** Removes a view from the database
- **D.** Clears all records from a table

**Answer:** **A** (Deletes the entire database along with all its tables)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0377`*

### 378. What SQL keyword is used to prevent duplicate records in a result set?

- **A.** UNIQUE
- **B.** DIFFERENT
- **C.** NO DUPLICATES
- **D.** DISTINCT

**Answer:** **D** (DISTINCT)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0378`*

### 379. How do you add a comment in SQL?

- **A.** -- This is a comment
- **B.** // This is a comment
- **C.** /* This is a comment */
- **D.** # This is a comment

**Answer:** **A** (-- This is a comment)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0379`*

### 380. Which command is used to change the structure of an existing table?

- **A.** ALTER TABLE
- **B.** MODIFY TABLE
- **C.** CHANGE TABLE
- **D.** UPDATE TABLE

**Answer:** **A** (ALTER TABLE)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0380`*

### 381. What does the SQL command 'TRUNCATE TABLE' do?

- **A.** Deletes all records from a table but keeps the structure
- **B.** Removes the table structure along with its data
- **C.** Creates a new table
- **D.** Clears specific records

**Answer:** **A** (Deletes all records from a table but keeps the structure)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0381`*

### 382. How do you retrieve only unique values from a column?

- **A.** SELECT UNIQUE(column_name) FROM table_name
- **B.** SELECT DISTINCT column_name FROM table_name
- **C.** SELECT column_name FROM table_name WITH UNIQUE
- **D.** SELECT ALL(column_name) FROM table_name

**Answer:** **B** (SELECT DISTINCT column_name FROM table_name)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0382`*

### 383. Which SQL statement is used to define a new view?

- **A.** CREATE VIEW
- **B.** NEW VIEW
- **C.** DEFINE VIEW
- **D.** ADD VIEW

**Answer:** **A** (CREATE VIEW)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0383`*

### 384. Which clause is used to filter records in a SQL query?

- **A.** FILTER
- **B.** WHERE
- **C.** HAVING
- **D.** GROUP BY

**Answer:** **B** (WHERE)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0384`*

### 385. In SQL, what does the term 'NULL' represent?

- **A.** An empty string
- **B.** A zero value
- **C.** A missing or undefined value
- **D.** A placeholder for data

**Answer:** **C** (A missing or undefined value)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0385`*

### 386. Which SQL statement is used to change the name of a database?

- **A.** RENAME DATABASE
- **B.** ALTER DATABASE
- **C.** CHANGE DATABASE
- **D.** UPDATE DATABASE

**Answer:** **B** (ALTER DATABASE)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0386`*

### 387. How can you ensure that a column in a SQL table cannot have NULL values?

- **A.** Using NOT NULL constraint
- **B.** Using UNIQUE constraint
- **C.** Using PRIMARY KEY
- **D.** Using FOREIGN KEY

**Answer:** **A** (Using NOT NULL constraint)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0387`*

### 388. Which SQL function is used to calculate the total of a numeric column?

- **A.** SUM()
- **B.** TOTAL()
- **C.** ADD()
- **D.** COUNT()

**Answer:** **A** (SUM())

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0388`*

### 389. What is the purpose of the SQL command 'GRANT'?

- **A.** To revoke privileges
- **B.** To assign permissions to users
- **C.** To create a new role
- **D.** To modify user details

**Answer:** **B** (To assign permissions to users)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0389`*

### 390. Which command is used to remove user access to a database?

- **A.** REVOKE
- **B.** REMOVE USER
- **C.** DROP USER
- **D.** DELETE USER

**Answer:** **A** (REVOKE)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0390`*

### 391. How do you rename a column in an existing table?

- **A.** RENAME COLUMN
- **B.** ALTER TABLE ... RENAME COLUMN
- **C.** CHANGE COLUMN
- **D.** MODIFY COLUMN

**Answer:** **B** (ALTER TABLE ... RENAME COLUMN)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0391`*

### 392. What does ACID stand for in database systems?

- **A.** Atomicity, Consistency, Isolation, Durability
- **B.** Accuracy, Consistency, Isolation, Dependability
- **C.** Atomicity, Consistency, Integrity, Dependability
- **D.** Availability, Consistency, Isolation, Durability

**Answer:** **A** (Atomicity, Consistency, Isolation, Durability)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0392`*

### 393. Which ACID property ensures that a transaction is all-or-nothing?

- **A.** Consistency
- **B.** Durability
- **C.** Atomicity
- **D.** Isolation

**Answer:** **C** (Atomicity)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0393`*

### 394. What is the main purpose of concurrency control in databases?

- **A.** To allow multiple transactions to occur simultaneously
- **B.** To prevent data corruption
- **C.** To manage data backups
- **D.** To optimize query performance

**Answer:** **B** (To prevent data corruption)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0394`*

### 395. Which of the following is a method for achieving serializability?

- **A.** Locking
- **B.** Caching
- **C.** Indexing
- **D.** Replication

**Answer:** **A** (Locking)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0395`*

### 396. What does a lock-based protocol do in transaction management?

- **A.** It optimizes memory usage
- **B.** It ensures that transactions do not interfere with each other
- **C.** It speeds up query execution
- **D.** It manages disk space

**Answer:** **B** (It ensures that transactions do not interfere with each other)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0396`*

### 397. What is a deadlock in database systems?

- **A.** When a transaction waits indefinitely for a resource
- **B.** When a transaction is executed without any locks
- **C.** When a transaction completes successfully
- **D.** When all transactions are rolled back

**Answer:** **A** (When a transaction waits indefinitely for a resource)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0397`*

### 398. Which technique is used to prevent deadlocks?

- **A.** Locking Protocols
- **B.** Timeouts
- **C.** Isolation Levels
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0398`*

### 399. What are the types of transaction failures?

- **A.** System, Media, and Application failures
- **B.** Hardware, Software, and User failures
- **C.** Network, Disk, and Power failures
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0399`*

### 400. In the context of databases, what does 'recovery' refer to?

- **A.** Restoring a backup
- **B.** Re-running transactions after a failure
- **C.** Reverting to a previous state
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0400`*

### 401. Which ACID property guarantees that once a transaction is committed, it will remain so, even in the event of a crash?

- **A.** Atomicity
- **B.** Consistency
- **C.** Isolation
- **D.** Durability

**Answer:** **D** (Durability)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0401`*

### 402. What is log-based recovery in databases?

- **A.** A method for backing up data
- **B.** A technique for tracking changes made by transactions
- **C.** A way to archive old records
- **D.** A method for optimizing queries

**Answer:** **B** (A technique for tracking changes made by transactions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0402`*

### 403. What is the purpose of the transaction log?

- **A.** To record all changes made by transactions
- **B.** To store backup copies of the database
- **C.** To optimize transaction performance
- **D.** To index database records

**Answer:** **A** (To record all changes made by transactions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0403`*

### 404. Which recovery technique replays the transaction log to restore the database to a consistent state?

- **A.** Rollforward recovery
- **B.** Rollback recovery
- **C.** Checkpointing
- **D.** Snapshot recovery

**Answer:** **A** (Rollforward recovery)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0404`*

### 405. What is the primary function of a checkpoint in transaction processing?

- **A.** To back up the database
- **B.** To save the current state of transactions
- **C.** To clear the transaction log
- **D.** To lock resources

**Answer:** **B** (To save the current state of transactions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0405`*

### 406. What is meant by 'atomicity' in the context of transactions?

- **A.** The property that ensures the transaction is indivisible
- **B.** The property that ensures all operations are completed successfully
- **C.** The property that prevents data inconsistency
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0406`*

### 407. Which type of lock allows multiple transactions to read a resource but not modify it?

- **A.** Exclusive lock
- **B.** Shared lock
- **C.** Read lock
- **D.** Write lock

**Answer:** **B** (Shared lock)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0407`*

### 408. What is the main goal of concurrency control in databases?

- **A.** To maximize transaction throughput
- **B.** To ensure data integrity
- **C.** To minimize response time
- **D.** To optimize resource usage

**Answer:** **B** (To ensure data integrity)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0408`*

### 409. What happens during a 'commit' operation in a transaction?

- **A.** Changes made by the transaction are saved permanently
- **B.** Changes are rolled back
- **C.** The transaction is terminated without any changes
- **D.** A new transaction is started

**Answer:** **A** (Changes made by the transaction are saved permanently)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0409`*

### 410. What is the term used for a situation where multiple transactions are executed simultaneously?

- **A.** Concurrency
- **B.** Serialization
- **C.** Isolation
- **D.** Atomicity

**Answer:** **A** (Concurrency)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0410`*

### 411. In a database, which structure is commonly used to manage locks?

- **A.** Lock table
- **B.** Transaction log
- **C.** Index
- **D.** Buffer pool

**Answer:** **A** (Lock table)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0411`*

### 412. What does the term 'serializability' refer to in database transactions?

- **A.** The ability to execute transactions in parallel
- **B.** The property that ensures transactions produce the same results as some serial execution
- **C.** The speed at which transactions are processed
- **D.** The ability to rollback transactions

**Answer:** **B** (The property that ensures transactions produce the same results as some serial execution)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0412`*

### 413. Which of the following is a common technique for handling deadlocks?

- **A.** Rollback the oldest transaction
- **B.** Increase the transaction timeout
- **C.** Allow more transactions to run concurrently
- **D.** Use more resources

**Answer:** **A** (Rollback the oldest transaction)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0413`*

### 414. What is a two-phase locking protocol?

- **A.** A method where locks are released immediately after they are acquired
- **B.** A method where all locks are acquired before any are released
- **C.** A method that allows transactions to execute in parallel
- **D.** A method that uses optimistic concurrency control

**Answer:** **B** (A method where all locks are acquired before any are released)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0414`*

### 415. What is the purpose of using timestamps in concurrency control?

- **A.** To prioritize transaction execution
- **B.** To avoid deadlocks
- **C.** To log transaction changes
- **D.** To enforce the order of transaction execution

**Answer:** **D** (To enforce the order of transaction execution)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0415`*

### 416. In database systems, what is a rollback?

- **A.** The process of completing a transaction
- **B.** The process of undoing changes made by a transaction
- **C.** The process of saving a transaction to disk
- **D.** The process of creating a new transaction

**Answer:** **B** (The process of undoing changes made by a transaction)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0416`*

### 417. What is meant by 'lost update' in the context of concurrent transactions?

- **A.** An update that is not saved
- **B.** An update that overwrites another update without being saved
- **C.** An update that is made to an incorrect record
- **D.** An update that is delayed

**Answer:** **B** (An update that overwrites another update without being saved)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0417`*

### 418. What is the role of the transaction manager in a database system?

- **A.** To optimize queries
- **B.** To manage transaction execution and ensure ACID properties
- **C.** To handle user authentication
- **D.** To maintain data integrity

**Answer:** **B** (To manage transaction execution and ensure ACID properties)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0418`*

### 419. Which of the following describes a 'checkpoint' in the context of database recovery?

- **A.** A point at which the database is backed up
- **B.** A point where the database is updated with all committed transactions
- **C.** A point where transactions are rolled back
- **D.** A point at which transactions are serialized

**Answer:** **B** (A point where the database is updated with all committed transactions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0419`*

### 420. Which type of locking mechanism allows only one transaction to modify a resource while allowing multiple transactions to read it?

- **A.** Exclusive lock
- **B.** Shared lock
- **C.** Read lock
- **D.** Write lock

**Answer:** **A** (Exclusive lock)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0420`*

### 421. What happens during a failure in a database system that uses log-based recovery?

- **A.** All transactions are immediately rolled back
- **B.** The system reads the log to determine which transactions need to be undone or redone
- **C.** The system loses all data
- **D.** The system automatically recovers without any intervention

**Answer:** **B** (The system reads the log to determine which transactions need to be undone or redone)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0421`*

### 422. What is the primary function of an operating system?

- **A.** To provide a user interface
- **B.** To manage hardware resources
- **C.** To execute application software
- **D.** To compile programs

**Answer:** **B** (To manage hardware resources)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0422`*

### 423. What does a process control block (PCB) contain?

- **A.** Process state information
- **B.** Memory management information
- **C.** CPU scheduling information
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0423`*

### 424. In which state is a process waiting for an event to occur?

- **A.** Ready
- **B.** Running
- **C.** Blocked
- **D.** Terminated

**Answer:** **C** (Blocked)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0424`*

### 425. Which of the following describes a thread?

- **A.** The smallest unit of processing that can be scheduled by an operating system
- **B.** A complete process
- **C.** A program in execution
- **D.** A type of operating system

**Answer:** **A** (The smallest unit of processing that can be scheduled by an operating system)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0425`*

### 426. What is a context switch?

- **A.** Switching between user mode and kernel mode
- **B.** Saving and loading the state of a CPU so that execution can resume
- **C.** Changing the execution order of processes
- **D.** Transferring control from one thread to another

**Answer:** **B** (Saving and loading the state of a CPU so that execution can resume)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0426`*

### 427. Which of the following is a form of process scheduling?

- **A.** Long-term scheduling
- **B.** Medium-term scheduling
- **C.** Short-term scheduling
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0427`*

### 428. What is the critical section problem?

- **A.** Ensuring only one process accesses a resource at a time
- **B.** Avoiding deadlocks
- **C.** Managing process states
- **D.** Allocating memory to processes

**Answer:** **A** (Ensuring only one process accesses a resource at a time)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0428`*

### 429. What is a race condition?

- **A.** A situation where multiple processes compete for the same resource
- **B.** A state where processes are blocked
- **C.** A scenario that leads to deadlock
- **D.** A process that terminates unexpectedly

**Answer:** **A** (A situation where multiple processes compete for the same resource)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0429`*

### 430. Which of the following provides mutual exclusion?

- **A.** Semaphores
- **B.** Mutexes
- **C.** Monitors
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0430`*

### 431. What is the purpose of semaphores?

- **A.** To manage memory allocation
- **B.** To synchronize access to shared resources
- **C.** To manage CPU scheduling
- **D.** To handle input/output operations

**Answer:** **B** (To synchronize access to shared resources)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0431`*

### 432. What is message passing in operating systems?

- **A.** Sending signals between processes
- **B.** Communicating between processes through shared memory
- **C.** A mechanism for processes to communicate and synchronize by sending messages
- **D.** A method for handling interrupts

**Answer:** **C** (A mechanism for processes to communicate and synchronize by sending messages)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0432`*

### 433. Which of the following is a classical problem of synchronization?

- **A.** Producer-Consumer Problem
- **B.** Readers-Writers Problem
- **C.** Dining Philosophers Problem
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0433`*

### 434. What is a multi-threaded process?

- **A.** A process that contains multiple processes
- **B.** A process that can execute multiple threads concurrently
- **C.** A process that uses multiple CPUs
- **D.** A process that has multiple states

**Answer:** **B** (A process that can execute multiple threads concurrently)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0434`*

### 435. What is the main advantage of multi-threading?

- **A.** Improved security
- **B.** Enhanced resource utilization
- **C.** Simplicity of code
- **D.** Reduced memory consumption

**Answer:** **B** (Enhanced resource utilization)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0435`*

### 436. Which of the following statements about a process is true?

- **A.** A process can have multiple threads
- **B.** A thread can exist without a process
- **C.** Processes can communicate directly with each other
- **D.** All of the above

**Answer:** **A** (A process can have multiple threads)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0436`*

### 437. What type of scheduling algorithm assigns priorities to processes?

- **A.** Round Robin
- **B.** First-Come, First-Served
- **C.** Priority Scheduling
- **D.** Shortest Job Next

**Answer:** **C** (Priority Scheduling)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0437`*

### 438. In the context of operating systems, what does 'deadlock' mean?

- **A.** A state where all processes are executing efficiently
- **B.** A situation where two or more processes are unable to proceed because each is waiting for the other
- **C.** A condition where a process has completed execution
- **D.** A scenario where all resources are free

**Answer:** **B** (A situation where two or more processes are unable to proceed because each is waiting for the other)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0438`*

### 439. Which of the following is a method to prevent deadlocks?

- **A.** Resource Allocation Graph
- **B.** Wait-Die Scheme
- **C.** Hold and Wait Condition
- **D.** All of the above

**Answer:** **A** (Resource Allocation Graph)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0439`*

### 440. In which state does a process reside after it has finished execution?

- **A.** Running
- **B.** Blocked
- **C.** Terminated
- **D.** Ready

**Answer:** **C** (Terminated)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0440`*

### 441. Which scheduling algorithm gives each process a fixed time slot?

- **A.** Shortest Job First
- **B.** Round Robin
- **C.** Priority Scheduling
- **D.** First-Come, First-Served

**Answer:** **B** (Round Robin)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0441`*

### 442. What is the purpose of the dispatcher in an operating system?

- **A.** To load processes into memory
- **B.** To allocate CPU time to processes
- **C.** To manage the execution of threads
- **D.** To terminate processes

**Answer:** **B** (To allocate CPU time to processes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0442`*

### 443. What is the difference between a soft lock and a hard lock?

- **A.** A soft lock is temporary, while a hard lock is permanent
- **B.** A soft lock allows other processes to access resources, while a hard lock does not
- **C.** A hard lock is faster than a soft lock
- **D.** There is no difference

**Answer:** **B** (A soft lock allows other processes to access resources, while a hard lock does not)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0443`*

### 444. What does the term 'context' refer to in an operating system?

- **A.** The state of a process
- **B.** The environment in which a program runs
- **C.** The configuration of system resources
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0444`*

### 445. In the context of process management, what is 'thrashing'?

- **A.** A process that consumes excessive CPU time
- **B.** A state where a process spends more time swapping than executing
- **C.** A type of scheduling algorithm
- **D.** A method of inter-process communication

**Answer:** **B** (A state where a process spends more time swapping than executing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0445`*

### 446. What is the function of a kernel in an operating system?

- **A.** To provide a user interface
- **B.** To manage hardware and software resources
- **C.** To handle file management
- **D.** To execute application programs

**Answer:** **B** (To manage hardware and software resources)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0446`*

### 447. What is the main purpose of process synchronization?

- **A.** To increase CPU utilization
- **B.** To prevent race conditions
- **C.** To minimize context switching
- **D.** To reduce process states

**Answer:** **B** (To prevent race conditions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0447`*

### 448. Which of the following is a benefit of using threads over processes?

- **A.** Threads are easier to manage than processes
- **B.** Threads use more memory than processes
- **C.** Threads share the same address space
- **D.** All of the above

**Answer:** **C** (Threads share the same address space)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0448`*

### 449. In an operating system, what is meant by 'preemptive scheduling'?

- **A.** A scheduling method where a process runs until it voluntarily yields control
- **B.** A scheduling method that allows a process to be interrupted and resumed later
- **C.** A scheduling method that ensures processes run in the order they arrive
- **D.** A method of prioritizing memory access

**Answer:** **B** (A scheduling method that allows a process to be interrupted and resumed later)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0449`*

### 450. What does 'kernel mode' allow a process to do?

- **A.** Access restricted hardware resources
- **B.** Execute user-level applications
- **C.** Run in a sandboxed environment
- **D.** None of the above

**Answer:** **A** (Access restricted hardware resources)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0450`*

### 451. Which of the following is not a service provided by an operating system?

- **A.** Program execution
- **B.** I/O operations
- **C.** File manipulation
- **D.** Web browsing

**Answer:** **D** (Web browsing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0451`*

### 452. What is a system call in the context of operating systems?

- **A.** A method for inter-process communication
- **B.** A request made by a process to the operating system
- **C.** A command for accessing hardware directly
- **D.** A technique for managing threads

**Answer:** **B** (A request made by a process to the operating system)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0452`*

### 453. What is a 'deadlock avoidance' technique?

- **A.** Ensuring processes request resources in a fixed order
- **B.** Allowing processes to hold resources indefinitely
- **C.** Terminating processes to break cycles
- **D.** None of the above

**Answer:** **A** (Ensuring processes request resources in a fixed order)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0453`*

### 454. In operating systems, what is 'multiprogramming'?

- **A.** Running multiple programs simultaneously
- **B.** Using multiple CPUs to execute processes
- **C.** Executing programs in a multi-threaded environment
- **D.** None of the above

**Answer:** **A** (Running multiple programs simultaneously)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0454`*

### 455. What is the primary role of the file management component of an operating system?

- **A.** To manage process scheduling
- **B.** To manage memory allocation
- **C.** To store and retrieve files
- **D.** To handle network communication

**Answer:** **C** (To store and retrieve files)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0455`*

### 456. Which of the following is an example of a real-time operating system?

- **A.** Windows
- **B.** Linux
- **C.** QNX
- **D.** macOS

**Answer:** **C** (QNX)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0456`*

### 457. What does 'process starvation' refer to?

- **A.** A situation where a process is indefinitely postponed
- **B.** A condition where a process consumes all CPU time
- **C.** A state where all processes are waiting
- **D.** A scenario where processes complete without waiting

**Answer:** **A** (A situation where a process is indefinitely postponed)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0457`*

### 458. What is a critical region?

- **A.** A section of code that must not be executed by more than one process at a time
- **B.** A section of code that can be executed simultaneously by multiple processes
- **C.** A type of semaphore that manages resources
- **D.** A method for inter-process communication

**Answer:** **A** (A section of code that must not be executed by more than one process at a time)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0458`*

### 459. Which of the following is a necessary condition for a race condition to occur?

- **A.** Mutual exclusion
- **B.** Hold and wait
- **C.** No preemption
- **D.** Circular wait

**Answer:** **A** (Mutual exclusion)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0459`*

### 460. What does mutual exclusion ensure?

- **A.** Only one process can access a critical section at a time
- **B.** Processes can access resources simultaneously
- **C.** All processes complete execution without waiting
- **D.** No processes are terminated prematurely

**Answer:** **A** (Only one process can access a critical section at a time)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0460`*

### 461. Which of the following is a type of synchronization primitive?

- **A.** Semaphore
- **B.** Mutex
- **C.** Both A and B
- **D.** None of the above

**Answer:** **C** (Both A and B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0461`*

### 462. In what scenario would you use a semaphore?

- **A.** To control access to a shared resource with a fixed number of instances
- **B.** To provide exclusive access to a single resource
- **C.** To manage message passing between processes
- **D.** To synchronize the execution of threads

**Answer:** **A** (To control access to a shared resource with a fixed number of instances)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0462`*

### 463. What is a mutex primarily used for?

- **A.** Allowing multiple threads to run simultaneously
- **B.** Providing mutual exclusion for a shared resource
- **C.** Synchronizing message passing between processes
- **D.** Managing deadlocks

**Answer:** **B** (Providing mutual exclusion for a shared resource)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0463`*

### 464. What is message passing in the context of process synchronization?

- **A.** A method for processes to communicate and synchronize their actions
- **B.** A technique for resource allocation
- **C.** A type of scheduling algorithm
- **D.** A method for file management

**Answer:** **A** (A method for processes to communicate and synchronize their actions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0464`*

### 465. Which of the following is true about monitors?

- **A.** They allow multiple processes to access shared data concurrently
- **B.** They encapsulate shared data and operations to ensure mutual exclusion
- **C.** They do not provide any synchronization mechanisms
- **D.** They are similar to semaphores

**Answer:** **B** (They encapsulate shared data and operations to ensure mutual exclusion)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0465`*

### 466. What is the producer-consumer problem?

- **A.** A problem related to resource allocation
- **B.** A synchronization problem involving two processes that share a common buffer
- **C.** A scheduling issue in operating systems
- **D.** None of the above

**Answer:** **B** (A synchronization problem involving two processes that share a common buffer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0466`*

### 467. In the context of process synchronization, what is a 'barrier'?

- **A.** A method to manage access to shared resources
- **B.** A synchronization mechanism that forces all participating processes to wait until all have reached a certain point
- **C.** A type of semaphore that limits resource access
- **D.** An algorithm for scheduling processes

**Answer:** **B** (A synchronization mechanism that forces all participating processes to wait until all have reached a certain point)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0467`*

### 468. What is the dining philosophers problem?

- **A.** A resource allocation issue among multiple processes
- **B.** A classical synchronization problem that illustrates deadlock
- **C.** A scheduling problem in operating systems
- **D.** None of the above

**Answer:** **B** (A classical synchronization problem that illustrates deadlock)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0468`*

### 469. What is virtual memory?

- **A.** A technique that uses disk storage to extend physical memory
- **B.** A type of cache memory
- **C.** The main memory used by the CPU
- **D.** A memory management technique that uses only RAM

**Answer:** **A** (A technique that uses disk storage to extend physical memory)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0469`*

### 470. Which of the following is true about demand paging?

- **A.** Pages are loaded into memory only when they are needed
- **B.** All pages are loaded into memory at system startup
- **C.** It reduces the need for disk storage
- **D.** It does not use virtual memory

**Answer:** **A** (Pages are loaded into memory only when they are needed)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0470`*

### 471. What is the primary purpose of page replacement algorithms?

- **A.** To load pages into memory at startup
- **B.** To manage physical memory
- **C.** To determine which pages to swap out of memory when new pages are needed
- **D.** To increase the size of the physical memory

**Answer:** **C** (To determine which pages to swap out of memory when new pages are needed)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0471`*

### 472. Which page replacement algorithm replaces the page that will not be used for the longest period of time?

- **A.** Least Recently Used (LRU)
- **B.** First-In-First-Out (FIFO)
- **C.** Optimal Page Replacement
- **D.** Second Chance

**Answer:** **C** (Optimal Page Replacement)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0472`*

### 473. What is fragmentation in memory management?

- **A.** A situation where memory is wasted due to inefficient allocation
- **B.** A method of allocating memory dynamically
- **C.** A technique to improve memory access speed
- **D.** A way to increase the size of memory

**Answer:** **A** (A situation where memory is wasted due to inefficient allocation)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0473`*

### 474. What does the term 'swapping' refer to in memory management?

- **A.** Moving processes in and out of the main memory
- **B.** Changing the memory address space of a process
- **C.** Increasing the size of physical memory
- **D.** Allocating memory for temporary files

**Answer:** **A** (Moving processes in and out of the main memory)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0474`*

### 475. Which of the following is a characteristic of a file system?

- **A.** It manages file storage and retrieval
- **B.** It is not responsible for data integrity
- **C.** It does not support hierarchical organization
- **D.** It is limited to text files only

**Answer:** **A** (It manages file storage and retrieval)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0475`*

### 476. What is a directory in a file system?

- **A.** A special file that contains metadata about other files
- **B.** A container for organizing files and other directories
- **C.** A file that stores user preferences
- **D.** A type of file that can only be read

**Answer:** **B** (A container for organizing files and other directories)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0476`*

### 477. What is the purpose of file paths?

- **A.** To specify the location of a file within the file system
- **B.** To store file permissions
- **C.** To define file types
- **D.** To encrypt file contents

**Answer:** **A** (To specify the location of a file within the file system)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0477`*

### 478. Which file system implementation technique uses a table to keep track of free and used space?

- **A.** Bitmap
- **B.** Linked list
- **C.** Hash table
- **D.** B-tree

**Answer:** **A** (Bitmap)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0478`*

### 479. What impact does the allocation policy have on fragmentation?

- **A.** It can increase or decrease fragmentation based on how memory is allocated
- **B.** It has no impact on fragmentation
- **C.** It only affects file allocation in the file system
- **D.** It eliminates fragmentation entirely

**Answer:** **A** (It can increase or decrease fragmentation based on how memory is allocated)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0479`*

### 480. How are file blocks mapped onto the disk platter?

- **A.** Based on file size
- **B.** Using logical block addressing
- **C.** Randomly without any specific order
- **D.** By allocating contiguous space only

**Answer:** **B** (Using logical block addressing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0480`*

### 481. Which of the following is a factor affecting file system performance?

- **A.** Disk access speed
- **B.** File fragmentation
- **C.** Type of allocation method
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0481`*

### 482. What is a user account in the context of system administration?

- **A.** A set of permissions for accessing system resources
- **B.** A profile that stores user settings and preferences
- **C.** A method for managing user access to the system
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0482`*

### 483. Which of the following tasks is part of system administration?

- **A.** Managing user accounts
- **B.** Installing software updates
- **C.** Monitoring system performance
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0483`*

### 484. What is the purpose of system startup procedures?

- **A.** To initialize system settings and prepare hardware for use
- **B.** To clean temporary files from the disk
- **C.** To install new software
- **D.** To create backup copies of user data

**Answer:** **A** (To initialize system settings and prepare hardware for use)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0484`*

### 485. What happens during the shutdown procedure of a system?

- **A.** All processes are immediately terminated
- **B.** The system saves all data and closes applications safely
- **C.** Only the operating system is closed
- **D.** New users can still log in

**Answer:** **B** (The system saves all data and closes applications safely)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0485`*

### 486. What is the main function of memory management in an operating system?

- **A.** To allocate memory to processes and manage memory usage
- **B.** To store files on the disk
- **C.** To control hardware devices
- **D.** To manage network connections

**Answer:** **A** (To allocate memory to processes and manage memory usage)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0486`*

### 487. What is a page frame in the context of virtual memory?

- **A.** A fixed-length contiguous block of physical memory
- **B.** A portion of the virtual address space
- **C.** A type of memory management algorithm
- **D.** None of the above

**Answer:** **A** (A fixed-length contiguous block of physical memory)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0487`*

### 488. Which of the following is a disadvantage of using virtual memory?

- **A.** Increased system security
- **B.** Decreased system performance due to page faults
- **C.** Better memory utilization
- **D.** Simplified programming model

**Answer:** **B** (Decreased system performance due to page faults)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0488`*

### 489. What is the role of the operating system in managing file systems?

- **A.** To provide an interface for file operations
- **B.** To ensure data integrity and security
- **C.** To manage storage devices and file allocation
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0489`*

### 490. Which type of file system allows for the storage of large files by managing space efficiently?

- **A.** FAT32
- **B.** NTFS
- **C.** ext3
- **D.** All of the above

**Answer:** **B** (NTFS)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0490`*

### 491. Which command is used to display the current directory in a Unix-based operating system?

- **A.** ls
- **B.** pwd
- **C.** cd
- **D.** dir

**Answer:** **B** (pwd)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0491`*

### 492. What is a logical drive?

- **A.** A portion of a physical disk that has been formatted to function as a separate storage unit
- **B.** The entire physical disk itself
- **C.** A type of file format
- **D.** A type of operating system

**Answer:** **A** (A portion of a physical disk that has been formatted to function as a separate storage unit)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0492`*

### 493. In which scenario would a system administrator use the 'chmod' command?

- **A.** To change file permissions
- **B.** To copy files
- **C.** To delete files
- **D.** To change directory

**Answer:** **A** (To change file permissions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0493`*

### 494. What does the acronym RAID stand for?

- **A.** Random Access Integrated Drive
- **B.** Redundant Array of Independent Disks
- **C.** Read Access Input Device
- **D.** None of the above

**Answer:** **B** (Redundant Array of Independent Disks)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0494`*

### 495. Which RAID level provides data redundancy through mirroring?

- **A.** RAID 0
- **B.** RAID 1
- **C.** RAID 5
- **D.** RAID 10

**Answer:** **B** (RAID 1)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0495`*

### 496. What is the purpose of a backup in system administration?

- **A.** To create copies of data for recovery in case of data loss
- **B.** To improve system performance
- **C.** To install software updates
- **D.** To manage user accounts

**Answer:** **A** (To create copies of data for recovery in case of data loss)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0496`*

### 497. What is a system process?

- **A.** A user-defined program
- **B.** A process initiated by the operating system for managing resources
- **C.** A type of file
- **D.** A command for system configuration

**Answer:** **B** (A process initiated by the operating system for managing resources)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0497`*

### 498. Which of the following tools is commonly used for monitoring system performance?

- **A.** Task Manager
- **B.** Notepad
- **C.** Paint
- **D.** Command Prompt

**Answer:** **A** (Task Manager)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0498`*

### 499. What is a kernel in an operating system?

- **A.** The graphical user interface
- **B.** The core component responsible for managing system resources
- **C.** A type of application software
- **D.** A programming language

**Answer:** **B** (The core component responsible for managing system resources)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0499`*

### 500. Which of the following is a common method for user account authentication?

- **A.** Passwords
- **B.** Biometrics
- **C.** Security tokens
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0500`*

### 501. What is the purpose of the file system hierarchy?

- **A.** To organize files and directories in a structured way
- **B.** To increase file access speed
- **C.** To reduce storage space
- **D.** To encrypt sensitive files

**Answer:** **A** (To organize files and directories in a structured way)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0501`*

### 502. What does 'defragmentation' refer to in the context of file systems?

- **A.** The process of organizing fragmented files into contiguous blocks
- **B.** The act of deleting unnecessary files
- **C.** The method of compressing files
- **D.** A technique to increase file permissions

**Answer:** **A** (The process of organizing fragmented files into contiguous blocks)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0502`*

### 503. Which of the following describes the function of a file system driver?

- **A.** To manage data flow between applications and the file system
- **B.** To perform backup operations
- **C.** To encrypt files for security
- **D.** To create system logs

**Answer:** **A** (To manage data flow between applications and the file system)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0503`*

### 504. Which command is used to create a new directory in a Unix-based system?

- **A.** newdir
- **B.** mkdir
- **C.** createdir
- **D.** dir

**Answer:** **B** (mkdir)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0504`*

### 505. What does the term 'mounting' refer to in the context of file systems?

- **A.** Connecting a physical disk to the operating system
- **B.** The process of attaching a file system to a specific directory in the file hierarchy
- **C.** Creating a backup of the file system
- **D.** Deleting files from the system

**Answer:** **B** (The process of attaching a file system to a specific directory in the file hierarchy)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0505`*

### 506. What is the role of system logs?

- **A.** To track system events and errors
- **B.** To manage user accounts
- **C.** To store files temporarily
- **D.** To encrypt sensitive data

**Answer:** **A** (To track system events and errors)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0506`*

### 507. Which command is used to view running processes in a Unix-based operating system?

- **A.** list
- **B.** ps
- **C.** top
- **D.** Both B and C

**Answer:** **D** (Both B and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0507`*

### 508. What is the purpose of user account management?

- **A.** To create and manage user profiles, permissions, and access rights
- **B.** To monitor system performance
- **C.** To install software updates
- **D.** To backup system data

**Answer:** **A** (To create and manage user profiles, permissions, and access rights)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0508`*

### 509. What is a hard link in a file system?

- **A.** A pointer to another file in a different directory
- **B.** A direct reference to the file's data on disk
- **C.** A temporary link that can be deleted
- **D.** A type of shortcut for files

**Answer:** **B** (A direct reference to the file's data on disk)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0509`*

### 510. What is a symbolic link in a file system?

- **A.** A direct reference to the file's data on disk
- **B.** A link that points to another file or directory by name
- **C.** A temporary file created by the operating system
- **D.** A shortcut for an application

**Answer:** **B** (A link that points to another file or directory by name)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0510`*

### 511. Which file system is commonly used by Linux operating systems?

- **A.** FAT32
- **B.** NTFS
- **C.** ext4
- **D.** HFS

**Answer:** **C** (ext4)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0511`*

### 512. What is the significance of the root directory in a file system?

- **A.** It is the top-level directory that contains all other directories and files
- **B.** It is where the operating system is installed
- **C.** It stores temporary files
- **D.** It is used for backup purposes

**Answer:** **A** (It is the top-level directory that contains all other directories and files)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0512`*

### 513. In file systems, what is 'shadow copy'?

- **A.** A backup method that creates copies of files at specific intervals
- **B.** A type of temporary file
- **C.** A method of compressing files
- **D.** A technique to encrypt files

**Answer:** **A** (A backup method that creates copies of files at specific intervals)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0513`*

### 514. What is the role of the file allocation table (FAT)?

- **A.** To keep track of which parts of the disk are used and which are free
- **B.** To encrypt files
- **C.** To compress files for storage
- **D.** To manage user permissions

**Answer:** **A** (To keep track of which parts of the disk are used and which are free)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0514`*

### 515. Which of the following is a method of file compression?

- **A.** RAR
- **B.** ZIP
- **C.** TAR
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0515`*

### 516. What is the purpose of file permissions?

- **A.** To restrict or allow access to files and directories
- **B.** To increase file size
- **C.** To compress files for storage
- **D.** To create backup copies

**Answer:** **A** (To restrict or allow access to files and directories)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0516`*

### 517. In the context of operating systems, what is 'swapping'?

- **A.** The process of transferring data from RAM to disk storage
- **B.** The method of managing user accounts
- **C.** A technique for file compression
- **D.** The process of installing software

**Answer:** **A** (The process of transferring data from RAM to disk storage)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0517`*

### 518. Which of the following is a characteristic of virtual memory?

- **A.** It allows the system to use more memory than physically available
- **B.** It is slower than physical memory
- **C.** It can cause fragmentation
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0518`*

### 519. What does the term 'demand paging' refer to?

- **A.** Loading pages into memory only when they are needed
- **B.** Preloading all pages into memory at startup
- **C.** The process of swapping pages to disk
- **D.** None of the above

**Answer:** **A** (Loading pages into memory only when they are needed)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0519`*

### 520. Which algorithm is commonly used for page replacement in virtual memory management?

- **A.** Least Recently Used (LRU)
- **B.** First In First Out (FIFO)
- **C.** Optimal Page Replacement
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0520`*

### 521. What is the role of the page table in virtual memory management?

- **A.** To map virtual addresses to physical addresses
- **B.** To keep track of free memory blocks
- **C.** To manage user permissions
- **D.** To perform file compression

**Answer:** **A** (To map virtual addresses to physical addresses)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0521`*

### 522. Which of the following describes fragmentation in memory management?

- **A.** The inefficient use of memory due to gaps between allocated memory blocks
- **B.** The process of compressing files
- **C.** The method of managing user accounts
- **D.** A type of file corruption

**Answer:** **A** (The inefficient use of memory due to gaps between allocated memory blocks)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0522`*

### 523. What is the impact of an allocation policy on fragmentation?

- **A.** It determines how efficiently memory is used
- **B.** It has no effect on fragmentation
- **C.** It only affects disk space, not memory
- **D.** It improves system performance

**Answer:** **A** (It determines how efficiently memory is used)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0523`*

### 524. Which of the following is a method for managing free memory space?

- **A.** First Fit
- **B.** Best Fit
- **C.** Worst Fit
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0524`*

### 525. What does the term 'file system performance' refer to?

- **A.** The speed and efficiency of file operations
- **B.** The amount of storage space available
- **C.** The types of files supported
- **D.** The security features of the file system

**Answer:** **A** (The speed and efficiency of file operations)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0525`*

### 526. What is the purpose of user account management in system administration?

- **A.** To create, modify, and delete user accounts and manage their permissions
- **B.** To install software updates
- **C.** To monitor system performance
- **D.** To perform data backups

**Answer:** **A** (To create, modify, and delete user accounts and manage their permissions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0526`*

### 527. Which command is used to shutdown a Unix-based system?

- **A.** shutdown
- **B.** poweroff
- **C.** halt
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0527`*

### 528. What is the purpose of a file path?

- **A.** To provide a way to locate a file in the file system
- **B.** To compress files
- **C.** To encrypt files
- **D.** To backup files

**Answer:** **A** (To provide a way to locate a file in the file system)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0528`*

### 529. Which command is used to list files in a directory in a Unix-based system?

- **A.** ls
- **B.** dir
- **C.** list
- **D.** show

**Answer:** **A** (ls)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0529`*

### 530. What is the significance of the root user in a Unix-based system?

- **A.** The user with the highest level of privileges
- **B.** A regular user with limited access
- **C.** A guest user
- **D.** A user that can only read files

**Answer:** **A** (The user with the highest level of privileges)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0530`*

### 531. What is the purpose of the 'pwd' command in Unix?

- **A.** To print the current working directory
- **B.** To change the directory
- **C.** To display the contents of a file
- **D.** To create a new directory

**Answer:** **A** (To print the current working directory)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0531`*

### 532. What is the role of the shell in an operating system?

- **A.** To provide a user interface for interacting with the operating system
- **B.** To manage hardware resources
- **C.** To encrypt files
- **D.** To create system logs

**Answer:** **A** (To provide a user interface for interacting with the operating system)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0532`*

### 533. Which of the following is NOT a function of system administration?

- **A.** User account management
- **B.** Performance monitoring
- **C.** Software installation
- **D.** Writing application code

**Answer:** **D** (Writing application code)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH07-0533`*
