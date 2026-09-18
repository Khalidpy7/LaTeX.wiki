# 📚 LaTeX Wiki

> **A beginner-friendly and structured wiki for learning LaTeX from basic syntax to advanced document creation.**

---

## 📖 What is LaTeX?

LaTeX is a document preparation and typesetting system used to create professionally formatted documents.

It is especially useful for:

- 📐 Mathematics
- ⚛️ Physics
- 🧪 Chemistry
- 🧬 Biology
- 📚 Books
- 🔬 Research papers
- 📄 Assignments
- 📊 Scientific reports

LaTeX works by writing source code that is compiled into a formatted document, commonly a PDF.

---

# 🗂️ Wiki Contents

## 🟢 Beginner

1. [Introduction to LaTeX](#1-introduction-to-latex)
2. [How LaTeX Works](#2-how-latex-works)
3. [Basic Document Structure](#3-basic-document-structure)
4. [Commands](#4-commands)
5. [Arguments](#5-arguments)
6. [Braces and Grouping](#6-braces-and-grouping)
7. [Optional Arguments](#7-optional-arguments)
8. [Comments](#8-comments)
9. [Text Mode and Math Mode](#9-text-mode-and-math-mode)

## 🟡 Mathematics

10. [Superscripts](#10-superscripts)
11. [Subscripts](#11-subscripts)
12. [Fractions](#12-fractions)
13. [Roots](#13-roots)
14. [Greek Letters](#14-greek-letters)
15. [Operators](#15-operators)
16. [Trigonometry](#16-trigonometry)
17. [Integrals](#17-integrals)
18. [Limits](#18-limits)
19. [Derivatives](#19-derivatives)
20. [Matrices](#20-matrices)
21. [Vectors](#21-vectors)
22. [Brackets](#22-brackets)
23. [Nabla](#23-nabla)

## 🔵 Documents

24. [Sections](#24-sections)
25. [Lists](#25-lists)
26. [Tables](#26-tables)
27. [Figures](#27-figures)
28. [References](#28-references)
29. [Bibliography](#29-bibliography)
30. [Page Layout](#30-page-layout)

## 🔴 Advanced

31. [Environments](#31-environments)
32. [Packages](#32-packages)
33. [Custom Commands](#33-custom-commands)
34. [Labels and References](#34-labels-and-references)
35. [Compilation](#35-compilation)
36. [Errors and Debugging](#36-errors-and-debugging)
37. [LaTeX on Mobile](#37-latex-on-mobile)
38. [LaTeX on PC](#38-latex-on-pc)

---

# 1. Introduction to LaTeX

A simple LaTeX document looks like:

```latex
\documentclass{article}

\begin{document}

Hello, LaTeX!

\end{document}
```

The source code is compiled to produce the formatted document.

---

# 2. How LaTeX Works

The basic workflow is:

```text
Write LaTeX source
       ↓
    Compile
       ↓
LaTeX processes commands
       ↓
Formatted document
       ↓
      PDF
```

---

# 3. Basic Document Structure

Every basic document has a document class and a document environment.

```latex
\documentclass{article}

\begin{document}

Your content goes here.

\end{document}
```

## Document Class

```latex
\documentclass{article}
```

Other common classes include:

```text
article
report
book
letter
```

The class determines the general type of document.

---

# 4. Commands

A LaTeX command normally begins with `\`.

```latex
\command
```

Examples:

```latex
\alpha
\sqrt
\frac
\section
\textbf
```

Example:

```latex
\textbf{Hello}
```

---

# 5. Arguments

Arguments provide information to commands.

```latex
\command{argument}
```

Example:

```latex
\frac{a}{b}
```

Here:

```text
\frac → command
{a}   → first argument
{b}   → second argument
```

---

# 6. Braces and Grouping

Braces `{}` are used for arguments and grouping.

Example:

```latex
x^{n+1}
```

Without grouping:

```latex
x^n+1
```

The `+1` is no longer part of the exponent.

With grouping:

```latex
x^{n+1}
```

the entire expression `n+1` is the exponent.

---

# 7. Optional Arguments

Square brackets `[]` commonly contain optional arguments.

General form:

```latex
\command[option]{argument}
```

Example:

```latex
\documentclass[12pt]{article}
```

Here:

```text
[12pt]    → optional argument
{article} → required argument
```

---

# 8. Comments

Use `%` to write comments.

```latex
% This is a comment
```

Everything after `%` on that line is ignored by LaTeX.

---

# 9. Text Mode and Math Mode

LaTeX has different modes.

## Text Mode

```latex
This is normal text.
```

## Inline Math

```latex
\(E=mc^2\)
```

Example:

The famous equation is \(E=mc^2\).

## Display Math

```latex
\[
E=mc^2
\]
```

---

# 10. Superscripts

Use `^`.

```latex
x^2
```

Multiple characters:

```latex
x^{n+1}
```

---

# 11. Subscripts

Use `_`.

```latex
x_1
```

Multiple characters:

```latex
x_{n+1}
```

---

# 12. Fractions

```latex
\frac{numerator}{denominator}
```

Example:

```latex
\frac{x+1}{x-1}
```

Output:

\[
\frac{x+1}{x-1}
\]

---

# 13. Roots

Square root:

```latex
\sqrt{x}
```

Nth root:

```latex
\sqrt[n]{x}
```

Here:

```text
[n] → optional argument
{x} → required argument
```

---

# 14. Greek Letters

## Lowercase

```latex
\alpha
\beta
\gamma
\delta
\epsilon
\theta
\lambda
\mu
\pi
\sigma
\omega
```

## Uppercase

```latex
\Gamma
\Delta
\Theta
\Lambda
\Sigma
\Omega
```

Example:

```latex
\mu_0
```

---

# 15. Mathematical Operators

Common symbols:

```latex
+
-
=
<
>
\neq
\approx
\equiv
\leq
\geq
```

Examples:

```latex
a \neq b
```

```latex
x \geq 5
```

---

# 16. Trigonometry

Use mathematical operator commands:

```latex
\sin x
\cos x
\tan x
\cot x
\sec x
\csc x
```

Example:

```latex
\sin^2\theta+\cos^2\theta=1
```

---

# 17. Integrals

Basic integral:

```latex
\int
```

Definite integral:

```latex
\int_0^1 x^2\,dx
```

Multiple integrals:

```latex
\iint
\iiint
```

---

# 18. Limits

```latex
\lim_{x\to0} \frac{\sin x}{x}
```

---

# 19. Derivatives

First derivative:

```latex
\frac{dy}{dx}
```

Second derivative:

```latex
\frac{d^2y}{dx^2}
```

Partial derivative:

```latex
\frac{\partial f}{\partial x}
```

---

# 20. Matrices

A matrix can be written using an environment:

```latex
\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}
```

Important syntax:

```text
&  → separates columns
\\ → starts a new row
```

---

# 21. Vectors

Bold vector:

```latex
\mathbf{v}
```

Vector arrow:

```latex
\vec{v}
```

Unit vector:

```latex
\hat{v}
```

---

# 22. Brackets

Normal brackets:

```latex
(a+b)
```

Automatically sized brackets:

```latex
\left(\frac{a}{b}\right)
```

Other forms:

```latex
\left[ ... \right]
```

```latex
\left\{ ... \right\}
```

```latex
\left| ... \right|
```

---

# 23. Nabla

Nabla:

```latex
\nabla
```

Gradient:

```latex
\nabla V
```

Divergence:

```latex
\nabla\cdot\mathbf{A}
```

Curl:

```latex
\nabla\times\mathbf{A}
```

---

# 24. Sections

```latex
\section{Introduction}
```

Subsection:

```latex
\subsection{Background}
```

Sub-subsection:

```latex
\subsubsection{Theory}
```

---

# 25. Lists

## Unordered List

```latex
\begin{itemize}
\item Physics
\item Mathematics
\item Chemistry
\end{itemize}
```

## Ordered List

```latex
\begin{enumerate}
\item First
\item Second
\item Third
\end{enumerate}
```

---

# 26. Tables

A basic table:

```latex
\begin{tabular}{c c}
Name & Marks \\
Khalid & 95 \\
Ali & 90
\end{tabular}
```

Here:

```text
&  → separates columns
\\ → ends a row
```

---

# 27. Figures

Images can be included using appropriate packages and commands.

A common pattern is:

```latex
\begin{figure}
\centering
\includegraphics{image.png}
\caption{My Image}
\end{figure}
```

The `graphicx` package is commonly loaded for `\includegraphics`.

---

# 28. References

Create a label:

```latex
\label{eq:energy}
```

Reference it later:

```latex
\ref{eq:energy}
```

This allows references to update automatically when the document changes.

---

# 29. Bibliography

LaTeX supports several bibliography workflows, including:

```text
BibTeX
BibLaTeX
```

A bibliography system allows references to be stored and cited systematically.

---

# 30. Page Layout

Page appearance can be controlled using packages and document settings.

For example, the `geometry` package is commonly used for margins:

```latex
\usepackage[margin=1in]{geometry}
```

Here:

```text
\usepackage → command
[margin=1in] → option
{geometry} → package argument
```

---

# 31. Environments

An environment starts with:

```latex
\begin{environment}
```

and ends with:

```latex
\end{environment}
```

General pattern:

```latex
\begin{environment}
Content
\end{environment}
```

Examples:

```latex
\begin{itemize}
...
\end{itemize}
```

```latex
\begin{equation}
...
\end{equation}
```

```latex
\begin{matrix}
...
\end{matrix}
```

---

# 32. Packages

Packages extend LaTeX's capabilities.

General syntax:

```latex
\usepackage{package}
```

With options:

```latex
\usepackage[options]{package}
```

Example:

```latex
\usepackage{amsmath}
```

Packages are normally loaded in the preamble.

---

# 33. Custom Commands

You can define your own commands.

Example:

```latex
\newcommand{\R}{\mathbb{R}}
```

Then:

```latex
\[
x \in \R
\]
```

Custom commands can make large projects easier to maintain.

---

# 34. Labels and References

A useful pattern is:

```latex
\begin{equation}
E=mc^2
\label{eq:mass-energy}
\end{equation}
```

Then:

```latex
Equation \ref{eq:mass-energy}
```

The label identifies the object, while `\ref` retrieves its number.

---

# 35. Compilation

LaTeX source files normally use the `.tex` extension.

Example:

```text
main.tex
```

The source is compiled using a LaTeX engine such as:

```text
pdfLaTeX
XeLaTeX
LuaLaTeX
```

The exact engine depends on the document and its requirements.

---

# 36. Errors and Debugging

When LaTeX reports an error, check:

### 1. Missing backslash

Incorrect:

```latex
alpha
```

Correct:

```latex
\alpha
```

### 2. Missing brace

Incorrect:

```latex
\frac{a}{b
```

Correct:

```latex
\frac{a}{b}
```

### 3. Wrong environment

Incorrect:

```latex
\begin{itemize}
...
\end{equation}
```

The opening and closing environments must match.

Correct:

```latex
\begin{itemize}
...
\end{itemize}
```

### 4. Missing package

If a command is provided by a package, load the required package in the preamble.

---

# 37. LaTeX on Mobile

You can use LaTeX on a smartphone through:

- Online LaTeX editors
- Browser-based editors
- Mobile code editors
- LaTeX-capable writing applications

For learning syntax and writing small equations, mobile is sufficient.

---

# 38. LaTeX on PC

PC is particularly useful for:

- Large documents
- Books
- Research papers
- Assignments
- Scientific reports
- Multiple-file projects
- Offline compilation

You can use an online editor or install a LaTeX distribution and editor.

---

# 📌 Syntax Cheat Sheet

| Syntax | Meaning |
|---|---|
| `\command` | Command |
| `{argument}` | Required argument / grouping |
| `[option]` | Commonly optional argument |
| `^` | Superscript |
| `_` | Subscript |
| `{...}` | Grouping |
| `%` | Comment |
| `\begin{...}` | Start environment |
| `\end{...}` | End environment |
| `&` | Alignment / column separator |
| `\\` | Line break in applicable contexts |
| `\frac{a}{b}` | Fraction |
| `\sqrt{x}` | Square root |
| `\sqrt[n]{x}` | nth root |
| `\sum_{i=1}^{n}` | Summation with limits |
| `\int_a^b` | Integral with limits |
| `\nabla` | Nabla |
| `\partial` | Partial derivative |
| `\infty` | Infinity |
| `\alpha` | Greek letter |
| `\mathbf{v}` | Bold mathematical symbol |
| `\textbf{...}` | Bold text |

---

# 🧠 The Core LaTeX Pattern

The most useful general pattern to remember is:

```latex
\command[optional argument]{required argument}
```

For example:

```latex
\sqrt[n]{x}
```

contains:

```text
\sqrt → command
[n]   → optional argument
{x}   → required argument
```

Another example:

```latex
\documentclass[12pt]{article}
```

contains:

```text
\documentclass → command
[12pt]         → optional argument
{article}      → required argument
```

---

# 🏆 Golden Rules

1. Most LaTeX commands begin with `\`.
2. Required arguments are commonly written inside `{}`.
3. Optional arguments are commonly written inside `[]`.
4. Use `{}` to group multiple characters.
5. Use `^` for superscripts.
6. Use `_` for subscripts.
7. Match every `\begin{...}` with the correct `\end{...}`.
8. Escape LaTeX special characters when you want them printed literally.
9. Load required packages in the preamble.
10. Compile your document to see the final result.

---

# 🚀 Learning Path

```text
01 — Introduction
        ↓
02 — Basic Syntax
        ↓
03 — Commands & Arguments
        ↓
04 — Text Formatting
        ↓
05 — Mathematical Expressions
        ↓
06 — Equations & Environments
        ↓
07 — Tables & Figures
        ↓
08 — References & Bibliography
        ↓
09 — Packages
        ↓
10 — Custom Commands
        ↓
11 — Large Documents
        ↓
12 — Advanced LaTeX
```

---

# 🎯 Final Goal

The purpose of this Wiki is to help you understand **why LaTeX syntax works**, rather than simply memorizing commands.

The fundamental idea is:

```text
LaTeX
 ├── Commands
 ├── Arguments
 ├── Groups
 ├── Environments
 ├── Packages
 ├── Text Mode
 └── Math Mode
```

Once these fundamentals are understood, complex LaTeX documents become much easier to build and understand.

> **Learn → Write → Compile → Fix → Repeat**
