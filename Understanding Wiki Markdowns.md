## Table of Contents
* **[What Is Wiki Markdown?](#what-is-wiki-markdown?)**
* **[Headings Markdown](#headings-markdown)**
* **[Table of content Markdown](#table-of-content-markdown)**
* **[Linebreak Markdown](#linebreak-markdown)**
* **[Italic Markdown](#italic-markdown)**
* **[Strong/Bold Markdown](#strong/bold-markdown)**
* **[Strike-through Markdown](#strike-through-markdown)**
* **[Horizontal Rule Markdown](#horizontal-rule-markdown)**
* **[Blockquote Markdown](#blockquote-markdown)**
* **[Links Markdown](#links-markdown)**
* **[Image Markdown](#image-markdown)**
* **[Unordered List Markdown](#unordered-list-markdown)**
* **[Ordered List Markdown](#ordered-list-markdown)**
* **[Paragraph Markdown](#paragraph-markdown)**
* **[Code Block Markdown](#code-block-markdown)**
* **[Tables Markdown](#tables-markdown)**
* **[Task List Markdown](#task-list-markdown)**


### What Is Wiki Markdown?
* Lightweight markup language with a plain text formatting syntax
* Can be converted into HTML and other formats using online converters
* It's main purpose is readability and ease of use during wiki documentations

### Headings Markdown

* Start line with hash (#)

Example:\
\# Heading 1\
\#\# Heading 2

---
---

### Table of content Markdown
* Start wiki page with \[ \[\_TOC\_\] \] and it will auto capture all headings markdown used in your page under the table of contents. Please note there is no space in between square brackets.

---
---

### Linebreak Markdown
* End line with backslash (\\)
---
---

### Italic Markdown
* Start and end line with asterisk (*) \
\*Write Your Text Here\*\
Example:\
*This is italic*
---
---

### Strong/Bold Markdown
* Start and end line with double asterisk (**) \
\*\*Write Your Text Here\*\*\
Example:\
**This is bold**
---
---

### Strike-through Markdown
* Start and end line with double tilde (~~) \
\~\~Write Your Text Here\~\~\
Example:\
~~This is strike-through~~
---
---

### Horizontal Rule Markdown
* Type triple dash only in a new line (---).

---
---

### Blockquote Markdown
* Start line with greater than sign (>)

Example:
>This is Quote!

---
---

### Links Markdown
* Write link display text enclosed within square brackets [] followed by web-link to be opened enclosed within parenthesis ()\
Example:\
[Guzzle Parameters](https://github.com/ja-guzzle/docs/-/wikis/Documentation/Guzzle-Parameters)
---
---

### Image Markdown
* This is same as link markdown where square brackets start with exclamation ![] followed by image web-link enclosed within parenthesis (). Here web-link is nothing but web path for image to be displayed.\
Example:\
![Just Analytics](https://www.justanalytics.com/hs-fs/hubfs/just-analytics-logo-new.png?width=1274&name=just-analytics-logo-new.png)

---
---

### Unordered List Markdown
* Start list item line with asterisk (*) followed by space which is followed by your text. For nested list, start line by hitting space twice followed by asterisk followed by space for nested list and rest is same.

Example:
* List Item 1
* List Item 2
  * Nested List Item 1

---
---

### Ordered List Markdown
* Start each list item line with 1.

Example:
1. List Item 1
1. List Item 2
1. List Item 3

---
---

### Paragraph Markdown
* Enclose text within \`\<p\>Your text here\<\/p\>\`.

Example:
`<p>This is paragraph.</p>`

---
---

### Code Block Markdown
* Start line with triple backtick \`\`\` followed by code block identifier like bash, python, java etc. End the code block by typing \`\`\` at the end.

Example:
```bash
$cd /guzzle/conf
```

```python
def add(num1, num2):
return num1 + num2
```
---
---

### Tables Markdown
* Start each line with pipe, followed by space, followed by your text for column 1, followed by space and pipe, followed by your text for column 2 and so on to keep adding columns.

\| Name \| Designation          \|\
\|------\|----------------------\|\
\| Alex \| Software Engineer    \|\
\| Bob  \| System Administrator \|


Example:

| Name | Designation |
|-------------------|--------------------------------|
| Alex | Software Engineer |
| Bob | System Administrator | 

---
---
### Task List Markdown
* Start each line with asterisk followed by space followed by cross sign enclosed by square bracket [x].

Example:
* [x] Task 1
* [x] Task 2
* [ ] Task 3

---
---