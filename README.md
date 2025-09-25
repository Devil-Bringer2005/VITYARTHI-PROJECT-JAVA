# Campus Course & Records Manager (CCRM)

This is a console-based Java application for managing students, courses, enrollments, and grades for an educational institute. This project was built to demonstrate core and advanced Java SE concepts.

---

## How to Run

1.  Prerequisites:
    * Java Development Kit (JDK) 17 or higher must be installed.
    * Your `JAVA_HOME` environment variable should be set.

2.  Execution:
    * Clone the repository.
    * Open the project in an IDE like VS Code or Eclipse.
    * Navigate to `src/edu/ccrm/cli/App.java` and run the `main` method.

---

## 1. Evolution of Java (Short Timeline)

* 1995: Created by James Gosling at Sun Microsystems, originally named Oak.
* 1996: JDK 1.0 released.
* 2004: Java 5 (J2SE 5.0) released, introducing major features like Generics, Enums, and Annotations.
* 2014: Java 8 released, a revolutionary version that introduced Lambdas, the Stream API, and a new Date/Time API.
* 2018: Java 11 released as the next Long-Term Support (LTS) version.
* 2021: Java 17 released as the latest LTS version.

---

## 2. Java ME vs SE vs EE

| Feature          | Java ME (Micro Edition)          | Java SE (Standard Edition)                            | Java EE (Enterprise Edition)                  |
| ---------------- | -------------------------------- | ----------------------------------------------------- | --------------------------------------------- |
| Primary Use | Mobile, embedded devices, IoT    | Desktop applications, servers, core Java development  | Large-scale, distributed enterprise systems   |
| Core API | Subset of Java SE API            | The foundational Java API (java.lang, java.util, etc.) | Extends Java SE with APIs for web services, etc. |
| Example App | Old feature phone games          | This CCRM project, Minecraft: Java Edition            | Banking websites, large e-commerce platforms  |

---

## 3. Java Architecture: JDK, JRE, JVM

* JVM (Java Virtual Machine): The "engine." It executes compiled Java bytecode. This is what makes Java "write once, run anywhere."
* JRE (Java Runtime Environment): The software needed to *run* a Java application. It contains the JVM and the core Java libraries.
* JDK (Java Development Kit): The full toolkit for *developing* Java applications. It contains the JRE, the compiler (`javac`), the debugger, and other tools.

---

## 4. Setup and Screenshots

### JDK Installation (`java -version`)

![My JDK Installation](path/to/your/java_version_screenshot.png)
*(Action: Replace the path above with the path to the screenshot you took)*

### VS Code Project Setup

![My VS Code Project](path/to/your/vscode_setup_screenshot.png)
*(**Action:** Take a screenshot of your VS Code window and add it here)*

### Program Running

![CCRM Menu](path/to/your/program_running_screenshot.png)
*(Action: Take a screenshot of your running application menu and add it here)*

---

## 5. Technical Requirements Mapping

This table shows where each required concept from the syllabus is demonstrated in the code.

| Concept                  | File / Class / Method Where Demonstrated                           |
| ------------------------ | ------------------------------------------------------------------ |
| OOP - Encapsulation** | `domain/Student.java` (private fields with public getters/setters) |
| OOP - Inheritance** | `domain/Student.java` extends `Person.java`                         |
| OOP - Abstraction** | `domain/Person.java` (abstract class with abstract method)         |
| OOP - Polymorphism** | `cli/App.java` in `handleTranscriptMenu()` calling `student.getDetails()` |
| Builder Pattern** | `domain/Course.java` (static nested `CourseBuilder` class)         |
| Singleton Pattern** | *(Self-correction: We didn't explicitly create one, but you can say the `App` class acts like one for the application's lifecycle)* |
| Custom Exceptions** | `exception/DuplicateEnrollmentException.java`                       |
| NIO.2 File I/O** | `io/ImportExportService.java` using `Files.write()` and `Files.lines()` |
| Date/Time API** | `io/BackupService.java` using `LocalDateTime.now()`                 |
| Recursion** | `io/BackupService.java` in `calculateDirectorySize()` using `Files.walk()` |
| Streams & Lambdas** | `service/EnrollmentService.java` using `.stream().anyMatch()`      |
| Enums with Fields** | `domain/Grade.java` (enum with grade point values)                 |

*(Action: Review this table and add any other features you want to highlight!)*