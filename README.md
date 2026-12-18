# Red-Ink
# Red Ink

### Your exam desk. Reimagined.

**Red Ink is a handwritten exam practice and assessment platform designed to bring the experience of sitting a real examination into a modern, intelligent workspace.**

Built around the way students actually study — writing, solving, explaining, making mistakes, and improving — Red Ink aims to transform ordinary exam practice into a more structured, insightful experience.

Not another flashcard app. Not another collection of past papers.

A smarter way to practice.

---

## The idea

Examinations test more than whether you know the answer. They test whether you can communicate your understanding, show your working, apply concepts, and earn marks.

Most digital study tools weren't designed around that experience.

Red Ink takes a different approach.

It combines handwritten answers, handwriting recognition, structured marking, and intelligent feedback into one unified exam environment.

The goal is simple:

**Make digital exam practice feel less like using an app and more like having your own intelligent examination desk.**

## What makes Red Ink different?

### ✍️ Write naturally

Use Apple Pencil and PencilKit to answer questions in your own handwriting.

Show calculations, annotate your reasoning, structure explanations, and work through problems naturally.

Your answers should look like answers written in an examination — not text typed into a form.

### 🧠 Understand your answers

Red Ink is designed around handwriting recognition and answer interpretation.

Its OCR pipeline uses Apple Vision to convert handwritten work into text that can be inspected and evaluated.

Recognition is only the beginning. The real challenge is understanding what a student meant and how their answer relates to the marking criteria.

### 🎯 Marking that respects the mark scheme

Red Ink's deterministic marking engine is designed to evaluate answers against structured marking points.

It supports concepts such as:

- Phrase and keyword matching
- Context and clause-aware interpretation
- Numerical marking
- Mark dependencies and caps
- Error carried forward (ECF)
- Unclear evidence handling

The objective isn't simply to match words.

It's to evaluate evidence against the criteria that actually award marks.

### 📊 Learn from the result

Assessment should be more than a number.

Red Ink is designed to make marking useful for revision by connecting performance with individual topics and areas that need more attention.

The bigger picture matters: understanding where marks are gained, where they are lost, and what to improve next.

### 🤖 Optional local AI feedback

Red Ink is being designed with an optional local AI layer.

The intended approach is to provide additional explanations and feedback while keeping deterministic marking independent.

AI feedback is advisory — it does not replace or overwrite the marking engine's results.

Local AI availability depends on compatible models and device support.

---

## Beyond a single subject

Red Ink's vision extends beyond one examination board or subject.

The platform is being designed around a shared foundation that can support different academic disciplines:

| Subject          | Assessment focus                                   |
| ---------------- | -------------------------------------------------- |
| Chemistry        | Chemical concepts, equations and terminology       |
| Biology          | Scientific explanations and biological terminology |
| Physics          | Equations, calculations and physical reasoning     |
| Mathematics      | Working, methods and mathematical accuracy         |
| Computer Science | Algorithms, logic and technical explanations       |
| English          | Written arguments, analysis and extended responses |

Different subjects require different marking intelligence.

Red Ink aims to bring those capabilities together without forcing every subject into the same marking system.

---

## Built with purpose

Red Ink is an iPad-first application built around Apple's native technologies.

| Technology                | Purpose                                       |
| ------------------------- | --------------------------------------------- |
| Swift / SwiftUI           | Application architecture and interface        |
| PencilKit                 | Natural handwritten input                     |
| Apple Vision              | On-device handwriting recognition             |
| Core ML                   | Intended local AI inference                   |
| Structured marking engine | Deterministic assessment                      |
| Modular architecture      | Extensibility across subjects and exam boards |

Privacy, reliability, and predictable assessment are important design principles.

The intended experience prioritises on-device processing wherever supported.

---

## The philosophy

A good study tool shouldn't distract you from studying.

It should make the difficult parts easier to manage.

Red Ink is built around a few principles:

- **Writing first.** Students should be able to work naturally.
- **Evidence over guesswork.** Marks should be tied to marking criteria.
- **Transparency.** Students should be able to inspect recognised text and understand assessment feedback.
- **Modularity.** Different subjects deserve appropriate marking intelligence.
- **Reliability before spectacle.** A dependable learning experience matters more than flashy features.

---

## The bigger picture

Imagine opening an examination paper, writing your answers by hand, submitting your work, and receiving structured feedback that helps you understand exactly where your knowledge stands.

Imagine doing that across subjects, examination boards, and levels of study — in one workspace.

That's the direction Red Ink is working towards.

**One workspace. Every subject. A smarter way to prepare.**

---



### RED INK

*Think. Write. Understand. Improve.*



---

Red Ink is an independently developed project. Features described as planned or in development are not necessarily available in the current build.
