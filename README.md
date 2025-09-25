# Campus Course & Records Manager (CCRM)

## 1. Project Overview

 The Campus Course & Records Manager (CCRM) is a **console-based Java SE application** designed to manage core institutional data, including students, courses, enrollments, and grades[cite: 1, 4].  It is a local application demonstrating fundamental and advanced Java concepts, including **Object-Oriented Programming (OOP)**, **modern I/O (NIO.2)**, **Streams**, **Design Patterns (Singleton, Builder)**, and **robust exception handling**[cite: 11, 12].

### Key Functional Areas

*  **Student Management:** Add, list, update, and deactivate students; includes fields like `regNo`, `fullName`, `email`, and uses the **Java Date/Time API**[cite: 17, 18].
* **Course Management:** Add, list, update, and deactivate courses.  Supports search and filter by instructor, department, or semester using the **Stream API**[cite: 21, 22, 23].
* **Enrollment & Grading:** Enroll/unenroll students, record marks, compute letter grades and GPA, and generate transcripts.  Uses **Enums** for `Semester` and `Grade`[cite: 25, 26, 27].
* **File Operations:** Import/export data (students, courses, enrollments) using simple **CSV-like text files**.  A backup command copies exported files to a **timestamped folder** using **NIO.2** features like `Path`, `Files`, `walk`, and `copy`[cite: 30, 31, 32].

---

## 2. Setup and How to Run

### Requirements

* **Java Development Kit (JDK):** Specify your required JDK version (e.g., JDK 21 or later).
* **Git:** For cloning and managing the repository.
*  **Eclipse IDE:** Used for development and demonstrating project configuration (as per project requirements)[cite: 46].

### Installation and Configuration Steps

**(Note: This section should include your own steps and screenshots as a deliverable, but the general flow is below.)**

1.   **Install & Configure Java on Windows:** Detailed steps to download the JDK, set up environment variables (like `JAVA_HOME`), and verify the installation[cite: 45].
    *  *See **Screenshots Folder** for proof of `java -version` verification[cite: 139].*
2.  **Clone the Repository:**
    ```bash
    git clone [YOUR_REPO_LINK]
    cd CampusCourseRecordsManager
    ```
3.   **Setup in Eclipse IDE:** Steps to create a new Eclipse project, import the source code, and set up run configurations[cite: 46].
    *  *See **Screenshots Folder** for Eclipse project setup and running the main class[cite: 140].*

### Running the Application

1.  **Via IDE (Recommended):** Run the main method in the `edu.ccrm.cli.MainApp` class (or similar entry point).
2.  **Via Console:** (If applicable, provide a sample command to run the compiled JAR or class files).

---

## 3. Project Architecture

### Package Structure

 The code is organized into clear, layered packages to promote separation of concerns and maintainability[cite: 12, 49].

| Package Name | Purpose | Example Classes/Objects |
| :--- | :--- | :--- |
| `edu.ccrm.cli` |  **Command Line Interface.** Contains the menu and input loop[cite: 97, 98]. | `MainApp`, `CliMenu` |
| `edu.ccrm.domain` |  **Domain Objects.** Core data structures[cite: 99]. |  `Person` (abstract), `Student`, `Course`, `Grade` (enum), `Semester` (enum)[cite: 100, 105]. |
| `edu.ccrm.service` |  **Business Logic.** Handlers for operations[cite: 101]. |  `StudentService`, `CourseService`, `EnrollmentService`[cite: 108]. |
| `edu.ccrm.io` |  **Input/Output.** File handling and parsing[cite: 102]. |  `ImportExportService`, `BackupService`, `CsvParser`[cite: 109]. |
| `edu.ccrm.util` |  **Utilities.** Reusable helper classes[cite: 104]. |  `Validators`, `Comparators` (lambdas), `RecursiveUtilities`[cite: 107]. |
| `edu.ccrm.config` |  **Configuration.** Contains design pattern implementations[cite: 111]. |  `AppConfig` (Singleton), `CourseBuilder`[cite: 112]. |

---

## 4. Mandatory Technical Demonstrations

 This project was built to demonstrate a wide range of required Java language features and concepts[cite: 12].

### A. OOP & Type System

| Concept | Demonstration Details |
| :--- | :--- |
| **Encapsulation** |  Private fields with public getters/setters in domain classes[cite: 59]. |
| **Inheritance** |  `Person` (abstract class) $\rightarrow$ `Student` and `Instructor` classes[cite: 60].  Also uses `super` in constructors[cite: 64]. |
| **Abstraction** |  `Person` is an **abstract class** with **abstract methods**[cite: 61]. |
| **Polymorphism** | Base-class references (e.g., `Person` or an **Interface**) to varied subtypes.  Demonstrated in transcript generation (virtual method invocation)[cite: 62, 123]. |
| **Interfaces** | Interfaces like `Persistable` or `Searchable<T>`.  Resolution of the **Diamond Problem** using **default methods** and explicit overrides[cite: 69, 70]. |
| **Immutability** |  An **immutable value class** (e.g., `CourseCode`) using `final` fields and **defensive copying**[cite: 66]. |
| **Enums** |  `Semester` and `Grade` enums with **constructors and fields** to hold grade point values[cite: 27, 74]. |

### B. Advanced Concepts

| Concept | Demonstration Details |
| :--- | :--- |
| **Streams** |  Used for filtering courses and generating reports (e.g., GPA distribution)[cite: 23, 93, 120]. |
| **NIO.2** |  Used by `BackupService` for file operations (`Path`, `Files.copy`, `walk`, `move`)[cite: 32, 90, 91]. |
| **Date/Time API** |  Used for student date fields and for **timestamped backup folders**[cite: 18, 94]. |
| **Recursion** |  A utility function is included (e.g., **recursively computing the total size** of the backup directory)[cite: 33, 119]. |
| **Design Patterns** |  **Singleton** (`AppConfig` or `DataStore`) and **Builder** (`Course.Builder` or `Transcript.Builder`)[cite: 78, 80, 81]. |
| **Functional Interfaces & Lambdas** |  Used for **Comparator lambdas** for sorting and **Predicates** for course filtering[cite: 72, 107]. |

### C. Exception Handling and Assertions

| Concept | Demonstration Details |
| :--- | :--- |
| **Custom Exceptions** |  Two custom exceptions: `DuplicateEnrollmentException` and `MaxCreditLimitExceededException`[cite: 86, 87, 88]. |
| **Handling** |  Uses `try/catch`, **multi-catch**, `finally`, `throw`, and method `throws` declarations[cite: 85]. |
| **Assertions** |  Used for checking invariants (e.g., non-null IDs)[cite: 89]. |

---

## 5. Technical Documentation & Comparison

###  Evolution of Java (Short Timeline) [cite: 42, 132]

* *1995: Initial release of Java (JDK 1.0).*
* *1998: J2SE 1.2 (Platform independence, Swing).*
* *2004: J2SE 5.0 (Generics, Annotations, Enums, Autoboxing).*
* *2014: Java 8 (Lambda expressions, Stream API, Date/Time API).*
* *2017: Java 9 (Modularization/Jigsaw).*

###  Java Architecture: JDK, JRE, and JVM [cite: 44, 134]

| Component | What it is | How it Interacts |
| :--- | :--- | :--- |
| **JDK (Java Development Kit)** | The full kit for developing Java applications.  Includes the JRE and development tools (compiler, debugger, etc.)[cite: 44]. |  Used by the developer to compile and package the application[cite: 44]. |
| **JRE (Java Runtime Environment)** | The minimum environment required to run a Java application.  Includes the JVM and core libraries[cite: 44]. |  Provides the runtime environment for the JVM to execute the Java bytecode[cite: 44]. |
| **JVM (Java Virtual Machine)** | An abstract machine that enables a computer to run Java programs.  It is the interpreter for Java bytecode[cite: 44]. |  Interprets the bytecode and executes it on the host operating system[cite: 44]. |

###  Java ME vs. Java SE vs. Java EE [cite: 43, 133]

| Category | Java ME (Micro Edition) | Java SE (Standard Edition) | Java EE (Enterprise Edition) |
| :--- | :--- | :--- | :--- |
| **Target Platform** |  Embedded devices, IoT, mobile phones (legacy)[cite: 43]. |  Desktop applications, console apps (this project), client-server apps[cite: 43]. |  Large-scale, multi-tiered, web-based enterprise applications[cite: 43]. |
| **Core** | Subset of SE libraries. |  Core libraries and APIs (JVM, core classes)[cite: 43]. |  SE + APIs for servlets, EJB, JPA, etc.[cite: 43]. |

---

## 6. Enabling Assertions and Sample Commands

###  Enabling Assertions [cite: 89, 137]

To ensure that the assertions (used for internal invariant checks) are active, the JVM must be run with the `-ea` (enable assertions) flag.

**Sample Command:**
```bash
java -ea edu.ccrm.cli.MainApp
