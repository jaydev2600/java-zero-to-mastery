# Day 01 — Introduction to Java

**Series:** Java
**Level:** Foundations, with follow-up questions for a Senior Java Developer interview  
**Example baseline:** Java 21, with no preview features or external dependencies

This lesson explains what Java is, why its compiled code can run across platforms, and how the JDK, runtime environment and JVM fit together. Java 21 is the fixed example baseline for this lesson; it is not a claim about the latest Java release.

## Learning objectives

By the end of this lesson, you should be able to:

- [Day 01 — Introduction to Java](#day-01--introduction-to-java)
  - [Learning objectives](#learning-objectives)
  - [1. How does a programming language work?](#1-how-does-a-programming-language-work)
  - [2. What challenges did developers face with C and C++?](#2-what-challenges-did-developers-face-with-c-and-c)
    - [1. Hardware-level problem: Different CPU architectures](#1-hardware-level-problem-different-cpu-architectures)
    - [2. Operating-system-level problem: Different APIs](#2-operating-system-level-problem-different-apis)
    - [3. Platform-specific builds](#3-platform-specific-builds)
    - [Other issues :](#other-issues-)
      - [1. Manual memory and resource management](#1-manual-memory-and-resource-management)
      - [2. Pointers and memory-safety bugs](#2-pointers-and-memory-safety-bugs)
      - [3. Complexity in large software projects](#3-complexity-in-large-software-projects)
      - [4. The broader problem: Building and maintaining software across platforms](#4-the-broader-problem-building-and-maintaining-software-across-platforms)
  - [3. Why was Java created?](#3-why-was-java-created)
  - [4. How does Java achieve platform independence?](#4-how-does-java-achieve-platform-independence)
    - [Java compilation and execution](#java-compilation-and-execution)
  - [5. C/C++ compilation vs Java compilation](#5-cc-compilation-vs-java-compilation)
    - [Traditional native compilation](#traditional-native-compilation)
    - [Java compilation](#java-compilation)
    - [Comparison: typical C/C++ and Java execution models](#comparison-typical-cc-and-java-execution-models)
  - [5. What is Java?](#5-what-is-java)
  - [6. A brief history](#6-a-brief-history)
  - [7. Main features and their practical meaning](#7-main-features-and-their-practical-meaning)
  - [8. What problem does platform independence solve?](#8-what-problem-does-platform-independence-solve)
    - [9. JDK, JRE and JVM: the high-level view](#9-jdk-jre-and-jvm-the-high-level-view)
  - [10. Internal working](#10-internal-working)
    - [10.1 What is bytecode?](#101-what-is-bytecode)
    - [10.2 From source code to execution](#102-from-source-code-to-execution)
    - [10.3 Interpreter and JIT compiler](#103-interpreter-and-jit-compiler)
    - [10.4 How Java achieves portability](#104-how-java-achieves-portability)
    - [10.5 What portability does not guarantee](#105-what-portability-does-not-guarantee)
  - [11. Code example](#11-code-example)
    - [11.1 Source](#111-source)
    - [11.2 Compile and run](#112-compile-and-run)
    - [11.3 Expected behavior](#113-expected-behavior)
    - [11.4 Inspect the bytecode](#114-inspect-the-bytecode)
    - [11.5 Optional portability exercise](#115-optional-portability-exercise)
  - [Real-world use cases](#real-world-use-cases)
  - [Common mistakes](#common-mistakes)
  - [Key takeaways](#key-takeaways)
  - [Knowledge-check questions](#knowledge-check-questions)
- [References](#references)

---

## 1. How does a programming language work?

A computer's CPU executes machine instructions. These instructions are represented in binary and are specific to the processor's instruction set. The CPU does not directly understand source code written in Java, C, C++, or Python.

Programmers write source code in a language they can understand. A compiler, interpreter, or a combination of runtime tools translates or executes that code so the computer can perform the requested operations.

For example:

```java
int a = 10;
int b = 20;
int result = a + b;
```

This is understandable Java source code, but it is not itself a sequence of CPU instructions. It must go through the language's execution process.

A simplified view is:

```mermaid
flowchart LR
    A["Source code"] --> B["Compiler / Interpreter / Runtime"]
    B --> C["Machine instructions (directly or through a runtime)"]
    C --> D["CPU executes the instructions"]

    classDef bigger font-size:18px;
    class A,B,C,D bigger;
```

The exact process depends on the programming language and its implementation.

---

## 2. What challenges did developers face with C and C++?

C and C++ are powerful languages. They are still used for operating systems, embedded software, game engines, browsers, and performance-critical applications. Java was not created because C and C++ were useless. It was created to offer a different development model, especially for portable applications and software that benefits from a managed runtime.

Some challenges associated with C and C++ include the following.

#### 1. Hardware-level problem: Different CPU architectures

Computers can use different processor architectures. Two common examples
are:

- **x86-64** --- commonly used by Intel and AMD desktop computers and
  servers.
- **ARM64** --- used by Apple Silicon Macs, many smartphones, and
  other devices.

These architectures have different instruction sets. Machine code compiled for one architecture generally cannot execute natively on a processor with a different instruction set.

For example:

```bash
gcc HelloWorld.c -o HelloWorld
```

The compiler creates a native executable for its selected target architecture. Copying that executable to a different architecture does not guarantee that it will run. You may need to compile the source code again for the new target.

**Important distinction:** C and C++ source code can be portable. The native executable produced by a compiler is generally target-specific.

#### 2. Operating-system-level problem: Different APIs

CPU architecture is not the only platform difference. Operating systems expose different APIs and system services.

Common operating systems include:

- Windows
- Linux
- macOS

For example, this C program uses the Windows API:

```c
#include <windows.h>

int main(void) {
    MessageBox(NULL, "Hello World", "My Application", MB_OK);
    return 0;
}
```

The Windows API used here is not available in the same form on Linux or macOS. A program that depends on operating-system-specific APIs may need platform-specific code or changes to work elsewhere.

There are therefore two separate portability concerns:

1.  **CPU architecture:** Does the target processor understand the executable's machine instructions?
2.  **Operating system:** Does the target operating system provide the APIs and services the program expects?

#### 3. Platform-specific builds

C and C++ compilers generally produce native machine code for a particular target operating system and processor architecture.

For example, a program built for Windows on an x86-64 processor will not normally run directly on Linux or on an ARM-based computer. Developers generally need to build and test the program for each target platform.

```mermaid
flowchart TD
    A["Same C/C++ source code"]

    A --> B["Windows compiler"]
    A --> C["Linux compiler"]

    B --> D["Windows executable"]
    C --> E["Linux executable"]
```

The source code may be portable, but the resulting native executable is usually platform-specific. Platform-specific APIs, libraries, compiler differences, and build settings can also require code changes.

---

### Other issues :

#### 1. Manual memory and resource management

C gives programmers explicit control over dynamic memory. For example:

```c
#include <stdlib.h>

int main(void) {
    int *number = malloc(sizeof(int));

    if (number == NULL) {
        return 1;
    }

    *number = 100;

    free(number);
    return 0;
}
```

The programmer must ensure that allocated memory is released correctly. Mistakes can cause problems such as:

- **Memory leaks:** Allocated memory is no longer needed but is not released.
- **Use-after-free:** Code accesses memory after it has been released.
- **Double free:** Code attempts to release the same allocation more than once.
- **Invalid memory access:** Code reads or writes memory it does not own.

C++ offers stronger resource-management techniques, including constructors, destructors, RAII, and smart pointers such as `std::unique_ptr` and `std::shared_ptr`. These techniques reduce many risks, but developers still need to understand object lifetimes and resource ownership.

#### 2. Pointers and memory-safety bugs

C and C++ allow direct manipulation of memory addresses through pointers.

```c
int number = 10;
int *ptr = &number;

printf("%d", *ptr);  // Reads the value stored at the address
```

Pointers are useful and important for systems programming. However, incorrect pointer use can lead to dangling pointers, out-of-bounds access, memory corruption, and crashes.

Java does not expose general-purpose pointers or pointer arithmetic to ordinary application code. Java references provide access to objects, while the JVM manages their memory.

#### 3. Complexity in large software projects

C++ offers extensive control and a large set of language features. That flexibility is valuable, but it can also increase the amount of complexity developers need to manage. Examples include:

- Object lifetimes and resource ownership.
- Templates and complex type relationships.
- Header files, compilation, and linking.
- Platform-specific APIs and build configurations.
- Memory-safety and concurrency bugs.

These are engineering challenges, not proof that C or C++ cannot be used for large applications. Both languages are used successfully in very large systems.

#### 4. The broader problem: Building and maintaining software across platforms

Imagine a company wants its application to run on:

- Windows computers
- Linux servers
- macOS development machines
- Systems using different CPU architectures

With native C or C++ applications, the company may need separate builds for different targets. It may also need platform-specific code where operating-system APIs differ.

This is not necessarily a weakness of C or C++. Native compilation is valuable for performance and hardware control. However, distributing the same application across many platforms can require extra build and maintenance work.

---

## 3. Why was Java created?

Java was developed at Sun Microsystems and publicly released in 1995. It was designed to make it easier to develop portable applications for different kinds of devices and computer systems.

One of Java's best-known goals was:

> Write Once, Run Anywhere (WORA)

The central idea was to compile Java source code into an intermediate form called **bytecode**, then run that bytecode on a **Java Virtual Machine (JVM)** available for the target platform.

Java also emphasized a managed runtime, automatic memory management, strong type checking, exception handling, and a standard library.

---

## 4. How does Java achieve platform independence?

Java uses an intermediate compilation step.

#### Java compilation and execution

```mermaid
flowchart TD
    A["`Java source code
    Program.java`"]

    B["`Java compiler
    (javac)`"]

    C["`Java bytecode
    Program.class
    (same bytecode)`"]

    A --> B --> C

    C --> D["Windows JVM"]
    C --> E["Linux JVM"]
    C --> F["macOS JVM"]

    D --> G["Windows OS"]
    E --> H["Linux OS"]
    F --> I["macOS"]

    G --> J["`Target CPU
    executes the instructions`"]

    H --> K["`Target CPU
    executes the instructions`"]

    I --> L["`Target CPU
    executes the instructions`"]
```

The Java compiler (`javac`) compiles `.java` source files into `.class` files containing bytecode. The bytecode is designed to be independent of a particular operating system or processor architecture.

A compatible JVM is provided for each supported platform. The JVM loads, verifies, and executes the bytecode. It can interpret bytecode and use Just-In-Time (JIT) compilation to turn frequently executed code into native machine code.

For example, the same Java `.class` files can generally run on Windows, Linux, and macOS, as long as a compatible JVM and required libraries are available.

**Important:** Java is not completely independent of the platform in every respect. Native libraries, operating-system integrations, file paths, environment settings, and other external dependencies can still introduce platform-specific behavior.

The key idea is:

**The Java application targets the JVM; the JVM handles platform-specific execution.**

---

## 5. C/C++ compilation vs Java compilation

#### Traditional native compilation

```mermaid
flowchart TD
    A["C/C++ source code"] --> B["Native compiler"]
    B --> C["Target-specific machine code"]
    C --> D["Target CPU"]
```

#### Java compilation

```mermaid
flowchart TD
    A["Java source code"] --> B["Java compiler (javac)"]
    B --> C["JVM bytecode (.class)"]
    C --> D["Platform-specific JVM"]
    D --> E["Target CPU"]
```

The major difference is the intermediate bytecode and the JVM runtime.

#### Comparison: typical C/C++ and Java execution models

| Aspect                     | C/C++                                                       | Java                                                                  |
| -------------------------- | ----------------------------------------------------------- | --------------------------------------------------------------------- |
| Typical compilation output | Native machine code for a target platform                   | JVM bytecode (`.class` files)                                         |
| Runtime model              | Usually runs as a native executable                         | Bytecode runs on a compatible JVM                                     |
| Portability                | Often requires a separate build for each target             | The same bytecode can run on different platforms with compatible JVMs |
| Memory management          | Explicit control; C++ also provides RAII and smart pointers | Automatic garbage collection for managed objects                      |
| Low-level memory access    | Pointers and pointer arithmetic are available               | No general-purpose pointer arithmetic in ordinary Java code           |
| Main execution dependency  | Target OS, architecture, and native libraries               | Compatible JVM and required libraries                                 |

**Source portability and binary portability are different.** Well-written C or C++ source can be portable. A cross-compiler can also build another target's binary without running on that target. Conversely, a Java application can contain platform-specific assumptions. Avoid the blanket statement that “C/C++ is not portable.”

---

## 5. What is Java?

Java is a **high-level, general-purpose, statically typed, class-based, object-oriented programming** language developed by **Sun Microsystems (now owned by Oracle)** and officially released in **1995**. Java was designed to make software development easier by providing features such as platform independence, object-oriented programming, automatic memory management, security, and multithreading. In its usual execution model, Java source is compiled into bytecode and executed by a Java Virtual Machine.

The word **Java** also refers to the platform: the JVM and standard libraries that applications use for tasks such as collections, file access and networking. The language describes how to write a program; the platform supplies the environment in which it runs.

Java follows the principle:

> **Write Once, Run Anywhere (WORA).**

This means that Java code can run on different operating systems, such as Windows, macOS, and Linux, provided that a compatible Java Virtual Machine (JVM) is available.

## 6. A brief history

| Milestone                                                                             | Why it matters                                                                          |
| ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| 1991: work began at Sun Microsystems on the Green Project and the language called Oak | The early work addressed software for different kinds of consumer devices.              |
| James Gosling designed Oak, with contributions from a wider team                      | Java developed through collaboration, rather than being a single-person implementation. |
| 1995: Sun publicly introduced Java                                                    | Its portability model became central to the language's identity.                        |

The useful historical connection is the design problem: software needed to move between different machines without rebuilding all application logic for every target.

---

## 7. Main features and their practical meaning

**Features of Java**

Java provides several important features that make it a popular programming language.

| #   | Feature                           | Description                                                                                                                                                  |
| --- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | **Simple**                        | Java has a relatively simple syntax inspired by C and C++. It removes complex features such as explicit pointer manipulation and manual memory deallocation. |
| 2   | **Object-Oriented**               | Java supports object-oriented programming concepts such as classes, objects, inheritance, polymorphism, abstraction, and encapsulation.                      |
| 3   | **Platform Independent**          | Java source code is compiled into bytecode, which can run on any platform with a compatible JVM.                                                             |
| 4   | **Portable**                      | Java provides consistent language specifications and standard libraries, helping programs behave consistently across different platforms.                    |
| 5   | **Architecture Neutral**          | Java bytecode is not designed for one specific processor architecture. The JVM handles the underlying hardware differences.                                  |
| 6   | **Secure**                        | Java provides features such as bytecode verification, class loading controls, type safety, and runtime security mechanisms.                                  |
| 7   | **Robust**                        | Java provides strong type checking, exception handling, automatic memory management, and runtime checks to help reduce errors.                               |
| 8   | **Multithreaded**                 | Java supports multithreading, allowing multiple threads to execute concurrently within a program.                                                            |
| 9   | **High Performance**              | Java uses JIT compilation and runtime optimizations to improve execution performance.                                                                        |
| 10  | **Distributed**                   | Java provides networking APIs and libraries that help developers build distributed and network-based applications.                                           |
| 11  | **Dynamic**                       | Java supports dynamic class loading, reflection, and runtime linking, allowing applications to work with classes at runtime.                                 |
| 12  | **Interpreted and Compiled**      | Java source code is compiled into bytecode, which the JVM executes using interpretation and JIT compilation.                                                 |
| 13  | **Automatic Memory Management**   | Java provides Garbage Collection (GC), which automatically identifies and reclaims memory occupied by objects that are no longer reachable.                  |
| 14  | **Strongly and Statically Typed** | Java requires variables to have declared types, and many type-related errors are detected during compilation.                                                |

**Key Point:**

- Java bytecode is platform independent.
- JVM is platform dependent.

**Where Is Java Used?**

Java is widely used in different areas of software development.

| Area                    | Examples                                         |
| ----------------------- | ------------------------------------------------ |
| Enterprise Applications | Banking, insurance, business applications        |
| Web Applications        | E-commerce platforms, REST APIs                  |
| Backend Development     | Spring Boot, Spring Framework                    |
| Android Development     | Android applications (alongside other languages) |
| Distributed Systems     | Microservices, large-scale backend systems       |
| Cloud Applications      | Cloud-based enterprise applications              |
| Big Data                | Apache Hadoop, Apache Kafka ecosystem            |

**Summary**

Java is a general-purpose programming language designed to make applications portable, secure, robust, and easier to develop.

Its major strengths include:

- **Platform Independence:** Write Once, Run Anywhere.
- **Object-Oriented Programming:** Organizes code using classes and objects.
- **Automatic Memory Management:** Garbage Collection manages object memory.
- **Multithreading:** Supports concurrent execution.
- **Security and Robustness:** Provides runtime checks, type safety, and exception handling.
- **High Performance:** Uses JIT compilation and runtime optimizations.

---

## 8. What problem does platform independence solve?

Here, a **platform** includes the operating system and CPU architecture. For native programs, executable formats, calling conventions and required libraries also matter.

Consider two target environments:

| Target | Operating system | CPU architecture |
| ------ | ---------------- | ---------------- |
| A      | Windows          | x86-64           |
| B      | macOS            | ARM64            |

A native executable built for A usually cannot run directly on B. The CPU instruction set and operating-system interfaces differ. Java's usual approach moves much of that target-specific work into the runtime: distribute the same class files, then use a compatible runtime built for each target.

---

### 9. JDK, JRE and JVM: the high-level view

| Term | Expanded name            | Responsibility                                                                                                                                            |
| ---- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| JDK  | Java Development Kit     | Development tools, such as `javac` and `javap`, plus the components needed to run Java programs.                                                          |
| JRE  | Java Runtime Environment | The runtime concept: a JVM, standard libraries and supporting components needed to execute applications. Historically also a separately packaged product. |
| JVM  | Java Virtual Machine     | The JVM is the virtual machine that loads, verifies, and executes Java bytecode. It provides the runtime environment in which Java bytecode runs.         |

For learning and compiling Java, install a **JDK**. An IDE uses a configured JDK; the IDE itself is not a substitute for the compiler and runtime.

Modern packaging needs a qualification: Oracle stopped offering separate JRE and Server JRE downloads with JDK 11. That did not remove the runtime concept or imply that every vendor uses identical packaging. Custom runtime images can be assembled with `jlink`. The old “JDK contains a JRE folder” diagram should therefore be treated as a historical layout, not a universal directory structure.

```text
JDK = Development tools + Runtime components (including the JVM)
```

---

## 10. Internal working

#### 10.1 What is bytecode?

Bytecode is the instruction representation used by the JVM. It is **not** x86-64 or ARM64 machine code. A class file also contains information such as version identifiers, type and method descriptions, and a constant pool; it is more than a list of instructions.

The JVM specification defines the meaning of this binary format. Compatible implementations on different platforms can therefore execute the same class file.

#### 10.2 From source code to execution

| Stage        | What happens                                                                                                                     |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| Write source | A developer writes a `.java` file.                                                                                               |
| Compile      | `javac` checks the source and produces one or more `.class` files. One source file can produce multiple class files.             |
| Launch       | The `java` launcher starts a JVM and selects the application's entry point.                                                      |
| Load         | Class loaders locate class definitions needed by the application.                                                                |
| Link         | The JVM verifies class-file code, prepares class state and resolves symbolic references as required. Resolution can be deferred. |
| Initialize   | Required class initialization runs before the relevant active use.                                                               |
| Execute      | The JVM executes the program, using the strategies provided by that implementation.                                              |

This is a simplified lifecycle, not a claim that every class is loaded or every reference resolved before the application starts. Class loading and related work can continue while the program runs.

#### 10.3 Interpreter and JIT compiler

The JVM does not necessarily execute every bytecode instruction by interpreting it forever. Modern JVM implementations, such as HotSpot, use a combination of interpretation, runtime profiling, and **Just-In-Time (JIT) compilation**.

**How it works:**

1. **Interpretation:** The JVM interpreter reads bytecode instructions and executes them.
2. **Profiling:** The JVM monitors program execution to identify frequently executed methods and code sections (hot code).
3. **JIT Compilation:** The JIT compiler compiles frequently executed bytecode into native machine instructions.
4. **Optimization:** The JIT compiler uses runtime information to optimize the generated machine code.
5. **Execution:** The JVM can execute the compiled native code directly instead of repeatedly interpreting the same bytecode.

**Difference between `javac` and JIT compiler**

| Feature             | `javac`                                | JIT compiler                               |
| ------------------- | -------------------------------------- | ------------------------------------------ |
| Execution time      | Build time                             | Runtime                                    |
| Input               | `.java` source                         | JVM bytecode                               |
| Output              | `.class` bytecode                      | Native machine code                        |
| Purpose             | Compile Java source                    | Improve execution performance              |
| Platform dependency | Produces platform-independent bytecode | Generates environment-specific native code |

#### 10.4 How Java achieves portability

Portability depends on several cooperating contracts:

1. **Standard class-file format:** compiled instructions have the same specified meaning across compatible JVMs.
2. **Defined language behavior:** for example, Java's `int` is a signed 32-bit type across platforms.
3. **Standard APIs:** application code can request common operations through Java libraries.
4. **Platform-specific runtime implementations:** runtime code handles the underlying OS and CPU differences.

For the example in this lesson:

| Shared artifact            | Destination       | Required runtime                                |
| -------------------------- | ----------------- | ----------------------------------------------- |
| The same `HelloJava.class` | Windows on x86-64 | A compatible Java runtime built for that target |
| The same `HelloJava.class` | macOS on ARM64    | A compatible Java runtime built for that target |
| The same `HelloJava.class` | Linux on x86-64   | A compatible Java runtime built for that target |

**The JVM specification is platform-neutral; a particular JVM binary is built for a platform.** Its implementation can also contain native support code for platform services.

#### 10.5 What portability does not guarantee

A compatible class-file format is necessary, but the whole application also needs:

- A runtime that supports the class-file version and required APIs.
- Compatible application libraries and any required Java modules.
- Correct native libraries for the destination OS and architecture, if native integration is used.
- Suitable configuration, file permissions, external services and resources.
- Deliberate handling of environment differences such as paths, locale and time zone.

For example, JNI allows Java code to call a native library, but it does not convert a Windows native library into a macOS library. Likewise, using Java's `Path` API helps construct paths for a filesystem; it does not create a missing directory or grant permission to use it.

---

## 11. Code example

This example makes compilation, execution and platform information observable. Additional code is unnecessary for the historical and conceptual sections.

#### 11.1 Source

**Source file:**

```java
public class HelloJava {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
        System.out.println("OS: " + System.getProperty("os.name"));
        System.out.println("Architecture: " + System.getProperty("os.arch"));
        System.out.println("Java version: " + System.getProperty("java.version"));
    }
}
```

The program prints a fixed greeting followed by information reported by its runtime. `System.getProperty` retrieves the documented system properties.

#### 11.2 Compile and run

Check the available tools:

```shell
java -version
javac -version
```

Compile and launch:

```shell
javac HelloJava.java
java HelloJava
```

The compiler writes `out/HelloJava.class`. The launch command uses `out` as the classpath and identifies the class by its name, without `.class`.

#### 11.3 Expected behavior

The greeting is always the same. The next three lines depend on the runtime and machine. An illustrative output is:

```text
Hello, Java!
OS: Linux
Architecture: amd64
Java version: 21.0.13.1
```

Different system-property values are expected on other platforms. Portability means the program can run there with its specified behavior; it does not mean operating-system information becomes identical.

#### 11.4 Inspect the bytecode

```shell
javap -classpath out -c HelloJava
```

The output includes the constructor and the `main` method. Around the first print statement, you will see instructions such as:

| Instruction     | Role in the first print statement  |
| --------------- | ---------------------------------- |
| `getstatic`     | Retrieve the `System.out` field.   |
| `ldc`           | Load the greeting string constant. |
| `invokevirtual` | Invoke `println`.                  |

This command disassembles bytecode; it does not show the native machine instructions that a JIT compiler might later generate. Exact formatting and constant-pool indexes can vary.

#### 11.5 Optional portability exercise

Copy the already compiled `HelloJava.class` to an `out` directory on another OS/CPU combination with a compatible Java 21 runtime. From the directory containing `out`, run:

```shell
java HelloJava
```

Do not recompile on the second machine for this exercise: reusing the class file is the behavior being demonstrated. A single successful run on one machine does not establish that the application has been tested across platforms.

---

## Real-world use cases

The following are application-design examples based on the portability model described above.

| Situation                                               | How these ideas help                                                          | What still needs checking                                                |
| ------------------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Developing a backend on a laptop and deploying to Linux | The compiled application can be reused with an appropriate server runtime.    | Runtime release, dependencies, configuration and service connectivity.   |
| Promoting a build from testing to production            | Teams can move the same built artifact between environments.                  | The deployment environments must satisfy the artifact's requirements.    |
| Moving a service from x86-64 to ARM64 infrastructure    | Pure Java application code may not need rebuilding solely for the CPU change. | Runtime availability, native dependencies and performance on the target. |
| Sharing a Java library across teams                     | A JAR can distribute reusable compiled classes.                               | Minimum Java release and compatible dependency versions.                 |
| Integrating an existing C/C++ library                   | JNI connects Java application code to native functionality.                   | Native binaries and their dependencies must match the target.            |

For senior interviews, connect the language feature to a deployment decision. “Java is platform independent” becomes useful when you can also explain which artifact is reusable and which environmental requirements must still be satisfied.

## Common mistakes

| Mistake or failure case                                                  | Why it fails or misleads                                                                    | How to avoid it                                                           |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| “The same JVM installation runs on every OS and CPU.”                    | A runtime installation contains target-specific components.                                 | Choose the runtime build for the destination platform.                    |
| `UnsupportedClassVersionError` on a server                               | A class file targets a newer release than the runtime supports.                             | Align build and runtime targets; inspect dependency requirements too.     |
| `javac` is unavailable, although `java` works                            | The compiler is missing from the selected installation or is not on `PATH`.                 | Install/select a JDK and check both commands.                             |
| Running `java HelloJava.class`                                           | Class launch mode expects a class name.                                                     | Use `java -cp out HelloJava` for this example.                            |
| “Could not find or load main class HelloJava”                            | The classpath, working directory or class name is wrong.                                    | Run from the lesson folder and point `-cp` to `out`.                      |
| Saving the public `HelloJava` class as `hello.java`                      | Ordinary `javac` compilation requires the filename to match the public class.               | Use `HelloJava.java`, including capitalization.                           |
| Assuming bytecode verification guarantees a secure application           | Verification checks class-file constraints, not business authorization or input validation. | Apply application security controls independently.                        |
| Calling Java “purely interpreted”                                        | Implementations can generate and optimize native code.                                      | Distinguish the JVM contract from an implementation's execution strategy. |
| Hard-coding a Windows path or assuming a native library works everywhere | The application introduces an environment dependency.                                       | Configure locations and provide compatible native dependencies.           |

---

## Key takeaways

- A CPU executes machine instructions; it does not directly understand high-level Java, C, or C++ source code.
- Compilers and runtime systems translate or execute source code so the CPU can perform the required operations.
- C and C++ provide substantial low-level control, but that control can require careful memory, resource, and platform management.
- C and C++ are still powerful and widely used; Java did not replace them for every kind of software.
- C/C++ source portability should be distinguished from native-binary portability.
- Java names both a programming language and a software platform.
- Java compiles source code into platform-independent bytecode.
- `javac` compiles source, while a JIT compiler can generate native code during execution.
- The usual build produces class files containing bytecode and metadata.
- A compatible JVM on each platform executes that bytecode, which gives Java much of its portability.
- The JVM specification is platform-neutral; a runtime binary is platform-specific.
- Java's garbage collector manages memory for ordinary objects, while developers must still manage resources such as files and database connections.
- A JDK supplies development tools and runtime components; JRE remains a useful runtime concept despite changes in product packaging.
- Runtime versions, dependencies, native integrations and environment assumptions determine whether a complete application is portable.
- Compile, run and inspect the example so you can explain each artifact and command from observation.

**The central idea:** Java was designed to make application development more portable and to provide a managed runtime, while C and C++ continue to offer valuable control and performance for many kinds of software.

---

## Knowledge-check questions

Try answering these questions without looking at the notes:

1. Why can't a CPU directly execute Java source code?
2. What is the difference between a compiler and an interpreter?
3. Why does a native C/C++ executable usually need a separate build for another operating system or processor architecture?
4. What can happen when dynamically allocated memory is not released in C?
5. What is a pointer, and why can incorrect pointer usage be dangerous?
6. What problem were Java bytecode and the JVM designed to address?
7. What is Java, and what does the term Java platform mean?
8. Why is Java platform independent while a JVM build is platform specific?
9. What is bytecode, and how does it differ from native machine code?
10. What is the difference between a JVM specification, implementation and instance?
11. How do JDK, JRE and JVM differ, and what is needed in production?
12. How does Java portability compare with C/C++ portability?
13. Is Java compiled or interpreted, and how do javac and JIT differ?
14. What does `javac` produce?
15. Does garbage collection mean Java developers never need to close or release resources? Why?
16. What does the phrase “Write Once, Run Anywhere” mean, and what conditions must be met for it to work?
17. Can code compiled with JDK 21 run on Java 17?
18. What happens to portability when an application uses native libraries?
19. Does launching a .java file mean Java skips compilation?
20. What happens between launching a class and executing main?
21. How would you verify that a Java application is portable?

---

# References

The Java SE 21 references intentionally match the example baseline. Historical sources below are used for history; use the specifications and tool manuals for execution behavior.

| Area                                          | Official reference                                               |
| --------------------------------------------- | ---------------------------------------------------------------- |
| Language definition and features              | [Java Language Specification, Chapter 1][jls-intro]              |
| Java language and platform overview           | [Oracle: About the Java Technology][technology]                  |
| Early history                                 | [Oracle: A Brief History of Java — PDF][history]                 |
| Oak and the original design team              | [Java Language Specification: original preface][history-preface] |
| JVM purpose and implementation choices        | [JVM Specification, Chapter 1][jvms-intro]                       |
| Class-file independence and runtime structure | [JVM Specification, Chapter 2][jvms-structure]                   |
| Primitive types and specified ranges          | [JLS §4.2: Primitive Types and Values][jls-types]                |
| Class-file contents and versions              | [JVMS §4.1: The ClassFile Structure][class-format]               |
| Loading, linking and initialization           | [JVM Specification, Chapter 5][jvms-loading]                     |
| Compilation and release targets               | [The javac Command][javac]                                       |
| Class and source-file launch modes            | [The java Command][java]                                         |
| Bytecode inspection                           | [The javap Command][javap]                                       |
| Runtime system properties                     | [System API][system]                                             |
| Runtime optimization                          | [HotSpot Performance Enhancements: Tiered Compilation][hotspot]  |
| Oracle JRE packaging changes                  | [Migration Guide: Significant Changes in JDK 11][jdk-packaging]  |
| Custom runtime images                         | [The jlink Command][jlink]                                       |
| Native interoperability                       | [JNI Specification: Introduction][jni]                           |
| Filesystem behavior                           | [Path API][path]                                                 |
| C/C++ targets and cross-compilation           | [Clang: Cross-compilation][clang]                                |

[jls-intro]: https://docs.oracle.com/javase/specs/jls/se21/html/jls-1.html
[technology]: https://docs.oracle.com/javase/tutorial/getStarted/intro/definition.html
[history]: https://www.oracle.com/a/ocom/docs/dc/ww-brief-history-java-infographic.pdf
[history-preface]: https://docs.oracle.com/javase/specs/jls/se6/html/j.preface.html
[jvms-intro]: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-1.html
[jvms-structure]: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html
[jls-types]: https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.2
[class-format]: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html#jvms-4.1
[jvms-loading]: https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html
[javac]: https://docs.oracle.com/en/java/javase/21/docs/specs/man/javac.html
[java]: https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html
[javap]: https://docs.oracle.com/en/java/javase/21/docs/specs/man/javap.html
[system]: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/System.html
[hotspot]: https://docs.oracle.com/en/java/javase/21/vm/java-hotspot-virtual-machine-performance-enhancements.html
[jdk-packaging]: https://docs.oracle.com/en/java/javase/21/migrate/significant-changes-jdk-release.html
[jlink]: https://docs.oracle.com/en/java/javase/21/docs/specs/man/jlink.html
[jni]: https://docs.oracle.com/en/java/javase/21/docs/specs/jni/intro.html
[path]: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Path.html
[clang]: https://clang.llvm.org/docs/CrossCompilation.html
