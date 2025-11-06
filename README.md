# ITMO Typst Template

A Typst template library for creating lab reports at ITMO University.

## Quick Start

1. **Create your lab report:**

   ```typst
   #import "itmo/lib.typ": *

   #show: setup

   #itmo-title-page(
     labn: "1",
     worktype: "Лабораторная работа",
     discipline: "Программная инженерия",
     group: "P12345",
     student1: "Иванов Иван Иванович",
     teacher: "Сидоров Сидор Сидорович",
     year: "2025"
   )

   #outline(title: "Содержание", depth: 3)
   #pagebreak()

   = Introduction

   Your lab report content here...
   ```

2. **Compile your document:**

   ```bash
   typst compile your-report.typ
   ```

## API Reference

### `setup`

The main setup function that configures the document styling. Must be called first.

```typst
#show: setup
```

### `itmo-title-page`

Creates the official ITMO title page.

**Parameters:**

- `labn` (string): Lab work number
- `worktype` (string): Type of work (e.g., "Лабораторная работа")
- `discipline` (string): Course/discipline name
- `group` (string): Student group number
- `student1` (string): First student's full name
- `student2` (string, optional): Second student's full name
- `teacher` (string): Teacher's full name
- `year` (string): Year
- `logo` (string, optional): Path to ITMO logo (default: "itmo.png")

**Example:**

```typst
#itmo-title-page(
  labn: "2",
  worktype: "Лабораторная работа",
  discipline: "Алгоритмы и структуры данных",
  group: "P31321",
  student1: "Петров Петр Петрович",
  teacher: "Иванов Иван Иванович",
  year: "2025"
)
```

### `code`

Includes code from an external file.

**Parameters:**

- `filename` (string): Path to the code file
- `lang` (string, optional): Programming language for syntax highlighting

**Example:**

```typst
#code("src/main.rs", lang: "rust")
```

### `code-block`

Creates an inline code block.

**Parameters:**

- `content` (string): Code content
- `lang` (string, optional): Programming language for syntax highlighting

**Example:**

```typst
#code-block("println!(\"Hello, ITMO!\");", lang: "rust")
```
