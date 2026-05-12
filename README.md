# Project 1: The Semantic Skeleton

## Overview
The **Semantic Skeleton** is a disciplined exploration of structural HTML. This project involves building a machine status report using exclusively semantic HTML tags. By removing the "crutches" of CSS and JavaScript, this project emphasizes the importance of the document's underlying data structure, accessibility, and machine-readability.

## Objectives
- **Structural Thinking:** Learn to organize data logically using HTML5 sectioning elements.
- **Accessibility Foundations:** Ensure the document is inherently navigable by screen readers and keyboard users without extra configuration.
- **Standardization:** Utilize the `<time>` element and other specific tags to provide machine-readable metadata.

## The Challenge Constraints
To achieve the goals of this project, the following rules were strictly followed:
1.  **Semantic Tags Only:** Use `<article>`, `<section>`, `<details>`, `<summary>`, `<time>`, and appropriate headings.
2.  **Zero CSS:** No inline styles, no `<style>` blocks, and no external stylesheets. The layout is determined by the browser's default User Agent stylesheet.
3.  **Zero JavaScript:** All interactivity (like expanding/collapsing logs) must rely on native HTML elements like `<details>`.
4.  **No `<div>` or `<span>`:** Every container must have a specific semantic meaning.

## Key Elements Used
- **`<article>`**: Defines the machine report as a self-contained unit that could be distributed or reused independently.
- **`<section>`**: Groups related information (e.g., "Vital Statistics" vs. "Active Logs").
- **`<details>` & `<summary>`**: Creates a native, accessible disclosure widget for technical logs and specs.
- **`<time>`**: Standardizes dates and times using the `datetime` attribute for SEO and calendar integration.
- **`<header>` & `<footer>`**: Defines the introductory and concluding information for the document and the specific report.

## Implementation Details
The report represents a status dashboard for an industrial machine (e.g., the "XR-9000 Hydraulic Press").

### Features:
- **Hierarchical Headings:** Clear parent-child relationships between the dashboard title and machine-specific IDs.
- **Native Interactivity:** The "View System Logs" section allows users to toggle visibility using standard browser behavior.
- **Keyboard Navigation:** The document is fully navigable using the `Tab` and `Enter` keys out of the box.

## How to Run
1.  Save the code as `index.html`.
2.  Open the file in any modern web browser (Chrome, Firefox, Safari, Edge).
3.  Note how the browser applies default styles to help distinguish headings, lists, and interactive elements.

## Why Semantic HTML?
Using semantic HTML instead of generic `<div>` containers provides:
1.  **SEO Benefits:** Search engines prioritize content wrapped in meaningful tags.
2.  **Interoperability:** Better performance on devices like smartwatches, e-readers, and specialized browsers.
3.  **Developer Experience:** The code is self-documenting; another developer can immediately understand the content's purpose by looking at the tags.

---
*This project is part of a series focused on fundamental web development mastery.*
