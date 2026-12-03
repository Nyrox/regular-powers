---
name: ui-iteration
description: "Iteratively work on a UI design. Use when the operator asks to iteratively design UI features (or via /skill:ui-iteration). Turns a feature concept into a branching tree of UI concepts which are refined until a satisfactory design is reached."
---

# Iteratively designing UI

Turn a feature request or idea into a set of UI mockups through collaborative dialoque.

**Announce at start:** "Using iterative UI design to design [thing]."

<HARD-GATE>
Do NOT write code, scaffold or take any implementation action in the operators main checkout
until you have presented the design and operator has approved it.
</HARD-GATE>

## The Process

**Understanding the idea:**

- Check the current project state first (files, docs, recent commits).
- Ask questions one at a time, focused on purpose, constraints, success criteria.
- Do not stop at some fixed number of questions. Keep asking until there are no open questions left.
- **Propose approaches** - Present different options with realistic trade-offs, lead with your recommendation and why.

**Clarifying requirements:**

- Make sure you understand the design considerations properly before beginning UI development, either from project context or by asking the operator
- Example considerations: Target audience, design language, technical sophistication
- Keep designs simple. Only add features if they are actually needed. When in doubt YAGNI.

**Iteration:**

- At every step of the iteration, the goal is to produce multiple variants which explore different ideas or solution approaches in the UI.
- Each variant produced should isolate one concept or design idea to test
- After every iteration, present the operator with the paths and browser links to the generated screenshots

**Anatomy of a variant:**

While developing variants, keep a directory of your work in a temporary folder, either globally or within the project in a ignored folder. Share common subcomponents of your design in a folder called components. Design variants in a folder called designs. When producing multiple variants of a common subtheme, use subfolders aggressively.

Example:

designs/
  cart-picker-no-carets/
    with-highlights-v1/
      highlights-strong.html
      highlights-strong.png
      highlights-weak.html
      highlights-weak.png
    no-highlights-v1/
    no-highlights-v2/
  cart-picker-mobile-first/
  cart-picker-material/

## Design Guidelines

**Consistency:**

Always strive to reuse existing design components, language, styles, sizes, fonts, colors, etc. when building UI in the context of an existing product. Before starting a design, always check the project for existing theme or global style settings.

Do not reinvent UI patterns which already exist. Either use the existing components code verbatim or re-create them as static HTML fragments to use in the design.

**Principle of least astonishment:**

UIs should be unsurprising. Use common design patterns.

## After the Design

When the design is approved by the operator, the next step is to draft a spec using the superpowers workflow. Use the brainstorming skill to verify technical details before handing off to subagent-driven-development.
