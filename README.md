# Vue3-WebDev-Kit

This repository contains the materials for a [Teaching Open Source (TOS) Kit](https://teachingopensource.org/Kits) for learning the basics of Web Development Using Vue.js v3. TOS Kits are designed to facilitate learning in an authentic environment that simulates an open source project and community.

While completing the Vue3-WebDev-Kit students will work will be similar to working in an open source community. In particular, they will:

- begin by forking an existing repository.
- work in a GitHub Codespace that provides a cloud based Visual Studio Code (VSCode) Integrated Development Environment (IDE).
- interact with an Issue Tracker to complete the assignments that make up the Kit.
- gain exposure to tooling that is common in open source projects (e.g. code formatters and linters, Git hooks, GitHub CI/CD actions).
- create pull requests to submit completed work.
- interact with GitHub actions and Copilot agents that simulate some elements of an open source community.

## Getting Started

### Nominal Use

- The kit contains 8 Assignments each consisting of a _Tutorial_ and an _Extension_.
  - Tutorials ask students follow instructions or videos to learn fundamentals and produce an artifact.
  - Extensions ask students to apply what they have learned to extend the artifact, first on their own, and then using AI tools.
- The assignments are largely hands-on and do not require much introduction or lecture.
- Each tutorial and extension is targeted to require approximately 2-3 hours of work.
- Extensions take a gradual and conservative approach to the introduction of AI tools.
  - They assume no prior work with AI tools for software development in order to establish a baseline.
  - They look increasingly capable AI tools
    - None - use the documentation.
    - Completions (Intellisense) and Suggestions (AI)
    - Ask mode
    - Edit mode
    - Agent mode
    - Planning mode

### Deploy

**This is a work in progress. Full instructions for using this kit will be created and published here when it is ready for use.**

## Development

### Style Guide

The assignments in this kit are written as issues in this repository. These assignments follow this style guide.

- Assignments and Extensions are ordered using _letters_ (e.g. Tutorial A, Extension A, Tutorial B, ...).
  - This ensures they are not conflated with class numbers in courses that use them.
  - e.g. Class 3 might assign Tutorial A, which is less confusing that if it has assigned Tutorial 1.
- Issue Structure
  - Begin with a top-level heading giving the assignment type, letter, a single `-` and its title.
    - Body text describing the purpose of the assignment appears below the top-level heading.
  - Use one second level heading for each major section of the assignment.
    - Body text describing the purpose of the section appears below the second-level heading.
    - Use third level headings to define "Tasks" and "Self Check" sections within each major section of the assignment.
      - The "Tasks" and "Self Check" sections contain numbered lists that define:
        - The tasks to be completed.
        - A set of self-check questions students can use to check their comprehension of the material.
    - Fourth level headings can be used within tasks in place of numbered lists for additional emphasis when each task requires explanation.  Text should be indented below these headings (use `<dl><dd> </dd></dl>` HTML tags.
- Body Text Formatting
  - _Italics_ indicate the first use of important terms.
    - Hypertext Markup Language (HTML) uses _tags_ to structure the content on web pages.
  - "Quotes" are placed around user interface elements, documents, or document sections.
    - Open the "&lt; &gt; Code" tab in GitHub.
    - Find the "Quick Reference" document.
  - `Monospace` text is used for syntax, programming language key words, commands, and Git branch names
    - How are the `<th>` and `<td>` elements different?
    - Use `git status` to check for uncommitted changes.
    - The `main` branch.
  - I.e. and e.g.
    - Used in parentheses (e.g., like this) or in sub-bullets.
    - I.e., like this.
    - Both i.e. and e.g. are followed by commas.
- Terminology
  - Copilot _modes_ (_suggestions_, _ask_, _edit_, _agent_, _plan_).
  - Copilot provides _suggestions_.
  - Intellisense provides _completions_.

### Structure

- The `main` branch contains all of the starter code and structure for the repository.
- `start-...` branches contain the starter code for each tutorial or extension.
  - E.g. `start-tutorial-A`, `start-extension-A`.
  - Each `start-...` branch includes a `.assignment` file.
    - This file is used by the Git shim (`bin/git`) to confirm the right starting point when creating a feature branch.
    - The `.assignment` file contains:
      ```text
      assignment: Tutorial A - this is a test.
      start-branch: start-tutorial-A
      issue: 7
      ```
    - `assignment` gives the title of the assignment.
    - `start-branch` gives the exact name of the start branch (the one containing the file.)
    - `issue` indicates the number in the issue tracker for the assignment.
- If commits are added to `main`, they should be merged into all `start-...` branches.

---

![Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png 'Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License') All textual materials used in this repository including tickets in the Issue Tracker are licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-nc-sa/4.0/).

![GPL V3 or Later](https://www.gnu.org/graphics/gplv3-or-later-sm.png 'GPL V3 or later') All executable code in this repository is licensed under the [GNU General Public License Version 3 or later](https://www.gnu.org/licenses/gpl.txt).
