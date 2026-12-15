---
name: java-learning-examples
description: Generate a Java Nibble style multi-module Maven project of learning examples (modules, sections, Java classes and test classes) for any technology. Use with a technology name, e.g. /java-learning-examples Mockito.
argument-hint: <technology> [version] [modules=N] [domain=...] [plan-only]
---

# Java Nibble learning examples generator

Build a runnable **Java multi-module Maven project** that teaches **$ARGUMENTS** by example. The course is split into
**modules** (one Maven module each) and **sections** (one test package each). Every concept is a test the learner can
run, read and change.

The output must follow the conventions of the reference repositories exactly:
- https://github.com/javanibble/junit-examples
- https://github.com/javanibble/rest-assured-examples

If you can reach GitHub, clone both (shallow) and skim one parent POM, one module POM, one production class, one
section test and one support class before you write anything, so the output matches their style.

**Do not write the learning guide.** No guide pages, no step-by-step tutorials, no "Guide/Guides" sections, no links
to javanibble.com guide pages. The only prose allowed is Javadoc in the code and the READMEs described below (each module README has a
"What You Will Learn" list per section).

## 0. Read the arguments

| Argument | Default |
| --- | --- |
| Technology (required) | First word(s) of `$ARGUMENTS`, e.g. `Mockito`, `Testcontainers`, `Spring Data JPA`, `Java Streams` |
| Version | The latest stable release. Look it up on the web or Maven Central; never guess from memory |
| `modules=N` | As many as the syllabus needs, usually 6 to 12 |
| `domain=...` | Banking, payments and identity (accounts, IBANs, transfers, OAuth tokens, consents, audit logs) |
| `plan-only` | If present, stop after step 1 and show the plan |

Slug: the technology in lower-case kebab-case (`spring-data-jpa`). Repository/root folder and parent `artifactId`:
`<slug>-examples`.

## 1. Plan the curriculum first

Before writing code, produce a plan and show it as a table:

- Modules ordered Beginner → Intermediate → Advanced, from a first runnable example in Module 1 to advanced features
  in the last modules. Module 1 is always "Foundations".
- Each module: number, title (Title Case), level, 2 to 8 sections, its **own small production domain**, and any
  extra dependencies.
- Each section: number, title, the concept it teaches, and the planned test class names.
- Every important feature of the technology's official reference documentation must land in some section. Check the
  official docs on the web to build the syllabus.
- Pick one or more sections for **deliberately failing tests** (at least one in Module 1) so learners can read the
  technology's failure messages.

Then generate the whole project without waiting, unless `plan-only` was passed.

## 2. Project layout

```
<slug>-examples/
├── .gitignore
├── LICENSE                         (MIT, "Copyright (c) <year> André Maré")
├── README.md                       (lean, see step 7)
├── pom.xml                         (parent, packaging pom)
└── module-01/ … module-NN/         (two-digit numbers)
    ├── README.md                   (lean, see step 7)
    ├── pom.xml
    └── src/
        ├── main/java/com/javanibble/<domain>/…      production code under test
        └── test/
            ├── java/com/javanibble/module_NN/
            │   ├── section_01/ … section_NN/        one package per section
            │   └── support/                         shared test helpers for this module (optional)
            └── resources/                           CSV, properties, JSON, junit-platform.properties (optional)
```

Rules:
- Folder names: `module-01`; test packages: `com.javanibble.module_01.section_01` (underscore, two digits).
- Production packages are named after the domain, never after the module: `com.javanibble.bank`,
  `com.javanibble.payments`, `com.javanibble.accounts`, `com.javanibble.iban`, `com.javanibble.http`.
- **Modules share no code.** If two modules need the same helper (e.g. a small HTTP server), copy it into each.
  Every module must build and run on its own with `mvn test -pl module-NN`.
- Sub-packages inside a section are allowed for supporting types (e.g. `section_07/annotation/`).
- Everything runs locally with nothing to install: use in-memory fakes, the JDK's `com.sun.net.httpserver.HttpServer`
  on a free loopback port, embedded databases, etc. If a module genuinely needs Docker (Testcontainers), tag those
  tests and skip them cleanly when Docker is absent.

## 3. Parent POM

Use **tabs** for indentation in all POMs and keep this shape (fill in current versions):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>

	<groupId>com.javanibble</groupId>
	<artifactId><slug>-examples</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<packaging>pom</packaging>

	<name>Project: <Course title, e.g. Java Mocking with Mockito></name>

	<modules>
		<module>module-01</module>
		<!-- … one line per module … -->
	</modules>

	<properties>
		<java.version>26</java.version>   <!-- latest GA JDK -->
		<maven.compiler.release>${java.version}</maven.compiler.release>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
		<!-- Tests that fail on purpose (Module 1, section N) are excluded by default. Override on the command line: -DexcludedGroups=none -->
		<excludedGroups>expected-failure-tests</excludedGroups>
		<!-- One <x.version> property per third-party library, each with a comment if the choice is not obvious. -->
	</properties>

	<dependencies>
		<!-- Dependencies every module uses: junit-jupiter (test) and the technology itself (with the right scope). -->
	</dependencies>

	<dependencyManagement>
		<dependencies>
			<!-- junit-bom import, the technology's BOM if it has one, other BOMs, then plain managed versions.
			     A short XML comment explains any non-obvious choice (why a BOM, why a version). -->
		</dependencies>
	</dependencyManagement>

	<build>
		<pluginManagement>
			<plugins>
				<plugin>
					<groupId>org.apache.maven.plugins</groupId>
					<artifactId>maven-compiler-plugin</artifactId>
					<version><!-- latest --></version>
					<configuration>
						<release>${java.version}</release>
						<!-- Keeps parameter names in the bytecode, so parameterized test display names read "x = 2" instead of "arg0 = 2". -->
						<parameters>true</parameters>
					</configuration>
				</plugin>
				<plugin>
					<groupId>org.apache.maven.plugins</groupId>
					<artifactId>maven-surefire-plugin</artifactId>
					<version><!-- latest --></version>
				</plugin>
			</plugins>
		</pluginManagement>
	</build>

</project>
```

Reference versions at the time this prompt was written (always check for newer): Java 26, JUnit 6.1.3 (`junit-bom`),
AssertJ 3.27.7, maven-compiler-plugin 3.15.0, maven-surefire-plugin 3.5.5, Jackson 3.x (`tools.jackson`). No Maven
Wrapper.

## 4. Module POM

```xml
	<parent>
		<groupId>com.javanibble</groupId>
		<artifactId><slug>-examples</artifactId>
		<version>0.0.1-SNAPSHOT</version>
	</parent>

	<artifactId>module-NN</artifactId>
	<name>Module N: <Module Title></name>

	<dependencies>
		<!-- Only what this module adds, without versions (managed in the parent). One-line comment on why. -->
	</dependencies>
```

A module that uses tags gets Maven profiles mapping to them, e.g. `<id>smoke</id>` → `<groups>smoke</groups>`,
`<id>no-docker</id>` → `<excludedGroups>docker,expected-failure-tests</excludedGroups>`.

## 5. Production code (`src/main/java`)

- A small, realistic domain per module that gives every section something real to exercise. It is the "domain under
  test", not a toy: value types, rules that throw specific exceptions, state that changes behaviour.
- Modern Java: records, enums, sealed types, `var` where it reads well, `List.copyOf`, text blocks.
- 4-space indentation. `final` classes for utilities and servers; private constructors for static factories.
- Class Javadoc explains what the class is and **why its design suits the lessons**, referencing sections as
  `Module N.S`, e.g. "Money is BigDecimal at scale 2, which exposes the equals vs compareTo trap (Module 2.1)."
  Servers/APIs document their endpoints in a Javadoc `<table>`.
- Method Javadoc only where the behaviour is not obvious (one line, `/** … */`).
- Validate inputs with clear, assertable messages (`Objects.requireNonNull(x, "x")`, domain exceptions with fields).

## 6. Test code (`src/test/java`)

Naming and structure:
- Test classes end in `Test` and are **package-private** (`class FirstRequestTest`). Name them after the concept
  (`ExpectedExceptionsTest`, `PathParametersTest`, `CsvSourceTest`), not after numbers.
- Non-test helpers in a section have plain names (`ClientFixtureExtension`, `RandomIbansProvider`, `Timed`).
  Module-wide helpers go in `module_NN.support` as `public final` classes with a private constructor and static
  factories (`TestAccounts.withHundred()`, `SamplePayments.validPayment("10.00")`), with Javadoc saying what they give.
- Test methods are package-private `void`, camelCase sentences with no `test` prefix:
  `withdrawMoreThanBalance()`, `assertThrowsAcceptsASupertype()`, `theShortestForm()`.
- Use `@DisplayName`, `@Nested`, etc. only where the section is about them or they clearly help.

Class Javadoc (every test class):
```java
/**
 * Module 2.3 lab – asserting that the right exception is thrown.
 * <ul>
 *   <li>{@code assertThrows(Type, code)} passes for Type OR any subtype.</li>
 *   <li>...</li>
 * </ul>
 * One closing tip or rule of thumb.
 */
```
Format: `Module <module>.<section>` then an en dash `–` then a short description. Add `lab` after the number for the
section's main hands-on class. Keep it to the key points; this is not the guide.

Body style:
- Arrange / act / assert separated by blank lines; one behaviour per test; also assert that a failed operation
  changed nothing.
- Short end-of-line or above-line comments that teach (`// and() is syntactic sugar too: it changes nothing`,
  `// would FAIL – see ExceptionFailuresDemoTest`). Show alternative and shorter forms side by side.
- Import order: static imports, `java.*`, third-party (`io.*`, `org.*`, …), then `com.javanibble.*`, each group
  separated by a blank line. No wildcard imports.
- Expensive fixtures (servers) start in `@BeforeAll static` and stop in `@AfterAll static`, on a free port.
- Test data files live in `src/test/resources` (e.g. `ibans.csv`).

Deliberately failing tests:
- Name them `…FailuresDemoTest` or `DeliberatelyFailingTest`, annotate with `@Tag("expected-failure-tests")`, and
  start the Javadoc with: `Module N.S – every test here FAILS on purpose. Read each failure message.` followed by
  `<pre>mvn test -pl module-NN -Dtest=<Class> -DexcludedGroups=none</pre>`.
- Each method has a comment showing (the gist of) the failure message it produces.

## 7. READMEs (lean, no guide)

Root `README.md`: title `# <Course title>`, badges (Java, technology version, Maven, MIT), a 2-paragraph intro, Table of
Contents, **Getting Started** (prerequisites, `git clone … && mvn test`, expected `BUILD SUCCESS`), **Course Modules**
table (`Module | Level | Topics | Domain under test`, module name links to the folder), **Running Tests** table (all /
one module / one class / one method), tag profiles if any, **Deliberately Failing Tests** (command + table of classes),
**Technology Stack** table (`Tool | Version | Used for | Scope`), **Resources** (official docs only), **License**.

Module `README.md`: `# Module N: Title`, one-paragraph summary, Table of Contents, **The Domain** (production classes and
their rules, endpoint table for APIs), **Test helpers**, **Running the Module** table (`Goal | Command | Result`, with
the real pass/fail counts), and a **Sections** part. **Every module must have this README**, and every section in it
gets its own `### Section N: Title` heading with a `#### What You Will Learn` list under it.

For each section, write one block per main class in the section (the lab or test class, or the production class the
section introduces). Each block has three parts:
1. **Intro line.** Name the class as a link to its file, say in one sentence what it does, and mention the earlier
   section it builds on if there is one. End with "You'll learn:".
2. **Bullets, usually 4 to 7.** Each bullet starts with a short takeaway sentence that states the concept in plain
   words. The sentences after it explain the concept using the code and name the exact lines that show it
   ("(line 36)", "as in lines 37-42"). Include surprises and traps (what is checked and what isn't, what fails
   silently), and point ahead to the section or module that covers something properly ("Section 1.3 shows…",
   "Module 3 covers…"). Put identifiers in backticks.
3. **Closing line.** One sentence starting with "Overall," that sums up the idea of the section.

Example (Apache Avro, Section 1.2):

```markdown
### Section 2: Generic Records

#### What You Will Learn

[`CustomerRecordFactory`](src/main/java/com/javanibble/customer/CustomerRecordFactory.java) builds your first Avro record, using the customer schema from section 1.1. You'll learn:

* Generic records don't need generated classes. You create a `GenericData.Record` straight from a `Schema` at runtime, with no code-generation step (line 36).
* A `GenericRecord` works like a map limited to the schema's fields. You `put` and `get` values by field name, as in lines 37-42, or by position.
* Field names are checked, but values aren't. Putting a value into a field the schema doesn't declare throws `AvroRuntimeException`. Putting the wrong kind of value into a real field, such as a string into `yearOfBirth`, is accepted without complaint.
* Defaults aren't filled in. If you never `put` a field, it stays `null`, even when the schema gives it a default. Section 1.3 shows where a wrong or missing value gets caught, and Module 3 covers defaults and validation properly.
* Optional fields accept `null`. `preferredName` can be `null` because the schema declares it as `["null", "string"]` (line 32, line 40).
* A record always carries its schema. The factory holds one `Schema`, checks that it isn't null with `Objects.requireNonNull`, and gives it to every record it creates. Because of this, each record knows its own structure.

Overall, a generic record is data shaped by a schema. Avro checks the field names when you set a value, but it leaves checking the values themselves until later.
```

Write these lists **after** the code is final, and check every line number against the actual file. Every bullet
must be true of the code as written. The lists say what the code shows. They are not tutorials or step-by-step guides.

No "Guide" sections, no links to javanibble.com, no per-section tutorials.

## 8. Verify

1. `mvn -q test` from the root must end in `BUILD SUCCESS` (skips are fine where intended).
2. Each deliberately failing class must fail when run with `-DexcludedGroups=none`.
3. Every module builds alone: `mvn test -pl module-NN`.
4. Fill the real test counts into the module READMEs.
5. Check that every module README has a What You Will Learn list for every section, and that every line number in
   those lists points at the code it describes.
6. If Maven or the JDK is missing, say so and list what could not be verified. Never claim a build passed that you did
   not run.

Finish with a short summary: the module/section table, the commands to run, and anything not verified.
