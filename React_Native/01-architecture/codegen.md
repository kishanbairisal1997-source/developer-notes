# Codegen

## Table of contents
- [1. Introduction](#1-introduction)
- [2. What is it?](#2-what-is-it)
- [3. Why do we need it?](#3-why-do-we-need-it)
- [4. How does it work internally?](#4-how-does-it-work-internally)
- [5. Step-by-step explanation](#5-step-by-step-explanation)
- [6. Syntax and code examples](#6-syntax-and-code-examples)
- [7. Real-world examples](#7-real-world-examples)
- [8. Diagrams](#8-diagrams)
- [9. Common mistakes and best practices](#9-common-mistakes-and-best-practices)
- [10. Performance and security](#10-performance-and-security)
- [11. Interview questions](#11-interview-questions)
- [12. Quick revision cheat sheet](#12-quick-revision-cheat-sheet)

## 1. Introduction
Codegen writes the repetitive connecting code between your types and native code.

## 2. What is it?
A build-time generator that reads TypeScript or Flow specs and produces native interfaces and C++ glue.

## 3. Why do we need it?
If JS says a value is a string and native expects a number, you want a build error, not a production crash.

## 4. How does it work internally?
Spec files are parsed into a schema. Generators turn that schema into Java, Objective-C++ and C++ code.

## 5. Step-by-step explanation
1. Put specs in one folder.
2. Configure `package.json`.
3. Build the app (or run generation directly).
4. Implement the generated interface.
5. Regenerate after every spec change.

## 6. Syntax and code examples
```json
{
  "codegenConfig": {
    "name": "AppSpecs",
    "type": "modules",
    "jsSrcsDir": "specs",
    "android": { "javaPackageName": "com.myapp.specs" }
  }
}
```
```sh
# Android
cd android && ./gradlew generateCodegenArtifactsFromSchema
# iOS projects using CocoaPods
cd ios && bundle exec pod install
```
From 0.89, Swift Package Manager is the default for iOS, so check the docs for your project's setup.

## 7. Real-world examples
A team changes `getUser(id: number)` to `getUser(id: string)`. The native build fails until both platforms are updated.

## 8. Diagrams
```mermaid
flowchart LR
  A[TS spec] --> B[Parser] --> C[Schema]
  C --> D[Android code]
  C --> E[iOS code]
  C --> F[C++ glue]
```

## 9. Common mistakes and best practices
- Mistake: using loose types such as `any`. Codegen supports only specific types.
- Mistake: forgetting to regenerate.
- Keep specs small and documented. Treat generated output as disposable.

## 10. Performance and security
Type glue avoids some runtime guesswork. Types do **not** validate business rules: still check lengths, ranges and URLs.

## 11. Interview questions
**Q: When does Codegen run?**
At build or dependency-install time, not while the app runs.

**Q: Does TypeScript safety end at the JS boundary?**
Without Codegen, effectively yes. Codegen carries the contract into native signatures.

## 12. Quick revision cheat sheet
Spec to schema to native code. Configured by `codegenConfig`. Build time only.
