---
theme: seriph
title: Your Presentation Title
info: |
  ## Your Presentation
  Brief description of your presentation.
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
---

# Your Presentation Title

Subtitle or tagline

<div class="abs-br m-6 text-sm">
  Your Name · Date
</div>

<!--
Add your speaker notes here. These will be visible in presenter mode.
-->

---

# Introduction

Use bullet points for key ideas:

- First key point
- Second key point
- Third key point

<v-click>

💡 Use `v-click` to reveal content progressively

</v-click>

<!--
Speaker notes: Remember to emphasize the first point
-->

---
layout: two-cols
---

# Two Column Layout

Left column content goes here.

You can add:
- Text
- Lists
- Images
- Code

::right::

<div class="pl-8">

## Right Side

And different content on the right.

```ts
// Code example
function hello() {
  console.log('Hello!')
}
```

</div>

---

# Code Examples

Code blocks with syntax highlighting:

```typescript {2-3|5-6|all}
// Line highlighting example
function fibonacci(n: number): number {
  if (n <= 1) return n

  return fibonacci(n - 1) + fibonacci(n - 2)
}
```

Use `{2-3|5-6|all}` for step-by-step highlighting

---
layout: center
class: text-center
---

# Questions?

Contact: your.email@example.com

[Documentation](https://sli.dev) · [GitHub](https://github.com/slidevjs/slidev)

<!--
Final slide notes
-->
