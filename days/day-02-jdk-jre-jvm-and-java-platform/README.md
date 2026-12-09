# Day 02 — JVM, JRE, JDK | Java SE, Jakarta EE, Java ME | First Java Program

**Series:** Java
**Level:** Foundations, with follow-up questions for a Senior Java Developer interview  
**Example baseline:** Java 21, with no preview features or external dependencies

## Learning objectives

By the end of this lesson, you should be able to:

- [Day 02 — JVM, JRE, JDK | Java SE, Jakarta EE, Java ME | First Java Program](#day-02--jvm-jre-jdk--java-se-jakarta-ee-java-me--first-java-program)
  - [Learning objectives](#learning-objectives)
  - [1. What are JVM, JRE, and JDK?](#1-what-are-jvm-jre-and-jdk)
  - [2. Java SE vs Java EE / Jakarta EE vs Java ME](#2-java-se-vs-java-ee--jakarta-ee-vs-java-me)
  - [3. How Java achieves platform independence](#3-how-java-achieves-platform-independence)
  - [4. Internal working: compile and execute lifecycle](#4-internal-working-compile-and-execute-lifecycle)
  - [5. Code example: Hello World](#5-code-example-hello-world)
  - [6. Real-world use cases](#6-real-world-use-cases)
  - [Common mistakes and how to avoid them](#common-mistakes-and-how-to-avoid-them)
  - [Interview questions](#interview-questions)
  - [Key takeaways](#key-takeaways)
  - [Official references](#official-references)

---

## 1. What are JVM, JRE, and JDK?

#### 1.1 JVM — Java Virtual Machine

The **Java Virtual Machine** is an abstract machine specified by the Java Virtual Machine Specification. An implementation of that specification loads and executes Java class files containing **bytecode**.

The JVM handles or coordinates:

- **Class loading:** Finds class definitions and loads them when needed.
- **Linking:** Verifies bytecode, prepares class data, and resolves symbolic references as needed.
- **Initialization:** Runs class initialization logic (for example, static initializers).
- **Execution:** Interprets bytecode and, in many high-performance JVMs such as HotSpot, compiles frequently executed code to optimized native machine code using a **Just-In-Time (JIT) compiler**.
- **Memory management:** Manages runtime data areas such as the heap and Java stacks; implementations such as HotSpot provide garbage collection.
- **Runtime services:** Supports threads, exceptions, and interoperability with native code.

**Key distinction:** The _JVM specification_ is platform-neutral, while a particular JVM _implementation binary_ is built for a specific operating system and processor architecture.

#### 1.2 JRE — Java Runtime Environment

The **Java Runtime Environment** is the set of components needed to **run** Java programs, traditionally described as:

```text
JRE = JVM + standard runtime libraries + supporting runtime components
```

A traditional JRE did not include `javac`, the Java source-code compiler. It was intended for running Java applications rather than developing them.

**Modern Java nuance:** Since JDK 11, Oracle and OpenJDK have not distributed the old standalone JRE in the same traditional format. A Java application can run with the runtime included in a JDK, or with a custom runtime image produced using a tool such as `jlink`. Other vendors may offer runtime-only packages. Avoid claiming that a separate JRE installation is always mandatory.

#### 1.3 JDK — Java Development Kit

The **Java Development Kit** provides the tools to **develop, build, test, package, diagnose, and run** Java software. It includes a runtime implementation and command-line utilities.

**A. Common JDK Tools**

| Tool      | Full Name                     | Typical Purpose                                                                                             |
| --------- | ----------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `javac`   | Java Compiler                 | Compiles Java source files (`.java`) into bytecode (`.class`).                                              |
| `java`    | Java Application Launcher     | Launches and executes Java applications using the JVM.                                                      |
| `jshell`  | Java Shell                    | Provides an interactive environment to execute Java code without creating a complete Java class or project. |
| `javadoc` | Java Documentation Generator  | Generates HTML documentation from Java source code and its comments.                                        |
| `jar`     | Java Archive Tool             | Packages Java classes and resources into a JAR file.                                                        |
| `jdb`     | Java Debugger                 | Helps developers debug Java applications by setting breakpoints and inspecting program execution.           |
| `javap`   | Java Class File Disassembler  | Displays information about compiled `.class` files, including methods, fields, and bytecode.                |
| `jdeps`   | Java Dependency Analysis Tool | Analyzes dependencies between Java classes, packages, and modules.                                          |
| `jlink`   | Java Linker                   | Creates custom runtime images containing only the required modules.                                         |
| `jmod`    | Java Module Tool              | Creates and manages JMOD files used by the Java module system.                                              |

**B. JVM Monitoring and Diagnostic Tools**

| Tool       | Typical Purpose                                                                     |
| ---------- | ----------------------------------------------------------------------------------- |
| `jps`      | Lists running Java processes on the local machine.                                  |
| `jstack`   | Displays thread stack traces of a running Java process.                             |
| `jmap`     | Provides information about heap memory and heap dumps.                              |
| `jstat`    | Monitors JVM performance statistics, including garbage collection and memory usage. |
| `jcmd`     | Sends diagnostic commands to a running JVM process.                                 |
| `jconsole` | Provides a graphical interface for monitoring JVM memory, threads, and performance. |
| `jfr`      | Provides access to Java Flight Recorder recordings for performance analysis.        |
| `jhsdb`    | Provides advanced JVM debugging and serviceability tools.                           |

**The traditional mental model is:**

```mermaid
flowchart TB
    subgraph JDK["JDK (Java Development Kit)"]
        direction TB

        A["Development Tools: javac, jar, javadoc"]

        subgraph JRE["JRE (Java Runtime Environment)"]
            direction TB

            B["Java Class Libraries and Runtime Services"]

            subgraph JVM["JVM (Java Virtual Machine)"]
                direction TB
                C["Class Loader"]
                D["Bytecode Verifier"]
                E["Execution Engine (Interpreter + JIT)"]
                C --> D --> E
            end
        end
    end

    style JDK fill:#e3f2fd,stroke:#1565c0,stroke-width:3px
    style JRE fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
    style JVM fill:#fff3e0,stroke:#ef6c00,stroke-width:3px
```

This is a **conceptual relationship**, not a promise about the physical folder structure of recent JDKs.

#### 1.4 JVM vs JRE vs JDK

| Question                          | JVM                             | JRE                   | JDK                               |
| --------------------------------- | ------------------------------- | --------------------- | --------------------------------- |
| What is it?                       | Bytecode execution engine       | Runtime environment   | Developer toolkit with runtime    |
| Can it execute Java bytecode?     | Yes                             | Yes, through its JVM  | Yes, through its included runtime |
| Includes standard Java libraries? | Not by itself as an abstract VM | Yes                   | Yes                               |
| Includes the `javac` compiler?    | No                              | No                    | Yes                               |
| Primary role                      | Execute programs                | Run deployed programs | Build and run programs            |
| Platform-specific implementation? | Yes                             | Yes                   | Yes                               |

**Interview summary:** The JDK is what you normally install for development. The JRE is the concept of a Java runtime installation. The JVM is the component that executes class-file bytecode.

---

## 2. Java SE vs Java EE / Jakarta EE vs Java ME

#### 2.1 Java SE — Java Platform, Standard Edition

The accurate official abbreviation is **Java SE**, not “JSE.” Java SE (Java Platform, Standard Edition) is the standard Java platform that provides the core features, libraries, APIs, and runtime environment required to develop and run general-purpose Java applications.

**2.1.1. What Does Java SE Provide?**

Java SE provides the following major components:

| Component                  | Purpose                                                   | Examples                                              |
| -------------------------- | --------------------------------------------------------- | ----------------------------------------------------- |
| Java Programming Language  | Provides the syntax and rules for writing Java programs.  | Classes, Objects, Interfaces, Inheritance             |
| JVM (Java Virtual Machine) | Executes Java bytecode.                                   | Class loading, bytecode execution, garbage collection |
| Core Java APIs             | Provides built-in libraries for common programming tasks. | `java.lang`, `java.util`, `java.io`                   |
| Networking APIs            | Supports network communication.                           | `java.net`                                            |
| Database Connectivity      | Provides APIs to connect and interact with databases.     | JDBC                                                  |
| Concurrency APIs           | Supports multithreaded and concurrent programming.        | `Thread`, `ExecutorService`                           |
| GUI APIs                   | Provides libraries to build graphical user interfaces.    | AWT, Swing                                            |

**Uses:** Command-line tools, libraries, desktop programs, backend components, and the foundation of many server-side applications.

**2.1.2. Java SE Architecture (Simplified)**

```mermaid
---
config:
  theme: base
  flowchart:
    htmlLabels: true
    rankSpacing: 55
    padding: 15
---
flowchart TB

    A["<div style='width:650px;text-align:center;padding:18px 0'><b>Java Applications</b><br/><span style='color:#666'>Desktop, command-line and backend applications</span></div>"]

    B["<div style='width:650px;text-align:center;padding:18px 0'><b>Java SE APIs and Libraries</b><br/><span style='color:#666'>Collections, I/O, Networking, JDBC, Concurrency, etc.</span></div>"]

    C["<div style='width:650px;text-align:center;padding:18px 0'><b>JVM (Java Virtual Machine)</b><br/><span style='color:#666'>Executes Java bytecode</span></div>"]

    D["<div style='width:650px;text-align:center;padding:18px 0'><b>Operating System and Hardware</b><br/><span style='color:#666'>Windows, Linux, macOS, etc.</span></div>"]

    A --> B --> C --> D

    style A fill:#E9EDF9,stroke:#E9EDF9,stroke-width:0px
    style B fill:#E7F4EF,stroke:#E7F4EF,stroke-width:0px
    style C fill:#EFEAF9,stroke:#EFEAF9,stroke-width:0px
    style D fill:#EXEAF9,stroke:transparent,stroke-width:0px

    linkStyle default stroke:#666,stroke-width:2px
```

---

#### 2.2 Java EE — Java Platform, Enterprise Edition (historical name)

**Java EE** added specifications for enterprise and server-side Java development. Its successor is **Jakarta EE**, maintained through the Eclipse Foundation. It is not a replacement for Java SE: enterprise technologies build on the standard Java platform.

**Java EE (Java Platform, Enterprise Edition)** was an enterprise Java platform designed to build large-scale, distributed, secure, and robust enterprise applications. It extended Java SE by providing additional APIs, specifications, and services required to develop enterprise-level applications such as banking systems, e-commerce platforms, and business management systems.

**Important:** Java EE is the historical name. It was contributed by Oracle to the Eclipse Foundation and continued under the new name **Jakarta EE**. Jakarta EE is the successor to Java EE.

**Evolution of Java EE:**

| Platform   | Maintained By      |
| ---------- | ------------------ |
| Java EE    | Oracle             |
| Jakarta EE | Eclipse Foundation |

**2.2.1. What Does Java EE Provide?**

Java EE provides enterprise-level APIs and specifications for developing large-scale applications.

| Component / Technology                  | Purpose                                                                                                              | Example                             |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| Servlet                                 | Handles HTTP requests and responses on the server side.                                                              | `HttpServlet`                       |
| JSP (JavaServer Pages)                  | Creates dynamic web pages using Java.                                                                                | JSP pages                           |
| JPA (Java Persistence API)              | Provides an API for database persistence and object-relational mapping.                                              | Entity, `EntityManager`             |
| EJB (Enterprise JavaBeans)              | Provides enterprise business components and services.                                                                | Stateless Session Beans             |
| JAX-RS                                  | Provides APIs for developing RESTful web services.                                                                   | REST APIs                           |
| JAX-WS                                  | Provides APIs for developing SOAP-based web services.                                                                | SOAP services                       |
| JMS (Java Message Service)              | Supports asynchronous communication through messaging.                                                               | Message Queues                      |
| CDI (Contexts and Dependency Injection) | Provides dependency injection and contextual lifecycle management.                                                   | `@Inject`                           |
| Bean Validation                         | Provides validation of Java objects.                                                                                 | `@NotNull`, `@Size`                 |
| JTA (Java Transaction API)              | Manages transactions across multiple resources and ensures transactional operations can be committed or rolled back. | `UserTransaction`, `@Transactional` |

**Uses:** Enterprise web applications, business systems, and API services. Application servers and compatible runtimes provide implementations of the specifications. **Spring and Spring Boot are separate frameworks**, though they can integrate with technologies from the Jakarta ecosystem.

**Naming detail for interviews:** Modern Jakarta EE APIs use the `jakarta.*` namespace. Many older Java EE APIs used `javax.*`; a namespace migration may be required when upgrading applications.

**2.2.2. Java EE Architecture (Simplified)**

```mermaid
---
config:
  theme: base
  flowchart:
    htmlLabels: true
    rankSpacing: 55
    padding: 15
---
flowchart TB

    A["<div style='width:650px;text-align:center;padding:18px 0'><b>Client Tier</b><br/><span style='color:#666'>Web Browsers | Desktop Applications | Mobile Applications</span></div>"]

    B["<div style='width:650px;text-align:center;padding:18px 0'><b>Web Tier</b><br/><span style='color:#666'>Handles HTTP Requests and Responses | Servlet | JSP</span></div>"]

    C["<div style='width:650px;text-align:center;padding:18px 0'><b>Business Tier</b><br/><span style='color:#666'>Business Logic | Transactions | Business Services | EJB | CDI</span></div>"]

    D["<div style='width:650px;text-align:center;padding:18px 0'><b>Data Tier</b><br/><span style='color:#666'>Database Operations | Persistence | JPA | JDBC</span></div>"]

    A --> B --> C --> D

    style A fill:#E9EDF9,stroke:#E9EDF9,stroke-width:0px
    style B fill:#E7F4EF,stroke:#E7F4EF,stroke-width:0px
    style C fill:#EFEAF9,stroke:#EFEAF9,stroke-width:0px
    style D fill:#FFF2E5,stroke:#FFF2E5,stroke-width:0px

    linkStyle default stroke:#666,stroke-width:2px
```

**2.2.3. Java EE vs Jakarta EE**

Java EE evolved into Jakarta EE after the enterprise Java technologies were transferred to the Eclipse Foundation.

| Feature           | Java EE                            | Jakarta EE                                                      |
| ----------------- | ---------------------------------- | --------------------------------------------------------------- |
| Full Name         | Java Platform, Enterprise Edition  | Jakarta Platform, Enterprise Edition                            |
| Status            | Historical platform name           | Successor and actively evolving platform                        |
| Organization      | Oracle                             | Eclipse Foundation                                              |
| Package Namespace | `javax.*`                          | `jakarta.*` (starting with Jakarta EE 9)                        |
| Purpose           | Enterprise application development | Modern enterprise and cloud-native Java application development |

---

#### 2.3 Java ME — Java Platform, Micro Edition

**Java ME (Java Platform, Micro Edition)** is a Java platform designed for developing applications that run on resource-constrained devices with limited memory, processing power, and other hardware capabilities.

**Java ME** targets constrained and embedded environments, including certain sensors, gateways, feature phones, and other small devices. It provides profiles, configurations, and APIs appropriate to the target device rather than assuming the entire Java SE environment. It provides a lightweight Java runtime environment and a collection of APIs specifically designed for embedded systems, mobile devices, and Internet of Things (IoT) devices.

Java ME is a smaller and more resource-efficient platform compared to Java SE.

**Uses:** Specialized embedded and resource-constrained software. Java ME should not be confused with Android's Java/Kotlin application environment, which is different.

**2.3.1. What Does Java ME Provide?**

Java ME provides lightweight components and APIs for developing applications on devices with limited hardware resources.

| Component / Technology                        | Purpose                                                                                                   | Example                           |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------- |
| CLDC (Connected Limited Device Configuration) | Provides a basic set of Java libraries and virtual machine capabilities for resource-constrained devices. | Sensors, embedded devices         |
| CDC (Connected Device Configuration)          | Provides a Java runtime and APIs for more powerful embedded devices.                                      | Set-top boxes, smart devices      |
| MIDP (Mobile Information Device Profile)      | Provides APIs for developing applications on mobile devices.                                              | Mobile games, mobile applications |
| Java ME Embedded                              | Provides a lightweight Java runtime for embedded and IoT devices.                                         | Smart meters, industrial sensors  |
| Java ME Web Services                          | Enables communication with web services from Java ME applications.                                        | Web service communication         |
| Java ME Bluetooth API                         | Provides Bluetooth communication capabilities.                                                            | Bluetooth-enabled devices         |
| Java ME Messaging API                         | Supports messaging capabilities on mobile devices.                                                        | SMS messaging                     |

**2.3.2. Java ME Architecture (Simplified)**

```mermaid
---
config:
  theme: base
  flowchart:
    htmlLabels: true
    rankSpacing: 55
    padding: 15
---
flowchart TB

    A["<div style='width:650px;text-align:center;padding:18px 0'><b>Java ME Applications</b><br/><span style='color:#666'>Mobile Applications | Embedded Systems | Resource-Constrained Devices</span></div>"]

    B["<div style='width:650px;text-align:center;padding:18px 0'><b>Optional Packages</b><br/><span style='color:#666'>Bluetooth | Messaging | Web Services APIs</span></div>"]

    C["<div style='width:650px;text-align:center;padding:18px 0'><b>Profile</b><br/><span style='color:#666'>Device-Specific APIs | MIDP (Mobile Information Device Profile)</span></div>"]

    D["<div style='width:650px;text-align:center;padding:18px 0'><b>Configuration</b><br/><span style='color:#666'>Core Java Libraries | Virtual Machine Capabilities | CLDC | CDC</span></div>"]

    E["<div style='width:650px;text-align:center;padding:18px 0'><b>Device Hardware and Operating System</b><br/><span style='color:#666'>Mobile Devices | Embedded Devices | Limited-Memory Systems</span></div>"]

    A --> B --> C --> D --> E

    style A fill:#E9EDF9,stroke:#E9EDF9,stroke-width:0px
    style B fill:#E7F4EF,stroke:#E7F4EF,stroke-width:0px
    style C fill:#EFEAF9,stroke:#EFEAF9,stroke-width:0px
    style D fill:#FFF2E5,stroke:#FFF2E5,stroke-width:0px
    style E fill:#F0F0F0,stroke:#F0F0F0,stroke-width:0px

    linkStyle default stroke:#666,stroke-width:2px
```

**2.3.3. Java ME Configurations**

Java ME traditionally provides two major configurations:

| Configuration | Full Name                              | Typical Purpose                                                                              |
| ------------- | -------------------------------------- | -------------------------------------------------------------------------------------------- |
| CLDC          | Connected Limited Device Configuration | Designed for devices with limited memory, processing power, and network capabilities.        |
| CDC           | Connected Device Configuration         | Designed for more powerful embedded devices with greater memory and processing capabilities. |

**2.3.4. Java ME vs Java SE**

| Feature             | Java SE                                             | Java ME                                         |
| ------------------- | --------------------------------------------------- | ----------------------------------------------- |
| Full Name           | Java Platform, Standard Edition                     | Java Platform, Micro Edition                    |
| Purpose             | General-purpose Java development                    | Mobile and embedded application development     |
| Target Devices      | Desktop computers and servers                       | Resource-constrained and embedded devices       |
| Memory Requirements | Designed for systems with relatively more resources | Optimized for limited memory                    |
| APIs                | Provides a comprehensive set of standard Java APIs  | Provides a smaller, device-oriented set of APIs |
| Runtime             | Standard Java runtime environment                   | Lightweight, device-specific Java runtime       |
| Examples            | Desktop applications, backend applications          | Embedded devices, sensors, feature phones       |

**2.3.5. Real-World Applications of Java ME**

Java ME was designed to support applications running on devices such as:

- Feature phones and older mobile phones.
- Smart cards and embedded systems (note: Java Card is a separate platform).
- Smart meters and industrial sensors.
- Television set-top boxes.
- Printers and other connected devices.
- Internet of Things (IoT) devices.

**2.3.6. Java ME Today**

Java ME was particularly popular in older mobile phones and embedded devices.

Today, Java ME continues to be relevant in certain embedded and IoT environments, although **Android and iOS** have largely replaced it for mainstream smartphone application development.

**In simple words:** Java ME is a lightweight Java platform designed to develop applications for devices with limited hardware resources, such as embedded systems, feature phones, and IoT devices.

---

#### 2.4 Java Platform Editions Compared

Java provides different platform editions designed for different application requirements and hardware environments.

| Feature               | Java SE                                                               | Java EE (Jakarta EE)                                       | Java ME                                        |
| --------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------- |
| Full Name             | Java Platform, Standard Edition                                       | Java Platform, Enterprise Edition (historical name)        | Java Platform, Micro Edition                   |
| Primary Purpose       | General-purpose Java application development                          | Enterprise application development                         | Mobile and embedded application development    |
| Target Environment    | Desktop computers and servers                                         | Enterprise servers and distributed systems                 | Resource-constrained and embedded devices      |
| Main Focus            | Core Java features, APIs and libraries                                | Enterprise-level APIs, services and specifications         | Lightweight runtime and device-specific APIs   |
| Key Technologies      | Collections, JDBC, I/O, Networking, Concurrency                       | Servlet, JPA, EJB, JAX-RS, JMS, CDI, JTA                   | CLDC, CDC, MIDP                                |
| Hardware Requirements | General-purpose computing resources                                   | Server-grade computing resources                           | Limited memory and processing power            |
| Typical Applications  | Desktop applications, command-line applications, backend applications | Banking systems, e-commerce platforms, ERP and CRM systems | Embedded systems, feature phones, IoT devices  |
| Current Name / Status | Java SE                                                               | Jakarta EE is the successor to Java EE                     | Used in specific embedded and IoT environments |

**Important Points to Remember**

- **Java SE:** The foundation of Java programming. It provides core language features, standard libraries and runtime specifications.
- **Java EE:** Historically designed for enterprise application development. It evolved into **Jakarta EE** under the Eclipse Foundation.
- **Java ME:** Designed for lightweight applications running on mobile and resource-constrained embedded devices.

**In simple words:**

- Java SE → General-purpose Java development.
- Java EE / Jakarta EE → Enterprise application development.
- Java ME → Mobile and embedded application development.

---

## 3. How Java achieves platform independence

A traditional native program is compiled into instructions and an executable format tied to the target platform. Java usually takes a two-stage approach:

```text
                    HelloWorld.java
                           |
                     javac compiler
                           |
                    HelloWorld.class
                     (JVM bytecode)
                           |
             +-------------+-------------+
             |             |             |
         Windows JVM    Linux JVM     macOS JVM
             |             |             |
         Native code   Native code    Native code
             |             |             |
         Windows/CPU   Linux/CPU     macOS/CPU
```

1. You write source code in a `.java` file.
2. The `javac` compiler checks it and emits `.class` bytecode files.
3. The same compatible `.class` files can be provided to different JVM implementations.
4. Each JVM loads, verifies, and executes the bytecode on its own OS/processor combination.
5. Many JVMs optimize frequently executed methods with JIT compilation to native instructions.

This is the basis of **Write Once, Run Anywhere (WORA)**.

**Portability is conditional, not absolute.** Important exceptions:

- The target JVM must support the compiled bytecode's Java class-file version.
- OS-dependent file paths, file permissions, environment variables, encodings, and line endings can affect behavior.
- JNI/native libraries and third-party components with platform-specific binaries may require separate builds.
- Different providers, runtime configurations, optional modules, and APIs can change practical compatibility.
- Architecture-specific behavior in external libraries may still matter even if your own Java bytecode is portable.

**Interview nuance:** Java _bytecode_ is portable. A particular **JVM executable** is not: you obtain a suitable JVM for Windows/x64, Linux/ARM64, macOS/ARM64, etc.

---

## 4. Internal working: compile and execute lifecycle

Java follows a two-stage process to execute a program:

1. **Compilation:** Converts Java source code (`.java`) into platform-independent bytecode (`.class`).
2. **Execution:** The JVM loads, verifies, initializes, and executes the generated bytecode.

The following diagram illustrates the complete lifecycle:

### Java Compilation and Execution Lifecycle

```mermaid
---
config:
  theme: base
  flowchart:
    htmlLabels: true
    rankSpacing: 55
    padding: 15
---
flowchart TB

    A["<div style='width:650px;text-align:center;padding:18px 0'><b>Java Source Code (.java)</b><br/><span style='color:#666'>Human-readable Java program</span></div>"]

    B["<div style='width:650px;text-align:center;padding:18px 0'><b>Java Compiler (javac)</b><br/><span style='color:#666'>Compiles Java source code into bytecode</span></div>"]

    C["<div style='width:650px;text-align:center;padding:18px 0'><b>Java Bytecode (.class)</b><br/><span style='color:#666'>Platform-independent bytecode</span></div>"]

    D["<div style='width:650px;text-align:center;padding:18px 0'><b>Java Application Launcher (java)</b><br/><span style='color:#666'>Launches the Java application</span></div>"]

    E["<div style='width:650px;text-align:center;padding:18px 0'><b>JVM Starts</b><br/><span style='color:#666'>Initializes the Java Virtual Machine</span></div>"]

    F["<div style='width:650px;text-align:center;padding:18px 0'><b>Class Loading</b><br/><span style='color:#666'>Loads required classes into the JVM</span></div>"]

    G["<div style='width:650px;text-align:center;padding:18px 0'><b>Linking</b><br/><span style='color:#666'>Verification | Preparation | Resolution (as required)</span></div>"]

    H["<div style='width:650px;text-align:center;padding:18px 0'><b>Initialization</b><br/><span style='color:#666'>Executes class initialization logic and initializes static fields</span></div>"]

    I["<div style='width:650px;text-align:center;padding:18px 0'><b>Bytecode Execution</b><br/><span style='color:#666'>Interpreter | JIT Compiler</span></div>"]

    J["<div style='width:650px;text-align:center;padding:18px 0'><b>Program Output</b><br/><span style='color:#666'>Application executes and produces results</span></div>"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J

    style A fill:#E9EDF9,stroke:#E9EDF9,stroke-width:0px
    style B fill:#E7F4EF,stroke:#E7F4EF,stroke-width:0px
    style C fill:#EFEAF9,stroke:#EFEAF9,stroke-width:0px
    style D fill:#FFF2E5,stroke:#FFF2E5,stroke-width:0px
    style E fill:#E9EDF9,stroke:#E9EDF9,stroke-width:0px
    style F fill:#E7F4EF,stroke:#E7F4EF,stroke-width:0px
    style G fill:#EFEAF9,stroke:#EFEAF9,stroke-width:0px
    style H fill:#FFF2E5,stroke:#FFF2E5,stroke-width:0px
    style I fill:#E9EDF9,stroke:#E9EDF9,stroke-width:0px
    style J fill:#E7F4EF,stroke:#E7F4EF,stroke-width:0px

    linkStyle default stroke:#666,stroke-width:2px
```

#### 4.1 Source Code (`.java`)

The first step is writing Java source code in a file with the `.java` extension.

Java source code is human-readable code written according to Java programming language syntax and rules.

**Example:**

Create a file named `Main.java`:

```java
public class Main {

    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

At this stage:

- The file contains Java source code.
- It is written by the developer.
- It cannot be directly executed by the CPU.
- It must first be compiled into bytecode.

#### 4.2 Compilation Using Java Compiler (`javac`)

The Java compiler (`javac`) converts Java source code into platform-independent bytecode.

**Command:**

```bash
javac Main.java
```

**Compilation process:**

1. The compiler reads the Java source code.
2. It checks the syntax and performs semantic checks, including type checking.
3. It reports compilation errors if the source code is invalid.
4. If compilation succeeds, it generates Java bytecode.
5. The generated bytecode is stored in a `.class` file.

**Output:**

```text
Main.class
```

**Important points:**

- `javac` is part of the JDK.
- Bytecode is an intermediate instruction format.
- Bytecode is not native machine code.
- The generated `.class` file is designed to be platform-independent.

#### 4.3 Bytecode (`.class`)

Bytecode is an intermediate representation of a Java program generated by the Java compiler.

It contains instructions that the JVM understands and can execute.

**Important characteristics:**

- Bytecode is platform-independent.
- It is stored in `.class` files.
- It is not directly executed by the CPU.
- It is designed to be executed by a compatible JVM.
- It contains information about classes, methods, fields, and other runtime structures.

For example:

```text
Main.java
    |
    | javac Main.java
    v
Main.class
```

The same compatible `.class` file can be executed on different operating systems using their respective JVM implementations.

#### 4.4 Java Application Launcher (`java`)

After compilation, the Java application can be executed using the `java` command.

**Command:**

```bash
java Main
```

The `java` command is the Java application launcher.

Its responsibilities include:

1. Processing command-line options and application arguments.
2. Locating the application's main class or module.
3. Starting the JVM.
4. Passing control to the JVM to execute the application.

**Important:**

- `javac` compiles Java source code.
- `java` launches Java applications.
- The JVM is responsible for loading and executing Java bytecode.

#### 4.5 JVM Starts

When the Java application launcher starts the JVM, the JVM initializes the runtime environment required to execute the application.

The JVM prepares and manages several runtime components, including:

- Class Loader Subsystem
- Runtime Data Areas
- Execution Engine
- Garbage Collector
- Native Method Interface

**Major JVM components:**

| Component                     | Purpose                                                        |
| ----------------------------- | -------------------------------------------------------------- |
| Class Loader Subsystem        | Loads Java classes into the JVM.                               |
| Runtime Data Areas            | Provides memory areas required for program execution.          |
| Execution Engine              | Executes bytecode using interpretation and JIT compilation.    |
| Garbage Collector             | Automatically reclaims memory occupied by unreachable objects. |
| Native Method Interface (JNI) | Allows Java code to interact with native code.                 |

#### 4.6 Class Loading

**Class loading** is the process through which the JVM locates the binary representation of a class and loads it into memory.

The Class Loader Subsystem is responsible for loading classes required by the application.

Class files can be loaded from locations such as:

- Directories
- JAR files
- Module paths
- Other sources supported by class loaders

**Class loading involves:**

1. Locating the required class.
2. Reading its binary representation.
3. Creating the corresponding runtime representation inside the JVM.

Java uses different built-in class loaders:

| Class Loader             | Purpose                                                                  |
| ------------------------ | ------------------------------------------------------------------------ |
| Bootstrap Class Loader   | Loads essential Java platform classes.                                   |
| Platform Class Loader    | Loads platform classes and modules.                                      |
| Application Class Loader | Loads application classes from the classpath or application module path. |

Developers can also create custom class loaders when necessary.

**Important:** A class is generally loaded when it is first required, rather than loading every class in the application at startup.

#### 4.7 Linking

**Linking** is the process of preparing a loaded class or interface so that it can be initialized and used by the JVM.

Linking consists of three major activities:

1. Verification
2. Preparation
3. Resolution

##### 4.7.1 Verification

**Verification** checks whether the loaded bytecode follows the rules and structural requirements of the JVM specification.

Its purpose is to ensure that the bytecode is valid for execution.

Verification checks include:

- Whether the class file has a valid structure.
- Whether bytecode instructions are valid.
- Whether operands are used with compatible types.
- Whether methods follow JVM execution rules.
- Whether the bytecode does not violate important memory and type-safety constraints.

**Example:**

If a class file contains invalid bytecode instructions, the JVM can reject it during verification.

**Important:** Verification helps protect JVM integrity, but it does not guarantee that the application's business logic is correct.

##### 4.7.2 Preparation

**Preparation** is the phase in which the JVM allocates memory for class-level variables (static fields) and assigns their initial default values.

For example:

```java
public class Employee {

    static int employeeCount;

    static String companyName;

    static boolean active;

}
```

During preparation, these static fields receive their default values:

| Variable        | Default Value |
| --------------- | ------------- |
| `employeeCount` | `0`           |
| `companyName`   | `null`        |
| `active`        | `false`       |

**Important:**

- Memory is allocated for static fields.
- Static fields receive their default values.
- Explicit static field initializers are executed later during initialization.

##### 4.7.3 Resolution

**Resolution** is the process of converting symbolic references in the runtime constant pool into actual runtime references.

Java bytecode often refers to other classes, interfaces, fields, and methods using symbolic references.

For example:

```java
String name = "Java";
System.out.println(name);
```

The compiled bytecode contains symbolic references to classes and methods such as:

- `java.lang.String`
- `java.lang.System`
- `java.io.PrintStream`
- `println()`

During resolution, the JVM identifies the actual runtime classes, fields, and methods associated with these references.

**Important:**

- Resolution connects symbolic references to actual runtime entities.
- It can happen eagerly or lazily.
- Lazy resolution means the JVM can resolve a reference when it is first needed.

#### 4.8 Initialization

**Initialization** is the phase in which the JVM executes the class's static initialization logic.

During this phase:

- Static variables receive their explicitly assigned values.
- Static initialization blocks are executed.
- The JVM executes the class initialization method called `<clinit>`.

The `<clinit>` method is generated by the compiler when the class contains static field initializers or static initialization blocks.

**Example:**

```java
public class Employee {

    static int employeeCount = 100;

    static String companyName = "Google";

    static {
        System.out.println("Static initialization block");
    }

    public static void main(String[] args) {

        System.out.println(employeeCount);
        System.out.println(companyName);

    }
}
```

**What happens during initialization?**

1. Static fields are assigned their explicitly specified values.
2. Static initialization blocks are executed.
3. Static field initializers and static blocks execute in their textual order.
4. The class becomes initialized and ready for use.

**Output:**

```text
Static initialization block
100
Google
```

**Important points:**

- Class initialization normally happens once per class loader.
- A class's superclass is initialized before the class itself.
- Static initialization logic is executed before the class is used for the first time in an initialization-triggering operation.
- Object-level initialization is a separate process that happens when objects are created.

#### 4.9 Bytecode Execution

After the required classes have been loaded, linked, and initialized, the JVM executes the application's bytecode.

The JVM uses an Execution Engine to execute bytecode.

The two important execution mechanisms are:

1. Interpreter
2. Just-In-Time (JIT) Compiler

##### 4.9.1 Interpreter

The interpreter executes bytecode instructions as the program runs.

**Responsibilities:**

- Reads bytecode instructions.
- Executes instructions in sequence.
- Does not require compiling the entire application into native machine code before execution.

**Limitation:**

Frequently executing the same bytecode through interpretation can introduce execution overhead compared with optimized native code.

##### 4.9.2 JIT (Just-In-Time) Compiler

The JIT compiler improves application performance by compiling frequently executed bytecode into native machine instructions at runtime.

The JVM collects runtime information and identifies frequently executed methods and code sections.

These frequently executed sections are commonly called **hot code**.

**JIT compilation process:**

1. The JVM starts executing bytecode, often through interpretation.
2. It collects runtime profiling information.
3. It identifies frequently executed methods and loops.
4. The JIT compiler compiles selected code into native machine instructions.
5. The JVM executes the compiled native code to improve performance.

**Important:**

- `javac` compiles Java source code into bytecode before execution.
- The JIT compiler compiles selected bytecode into native machine code during execution.
- JIT compilation is one of the reasons Java can provide good runtime performance.

#### 4.9.3 Interpreter vs JIT Compiler

| Feature     | Interpreter                                                     | JIT Compiler                                                         |
| ----------- | --------------------------------------------------------------- | -------------------------------------------------------------------- |
| Purpose     | Executes bytecode instructions.                                 | Compiles selected bytecode into native machine code.                 |
| Execution   | Interprets instructions during execution.                       | Executes previously compiled native code.                            |
| Compilation | Does not compile the entire application into native code.       | Compiles frequently executed code at runtime.                        |
| Performance | Can have interpretation overhead.                               | Can improve performance through native compilation and optimization. |
| Usage       | Useful for initial execution and less frequently executed code. | Useful for frequently executed code.                                 |

**Important:** Modern JVMs, such as HotSpot, combine interpretation and JIT compilation. They do not necessarily compile every method into native code.

#### 4.10 Program Output

After the JVM executes the application's instructions, the program produces its expected output.

For our example:

```java
public class Main {

    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

Execute the application:

```bash
java Main
```

**Output:**

```text
Hello, Java!
```

At this point, the application's instructions have been executed and the output has been produced.

---

#### 4.11 Complete Compilation and Execution Example

Let's understand the complete process using a simple Java application.

**Step 1: Create a Java source file**

`Main.java`

```java
public class Main {

    static {
        System.out.println("Static block executed");
    }

    public static void main(String[] args) {

        System.out.println("Main method executed");

    }
}
```

**Step 2: Compile the source code**

```bash
javac Main.java
```

The compiler generates:

```text
Main.class
```

**Step 3: Execute the compiled application**

```bash
java Main
```

**Step 4: Observe the output**

```text
Static block executed
Main method executed
```

**What happened internally?**

| Step | Internal Activity                                                                                        |
| ---- | -------------------------------------------------------------------------------------------------------- |
| 1    | Java source code was written in `Main.java`.                                                             |
| 2    | `javac` compiled the source code into bytecode.                                                          |
| 3    | The generated bytecode was stored in `Main.class`.                                                       |
| 4    | The `java` launcher started the JVM.                                                                     |
| 5    | The JVM loaded the `Main` class.                                                                         |
| 6    | The JVM linked the class by performing verification, preparation, and resolution as required.            |
| 7    | The JVM initialized the class and executed its static initialization block.                              |
| 8    | The JVM invoked the `main()` method.                                                                     |
| 9    | The Execution Engine executed the bytecode using interpretation and, where appropriate, JIT compilation. |
| 10   | The program produced the output.                                                                         |

---

#### 4.12 Difference Between Compilation Time and Runtime

Understanding the difference between compilation time and runtime is important.

| Feature               | Compilation Time                                           | Runtime                                                      |
| --------------------- | ---------------------------------------------------------- | ------------------------------------------------------------ |
| Meaning               | The phase in which source code is converted into bytecode. | The phase in which the JVM loads and executes the program.   |
| Responsible Component | Java Compiler (`javac`)                                    | JVM                                                          |
| Input                 | Java source code (`.java`)                                 | Bytecode (`.class`) and required runtime resources           |
| Output                | Bytecode (`.class`)                                        | Program execution and output                                 |
| Main Activities       | Syntax checking, type checking, bytecode generation        | Class loading, linking, initialization, bytecode execution   |
| JIT Compilation       | Does not happen during normal `javac` compilation.         | Happens at runtime when the JVM determines it is beneficial. |

#### 4.13 Key Takeaways

- Java source code is written in `.java` files.
- `javac` compiles source code into platform-independent bytecode.
- Bytecode is stored in `.class` files.
- The `java` launcher starts the JVM.
- The Class Loader Subsystem loads the required classes.
- Linking consists of verification, preparation, and resolution.
- Initialization executes static field initializers and static initialization blocks.
- The Execution Engine executes bytecode.
- The interpreter executes bytecode instructions.
- The JIT compiler converts frequently executed code into native machine instructions.
- The JVM provides runtime services such as memory management and garbage collection.

**Remember:**

> `javac` converts Java source code into bytecode, while the JVM loads, links, initializes, and executes that bytecode.

---

## 5. Code example: Hello World

**Source file:** [`src/HelloWorld.java`](src/HelloWorld.java)

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

#### 5.1 Prerequisite: install and verify a JDK

Install a compatible JDK for your OS and CPU, then open a terminal:

```bash
java -version
javac -version
```

Both should report an installed version. Exact version text varies by vendor and release.

#### 5.2 Compile with `javac`

From this lesson's folder, run:

```bash
javac -d out src/HelloWorld.java
```

**Expected file:** `out/HelloWorld.class`.

- `javac` invokes the Java compiler.
- `-d out` tells the compiler where to place generated class files.
- `src/HelloWorld.java` is the source code file.
- A successful compilation usually produces no terminal output.

#### 5.3 Run the bytecode with `java`

```bash
java -cp out HelloWorld
```

Expected output:

```text
Hello, World!
```

- `java` launches the application and starts a JVM.
- `-cp out` adds the output directory to the application class path.
- `HelloWorld` is the fully qualified class name in this example (no package), **without** `.class`.

#### 5.4 Alternative: run a source file directly

Java 11+ supports single-file source execution:

```bash
java src/HelloWorld.java
```

The launcher compiles the source in memory and executes it; this is a convenience mechanism, not proof that the JVM directly interprets raw Java source.

#### 5.5 Inspect bytecode

```bash
javap -c -classpath out HelloWorld
```

The output contains JVM instructions such as `getstatic`, `ldc`, `invokevirtual`, and `return`. These are **bytecode** instructions, not native CPU instructions.

#### 5.6 Why the classic `main` method is written this way

```java
public static void main(String[] args)
```

- `public` — allows the launcher to access the entry method.
- `static` — the method can be invoked without creating an instance of `HelloWorld`.
- `void` — the method does not return a value.
- `String[] args` — command-line arguments passed into the program.

This is the long-established, portable form of the Java program entry point. Some newer Java language versions also offer simpler forms; understanding this classic signature remains important for reading enterprise Java code.

---

## 6. Real-world use cases

**CI/CD compilation:** A build pipeline uses a JDK to compile application source into class files or JARs. Deployment may use a suitable Java runtime image rather than the entire toolchain.

**Containers:** A build-stage image can contain Maven/Gradle and a JDK, while the runtime-stage image contains only what is required to run the app. This can reduce image size and unnecessary tools in production.

**Cross-platform services:** A service built on one operating system can often run on another without recompiling the Java source, provided the bytecode, dependencies, and OS assumptions remain compatible.

**Debugging version failures:** A `UnsupportedClassVersionError` often signals that the runtime cannot load a class file compiled for a newer Java release.

---

## Common mistakes and how to avoid them

| Mistake                                                               | Why it fails / what to do                                                                                                   |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Saying “JVM is platform-independent” without qualification            | The JVM _specification_ is platform-neutral; JVM implementation binaries are platform-specific.                             |
| Saying “every modern application needs a separately installed JRE”    | Modern deployments can run with a JDK or a custom runtime image.                                                            |
| Running `java HelloWorld.class`                                       | In class-launch mode, use the class name: `java -cp out HelloWorld`.                                                        |
| Using `javac` without installing a JDK                                | `javac` is a development tool; install a JDK and fix `PATH` if necessary.                                                   |
| Naming the file `Hello.java` when declaring `public class HelloWorld` | The source filename must be `HelloWorld.java`.                                                                              |
| Assuming Java source always runs directly in the JVM                  | Normally `javac` compiles source to class-file bytecode first; single-file source mode performs an implicit compile step.   |
| Believing that bytecode works on all JVM versions                     | Older runtimes may not support newer class-file versions; set an appropriate release target, e.g. `javac --release 17 ...`. |
| Confusing Java SE and the JDK                                         | Java SE is a platform/edition specification; the JDK is a development distribution implementing that platform.              |
| Saying Java EE is the current platform name                           | The modern continuation is Jakarta EE.                                                                                      |

---

## Interview questions

1. What is the difference between JDK, JRE, and JVM?
2. If Java is platform-independent, why are JVM downloads platform-specific?
3. Does the JVM interpret all Java bytecode?
4. What happens after `java -cp out HelloWorld` runs?
5. How does `javac` differ from `java`?
6. Can you run Java source without manually calling `javac`?
7. Is Java completely platform-independent?
8. What is the difference between Java SE and Jakarta EE?
9. What causes `UnsupportedClassVersionError`?
10. Why is `main` usually declared `public static void`?
11. What are class loading, linking, and initialization?
12. What problem does `jlink` solve?

---

## Key takeaways

- **JVM:** Loads and executes bytecode; individual implementations are OS/architecture-specific.
- **JRE:** The traditional name for the runtime environment, conceptually JVM + libraries and other runtime components.
- **JDK:** Runtime plus Java development and diagnostic tools, including `javac`.
- **Java SE:** Standard Edition, the general-purpose Java platform; “JSE” is not its official abbreviation.
- **Java EE → Jakarta EE:** Enterprise application specifications, building on Java SE.
- **Java ME:** Java technologies for constrained and embedded devices.
- **`javac`:** Compiles `.java` into `.class` files.
- **`java`:** Launches an application using a JVM.
- **Portability:** Compatible bytecode can run on different platforms with compatible JVMs; the surrounding application must also avoid platform-specific assumptions.

---

## Official references

1. [Getting Started with Java — dev.java](https://dev.java/learn/getting-started/)
2. [The `javac` Command — Oracle JDK Documentation](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html)
3. [The `java` Command — Oracle JDK Documentation](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html)
4. [The `javap` Command — Oracle JDK Documentation](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javap.html)
5. [Java Virtual Machine Specification: Loading, Linking, Initializing](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-5.html)
6. [Java SE Migration: Significant Changes in JDK 11](https://docs.oracle.com/en/java/javase/25/migrate/significant-changes-jdk-11.html)
7. [Jakarta EE — Official FAQ](https://jakarta.ee/about/faq/)
8. [Jakarta EE Tutorial: Overview](https://jakarta.ee/learn/docs/jakartaee-tutorial/current/intro/overview/overview.html)
9. [Oracle Java ME Overview](https://www.oracle.com/java/technologies/javameoverview.html)
