# Obsidian RTL CSS Snippet

A per-note RTL CSS snippet for [Obsidian](https://obsidian.md/) designed for Persian, Arabic, Hebrew, and other right-to-left documents, with particular focus on **mixed Persian/English technical notes**.

The main goal is simple:

> Notes marked as RTL should remain structurally RTL even when a paragraph, heading, table cell, or list item starts with English text.

At the same time, code blocks and technical code fragments remain LTR.

---

## Features

* Per-note RTL support using Obsidian `cssclasses`
* RTL support in:

  * Reading View
  * Live Preview
  * Source Mode
* Forces RTL paragraph direction even when content starts with English
* Correct handling for mixed Persian/English content
* RTL headings
* RTL ordered and unordered lists
* RTL task lists
* RTL blockquotes
* RTL callouts
* RTL tables
* RTL footnotes
* RTL embeds
* RTL Properties/Metadata
* LTR fenced code blocks
* LTR inline code
* LTR MathJax/math expressions
* LTR escape hatch for selected content
* Uses Unicode bidi isolation to prevent mixed-direction text corruption

---

## Why this snippet exists

Modern Obsidian supports automatic RTL/LTR detection.

That works well for many documents, but it can produce undesirable results in Persian technical documents.

For example:

```markdown
## Epic — هویت یکپارچه داریک
```

or:

```markdown
User Story — کاربر باید بدون ثبت‌نام مجدد وارد سامانه شود.
```

Because these blocks begin with English text, automatic direction detection may treat them as LTR.

For a Persian document, this is usually not the intended behavior.

This snippet uses a different rule:

> If a note is explicitly marked as RTL, normal document content is always treated as RTL regardless of its first character.

English text still renders normally inside the RTL paragraph because the browser's Unicode bidirectional algorithm is preserved.

---

## Installation

Copy the CSS file into:

```text
<Vault>/.obsidian/snippets/
```

For example:

```text
MyVault/
└── .obsidian/
    └── snippets/
        └── rtl.css
```

Then open Obsidian:

```text
Settings
→ Appearance
→ CSS snippets
```

Reload snippets if necessary and enable:

```text
rtl
```

---

## Usage

Add the following frontmatter to any note that should use RTL layout:

```yaml
---
cssclasses:
  - rtl
---
```

The RTL behavior applies only to that note.

This allows the same vault to contain:

* Persian notes
* English notes
* mixed-language notes
* technical documentation
* source code documentation

without changing the direction of the entire Obsidian interface.

---

## Example

```markdown
---
cssclasses:
  - rtl
---

# Epic — هویت یکپارچه داریک

## User Story — ورود کاربر

User باید بتواند از طریق Partner وارد Daric شود.

Endpoint مورد استفاده:

`GET /api/v1/users/{id}`

در صورت نامعتبر بودن Token باید `HTTP 401 Unauthorized` برگردد.
```

The heading and paragraphs remain RTL even though several lines begin with English.

---

## Code Blocks

Code blocks are explicitly isolated as LTR.

For example:

````markdown
```json
{
  "userId": 12345,
  "status": "Active",
  "isVerified": true
}
```
````

They should render as normal left-to-right code:

```json
{
  "userId": 12345,
  "status": "Active",
  "isVerified": true
}
```

This applies to languages such as:

* JSON
* JavaScript
* TypeScript
* Python
* Bash
* PowerShell
* SQL
* CSS
* HTML
* YAML
* Mermaid source

---

## Inline Code

Inline code is also treated as an isolated LTR segment.

Example:

```markdown
برای دریافت اطلاعات کاربر از `GET /api/v1/users/{id}` استفاده کنید.
```

Identifiers such as these therefore remain readable:

```text
partnerUserId
HTTP 401
/api/v1/users/{id}
Authorization: Bearer <token>
C:\Users\example\Documents
/home/user/notes
```

For technical Persian documentation, wrapping APIs, identifiers, paths, commands, and similar tokens in Markdown inline code is recommended.

---

## Tables

Tables are treated as RTL structures.

Example:

```markdown
| Endpoint | توضیحات | Status |
| --- | --- | --- |
| `GET /users` | دریافت کاربران | Active |
| `POST /auth` | ایجاد نشست | Enabled |
| `DELETE /session` | حذف نشست | Disabled |
```

The table layout remains RTL while English and code fragments retain their normal internal character order.

---

## Lists

Both ordered and unordered lists follow RTL layout:

```markdown
1. Partner کاربر را شناسایی می‌کند.
2. API اطلاعات را ارسال می‌کند.
3. Daric درخواست را اعتبارسنجی می‌کند.
4. Session ایجاد می‌شود.
```

Task lists are also supported:

```markdown
- [x] بررسی National ID
- [ ] User Mapping
- [ ] Session Creation
- [ ] API Test
```

---

## Callouts

Obsidian callouts are supported:

```markdown
> [!warning] HTTP 401
> اگر Token نامعتبر باشد، Session نباید ایجاد شود.
```

The callout structure remains RTL while inline code and technical identifiers remain isolated.

---

## Blockquotes

Blockquotes are moved to the RTL side using logical CSS properties:

```markdown
> User Story: کاربر باید بتواند بدون ثبت‌نام مجدد وارد سامانه شود.
```

The border and padding are also adjusted for RTL layout.

---

## Math

Math expressions remain LTR internally.

Inline example:

```markdown
انرژی برابر $E = mc^2$ است.
```

Display example:

```markdown
$$
E^2 = p^2c^2 + m^2c^4
$$
```

This prevents mathematical notation from being affected by the surrounding RTL document direction.

---

## Explicit LTR Sections

Sometimes a complete non-code section should remain LTR.

An `.ltr` escape hatch is included for this purpose.

Example:

```html
<div class="ltr">

## English Documentation

This entire section should remain left-to-right.

1. First item
2. Second item
3. Third item

</div>
```

Inline usage is also possible:

```html
<span class="ltr">ABC-123 / TEST-456</span>
```

---

## Reading View vs Live Preview

Obsidian handles direction differently in its editor and rendered Reading View.

### Live Preview / Source Mode

Obsidian can assign direction attributes to individual editor lines.

For notes explicitly marked with `.rtl`, this snippet overrides those automatic decisions and establishes RTL as the default line direction.

Code blocks remain exempt and stay LTR.

### Reading View

Reading View may render individual Markdown blocks using automatic direction detection.

This can cause a block beginning with English to become LTR.

The snippet explicitly overrides automatic block direction inside `.rtl` notes and establishes an RTL base direction while preserving Unicode bidi behavior inside the text.

This is necessary for cases such as:

```text
Epic — هویت یکپارچه داریک
```

where `Epic` should not make the entire heading LTR.

---

## Bidirectional Text Strategy

The snippet deliberately does **not** use:

```css
unicode-bidi: bidi-override;
```

Using `bidi-override` can reorder English characters and produce broken technical text.

Instead, normal document blocks use an RTL base direction combined with bidi isolation.

Conceptually:

```css
direction: rtl;
unicode-bidi: isolate;
```

LTR technical content is isolated separately:

```css
direction: ltr;
unicode-bidi: isolate;
```

This allows Persian and English to coexist without reversing the internal order of English words, paths, APIs, code, or numbers.

---

## Recommended Writing Style

For the most predictable output in technical Persian documents, use Markdown inline code for machine-readable values.

Prefer:

```markdown
Endpoint برابر `GET /api/v1/users/{id}` است.
```

instead of:

```markdown
Endpoint برابر GET /api/v1/users/{id} است.
```

Likewise:

```markdown
مقدار `partnerUserId` باید یکتا باشد.
```

This improves bidi isolation for:

* API paths
* field names
* class names
* method names
* HTTP methods
* error codes
* CLI commands
* filenames
* URLs
* filesystem paths

---

## RTL Torture Testing

When modifying the snippet, test both:

```text
Reading View
Live Preview
```

against mixed-direction content including:

* Persian-only headings
* English-first headings
* Persian paragraphs
* English-first paragraphs
* Persian + English paragraphs
* numbers
* dates
* URLs
* email addresses
* inline code
* fenced code
* nested lists
* numbered lists
* task lists
* blockquotes
* callouts
* Persian tables
* English-first table headers
* numeric tables
* footnotes
* MathJax
* Mermaid
* Properties

A particularly important regression case is:

```markdown
## Epic — هویت یکپارچه داریک

### User Story — ثبت‌نام کاربر

API باید اطلاعات User را دریافت کند.
```

All three blocks should remain RTL.

---

## Design Philosophy

The snippet follows four rules:

1. **RTL is explicitly selected per note.**
2. **Normal content in an RTL note always has an RTL base direction.**
3. **Mixed Persian/English text uses normal Unicode bidi behavior.**
4. **Code and other inherently LTR content are isolated from the RTL document.**

The intention is not to make Obsidian itself RTL.

The intention is to make RTL Markdown documents predictable.

---

## Compatibility

Designed for modern Obsidian versions using:

* CodeMirror 6
* Live Preview
* Reading View
* `cssclasses` frontmatter
* modern Properties
* Obsidian callouts

Custom themes may override some styles. The snippet uses targeted selectors and `!important` where necessary to prevent themes and Obsidian's automatic direction detection from overriding explicit RTL notes.

---

## Example Frontmatter

Minimal:

```yaml
---
cssclasses:
  - rtl
---
```

With other classes:

```yaml
---
cssclasses:
  - rtl
  - wide-page
  - custom-note
---
```

---

## File

Use:

```text
rtl.css
```

inside:

```text
.obsidian/snippets/
```

Enable it from Obsidian's **Appearance → CSS snippets** settings.

---

## Scope

This snippet modifies note rendering only when the note contains:

```yaml
cssclasses:
  - rtl
```

It intentionally does not change:

* the Obsidian application UI
* sidebars
* Settings
* command palette
* PDF viewer
* embedded websites
* unrelated notes
