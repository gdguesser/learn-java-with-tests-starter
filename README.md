# Learn Java with Tests — starter template

A blank, ready-to-run Gradle project for working through the
[*Learn Java with Tests*](https://guesser.dev/tdd/) course. The wiring — JUnit 5, the JUnit
Platform launcher, AssertJ, a JDK 21 toolchain, and the Gradle wrapper — is done for you. **You
bring the code**, one package per chapter.

There are no solutions here, on purpose: a course you can *read* isn't a course you can *do*.
The complete course (all 18 chapters, written and tested) lives at
[gdguesser/learn-java-with-tests](https://github.com/gdguesser/learn-java-with-tests) — keep it
bookmarked for comparing your work once a chapter is green.

## Requirements

Exactly one: **JDK 21**.

```bash
java -version    # must say 21.x
```

No Java? Use your OS package manager (SDKMAN, `brew install --cask temurin`, or
`winget install EclipseAdoptium.Temurin.21.JDK`), or let your IDE download one for you. The
Gradle wrapper handles Gradle itself — there is nothing else to install.

## Start

```bash
git clone https://github.com/gdguesser/learn-java-with-tests-starter.git
cd learn-java-with-tests-starter
./gradlew test
```

First run downloads Gradle and the dependencies (a few minutes), then you get
**BUILD SUCCESSFUL** with no tests — your harness works. On Windows, use `gradlew.bat test`.

## Work through the course

Every chapter is its own package. For chapter 01 you create two directories and type the test
and the class yourself, following the walkthrough at
[https://guesser.dev/tdd/hello/](https://guesser.dev/tdd/hello/):

```
src/main/java/hello/    Hello.java
src/test/java/hello/    HelloTest.java
```

```bash
./gradlew test --tests "hello.*"     # the loop: RED, then GREEN
```

Then repeat for chapters 02–18 (`integers`, `iteration`, `collections`, ...). One chapter's
package never touches another, so your progress is additive: `./gradlew test` at any point runs
everything you've written so far.

## How would I do chapter 01 right now?

1. Read [chapter 01](https://guesser.dev/tdd/hello/): it shows a failing test first.
2. Create `src/test/java/hello/HelloTest.java` with that test.
3. Run `./gradlew test --tests "hello.*"` — watch it fail to compile (**RED**).
4. Create `src/main/java/hello/Hello.java` with the minimum class.
5. Run it again — **GREEN**. Read on for the refactor test.

## Comparing with the reference

When a chapter is green, open the equivalent package in the
[solutions repo](https://github.com/gdguesser/learn-java-with-tests) and diff the two. Your code
doesn't need to match — it needs to pass the same tests.

## What's wired up

| Piece                    | Why                                                        |
| ------------------------ | ---------------------------------------------------------- |
| Gradle 9.7 wrapper       | no Gradle install needed — `./gradlew` everywhere           |
| Java toolchain 21        | Gradle pins and builds against JDK 21                      |
| JUnit Jupiter 5.11.x     | `@Test`, `assertEquals`, parameterized tests               |
| JUnit Platform launcher  | required by Gradle 8+ to run JUnit 5                       |
| AssertJ 3.27.x           | fluent assertions (used from chapter 18)                   |
| Plain `java` plugin      | no Spring, no application plugin — exactly like the course  |

## Troubleshooting

| Symptom                                                          | Fix                                                          |
| ---------------------------------------------------------------- | ------------------------------------------------------------ |
| `java -version` is older than 21                                 | install JDK 21 and make sure `JAVA_HOME` points at it        |
| Toolchain error / `Unsupported class file major version`         | your default JDK isn't 21 — fix `JAVA_HOME` (see above)      |
| First `./gradlew test` is slow                                   | normal — it downloads Gradle + dependencies once             |
| `Could not resolve ...` error                                    | you're offline or behind a proxy; mavenCentral needs a network |