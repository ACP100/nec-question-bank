# Chapter 3: Programming Language and Its Applications

**Total New Questions:** 756 *(deduplicated against your existing 100-question study notebook)*

---

### 1. Signed int are present in which C++ library? `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** std_1164
- **B.** std_arth
- **C.** cstdint
- **D.** iostream

**Answer:** **C** (cstdint)

> **Explanation:** The **cstdint** library in C++ provides fixed-width integer types like **signed int** and **unsigned int**.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0001`*

### 2. C++ program for loop syntax is: `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** for (initialization; condition; increment/decrement)
- **B.** for (condition; initialization; increment/decrement)
- **C.** for (increment/decrement; condition; initialization)
- **D.** for (condition; increment/decrement; initialization)

**Answer:** **A** (for (initialization; condition; increment/decrement))

> **Explanation:** The correct **for loop syntax** in C++ is `for (initialization; condition; increment/decrement)`.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0002`*

### 3. In a program, int \*p = NULL means: `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** p is a null pointer
- **B.** Invalid assignment
- **C.** p is an integer
- **D.** p is a void pointer

**Answer:** **A** (p is a null pointer)

> **Explanation:** `int *p = NULL` means that p **is a null pointer**, which points to nothing.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0003`*

### 4. If a derived class has a constructor, which of the following is true? `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** Constructor of derived is called first and then that of base class
- **B.** Constructor of base class is called first and then that of derived class
- **C.** Only the derived class constructor is called
- **D.** Only the base class constructor is called

**Answer:** **B** (Constructor of base class is called first and then that of derived class)

> **Explanation:** In C++, the **base class constructor** is always called first, followed by the **derived class constructor**.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0004`*

### 5. In a given namespace concept program, what should the next line of code be? ```cpp #include <iostream> using namespace std; namespace First { void sayHello() { cout << "Hello from First namespace!" << endl; } } namespace Second { void sayHello() { cout << "Hello from Second namespace!" << endl; } } int main() { First::sayHello(); // Next line to be guessed: ``` `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** `Second.sayHello();`
- **B.** `Second::sayHello();`
- **C.** `sayHello();`
- **D.** `::sayHello();`

**Answer:** **B** (`Second::sayHello();`)

> **Explanation:** Since the function `sayHello()` exists in the `Second` namespace, the correct syntax to call it is `Second::sayHello()`.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0005`*

### 6. What happens when an exception occurs in C++? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** The program terminates immediately
- **B.** The function in which the exception occurs is ignored
- **C.** A function (exception handler) is called
- **D.** The program continues to execute without handling the exception

**Answer:** **C** (A function (exception handler) is called)

> **Explanation:** In C++, when an exception occurs, an exception handler (catch block) is invoked to handle the exception and prevent program termination.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0006`*

### 7. Which of these is a valid definition of a pointer in C? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** p = \*a
- **B.** p = \&a
- **C.** \*p = a
- **D.** \&p = a

**Answer:** **B** (p = \&a)

> **Explanation:** A pointer in C is defined by using the address-of operator `&`, which gives the memory address of a variable.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0007`*

### 8. What is the purpose of a virtual function in C++? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** To achieve compile-time polymorphism
- **B.** To achieve runtime polymorphism
- **C.** To improve memory efficiency
- **D.** To prevent function overloading

**Answer:** **B** (To achieve runtime polymorphism)

> **Explanation:** A virtual function in C++ is used to achieve runtime polymorphism, allowing derived class methods to be called even when using base class pointers.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0008`*

### 9. Identify error in the program below; ```cpp #include <iostream> using namespace std; void printArray(int arr[], int size) { for (int i = 0; i <= size; i++) { cout << arr[i] << " "; } cout << endl; } int main() { int myArray[] = {1, 2, 3, 4, 5}; int arraySize = sizeof(myArray) / sizeof(myArray[0]); printArray(myArray, arraySize); return 0; } ``` `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** Syntax Error
- **B.** Runtime Error
- **C.** Logical Error
- **D.** Linker Error

**Answer:** **B** (Runtime Error)

> **Explanation:** A runtime error occurs while the program is running. These errors happen due to invalid operations, such as dividing by zero or accessing invalid memory, and can cause the program to crash or behave unexpectedly.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0009`*

### 10. Which of the following statements about functions and templates is incorrect? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Overloaded functions can be redefined
- **B.** Templates can be redefined
- **C.** Macros are efficient than templates
- **D.** All statements are correct

**Answer:** **D** (All statements are correct)

> **Explanation:** All the listed statements are correct regarding functions, templates, and macros.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0010`*

### 11. What is single-level inheritance? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** A class inherited from multiple base classes
- **B.** A class inherited from a base class
- **C.** A base class inherited from multiple derived classes
- **D.** A class that cannot be inherited

**Answer:** **B** (A class inherited from a base class)

> **Explanation:** Single-level inheritance occurs when a derived class inherits from a single base class.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0011`*

### 12. Which C function is used to find the current position in a file? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** `fseek()`
- **B.** `ftell()`
- **C.** `fgetpos()`
- **D.** `rewind()`

**Answer:** **B** (`ftell()`)

> **Explanation:** The `ftell()` function returns the current position of the file pointer in a file.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0012`*

### 13. Given the production rules: Rule 1: S -> aSb and S -> e Rule 2: R -> cRd and R -> e How many production rules start with different alphabets in S union R? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** 6A
- **B.** 8A
- **C.** 2A
- **D.** 4A

**Answer:** **C** (2A)

> **Explanation:** The production rules for S are:

* S -> aSb
* S -> e

The production rules for R are:

* R -> cRd
* R -> e

In total, there are two different starting alphabets: 'a' for S and 'c' for R. So, there are 2 production rules that start with different alphabets.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0013`*

### 14. What does the C function call `fwrite(str, strlen(str) + 1, 1, filePointer)` do? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Prints all string characters including the null character\
- **B.** Prints all string characters except the null character\
- **C.** Writes the length of the string to the file\
- **D.** Writes the string length plus one to the file

**Answer:** **A** (Prints all string characters including the null character\)

> **Explanation:** The `fwrite` function in C writes the specified number of bytes from `str` to the file. By using `strlen(str) + 1`, the null terminator `\0` is included, so it writes the entire string, including the null character.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0014`*

### 15. What do building codes and bylaws primarily represent? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Design standards\
- **B.** Construction materials\
- **C.** Environmental regulations\
- **D.** Safety procedures

**Answer:** **A** (Design standards\)

> **Explanation:** Building codes and bylaws primarily define design standards, specifying how buildings and structures should be constructed to ensure safety, accessibility, and environmental compatibility.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0015`*

### 16. What are the three main phases of object-oriented development? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Analysis, Design, Testing
- **B.** Object-oriented analysis, object-oriented design, object-oriented programming
- **C.** Requirement gathering, Implementation, Deployment
- **D.** Planning, Execution, Maintenance

**Answer:** **B** (Object-oriented analysis, object-oriented design, object-oriented programming)

> **Explanation:** The three main phases of object-oriented development are:

* **Object-oriented analysis:** Identifying the objects and their relationships.
* **Object-oriented design:** Defining the object model and design structure.
* **Object-oriented programming:** Implementing the design using object-oriented languages.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0016`*

### 17. What is the default access specifier for data members in a C++ class? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Public
- **B.** Protected
- **C.** Private
- **D.** None

**Answer:** **C** (Private)

> **Explanation:** In C++, if no access specifier is provided, the default access specifier for data members of a class is **private**.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0017`*

### 18. What concept in object-oriented programming allows objects of different classes to be treated as objects of a common base class? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** Encapsulation
- **B.** Inheritance
- **C.** Polymorphism
- **D.** Abstraction

**Answer:** **C** (Polymorphism)

> **Explanation:** **Polymorphism** allows objects of different classes to be treated as objects of a common base class, enabling dynamic method invocation.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0018`*

### 19. Bandwidth of microprocessor represents: `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** Clock speed
- **B.** Width of internal bus
- **C.** Number of bits processed per instruction
- **D.** Number of bits processed per second

**Answer:** **C** (Number of bits processed per instruction)

> **Explanation:** * The bandwidth of a microprocessor refers to the number of bits it can process in a single instruction.
* For instance, an 8-bit microprocessor processes 8 bits per instruction.
* This is determined by the architecture and design of the processor.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0019`*

### 20. What is the purpose of the "`printf()`" function in C programming? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** To print output to the console
- **B.** To read input from the console
- **C.** To perform arithmetic operations
- **D.** To declare variables

**Answer:** **A** (To print output to the console)

> **Explanation:** * The `printf()` function is used to display output on the console.
* It can format text, variables, and special characters to provide user-readable output.
* Example: `printf("Hello, World!");` prints "Hello, World!" to the console.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0020`*

### 21. What is the purpose of the "`rewind()`" function in C programming? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** To move the file pointer to the end of the file
- **B.** To move the file pointer to the beginning of the file
- **C.** To read data from a file
- **D.** To write data to a file

**Answer:** **B** (To move the file pointer to the beginning of the file)

> **Explanation:** * The `rewind()` function resets the file pointer to the start of a file.
* This is useful when you need to re-read the file from the beginning without closing and reopening it.
* Example: `rewind(filePointer);` resets the file pointer of `filePointer`.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0021`*

### 22. Which of the following access specifiers in C++ allows access to class members only within the class? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** Public
- **B.** Private
- **C.** Protected
- **D.** Friend

**Answer:** **B** (Private)

> **Explanation:** * Members declared as `private` are only accessible within the class itself.
* They are not accessible from derived classes or outside the class.
* This ensures encapsulation and protects sensitive data or implementation details.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0022`*

### 23. Which of the following is true about pure virtual functions in C++? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** They have a function body
- **B.** They can be called directly
- **C.** They can only be declared in the derived class
- **D.** They can only be declared in the base class

**Answer:** **D** (They can only be declared in the base class)

> **Explanation:** * A pure virtual function is a function declared in the base class with no definition and is meant to be overridden by derived classes.
* It is used to create abstract classes and enforce that derived classes implement the function.
* Example: `virtual void function() = 0;`

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0023`*

### 24. What is the purpose of the try block in C++ exception handling? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** To catch exceptions that are thrown by the program
- **B.** To declare the variables that are used in the catch block
- **C.** To handle errors that are caught by the program
- **D.** To define the exceptions that are thrown by the program

**Answer:** **A** (To catch exceptions that are thrown by the program)

> **Explanation:** * The `try` block is used to define a section of code in which exceptions may occur.
* If an exception is thrown within the `try` block, it is caught by a corresponding `catch` block to handle the error.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0024`*

### 25. Which access specifier is used to make the members of a class accessible only within the same class? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** public
- **B.** private
- **C.** protected
- **D.** public and protected

**Answer:** **B** (private)

> **Explanation:** * The **private** access specifier restricts access to class members, allowing them to be used only within the class.
* This means other classes or functions can't access or modify these members directly.
* It's a common practice to use **private** for data encapsulation and hiding implementation details.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0025`*

### 26. What is operator overloading in C++? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** Defining a new operator.
- **B.** Overriding an existing operator.
- **C.** Changing the behaviour of an existing operator.
- **D.** Changing the behaviour of new operator.

**Answer:** **C** (Changing the behaviour of an existing operator.)

> **Explanation:** * **Operator overloading** allows redefining the functionality of existing operators (e.g., `+`, `-`, etc.) for user-defined types.
* For example, you can overload the `+` operator to add two objects of a custom class.
* It makes user-defined classes behave like built-in types in expressions.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0026`*

### 27. What is the difference between ifstream and ofstream in C++? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** ifstream is used for input, while ofstream is used for output.
- **B.** ofstream is used for input, while ifstream is used for output.
- **C.** both are used as input.
- **D.** both are used as output.

**Answer:** **A** (ifstream is used for input, while ofstream is used for output.)

> **Explanation:** * **ifstream**: used to read data from files (input).
* **ofstream**: used to write data to files (output).
* These are stream classes in C++ for file handling and are used to interact with external files.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0027`*

### 28. While exception handling, ______ block is used to enclose one or more statements that might throw an exception. `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** try
- **B.** catch
- **C.** throw
- **D.** finally

**Answer:** **A** (try)

> **Explanation:** The **try** block is used to enclose the code that might throw an exception. If an exception occurs, it is handled by the **catch** block. The **finally** block is used for cleanup tasks, and **throw** is used to explicitly throw an exception.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0028`*

### 29. The main benefit of the C++ Standard Template Library (STL) is that it provides a way to write generic, reusable code that can be applied to ………… `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** override functions
- **B.** different data types.
- **C.** same data type.
- **D.** overloaded functions.

**Answer:** **B** (different data types.)

> **Explanation:** The **C++ Standard Template Library (STL)** allows developers to write generic code that works with different data types through templates. This promotes code reuse and flexibility across various data types.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0029`*

### 30. The instruction which performs logical operation in 8086 microprocessors is …….. `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** XOR
- **B.** AAD
- **C.** JMP
- **D.** CLC

**Answer:** **A** (XOR)

> **Explanation:** The **XOR** instruction performs a logical exclusive OR operation between two operands, which is commonly used in bitwise logical operations in the **8086 microprocessor**.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0030`*

### 31. Macro processor replaces each macro instruction with the corresponding group of source language statements. This is known as ………. `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** Macro linking
- **B.** Macro execution
- **C.** Macro call
- **D.** Macro expansion

**Answer:** **D** (Macro expansion)

> **Explanation:** **Macro expansion** refers to the process of replacing a macro instruction with the corresponding group of source language statements as defined in the macro definition.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0031`*

### 32. Main design aim of XML is to …….. and ……. data. `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** store, style
- **B.** design, transport
- **C.** store, transport
- **D.** design, style

**Answer:** **C** (store, transport)

> **Explanation:** **XML (Extensible Markup Language)** is designed primarily to store and transport data, providing a way to structure and exchange information between different systems.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0032`*

### 33. In 8086 microprocessors, `MOV AX, BX` is an example of ………… `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** Immediate addressing mode
- **B.** Register addressing mode
- **C.** Based indexed addressing mode
- **D.** Direct addressing mode

**Answer:** **B** (Register addressing mode)

> **Explanation:** The instruction `MOV AX, BX` in the 8086 microprocessor is an example of **register addressing mode**. In this mode, the data is transferred between two registers (in this case, `AX` and `BX`).

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0033`*

### 34. The macro expansion for the following code in C programming language is ….. ```c #define then #define begin { #define end ;} if( i>0) then begin a=1; b=2 end ``` `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** if(i>0) then {a=1;b=2}
- **B.** if(i>0) {a=1;b=2}
- **C.** if(i>0) then begin a=1; b=2 end
- **D.** if(i>0) then begin{ a=1; b=2 end}

**Answer:** **B** (if(i>0) {a=1;b=2})

> **Explanation:** In this code, the macros **then**, **begin**, and **end** are defined to replace certain characters in the code. When the code is expanded:

* **then** is replaced by nothing (empty string).
* **begin** is replaced by the curly brace `{`.
* **end** is replaced by the semicolon `;}`.

Therefore, the macro expansion of the statement:

```c
if( i>0) then begin a=1; b=2 end
```

becomes:

```c
if(i>0) {a=1;b=2;}
```

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0034`*

### 35. Which of the following statements is true?

- **A.** We cannot create any program without using tokens in C
- **B.** We can create a program without using tokens in C
- **C.** Can use tokens to create a program if necessary
- **D.** None of the Above

**Answer:** **A** (We cannot create any program without using tokens in C)

> **Explanation:** Tokens are the basic building blocks of a C program. They include:

* **Keywords**: Reserved words like `int`, `char`, `if`, etc.
* **Identifiers**: Names given to variables, functions, etc.
* **Operators**: Symbols like `+`, `-`, `*`, etc.
* **Constants**: Fixed values like `10`, `3.14`, etc.
* **Special symbols**: Symbols like `{}`, `[]`, `()`, etc.

Without tokens, it is impossible to write any valid C program. Therefore, the correct answer is that we cannot create any program without using tokens in C.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0035`*

### 36. Which of the following statements is correct?

- **A.** Structure elements can be initialized at the time of declaration
- **B.** Structure members cannot be initialized at the time of declaration
- **C.** Only integer members of a structure can be initialized at the time of declaration
- **D.** None of the Above

**Answer:** **A** (Structure elements can be initialized at the time of declaration)

> **Explanation:** Structure elements can be initialized at the time of declaration.

For example:

```c
struct Student { 
    int id; char name[50]; 
}; 
struct Student s1 = {101, "John"}; // Initialization at declaration
```

Therefore, the correct answer is `Structure elements can be initialized at the time of declaration`.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0036`*

### 37. In C programming, what is the output of sizeof('a') in a standard 32-bit/64-bit C compiler versus a C++ compiler?

- **A.** In C: sizeof(int) (usually 4 bytes); In C++: sizeof(char) (1 byte)
- **B.** 1 byte in both C and C++
- **C.** 4 bytes in both C and C++
- **D.** 2 bytes in C and 4 bytes in C++

**Answer:** **A** (In C: sizeof(int) (usually 4 bytes); In C++: sizeof(char) (1 byte))

> **Explanation:** In C, character constants like 'a' have type int (size 4), while in C++ they have type char (size 1).

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0037`*

### 38. What occurs when a base class pointer points to a derived class object and deletes it without a virtual destructor in the base class?

- **A.** Undefined behavior and potential resource/memory leaks because the derived class destructor is not called
- **B.** Compiler syntax error
- **C.** Both base and derived destructors execute normally
- **D.** Segmentation fault immediately on compile

**Answer:** **A** (Undefined behavior and potential resource/memory leaks because the derived class destructor is not called)

> **Explanation:** Without a virtual base destructor, deleting a derived object via a base pointer only calls the base destructor, leaking derived resources.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0038`*

### 39. Which C++ OOP feature solves the Diamond Problem in multiple inheritance?

- **A.** Virtual Base Classes (virtual inheritance)
- **B.** Friend functions
- **C.** Operator overloading
- **D.** Static member functions

**Answer:** **A** (Virtual Base Classes (virtual inheritance))

> **Explanation:** Virtual inheritance ensures that only one shared instance of the common grandparent base class is included in the most derived class.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH03-0039`*

### 40. What is an Identifier in C programming?

- **A.** A keyword that has a specific meaning in the language
- **B.** A symbol used to represent a variable, function, or structure in a C program
- **C.** A constant value that cannot be changed during program execution
- **D.** None of above

**Answer:** **B** (A symbol used to represent a variable, function, or structure in a C program)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0040`*

### 41. What is a constant in C programming?

- **A.** A keyword that has a specific meaning in the language
- **B.** A symbol used to represent a variable, function, or structure in a C program
- **C.** A value that cannot be changed during program execution
- **D.** All of above

**Answer:** **C** (A value that cannot be changed during program execution)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0041`*

### 42. What is an operator in C programming?

- **A.** A symbol used to perform operations on variables, constants, and expressions
- **B.** A symbol used to define variables, functions, and structures
- **C.** A symbol used to control the flow of a program
- **D.** None of above

**Answer:** **A** (A symbol used to perform operations on variables, constants, and expressions)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0042`*

### 43. What are some examples of operators in C programming?

- **A.** Arithmetic, relational, logical, and bitwise operators
- **B.** Assignment, conditional, and loop operators
- **C.** Structural, pointer, and memory operators
- **D.** All of above

**Answer:** **A** (Arithmetic, relational, logical, and bitwise operators)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0043`*

### 44. What is a keyword in C programming?

- **A.** A symbol used to perform operations on variables, constants, and expressions
- **B.** A symbol used to define variables, functions, and structures
- **C.** A word that has a specific meaning in the language and cannot be used as an identifier
- **D.** None of above

**Answer:** **C** (A word that has a specific meaning in the language and cannot be used as an identifier)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0044`*

### 45. What are some examples of keywords in C programming?

- **A.** int, float, char, if, for, while
- **B.** add, subtract, multiply, divide, modulus
- **C.** input, output, execute, stop
- **D.** Both a and b

**Answer:** **A** (int, float, char, if, for, while)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0045`*

### 46. What is the difference between keywords and identifiers in C programming?

- **A.** Keywords have a specific meaning in the language, while identifiers do not
- **B.** Keywords are used to define variables, functions, and structures, while identifiers are not
- **C.** Keywords cannot be used as identifiers, while identifiers can be used as keywords
- **D.** All of above

**Answer:** **C** (Keywords cannot be used as identifiers, while identifiers can be used as keywords)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0046`*

### 47. What is the difference between constants and variables in C programming?

- **A.** Constants have a fixed value that cannot be changed, while variables have a value that can be changed
- **B.** Constants are used to perform operations, while variables are used to store data
- **C.** Constants are used to define functions, while variables are used to define structures
- **D.** All of above

**Answer:** **A** (Constants have a fixed value that cannot be changed, while variables have a value that can be changed)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0047`*

### 48. What is the difference between an operator and a function in C programming?

- **A.** An operator performs an operation on one or more operands, while a function performs a set of operations on input data
- **B.** A function performs an operation on one or more operands, while an operator performs a set of operations on input data
- **C.** Operators are written in uppercase, while functions are not
- **D.** Functions are written in uppercase, while operators are not

**Answer:** **A** (An operator performs an operation on one or more operands, while a function performs a set of operations on input data)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0048`*

### 49. What is the purpose of a semicolon at the end of a statement in C programming?

- **A.** To indicate the end of a statement
- **B.** To separate two statements
- **C.** To define a function
- **D.** To declare a variable

**Answer:** **A** (To indicate the end of a statement)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0049`*

### 50. What is a token in C programming?

- **A.** A symbol or keyword used in a C program
- **B.** A variable used in a C program
- **C.** A function used in a C program
- **D.** A structure used in a C program

**Answer:** **A** (A symbol or keyword used in a C program)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0050`*

### 51. What are some examples of tokens in C programming?

- **A.** Keywords, identifiers, constants, and operators
- **B.** Functions, loops, and conditionals
- **C.** Variables, arrays, and structures
- **D.** All of above

**Answer:** **A** (Keywords, identifiers, constants, and operators)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0051`*

### 52. What is the purpose of arithmetic operators in C programming?

- **A.** To perform basic mathematical operations such as addition, subtraction, multiplication, and division
- **B.** To compare values and make decisions based on the comparison results
- **C.** To manipulate bits and perform bitwise operations on binary data
- **D.** All of above

**Answer:** **A** (To perform basic mathematical operations such as addition, subtraction, multiplication, and division)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0052`*

### 53. What is the purpose of relational operators in C programming?

- **A.** To perform basic mathematical operations such as addition, subtraction, multiplication, and division
- **B.** To compare values and make decisions based on the comparison results
- **C.** To manipulate bits and perform bitwise operations on binary data
- **D.** All of above

**Answer:** **B** (To compare values and make decisions based on the comparison results)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0053`*

### 54. What is the purpose of logical operators in C programming?

- **A.** To perform basic mathematical operations such as addition, subtraction, multiplication, and division
- **B.** To compare values and make decisions based on the comparison results
- **C.** To perform logical operations such as AND, OR, and NOT on boolean values
- **D.** All of above

**Answer:** **C** (To perform logical operations such as AND, OR, and NOT on boolean values)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0054`*

### 55. What is the purpose of bitwise operators in C programming?

- **A.** To perform basic mathematical operations such as addition, subtraction, multiplication, and division
- **B.** To compare values and make decisions based on the comparison results
- **C.** To manipulate bits and perform bitwise operations on binary data
- **D.** All of above

**Answer:** **C** (To manipulate bits and perform bitwise operations on binary data)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0055`*

### 56. What is the difference between the logical AND operator (&&) and the bitwise AND operator (&) in C programming?

- **A.** The logical AND operator performs a logical operation on boolean values, while the bitwise AND operator performs a bitwise operation on binary data
- **B.** The logical AND operator performs a bitwise operation on boolean values, while the bitwise AND operator performs a logical operation on binary data
- **C.** There is no difference between the logical AND operator and the bitwise AND operator in C programming
- **D.** All of above

**Answer:** **A** (The logical AND operator performs a logical operation on boolean values, while the bitwise AND operator performs a bitwise operation on binary data)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0056`*

### 57. What is the result of the following expression: 5 & 6

- **A.** 5
- **B.** 6
- **C.** 4
- **D.** 1

**Answer:** **C** (4)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0057`*

### 58. What is the purpose of the conditional operator (?:) in C programming?

- **A.** To perform a conditional operation based on the value of a condition
- **B.** To perform arithmetic operations
- **C.** To declare a variable
- **D.** To assign a value to a variable

**Answer:** **A** (To perform a conditional operation based on the value of a condition)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0058`*

### 59. What is the purpose of the assignment operator (=) in C programming?

- **A.** To compare two values
- **B.** To assign a value to a variable
- **C.** To perform mathematical operations
- **D.** To declare a variable

**Answer:** **B** (To assign a value to a variable)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0059`*

### 60. What is the result of the following expression: 5 + 7 * 2

- **A.** 19
- **B.** 26
- **C.** 16
- **D.** 9

**Answer:** **A** (19)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0060`*

### 61. What is the difference between formatted and unformatted input/output in C programming?

- **A.** Formatted input/output is used to input/output data in a specific format, while unformatted input/output is used to input/output data without any format.
- **B.** Formatted input/output is used to input/output data without any format, while unformatted input/output is used to input/output data in a specific format.
- **C.** There is no difference between formatted and unformatted input/output in C programming.
- **D.** None of above

**Answer:** **A** (Formatted input/output is used to input/output data in a specific format, while unformatted input/output is used to input/output data without any format.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0061`*

### 62. What are some examples of formatted input functions in C programming?

- **A.** scanf(), gets(), and fscanf()
- **B.** getchar(), gets(), and fgetc()
- **C.** printf(), puts(), and fprintf()
- **D.** All of above

**Answer:** **A** (scanf(), gets(), and fscanf())

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0062`*

### 63. What are some examples of formatted output functions in C programming?

- **A.** scanf(), gets(), and fscanf()
- **B.** getchar(), gets(), and fgetc()
- **C.** printf(), puts(), and fprintf()
- **D.** All of above

**Answer:** **C** (printf(), puts(), and fprintf())

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0063`*

### 64. What is the purpose of the scanf() function in C programming?

- **A.** To output data to the standard output device
- **B.** To input data from the standard input device
- **C.** To input/output data to/from a file
- **D.** All of above

**Answer:** **B** (To input data from the standard input device)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0064`*

### 65. What is the difference between the gets() and scanf() functions in C programming?

- **A.** The gets() function inputs data without any format, while the scanf() function inputs data in a specific format.
- **B.** The gets() function inputs data in a specific format, while the scanf() function inputs data without any format.
- **C.** There is no difference between the gets() and scanf() functions in C programming.
- **D.** Both a and b

**Answer:** **A** (The gets() function inputs data without any format, while the scanf() function inputs data in a specific format.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0065`*

### 66. What is the difference between the puts() and printf() functions in C programming?

- **A.** The puts() function outputs data without any format, while the printf() function outputs data in a specific format.
- **B.** The puts() function outputs data in a specific format, while the printf() function outputs data without any format.
- **C.** There is no difference between the puts() and printf() functions in C programming.
- **D.** Both a and b

**Answer:** **A** (The puts() function outputs data without any format, while the printf() function outputs data in a specific format.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0066`*

### 67. What is the purpose of the fscanf() function in C programming?

- **A.** To input data from the standard input device
- **B.** To output data to the standard output device
- **C.** To input/output data to/from a file
- **D.** All of above

**Answer:** **C** (To input/output data to/from a file)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0067`*

### 68. What is the standard library function used to read a string from the user in C?

- **A.** scanf()
- **B.** gets()
- **C.** fgets()
- **D.** sprintf()

**Answer:** **B** (gets())

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0068`*

### 69. Which of the following functions is used to print a string to the screen in C?

- **A.** puts()
- **B.** printf()
- **C.** fprintf()
- **D.** getchar()

**Answer:** **A** (puts())

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0069`*

### 70. What is the difference between scanf() and fscanf() in C?

- **A.** scanf() reads from the standard input and fscanf() reads from a file
- **B.** scanf() reads from a file and fscanf() reads from the standard input
- **C.** Both functions have the same functionality
- **D.** None of the above

**Answer:** **A** (scanf() reads from the standard input and fscanf() reads from a file)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0070`*

### 71. What is the purpose of the %d format specifier in the printf() function in C?

- **A.** To print an integer
- **B.** To print a string
- **C.** To print a float
- **D.** To print a double

**Answer:** **A** (To print an integer)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0071`*

### 72. What is the purpose of the %f format specifier in the printf() function in C?

- **A.** To print an integer
- **B.** To print a string
- **C.** To print a float
- **D.** To print a double

**Answer:** **C** (To print a float)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0072`*

### 73. What is the purpose of the %lf format specifier in the printf() function in C?

- **A.** To print a string
- **B.** To print an integer
- **C.** To print a float
- **D.** To print a double

**Answer:** **D** (To print a double)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0073`*

### 74. Which of the following functions is used to read a single character from the standard input in C?

- **A.** scanf()
- **B.** gets()
- **C.** getchar()
- **D.** fgetc()

**Answer:** **C** (getchar())

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0074`*

### 75. What is the purpose of the fopen() function in C?

- **A.** To open a file for reading
- **B.** To open a file for writing
- **C.** To open a file for reading and writing
- **D.** None of the above

**Answer:** **A** (To open a file for reading)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0075`*

### 76. What is the purpose of the fclose() function in C?

- **A.** To close a file that was opened for reading
- **B.** To close a file that was opened for writing
- **C.** To close a file that was opened for reading and writing
- **D.** None of the above

**Answer:** **C** (To close a file that was opened for reading and writing)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0076`*

### 77. What is the difference between fprintf() and sprintf() in C?

- **A.** fprintf() writes to a file and sprintf() writes to a string
- **B.** fprintf() writes to a string and sprintf() writes to a file
- **C.** Both functions have the same functionality
- **D.** None of the above

**Answer:** **A** (fprintf() writes to a file and sprintf() writes to a string)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0077`*

### 78. What is the purpose of the if statement in C programming?

- **A.** To execute a block of code only if a certain condition is met
- **B.** To execute a block of code only if a certain condition is not met
- **C.** To execute a block of code if a certain condition is true
- **D.** None of the above

**Answer:** **C** (To execute a block of code if a certain condition is true)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0078`*

### 79. What is the purpose of the else statement in C programming?

- **A.** To execute a block of code regardless of the condition
- **B.** To execute a block of code if a condition is false
- **C.** To terminate the program if a condition is false
- **D.** To skip a block of code if a condition is true

**Answer:** **B** (To execute a block of code if a condition is false)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0079`*

### 80. What is the purpose of the switch statement in C programming?

- **A.** To execute one of several blocks of code based on the value of an expression
- **B.** To execute all of the blocks of code in a switch statement
- **C.** To execute only the first block of code in a switch statement
- **D.** None of the above

**Answer:** **A** (To execute one of several blocks of code based on the value of an expression)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0080`*

### 81. What is the purpose of the break statement in C programming?

- **A.** To exit a loop
- **B.** To exit a switch statement
- **C.** To exit a function
- **D.** To exit the program

**Answer:** **B** (To exit a switch statement)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0081`*

### 82. What is the purpose of the continue statement in C programming?

- **A.** To exit a loop
- **B.** To exit a switch statement
- **C.** To skip an iteration of a loop
- **D.** To exit the program

**Answer:** **C** (To skip an iteration of a loop)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0082`*

### 83. What is the purpose of the for loop in C programming?

- **A.** To execute a block of code a specified number of times
- **B.** To execute a block of code indefinitely
- **C.** To execute a block of code based on a condition
- **D.** None of the above

**Answer:** **A** (To execute a block of code a specified number of times)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0083`*

### 84. What is the purpose of the while loop in C programming?

- **A.** To execute a block of code a specified number of times
- **B.** To execute a block of code indefinitely until a condition is met
- **C.** To execute a block of code based on a condition
- **D.** None of the above

**Answer:** **B** (To execute a block of code indefinitely until a condition is met)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0084`*

### 85. What is an if statement in C programming used for?

- **A.** To execute a block of code only if a certain condition is met
- **B.** To execute a block of code only if a certain condition is not met
- **C.** To execute a block of code if a certain condition is met, and execute another block of code if the condition is not met
- **D.** To declare variables

**Answer:** **C** (To execute a block of code if a certain condition is met, and execute another block of code if the condition is not met)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0085`*

### 86. What is the difference between the for loop and the while loop in C programming?

- **A.** The for loop is used for a specified number of iterations, while the while loop is used until a condition is met
- **B.** The for loop is used until a condition is met, while the while loop is used for a specified number of iterations
- **C.** Both loops have the same functionality
- **D.** None of the above

**Answer:** **A** (The for loop is used for a specified number of iterations, while the while loop is used until a condition is met)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0086`*

### 87. What does the "if" statement in C do?

- **A.** Executes a block of code if a condition is true
- **B.** Executes a block of code regardless of the condition
- **C.** Skips a block of code if a condition is false
- **D.** Terminates the program if a condition is true

**Answer:** **A** (Executes a block of code if a condition is true)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0087`*

### 88. What is the syntax of the "if" statement in C?

- **A.** if (condition) { statements }
- **B.** if condition { statements }
- **C.** if {condition} (statements)
- **D.** if (condition) { statements };

**Answer:** **A** (if (condition) { statements })

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0088`*

### 89. What is the purpose of the "else" statement in C?

- **A.** To execute a block of code if a condition is false
- **B.** To execute a block of code regardless of the condition
- **C.** To execute a block of code if the condition in the if statement is true
- **D.** To execute a block of code if the condition in the if statement is false

**Answer:** **D** (To execute a block of code if the condition in the if statement is false)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0089`*

### 90. What is the syntax of the "switch" statement in C?

- **A.** switch (expression) { case constant-expression: statements; break; default: statements; }
- **B.** switch expression { case constant-expression: statements; break; default: statements; }
- **C.** switch (expression) case constant-expression: statements; break; default: statements;
- **D.** switch expression case constant-expression: statements; break; default: statements;

**Answer:** **A** (switch (expression) { case constant-expression: statements; break; default: statements; })

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0090`*

### 91. What is the index of the first element in a one-dimensional array in C?

- **A.** 0
- **B.** 1
- **C.** 2
- **D.** 3

**Answer:** **A** (0)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0091`*

### 92. What is the syntax for declaring a two-dimensional integer array of size 3x4 in C?

- **A.** int arr[3][4];
- **B.** int arr[4][3];
- **C.** int arr[3,4];
- **D.** int arr[4,3];

**Answer:** **A** (int arr[3][4];)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0092`*

### 93. How can you access the value of the 3rd element of the 2nd row of a two-dimensional array in C?

- **A.** arr[1][2]
- **B.** arr[2][1]
- **C.** arr[2][3]
- **D.** arr[3][2]

**Answer:** **A** (arr[1][2])

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0093`*

### 94. What is the difference between a one-dimensional array and a two-dimensional array in C?

- **A.** A one-dimensional array has one row and multiple columns, whereas a two-dimensional array has multiple rows and multiple columns.
- **B.** A one-dimensional array has multiple rows and multiple columns, whereas a two-dimensional array has one row and multiple columns.
- **C.** A one-dimensional array has multiple rows and one column, whereas a two-dimensional array has one row and one column.
- **D.** A one-dimensional array has one row and one column, whereas a two-dimensional array has multiple rows and multiple columns.

**Answer:** **A** (A one-dimensional array has one row and multiple columns, whereas a two-dimensional array has multiple rows and multiple columns.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0094`*

### 95. What is the syntax for initializing a one-dimensional array in C?

- **A.** int arr[] = {1,2,3,4,5};
- **B.** int arr[5] = (1,2,3,4,5);
- **C.** int arr[5] = {1,2,3,4};
- **D.** int arr = {1, 2, 3, 4, 5};

**Answer:** **A** (int arr[] = {1,2,3,4,5};)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0095`*

### 96. How can you find the number of elements in a one-dimensional array in C?

- **A.** sizeof(arr)
- **B.** sizeof(arr[0])
- **C.** sizeof(arr)/sizeof(arr[0])
- **D.** sizeof(arr[])/sizeof(arr[0])

**Answer:** **C** (sizeof(arr)/sizeof(arr[0]))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0096`*

### 97. What is the syntax for declaring a multidimensional array in C?

- **A.** int arr[][][];
- **B.** int arr;
- **C.** int arr[];
- **D.** int arr[...][...][...];

**Answer:** **D** (int arr[...][...][...];)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0097`*

### 98. What is the use of the strlen() function in C when working with arrays?

- **A.** To find the length of a one-dimensional array
- **B.** To find the length of a two-dimensional array
- **C.** To find the length of a string
- **D.** To find the length of a multidimensional array

**Answer:** **C** (To find the length of a string)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0098`*

### 99. What is a one-dimensional array in C?

- **A.** A set of values of the same data type stored in a contiguous block of memory
- **B.** A set of values of different data types stored in a contiguous block of memory
- **C.** A set of values of the same data type stored in non-contiguous memory locations
- **D.** A set of values of different data types stored in non-contiguous memory locations

**Answer:** **A** (A set of values of the same data type stored in a contiguous block of memory)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0099`*

### 100. How can you access the value at the third position of a one-dimensional array named "array"?

- **A.** array[2]
- **B.** array[3]
- **C.** array[0]
- **D.** array[1]

**Answer:** **A** (array[2])

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0100`*

### 101. What is a two-dimensional array in C?

- **A.** An array of arrays
- **B.** A set of values of the same data type stored in non-contiguous memory locations
- **C.** A set of values of different data types stored in a contiguous block of memory
- **D.** A set of values of the same data type stored in a single contiguous block of memory

**Answer:** **A** (An array of arrays)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0101`*

### 102. How can you access the value at the first row and second column of a two-dimensional array named "array"?

- **A.** array[0][1]
- **B.** array[1][0]
- **C.** array[1][2]
- **D.** array[2][1]

**Answer:** **A** (array[0][1])

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0102`*

### 103. What is a multidimensional array in C?

- **A.** An array of arrays of arrays
- **B.** A set of values of different data types stored in non-contiguous memory locations
- **C.** A set of values of the same data type stored in a single contiguous block of memory
- **D.** A set of values of different data types stored in a single contiguous block of memory

**Answer:** **A** (An array of arrays of arrays)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0103`*

### 104. What is the purpose of the "malloc" function in C programming?

- **A.** To free memory
- **B.** To allocate memory
- **C.** To initialize memory
- **D.** To reset memory

**Answer:** **B** (To allocate memory)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0104`*

### 105. What is the purpose of the "free" function in C programming?

- **A.** To allocate memory
- **B.** To free memory
- **C.** To initialize memory
- **D.** To reset memory

**Answer:** **B** (To free memory)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0105`*

### 106. What is the difference between an array and a pointer in C programming?

- **A.** An array is a set of values stored in a contiguous block of memory, while a pointer is a variable that stores the address of another variable
- **B.** A pointer is a set of values stored in a contiguous block of memory, while an array is a variable that stores the address of another variable
- **C.** There is no difference between an array and a pointer in C programming
- **D.** An array is a variable that stores the address of another variable, while a pointer is a set of values stored in a contiguous block of memory

**Answer:** **A** (An array is a set of values stored in a contiguous block of memory, while a pointer is a variable that stores the address of another variable)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0106`*

### 107. What is a string in C programming?

- **A.** A sequence of characters enclosed in quotes
- **B.** An array of characters
- **C.** A single character
- **D.** None of above

**Answer:** **B** (An array of characters)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0107`*

### 108. How can you find the length of a string in C programming?

- **A.** By using the length() function
- **B.** By using the strlen() function
- **C.** By using the sizeof() operator
- **D.** None of above

**Answer:** **B** (By using the strlen() function)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0108`*

### 109. How can you concatenate two strings in C programming?

- **A.** By using the + operator
- **B.** By using the strcat() function
- **C.** By using the strcpy() function
- **D.** None of above

**Answer:** **B** (By using the strcat() function)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0109`*

### 110. What does the strcpy() function do in C programming?

- **A.** Copies one string to another
- **B.** Concatenates two strings
- **C.** Compares two strings
- **D.** None of above

**Answer:** **A** (Copies one string to another)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0110`*

### 111. What is the difference between the strcpy() and strcat() functions in C programming?

- **A.** strcpy() copies one string to another, while strcat() concatenates two strings
- **B.** strcpy() concatenates two strings, while strcat() copies one string to another
- **C.** Both functions copy one string to another
- **D.** None of above

**Answer:** **A** (strcpy() copies one string to another, while strcat() concatenates two strings)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0111`*

### 112. How can you compare two strings in C programming?

- **A.** By using the strcmp() function
- **B.** By using the strcat() function
- **C.** By using the strcpy() function
- **D.** Both a and b

**Answer:** **A** (By using the strcmp() function)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0112`*

### 113. What is the return value of the strcmp() function when two strings are equal?

- **A.** 0
- **B.** 1
- **C.** -1
- **D.** null

**Answer:** **A** (0)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0113`*

### 114. What is the return value of the strcmp() function when the first string is greater than the second string?

- **A.** 0
- **B.** 1
- **C.** -1
- **D.** null

**Answer:** **B** (1)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0114`*

### 115. What is the return value of the strcmp() function when the first string is less than the second string?

- **A.** 0
- **B.** 1
- **C.** -1
- **D.** null

**Answer:** **C** (-1)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0115`*

### 116. How can you reverse a string in C programming?

- **A.** By using the strrev() function
- **B.** By using a loop and swapping characters
- **C.** There is no built-in function to reverse a string in C programming
- **D.** None of above

**Answer:** **B** (By using a loop and swapping characters)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0116`*

### 117. What is the purpose of the strcat() function in C programming?

- **A.** To copy a string to another string.
- **B.** To concatenate two strings.
- **C.** To find the length of a string.
- **D.** To compare two strings.

**Answer:** **B** (To concatenate two strings.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0117`*

### 118. What is the purpose of the strcmp() function in C programming?

- **A.** To copy a string to another string.
- **B.** To find the length of a string.
- **C.** To concatenate two strings.
- **D.** To compare two strings.

**Answer:** **D** (To compare two strings.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0118`*

### 119. What is the purpose of the strcpy() function in C programming?

- **A.** To copy a string to another string.
- **B.** To find the length of a string.
- **C.** To concatenate two strings.
- **D.** To compare two strings.

**Answer:** **A** (To copy a string to another string.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0119`*

### 120. What is the purpose of the strlen() function in C programming?

- **A.** To compare two strings.
- **B.** To concatenate two strings.
- **C.** To find the length of a string.
- **D.** To copy a string to another string.

**Answer:** **C** (To find the length of a string.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0120`*

### 121. What is the purpose of the strstr() function in C programming?

- **A.** To find a substring in a string.
- **B.** To compare two strings.
- **C.** To find the first occurrence of a character in a string.
- **D.** To reverse a string.

**Answer:** **A** (To find a substring in a string.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0121`*

### 122. How can you convert a string to uppercase in C programming?

- **A.** By using the toupper() function.
- **B.** By using a loop and converting each character.
- **C.** By using the strcat() function.
- **D.** By using the strcmp() function.

**Answer:** **B** (By using a loop and converting each character.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0122`*

### 123. How can you convert a string to lowercase in C programming?

- **A.** By using the tolower() function.
- **B.** By using a loop and converting each character.
- **C.** By using the strcat() function.
- **D.** By using the strcmp() function.

**Answer:** **B** (By using a loop and converting each character.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0123`*

### 124. What is the purpose of the sprintf() function in C programming?

- **A.** To format and store a string in a buffer.
- **B.** To concatenate two string
- **C.** To find the length of a string.
- **D.** To compare two strings.

**Answer:** **A** (To format and store a string in a buffer.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0124`*

### 125. What is the purpose of the sscanf() function in C programming?

- **A.** To read formatted input from a string.
- **B.** To concatenate two strings.
- **C.** To find the length of a string.
- **D.** To compare two strings.

**Answer:** **A** (To read formatted input from a string.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0125`*

### 126. What is the output of the following code? int a = 10; int *p = &a; printf("%p", p);

- **A.** 10
- **B.** 0
- **C.** Address of a
- **D.** Undefined

**Answer:** **C** (Address of a)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0126`*

### 127. What is the correct way to declare a pointer to a character in C?

- **A.** char *str;
- **B.** char *str();
- **C.** char str*;
- **D.** char (*str)();

**Answer:** **A** (char *str;)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0127`*

### 128. What is the output of the following code? int arr[5] = {1, 2, 3, 4, 5}; int *p = arr; printf("%d", *(p+3));

- **A.** 4
- **B.** 3
- **C.** 5
- **D.** Undefined

**Answer:** **A** (4)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0128`*

### 129. What is the output of the following code? int a = 10; int *p = &a; int **q = &p; printf("%d", **q);

- **A.** 10
- **B.** 0
- **C.** Address of a
- **D.** Undefined

**Answer:** **A** (10)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0129`*

### 130. Which of the following is a valid way to declare a pointer to an integer array of size 5?

- **A.** int (*arr)[5];
- **B.** int *arr[5];
- **C.** int **arr[5];
- **D.** int arr*[5];

**Answer:** **A** (int (*arr)[5];)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0130`*

### 131. What is the result of the following code? int arr[] = {1, 2, 3, 4}; int *p = arr + 1; printf("%d", *(p--));

- **A.** 2
- **B.** 1
- **C.** 3
- **D.** 4

**Answer:** **A** (2)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0131`*

### 132. Which of the following is true about pointer arithmetic in C?

- **A.** Addition and subtraction operations can be performed on pointers
- **B.** Multiplication and division operations can be performed on pointers
- **C.** Bitwise AND and OR operations can be performed on pointers
- **D.** None of the above

**Answer:** **A** (Addition and subtraction operations can be performed on pointers)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0132`*

### 133. If 'ptr' is a pointer to an integer variable, what will be the output of the following code? printf("%d", ptr+1);

- **A.** The memory address of ptr
- **B.** The value of ptr
- **C.** The memory address of the integer variable ptr is pointing to
- **D.** The value of the integer variable ptr+1 is pointing to

**Answer:** **D** (The value of the integer variable ptr+1 is pointing to)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0133`*

### 134. What is the result of the following code? int a = 5, b = 10; int *p1 = &a; int *p2 = &b; int *temp; temp = p1; p1 = p2; p2 = temp; printf("%d %d", *p1, *p2);

- **A.** 5 10
- **B.** 10 5
- **C.** Undefined
- **D.** Error

**Answer:** **B** (10 5)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0134`*

### 135. What is the data type of the pointer variable in the following code? char *p;

- **A.** char
- **B.** int
- **C.** float
- **D.** double

**Answer:** **A** (char)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0135`*

### 136. What is the result of the following code? int x = 10, y = 20, z; int *p = &x, *q = &y; z = *p + (*q)++; printf("%d %d %d", x, y, z);

- **A.** 11 20 30
- **B.** 10 21 31
- **C.** 11 21 30
- **D.** 10 20 31

**Answer:** **C** (11 21 30)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0136`*

### 137. Which of the following is true about structures in C?

- **A.** Structures can contain only variables of the same data type
- **B.** Structures can contain variables of different data types
- **C.** Structures cannot be passed as function arguments
- **D.** Structures cannot be returned by functions

**Answer:** **B** (Structures can contain variables of different data types)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0137`*

### 138. How do you declare a structure in C?

- **A.** struct {name, age};
- **B.** struct (name, age);
- **C.** struct person { char name[20]; int age; };
- **D.** struct {person name, person age};

**Answer:** **C** (struct person { char name[20]; int age; };)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0138`*

### 139. Which of the following is used to access the members of a structure?

- **A.** &
- **B.** .
- **C.** :
- **D.** ->

**Answer:** **B** (.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0139`*

### 140. How do you assign values to members of a structure in C?

- **A.** using the assignment operator
- **B.** using the dot operator
- **C.** using the arrow operator ->
- **D.** using the asterisk operator*

**Answer:** **A** (using the assignment operator)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0140`*

### 141. What is the purpose of typedef in C structures?

- **A.** to declare a new variable
- **B.** to define a new data type
- **C.** to initialize a structure
- **D.** to allocate memory for a structure

**Answer:** **B** (to define a new data type)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0141`*

### 142. Which of the following statements is true regarding the size of a structure in C?

- **A.** The size of a structure is the sum of the sizes of its members
- **B.** The size of a structure is always 4 bytes
- **C.** The size of a structure is the size of its largest member
- **D.** The size of a structure is the size of its smallest member

**Answer:** **A** (The size of a structure is the sum of the sizes of its members)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0142`*

### 143. What is the operator used to dynamically allocate memory for a structure in C?

- **A.** .
- **B.** &
- **C.** ->
- **D.** malloc()

**Answer:** **D** (malloc())

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0143`*

### 144. What is the operator used to deallocate memory allocated for a structure in C?

- **A.** &
- **B.** .
- **C.** free()
- **D.** calloc()

**Answer:** **C** (free())

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0144`*

### 145. What is the purpose of a union in C?

- **A.** to combine multiple structures
- **B.** to create a new data type
- **C.** to declare a variable
- **D.** to share the same memory location for different data types

**Answer:** **D** (to share the same memory location for different data types)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0145`*

### 146. Which of the following is true about nested structures in C?

- **A.** Nested structures are not allowed in C
- **B.** Nested structures can only contain variables of the same data type
- **C.** Nested structures can be defined inside another structure
- **D.** Nested structures can only contain pointers to other structures

**Answer:** **C** (Nested structures can be defined inside another structure)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0146`*

### 147. What is a structure in C programming?

- **A.** A data type that groups variables of different types
- **B.** A data type that groups variables of the same type
- **C.** A data type that groups variables of the same size
- **D.** A data type that groups variables of different sizes

**Answer:** **A** (A data type that groups variables of different types)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0147`*

### 148. What is the correct syntax to access a member of a nested structure?

- **A.** outer_structure.inner_structure.member_name
- **B.** inner_structure.member_name.outer_structure
- **C.** member_name.outer_structure.inner_structure
- **D.** None of the above

**Answer:** **A** (outer_structure.inner_structure.member_name)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0148`*

### 149. What is the size of an empty structure in C programming?

- **A.** 0 bytes
- **B.** 1 byte
- **C.** 4 bytes
- **D.** 8 bytes

**Answer:** **A** (0 bytes)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0149`*

### 150. Which of the following is not a valid way to initialize a structure variable in C programming?

- **A.** struct book b = {"C Programming", "John Doe", 100};
- **B.** struct book b = {.name = "C Programming", .author = "John Doe", .price = 100};
- **C.** struct book b = {"C Programming", price=100};
- **D.** struct book b; b = {"C Programming", "John Doe", 100};

**Answer:** **D** (struct book b; b = {"C Programming", "John Doe", 100};)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0150`*

### 151. What is a nested structure in C programming?

- **A.** A structure that has no members
- **B.** A structure that is defined inside another structure
- **C.** A structure that has only one member
- **D.** A structure that has members of different data types

**Answer:** **B** (A structure that is defined inside another structure)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0151`*

### 152. In C programming, which keyword is used to define a structure?

- **A.** typedef
- **B.** define
- **C.** structdef
- **D.** struct

**Answer:** **D** (struct)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0152`*

### 153. Which of the following statements is true about passing a structure to a function in C programming?

- **A.** Structures cannot be passed to a function.
- **B.** Structures are passed by value to a function.
- **C.** Structures are passed by reference to a function.
- **D.** Structures are passed as arrays to a function.

**Answer:** **B** (Structures are passed by value to a function.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0153`*

### 154. Which of the following is not a valid way to declare a pointer to a structure in C programming?

- **A.** struct *book b;
- **B.** struct book *b;
- **C.** typedef struct book *bookptr;
- **D.** typedef struct book booktype;

**Answer:** **A** (struct *book b;)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0154`*

### 155. What is the keyword used to access the address of a structure variable in C programming?

- **A.** &
- **B.** *
- **C.** #
- **D.** $

**Answer:** **A** (&)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0155`*

### 156. What is the main difference between a structure and a union in C programming?

- **A.** A structure allows for multiple members to be accessed at once, while a union only allows for one member to be accessed at a time.
- **B.** A union allows for multiple members to be accessed at once, while a structure only allows for one member to be accessed at a time.
- **C.** There is no difference between a structure and a union in C programming.
- **D.** None of above

**Answer:** **A** (A structure allows for multiple members to be accessed at once, while a union only allows for one member to be accessed at a time.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0156`*

### 157. Which of the following is the correct way to access a structure member using a pointer to a structure?

- **A.** structure_pointer->member_name
- **B.** *structure_pointer.member_name
- **C.** structure_pointer.member_name
- **D.** None of the above

**Answer:** **A** (structure_pointer->member_name)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0157`*

### 158. What is the difference between passing a structure by value and passing a structure by pointer in C?

- **A.** When a structure is passed by value, any modifications made to it in the function are lost when the function returns. When a structure is passed by pointer, the modifications are retained.
- **B.** When a structure is passed by value, any modifications made to it in the function are retained when the function returns. When a structure is passed by pointer, the modifications are lost.
- **C.** There is no difference between passing a structure by value and passing a structure by pointer in C.
- **D.** None of the above

**Answer:** **A** (When a structure is passed by value, any modifications made to it in the function are lost when the function returns. When a structure is passed by pointer, the modifications are retained.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0158`*

### 159. In a structure, what is the default visibility of its members?

- **A.** Private
- **B.** Public
- **C.** Protected
- **D.** None of the above

**Answer:** **B** (Public)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0159`*

### 160. In a union, how much memory is allocated for the union itself?

- **A.** The size of the largest member
- **B.** The size of all members combined
- **C.** The size of the smallest member
- **D.** The size of the union is not allocated in memory

**Answer:** **A** (The size of the largest member)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0160`*

### 161. What is the main advantage of using a union over a structure?

- **A.** It uses less memory
- **B.** It is easier to declare and use
- **C.** It can hold more types of data
- **D.** It is faster to access its members

**Answer:** **A** (It uses less memory)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0161`*

### 162. In a union, can two or more members be accessed simultaneously?

- **A.** Yes, always
- **B.** Yes, but only if they are of the same type
- **C.** No, only one member can be accessed at a time
- **D.** Yes, but only if the member is a pointer

**Answer:** **C** (No, only one member can be accessed at a time)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0162`*

### 163. What is the purpose of declaring a bit field in a structure?

- **A.** To save memory
- **B.** To improve performance
- **C.** To store binary data
- **D.** To limit the number of possible values for a member

**Answer:** **A** (To save memory)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0163`*

### 164. Can a structure or union contain a member that is itself a structure or union?

- **A.** Yes, there is no restriction on the type of members
- **B.** No, structures and unions cannot contain other structures or unions
- **C.** Yes, but only if the member is declared as static
- **D.** None of above

**Answer:** **A** (Yes, there is no restriction on the type of members)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0164`*

### 165. How do you access a member of a structure or union using a pointer?

- **A.** -> operator
- **B.** . operator
- **C.** & operator
- **D.** * operator

**Answer:** **A** (-> operator)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0165`*

### 166. In a union, what is the value of a member that was not explicitly set?

- **A.** Zero
- **B.** Garbage value
- **C.** Undefined
- **D.** The value of the previous member

**Answer:** **B** (Garbage value)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0166`*

### 167. Which of the following statements is true about the size of a structure or union in C programming?

- **A.** The size of a structure or union is the sum of the sizes of its members
- **B.** The size of a structure or union is always a multiple of the size of its largest member
- **C.** The size of a structure or union depends on the alignment requirements of its members
- **D.** The size of a structure or union is always equal to the size of its largest member

**Answer:** **C** (The size of a structure or union depends on the alignment requirements of its members)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0167`*

### 168. What is the size of a structure in C programming?

- **A.** The size of a structure is equal to the sum of the sizes of its members.
- **B.** The size of a structure is equal to the size of its largest member.
- **C.** The size of a structure is equal to the size of its smallest member.
- **D.** None of above

**Answer:** **A** (The size of a structure is equal to the sum of the sizes of its members.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0168`*

### 169. How do you access a member of a structure in C programming?

- **A.** Using the dot (.) operator.
- **B.** Using the arrow (->) operator.
- **C.** Using the asterisk (*) operator.
- **D.** None of above

**Answer:** **A** (Using the dot (.) operator.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0169`*

### 170. Which of the following statements about unions is true in C programming?

- **A.** Unions can contain members of different types.
- **B.** Unions cannot contain members.
- **C.** Unions can only contain members of the same type.
- **D.** None of above

**Answer:** **A** (Unions can contain members of different types.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0170`*

### 171. What is the difference between a structure and a typedef struct in C programming?

- **A.** There is no difference.
- **B.** Typedef struct can only be used to define new data types.
- **C.** Typedef struct is a faster way to create a new structure type.
- **D.** None of above

**Answer:** **C** (Typedef struct is a faster way to create a new structure type.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0171`*

### 172. Can a structure contain a pointer to itself in C programming?

- **A.** Yes
- **B.** No
- **C.** It depends on the compiler used.
- **D.** It depends on Interpreter used.

**Answer:** **A** (Yes)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0172`*

### 173. Which of the following statements is true about the alignment of structure members in C programming?

- **A.** Members of a structure are always aligned to the nearest byte boundary.
- **B.** Members of a structure are aligned based on their size and type.
- **C.** Members of a structure are not aligned in C programming.
- **D.** None of above

**Answer:** **B** (Members of a structure are aligned based on their size and type.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0173`*

### 174. What is the purpose of a bit-field in a structure in C programming?

- **A.** To allow the structure to store more data than its size would normally allow.
- **B.** To create a member that is only one bit in size.
- **C.** To allow the structure to be accessed in a bit-wise manner.
- **D.** None of above

**Answer:** **B** (To create a member that is only one bit in size.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0174`*

### 175. Which of the following is an example of a valid structure declaration in C programming?

- **A.** struct person {char name[50]; int age;}
- **B.** struct person (char name[50]; int age;)
- **C.** person_struct {char name[50]; int age;}
- **D.** None of above

**Answer:** **A** (struct person {char name[50]; int age;})

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0175`*

### 176. What is the syntax for declaring an array of structures in C?

- **A.** struct array_name[size];
- **B.** array_name[size] struct;
- **C.** array_name[size] struct;
- **D.** struct[size] array_name;

**Answer:** **A** (struct array_name[size];)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0176`*

### 177. In C programming, how do you access a particular member of a structure within an array of structures?

- **A.** array_name[index].member_name
- **B.** member_name.array_name[index]
- **C.** struct.array_name[index].member_name
- **D.** member_name[index].array_name

**Answer:** **A** (array_name[index].member_name)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0177`*

### 178. What is the purpose of using an array of structures in C?

- **A.** To group similar data types together in a single entity.
- **B.** To group different data types together in a single entity.
- **C.** To make the code easier to read and maintain.
- **D.** To create a single variable that can hold multiple values.

**Answer:** **A** (To group similar data types together in a single entity.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0178`*

### 179. How do you initialize an array of structures in C?

- **A.** By setting each member of the array individually.
- **B.** By setting the values of the first member of the array, which automatically sets the values of the rest of the members.
- **C.** By using a loop to set the values of each member of the array.
- **D.** By using a pointer to set the values of each member of the array.

**Answer:** **A** (By setting each member of the array individually.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0179`*

### 180. What is the maximum number of dimensions that an array of structures can have in C?

- **A.** One
- **B.** Two
- **C.** Three
- **D.** There is no limit

**Answer:** **D** (There is no limit)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0180`*

### 181. What is the purpose of using a typedef with an array of structures in C?

- **A.** To make it easier to declare variables of that type.
- **B.** To make the code more readable.
- **C.** To make it easier to access the members of the array.
- **D.** To create a new data type.

**Answer:** **D** (To create a new data type.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0181`*

### 182. Which of the following is a valid way to access a member of a structure within an array of structures in C?

- **A.** array_name.member_name[index]
- **B.** array_name[index].member_name
- **C.** member_name.array_name[index]
- **D.** struct.array_name[index].member_name

**Answer:** **B** (array_name[index].member_name)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0182`*

### 183. How do you declare a pointer to an array of structures in C?

- **A.** struct *array_name[size];
- **B.** struct (*array_name)[size];
- **C.** struct *array_name[size];
- **D.** struct (*array_name)[size];

**Answer:** **D** (struct (*array_name)[size];)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0183`*

### 184. How do you dynamically allocate memory for an array of structures in C?

- **A.** By using the malloc() function.
- **B.** By using the calloc() function.
- **C.** By using the realloc() function.
- **D.** By using the free() function.

**Answer:** **A** (By using the malloc() function.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0184`*

### 185. How do you declare an array of structures in C?

- **A.** struct Array = {...}
- **B.** struct *Array = {...}
- **C.** struct Array[] = {...}
- **D.** struct Array {...}

**Answer:** **C** (struct Array[] = {...})

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0185`*

### 186. What is the correct syntax for accessing the member variable "age" of the first structure in an array of structures named "people"?

- **A.** people.age[0]
- **B.** people[0].age
- **C.** people.age->0
- **D.** age[0].people

**Answer:** **B** (people[0].age)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0186`*

### 187. What is the maximum number of elements that can be stored in an array of structures?

- **A.** There is no maximum number
- **B.** The maximum number is determined by the size of each element
- **C.** The maximum number is 1024
- **D.** The maximum number is determined by the amount of available memory

**Answer:** **D** (The maximum number is determined by the amount of available memory)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0187`*

### 188. Which of the following is a valid way to initialize an array of structures in C?

- **A.** struct person[] = {{1, "John"}, {2, "Jane"}}
- **B.** struct person[] = { 1, "John" , {2, "Jane"}, {3, "Bob"}}
- **C.** struct person = [1] = {1, "John"}, [2]= {2, "Jane"}
- **D.** All of the above

**Answer:** **A** (struct person[] = {{1, "John"}, {2, "Jane"}})

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0188`*

### 189. What is the size of the following structure? struct student { char name[50]; int age; float gpa; };

- **A.** 54 bytes
- **B.** 60 bytes
- **C.** 62 bytes
- **D.** 64 bytes

**Answer:** **B** (60 bytes)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0189`*

### 190. Which operator is used to access a member of a structure through a pointer to the structure?

- **A.** .
- **B.** ->
- **C.** *
- **D.** &

**Answer:** **B** (->)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0190`*

### 191. What is the correct syntax for declaring a pointer to a structure?

- **A.** struct *p;
- **B.** struct p;
- **C.** struct pointer;
- **D.** struct person *p;

**Answer:** **D** (struct person *p;)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0191`*

### 192. How can you access the last element in an array of structures with n elements?

- **A.** arr[n]
- **B.** arr[n-1]
- **C.** arr.last
- **D.** arr.end

**Answer:** **B** (arr[n-1])

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0192`*

### 193. Which of the following is an advantage of using an array of structures instead of multiple individual structures?

- **A.** Easier to manage
- **B.** Easier to pass to functions
- **C.** Requires less memory
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0193`*

### 194. What is the syntax for passing a structure to a function in C?

- **A.** function(struct s)
- **B.** function(struct *s)
- **C.** function(*s)
- **D.** function(&s)

**Answer:** **A** (function(struct s))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0194`*

### 195. How do you declare a function that takes a structure as an argument in C?

- **A.** void myFunction(struct myStruct);
- **B.** void myFunction(struct myStruct *);
- **C.** void myFunction(*myStruct);
- **D.** void myFunction(&myStruct);

**Answer:** **A** (void myFunction(struct myStruct);)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0195`*

### 196. Can you pass an array of structures to a function in C?

- **A.** No, C does not support passing arrays of structures to functions
- **B.** Yes, you can pass an array of structures to a function using a pointer
- **C.** Yes, you can pass an array of structures to a function by value
- **D.** Yes, you can pass an array of structures to a function using the & operator

**Answer:** **B** (Yes, you can pass an array of structures to a function using a pointer)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0196`*

### 197. How does passing a structure to a function by reference (i.e. using a pointer) differ from passing it by value?

- **A.** Passing by reference creates a copy of the structure, while passing by value does not
- **B.** Passing by reference allows the function to modify the original structure, while passing by value does not
- **C.** Passing by reference is slower than passing by value
- **D.** Passing by reference is not allowed in C

**Answer:** **B** (Passing by reference allows the function to modify the original structure, while passing by value does not)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0197`*

### 198. What is the advantage of passing a structure to a function by reference instead of by value?

- **A.** Passing by reference is faster
- **B.** Passing by reference allows the function to modify the original structure
- **C.** Passing by reference is easier to write
- **D.** Passing by reference requires less memory

**Answer:** **A** (Passing by reference is faster)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0198`*

### 199. How do you access a structure member inside a function that takes a pointer to the structure as an argument?

- **A.** s.member
- **B.** (*s).member
- **C.** &s->member
- **D.** s->member

**Answer:** **D** (s->member)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0199`*

### 200. What is the correct way to pass a structure to a function by reference?

- **A.** function(struct s)
- **B.** function(struct *s)
- **C.** function(&s)
- **D.** function(*s)

**Answer:** **C** (function(&s))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0200`*

### 201. Can a function return a structure in C?

- **A.** Yes, by using the & operator
- **B.** Yes, but it requires passing a pointer to the structure as an argument
- **C.** Yes, by returning a pointer to the structure
- **D.** No, C does not support returning structures from functions

**Answer:** **C** (Yes, by returning a pointer to the structure)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0201`*

### 202. How do you initialize a structure variable inside a function?

- **A.** struct s = {...}
- **B.** s = {...}
- **C.** Pass by value
- **D.** Pass by reference

**Answer:** **A** (struct s = {...})

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0202`*

### 203. What is the advantage of passing a structure by pointer to a function in C?

- **A.** It reduces the size of the structure
- **B.** It increases the speed of the program
- **C.** It allows the function to modify the original structure
- **D.** None of the above

**Answer:** **C** (It allows the function to modify the original structure)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0203`*

### 204. Which of the following is the correct syntax to pass a structure by value to a function in C?

- **A.** function_name(&structure_variable)
- **B.** function_name(*structure_variable)
- **C.** function_name(structure_variable)
- **D.** function_name(structure_pointer)

**Answer:** **C** (function_name(structure_variable))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0204`*

### 205. Which of the following is the correct syntax to pass a structure by reference to a function in C?

- **A.** function_name(&structure_variable)
- **B.** function_name(*structure_variable)
- **C.** function_name(structure_variable)
- **D.** function_name(structure_pointer)

**Answer:** **A** (function_name(&structure_variable))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0205`*

### 206. Which of the following is the correct syntax to pass a structure by pointer to a function in C?

- **A.** function_name(&structure_variable)
- **B.** function_name(structure_variable)
- **C.** function_name(structure_pointer)
- **D.** function_name(*structure_variable)

**Answer:** **C** (function_name(structure_pointer))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0206`*

### 207. What is a namespace in C++?

- **A.** It is a block of code that is used to group related variables and functions
- **B.** It is a feature that allows a class to inherit from multiple base classes
- **C.** It is a mechanism for managing the scope of identifiers in large programs
- **D.** It is a type of loop in C++

**Answer:** **C** (It is a mechanism for managing the scope of identifiers in large programs)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0207`*

### 208. Which keyword is used to define a namespace in C++?

- **A.** namespace
- **B.** define
- **C.** namespace scope
- **D.** using namespace

**Answer:** **A** (namespace)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0208`*

### 209. Which of the following statements is true regarding namespaces in C++?

- **A.** You can have multiple namespaces with the same name in the same program
- **B.** Namespaces can only contain function declarations
- **C.** You can define a namespace within a function
- **D.** The contents of a namespace can be accessed using the dot operator

**Answer:** **A** (You can have multiple namespaces with the same name in the same program)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0209`*

### 210. What is the purpose of using the using keyword with namespaces in C++?

- **A.** To create an alias for a namespace
- **B.** To bring all the members of a namespace into the current scope
- **C.** To hide certain members of a namespace
- **D.** To define a new namespace within an existing namespace

**Answer:** **B** (To bring all the members of a namespace into the current scope)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0210`*

### 211. What is the scope resolution operator in C++?

- **A.** :
- **B.** ::
- **C.** ->
- **D.** #

**Answer:** **B** (::)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0211`*

### 212. Which of the following is true regarding the scope resolution operator in C++?

- **A.** It is used to access the members of a namespace
- **B.** It is used to access the members of a class
- **C.** It is used to access the elements of an array
- **D.** It is used to access the elements of a linked list

**Answer:** **A** (It is used to access the members of a namespace)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0212`*

### 213. What is the purpose of the unnamed namespace in C++?

- **A.** To make a function or variable global
- **B.** To limit the visibility of a function or variable to a single source file
- **C.** To create a new namespace within an existing namespace
- **D.** To create a namespace with a name that cannot be accessed by the user

**Answer:** **B** (To limit the visibility of a function or variable to a single source file)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0213`*

### 214. Which of the following is a benefit of using namespaces in C++?

- **A.** They prevent naming conflicts between classes
- **B.** They allow you to define variables with the same name in different functions
- **C.** They improve the performance of the program
- **D.** They allow you to define variables with the same name in the same scope

**Answer:** **A** (They prevent naming conflicts between classes)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0214`*

### 215. Which of the following is a disadvantage of using namespaces in C++?

- **A.** They can make the code more difficult to read and understand
- **B.** They increase the size of the executable file
- **C.** They make it more difficult to reuse code in different projects
- **D.** They increase the likelihood of naming conflicts between classes

**Answer:** **A** (They can make the code more difficult to read and understand)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0215`*

### 216. Which of the following is true regarding the global namespace in C++?

- **A.** All variables and functions defined outside of a namespace belong to the global namespace
- **B.** The global namespace is automatically included in every program
- **C.** The global namespace can be used to define variables and functions that can be accessed from any part of the program
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0216`*

### 217. What is the purpose of using a namespace in C++?

- **A.** To avoid naming conflicts between variables and functions
- **B.** To allocate memory dynamically
- **C.** To overload operators for a class
- **D.** To declare a global variable

**Answer:** **A** (To avoid naming conflicts between variables and functions)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0217`*

### 218. What is the default namespace in C++?

- **A.** std
- **B.** default
- **C.** main
- **D.** none of the above

**Answer:** **A** (std)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0218`*

### 219. Can a namespace be defined across multiple files in C++?

- **A.** Yes, by using the using directive
- **B.** Yes, by using the namespace keyword
- **C.** No, a namespace must be defined in a single file
- **D.** No, a namespace can only be defined within a function

**Answer:** **B** (Yes, by using the namespace keyword)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0219`*

### 220. Which of the following is a valid way to alias a namespace in C++?

- **A.** namespace A::B
- **B.** using A::B
- **C.** namespace B = A
- **D.** using namespace A::B

**Answer:** **C** (namespace B = A)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0220`*

### 221. Which of the following is an advantage of using namespaces in C++?

- **A.** They allow for faster program execution
- **B.** They make it easier to reuse code
- **C.** They help to reduce the size of the program
- **D.** They prevent type conversion errors

**Answer:** **B** (They make it easier to reuse code)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0221`*

### 222. Which of the following is true regarding the scope of a namespace in C++?

- **A.** A namespace can be used anywhere in the program
- **B.** A namespace can only be used within the file it is defined in
- **C.** A namespace can only be used within the class it is defined in
- **D.** A namespace can only be used within the function it is defined in

**Answer:** **A** (A namespace can be used anywhere in the program)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0222`*

### 223. Which of the following statements is true about function overloading in C++?

- **A.** Only the function name should be the same for overloaded functions
- **B.** Overloaded functions can differ in the number of parameters
- **C.** Overloaded functions cannot have the same return type
- **D.** All of the above

**Answer:** **B** (Overloaded functions can differ in the number of parameters)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0223`*

### 224. Which operator cannot be overloaded in C++?

- **A.** && and ||
- **B.** :: and ->
- **C.** + and -
- **D.** All of the above

**Answer:** **B** (:: and ->)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0224`*

### 225. Which of the following is not a valid way of differentiating between overloaded functions?

- **A.** Number of parameters
- **B.** Order of parameters
- **C.** Return type
- **D.** None of the above

**Answer:** **C** (Return type)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0225`*

### 226. Which of the following statements is true about function overloading in C++? (Repeated concept)

- **A.** Overloaded functions must have the same access level
- **B.** Access levels do not affect function overloading
- **C.** Overloaded functions must have different access levels
- **D.** None of the above

**Answer:** **B** (Access levels do not affect function overloading)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0226`*

### 227. What is the benefit of function overloading in C++?

- **A.** It reduces the number of functions in a program
- **B.** It makes the code easier to read and understand
- **C.** It allows the same function name to be used for different operations
- **D.** All of the above

**Answer:** **C** (It allows the same function name to be used for different operations)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0227`*

### 228. Which of the following is true about function overloading? (Repeated concept)

- **A.** Overloaded functions can have different names
- **B.** Overloaded functions can have the same number and types of parameters
- **C.** Overloaded functions must have the same return type
- **D.** None of the above

**Answer:** **D** (None of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0228`*

### 229. Which of the following is an example of function overloading in C++?

- **A.** int add(int a, int b)
- **B.** float add(float a, float b)
- **C.** void add(int a, int b)
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0229`*

### 230. What is function overloading in C++?

- **A.** Defining a function with the same name and same parameters as an existing function
- **B.** Defining a function with the same name but different parameters as an existing function
- **C.** Defining a function with a different name but the same parameters as an existing function
- **D.** Defining a function with a different name and different parameters as an existing function

**Answer:** **B** (Defining a function with the same name but different parameters as an existing function)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0230`*

### 231. Which of the following is not a valid way to overload a function in C++?

- **A.** Changing the number of parameters in the function
- **B.** Changing the return type of the function
- **C.** Changing the order of the parameters in the function
- **D.** Changing the type of the parameters in the function

**Answer:** **B** (Changing the return type of the function)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0231`*

### 232. What is the purpose of function overloading in C++?

- **A.** To create new functions with different names
- **B.** To create functions that have different return types
- **C.** To allow functions to work with different types of data
- **D.** To allow functions to be used with different sets of parameters

**Answer:** **D** (To allow functions to be used with different sets of parameters)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0232`*

### 233. Which of the following is an example of function overloading in C++? (Repeated concept)

- **A.** int add(int x, int y)
- **B.** float add(float x, float y)
- **C.** char add(char x, char y)
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0233`*

### 234. Can two functions in C++ have the same name and the same set of parameters?

- **A.** Yes, as long as they have different return types
- **B.** Yes, as long as they are declared in different namespaces
- **C.** No, it is not allowed in C++
- **D.** Yes, as long as they are declared in different classes

**Answer:** **C** (No, it is not allowed in C++)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0234`*

### 235. What is the benefit of using function overloading in C++?

- **A.** It allows you to create functions with different names
- **B.** It allows you to create functions with different return types
- **C.** It allows you to write more efficient code
- **D.** It allows you to create more versatile functions

**Answer:** **D** (It allows you to create more versatile functions)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0235`*

### 236. Which of the following operators can be overloaded in C++?

- **A.** +
- **B.** =
- **C.** []
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0236`*

### 237. Can you overload a member function in C++?

- **A.** Yes, you can overload both member and non-member functions in C++
- **B.** No, member functions cannot be overloaded in C++
- **C.** Yes, but only if the functions have different return types
- **D.** Yes, but only if the functions have different parameters

**Answer:** **A** (Yes, you can overload both member and non-member functions in C++)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0237`*

### 238. Which of the following is an example of function overloading?

- **A.** int add(int x, int y) { return x + y; } int add(int x, int y, int z) { return x+y+z;}
- **B.** int add(int x, int y) { return x + y; } float add(int x, int y) { return x + y;}
- **C.** int add(int x, int y) { return x + y; } int subtract(int x, int y) { return x - y; }
- **D.** All of the above

**Answer:** **A** (int add(int x, int y) { return x + y; } int add(int x, int y, int z) { return x+y+z;})

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0238`*

### 239. What is an inline function in C++?

- **A.** A function that takes an argument of type inline
- **B.** A function that is defined with the inline keyword
- **C.** A function that is executed sequentially
- **D.** A function that is expanded inline by the compiler

**Answer:** **B** (A function that is defined with the inline keyword)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0239`*

### 240. What is the advantage of using an inline function?

- **A.** It reduces the size of the program
- **B.** It reduces the function call overhead
- **C.** It increases the performance of the program
- **D.** It allows for recursion

**Answer:** **B** (It reduces the function call overhead)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0240`*

### 241. Which keyword is used to declare an inline function in C++?

- **A.** function
- **B.** inline
- **C.** def
- **D.** define

**Answer:** **B** (inline)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0241`*

### 242. Can a function that returns void be inline in C++?

- **A.** Yes, any function can be declared inline
- **B.** No, only functions that return a value can be inline
- **C.** It depends on the implementation
- **D.** None of the above

**Answer:** **A** (Yes, any function can be declared inline)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0242`*

### 243. Which of the following statements is true about inline functions in C++?

- **A.** Inline functions cannot be recursive
- **B.** Inline functions cannot contain loops
- **C.** Inline functions cannot be overloaded
- **D.** Inline functions cannot have default arguments

**Answer:** **A** (Inline functions cannot be recursive)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0243`*

### 244. How does the compiler treat inline functions in C++?

- **A.** It generates a separate function call for each call to the inline function
- **B.** It replaces the function call with the actual function code at the point of the call
- **C.** It generates an error if the function is not defined inline
- **D.** It generates a jump instruction to the function code at the point of the call

**Answer:** **B** (It replaces the function call with the actual function code at the point of the call)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0244`*

### 245. Can a function that is defined in a separate source file be inline in C++?

- **A.** Yes, as long as the function is declared inline in the header file
- **B.** No, inline functions must be defined in the same source file as the caller
- **C.** It depends on the implementation of the compiler
- **D.** None of the above

**Answer:** **B** (No, inline functions must be defined in the same source file as the caller)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0245`*

### 246. Which of the following is an example of an inline function in C++?

- **A.** int add(int a, int b) { return a + b; }
- **B.** void print_hello() { std::cout << "Hello, world!" << std::endl; }
- **C.** double square(double x) {return x*x;}
- **D.** class Rectangle { public: inline int area() { return width * height; } };

**Answer:** **D** (class Rectangle { public: inline int area() { return width * height; } };)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0246`*

### 247. Which of the following is a disadvantage of using inline functions in C++?

- **A.** It can increase the size of the program
- **B.** It can decrease the performance of the program
- **C.** It can lead to code bloat
- **D.** It can lead to name collisions

**Answer:** **A** (It can increase the size of the program)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0247`*

### 248. Which of the following is a good candidate for an inline function in C++?

- **A.** A function that performs complex calculations
- **B.** A function that is called frequently and has a short body
- **C.** A function that takes a long time to execute
- **D.** A function that is rarely called and has a long body

**Answer:** **B** (A function that is called frequently and has a short body)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0248`*

### 249. What is an inline function in C++? (Repeated concept)

- **A.** A function defined with the "inline" keyword, which is a suggestion to the compiler to perform inline expansion of the function
- **B.** A function defined with the "inline" keyword, which is a requirement for the compiler to perform inline expansion of the function
- **C.** A function that is always expanded inline by the compiler, regardless of how it is defined
- **D.** A function that is never expanded inline by the compiler, regardless of how it is defined

**Answer:** **A** (A function defined with the "inline" keyword, which is a suggestion to the compiler to perform inline expansion of the function)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0249`*

### 250. What is the advantage of using inline functions in C++? (Repeated concept)

- **A.** They are faster than regular functions
- **B.** They reduce the executable size of a program
- **C.** They can be used to define function templates
- **D.** They make it easier to overload functions

**Answer:** **A** (They are faster than regular functions)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0250`*

### 251. When should you use an inline function in C++?

- **A.** When the function is small and simple
- **B.** When the function is called frequently
- **C.** When the function has a lot of parameters
- **D.** When the function is large and complex

**Answer:** **A** (When the function is small and simple)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0251`*

### 252. Can a virtual function be inline in C++?

- **A.** When the function is used in only one place in the program
- **B.** No, virtual functions cannot be inline in C++
- **C.** Yes, as long as it is defined with the "inline" keyword only
- **D.** It depends on the compiler

**Answer:** **B** (No, virtual functions cannot be inline in C++)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0252`*

### 253. What is the syntax for defining an inline function in C++?

- **A.** inline int function_name(int param1, int param2) {}
- **B.** void inline function_name(int param1, int param2) {}
- **C.** int inline function_name(int param1, int param2) {}
- **D.** inline function_name(int param1, int param2) {}

**Answer:** **A** (inline int function_name(int param1, int param2) {})

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0253`*

### 254. Can a member function of a class be inline in C++?

- **A.** Yes, as long as it is defined with the "inline" keyword
- **B.** No, member functions cannot be inline in C++
- **C.** Yes, as long as it is defined with the "inline" keyword and the function body is defined inside the class definition
- **D.** It depends on the implementation

**Answer:** **C** (Yes, as long as it is defined with the "inline" keyword and the function body is defined inside the class definition)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0254`*

### 255. What is the purpose of the "inline" keyword in C++?

- **A.** To indicate that a function is a friend of a class
- **B.** To require the compiler to perform inline expansion of a function
- **C.** To suggest to the compiler to perform inline expansion of a function
- **D.** To indicate that a function is a virtual function

**Answer:** **C** (To suggest to the compiler to perform inline expansion of a function)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0255`*

### 256. Which of the following is a disadvantage of using inline functions in C++? (Repeated concept)

- **A.** They can increase the size of the executable code
- **B.** They can slow down the program execution
- **C.** They can make debugging more difficult
- **D.** There are no disadvantages to using inline functions

**Answer:** **A** (They can increase the size of the executable code)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0256`*

### 257. Can a function defined in a header file be inline in C++?

- **A.** Yes, as long as it is defined with the "inline" keyword
- **B.** No, functions defined in header files cannot be inline in C++
- **C.** Yes, as long as it is defined with the "inline" keyword and the function body is defined inside the header file
- **D.** It depends on the compiler

**Answer:** **C** (Yes, as long as it is defined with the "inline" keyword and the function body is defined inside the header file)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0257`*

### 258. What is a default argument in C++?

- **A.** An argument that is automatically assigned the value 0
- **B.** An argument that is assigned the value of the previous argument
- **C.** An argument that is assigned a value if no other value is provided
- **D.** An argument that is assigned a random value

**Answer:** **C** (An argument that is assigned a value if no other value is provided)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0258`*

### 259. Which of the following is true about default arguments?

- **A.** They must be specified in the function declaration and definition
- **B.** They can only be of basic data types such as int and float
- **C.** They must always come at the beginning of the argument list
- **D.** They cannot be of array types

**Answer:** **A** (They must be specified in the function declaration and definition)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0259`*

### 260. Which of the following is an example of a function that uses a default argument?

- **A.** int add(int x, int y)
- **B.** float divide(float a, float b, float c = 1.0)
- **C.** void print()
- **D.** char getChar(char c = 'a')

**Answer:** **B** (float divide(float a, float b, float c = 1.0))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0260`*

### 261. What is the order in which arguments are passed to a function?

- **A.** Regular arguments first, followed by default arguments
- **B.** Default arguments first, followed by regular arguments
- **C.** Random order
- **D.** None of the above

**Answer:** **A** (Regular arguments first, followed by default arguments)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0261`*

### 262. Which of the following is true about default arguments in relation to function overloading?

- **A.** Default arguments are not allowed in function overloading
- **B.** Default arguments must be the same for all functions in an overload set
- **C.** Default arguments are allowed, but only for one function in an overload set
- **D.** Default arguments must be different for all functions in an overload set

**Answer:** **C** (Default arguments are allowed, but only for one function in an overload set)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0262`*

### 263. What is the benefit of using default arguments?

- **A.** It makes the code more efficient
- **B.** It allows for fewer function overloads
- **C.** It improves code readability
- **D.** It allows for more complex programs

**Answer:** **B** (It allows for fewer function overloads)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0263`*

### 264. What happens if a default argument is specified in both the function declaration and definition?

- **A.** The code will not compile
- **B.** The argument specified in the definition will be used
- **C.** The argument specified in the declaration will be used
- **D.** The default argument will be ignored

**Answer:** **A** (The code will not compile)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0264`*

### 265. Which of the following is true about default arguments and templates?

- **A.** Default arguments are not allowed in templates
- **B.** Default arguments can be used in templates, but only for one parameter
- **C.** Default arguments can be used in templates for any number of parameters
- **D.** Default arguments in templates must be the same for all instantiations

**Answer:** **C** (Default arguments can be used in templates for any number of parameters)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0265`*

### 266. What are default arguments in C++? (Repeated concept)

- **A.** Arguments that are automatically initialized with a default value.
- **B.** Arguments that are passed by value.
- **C.** Arguments that are passed by reference.
- **D.** Arguments that are passed by pointer.

**Answer:** **A** (Arguments that are automatically initialized with a default value.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0266`*

### 267. Where should default arguments be specified in a function declaration?

- **A.** Before the function name.
- **B.** After the function name.
- **C.** Before the return type.
- **D.** After the return type.

**Answer:** **B** (After the function name.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0267`*

### 268. What is the purpose of default arguments? (Repeated concept)

- **A.** To make functions more efficient.
- **B.** To make it easier to pass arguments to a function.
- **C.** To allow a function to be overloaded.
- **D.** To provide a default value for a parameter if one is not specified.

**Answer:** **D** (To provide a default value for a parameter if one is not specified.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0268`*

### 269. When are default arguments evaluated?

- **A.** At runtime.
- **B.** At compile time.
- **C.** At link time.
- **D.** At load time.

**Answer:** **A** (At runtime.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0269`*

### 270. What happens if a default argument is specified in both the function declaration and the function definition? (Repeated concept)

- **A.** The program will not compile.
- **B.** The default argument specified in the function definition will be used.
- **C.** The default argument specified in the function declaration will be used.
- **D.** Both default arguments will be used.

**Answer:** **A** (The program will not compile.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0270`*

### 271. What is the syntax for specifying a default argument?

- **A.** argumentType argumentName = defaultValue
- **B.** argumentType defaultValue argumentName
- **C.** defaultValue argumentType argumentName
- **D.** argumentName = defaultValue

**Answer:** **A** (argumentType argumentName = defaultValue)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0271`*

### 272. Which of the following is true about classes in C++?

- **A.** A class is a blueprint for objects
- **B.** A class is an object
- **C.** A class is a function
- **D.** A class is a data type

**Answer:** **A** (A class is a blueprint for objects)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0272`*

### 273. Which of the following keywords is used to create an object of a class?

- **A.** new
- **B.** this
- **C.** object
- **D.** none of the above

**Answer:** **A** (new)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0273`*

### 274. Which of the following access specifiers is used to make class members accessible only within the same class?

- **A.** public
- **B.** private
- **C.** protected
- **D.** none of the above

**Answer:** **B** (private)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0274`*

### 275. Which of the following is a constructor?

- **A.** A function that is used to create an object of a class
- **B.** A function that is used to destroy an object of a class
- **C.** A function that is used to allocate memory for an object of a class
- **D.** A function that is used to deallocate memory for an object of a class

**Answer:** **A** (A function that is used to create an object of a class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0275`*

### 276. What is encapsulation in C++?

- **A.** Combining data members and member functions in a single unit
- **B.** Making class members accessible only within the same class
- **C.** Creating objects of a class
- **D.** None of the above

**Answer:** **A** (Combining data members and member functions in a single unit)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0276`*

### 277. What is a class in C++?

- **A.** A user-defined data type
- **B.** A built-in data type
- **C.** A function
- **D.** A pointer to a variable

**Answer:** **A** (A user-defined data type)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0277`*

### 278. Which of the following is true about a static member of a class?

- **A.** It is shared by all objects of the class
- **B.** It is specific to each object of the class
- **C.** It can be accessed using the object of the class
- **D.** It cannot be accessed using the object of the class

**Answer:** **A** (It is shared by all objects of the class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0278`*

### 279. Which of the following is used to create a copy of an object in C++?

- **A.** Object cloning
- **B.** Object duplication
- **C.** Object copying
- **D.** Object creation

**Answer:** **C** (Object copying)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0279`*

### 280. Which of the following is used to initialize the data members of an object of a class?

- **A.** Constructors
- **B.** Destructors
- **C.** assignment operators
- **D.** Copy constructors

**Answer:** **A** (Constructors)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0280`*

### 281. Which of the following is true about friend functions in C++?

- **A.** Friend functions are class members
- **B.** Friend functions can access private and protected members of a class
- **C.** Friend functions can be called using an object of the class
- **D.** Friend functions cannot be defined outside the class

**Answer:** **B** (Friend functions can access private and protected members of a class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0281`*

### 282. What is an object in C++?

- **A.** An instance of a class
- **B.** A type of data
- **C.** A function
- **D.** A pointer to a variable

**Answer:** **A** (An instance of a class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0282`*

### 283. Which of the following access specifiers in C++ allows the member to be accessed by any function or class in the program?

- **A.** Private
- **B.** Protected
- **C.** Public
- **D.** Friend

**Answer:** **C** (Public)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0283`*

### 284. Which access specifier in C++ allows a member function or variable to be accessed only by the same class and its friends?

- **A.** Private
- **B.** Public
- **C.** Protected
- **D.** Friend

**Answer:** **A** (Private)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0284`*

### 285. Which access specifier in C++ allows a member function or variable to be accessed by the same class, its derived classes, and its friends?

- **A.** Private
- **B.** Public
- **C.** Protected
- **D.** Friend

**Answer:** **C** (Protected)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0285`*

### 286. Which of the following is true about access specifiers in C++?

- **A.** They determine the visibility of a member outside of the class.
- **B.** They determine the data type of a member.
- **C.** They determine the scope of a member within the class.
- **D.** They determine the storage location of a member.

**Answer:** **A** (They determine the visibility of a member outside of the class.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0286`*

### 287. Which of the following access specifiers is used to hide the implementation details of a class from the user?

- **A.** Private
- **B.** Public
- **C.** Protected
- **D.** Friend

**Answer:** **A** (Private)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0287`*

### 288. Which access specifier in C++ allows a member function or variable to be accessed by any class or function that is declared as a friend of the class?

- **A.** Private
- **B.** Public
- **C.** Protected
- **D.** Friend

**Answer:** **D** (Friend)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0288`*

### 289. Which access specifier in C++ allows a member function or variable to be accessed by any function or class within the same namespace?

- **A.** Private
- **B.** Public
- **C.** Protected
- **D.** Friend

**Answer:** **B** (Public)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0289`*

### 290. Which of the following access specifiers in C++ is used to prevent a member from being accessed outside of the class definition?

- **A.** public
- **B.** private
- **C.** protected
- **D.** friend

**Answer:** **B** (private)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0290`*

### 291. Which access specifier allows access to a class member only within the class definition?

- **A.** public
- **B.** private
- **C.** protected
- **D.** friend

**Answer:** **B** (private)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0291`*

### 292. Which access specifier allows access to a class member from any function outside the class definition?

- **A.** public
- **B.** private
- **C.** protected
- **D.** friend

**Answer:** **A** (public)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0292`*

### 293. Which access specifier allows a derived class to access the protected members of its base class?

- **A.** public
- **B.** private
- **C.** protected
- **D.** friend

**Answer:** **C** (protected)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0293`*

### 294. Which access specifier allows access to a class member from a derived class?

- **A.** public
- **B.** private
- **C.** protected
- **D.** friend

**Answer:** **C** (protected)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0294`*

### 295. Which access specifier allows a member function to access all members of a class?

- **A.** public
- **B.** private
- **C.** protected
- **D.** friend

**Answer:** **B** (private)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0295`*

### 296. What is the default access specifier for a class in C++?

- **A.** public
- **B.** private
- **C.** protected
- **D.** friend

**Answer:** **B** (private)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0296`*

### 297. Which access specifier allows a friend function to access all members of a class?

- **A.** public
- **B.** private
- **C.** protected
- **D.** friend

**Answer:** **D** (friend)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0297`*

### 298. Which access specifier allows access to a class member from any class?

- **A.** public
- **B.** private
- **C.** protected
- **D.** friend

**Answer:** **A** (public)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0298`*

### 299. Which access specifier should be used for class members that need to be accessed by functions outside the class definition?

- **A.** public
- **B.** private
- **C.** protected
- **D.** friend

**Answer:** **A** (public)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0299`*

### 300. Which access specifier should be used for class members that should only be accessed within the class definition?

- **A.** public
- **B.** private
- **C.** protected
- **D.** friend

**Answer:** **B** (private)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0300`*

### 301. What is the dot operator used for in C++?

- **A.** To declare objects
- **B.** To access a member of an object
- **C.** To access a function of a class
- **D.** To access a class variable

**Answer:** **B** (To access a member of an object)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0301`*

### 302. Which of the following is an example of an object?

- **A.** int x;
- **B.** string s;
- **C.** MyClass obj;
- **D.** double y;

**Answer:** **C** (MyClass obj;)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0302`*

### 303. Which of the following operators is used to access a member of an object?

- **A.** .
- **B.** ->
- **C.** ::
- **D.** :

**Answer:** **A** (.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0303`*

### 304. Which of the following is used to initialize an object?

- **A.** The constructor
- **B.** The destructor
- **C.** The copy constructor
- **D.** The assignment operator

**Answer:** **A** (The constructor)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0304`*

### 305. Which of the following access specifiers allows a member to be accessed from any function?

- **A.** Public
- **B.** Private
- **C.** Protected
- **D.** Friend

**Answer:** **A** (Public)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0305`*

### 306. What is the keyword used to declare a class in C++?

- **A.** class
- **B.** object
- **C.** struct
- **D.** member

**Answer:** **A** (class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0306`*

### 307. Which of the following is used to destroy an object?

- **A.** The constructor
- **B.** The destructor
- **C.** The copy constructor
- **D.** The assignment operator

**Answer:** **B** (The destructor)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0307`*

### 308. Which of the following is true about an object in C++?

- **A.** It is an instance of a class
- **B.** It cannot be passed as a parameter to a function
- **C.** It does not have any data members or member functions
- **D.** It can be created without a class definition

**Answer:** **A** (It is an instance of a class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0308`*

### 309. Which of the following operators can be overloaded to provide custom member access behavior?

- **A.** .
- **B.** ->
- **C.** ::
- **D.** :

**Answer:** **B** (->)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0309`*

### 310. What is the difference between the dot operator (.) and the arrow operator (->) in C++?

- **A.** The dot operator is used with pointers, while the arrow operator is used with objects.
- **B.** The dot operator is used to access static members, while the arrow operator is used to access non-static members.
- **C.** The dot operator is used to access non-static members, while the arrow operator is used with pointers to access non-static members.
- **D.** The dot operator is used to access public members, while the arrow operator is used to access private members.

**Answer:** **C** (The dot operator is used to access non-static members, while the arrow operator is used with pointers to access non-static members.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0310`*

### 311. Which operator is used to access the members of an object in C++?

- **A.** .
- **B.** &
- **C.** ->
- **D.** ::

**Answer:** **A** (.)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0311`*

### 312. Which keyword is used to define a member function outside the class definition in C++?

- **A.** here
- **B.** that
- **C.** this
- **D.** none of the above

**Answer:** **D** (none of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0312`*

### 313. Which of the following is true about object-oriented programming in C++?

- **A.** It is a procedural programming language
- **B.** Objects encapsulate data and behavior
- **C.** It supports only single inheritance
- **D.** All of the above

**Answer:** **B** (Objects encapsulate data and behavior)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0313`*

### 314. Which of the following is true about a member function in C++?

- **A.** It can be defined inside or outside the class definition
- **B.** It can only be defined inside the class definition
- **C.** It can only be defined outside the class definition
- **D.** None of the above

**Answer:** **A** (It can be defined inside or outside the class definition)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0314`*

### 315. Which keyword is used to access the data members of an object inside a member function in C++?

- **A.** private
- **B.** public
- **C.** protected
- **D.** this

**Answer:** **D** (this)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0315`*

### 316. Which of the following is true about object creation in C++?

- **A.** It is done using the new operator
- **B.** It is done using the malloc() function
- **C.** It is done using the class constructor
- **D.** None of the above

**Answer:** **C** (It is done using the class constructor)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0316`*

### 317. Which of the following is true about constructors in C++?

- **A.** They are used to allocate memory for objects
- **B.** They are used to initialize the data members of an object
- **C.** They are used to deallocate memory for objects
- **D.** None of the above

**Answer:** **B** (They are used to initialize the data members of an object)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0317`*

### 318. Which of the following is true about destructors in C++?

- **A.** They are used to allocate memory for objects
- **B.** They are used to initialize the data members of an object
- **C.** They are used to deallocate memory for objects
- **D.** None of the above

**Answer:** **C** (They are used to deallocate memory for objects)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0318`*

### 319. Which of the following is true about static member functions in C++?

- **A.** They can access only static data members of a class
- **B.** They can access only non-static data members of a class
- **C.** They can access both static and non-static data members of a class
- **D.** None of the above

**Answer:** **A** (They can access only static data members of a class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0319`*

### 320. What is a member function in C++?

- **A.** A function that can only be used outside of a class
- **B.** A function that belongs to a class
- **C.** A function that can only be used inside of a class
- **D.** A function that belongs to the global namespace

**Answer:** **B** (A function that belongs to a class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0320`*

### 321. How are member functions defined in C++?

- **A.** Inside the class definition
- **B.** Outside the class definition
- **C.** Both A and B
- **D.** Neither A nor B

**Answer:** **C** (Both A and B)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0321`*

### 322. Which of the following is a valid syntax for defining a member function outside of a class in C++?

- **A.** void MyClass::myFunction() {}
- **B.** MyClass: void myFunction() {}
- **C.** void myFunction() ::MyClass {}
- **D.** None of the above

**Answer:** **A** (void MyClass::myFunction() {})

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0322`*

### 323. Which of the following is true about member functions in C++?

- **A.** They have access to the private data members of a class
- **B.** They can only access public data members of a class
- **C.** They cannot access any data members of a class
- **D.** None of the above

**Answer:** **A** (They have access to the private data members of a class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0323`*

### 324. What is the implicit parameter in a member function in C++?

- **A.** A pointer to the object that called the function
- **B.** A pointer to the object that contains the function
- **C.** A pointer to the object that was passed as an argument to the function
- **D.** None of the above

**Answer:** **A** (A pointer to the object that called the function)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0324`*

### 325. Which keyword is used to access the implicit parameter in a member function in C++?

- **A.** this
- **B.** that
- **C.** here
- **D.** none of the above

**Answer:** **A** (this)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0325`*

### 326. Which of the following is true about the this pointer in C++?

- **A.** It is a constant pointer
- **B.** It points to the object that called the member function
- **C.** It is an integer value that represents the memory address of the object
- **D.** None of the above

**Answer:** **B** (It points to the object that called the member function)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0326`*

### 327. Which of the following is true about inline member functions in C++?

- **A.** They are defined outside the class definition
- **B.** They are always faster than non-inline member functions
- **C.** They are used for small functions that are called frequently
- **D.** None of the above

**Answer:** **C** (They are used for small functions that are called frequently)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0327`*

### 328. Which of the following is true about const member functions in C++?

- **A.** They cannot modify the data members of a class
- **B.** They are declared using the const keyword after the parameter list
- **C.** They can only be used inside the class definition
- **D.** None of the above

**Answer:** **A** (They cannot modify the data members of a class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0328`*

### 329. What is a member function in C++? (Repeated Question)

- **A.** A function that is defined inside a class definition
- **B.** A function that is defined outside a class definition
- **C.** A function that is not related to any class
- **D.** None of the above

**Answer:** **A** (A function that is defined inside a class definition)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0329`*

### 330. How is a member function defined inside a class definition in C++?

- **A.** using the :: operator
- **B.** using the -> operator
- **C.** using the . operator
- **D.** using the function name and parameter list

**Answer:** **D** (using the function name and parameter list)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0330`*

### 331. What is the purpose of the "this" pointer in C++?

- **A.** It points to the object on which the member function is called
- **B.** It points to the class definition
- **C.** It points to the current function
- **D.** None of the above

**Answer:** **A** (It points to the object on which the member function is called)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0331`*

### 332. How is a member function defined outside a class definition in C++?

- **A.** using the function name and parameter list
- **B.** using the scope resolution operator and the class name
- **C.** using the class name and parameter list
- **D.** None of the above

**Answer:** **B** (using the scope resolution operator and the class name)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0332`*

### 333. What is the syntax for calling a member function of an object in C++?

- **A.** object.member_function()
- **B.** object->member_function()
- **C.** both A and B
- **D.** None of the above

**Answer:** **C** (both A and B)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0333`*

### 334. What is the default access specifier for a member function in C++?

- **A.** public
- **B.** private
- **C.** protected
- **D.** None of the above

**Answer:** **B** (private)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0334`*

### 335. Can a member function be overloaded in C++?

- **A.** Yes
- **B.** No
- **C.** It depends on the access specifier
- **D.** None of the above

**Answer:** **A** (Yes)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0335`*

### 336. Can a member function be declared inside a class definition and defined outside the class definition in C++?

- **A.** Yes
- **B.** No
- **C.** It depends on the access specifier
- **D.** None of the above

**Answer:** **A** (Yes)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0336`*

### 337. Can a member function access the private data members of a class in C++?

- **A.** Yes
- **B.** No
- **C.** depends on the access specifier
- **D.** None of the above

**Answer:** **A** (Yes)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0337`*

### 338. What is the purpose of the const keyword in a member function declaration in C++?

- **A.** It indicates that the function is a constructor
- **B.** It indicates that the function is a destructor
- **C.** It indicates that the function does not modify the object on which it is called
- **D.** None of the above

**Answer:** **C** (It indicates that the function does not modify the object on which it is called)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0338`*

### 339. What is a constructor in C++?

- **A.** A function that is used to allocate memory for an object
- **B.** A function that is used to initialize the data members of an object
- **C.** A function that is used to deallocate memory for an object
- **D.** None of the above

**Answer:** **B** (A function that is used to initialize the data members of an object)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0339`*

### 340. What is the name of the constructor function in C++?

- **A.** init()
- **B.** constructor()
- **C.** the same as the class name
- **D.** None of the above

**Answer:** **C** (the same as the class name)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0340`*

### 341. How many constructors can a class have in C++?

- **A.** Only one
- **B.** More than one
- **C.** It depends on the size of the class
- **D.** None of the above

**Answer:** **B** (More than one)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0341`*

### 342. Which type of constructor is called automatically when an object is created in C++?

- **A.** Copy constructor
- **B.** Parameterized constructor
- **C.** Default constructor
- **D.** None of the above

**Answer:** **C** (Default constructor)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0342`*

### 343. What is the purpose of the copy constructor in C++?

- **A.** It is used to create a copy of an existing object
- **B.** It is used to allocate memory for an object
- **C.** It is used to delete an existing object
- **D.** None of the above

**Answer:** **A** (It is used to create a copy of an existing object)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0343`*

### 344. Can a constructor be declared as private in C++?

- **A.** Yes
- **B.** No
- **C.** It depends on the type of constructor
- **D.** None of the above

**Answer:** **A** (Yes)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0344`*

### 345. Which of the following is true about the default constructor in C++?

- **A.** It takes no arguments
- **B.** It has an empty body
- **C.** It is provided by the compiler if no other constructor is defined
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0345`*

### 346. Which of the following is true about the parameterized constructor in C++?

- **A.** It takes no arguments
- **B.** It has an empty body
- **C.** It takes one or more arguments
- **D.** None of the above

**Answer:** **C** (It takes one or more arguments)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0346`*

### 347. What is the syntax for calling a constructor in C++?

- **A.** class_name.constructor_name()
- **B.** class_name::constructor_name()
- **C.** class_name object_name(argument_list)
- **D.** None of the above

**Answer:** **C** (class_name object_name(argument_list))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0347`*

### 348. Which of the following is true about the destructor in C++?

- **A.** It is used to allocate memory for an object
- **B.** It is used to deallocate memory for an object
- **C.** It is used to initialize the data members of an object
- **D.** None of the above

**Answer:** **B** (It is used to deallocate memory for an object)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0348`*

### 349. What is the this pointer in C++?

- **A.** A pointer to the current object
- **B.** A pointer to the current function
- **C.** A pointer to the current class
- **D.** None of the above

**Answer:** **A** (A pointer to the current object)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0349`*

### 350. What is the syntax for using the this pointer in C++?

- **A.** this->data_member;
- **B.** (*this).data_member
- **C.** Both A and B
- **D.** None of the above

**Answer:** **C** (Both A and B)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0350`*

### 351. Can the this pointer be modified in C++?

- **A.** Yes, it can be modified like any other pointer
- **B.** No, it is a constant pointer
- **C.** It can be modified only within the same class
- **D.** None of above

**Answer:** **B** (No, it is a constant pointer)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0351`*

### 352. What is the data type of the this pointer in C++?

- **A.** Class type pointer
- **B.** Integer pointer
- **C.** Void pointer
- **D.** None of the above

**Answer:** **A** (Class type pointer)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0352`*

### 353. What happens if a member function does not use the this pointer in C++?

- **A.** It can cause a compile-time error
- **B.** It may still work, but it will not be able to access the object's data members
- **C.** The program will crash at runtime
- **D.** None of the above

**Answer:** **D** (None of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0353`*

### 354. How is the this pointer passed to a member function in C++?

- **A.** It is implicitly passed to the function
- **B.** It is passed as an argument to the function
- **C.** It is not passed to the function
- **D.** None of above

**Answer:** **A** (It is implicitly passed to the function)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0354`*

### 355. What is the size of the this pointer in C++?

- **A.** It is always 4 bytes
- **B.** It is always 8 bytes
- **C.** It depends on the size of the object
- **D.** None of the above

**Answer:** **C** (It depends on the size of the object)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0355`*

### 356. Can the this pointer be used in static member functions in C++?

- **A.** No, the this pointer is not applicable to static member functions
- **B.** Yes, but only if the static function takes an object as a parameter
- **C.** It can be used only within the same class
- **D.** None of above

**Answer:** **A** (No, the this pointer is not applicable to static member functions)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0356`*

### 357. In which operator overload function can the this pointer be used in C++?

- **A.** Overloading the assignment operator
- **B.** Overloading the equality operator
- **C.** Both A and B
- **D.** None of the above

**Answer:** **C** (Both A and B)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0357`*

### 358. What is this pointer in C++?

- **A.** It is a pointer to the current object
- **B.** It is a pointer to the current function
- **C.** It is a pointer to the base class
- **D.** None of the above

**Answer:** **A** (It is a pointer to the current object)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0358`*

### 359. In which part of a C++ class is this pointer implicitly passed?

- **A.** Constructor
- **B.** Destructor
- **C.** Member functions
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0359`*

### 360. What is the type of this pointer in C++?

- **A.** void
- **B.** int
- **C.** ClassName
- **D.** None of the above

**Answer:** **C** (ClassName)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0360`*

### 361. Which of the following is a valid use of this pointer in C++?

- **A.** To access member variables of the current object
- **B.** To access member functions of the current object
- **C.** To access static variables of the current object
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0361`*

### 362. What is the purpose of this pointer in C++?

- **A.** To resolve naming conflicts between member variables and parameters of a function
- **B.** To access private member variables of a class
- **C.** To access static member variables of a class
- **D.** None of the above

**Answer:** **A** (To resolve naming conflicts between member variables and parameters of a function)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0362`*

### 363. Which of the following statements is true about this pointer in C++?

- **A.** It can be modified by the programmer
- **B.** It cannot be modified by the programmer
- **C.** It can be null
- **D.** None of the above

**Answer:** **B** (It cannot be modified by the programmer)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0363`*

### 364. What happens if this pointer is dereferenced when it is null?

- **A.** A compile-time error occurs
- **B.** A runtime error occurs
- **C.** Undefined behavior occurs
- **D.** None of the above

**Answer:** **C** (Undefined behavior occurs)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0364`*

### 365. What is the use of this pointer in operator overloading in C++?

- **A.** To overload the -> operator
- **B.** To overload the . operator
- **C.** Both A and B
- **D.** None of the above

**Answer:** **A** (To overload the -> operator)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0365`*

### 366. What is the output of the following code?

- **A.** The address of obj1 and obj2 are the same
- **B.** The address of obj1 and obj2 are different
- **C.** The program will not compile
- **D.** The program will crash at runtime

**Answer:** **B** (The address of obj1 and obj2 are different)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0366`*

### 367. What is a static data member in C++?

- **A.** A data member that is unique to each instance of a class
- **B.** A data member that is shared among all instances of a class
- **C.** A data member that can be accessed only by static functions
- **D.** A data member that cannot be accessed from outside the class

**Answer:** **B** (A data member that is shared among all instances of a class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0367`*

### 368. How is a static data member declared in C++?

- **A.** Using the keyword static before the data type
- **B.** Using the keyword static before the class name
- **C.** Using the keyword static after the data type
- **D.** None of the above

**Answer:** **A** (Using the keyword static before the data type)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0368`*

### 369. Which of the following statements is true about the default initial value of static data members in C++?

- **A.** They are not initialized by default
- **B.** They are initialized to 0 by default
- **C.** They are initialized to 1 by default
- **D.** None of the above

**Answer:** **B** (They are initialized to 0 by default)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0369`*

### 370. How is a static function declared in C++?

- **A.** Using the keyword static before the return type
- **B.** Using the keyword static before the function name
- **C.** Using the keyword static after the return type
- **D.** None of the above

**Answer:** **A** (Using the keyword static before the return type)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0370`*

### 371. Which of the following statements is true about static functions in C++?

- **A.** They can access only static data members of the class
- **B.** They can access only non-static data members of the class
- **C.** They cannot access any data members of the class
- **D.** None of the above

**Answer:** **A** (They can access only static data members of the class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0371`*

### 372. Can a static function in C++ access non-static data members of the class?

- **A.** Yes, using the this pointer
- **B.** Yes, using the static_cast operator
- **C.** No, static functions cannot access non-static data members
- **D.** None of the above

**Answer:** **C** (No, static functions cannot access non-static data members)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0372`*

### 373. Which of the following statements is true about where a static data member of a C++ class must be initialized?

- **A.** They can be initialized inside the class definition
- **B.** They must be initialized inside the class definition
- **C.** They can be initialized only outside the class definition
- **D.** None of the above

**Answer:** **C** (They can be initialized only outside the class definition)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0373`*

### 374. Which of the following statements is true about how static data members in C++ can be accessed?

- **A.** They can be accessed using the object of the class
- **B.** They can be accessed using the class name and the scope resolution operator
- **C.** They can be accessed using the pointer to the object of the class
- **D.** All of the above are true

**Answer:** **D** (All of the above are true)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0374`*

### 375. What is the output of the following code? (Code involves MyClass::count++, incrementCount called twice)

- **A.** Count: 2
- **B.** Count: 0
- **C.** Count: 1
- **D.** None of the above

**Answer:** **A** (Count: 2)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0375`*

### 376. What is a static function in C++?

- **A.** A function that can be accessed only by static data members
- **B.** A function that belongs to the class and not to any instance of the class
- **C.** A function that is created dynamically at runtime
- **D.** None of the above

**Answer:** **B** (A function that belongs to the class and not to any instance of the class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0376`*

### 377. What is the purpose of static data members and static functions in C++?

- **A.** To save memory by sharing data across all instances of the class
- **B.** To make the code more modular and easier to maintain
- **C.** To create multiple instances of the class with different data
- **D.** None of the above

**Answer:** **A** (To save memory by sharing data across all instances of the class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0377`*

### 378. Which of the following statements is true about the scope of a static data member in C++?

- **A.** It has class scope and can be accessed using the class name and the scope resolution operator (::)
- **B.** It has instance scope and can be accessed using the instance name and the dot operator (.)
- **C.** It has global scope and can be accessed from any part of the program
- **D.** None of the above

**Answer:** **A** (It has class scope and can be accessed using the class name and the scope resolution operator (::))

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0378`*

### 379. Which of the following statements is true about the initialization of a static data member in C++?

- **A.** It can be initialized Inside the class declaration using an assignment statement
- **B.** It must be initialized outside the class declaration using an assignment statement
- **C.** It cannot be initialized
- **D.** None of the above

**Answer:** **B** (It must be initialized outside the class declaration using an assignment statement)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0379`*

### 380. What is a constant member function in C++?

- **A.** A member function that cannot modify any data members of the class
- **B.** A member function that can modify any data members of the class
- **C.** A member function that cannot be called by const objects of the class
- **D.** None of the above

**Answer:** **A** (A member function that cannot modify any data members of the class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0380`*

### 381. How is a constant member function declared in C++?

- **A.** Using the keyword const after the function declaration
- **B.** Using the keyword const before the function declaration
- **C.** Using the keyword const before the return type
- **D.** None of the above

**Answer:** **A** (Using the keyword const after the function declaration)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0381`*

### 382. Which of the following statements is true about constant member functions in C++?

- **A.** They can be called only by constant objects of the class
- **B.** They can be called only by non-constant objects of the class
- **C.** They can be called by both constant and non-constant objects of the class
- **D.** None of the above

**Answer:** **C** (They can be called by both constant and non-constant objects of the class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0382`*

### 383. Can a constant member function modify a static data member of the class?

- **A.** Yes, as long as the static data member is declared as mutable
- **B.** Yes, as long as the static data member is declared as const
- **C.** No, constant member functions cannot modify any data members of the class
- **D.** Yes, because static members are not part of the object's state

**Answer:** **D** (Yes, because static members are not part of the object's state)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0383`*

### 384. Which of the following statements is true about constant objects in C++?

- **A.** They cannot modify any data members of the class
- **B.** They can modify only constant data members of the class
- **C.** They can modify any data members of the class
- **D.** None of the above

**Answer:** **A** (They cannot modify any data members of the class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0384`*

### 385. How is a constant object declared in C++?

- **A.** Using the keyword const before the object name
- **B.** Using the keyword const after the object name
- **C.** Using the keyword const before the class name
- **D.** None of the above

**Answer:** **A** (Using the keyword const before the object name)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0385`*

### 386. What is the output of the following code? (const MyClass obj = {5}; obj.value = 10;)

- **A.** 5 followed by a compilation error
- **B.** 5 followed by 10
- **C.** Compilation error followed by 5
- **D.** None of the above

**Answer:** **A** (5 followed by a compilation error)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0386`*

### 387. Can a non-constant member function be called on a constant object in C++?

- **A.** Yes, but only if the function does not modify any data members of the class
- **B.** No, a non-constant member function cannot be called on a constant object
- **C.** Yes, but only if the function is declared const
- **D.** None of the above

**Answer:** **B** (No, a non-constant member function cannot be called on a constant object)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0387`*

### 388. Which of the following statements is true about constant member functions in C++? (Duplicate logic)

- **A.** They cannot modify the data members of the class
- **B.** They can modify the data members of the class only if they are declared mutable
- **C.** They can modify the data members of the class
- **D.** None of the above

**Answer:** **A** (They cannot modify the data members of the class)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0388`*

### 389. What is the output of the following code? (const MyClass obj = {10}; obj.printValue();)

- **A.** Value: 10
- **B.** Value: 0
- **C.** The code will not compile because the object is declared const
- **D.** None of the above

**Answer:** **A** (Value: 10)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH03-0389`*

### 390. Which operator is used for addition in C?

- **A.** /
- **B.** *
- **C.** -
- **D.** +

**Answer:** **D** (+)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0390`*

### 391. What is the purpose of the printf() function?

- **A.** To output data to the console
- **B.** To perform arithmetic operations
- **C.** To declare variables
- **D.** To read input from the user

**Answer:** **A** (To output data to the console)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0391`*

### 392. Which control statement is used to make decisions in C?

- **A.** while
- **B.** if
- **C.** for
- **D.** switch

**Answer:** **B** (if)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0392`*

### 393. What type of loop is a 'for' loop?

- **A.** Infinite loop
- **B.** None of the above
- **C.** Post-test loop
- **D.** Pre-test loop

**Answer:** **D** (Pre-test loop)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0393`*

### 394. What is the purpose of user-defined functions?

- **A.** To perform arithmetic operations
- **B.** To encapsulate code for reuse
- **C.** To define built-in functions
- **D.** To create infinite loops

**Answer:** **B** (To encapsulate code for reuse)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0394`*

### 395. Which of the following is an example of a recursive function?

- **A.** A function that takes no arguments
- **B.** A function that never returns
- **C.** A function that calls itself
- **D.** A function that uses loops

**Answer:** **C** (A function that calls itself)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0395`*

### 396. How do you declare a one-dimensional array in C?

- **A.** int[] array;
- **B.** int array[];
- **C.** int array[5];
- **D.** int array(5);

**Answer:** **C** (int array[5];)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0396`*

### 397. What is the maximum number of dimensions allowed for an array in C?

- **A.** 3
- **B.** 2
- **C.** No limit
- **D.** 1

**Answer:** **C** (No limit)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0397`*

### 398. Which function is used to calculate the length of a string in C?

- **A.** strlength()
- **B.** size()
- **C.** length()
- **D.** strlen()

**Answer:** **D** (strlen())

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0398`*

### 399. What is the correct syntax for a for loop in C?

- **A.** for (initialization; increment; condition) {}
- **B.** for (condition; increment; initialization) {}
- **C.** for {initialization; condition; increment}
- **D.** for (initialization; condition; increment) {}

**Answer:** **D** (for (initialization; condition; increment) {})

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0399`*

### 400. What is the output of the following code: printf('%d', 10 + 20);?

- **A.** 30
- **B.** Error
- **C.** 10
- **D.** 20

**Answer:** **A** (30)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0400`*

### 401. Which symbol is used to end a statement in C?

- **A.** .
- **B.** ,
- **C.** ;
- **D.** :

**Answer:** **C** (;)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0401`*

### 402. What will be the value of x after executing x = 10 % 3?

- **A.** 3
- **B.** 10
- **C.** 1
- **D.** 0

**Answer:** **C** (1)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0402`*

### 403. Which function is used to read input from the user in C?

- **A.** read()
- **B.** scanf()
- **C.** input()
- **D.** get()

**Answer:** **B** (scanf())

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0403`*

### 404. What does the 'break' statement do in a loop?

- **A.** Pauses the loop
- **B.** Continues to the next iteration
- **C.** Exits the loop
- **D.** Restarts the loop

**Answer:** **C** (Exits the loop)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0404`*

### 405. What is the purpose of the return statement in a function?

- **A.** To read input
- **B.** To print output
- **C.** To exit the function
- **D.** To return a value to the caller

**Answer:** **D** (To return a value to the caller)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0405`*

### 406. How do you define a function that takes two integers as parameters?

- **A.** int function(int a, int b) {}
- **B.** function(int a, int b) {}
- **C.** void function(int a, int b) {}
- **D.** int function(a, b) {}

**Answer:** **A** (int function(int a, int b) {})

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0406`*

### 407. Which of the following is a valid string in C?

- **A.** "Hello"
- **B.** Hello
- **C.** 'Hello'
- **D.** 'Hello'

**Answer:** **A** ("Hello")

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0407`*

### 408. What does the following code snippet print: printf('%s', 'Hello');?

- **A.** Error
- **B.** Hello World
- **C.** Hello
- **D.** H

**Answer:** **C** (Hello)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0408`*

### 409. How are multi-dimensional arrays accessed in C?

- **A.** Using a single index
- **B.** Using multiple indices
- **C.** Using functions
- **D.** Using pointers

**Answer:** **B** (Using multiple indices)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0409`*

### 410. What is the output of the following code: printf('%d', 5 / 2);?

- **A.** Error
- **B.** 2.5
- **C.** 2.0
- **D.** 2

**Answer:** **D** (2)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0410`*

### 411. Which header file is required for string functions in C?

- **A.** <stdio.h>
- **B.** <ctype.h>
- **C.** <string.h>
- **D.** <stdlib.h>

**Answer:** **C** (<string.h>)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0411`*

### 412. What will the following code return: int a = 5; return a++;?

- **A.** 6
- **B.** Error
- **C.** None
- **D.** 5

**Answer:** **D** (5)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0412`*

### 413. What type of data does the scanf function primarily read?

- **A.** All of the above
- **B.** Integer data
- **C.** String data
- **D.** Character data

**Answer:** **A** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0413`*

### 414. What is a pointer in C programming?

- **A.** A type of array
- **B.** A variable that stores a memory address
- **C.** A variable that stores an integer
- **D.** A function type

**Answer:** **B** (A variable that stores a memory address)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0414`*

### 415. What does pointer arithmetic allow you to do?

- **A.** Access elements in an array
- **B.** Both A and B
- **C.** Perform arithmetic on pointers
- **D.** None of the above

**Answer:** **B** (Both A and B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0415`*

### 416. How do you declare a pointer to an integer in C?

- **A.** int* p;
- **B.** int p*;
- **C.** int &p;
- **D.** pointer int p;

**Answer:** **A** (int* p;)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0416`*

### 417. What is the difference between a structure and a union?

- **A.** Structures can hold multiple data types, unions can hold only one at a time
- **B.** They are the same
- **C.** Unions can hold multiple data types, structures cannot
- **D.** None of the above

**Answer:** **A** (Structures can hold multiple data types, unions can hold only one at a time)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0417`*

### 418. How do you pass a pointer to a function?

- **A.** Using a global variable
- **B.** By reference
- **C.** By value
- **D.** Either A or B

**Answer:** **B** (By reference)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0418`*

### 419. What is an array of structures?

- **A.** A structure containing an array
- **B.** A type of pointer
- **C.** A collection of structure variables
- **D.** None of the above

**Answer:** **C** (A collection of structure variables)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0419`*

### 420. What is the purpose of using a structure in C?

- **A.** To define functions
- **B.** To handle files
- **C.** To manage arrays
- **D.** To group different data types together

**Answer:** **D** (To group different data types together)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0420`*

### 421. Which function is used to open a file in C?

- **A.** open()
- **B.** initfile()
- **C.** fileopen()
- **D.** fopen()

**Answer:** **D** (fopen())

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0421`*

### 422. What type of access does a sequential file allow?

- **A.** Only forward access
- **B.** Random access
- **C.** Both forward and backward access
- **D.** Only backward access

**Answer:** **A** (Only forward access)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0422`*

### 423. How do you read data from a file in C?

- **A.** All of the above
- **B.** getc()
- **C.** fscanf()
- **D.** fread()

**Answer:** **A** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0423`*

### 424. What is the return type of the fopen() function?

- **A.** char*
- **B.** int
- **C.** FILE*
- **D.** void

**Answer:** **C** (FILE*)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0424`*

### 425. What is the main advantage of using pointers?

- **A.** Efficiency in memory management
- **B.** Ease of use
- **C.** None
- **D.** Complexity

**Answer:** **A** (Efficiency in memory management)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0425`*

### 426. Which operator is used to dereference a pointer?

- **A.** .
- **B.** *
- **C.** &
- **D.** ->

**Answer:** **B** (*)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0426`*

### 427. What is a file pointer?

- **A.** A pointer to an array
- **B.** A pointer to a memory address
- **C.** A pointer to a file stream
- **D.** A pointer to a structure

**Answer:** **C** (A pointer to a file stream)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0427`*

### 428. Which function is used to write data to a file in C?

- **A.** fwrite()
- **B.** fprintf()
- **C.** putc()
- **D.** All of the above

**Answer:** **D** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0428`*

### 429. What does the feof() function do?

- **A.** Clears the file buffer
- **B.** Closes the file
- **C.** Checks for end of file
- **D.** Checks for errors

**Answer:** **C** (Checks for end of file)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0429`*

### 430. What is the main use of the rewind() function?

- **A.** To reset the file pointer to the beginning
- **B.** To close a file
- **C.** To write to a file
- **D.** To read from a file

**Answer:** **A** (To reset the file pointer to the beginning)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0430`*

### 431. What does the 'sizeof' operator return?

- **A.** Size of a file
- **B.** Size of a data type or variable
- **C.** Length of a string
- **D.** Number of elements in an array

**Answer:** **B** (Size of a data type or variable)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0431`*

### 432. What will happen if you try to dereference a null pointer?

- **A.** Memory leak
- **B.** Prints null
- **C.** Segmentation fault
- **D.** No effect

**Answer:** **C** (Segmentation fault)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0432`*

### 433. Which of the following is used to free dynamically allocated memory?

- **A.** remove()
- **B.** free()
- **C.** delete()
- **D.** release()

**Answer:** **B** (free())

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0433`*

### 434. How do you define a structure in C?

- **A.** struct structureName;
- **B.** define structureName { };
- **C.** structure structureName { };
- **D.** struct structureName { };

**Answer:** **D** (struct structureName { };)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0434`*

### 435. How can you access the first member of a structure pointed to by a pointer?

- **A.** pointer->member
- **B.** pointer.member
- **C.** pointer[0].member
- **D.** *pointer.member

**Answer:** **A** (pointer->member)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0435`*

### 436. What is the size of a pointer in C on a 32-bit system?

- **A.** 8 bytes
- **B.** 16 bytes
- **C.** 4 bytes
- **D.** 2 bytes

**Answer:** **C** (4 bytes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0436`*

### 437. How do you allocate memory dynamically for an array of integers?

- **A.** int arr = new int[n];
- **B.** int arr = malloc(n * sizeof(int));
- **C.** int* arr = (int*) malloc(n);
- **D.** int* arr = malloc(sizeof(int) * n);

**Answer:** **D** (int* arr = malloc(sizeof(int) * n);)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0437`*

### 438. What is the primary purpose of a structure?

- **A.** To perform calculations
- **B.** To create functions
- **C.** To manage arrays
- **D.** To hold multiple data types under one name

**Answer:** **D** (To hold multiple data types under one name)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0438`*

### 439. What will happen if you do not free dynamically allocated memory?

- **A.** No effect
- **B.** Crash
- **C.** Memory leak
- **D.** Segmentation fault

**Answer:** **C** (Memory leak)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0439`*

### 440. Which of the following is a valid way to define a structure with an array?

- **A.** struct myStruct { int arr[]; };
- **B.** struct myStruct arr[5];
- **C.** struct myStruct { int arr[5]; };
- **D.** struct { int arr[5]; } myStruct;

**Answer:** **C** (struct myStruct { int arr[5]; };)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0440`*

### 441. What is a null pointer?

- **A.** A pointer that points to no valid memory location
- **B.** A pointer that is not initialized
- **C.** All of the above
- **D.** A pointer that points to zero

**Answer:** **C** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0441`*

### 442. Which operator is used to access members of a structure?

- **A.** .
- **B.** ->
- **C.** &
- **D.** []

**Answer:** **A** (.)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0442`*

### 443. What is the correct way to read a structure from a file?

- **A.** fread(&myStruct, sizeof(myStruct), 1, file);
- **B.** get(&myStruct);
- **C.** read(file, &myStruct);
- **D.** fscanf(file, '%s', &myStruct);

**Answer:** **A** (fread(&myStruct, sizeof(myStruct), 1, file);)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0443`*

### 444. What does the 'sizeof' operator return when used with a structure?

- **A.** Total size of all members
- **B.** Size of the first member only
- **C.** Size of the pointer to the structure
- **D.** Size of the last member only

**Answer:** **A** (Total size of all members)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0444`*

### 445. What is the result of passing an array to a function?

- **A.** Only the first element is passed
- **B.** The array's address is passed
- **C.** The array size is passed
- **D.** The whole array is passed

**Answer:** **B** (The array's address is passed)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0445`*

### 446. What is a file stream in C?

- **A.** A series of bytes read from a file
- **B.** A type of variable
- **C.** A pointer to a structure
- **D.** A mechanism to access files

**Answer:** **D** (A mechanism to access files)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0446`*

### 447. Which function is used to close a file?

- **A.** stopfile()
- **B.** close()
- **C.** fileclose()
- **D.** fclose()

**Answer:** **D** (fclose())

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0447`*

### 448. What does a pointer to a pointer represent?

- **A.** A double pointer
- **B.** None of the above
- **C.** A pointer that stores another pointer's address
- **D.** A type of array

**Answer:** **C** (A pointer that stores another pointer's address)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0448`*

### 449. How do you initialize a pointer to NULL?

- **A.** All of the above
- **B.** int* ptr = NULL;
- **C.** int* ptr = (int*)0;
- **D.** int* ptr = 0;

**Answer:** **A** (All of the above)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0449`*

### 450. What happens if you dereference an uninitialized pointer?

- **A.** It will print an error
- **B.** Nothing happens
- **C.** Undefined behavior
- **D.** It will point to zero

**Answer:** **C** (Undefined behavior)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0450`*

### 451. What is the keyword used to define a structure in C?

- **A.** union
- **B.** struct
- **C.** define
- **D.** class

**Answer:** **B** (struct)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0451`*

### 452. Which function can be used to write a formatted string to a file?

- **A.** fprintf()
- **B.** fputs()
- **C.** fwrite()
- **D.** putc()

**Answer:** **A** (fprintf())

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0452`*

### 453. How can you declare an array of pointers?

- **A.** int arr*[5];
- **B.** int* arr[];
- **C.** Both A and C
- **D.** int* arr[5];

**Answer:** **C** (Both A and C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0453`*

### 454. What is the output of the following code: int* p; printf('%p', p);?

- **A.** A memory address
- **B.** 0
- **C.** Undefined behavior
- **D.** NULL

**Answer:** **C** (Undefined behavior)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0454`*

### 455. What does the realloc() function do?

- **A.** Copies memory
- **B.** Allocates a new memory block
- **C.** Frees memory
- **D.** Resizes a previously allocated memory block

**Answer:** **D** (Resizes a previously allocated memory block)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0455`*

### 456. What is function overloading?

- **A.** Defining multiple functions with the same name but different parameters
- **B.** Defining a function inside another function
- **C.** Creating a function with no parameters
- **D.** Returning multiple values from a function

**Answer:** **A** (Defining multiple functions with the same name but different parameters)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0456`*

### 457. What is the purpose of inline functions?

- **A.** To define a function that cannot be overridden
- **B.** To reduce function call overhead
- **C.** To create a recursive function
- **D.** To define a function inside another function

**Answer:** **B** (To reduce function call overhead)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0457`*

### 458. How can you pass an argument by reference in C++?

- **A.** Using reference variables
- **B.** Using pointers
- **C.** Using arrays
- **D.** Both A and B

**Answer:** **D** (Both A and B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0458`*

### 459. What are access specifiers in C++?

- **A.** Types of constructors
- **B.** Types of classes
- **C.** Types of functions
- **D.** Keywords that define the accessibility of class members

**Answer:** **D** (Keywords that define the accessibility of class members)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0459`*

### 460. What is the purpose of the 'this' pointer?

- **A.** To refer to a namespace
- **B.** To refer to the class
- **C.** To refer to the function
- **D.** To refer to the calling object

**Answer:** **D** (To refer to the calling object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0460`*

### 461. What are the types of constructors in C++?

- **A.** Private, public
- **B.** Default, parameterized, copy
- **C.** Static, dynamic
- **D.** Friend, member

**Answer:** **B** (Default, parameterized, copy)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0461`*

### 462. What is a destructor in C++?

- **A.** A function to create an object
- **B.** A special member function called when an object is destroyed
- **C.** A function that initializes values
- **D.** None of the above

**Answer:** **B** (A special member function called when an object is destroyed)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0462`*

### 463. How can dynamic memory allocation for objects be done?

- **A.** Using new keyword
- **B.** Using realloc()
- **C.** Using malloc()
- **D.** Using calloc()

**Answer:** **A** (Using new keyword)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0463`*

### 464. What is a static data member?

- **A.** A member that cannot change
- **B.** A class member that is shared among all objects
- **C.** A member that is public
- **D.** A member that is private

**Answer:** **B** (A class member that is shared among all objects)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0464`*

### 465. What is a friend function?

- **A.** A function that cannot be overloaded
- **B.** A function that can access private members of a class
- **C.** A function that is defined outside a class
- **D.** A function that is defined inside a class

**Answer:** **B** (A function that can access private members of a class)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0465`*

### 466. What is a friend class?

- **A.** A class that is defined inside another class
- **B.** A class that cannot be inherited
- **C.** A class that is static
- **D.** A class whose members can access private members of another class

**Answer:** **D** (A class whose members can access private members of another class)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0466`*

### 467. What is the purpose of constant member functions?

- **A.** To overload functions
- **B.** To define static functions
- **C.** To prevent modification of object members
- **D.** To create constructors

**Answer:** **C** (To prevent modification of object members)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0467`*

### 468. What is a constant object?

- **A.** An object that cannot call member functions
- **B.** An object that is static
- **C.** An object that is created on the heap
- **D.** An object that cannot be modified

**Answer:** **D** (An object that cannot be modified)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0468`*

### 469. What does the 'new' operator do?

- **A.** Deallocates memory for an object
- **B.** Returns the address of an object
- **C.** None of the above
- **D.** Allocates memory for an object

**Answer:** **D** (Allocates memory for an object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0469`*

### 470. How do you deallocate memory allocated for an object?

- **A.** Using free()
- **B.** Using delete
- **C.** Using dispose()
- **D.** Using dealloc()

**Answer:** **B** (Using delete)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0470`*

### 471. What is the primary purpose of using member functions?

- **A.** To create constructors
- **B.** To manage memory
- **C.** To define behavior associated with an object
- **D.** To initialize objects

**Answer:** **C** (To define behavior associated with an object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0471`*

### 472. What is method overloading?

- **A.** Defining multiple methods with the same name but different parameters
- **B.** Defining methods inside classes
- **C.** Defining methods as static
- **D.** Defining methods with different names

**Answer:** **A** (Defining multiple methods with the same name but different parameters)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0472`*

### 473. What is the purpose of access specifiers?

- **A.** To define data types
- **B.** To create functions
- **C.** To control access to class members
- **D.** To overload operators

**Answer:** **C** (To control access to class members)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0473`*

### 474. What is the syntax for defining a class?

- **A.** class ClassName { };
- **B.** namespace ClassName { };
- **C.** define ClassName { };
- **D.** Class ClassName { };

**Answer:** **A** (class ClassName { };)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0474`*

### 475. What keyword is used to declare a member function outside the class?

- **A.** This pointer
- **B.** Dot operator (.)
- **C.** Arrow operator (->)
- **D.** Scope resolution operator (::)

**Answer:** **D** (Scope resolution operator (::))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0475`*

### 476. What happens if you forget to define a constructor?

- **A.** None of the above
- **B.** Destructor is called
- **C.** Default constructor is provided
- **D.** Compilation error

**Answer:** **C** (Default constructor is provided)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0476`*

### 477. What does the 'delete' operator do?

- **A.** Allocates memory
- **B.** None of the above
- **C.** Deallocates memory allocated for an object
- **D.** Deletes an object

**Answer:** **C** (Deallocates memory allocated for an object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0477`*

### 478. What is the return type of a constructor?

- **A.** No return type
- **B.** bool
- **C.** void
- **D.** int

**Answer:** **A** (No return type)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0478`*

### 479. What is the purpose of the 'static' keyword in a member function?

- **A.** To create a constant member function
- **B.** None of the above
- **C.** To create a static member variable
- **D.** To declare a function that can be called without an object

**Answer:** **D** (To declare a function that can be called without an object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0479`*

### 480. Can constructors be overloaded?

- **A.** Yes
- **B.** Only parameterized constructors
- **C.** Only default constructors
- **D.** No

**Answer:** **A** (Yes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0480`*

### 481. What does it mean to return by reference?

- **A.** Returning a copy of the object
- **B.** Returning a pointer
- **C.** Returning an alias of the object
- **D.** None of the above

**Answer:** **C** (Returning an alias of the object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0481`*

### 482. What is a copy constructor?

- **A.** A destructor
- **B.** A constructor that initializes a class
- **C.** A friend function
- **D.** A constructor that initializes an object using another object of the same class

**Answer:** **D** (A constructor that initializes an object using another object of the same class)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0482`*

### 483. What is the scope of a variable defined in a function?

- **A.** Global
- **B.** Local to the function
- **C.** Dynamic
- **D.** Static

**Answer:** **B** (Local to the function)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0483`*

### 484. How can you define a member function that is a friend of another class?

- **A.** By using the static keyword
- **B.** By declaring it as a friend inside the class
- **C.** By using the public access specifier
- **D.** By using the private access specifier

**Answer:** **B** (By declaring it as a friend inside the class)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0484`*

### 485. What is a virtual function?

- **A.** A member function that can be overridden in derived classes
- **B.** A static member function
- **C.** A function that cannot be overridden
- **D.** None of the above

**Answer:** **A** (A member function that can be overridden in derived classes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0485`*

### 486. What happens if a class has both a constructor and a destructor?

- **A.** Neither is called
- **B.** Both are optional
- **C.** The constructor is called first, then the destructor
- **D.** The destructor is called first, then the constructor

**Answer:** **C** (The constructor is called first, then the destructor)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0486`*

### 487. What is the difference between a class and a structure?

- **A.** Structures can only hold data
- **B.** Classes cannot have member functions
- **C.** Classes have private members by default, while structures have public members
- **D.** None of the above

**Answer:** **C** (Classes have private members by default, while structures have public members)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0487`*

### 488. Can a static member function access non-static data members?

- **A.** Yes
- **B.** Only if declared as friend
- **C.** Only if passed as parameters
- **D.** No

**Answer:** **D** (No)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0488`*

### 489. What does a default constructor do?

- **A.** Is called automatically
- **B.** Does nothing
- **C.** Initializes members with default values
- **D.** None of the above

**Answer:** **C** (Initializes members with default values)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0489`*

### 490. What is the syntax for creating a friend class?

- **A.** None of the above
- **B.** class MyClass { FriendClass; };
- **C.** class FriendClass; class MyClass { friend class FriendClass; };
- **D.** class MyClass { friend class FriendClass; };

**Answer:** **D** (class MyClass { friend class FriendClass; };)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0490`*

### 491. What is the purpose of using 'const' with member functions?

- **A.** To declare a static function
- **B.** None of the above
- **C.** To ensure the function does not modify the object
- **D.** To create a friend function

**Answer:** **C** (To ensure the function does not modify the object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0491`*

### 492. Can a destructor take parameters?

- **A.** Only if it's a friend function
- **B.** Only if it's static
- **C.** No
- **D.** Yes

**Answer:** **C** (No)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0492`*

### 493. What is the primary use of dynamic memory allocation?

- **A.** To store constant values
- **B.** To allocate memory at runtime
- **C.** To allocate memory at compile-time
- **D.** None of the above

**Answer:** **B** (To allocate memory at runtime)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0493`*

### 494. What is the output of the following code snippet: 'class A { public: void show() { cout << 'Hello'; } }; A a; a.show();'?

- **A.** Error
- **B.** Hello
- **C.** Nothing
- **D.** Hello World

**Answer:** **B** (Hello)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0494`*

### 495. How do you call a constructor explicitly?

- **A.** By using the new keyword
- **B.** Using an initializer list
- **C.** By creating an object
- **D.** None of the above

**Answer:** **C** (By creating an object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0495`*

### 496. What does it mean to overload an operator?

- **A.** Creating a new operator
- **B.** Defining a new function for an existing operator
- **C.** Removing an operator
- **D.** None of the above

**Answer:** **B** (Defining a new function for an existing operator)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0496`*

### 497. What is the syntax for declaring a reference variable?

- **A.** int &ref = var;
- **B.** int *ref = &var;
- **C.** int ref = &var;
- **D.** None of the above

**Answer:** **A** (int &ref = var;)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0497`*

### 498. What does a copy assignment operator do?

- **A.** Copies a constructor
- **B.** Assigns one object to another of the same class
- **C.** None of the above
- **D.** Copies a class member

**Answer:** **B** (Assigns one object to another of the same class)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0498`*

### 499. What is a member initializer list?

- **A.** None of the above
- **B.** A way to initialize member variables before the constructor body
- **C.** A list of all members in a class
- **D.** A function that initializes members

**Answer:** **B** (A way to initialize member variables before the constructor body)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0499`*

### 500. What happens when you do not define a destructor?

- **A.** Compilation error
- **B.** None of the above
- **C.** Runtime error
- **D.** Compiler provides a default destructor

**Answer:** **D** (Compiler provides a default destructor)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0500`*

### 501. What keyword is used to define a static data member inside a class?

- **A.** static
- **B.** const
- **C.** friend
- **D.** extern

**Answer:** **A** (static)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0501`*

### 502. Can you define a member function outside of the class without using the scope resolution operator?

- **A.** No
- **B.** Yes
- **C.** Only for friend functions
- **D.** Only for static functions

**Answer:** **A** (No)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0502`*

### 503. What is the difference between shallow copy and deep copy?

- **A.** None of the above
- **B.** Shallow copy creates new objects; deep copy copies pointers
- **C.** Both are the same
- **D.** Shallow copy copies pointers; deep copy creates new objects

**Answer:** **D** (Shallow copy copies pointers; deep copy creates new objects)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0503`*

### 504. What happens if a member function is declared as 'const'?

- **A.** It can modify member variables
- **B.** It can only return values
- **C.** It cannot modify member variables
- **D.** It cannot be overloaded

**Answer:** **C** (It cannot modify member variables)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0504`*

### 505. What is a virtual destructor?

- **A.** A constructor that is virtual
- **B.** A destructor that can be overridden in derived classes
- **C.** A default destructor
- **D.** None of the above

**Answer:** **B** (A destructor that can be overridden in derived classes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0505`*

### 506. What is the purpose of dynamic_cast?

- **A.** To safely convert pointers or references of base classes to derived classes
- **B.** To create dynamic objects
- **C.** To allocate memory
- **D.** To overload operators

**Answer:** **A** (To safely convert pointers or references of base classes to derived classes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0506`*

### 507. What does 'friend' mean in the context of classes?

- **A.** None of the above
- **B.** Access to private members
- **C.** Friendship between two classes
- **D.** A static member

**Answer:** **B** (Access to private members)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0507`*

### 508. What is the purpose of using a reference variable?

- **A.** To pass arguments to functions
- **B.** To create an alias for another variable
- **C.** Both A and B
- **D.** None of the above

**Answer:** **C** (Both A and B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0508`*

### 509. Can a function be defined inside a class without being a member function?

- **A.** Only if it is a friend function
- **B.** Yes
- **C.** No
- **D.** Only if it is a static function

**Answer:** **C** (No)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0509`*

### 510. What is the purpose of using the 'virtual' keyword?

- **A.** None of the above
- **B.** To create a friend function
- **C.** To allow overriding of functions in derived classes
- **D.** To declare a static function

**Answer:** **C** (To allow overriding of functions in derived classes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0510`*

### 511. What is a template in C++?

- **A.** A blueprint for creating functions or classes
- **B.** None of the above
- **C.** A static function
- **D.** A class that cannot be inherited

**Answer:** **A** (A blueprint for creating functions or classes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0511`*

### 512. How do you declare a template function?

- **A.** void template <T> func(T param) {}
- **B.** template <typename T> void func(T param) {}
- **C.** template <T> void func(param) {}
- **D.** None of the above

**Answer:** **B** (template <typename T> void func(T param) {})

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0512`*

### 513. What does the keyword 'mutable' signify?

- **A.** A constant member
- **B.** A member that can be modified even in a const member function
- **C.** A static member
- **D.** None of the above

**Answer:** **B** (A member that can be modified even in a const member function)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0513`*

### 514. What is a namespace alias?

- **A.** None of the above
- **B.** A friend function
- **C.** A type of constructor
- **D.** A way to create an alternative name for a namespace

**Answer:** **D** (A way to create an alternative name for a namespace)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0514`*

### 515. What is a default constructor?

- **A.** None of the above
- **B.** A constructor that takes no parameters
- **C.** A constructor that takes one parameter
- **D.** A constructor that initializes members

**Answer:** **B** (A constructor that takes no parameters)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0515`*

### 516. What does the 'friend' keyword allow a function to do?

- **A.** None of the above
- **B.** Access private and protected members of a class
- **C.** Only public members
- **D.** Only static members

**Answer:** **B** (Access private and protected members of a class)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0516`*

### 517. Can a class contain another class?

- **A.** Only if it's static
- **B.** Yes
- **C.** No
- **D.** Only if it's a friend class

**Answer:** **B** (Yes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0517`*

### 518. What is the default access specifier for class members?

- **A.** friend
- **B.** public
- **C.** protected
- **D.** private

**Answer:** **D** (private)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0518`*

### 519. What is the purpose of the constructor initializer list?

- **A.** To define static members
- **B.** To create dynamic objects
- **C.** To initialize members before the constructor body executes
- **D.** None of the above

**Answer:** **C** (To initialize members before the constructor body executes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0519`*

### 520. What is the output of the following code snippet: 'class A { public: int x; A(int val) : x(val) {} }; A a(10); cout << a.x;'?

- **A.** 0
- **B.** Nothing
- **C.** Error
- **D.** 10

**Answer:** **D** (10)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0520`*

### 521. What is a pure virtual function?

- **A.** None of the above
- **B.** A regular member function
- **C.** A static member function
- **D.** A virtual function with no definition

**Answer:** **D** (A virtual function with no definition)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0521`*

### 522. Can a derived class access private members of the base class?

- **A.** Only through friend functions
- **B.** No
- **C.** Only through public methods
- **D.** Yes

**Answer:** **B** (No)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0522`*

### 523. What is the difference between public, private, and protected access specifiers?

- **A.** Private is accessible only in the derived class
- **B.** All are the same
- **C.** Public is accessible from anywhere; private is accessible only within the class; protected is accessible within the class and derived classes
- **D.** None of the above

**Answer:** **C** (Public is accessible from anywhere; private is accessible only within the class; protected is accessible within the class and derived classes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0523`*

### 524. What is the result of attempting to delete a pointer that was not allocated with 'new'?

- **A.** None of the above
- **B.** Memory leak
- **C.** Compilation error
- **D.** Undefined behavior

**Answer:** **D** (Undefined behavior)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0524`*

### 525. What is the purpose of the 'new' operator?

- **A.** To create a class object
- **B.** To allocate memory dynamically
- **C.** None of the above
- **D.** To call a constructor

**Answer:** **B** (To allocate memory dynamically)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0525`*

### 526. Can a function be overloaded based on return type alone?

- **A.** Yes
- **B.** Only if parameters are different
- **C.** No
- **D.** Only if it's a static function

**Answer:** **C** (No)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0526`*

### 527. What is the purpose of the 'delete' operator?

- **A.** None of the above
- **B.** To call a destructor
- **C.** To deallocate memory
- **D.** To create an object

**Answer:** **C** (To deallocate memory)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0527`*

### 528. What is an inline function?

- **A.** A function that cannot be called
- **B.** A static function
- **C.** None of the above
- **D.** A function that is expanded in line when called

**Answer:** **D** (A function that is expanded in line when called)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0528`*

### 529. What does the keyword 'extern' signify?

- **A.** A friend function
- **B.** None of the above
- **C.** A static variable
- **D.** A variable declared outside the current file

**Answer:** **D** (A variable declared outside the current file)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0529`*

### 530. What is the use of the 'const' keyword with parameters?

- **A.** To create a static function
- **B.** To indicate that the parameter cannot be modified
- **C.** To indicate that the parameter can be modified
- **D.** None of the above

**Answer:** **B** (To indicate that the parameter cannot be modified)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0530`*

### 531. Can you create an object of an abstract class?

- **A.** No
- **B.** Only through pointers
- **C.** Yes
- **D.** Only if it's a friend class

**Answer:** **A** (No)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0531`*

### 532. What is the difference between an object and a class?

- **A.** None of the above
- **B.** A class is a blueprint; an object is an instance of that blueprint
- **C.** An object cannot have methods
- **D.** Both are the same

**Answer:** **B** (A class is a blueprint; an object is an instance of that blueprint)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0532`*

### 533. What is a constructor with parameters called?

- **A.** Copy constructor
- **B.** Default constructor
- **C.** Parameterized constructor
- **D.** None of the above

**Answer:** **C** (Parameterized constructor)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0533`*

### 534. Can a constructor be declared as private?

- **A.** Only in static classes
- **B.** Yes
- **C.** Only in friend classes
- **D.** No

**Answer:** **B** (Yes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0534`*

### 535. What happens if you try to delete an array with a single delete operator?

- **A.** Undefined behavior
- **B.** Compilation error
- **C.** None of the above
- **D.** Memory leak

**Answer:** **A** (Undefined behavior)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0535`*

### 536. What is the purpose of a destructor?

- **A.** To overload operators
- **B.** None of the above
- **C.** To initialize an object
- **D.** To clean up resources when an object is no longer needed

**Answer:** **D** (To clean up resources when an object is no longer needed)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0536`*

### 537. Can a destructor be declared as virtual?

- **A.** Only if it's a static function
- **B.** Only if it's a friend function
- **C.** No
- **D.** Yes

**Answer:** **D** (Yes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0537`*

### 538. What is the effect of declaring a variable as 'const'?

- **A.** The variable can be modified
- **B.** None of the above
- **C.** The variable cannot be modified after initialization
- **D.** The variable is static

**Answer:** **C** (The variable cannot be modified after initialization)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0538`*

### 539. What does it mean if a member function is defined as 'const'?

- **A.** None of the above
- **B.** It can only return values
- **C.** It can modify member variables
- **D.** It cannot modify any member variables

**Answer:** **D** (It cannot modify any member variables)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0539`*

### 540. What is an object array?

- **A.** An array of integers
- **B.** None of the above
- **C.** An array of pointers
- **D.** An array of objects of a class

**Answer:** **D** (An array of objects of a class)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0540`*

### 541. What does the 'static' keyword do in a member function?

- **A.** Allows the function to be called without an object
- **B.** None of the above
- **C.** Limits the function to one instance
- **D.** Declares the function as a friend

**Answer:** **A** (Allows the function to be called without an object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0541`*

### 542. What is a member function?

- **A.** A function that operates on data members of a class
- **B.** None of the above
- **C.** A standalone function
- **D.** A static function

**Answer:** **A** (A function that operates on data members of a class)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0542`*

### 543. What is the output of this code snippet: 'class A { public: void func() { cout << 'Func called'; } }; A obj; obj.func();'?

- **A.** Error
- **B.** None of the above
- **C.** Func called
- **D.** Nothing

**Answer:** **C** (Func called)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0543`*

### 544. What is the purpose of using 'this' pointer in a member function?

- **A.** To create a new object
- **B.** To access static members
- **C.** None of the above
- **D.** To refer to the current object

**Answer:** **D** (To refer to the current object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0544`*

### 545. What is the difference between a constructor and a method?

- **A.** Both are the same
- **B.** A constructor is called when an object is created; a method is called on an object
- **C.** A method can only return values
- **D.** None of the above

**Answer:** **B** (A constructor is called when an object is created; a method is called on an object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0545`*

### 546. What happens when an exception is thrown and not caught?

- **A.** Program terminates
- **B.** Error message is displayed
- **C.** Program continues running
- **D.** None of the above

**Answer:** **A** (Program terminates)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0546`*

### 547. What is an abstract class?

- **A.** A regular class
- **B.** A class that cannot be instantiated
- **C.** None of the above
- **D.** A class with only static members

**Answer:** **B** (A class that cannot be instantiated)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0547`*

### 548. What does the keyword 'override' signify?

- **A.** A static function
- **B.** A function is overriding a base class function
- **C.** A function cannot be overridden
- **D.** None of the above

**Answer:** **B** (A function is overriding a base class function)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0548`*

### 549. What is the significance of a virtual destructor?

- **A.** It ensures derived class destructors are called
- **B.** None of the above
- **C.** It prevents memory leaks
- **D.** It allows multiple inheritance

**Answer:** **A** (It ensures derived class destructors are called)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0549`*

### 550. What is the use of the 'final' keyword in a class?

- **A.** None of the above
- **B.** To define a pure virtual function
- **C.** To declare a static member
- **D.** To prevent further inheritance

**Answer:** **D** (To prevent further inheritance)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0550`*

### 551. What is a dynamic cast?

- **A.** An unsafe downcasting operation
- **B.** None of the above
- **C.** A safe downcasting operation
- **D.** A casting operation that always succeeds

**Answer:** **C** (A safe downcasting operation)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0551`*

### 552. What is the purpose of the 'static_cast' operator?

- **A.** To create an object
- **B.** None of the above
- **C.** To perform polymorphic casting
- **D.** To perform non-polymorphic casting

**Answer:** **D** (To perform non-polymorphic casting)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0552`*

### 553. What is the output of the following code snippet: 'int x = 10; x++; cout << x;'?

- **A.** 11
- **B.** Error
- **C.** 10
- **D.** Nothing

**Answer:** **A** (11)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0553`*

### 554. What is the purpose of using 'using' keyword in C++?

- **A.** To create an alias for a type
- **B.** None of the above
- **C.** To create a new function
- **D.** To define a variable

**Answer:** **A** (To create an alias for a type)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0554`*

### 555. What is the difference between a struct and a class in C++?

- **A.** None of the above
- **B.** A struct cannot have methods
- **C.** Members of a struct are public by default; members of a class are private by default
- **D.** Both are the same

**Answer:** **C** (Members of a struct are public by default; members of a class are private by default)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0555`*

### 556. What is a namespace?

- **A.** A type of variable
- **B.** A way to group identifiers
- **C.** A special function
- **D.** None of the above

**Answer:** **B** (A way to group identifiers)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0556`*

### 557. What does the keyword 'namespace' do?

- **A.** None of the above
- **B.** Defines a class
- **C.** Defines a scope for identifiers
- **D.** Creates a function

**Answer:** **C** (Defines a scope for identifiers)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0557`*

### 558. What is the purpose of 'typedef'?

- **A.** To create a class
- **B.** To define a new function
- **C.** To create a new name for an existing type
- **D.** None of the above

**Answer:** **C** (To create a new name for an existing type)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0558`*

### 559. What is a multimap in C++?

- **A.** None of the above
- **B.** A container that allows duplicate keys
- **C.** A container that stores unique keys
- **D.** A type of array

**Answer:** **B** (A container that allows duplicate keys)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0559`*

### 560. What is a pair in C++?

- **A.** A container that stores two related values
- **B.** A type of loop
- **C.** None of the above
- **D.** A class

**Answer:** **A** (A container that stores two related values)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0560`*

### 561. What is the purpose of the 'std::vector' in C++?

- **A.** None of the above
- **B.** To create a static array
- **C.** To create a dynamic array
- **D.** To create a linked list

**Answer:** **C** (To create a dynamic array)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0561`*

### 562. What is the difference between 'std::vector' and 'std::list'?

- **A.** std::vector is a dynamic array; std::list is a doubly linked list
- **B.** None of the above
- **C.** std::list is faster for random access
- **D.** Both are the same

**Answer:** **A** (std::vector is a dynamic array; std::list is a doubly linked list)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0562`*

### 563. What does the 'push_back' method do in a vector?

- **A.** Returns the size of the vector
- **B.** None of the above
- **C.** Removes the last element
- **D.** Adds an element to the end of the vector

**Answer:** **D** (Adds an element to the end of the vector)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0563`*

### 564. What is the purpose of 'std::map' in C++?

- **A.** To create a static array
- **B.** To create a vector
- **C.** None of the above
- **D.** To create an associative array

**Answer:** **D** (To create an associative array)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0564`*

### 565. What does the 'find' method do in a map?

- **A.** Removes a key-value pair
- **B.** Returns the size of the map
- **C.** None of the above
- **D.** Searches for a key and returns an iterator to it

**Answer:** **D** (Searches for a key and returns an iterator to it)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0565`*

### 566. What is a set in C++?

- **A.** A collection of unique elements
- **B.** A linked list
- **C.** A type of array
- **D.** None of the above

**Answer:** **A** (A collection of unique elements)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0566`*

### 567. What is the purpose of 'std::unordered_map'?

- **A.** None of the above
- **B.** To create a static array
- **C.** To create a vector
- **D.** To create an associative array without a specific order

**Answer:** **D** (To create an associative array without a specific order)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0567`*

### 568. What does the 'clear' method do in a vector?

- **A.** Returns the size of the vector
- **B.** None of the above
- **C.** Removes all elements from the vector
- **D.** Adds an element to the vector

**Answer:** **C** (Removes all elements from the vector)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0568`*

### 569. What is the output of 'std::cout << 5 + 3 * 2;'?

- **A.** 11
- **B.** 16
- **C.** Nothing
- **D.** Error

**Answer:** **A** (11)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0569`*

### 570. What does the 'sizeof' operator do?

- **A.** Allocates memory
- **B.** Returns the size of a type or variable
- **C.** None of the above
- **D.** Creates a class

**Answer:** **B** (Returns the size of a type or variable)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0570`*

### 571. What is a lambda expression in C++?

- **A.** A class
- **B.** A type of variable
- **C.** None of the above
- **D.** An anonymous function

**Answer:** **D** (An anonymous function)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0571`*

### 572. What is the purpose of 'std::array'?

- **A.** To create a linked list
- **B.** To create a dynamic array
- **C.** To create a fixed-size array
- **D.** None of the above

**Answer:** **C** (To create a fixed-size array)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0572`*

### 573. What is the difference between 'throw' and 'catch'?

- **A.** catch is used to raise exceptions
- **B.** throw is used to raise exceptions; catch is used to handle them
- **C.** Both are the same
- **D.** None of the above

**Answer:** **B** (throw is used to raise exceptions; catch is used to handle them)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0573`*

### 574. What does 'std::cin' do?

- **A.** Creates a function
- **B.** Reads input from the standard input stream
- **C.** Writes output to the standard output stream
- **D.** None of the above

**Answer:** **B** (Reads input from the standard input stream)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0574`*

### 575. What is the purpose of the 'break' statement?

- **A.** To exit a loop or switch statement
- **B.** To define a variable
- **C.** None of the above
- **D.** To create a new function

**Answer:** **A** (To exit a loop or switch statement)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0575`*

### 576. What is the output of 'std::cout << (5 > 3 ? 'Greater' : 'Smaller');'?

- **A.** Greater
- **B.** Error
- **C.** Smaller
- **D.** Nothing

**Answer:** **A** (Greater)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0576`*

### 577. What is a constructor initializer list?

- **A.** A type of variable
- **B.** None of the above
- **C.** A function
- **D.** A way to initialize member variables

**Answer:** **D** (A way to initialize member variables)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0577`*

### 578. What is the purpose of the 'const' keyword?

- **A.** None of the above
- **B.** To create a function
- **C.** To declare a constant variable
- **D.** To define a class

**Answer:** **C** (To declare a constant variable)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0578`*

### 579. What does 'std::endl' do?

- **A.** Creates a function
- **B.** Creates a new line
- **C.** None of the above
- **D.** Ends the line and flushes the output buffer

**Answer:** **D** (Ends the line and flushes the output buffer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0579`*

### 580. What is operator overloading?

- **A.** Creating new operators
- **B.** None of the above
- **C.** Using operators in classes only
- **D.** Giving new meaning to existing operators

**Answer:** **D** (Giving new meaning to existing operators)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0580`*

### 581. What is the purpose of unary operator overloading?

- **A.** To overload operators that operate on two operands
- **B.** To create new unary operators
- **C.** To overload operators that operate on one operand
- **D.** None of the above

**Answer:** **C** (To overload operators that operate on one operand)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0581`*

### 582. What is a binary operator?

- **A.** An operator that performs no action
- **B.** An operator that requires two operands
- **C.** An operator that requires one operand
- **D.** None of the above

**Answer:** **B** (An operator that requires two operands)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0582`*

### 583. What is inheritance in object-oriented programming?

- **A.** A way to define functions
- **B.** None of the above
- **C.** A method of data hiding
- **D.** A mechanism to create new classes from existing ones

**Answer:** **D** (A mechanism to create new classes from existing ones)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0583`*

### 584. What is single inheritance?

- **A.** A class inherits from itself
- **B.** A class inherits from multiple base classes
- **C.** None of the above
- **D.** A class inherits from one base class

**Answer:** **D** (A class inherits from one base class)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0584`*

### 585. What is multiple inheritance?

- **A.** A class cannot inherit
- **B.** None of the above
- **C.** A class inherits from one base class
- **D.** A class inherits from multiple base classes

**Answer:** **D** (A class inherits from multiple base classes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0585`*

### 586. What is multilevel inheritance?

- **A.** A class derives from a derived class
- **B.** None of the above
- **C.** A class inherits from itself
- **D.** A class derives from multiple base classes

**Answer:** **A** (A class derives from a derived class)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0586`*

### 587. What is hybrid inheritance?

- **A.** Inheriting from a single base class
- **B.** A combination of different types of inheritance
- **C.** None of the above
- **D.** Inheriting from multiple base classes only

**Answer:** **B** (A combination of different types of inheritance)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0587`*

### 588. What is multipath inheritance?

- **A.** None of the above
- **B.** Inheriting from multiple paths
- **C.** A class inherits from itself
- **D.** A class inherits from a single base class

**Answer:** **B** (Inheriting from multiple paths)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0588`*

### 589. What is the purpose of a constructor in a class?

- **A.** To destroy objects of the class
- **B.** To define class functions
- **C.** To initialize objects of the class
- **D.** None of the above

**Answer:** **C** (To initialize objects of the class)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0589`*

### 590. What is a destructor?

- **A.** A special function called when an object is destroyed
- **B.** A function that initializes objects
- **C.** None of the above
- **D.** A function that creates objects

**Answer:** **A** (A special function called when an object is destroyed)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0590`*

### 591. How can a constructor be overloaded?

- **A.** By changing the return type
- **B.** By using the same name with different class names
- **C.** None of the above
- **D.** By defining multiple constructors with different parameters

**Answer:** **D** (By defining multiple constructors with different parameters)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0591`*

### 592. What happens if a base class has a constructor?

- **A.** The derived class constructor must call it
- **B.** None of the above
- **C.** The derived class constructor cannot call it
- **D.** It is ignored

**Answer:** **A** (The derived class constructor must call it)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0592`*

### 593. What is the significance of the 'this' pointer in a class?

- **A.** It refers to the current object
- **B.** It is used to create new objects
- **C.** None of the above
- **D.** It holds static data

**Answer:** **A** (It refers to the current object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0593`*

### 594. Can a constructor be virtual?

- **A.** No, constructors cannot be virtual
- **B.** None of the above
- **C.** Yes, to allow polymorphic behavior
- **D.** Yes, but only in derived classes

**Answer:** **A** (No, constructors cannot be virtual)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0594`*

### 595. What is the purpose of operator overloading for the '+' operator?

- **A.** To define how objects of a class can be added
- **B.** To remove the operator
- **C.** None of the above
- **D.** To create a new operator

**Answer:** **A** (To define how objects of a class can be added)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0595`*

### 596. What is data conversion in operator overloading?

- **A.** Using only one data type
- **B.** Changing data types automatically
- **C.** None of the above
- **D.** Overloading operators to convert types

**Answer:** **D** (Overloading operators to convert types)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0596`*

### 597. How do you define an overloaded operator function?

- **A.** Using 'function' keyword
- **B.** None of the above
- **C.** Using the keyword 'overload'
- **D.** Using the keyword 'operator' followed by the operator symbol

**Answer:** **D** (Using the keyword 'operator' followed by the operator symbol)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0597`*

### 598. What is the role of access specifiers in a class?

- **A.** To define the type of the class
- **B.** To define the visibility of class members
- **C.** None of the above
- **D.** To create objects

**Answer:** **B** (To define the visibility of class members)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0598`*

### 599. What is the main advantage of inheritance?

- **A.** Slower execution
- **B.** Code duplication
- **C.** Code reusability
- **D.** None of the above

**Answer:** **C** (Code reusability)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0599`*

### 600. What does it mean when a class is derived from another class?

- **A.** It creates a new class
- **B.** It inherits the attributes and methods of the base class
- **C.** None of the above
- **D.** It destroys the base class

**Answer:** **B** (It inherits the attributes and methods of the base class)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0600`*

### 601. What is the impact of destructors in multilevel inheritance?

- **A.** Destructors are called in the reverse order of constructors
- **B.** None of the above
- **C.** Destructors are ignored
- **D.** Destructors are called in the same order as constructors

**Answer:** **A** (Destructors are called in the reverse order of constructors)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0601`*

### 602. What is the difference between shallow copy and deep copy in the context of inheritance?

- **A.** Both are the same
- **B.** Shallow copy copies references; deep copy copies actual data
- **C.** None of the above
- **D.** Deep copy is faster

**Answer:** **B** (Shallow copy copies references; deep copy copies actual data)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0602`*

### 603. What does it mean when a class contains a pure virtual function?

- **A.** It becomes an abstract class
- **B.** It is a concrete class
- **C.** Both a and b
- **D.** It cannot be instantiated

**Answer:** **C** (Both a and b)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0603`*

### 604. What is dynamic binding in C++?

- **A.** Binding at compile time
- **B.** None of the above
- **C.** Binding at runtime
- **D.** Using only static methods

**Answer:** **C** (Binding at runtime)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0604`*

### 605. How do you declare a pure virtual function in C++?

- **A.** None of the above
- **B.** By adding '= 0' at the end of the function declaration
- **C.** By using the 'virtual' keyword only
- **D.** By defining the function as 'private'

**Answer:** **B** (By adding '= 0' at the end of the function declaration)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0605`*

### 606. What is the purpose of the `fstream` class in C++?

- **A.** None of the above
- **B.** To manage memory
- **C.** To perform console input and output
- **D.** To handle file input and output

**Answer:** **D** (To handle file input and output)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0606`*

### 607. How do you open a file in C++ for reading?

- **A.** Using `fstream`
- **B.** Using `ofstream`
- **C.** Using `ifstream`
- **D.** Both a and c

**Answer:** **D** (Both a and c)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0607`*

### 608. What is the purpose of the `close()` function in file handling?

- **A.** To flush the output buffer
- **B.** None of the above
- **C.** To close an open file
- **D.** To open a new file

**Answer:** **C** (To close an open file)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0608`*

### 609. What happens if you try to read from a file that is not open?

- **A.** It reads the last input
- **B.** None of the above
- **C.** An error is thrown
- **D.** It returns null

**Answer:** **C** (An error is thrown)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0609`*

### 610. What is error handling in file I/O operations?

- **A.** Ignoring errors
- **B.** None of the above
- **C.** Detecting and managing errors during file operations
- **D.** Closing files automatically

**Answer:** **C** (Detecting and managing errors during file operations)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0610`*

### 611. Which class hierarchy does console input/output belong to?

- **A.** None of the above
- **B.** fstream
- **C.** stringstream
- **D.** iostream

**Answer:** **D** (iostream)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0611`*

### 612. What is the difference between formatted and unformatted input/output?

- **A.** Formatted I/O uses specific formatting; unformatted I/O does not
- **B.** Both are the same
- **C.** Unformatted I/O is faster
- **D.** None of the above

**Answer:** **A** (Formatted I/O uses specific formatting; unformatted I/O does not)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0612`*

### 613. What does `ios::app` do when opening a file?

- **A.** Overwrite the file
- **B.** None of the above
- **C.** Read the file only
- **D.** Append data to the end of the file

**Answer:** **D** (Append data to the end of the file)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0613`*

### 614. How do you handle errors during file input/output in C++?

- **A.** By checking the fail state of the stream
- **B.** None of the above
- **C.** Ignoring errors
- **D.** Using try-catch blocks only

**Answer:** **A** (By checking the fail state of the stream)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0614`*

### 615. What is the role of manipulators in formatted output?

- **A.** To open files
- **B.** None of the above
- **C.** To change the format of the output
- **D.** To create new data types

**Answer:** **C** (To change the format of the output)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0615`*

### 616. What is the purpose of the `setw()` manipulator?

- **A.** None of the above
- **B.** To flush the output buffer
- **C.** To set the width of the output field
- **D.** To set the height of the output field

**Answer:** **C** (To set the width of the output field)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0616`*

### 617. How do you read a line from a file in C++?

- **A.** Using `getline()`
- **B.** None of the above
- **C.** Using `read()`
- **D.** Using `scanf()`

**Answer:** **A** (Using `getline()`)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0617`*

### 618. What does the `eof()` function do?

- **A.** None of the above
- **B.** Reads the next character
- **C.** Checks if the end of the file has been reached
- **D.** Closes the file

**Answer:** **C** (Checks if the end of the file has been reached)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0618`*

### 619. What is a stream in C++?

- **A.** An abstraction to handle input and output
- **B.** A function
- **C.** None of the above
- **D.** A data structure

**Answer:** **A** (An abstraction to handle input and output)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0619`*

### 620. What does `fstream` allow you to do?

- **A.** Read and write to files
- **B.** Only read from files
- **C.** None of the above
- **D.** Only write to files

**Answer:** **A** (Read and write to files)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0620`*

### 621. What is the default mode of opening a file in `fstream`?

- **A.** Input mode only
- **B.** Output mode only
- **C.** None of the above
- **D.** Input and output mode

**Answer:** **D** (Input and output mode)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0621`*

### 622. What is the purpose of the `flush()` function?

- **A.** None of the above
- **B.** To read from the file
- **C.** To close the file
- **D.** To flush the output buffer

**Answer:** **D** (To flush the output buffer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0622`*

### 623. How can you check if a file has opened successfully?

- **A.** By checking the state of the stream object
- **B.** None of the above
- **C.** By using a print statement
- **D.** By checking the file name

**Answer:** **A** (By checking the state of the stream object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0623`*

### 624. What does `ios::in` signify when opening a file?

- **A.** The file is opened for both
- **B.** The file is opened for output
- **C.** None of the above
- **D.** The file is opened for input

**Answer:** **D** (The file is opened for input)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0624`*

### 625. How do you write data to a file in C++?

- **A.** None of the above
- **B.** Using the `>>` operator
- **C.** Using `write()` only
- **D.** Using the `<<` operator

**Answer:** **D** (Using the `<<` operator)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0625`*

### 626. What is a file stream?

- **A.** A type of variable
- **B.** A function
- **C.** None of the above
- **D.** An object used to perform I/O on files

**Answer:** **D** (An object used to perform I/O on files)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0626`*

### 627. How can you seek to a specific position in a file?

- **A.** Using `seekg()` or `seekp()`
- **B.** None of the above
- **C.** Using a loop
- **D.** Using `goto()`

**Answer:** **A** (Using `seekg()` or `seekp()`)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0627`*

### 628. What is the role of `ifstream` in C++?

- **A.** None of the above
- **B.** To manage both input and output
- **C.** To handle output file operations
- **D.** To handle input file operations

**Answer:** **D** (To handle input file operations)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0628`*

### 629. What is the purpose of the `ofstream` class?

- **A.** To handle output file operations
- **B.** To handle input operations
- **C.** None of the above
- **D.** To manage both input and output

**Answer:** **A** (To handle output file operations)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0629`*

### 630. What is the significance of `ifstream::eof()`?

- **A.** To read data
- **B.** To check if the end of the file has been reached
- **C.** None of the above
- **D.** To close the file

**Answer:** **B** (To check if the end of the file has been reached)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0630`*

### 631. What is the purpose of the `setprecision()` manipulator?

- **A.** To change the formatting style
- **B.** To set the width of the output field
- **C.** To set the number of digits after the decimal point
- **D.** None of the above

**Answer:** **C** (To set the number of digits after the decimal point)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0631`*

### 632. What is the purpose of the `ios::binary` flag?

- **A.** To compress the file
- **B.** To open a file in binary mode
- **C.** To open a file in text mode
- **D.** None of the above

**Answer:** **B** (To open a file in binary mode)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0632`*

### 633. What does the `tellg()` function return?

- **A.** The size of the file
- **B.** The end of the file
- **C.** None of the above
- **D.** The current position in the input file

**Answer:** **D** (The current position in the input file)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0633`*

### 634. What is the purpose of using manipulators in output formatting?

- **A.** To control the appearance of the output
- **B.** To define functions
- **C.** None of the above
- **D.** To change data types

**Answer:** **A** (To control the appearance of the output)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0634`*

### 635. What happens if you attempt to write to a file opened in read mode?

- **A.** An error occurs
- **B.** None of the above
- **C.** The file is ignored
- **D.** Data is written successfully

**Answer:** **A** (An error occurs)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0635`*

### 636. How can you ensure that a file is closed properly after operations?

- **A.** By using `close()` in a destructor
- **B.** None of the above
- **C.** By ignoring it
- **D.** By using `flush()`

**Answer:** **A** (By using `close()` in a destructor)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0636`*

### 637. What does the `getline()` function do?

- **A.** Reads a line from a file
- **B.** Opens a file
- **C.** None of the above
- **D.** Writes a line to a file

**Answer:** **A** (Reads a line from a file)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0637`*

### 638. What is the importance of using flags in file handling?

- **A.** To manage memory
- **B.** To set the mode of file operations
- **C.** None of the above
- **D.** To create new files

**Answer:** **B** (To set the mode of file operations)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0638`*

### 639. What happens during file flushing?

- **A.** The file is closed
- **B.** None of the above
- **C.** Buffered data is written to the file
- **D.** The file is reopened

**Answer:** **C** (Buffered data is written to the file)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0639`*

### 640. What is a function template in C++?

- **A.** A specific function implementation
- **B.** None of the above
- **C.** A type of variable
- **D.** A blueprint for creating functions

**Answer:** **D** (A blueprint for creating functions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0640`*

### 641. How do you declare a function template?

- **A.** Using the 'template' keyword
- **B.** Using the 'function' keyword
- **C.** None of the above
- **D.** Using the 'generic' keyword

**Answer:** **A** (Using the 'template' keyword)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0641`*

### 642. What is the purpose of overloading function templates?

- **A.** To simplify code
- **B.** None of the above
- **C.** To create multiple templates with different parameters
- **D.** To restrict template use

**Answer:** **C** (To create multiple templates with different parameters)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0642`*

### 643. How do you define a member function for a class template?

- **A.** Inside the class without the 'template' keyword
- **B.** Outside the class using the 'template' keyword
- **C.** None of the above
- **D.** Using the 'class' keyword only

**Answer:** **B** (Outside the class using the 'template' keyword)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0643`*

### 644. What is the Standard Template Library (STL)?

- **A.** A database system
- **B.** None of the above
- **C.** A library for graphics
- **D.** A collection of template classes and functions

**Answer:** **D** (A collection of template classes and functions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0644`*

### 645. Which of the following is not a container in STL?

- **A.** map
- **B.** vector
- **C.** function
- **D.** list

**Answer:** **C** (function)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0645`*

### 646. What is an iterator in the context of STL?

- **A.** None of the above
- **B.** A type of variable
- **C.** A function
- **D.** An object to traverse containers

**Answer:** **D** (An object to traverse containers)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0646`*

### 647. How do you handle exceptions in C++?

- **A.** Using if-else statements
- **B.** Using try, catch, and throw
- **C.** Using switch-case
- **D.** None of the above

**Answer:** **B** (Using try, catch, and throw)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0647`*

### 648. What does the 'throw' keyword do?

- **A.** None of the above
- **B.** Catches an exception
- **C.** Throws an exception
- **D.** Defines a function

**Answer:** **C** (Throws an exception)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0648`*

### 649. What is the purpose of the 'catch' block?

- **A.** To handle exceptions
- **B.** None of the above
- **C.** To throw exceptions
- **D.** To declare functions

**Answer:** **A** (To handle exceptions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0649`*

### 650. What happens if an exception is not caught?

- **A.** None of the above
- **B.** It logs the error
- **C.** It continues execution
- **D.** The program terminates

**Answer:** **D** (The program terminates)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0650`*

### 651. What is multiple exception handling?

- **A.** Throwing multiple exceptions
- **B.** Catching one exception multiple times
- **C.** None of the above
- **D.** Catching different types of exceptions in one block

**Answer:** **D** (Catching different types of exceptions in one block)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0651`*

### 652. How do you rethrow an exception?

- **A.** Using the 'finally' block
- **B.** None of the above
- **C.** Using the 'throw' keyword without specifying an exception
- **D.** Using the 'catch' block

**Answer:** **C** (Using the 'throw' keyword without specifying an exception)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0652`*

### 653. What does it mean to catch all exceptions?

- **A.** None of the above
- **B.** Catching only standard exceptions
- **C.** Catching exceptions of any type
- **D.** Ignoring all exceptions

**Answer:** **C** (Catching exceptions of any type)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0653`*

### 654. How can you pass an exception with arguments?

- **A.** None of the above
- **B.** By using a number only
- **C.** By using a string only
- **D.** By throwing an object with parameters

**Answer:** **D** (By throwing an object with parameters)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0654`*

### 655. What is an exception specification in C++?

- **A.** None of the above
- **B.** A declaration of what exceptions a function may throw
- **C.** The return type of a function
- **D.** The type of data a function can handle

**Answer:** **B** (A declaration of what exceptions a function may throw)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0655`*

### 656. What happens if an exception is uncaught?

- **A.** The program terminates
- **B.** It is logged
- **C.** It is ignored
- **D.** None of the above

**Answer:** **A** (The program terminates)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0656`*

### 657. What is an unexpected exception?

- **A.** None of the above
- **B.** A handled exception
- **C.** A runtime error
- **D.** An exception not specified by the function

**Answer:** **D** (An exception not specified by the function)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0657`*

### 658. What is a template specialization?

- **A.** A generic implementation
- **B.** None of the above
- **C.** A function without parameters
- **D.** A specific implementation of a template for a particular type

**Answer:** **D** (A specific implementation of a template for a particular type)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0658`*

### 659. How do you instantiate a function template?

- **A.** None of the above
- **B.** By specifying the types in angle brackets
- **C.** By using parentheses
- **D.** By using the 'template' keyword

**Answer:** **B** (By specifying the types in angle brackets)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0659`*

### 660. What is the role of the 'typename' keyword in templates?

- **A.** None of the above
- **B.** To create functions
- **C.** To define type parameters
- **D.** To declare variables

**Answer:** **C** (To define type parameters)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0660`*

### 661. How do you create a class template?

- **A.** None of the above
- **B.** Using the 'template' keyword before the class definition
- **C.** Using 'typedef'
- **D.** Using 'class' only

**Answer:** **B** (Using the 'template' keyword before the class definition)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0661`*

### 662. What is the difference between a template class and a regular class?

- **A.** None of the above
- **B.** Regular classes cannot have constructors
- **C.** Template classes cannot have member functions
- **D.** Template classes can operate with generic types

**Answer:** **D** (Template classes can operate with generic types)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0662`*

### 663. What is a function template parameter?

- **A.** None of the above
- **B.** A type of variable
- **C.** A data structure
- **D.** A type or value passed to a template function

**Answer:** **D** (A type or value passed to a template function)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0663`*

### 664. What is a functor in C++?

- **A.** None of the above
- **B.** A class with no data members
- **C.** A type of template
- **D.** An object that can be called as a function

**Answer:** **D** (An object that can be called as a function)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0664`*

### 665. How do you handle multiple exceptions in a single catch block?

- **A.** By listing them in a comma-separated format
- **B.** By nesting catch blocks
- **C.** By using the '|' operator
- **D.** None of the above

**Answer:** **C** (By using the '|' operator)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0665`*

### 666. What is the purpose of 'std::exception' in C++?

- **A.** To define template functions
- **B.** None of the above
- **C.** To serve as a base class for all standard exceptions
- **D.** To create variables

**Answer:** **C** (To serve as a base class for all standard exceptions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0666`*

### 667. What is the syntax to catch exceptions of multiple types?

- **A.** catch (Type1 | Type2)
- **B.** None of the above
- **C.** catch (Type1, Type2)
- **D.** catch (...) for all

**Answer:** **D** (catch (...) for all)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0667`*

### 668. What is a generic programming approach?

- **A.** None of the above
- **B.** Creating functions and classes that work with any data type
- **C.** Ignoring data types
- **D.** Using only specific data types

**Answer:** **B** (Creating functions and classes that work with any data type)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0668`*

### 669. How can you ensure that exceptions are handled correctly in a program?

- **A.** By using multiple returns
- **B.** None of the above
- **C.** By ignoring exceptions
- **D.** By using try-catch blocks effectively

**Answer:** **D** (By using try-catch blocks effectively)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0669`*

### 670. What does the 'noexcept' specifier do?

- **A.** Allows exceptions to be thrown
- **B.** Indicates a function does not throw exceptions
- **C.** Catches exceptions
- **D.** None of the above

**Answer:** **B** (Indicates a function does not throw exceptions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0670`*

### 671. How do you create a function that can accept any type of argument?

- **A.** Using a function template
- **B.** None of the above
- **C.** By using pointers only
- **D.** Using a regular function

**Answer:** **A** (Using a function template)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0671`*

### 672. What is the result of not handling an exception in a function?

- **A.** It logs the exception
- **B.** The program continues normally
- **C.** The program may terminate
- **D.** None of the above

**Answer:** **C** (The program may terminate)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0672`*

### 673. What is the use of the 'catch(...)' block?

- **A.** To ignore exceptions
- **B.** To catch specific types of exceptions
- **C.** None of the above
- **D.** To catch all types of exceptions

**Answer:** **D** (To catch all types of exceptions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0673`*

### 674. What will be the output of the following code? #include <iostream> int main() { int x = 10; std::cout << x++ << ' ' << ++x; return 0; }

- **A.** 11 12
- **B.** 11 11
- **C.** 10 11
- **D.** 10 12

**Answer:** **D** (10 12)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0674`*

### 675. What is the output of the following code? #include <iostream> int main() { int a = 5, b = 10; std::cout << (a < b ? a : b); return 0; }

- **A.** 0
- **B.** 15
- **C.** 5
- **D.** 10

**Answer:** **C** (5)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0675`*

### 676. What will be the output of this code snippet? #include <iostream> void func(int &x) { x += 5; } int main() { int a = 10; func(a); std::cout << a; return 0; }

- **A.** 5
- **B.** 0
- **C.** 15
- **D.** 10

**Answer:** **C** (15)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0676`*

### 677. What will be printed by the following code? #include <iostream> class Base { public: virtual void show() { std::cout << "Base"; } }; class Derived : public Base { public: void show() override { std::cout << "Derived"; } }; int main() { Base *b = new Derived(); b->show(); return 0; }

- **A.** Base
- **B.** Base Derived
- **C.** Derived
- **D.** Error

**Answer:** **C** (Derived)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0677`*

### 678. What will be the output of the following program? #include <iostream> int main() { int arr[3] = {1, 2, 3}; std::cout << arr[1]; return 0; }

- **A.** 1
- **B.** 0
- **C.** 3
- **D.** 2

**Answer:** **D** (2)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0678`*

### 679. What is the output of the following code? #include <iostream> class Test { public: void display() { std::cout << "Hello"; } }; int main() { Test t; t.display(); return 0; }

- **A.** Test
- **B.** Error
- **C.** Hello
- **D.** display

**Answer:** **C** (Hello)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0679`*

### 680. What will be the output of the following code? #include <iostream> int main() { for(int i = 0; i < 5; i++) { if(i == 3) break; std::cout << i << ' '; } return 0; }

- **A.** 0 1 2 3 4
- **B.** Error
- **C.** 0 1 2 3
- **D.** 0 1 2

**Answer:** **D** (0 1 2)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0680`*

### 681. What will the following code output? #include <iostream> class A { public: virtual void show() { std::cout << "A"; } }; class B : public A { public: void show() { std::cout << "B"; } }; int main() { A *a = new B(); a->show(); return 0; }

- **A.** Error
- **B.** AB
- **C.** A
- **D.** B

**Answer:** **D** (B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0681`*

### 682. What will be printed by the following code? #include <iostream> int main() { for(int i = 0; i < 5; i++) { if(i % 2 == 0) continue; std::cout << i; } return 0; }

- **A.** 1234
- **B.** 024
- **C.** 01234
- **D.** 135

**Answer:** **D** (135)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0682`*

### 683. What will be the output of the following code? #include <iostream> int main() { int x = 3, y = 4; std::cout << x * y; return 0; }

- **A.** 34
- **B.** Error
- **C.** 7
- **D.** 12

**Answer:** **D** (12)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0683`*

### 684. What is the output of the following code? #include <iostream> int main() { int *ptr = NULL; std::cout << ptr; return 0; }

- **A.** Segmentation Fault
- **B.** NULL
- **C.** Error
- **D.** 0

**Answer:** **D** (0)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0684`*

### 685. What will the following code output? #include <iostream> int main() { int a[3] = {1, 2, 3}; std::cout << a[2]; return 0; }

- **A.** 2
- **B.** 3
- **C.** 0
- **D.** 1

**Answer:** **B** (3)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0685`*

### 686. What will be the output of the following code? #include <iostream> int main() { int x = 5; std::cout << (x > 3 ? "Greater" : "Smaller"); return 0; }

- **A.** Smaller
- **B.** Greater
- **C.** Error
- **D.** 5

**Answer:** **B** (Greater)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0686`*

### 687. What will be the output of this code? #include <iostream> class Base { public: void show() { std::cout << "Base"; } }; class Derived : public Base { public: void show() { std::cout << "Derived"; } }; int main() { Derived d; d.show(); return 0; }

- **A.** Derived
- **B.** Base Derived
- **C.** Base
- **D.** Error

**Answer:** **A** (Derived)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0687`*

### 688. What will the following code output? #include <iostream> int main() { std::cout << "Hello World"; return 0; }

- **A.** Hello
- **B.** World
- **C.** Error
- **D.** Hello World

**Answer:** **D** (Hello World)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0688`*

### 689. What will be printed by the following code? #include <iostream> int main() { int a = 10; int b = 20; std::cout << (a == b); return 0; }

- **A.** 0
- **B.** 1
- **C.** False
- **D.** True

**Answer:** **A** (0)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0689`*

### 690. What will the following code output? #include <iostream> class MyClass { public: int value; MyClass(int val) : value(val) {} }; int main() { MyClass obj(10); std::cout << obj.value; return 0; }

- **A.** Error
- **B.** 0
- **C.** 10
- **D.** MyClass

**Answer:** **C** (10)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0690`*

### 691. What will the following code print? #include <iostream> int main() { for(int i = 0; i < 5; i++) { if(i == 2) break; std::cout << i; } return 0; }

- **A.** 0
- **B.** 01
- **C.** 01234
- **D.** 012

**Answer:** **B** (01)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0691`*

### 692. What will the following code output? #include <iostream> int main() { int a = 10; int *p = &a; std::cout << *p; return 0; }

- **A.** 0
- **B.** 10
- **C.** a
- **D.** Error

**Answer:** **B** (10)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0692`*

### 693. What will be printed by the following code? #include <iostream> int main() { int x = 5, y = 10; std::cout << (x > y ? x : y); return 0; }

- **A.** 5
- **B.** 10
- **C.** 15
- **D.** Error

**Answer:** **B** (10)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0693`*

### 694. What is the output of the following code? #include <iostream> int main() { std::cout << (3 + 4) * 5; return 0; }

- **A.** 45
- **B.** 7
- **C.** 35
- **D.** Error

**Answer:** **C** (35)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0694`*

### 695. What will be the output of the following code? #include <iostream> class Test { public: static int count; }; int Test::count = 0; int main() { std::cout << Test::count; return 0; }

- **A.** 0
- **B.** Undefined
- **C.** Error
- **D.** 1

**Answer:** **A** (0)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0695`*

### 696. What will be printed by the following code? #include <iostream> int main() { int x = 0; while(x < 5) { x++; } std::cout << x; return 0; }

- **A.** 0
- **B.** 5
- **C.** Error
- **D.** 4

**Answer:** **B** (5)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0696`*

### 697. What will be the output of this program? #include <iostream> int main() { std::cout << "A" << "B" << "C"; return 0; }

- **A.** AB C
- **B.** ABC
- **C.** A B C
- **D.** Error

**Answer:** **B** (ABC)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0697`*

### 698. What will be the output of the following code? #include <iostream> class Base { public: void show() { std::cout << "Base"; } }; int main() { Base obj; obj.show(); return 0; }

- **A.** Base
- **B.** Error
- **C.** Base Object
- **D.** Nothing

**Answer:** **A** (Base)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0698`*

### 699. What is the output of the following code? #include <iostream> class A { public: virtual void display() { std::cout << "A"; } }; class B : public A { public: void display() override { std::cout << "B"; } }; int main() { A *a = new B(); a->display(); return 0; }

- **A.** B
- **B.** AB
- **C.** Error
- **D.** A

**Answer:** **A** (B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0699`*

### 700. What is the purpose of the constructor in a class?

- **A.** To define member functions
- **B.** To initialize objects
- **C.** To destroy objects
- **D.** To allocate memory

**Answer:** **B** (To initialize objects)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0700`*

### 701. What is the result of the following code? #include <iostream> class Test { public: void func() { std::cout << "Test"; } }; int main() { Test *t = new Test(); t->func(); return 0; }

- **A.** Error
- **B.** Test
- **C.** Test Class
- **D.** Nothing

**Answer:** **B** (Test)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0701`*

### 702. What will be the output of the following code snippet? #include <iostream> class Base { public: virtual void show() { std::cout << "Base"; } }; class Derived : public Base { public: void show() override { std::cout << "Derived"; } }; int main() { Base *b = new Derived(); b->show(); delete b; return 0; }

- **A.** Base
- **B.** Base Derived
- **C.** Derived
- **D.** Error

**Answer:** **C** (Derived)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0702`*

### 703. What does the keyword 'this' refer to in a member function?

- **A.** Derived class
- **B.** Base class
- **C.** Current object
- **D.** Global variable

**Answer:** **C** (Current object)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0703`*

### 704. What will be the output of this program? #include <iostream> class Counter { public: static int count; Counter() { count++; } }; int Counter::count = 0; int main() { Counter c1, c2; std::cout << Counter::count; return 0; }

- **A.** 2
- **B.** 0
- **C.** Error
- **D.** 1

**Answer:** **A** (2)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0704`*

### 705. What is the output of the following code? #include <iostream> class A { public: int x; A(int val) : x(val) {} }; int main() { A a(10); std::cout << a.x; return 0; }

- **A.** 0
- **B.** A
- **C.** Error
- **D.** 10

**Answer:** **D** (10)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0705`*

### 706. What will be printed by the following code? #include <iostream> class Base { public: void display() { std::cout << "Base"; } }; class Derived : public Base { public: void display() { std::cout << "Derived"; } }; int main() { Derived d; d.display(); return 0; }

- **A.** Base
- **B.** Derived
- **C.** Error
- **D.** Base Derived

**Answer:** **B** (Derived)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0706`*

### 707. What will be the output of the following code? #include <iostream> class Test { public: void show() const { std::cout << "Test"; } }; int main() { Test t; t.show(); return 0; }

- **A.** Test Class
- **B.** Nothing
- **C.** Error
- **D.** Test

**Answer:** **D** (Test)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0707`*

### 708. What is the output of this code snippet? #include <iostream> class MyClass { public: int val; MyClass(int v) : val(v) {} }; int main() { MyClass obj(5); std::cout << obj.val; return 0; }

- **A.** MyClass
- **B.** Error
- **C.** 5
- **D.** 0

**Answer:** **C** (5)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0708`*

### 709. What will be printed by the following code? #include <iostream> class A { public: virtual void display() { std::cout << "A"; } }; class B : public A { public: void display() { std::cout << "B"; } }; int main() { A *a = new B(); a->display(); delete a; return 0; }

- **A.** B
- **B.** AB
- **C.** Error
- **D.** A

**Answer:** **A** (B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0709`*

### 710. What is the output of the following code? #include <iostream> class Base { public: virtual void print() { std::cout << "Base"; } }; class Derived : public Base { public: void print() override { std::cout << "Derived"; } }; int main() { Base *b = new Derived(); b->print(); return 0; }

- **A.** Base
- **B.** Error
- **C.** Base Derived
- **D.** Derived

**Answer:** **D** (Derived)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0710`*

### 711. What will be printed by the following code? #include <iostream> class Base { public: void func() { std::cout << "Base"; } }; class Derived : public Base { public: void func() { std::cout << "Derived"; } }; int main() { Base *b = new Derived(); b->func(); return 0; }

- **A.** Base Derived
- **B.** Derived
- **C.** Error
- **D.** Base

**Answer:** **D** (Base)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0711`*

### 712. What will the following code output? #include <iostream> class MyClass { public: void show() { std::cout << "Hello"; } }; int main() { MyClass obj; obj.show(); return 0; }

- **A.** Error
- **B.** Hello
- **C.** World
- **D.** MyClass

**Answer:** **B** (Hello)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0712`*

### 713. What is the output of the following code? #include <iostream> class A { public: A() { std::cout << "Constructor"; } }; int main() { A a; return 0; }

- **A.** Error
- **B.** Destructor
- **C.** Constructor
- **D.** Nothing

**Answer:** **C** (Constructor)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0713`*

### 714. What is the output of the following code? #include <iostream> class Test { public: static int x; }; int Test::x = 5; int main() { std::cout << Test::x; return 0; }

- **A.** 5
- **B.** 0
- **C.** Error
- **D.** Test

**Answer:** **A** (5)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0714`*

### 715. What is the output of the following code? #include <iostream> class Test { public: Test() { std::cout << "Test"; } }; int main() { Test t; return 0; }

- **A.** Test Class
- **B.** Test
- **C.** Error
- **D.** Nothing

**Answer:** **B** (Test)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0715`*

### 716. What is the output of the following code? #include <iostream> class MyClass { public: static int count; MyClass() { count++; } }; int MyClass::count = 0; int main() { MyClass obj1, obj2; std::cout << MyClass::count; return 0; }

- **A.** 2
- **B.** 1
- **C.** 0
- **D.** Error

**Answer:** **A** (2)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0716`*

### 717. What will be the output of this program? #include <iostream> class A { public: virtual void func() { std::cout << "A"; } }; class B : public A { public: void func() override { std::cout << "B"; } }; int main() { A *a = new B(); a->func(); delete a; return 0; }

- **A.** Error
- **B.** A
- **C.** B
- **D.** AB

**Answer:** **C** (B)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0717`*

### 718. What will be the output of this program? #include <iostream> class A { public: void show() { std::cout << "Hello from A"; } }; class B : public A { public: void show() { std::cout << "Hello from B"; } }; int main() { A *a = new B(); a->show(); delete a; return 0; }

- **A.** Hello from AHello from B
- **B.** Hello from A
- **C.** Error
- **D.** Hello from B

**Answer:** **B** (Hello from A)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0718`*

### 719. What will be printed by the following code? #include <iostream> class A { public: virtual void func() { std::cout << "A"; } }; class B : public A { public: void func() override { std::cout << "B"; } }; int main() { A *a = new A(); B b; a->func(); b.func(); return 0; }

- **A.** Error
- **B.** Nothing
- **C.** BA
- **D.** AB

**Answer:** **A** (Error)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0719`*

### 720. What is the output of the following C code? int x = 10, y = 20; int *p = &x, *q = &y; *p = *q; *q = 30; What are the values of x and y? a) x = 10, y = 20 b) x = 20, y = 30 c) x = 30, y = 20 d) x = 30, y = 30

- **A.** d
- **B.** b
- **C.** a
- **D.** c

**Answer:** **D** (c)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0720`*

### 721. What is the output of the following C code? int a = 5; int *p = &a; *p += 10; printf("%d", a); What will be printed? a) 5 b) 10 c) 15 d) 0

- **A.** b
- **B.** a
- **C.** c
- **D.** d

**Answer:** **C** (c)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0721`*

### 722. What will be the output of the following code? int arr[] = {1, 2, 3}; int *p = arr; printf("%d", *(p + 1)); What will be printed? a) 1 b) 2 c) 3 d) Error

- **A.** a
- **B.** d
- **C.** b
- **D.** c

**Answer:** **C** (b)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0722`*

### 723. What is the output of the following code? int x = 5; int *p = &x; int **q = &p; **q += 3; printf("%d", x); What will be printed? a) 5 b) 8 c) 3 d) 0

- **A.** b
- **B.** c
- **C.** a
- **D.** d

**Answer:** **A** (b)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0723`*

### 724. What is the output of the following C code? int x = 0; int *p = &x; *p = 10; printf("%d", *p); What will be printed? a) 0 b) 10 c) Error d) Undefined behavior

- **A.** c
- **B.** a
- **C.** b
- **D.** d

**Answer:** **C** (b)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0724`*

### 725. What is the output of the following code? int arr[3] = {10, 20, 30}; int *p = arr; printf("%d", *(p + 2)); What will be printed? a) 10 b) 20 c) 30 d) Error

- **A.** b
- **B.** d
- **C.** a
- **D.** c

**Answer:** **D** (c)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0725`*

### 726. What will be the output of the following code? int a = 1; int *p = &a; *p += 2; printf("%d", a); What will be printed? a) 1 b) 2 c) 3 d) 0

- **A.** a
- **B.** d
- **C.** b
- **D.** c

**Answer:** **D** (c)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0726`*

### 727. What is the output of the following C code? int a = 5; int *p = &a; int **q = &p; **q = 10; printf("%d", a); What will be printed? a) 5 b) 10 c) 0 d) Error

- **A.** c
- **B.** a
- **C.** d
- **D.** b

**Answer:** **D** (b)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0727`*

### 728. What is the output of the following code? int x = 3; int *p = &x; *p *= 2; printf("%d", x); What will be printed? a) 3 b) 6 c) 0 d) Error

- **A.** d
- **B.** b
- **C.** c
- **D.** a

**Answer:** **B** (b)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0728`*

### 729. What is the output of the following C code? int arr[5] = {1, 2, 3, 4, 5}; int *p = arr + 2; printf("%d", *(p - 1)); What will be printed? a) 1 b) 2 c) 3 d) 4

- **A.** a
- **B.** c
- **C.** b
- **D.** d

**Answer:** **C** (b)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0729`*

### 730. What will be the output of the following code? int x = 10; int *p = &x; *p += 5; printf("%d", *p); What will be printed? a) 10 b) 15 c) 5 d) Error

- **A.** d
- **B.** a
- **C.** c
- **D.** b

**Answer:** **D** (b)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0730`*

### 731. What is the output of the following C code? int x = 0; int *p = &x; *p = *p + 1; printf("%d", x); What will be printed? a) 0 b) 1 c) 2 d) Error

- **A.** b
- **B.** a
- **C.** c
- **D.** d

**Answer:** **A** (b)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0731`*

### 732. What will be the output of the following code? int x = 10; int *p = &x; printf("%d", ++(*p)); What will be printed? a) 10 b) 11 c) 12 d) Error

- **A.** c
- **B.** a
- **C.** d
- **D.** b

**Answer:** **D** (b)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0732`*

### 733. What is the output of the following C code? int a = 5; int *p = &a; printf("%d", *p++); What will be printed? a) 5 b) 0 c) Error d) Undefined behavior

- **A.** c
- **B.** b
- **C.** a
- **D.** d

**Answer:** **C** (a)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0733`*

### 734. What is the output of the following code? int x = 10; int *p = &x; *p = *p * 2; printf("%d", x); What will be printed? a) 10 b) 20 c) 5 d) 0

- **A.** d
- **B.** b
- **C.** a
- **D.** c

**Answer:** **B** (b)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0734`*

### 735. What is the output of the following C code? int arr[3] = {5, 10, 15}; int *p = arr; printf("%d", *(p + 1)); What will be printed? a) 5 b) 10 c) 15 d) Error

- **A.** b
- **B.** d
- **C.** a
- **D.** c

**Answer:** **A** (b)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0735`*

### 736. What will be the output of the following C++ code? #include <iostream> class Test { private: int value; public: Test() : value(5) {} int getValue() { return value; } }; int main() { Test t; std::cout << t.getValue(); return 0; } Output:

- **A.** 0
- **B.** Error
- **C.** Undefined
- **D.** 5

**Answer:** **D** (5)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0736`*

### 737. What will the following code print? #include <iostream> class Counter { private: int count; public: Counter() : count(0) {} void increment() { count++; } int getCount() { return count; } }; int main() { Counter c; c.increment(); std::cout << c.getCount(); return 0; } Output:

- **A.** 1
- **B.** 0
- **C.** 2
- **D.** Error

**Answer:** **A** (1)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0737`*

### 738. What will be the output of the following code? #include <iostream> class Rectangle { private: int width, height; public: Rectangle(int w, int h) : width(w), height(h) {} int area() { return width * height; } }; int main() { Rectangle r(5, 10); std::cout << r.area(); return 0; } Output:

- **A.** 15
- **B.** Error
- **C.** 50
- **D.** 5

**Answer:** **C** (50)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0738`*

### 739. What will be printed by the following program? #include <iostream> class Base { public: virtual void func() { std::cout << "Base"; } }; class Derived : public Base { public: void func() { std::cout << "Derived"; } }; int main() { Base* b = new Derived(); b->func(); return 0; } Output:

- **A.** BaseDerived
- **B.** Error
- **C.** Derived
- **D.** Base

**Answer:** **C** (Derived)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0739`*

### 740. What is the output of this code? #include <iostream> class MyClass { private: int a; public: MyClass() : a(10) {} int getA() { return a; } }; int main() { MyClass obj; std::cout << obj.getA(); return 0; } Output:

- **A.** Error
- **B.** 0
- **C.** 10
- **D.** Undefined

**Answer:** **C** (10)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0740`*

### 741. What will be the output of the following code? #include <iostream> class Sample { private: int num; public: Sample(int n) : num(n) {} void display() { std::cout << num; } }; int main() { Sample s(20); s.display(); return 0; } Output:

- **A.** Undefined
- **B.** Error
- **C.** 0
- **D.** 20

**Answer:** **D** (20)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0741`*

### 742. What does the following code output? #include <iostream> class Data { private: int value; public: Data(int v) : value(v) {} int getValue() { return value; } }; int main() { Data d(100); std::cout << d.getValue(); return 0; } Output:

- **A.** 100
- **B.** Undefined
- **C.** 0
- **D.** Error

**Answer:** **A** (100)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0742`*

### 743. What will be printed by the following program? #include <iostream> class Point { private: int x, y; public: Point(int a, int b) : x(a), y(b) {} void display() { std::cout << x << ", " << y; } }; int main() { Point p(3, 4); p.display(); return 0; } Output:

- **A.** Undefined
- **B.** 3, 4
- **C.** Error
- **D.** 0, 0

**Answer:** **B** (3, 4)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0743`*

### 744. What will be the output of the following C++ code? #include <iostream> class MyClass { private: int value; public: MyClass() : value(5) {} void setValue(int v) { value = v; } int getValue() { return value; } }; int main() { MyClass obj; obj.setValue(10); std::cout << obj.getValue(); return 0; } Output:

- **A.** 15
- **B.** Error
- **C.** 10
- **D.** 5

**Answer:** **C** (10)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0744`*

### 745. What does the following code output? #include <iostream> class Shape { public: virtual void draw() { std::cout << "Shape"; } }; class Circle : public Shape { public: void draw() { std::cout << "Circle"; } }; int main() { Shape* s = new Circle(); s->draw(); return 0; } Output:

- **A.** Shape
- **B.** Circle
- **C.** Error
- **D.** ShapeCircle

**Answer:** **B** (Circle)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0745`*

### 746. What will be printed by the following program? #include <iostream> class Base { public: void display() { std::cout << "Base"; } }; class Derived : public Base { public: void display() { std::cout << "Derived"; } }; int main() { Derived d; d.display(); return 0; } Output:

- **A.** Derived
- **B.** BaseDerived
- **C.** Error
- **D.** Base

**Answer:** **A** (Derived)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0746`*

### 747. What is the output of the following C++ code? #include <iostream> class Car { private: int speed; public: Car() : speed(100) {} int getSpeed() { return speed; } }; int main() { Car c; std::cout << c.getSpeed(); return 0; } Output:

- **A.** Error
- **B.** 100
- **C.** 0
- **D.** Undefined

**Answer:** **B** (100)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0747`*

### 748. What does the following code output? #include <iostream> class Calculator { public: int add(int a, int b) { return a + b; } }; int main() { Calculator c; std::cout << c.add(5, 3); return 0; } Output:

- **A.** Error
- **B.** 8
- **C.** 5
- **D.** 3

**Answer:** **B** (8)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0748`*

### 749. What will be the output of the following code? #include <iostream> class Example { private: int num; public: Example(int n) : num(n) {} void show() { std::cout << num; } }; int main() { Example e(42); e.show(); return 0; } Output:

- **A.** 42
- **B.** 0
- **C.** Error
- **D.** Undefined

**Answer:** **A** (42)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0749`*

### 750. What will be printed by the following program? #include <iostream> class MyClass { public: void print() { std::cout << "Hello"; } }; int main() { MyClass obj; obj.print(); return 0; } Output:

- **A.** Error
- **B.** Hello
- **C.** 0
- **D.** Undefined

**Answer:** **B** (Hello)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0750`*

### 751. What will be the output of the following code? #include <iostream> class Person { private: std::string name; public: Person(std::string n) : name(n) {} std::string getName() { return name; } }; int main() { Person p("Alice"); std::cout << p.getName(); return 0; } Output:

- **A.** Error
- **B.** Undefined
- **C.** 0
- **D.** Alice

**Answer:** **D** (Alice)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0751`*

### 752. What does the following code output? #include <iostream> class Animal { public: virtual void speak() { std::cout << "Animal"; } }; class Dog : public Animal { public: void speak() { std::cout << "Dog"; } }; int main() { Animal* a = new Dog(); a->speak(); return 0; } Output:

- **A.** AnimalDog
- **B.** Error
- **C.** Animal
- **D.** Dog

**Answer:** **D** (Dog)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0752`*

### 753. What will be the output of the following code? #include <iostream> class Sample { private: int num; public: Sample(int n) : num(n) {} int getNum() { return num; } }; int main() { Sample s(30); std::cout << s.getNum(); return 0; } Output:

- **A.** 30
- **B.** Error
- **C.** 0
- **D.** Undefined

**Answer:** **A** (30)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0753`*

### 754. What will the following code print? #include <iostream> class Box { private: int length; public: Box(int l) : length(l) {} int getLength() { return length; } }; int main() { Box b(15); std::cout << b.getLength(); return 0; } Output:

- **A.** 0
- **B.** Undefined
- **C.** Error
- **D.** 15

**Answer:** **D** (15)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0754`*

### 755. What does the following code output? #include <iostream> class Person { private: int age; public: Person(int a) : age(a) {} int getAge() { return age; } }; int main() { Person p(25); std::cout << p.getAge(); return 0; } Output:

- **A.** 25
- **B.** Undefined
- **C.** Error
- **D.** 0

**Answer:** **A** (25)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0755`*

### 756. What will be printed by the following program? #include <iostream> class Car { private: int speed; public: Car(int s) : speed(s) {} int getSpeed() { return speed; } }; int main() { Car c(80); std::cout << c.getSpeed(); return 0; } Output:

- **A.** Error
- **B.** 80
- **C.** 0
- **D.** Undefined

**Answer:** **B** (80)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH03-0756`*
