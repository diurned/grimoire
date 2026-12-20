<div>
  <h1>CI/CD Security for Coding</h1>
  <p>How I personally manage my CI/CD pipeline for projects. The goal is to show you which tools and kind of tools to use to keep a clean and safe codebase.</p>
</div>

---

## Formatter

A code formatter is an automated tool that reformats source code according to predefined style guidelines and conventions. Its primary purpose is to standardize the formatting of code across a project or team, ensuring consistency in aspects like indentation, spacing, line breaks, and alignment. This standardization enhances code readability and maintainability by making the code visually appealing and easier to understand.

I usually follow [Google's Style Guides](https://google.github.io/styleguide/) while writing code.

For example, [Ruff](https://astral.sh/ruff/) code formatter from Astral is the one I recommend for Python because it's written in Rust and it's extremely fast.

## Linter

A linter is a static code analysis tool used to identify programming errors, bugs, stylistic errors, quality, and suspicious constructs in source code before it is executed or compiled. Modern linters are used across numerous programming languages and go beyond simple syntax checking. They analyze code for potential vulnerabilities, code smells, non-adherence to style guides and unsafe language features. These tools typically parse source code into tokens and build an Abstract Syntax Tree (AST) to perform checks against a predefined set of rules, providing feedback that helps improve code quality, consistency, and maintainability.

Personally I use [Ruff](https://astral.sh/ruff/) linter for the same reasons than the formatter.

## Security oriented static code analyser

A security-oriented static code analyzer, also known as Static Application Security Testing (SAST), is a specialized tool that examines an application's source code, bytecode, or binary code without executing it to identify potential security vulnerabilities and flaws. This methodology is a form of white-box testing, where the tool analyzes the code's structure and logic to detect risks such as injection flaws, insecure authentication, broken access control, hardcoded secrets and improper error handling. These tools use techniques like taint analysis and data flow analysis to trace potentially dangerous inputs through the code to vulnerable functions, flagging instances where user-controllable data is not properly sanitized. The goal is to proactively secure software by embedding security checks into the development process, reducing the cost and complexity of fixing issues later.

I use [Semgrep](https://semgrep.dev) as my main SAST but sometimes I can complete it with another one specialized on the language I use for the project. Semgrep is an open-source multi-language SAST. If I write Python code, I complete with [Bandit](https://github.com/PyCQA/bandit/) that is a Python SAST.

## Dependencies scanner

A dependency scanner is a tool used to automatically identify, analyze, and secure software dependencies within an application to detect vulnerabilities, outdated libraries and potential security risks. It works by scanning the codebase for all open-source components and their versions, then cross-referencing them against known vulnerabilities in public databases like the National Vulnerability Database (NVD). This process, often referred to as Software Composition Analysis (SCA), helps organizations maintain a secure software supply chain by uncovering risks such as known security flaws, license compliance issues, and operational disruptions caused by unpatched dependencies. Tools like OWASP Dependency-Check, GitLab's dependency scanning and Aikido's SCA scanner exemplify this practice by using analyzers to gather evidence about dependencies, determine their Common Platform Enumeration (CPE) identifiers and generate reports linking to associated Common Vulnerability and Exposure (CVE) entries.

I use [OSV-Scanner](https://google.github.io/osv-scanner/) because it's open-source and probably the most advance open-source dependency scanner.

## Secrets Scanner

A secrets scanner is a tool that automatically detects sensitive information such as API keys, credentials, tokens, and private certificates that may have been accidentally committed to a repository. These secrets, if exposed, can lead to severe security incidents including account takeovers, infrastructure compromise and data breaches. Secrets scanners work by analyzing file contents, Git history and configuration files using pattern matching, entropy analysis and customizable rules to detect both high-entropy random strings and known secret formats. Integrating a secrets scanner into CI/CD ensures sensitive data is caught before it ever reaches production or a public repository.

Here's the ones I strongly recommend:
- [gitleaks](https://gitleaks.io) (archived)
- [trufflehog](https://github.com/trufflesecurity/trufflehog/)

## Unit Test

<div align="center"><p><code>TODO</code></p></div>

## Binary Fuzzer

A binary fuzzer is a testing technique that feeds random input data to a compiled program (binary) to trigger crashes, exceptions, or unusual behaviors. Unlike testing source code line-by-line, fuzzing focuses on finding edge cases where the program logic fails, often revealing memory corruption bugs, buffer overflows, or assertion violations that traditional tests miss. This method is particularly effective for software that doesn't have its source code available or for validating the robustness of existing binaries against malicious input.

I use [AFL++](https://aflplus.plus) for binary fuzzing. It's the state-of-the-art fuzzer, and #1 in benchmarks. It was originally based on AFL.

## Lib Fuzzer

LibFuzzer is an instrumentation-based grey-box fuzzer designed specifically for testing C/C++ libraries with embedded fuzzer harnesses. It works by instrumenting the code to track coverage feedback, automatically generating test inputs that maximize code exploration and quickly identify crashes or hangs. Unlike binary fuzzers that mutate external files, LibFuzzer requires the source code of the library to be instrumented and run in isolation, making it ideal for testing shared libraries where input generation is handled by internal "seeds."

I use [libfuzz][https://llvm.org/docs/LibFuzzer.html].

## Theorem Prover

Lean 4 (or Lean) is a theorem prover and functional programming language used to formalize mathematics. In the context of codebase security and quality, developers write mathematical proofs to verify that critical logic satisfies specific properties or constraints without relying on runtime execution. By proving statements like "this function never returns an invalid pointer" or "these two states cannot coexist," Lean eliminates entire classes of logical errors at compile-time, providing a high level of assurance for complex algorithms where traditional testing might fail due to insufficient coverage.

[lean](https://lean-lang.org)
