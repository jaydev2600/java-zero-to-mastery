## Day 01 — Introduction to Java: Interview Questions and Answers

[Back to the Day 01 lesson](./day-01-introduction-to-java.md)
**Scope:** Java fundamentals, portability and the execution model.

Questions

[Day 01 — Introduction to Java: Interview Questions and Answers](#day-01--introduction-to-java-interview-questions-and-answers)

- [Day 01 — Introduction to Java: Interview Questions and Answers](#day-01--introduction-to-java-interview-questions-and-answers)
- [1. What is Java, and how does the language differ from the platform?](#1-what-is-java-and-how-does-the-language-differ-from-the-platform)
- [2. Why is Java platform independent if the JVM is platform dependent?](#2-why-is-java-platform-independent-if-the-jvm-is-platform-dependent)
- [3. What is bytecode, and how does it differ from native machine code?](#3-what-is-bytecode-and-how-does-it-differ-from-native-machine-code)
- [4. What is the difference between a JVM specification, implementation and instance?](#4-what-is-the-difference-between-a-jvm-specification-implementation-and-instance)
- [5. How do JDK, JRE and JVM differ, and what is needed in production?](#5-how-do-jdk-jre-and-jvm-differ-and-what-is-needed-in-production)
- [6. How does Java portability differ from C and C++ portability?](#6-how-does-java-portability-differ-from-c-and-c-portability)
- [7. Is Java compiled or interpreted, and where does the JIT fit?](#7-is-java-compiled-or-interpreted-and-where-does-the-jit-fit)
- [8. Can code compiled with JDK 21 run on Java 17?](#8-can-code-compiled-with-jdk-21-run-on-java-17)
- [9. What happens to portability when an application uses native libraries?](#9-what-happens-to-portability-when-an-application-uses-native-libraries)
- [10. Does running a source file with `java` skip compilation?](#10-does-running-a-source-file-with-java-skip-compilation)
- [11. What happens between launching a class and executing `main`?](#11-what-happens-between-launching-a-class-and-executing-main)
- [12. How would you verify that a Java application is portable?](#12-how-would-you-verify-that-a-java-application-is-portable)
- [Answering at a senior level](#answering-at-a-senior-level)
- [Official references](#official-references)

---

<a id="q1"></a>

## 1. What is Java, and how does the language differ from the platform?

**Model answer:**

Java is a general-purpose, statically typed language built around classes and objects, with support for concurrent programming. The language defines the syntax and meaning of a program. The Java platform provides the runtime environment and standard libraries that applications use. These are related concepts: a language feature such as a class belongs to the language, while an API such as the collections library belongs to the platform.

In the usual execution model, a compiler translates Java source into class files, and a compatible runtime executes them. Understanding both layers matters when diagnosing whether a failure is a source compilation problem, a missing dependency or a runtime compatibility problem.

**Reference:** [Java Language Specification, Chapter 1](https://docs.oracle.com/javase/specs/jls/se21/html/jls-1.html).

<a id="q2"></a>

## 2. Why is Java platform independent if the JVM is platform dependent?

**Model answer:**

Java normally targets the JVM's standardized instruction set and class-file format instead of a particular physical CPU. A JVM implementation for Windows on x86-64 and one for macOS on ARM64 can therefore execute the same compatible class files. Each implementation supplies the connection to its own operating system and processor.

The portable unit is the application bytecode, while the installed runtime is specific to the target platform. This works when the runtime supports the class-file version and required APIs, dependencies are available, and the application avoids unsupported platform assumptions. For example, a pure Java calculation service can reuse its JAR across those systems without rebuilding the application for each CPU.

**Follow-up:** Does platform independence guarantee identical performance? No; JVM implementation, hardware and workload affect performance.

**Reference:** [JVM Specification, Introduction](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-1.html).

<a id="q3"></a>

## 3. What is bytecode, and how does it differ from native machine code?

**Model answer:**

Bytecode is the instruction representation understood by the JVM. Native machine code contains instructions for a physical processor architecture. A `.class` file is a structured binary file: it contains information such as its format version, constant pool, fields, methods and attributes. Method bytecode is part of that structure; a class file is more than a flat list of instructions.

The JVM reads this representation and executes its meaning, potentially generating native code at runtime. This separation allows the application artifact to remain portable while execution is adapted to the target machine. When investigating compatibility or generated instructions, inspect class files with JDK tools instead of treating them as readable source text.

**Reference:** [JVM Specification, Chapter 4: The class File Format](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html).

<a id="q4"></a>

## 4. What is the difference between a JVM specification, implementation and instance?

**Model answer:**

The JVM specification defines an abstract machine: the class-file format, instructions and required execution behavior. An implementation is software that obeys that specification, such as HotSpot. A JVM instance is a running execution environment created from an implementation. For a normal command-line application, launching a separate Java process starts a separate instance with its own runtime state.

The specification does not require a particular garbage collector, memory layout or optimization strategy. Consequently, two conforming implementations can run the same application and expose the same required behavior while having different performance characteristics. In production discussions, I distinguish a specification guarantee from a HotSpot behavior and from a setting applied to one running process.

**Reference:** [JVM Specification, Chapter 2: The Structure of the JVM](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html).

<a id="q5"></a>

## 5. How do JDK, JRE and JVM differ, and what is needed in production?

**Model answer:**

The JVM executes class files. A Java runtime environment combines the JVM with the libraries and supporting components needed to run applications. A JDK supplies runtime capabilities plus development tools, including the Java compiler. Developers need a JDK for the compile-and-run workflow used in this lesson.

Modern packaging needs care: the historical diagram showing a physical `jre` directory inside every JDK does not describe current modular JDK layouts. Oracle stopped offering separate JRE downloads for JDK 11 and later; that does not mean runtime functionality disappeared or that all vendors package products identically. Production needs a suitable runtime and application dependencies. A full JDK or an appropriately constructed runtime image may meet those requirements.

**References:** [Migration guide: runtime images and deployment](https://docs.oracle.com/en/java/javase/21/migrate/migrating-jdk-8-later-jdk-releases.html), [JDK 11 packaging changes](https://docs.oracle.com/en/java/javase/21/migrate/significant-changes-jdk-release.html).

<a id="q6"></a>

## 6. How does Java portability differ from C and C++ portability?

**Model answer:**

Portable C or C++ source can often be compiled for several target platforms. In a typical native build, the resulting executable depends on the target CPU, operating system, binary format, calling conventions and libraries. A Windows x86-64 executable therefore is not directly interchangeable with a macOS ARM64 executable. Cross-compilation can produce another platform's binary without compiling on that platform itself.

Java normally distributes a different artifact: JVM class files, often packaged in a JAR. Compatible platform-specific runtimes execute that shared artifact. The useful distinction is source portability versus binary portability. Neither model removes the need to consider platform-specific APIs, native dependencies or application assumptions, and C/C++ are not inherently incapable of portable software.

**References:** [Clang cross-compilation: targets and toolchains](https://clang.llvm.org/docs/CrossCompilation.html), [JVM class-file portability](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-1.html).

<a id="q7"></a>

## 7. Is Java compiled or interpreted, and where does the JIT fit?

**Model answer:**

In the standard workflow, Java source is compiled into bytecode before execution. A typical HotSpot runtime then combines interpretation with just-in-time compilation. It gathers execution information and can compile frequently executed code into native instructions, with different optimization levels. The generated code runs on the current processor.

`javac` and the JIT are therefore different compilers with different inputs and responsibilities. `javac` produces distributable class files from Java source; the JIT optimizes execution inside a running JVM. This also explains why a brief startup measurement may not represent a long-running service's performance. The JVM specification permits different execution strategies, so HotSpot's particular compilation pipeline is not a universal requirement.

**Follow-up:** Does every method have to be JIT-compiled? No; compilation decisions depend on execution, configuration and implementation.

**References:** [HotSpot tiered compilation](https://docs.oracle.com/en/java/javase/21/vm/java-hotspot-virtual-machine-performance-enhancements.html), [JVM implementation freedom](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html).

<a id="q8"></a>

## 8. Can code compiled with JDK 21 run on Java 17?

**Model answer:**

It depends on the compilation target and dependencies. JDK 21's default output targets Java 21, so Java 17 cannot load that newer class-file format. A typical result is `UnsupportedClassVersionError`. If the application uses Java 17-compatible language features and APIs, compiling with `javac --release 17` targets Java 17 and checks against the supported API surface for that release.

Using only `--target` is insufficient protection against accidentally compiling calls to newer APIs. The `--release` option is the safer starting point. It does not rewrite incompatible third-party dependencies or prove all runtime behavior. I also check dependency requirements and execute tests on the oldest Java runtime the application promises to support.

**References:** [javac: `--release`](https://docs.oracle.com/en/java/javase/21/docs/specs/man/javac.html), [JVM class-loading errors](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html).

<a id="q9"></a>

## 9. What happens to portability when an application uses native libraries?

**Model answer:**

JNI allows Java code to interact with native libraries written in languages such as C and C++. The Java portion can remain portable, but the native binary must be compatible with the target operating system, architecture and relevant native interfaces. Packaging a native library inside a JAR does not change the binary's platform requirements.

For a service using a vendor's native integration, I would identify supported platform combinations, select the correct native artifact during packaging, and test loading and real operations on each target. I would also document how the library is located at runtime. A standardized Java interface to native code does not make one native build executable on every platform.

**Reference:** [JNI Specification, Chapter 1](https://docs.oracle.com/en/java/javase/21/docs/specs/jni/intro.html).

<a id="q10"></a>

## 10. Does running a source file with `java` skip compilation?

**Model answer:**

No. For the single-file example in this lesson, `java examples/HelloJava.java` uses the Java launcher's source-file mode. In Java 21, it compiles the source in memory and executes the resulting class. It does not need to leave a `.class` file beside the source. Compilation still occurs, even though the user runs one command instead of separate compiler and launcher commands.

By contrast, `javac -d out examples/HelloJava.java` writes class files to the output directory, and `java -cp out HelloJava` launches the compiled class. The explicit two-step workflow is useful for learning bytecode, inspecting generated files and understanding what an application build produces. Source-file mode changes the workflow, not Java's execution model.

**Reference:** [java launcher: source-file mode](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html#using-source-file-mode-to-launch-single-file-source-code-programs).

<a id="q11"></a>

## 11. What happens between launching a class and executing `main`?

**Model answer:**

For the traditional entry point used here, the launcher starts the JVM and identifies the initial class. The runtime loads that class and links it. Linking includes verification of class-file constraints, preparation of runtime structures and static storage, and resolution of symbolic references. Resolution can occur lazily; the JVM does not have to resolve every referenced class before the application starts.

The initial class is initialized before its `main` method runs. Initialization includes executing applicable static initialization code; preparation and initialization are different steps. This distinction is useful when diagnosing an application that fails before its first statement in `main`: the failure may concern loading, linkage or initialization rather than the method body.

**Reference:** [JVM Specification, Chapter 5: Loading, Linking and Initializing](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html).

<a id="q12"></a>

## 12. How would you verify that a Java application is portable?

**Model answer:**

I would first define the supported operating systems, CPU architectures and Java versions. Then I would build the application once for its intended Java baseline and run the same artifact through meaningful tests on that support matrix. The tests should cover application behavior and interactions with files, external programs and native dependencies.

I would review hardcoded paths, filename case assumptions, character encodings, locale-dependent formatting and time-zone defaults. Java's `Path` API helps construct paths using the target file system, but a path can still be system dependent. My acceptance criterion is that the application's documented behavior works in each supported environment; successful compilation alone is insufficient evidence. The particular test matrix is an engineering decision based on the application's contract.

**Reference:** [Java SE Path API and system-dependent paths](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Path.html). The verification approach above is practical guidance derived from the portability boundaries discussed in this lesson.

---

## Answering at a senior level

- State what the platform guarantees and what depends on the implementation or environment.
- Use a concrete example, such as moving the same service JAR from a developer laptop to a Linux server.
- Separate source compatibility, class-file compatibility, API availability and dependency compatibility.
- Explain how you would diagnose or verify the claim instead of repeating a slogan.

## Official references

| Reference                                                                                                                                   | Use it to study                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| [Java Language Specification — Introduction](https://docs.oracle.com/javase/specs/jls/se21/html/jls-1.html)                                 | Language characteristics and compilation model.                |
| [JVM Specification — Introduction](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-1.html)                                         | Bytecode and the platform-independent class-file format.       |
| [JVM Specification — Structure](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html)                                            | Abstract machine, runtime areas and implementation choices.    |
| [JVM Specification — Class File Format](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html)                                    | Class-file structure and versioning.                           |
| [JVM Specification — Loading, Linking and Initializing](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html)                    | Startup stages and linkage behavior.                           |
| [javac command](https://docs.oracle.com/en/java/javase/21/docs/specs/man/javac.html)                                                        | Compiler output and targeting an earlier release.              |
| [java command](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html)                                                          | Class launching and source-file mode.                          |
| [Oracle JDK migration guide](https://docs.oracle.com/en/java/javase/21/migrate/migrating-jdk-8-later-jdk-releases.html)                     | Modular runtime images and deployment.                         |
| [Significant JDK changes](https://docs.oracle.com/en/java/javase/21/migrate/significant-changes-jdk-release.html)                           | Oracle's JRE packaging changes beginning with JDK 11.          |
| [HotSpot performance enhancements](https://docs.oracle.com/en/java/javase/21/vm/java-hotspot-virtual-machine-performance-enhancements.html) | Tiered compilation and native code generation.                 |
| [JNI specification — Introduction](https://docs.oracle.com/en/java/javase/21/docs/specs/jni/intro.html)                                     | Java interoperability with native code.                        |
| [Path API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Path.html)                                            | File-system-dependent path behavior.                           |
| [Clang cross-compilation documentation](https://clang.llvm.org/docs/CrossCompilation.html)                                                  | Native targets, toolchains and platform-specific dependencies. |
