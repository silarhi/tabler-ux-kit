# CodeBlock

*Added in 0.15*

A snippet of code on a tinted surface (`.code-block`), with a copy button: the `tabler.js` clipboard
(`data-bs-toggle="clipboard"`) copies the text of the `<pre>`. Without a header, the button floats in the top right
corner. Requires Tabler 1.8+.

```twig {"preview":true}
<twig:Tabler:CodeBlock id="install-code" code="composer require silarhi/tabler-ux-components" />
```

The copy button targets the `<pre>` by its `id`: pass `id`, or one is generated.

## Installation

::: installation

## Header

`title` and `language` add a header; the copy button moves into it:

```twig {"preview":true}
{# templates/docs/configuration.html.twig #}
{% set config = "export default {\n    theme: 'dark',\n    radius: 'lg',\n}" %}
<twig:Tabler:CodeBlock id="config-code" code="{{ config }}" title="tabler.config.js" language="JavaScript" />
```

## Line numbers and highlighted lines

`numbered` shows a number before every line, `highlight` takes the numbers of the lines to point out, from 1. The
`code` prop is split into lines; its indentation is kept, and trailing line breaks are dropped:

```twig {"preview":true}
{# templates/docs/clipboard.html.twig #}
{% set share = "const button = document.querySelector('#share')\n\nClipboard.getOrCreateInstance(button, {\n    text: window.location.href,\n}).copy()" %}
<twig:Tabler:CodeBlock id="share-code" code="{{ share }}" title="share.js" numbered highlight="{{ [3, 4, 5] }}" />
```

## Max height

`scroll` limits the height and scrolls the code vertically; change the height with `--tblr-code-block-max-height`.
Long lines always scroll horizontally.

```twig {"preview":true}
{# templates/docs/clipboard.html.twig #}
{% set source = "import { Clipboard } from '@tabler/core'\n\nconst button = document.querySelector('#share')\nconst clipboard = Clipboard.getOrCreateInstance(button, {\n    text: window.location.href,\n})\n\nclipboard.copy()" %}
<twig:Tabler:CodeBlock id="scroll-code" code="{{ source }}" numbered scroll style="--tblr-code-block-max-height: 7rem" />
```

## Without copy button

```twig {"preview":true}
<twig:Tabler:CodeBlock id="plain-code" code="pnpm add @tabler/core" copy="{{ false }}" />
```

## Composed and syntax highlighting

The component does not highlight syntax: put the output of a highlighter (Prism, Shiki, Tempest Highlight…) in
`CodeBlock:Code`. The copy button reads the text, so the markup never ends up in the clipboard. For line numbers or
highlights, wrap each line in a `CodeBlock:Line`, one per line, **not indented**: a `<pre>` shows the indentation of the
template, and ux-twig-component trims the spaces at the start of a tag's content, so print an indentation with
`{{ '    ' }}`. The `code` prop has neither constraint.

```twig {"preview":true}
{# templates/docs/setup.html.twig #}
<twig:Tabler:CodeBlock numbered>
    <twig:Tabler:CodeBlock:Header>
        <twig:Tabler:CodeBlock:Title>src/<strong>Kernel.php</strong></twig:Tabler:CodeBlock:Title>
        <twig:Tabler:CodeBlock:Lang>PHP</twig:Tabler:CodeBlock:Lang>
        <twig:Tabler:CodeBlock:Copy target="#kernel-code" label="Copy the kernel" />
    </twig:Tabler:CodeBlock:Header>
    <twig:Tabler:CodeBlock:Code id="kernel-code">
{#- The lines are not indented: the indentation would end up in the <pre> #}
<twig:Tabler:CodeBlock:Line><span class="text-purple">final class</span> Kernel <span class="text-purple">extends</span> BaseKernel</twig:Tabler:CodeBlock:Line>
<twig:Tabler:CodeBlock:Line>{{ '{' }}</twig:Tabler:CodeBlock:Line>
<twig:Tabler:CodeBlock:Line highlight>{{ '    ' }}<span class="text-purple">use</span> MicroKernelTrait;</twig:Tabler:CodeBlock:Line>
<twig:Tabler:CodeBlock:Line>{{ '}' }}</twig:Tabler:CodeBlock:Line>
    </twig:Tabler:CodeBlock:Code>
</twig:Tabler:CodeBlock>
```

## Props

| Prop        | Type    | Default | Description                                                                                                      |
| ----------- | ------- | ------- | ---------------------------------------------------------------------------------------------------------------- |
| `code`      | string? | `null`  | The code, escaped                                                                                                |
| `title`     | string? | `null`  | Title or file name in the header, rendered with `CodeBlock:Title`                                                |
| `language`  | string? | `null`  | Language label in the header, rendered with `CodeBlock:Lang`                                                     |
| `copy`      | bool    | `true`  | Adds the copy button (`CodeBlock:Copy`)                                                                          |
| `copyLabel` | string? | `null`  | The accessible name of the copy button; the [translated](https://tabler-ux-components.silarhi.dev/getting-started/translation/) "Copy code" when not set |
| `numbered`  | bool    | `false` | Shows a number before every line (`code-block-numbered`)                                                         |
| `highlight` | int[]   | `[]`    | Numbers of the lines to highlight, from 1 (`code-line-highlight`)                                                |
| `scroll`    | bool    | `false` | Limits the height and scrolls vertically (`code-block-scroll`)                                                   |
| `id`        | string? | `null`  | The `id` of the `<pre>`, the target of the copy button; generated when unset                                     |

Other attributes go to the root `<div class="code-block">`.

### CodeBlock:Code

| Prop        | Type    | Default | Description                                     |
| ----------- | ------- | ------- | ----------------------------------------------- |
| `code`      | string? | `null`  | The code, escaped; the tag content replaces it  |
| `lines`     | bool    | `false` | Wraps every line of `code` in a `.code-line`    |
| `highlight` | int[]   | `[]`    | Numbers of the lines to highlight, with `lines` |

### CodeBlock:Copy

| Prop     | Type    | Default | Description                                                                                                  |
| -------- | ------- | ------- | ------------------------------------------------------------------------------------------------------------ |
| `target` | string? | `null`  | Selector of the element to copy, e.g. `#id` of the `<pre>`                                                   |
| `text`   | string? | `null`  | A literal string to copy, which wins over `target`                                                           |
| `label`  | string? | `null`  | The accessible name (`aria-label`); the [translated](https://tabler-ux-components.silarhi.dev/getting-started/translation/) "Copy code" when not set |

## Sub-components

| Component          | Renders                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------ |
| `CodeBlock:Header` | `<div class="code-block-header">`                                                          |
| `CodeBlock:Title`  | `<span class="code-block-title">`, cut with an ellipsis                                    |
| `CodeBlock:Lang`   | `<span class="code-block-lang">`                                                           |
| `CodeBlock:Copy`   | `<button class="code-block-copy" data-bs-toggle="clipboard">` with a copy and a check icon |
| `CodeBlock:Code`   | `<pre><code>`                                                                              |
| `CodeBlock:Line`   | `<span class="code-line">`; `highlight` adds `code-line-highlight`                         |

## Blocks

| Block      | Default                                                                                        |
| ---------- | ---------------------------------------------------------------------------------------------- |
| `title`    | `CodeBlock:Title` with the `title` prop, when set                                              |
| `language` | `CodeBlock:Lang` with the `language` prop, when set                                            |
| `copy`     | `CodeBlock:Copy` targeting the `<pre>`, when `copy`; in the header when there is one           |
| `header`   | `CodeBlock:Header` with `title`, `language` and `copy`, when the title or the language renders |
| `code`     | `CodeBlock:Code` with the `code` prop                                                          |
| `content`  | `header`, the copy button and `code`: replace it to compose                                    |
