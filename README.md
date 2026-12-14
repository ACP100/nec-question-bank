# NEC Computer Engineering (ACtE) — Question Bank

A clean, structured, deduplicated collection of **5,269 Multiple Choice Questions (MCQs)** for the **Nepal Engineering Council (NEC) Computer Engineering (ACtE)** licensing examination, organized across all 10 official syllabus chapters.

## Contents

- **[nec-computer-engineering-questions.json](nec-computer-engineering-questions.json)** — Complete machine-readable dataset (all 5,269 questions grouped by chapter)
- **[nec-past-year-questions-pyq.md](nec-past-year-questions-pyq.md)** — **370** tagged Past-Year / Memory-Based Questions (PYQs) with explanations
- **`chapters/`** — Per-chapter Markdown question sets (`ch01` through `ch10`)

## Chapter Breakdown

| Ch | Topic | Questions | Tagged PYQs | File |
|---:|---|---:|---:|---|
| 1 | Basic Electrical and Electronics Engineering | 916 | 135 | [chapters/ch01-basic-electrical-and-electronics-engineering.md](chapters/ch01-basic-electrical-and-electronics-engineering.md) |
| 2 | Digital Logic and Microprocessor | 661 | 29 | [chapters/ch02-digital-logic-and-microprocessor.md](chapters/ch02-digital-logic-and-microprocessor.md) |
| 3 | Programming Language and Its Applications | 756 | 34 | [chapters/ch03-programming-language-and-its-applications.md](chapters/ch03-programming-language-and-its-applications.md) |
| 4 | Computer Organization and Embedded System | 646 | 51 | [chapters/ch04-computer-organization-and-embedded-system.md](chapters/ch04-computer-organization-and-embedded-system.md) |
| 5 | Concept of Computer Network and Network Security | 315 | 28 | [chapters/ch05-concept-of-computer-network-and-network-security.md](chapters/ch05-concept-of-computer-network-and-network-security.md) |
| 6 | Theory of Computation and Computer Graphics | 264 | 16 | [chapters/ch06-theory-of-computation-and-computer-graphics.md](chapters/ch06-theory-of-computation-and-computer-graphics.md) |
| 7 | Data Structures, Algorithms, Database and Operating Systems | 533 | 25 | [chapters/ch07-data-structures-algorithms-database-and-operating-systems.md](chapters/ch07-data-structures-algorithms-database-and-operating-systems.md) |
| 8 | Software Engineering and Object-Oriented Analysis and Design | 246 | 12 | [chapters/ch08-software-engineering-and-object-oriented-analysis-and-design.md](chapters/ch08-software-engineering-and-object-oriented-analysis-and-design.md) |
| 9 | Artificial Intelligence and Neural Networks | 365 | 22 | [chapters/ch09-artificial-intelligence-and-neural-networks.md](chapters/ch09-artificial-intelligence-and-neural-networks.md) |
| 10 | Project Planning, Design and Implementation | 567 | 18 | [chapters/ch10-project-planning-design-and-implementation.md](chapters/ch10-project-planning-design-and-implementation.md) |

## JSON Schema

Each entry in `chapters[].questions` in `nec-computer-engineering-questions.json` follows this structure:

```json
{
  "id": "NEC-CH01-0001",
  "chapter": 1,
  "chapter_title": "Basic Electrical and Electronics Engineering",
  "question": "...",
  "options": ["...", "...", "...", "..."],
  "answer_index": 0,
  "answer": "...",
  "explanation": "...",
  "is_pyq": true,
  "year": 2080,
  "source_tag": "NEC_BOOK_CHAITRA_2080",
  "source": "aasis2002/NEC-CS-App"
}
```

## Sources

Compiled and deduplicated from open-source NEC Computer Engineering preparation repositories:

- [aasis2002/NEC-CS-App](https://github.com/aasis2002/NEC-CS-App) — 715 questions (including 370 tagged PYQs and explanations)
- [SamirWagle/NECPrep](https://github.com/SamirWagle/NECPrep) — 2,187 unique questions across Chapters 1–10
- [gautamsudip/NEC_Exam_Preparation_App](https://github.com/gautamsudip/NEC_Exam_Preparation_App) — 2,367 unique questions across Sections 1–10
