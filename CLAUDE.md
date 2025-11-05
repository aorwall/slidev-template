# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Slidev presentation template repository. Slidev is a markdown-based presentation framework for developers that allows creating slides using markdown with Vue components, animations, and code highlighting.

### Starting a New Presentation

When using this template for a new presentation:
1. **Rename the project**: Update the `name` field in `package.json` to reflect your presentation topic (e.g., `"my-conference-talk"`, `"q4-product-review"`)
2. **Update slides.md**: The template includes minimal example slides showing common patterns:
   - Title slide with metadata
   - Content slide with `v-click` animations
   - Two-column layout example
   - Code highlighting example
   - Final Q&A slide

   **Replace these example slides** with your actual content while keeping useful patterns as reference
3. **Customize frontmatter**: Update the `title`, `info`, and other fields in the slides.md frontmatter to match your presentation

## Development Workflow

### Using MCP Tools
This repository is configured to work with Claude Code's MCP (Model Context Protocol) tools:
- Use `mcp__moatless-tools__startOrRestartPreviewServer` to start the development server
- Use `mcp__moatless-tools__takePreviewScreenshot` to capture the current preview state
- The preview server will automatically run with the configured port

### Manual Commands
If you need to run commands manually:
- `bun export` - Export presentation to PDF

## Architecture and Structure

### Core Files
- **slides.md** - Main presentation file containing all slides. This is the primary file to edit for presentation content
- **package.json** - Dependencies include `@slidev/cli`, themes (`@slidev/theme-default`, `@slidev/theme-seriph`), and Vue 3

### Directory Structure
- **components/** - Custom Vue components used in slides (e.g., `Counter.vue`)
- **pages/** - Additional slide files that can be imported into main slides (e.g., `imported-slides.md`)
- **snippets/** - External code snippets that can be referenced in slides (e.g., `external.ts`)

### Slide File Architecture

The `slides.md` file follows this structure:

1. **Frontmatter** (YAML at top of file):
   - `theme:` - Selects visual theme (e.g., `seriph`, `default`)
   - `background:` - Sets background image/color
   - `title:` and `info:` - Metadata about presentation
   - `mdc: true` - Enables MDC (Markdown Components) syntax
   - `transition:` - Slide transition animations
   - `drawings:` - Drawing/annotation settings
   - `duration:` - Presentation duration

2. **Slide Separators**: Slides are separated by `---` (three dashes)

3. **Per-slide Frontmatter**: Each slide can have its own frontmatter:
   ```markdown
   ---
   layout: two-cols
   transition: fade-out
   ---
   ```

### Key Slidev Concepts

#### Layouts
Slidev provides built-in layouts that control slide structure:
- `default` - Standard layout
- `center` - Centered content
- `cover` - Cover/title slide
- `two-cols` - Two column layout with `::right::` separator
- `image-right`, `image-left` - Content with side images
- `section` - Section divider
- `quote`, `fact`, `statement` - Special purpose layouts

Usage: Add `layout: layoutname` to slide frontmatter

#### Animations and Interactions

**Click Animations**:
- `v-click` - Element appears on click/space
  - `v-click.hide` - Element disappears after clicking
  - `v-click="3"` - Appears at specific click number (absolute positioning)
  - `v-click="'+1'"` - Appears relative to previous click
- `v-after` - Appears after previous v-click
- `v-clicks` - Component for progressive list reveals
  - `<v-clicks depth="2">` - Reveal nested items progressively
  - `<v-clicks every="2">` - Reveal items in groups
- `v-mark.{style}="{clickNumber}"` - Inline highlighting/marking (e.g., `v-mark.red="3"`, `v-mark.circle.orange="4"`)

**Motion Animations**:
- `v-motion` directive with `:initial`, `:enter`, `:click-N`, `:leave` states
- Powered by @vueuse/motion
- Example:
  ```html
  <div
    v-motion
    :initial="{ x: -80, opacity: 0 }"
    :enter="{ x: 0, opacity: 1 }"
    :click-3="{ x: 80 }">
    Animated content
  </div>
  ```

**Slide Transitions**:
- Configure via frontmatter: `transition: slide-left`, `fade`, `slide-up`, `view-transition`
- Can set different transitions for forward/backward navigation

**Code Highlighting**:
- Line highlighting: `` ```ts {4,6-7} ``
- Click-based highlighting: `` ```ts {all|4|6|6-7|9|all} ``
- Monaco editor: `` ```ts {monaco} `` (interactive editing)
- Monaco with execution: `` ```ts {monaco-run} ``
- Line numbers: `` ```ts {1-10|2-5} ``

**Shiki Magic Move**:
Animate transitions between code blocks:
````md
````md magic-move
```js
// version 1
```
```js
// version 2
```
````
````

#### Components

**Built-in Components**:
- `<Tweet id="..." />` - Embed tweets
- `<Youtube id="..." />` - Embed videos
- `<Toc />` - Table of contents
- `<v-drag>` - Draggable elements
- `<v-drag-arrow>` - Draggable arrows
- `<Arrow />` - Draw arrows between elements
- `<AutoFitText />` - Auto-scaling text

**Custom Components**:
- Place Vue SFCs in `components/` directory
- Automatically available in slides without imports
- Example: `<Counter :count="10" />` uses `components/Counter.vue`

#### Code Integration

**Import External Code**:
```markdown
<<< @/snippets/external.ts#snippet
```
This imports code from `snippets/external.ts` between `#region snippet` and `#endregion snippet` comments.

**Inline Script Setup**:
Add `<script setup lang="ts">` blocks directly in markdown for per-slide logic.

#### Diagrams and Math

**Mermaid**:
````markdown
```mermaid
graph TD
  A --> B
```
````

**PlantUML**:
````markdown
```plantuml
@startuml
  ...
@enduml
```
````

**LaTeX Math**:
- Inline: `$\sqrt{3x-1}$`
- Block: `$$ ... $$`

#### Importing Slides

Split presentations into multiple files:
```markdown
---
src: ./pages/imported-slides.md
---
```

#### Styling

**UnoCSS Classes**:
Slidev uses UnoCSS (Tailwind-like utility classes):
- Apply to slides via `class:` frontmatter
- Apply to elements: `<div class="text-center" />`
- Attributify mode: `<div text="center" />`

**Scoped Styles**:
```markdown
<style>
h1 {
  background-color: #2B90B6;
}
</style>
```

#### Presenter Features

- Presenter notes: Last HTML comment block in each slide becomes notes
- Presenter mode: Access via UI or separate window
- Timer and camera: Built-in presenter tools
- Remote access: Share presentation URL for remote viewing

## Modifying Presentations

When editing slides:

1. **Content changes**: Edit `slides.md` directly
2. **Adding interactivity**: Create Vue components in `components/`
3. **External code examples**: Add to `snippets/` and reference with `<<< @/snippets/file.ts`
4. **Splitting content**: Create additional `.md` files in `pages/` and import with `src:` frontmatter
5. **Theme changes**: Modify `theme:` in frontmatter or install additional themes via npm

The preview server provides hot module reloading, so changes appear immediately in the preview window.

## Tips and Best Practices

### Slide Organization
- **Modular structure**: Split large presentations into multiple files using `src:` imports
- **Consistent theming**: Choose a theme early and customize it rather than inline styling everything
- **Presenter notes**: Always add notes to slides using HTML comments at the end of each slide

### Code Presentation
- **Line highlighting**: Use `{1,3-5}` syntax to highlight specific lines in code blocks
- **Step-through highlighting**: Use `{all|1-2|3-5|all}` for progressive code reveals
- **Monaco editor**: Use `{monaco}` for live-editable code or `{monaco-run}` for executable code demos
- **External snippets**: Store reusable code in `snippets/` and import with `<<< @/snippets/file.ts#region`

### Animations and Interactivity
- **Progressive disclosure**: Use `v-click` extensively to reveal content step-by-step
- **Synchronize clicks**: Use absolute click numbers (`v-click="3"`) to synchronize multiple elements
- **Motion for emphasis**: Apply `v-motion` to key elements you want to draw attention to
- **Avoid overuse**: Too many animations can be distracting; use them purposefully

### Visual Design
- **UnoCSS utilities**: Leverage Tailwind-like classes for quick styling (`text-center`, `bg-blue-500`, etc.)
- **Layout templates**: Use built-in layouts (`two-cols`, `image-right`, `center`) before creating custom ones
- **Consistent spacing**: Use UnoCSS spacing utilities (`mt-4`, `p-8`) for consistent visual rhythm
- **Icons**: Utilize icon sets with `<carbon:icon-name />` or `<mdi:icon-name />` syntax

### Performance and Assets
- **Optimize images**: Compress images before adding to `public/` directory
- **Remote assets**: Slidev automatically bundles remote assets during build
- **Component reuse**: Create reusable Vue components for repeated slide patterns

## Resources and Documentation

### Official Documentation
- **Main documentation**: https://sli.dev/
- **Syntax guide**: https://sli.dev/guide/syntax
- **Animations guide**: https://sli.dev/guide/animations
- **Built-in components**: https://sli.dev/builtin/components
- **Theme & addons**: https://sli.dev/guide/theme-addon
- **Exporting**: https://sli.dev/guide/exporting

### Finding and Using Themes

**Browse Available Themes:**
- **Theme Gallery**: https://sli.dev/resources/theme-gallery
  - Official themes curated by Slidev team
  - Community themes
- **NPM Search**: Search for "slidev-theme" on npmjs.com

**Installing a Theme:**
1. Add theme to slides.md frontmatter:
   ```md
   ---
   theme: seriph
   ---
   ```
2. Slidev will prompt you to install it when you start the server, or manually install:
   ```bash
   bun add @slidev/theme-seriph
   ```
3. You can use short names (`seriph`) or full package names (`@slidev/theme-seriph`)

**Available Built-in Themes:**
- `default` - Clean, minimal theme
- `seriph` - Elegant theme with serif fonts (currently used in this template)
- `apple-basic` - Apple-inspired design
- `shibainu` - Playful theme
- Many more in the theme gallery

**Using Local Themes:**
- You can also point to a local theme directory: `theme: ./path/to/theme`
