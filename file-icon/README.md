# FileIcon

*Added in 0.15*

A sheet of paper with the file format on a colored label (`.file-icon`), drawn in CSS from the `type`. Requires
Tabler 1.8+.

```twig {"preview":true}
<twig:Tabler:FileIcon type="pdf" label="PDF file" />
```

## Installation

::: installation

## Formats

Common formats get their color on their own; any other format gets a gray label. The label fits up to four
characters: use the short form of a longer format.

| Color  | Formats                                    |
| ------ | ------------------------------------------ |
| Red    | `pdf`                                      |
| Blue   | `doc`, `docx`, `txt`, `rtf`                |
| Green  | `xls`, `xlsx`, `csv`                       |
| Orange | `ppt`, `pptx`                              |
| Yellow | `zip`, `rar`, `7z`                         |
| Purple | `jpg`, `jpeg`, `png`, `gif`, `svg`, `webp` |
| Pink   | `mp3`, `wav`, `mp4`, `mov`                 |

```twig {"preview":true}
{# templates/document/index.html.twig #}
<div class="d-flex flex-wrap gap-3">
    {% for type in ['pdf', 'doc', 'xls', 'ppt', 'zip', 'png', 'mp4', 'json'] %}
        <twig:Tabler:FileIcon type="{{ type }}" label="{{ type|upper }} file" />
    {% endfor %}
</div>
```

## Variants

`variant` picks the label color, also over the color of a known format: a theme color (`primary`, `danger`…) or a
Tabler color (`azure`, `teal`, `indigo`…).

```twig {"preview":true}
{# templates/document/index.html.twig #}
<div class="d-flex flex-wrap gap-3">
    <twig:Tabler:FileIcon type="md" variant="azure" label="Markdown file" />
    <twig:Tabler:FileIcon type="json" variant="teal" label="JSON file" />
    <twig:Tabler:FileIcon type="fig" variant="indigo" label="Figma file" />
    <twig:Tabler:FileIcon type="pdf" variant="primary" label="PDF file" />
</div>
```

## Sizes

`size` is `sm` or `lg`; set `--tblr-file-icon-size` for any other size, the sheet and the label scale with it. Without
`type`, the sheet is blank.

```twig {"preview":true}
{# templates/document/index.html.twig #}
<div class="d-flex align-items-end gap-3">
    <twig:Tabler:FileIcon type="pdf" size="sm" label="PDF file" />
    <twig:Tabler:FileIcon type="pdf" label="PDF file" />
    <twig:Tabler:FileIcon type="pdf" size="lg" label="PDF file" />
    <twig:Tabler:FileIcon type="pdf" style="--tblr-file-icon-size: 4rem" label="PDF file" />
    <twig:Tabler:FileIcon label="File" />
</div>
```

## Next to a file name

With a `label`, the icon is an image named by it (`role="img"`, `aria-label`). Without, it is decoration, hidden from
assistive technology (`aria-hidden="true"`): next to the file name, which already says the format.

```twig {"preview":true}
{# templates/document/index.html.twig #}
<div class="d-flex align-items-center gap-3">
    <twig:Tabler:FileIcon type="pdf" />
    <div>
        <div class="fw-medium">Invoice 2026-11.pdf</div>
        <div class="text-secondary">320 KB</div>
    </div>
</div>
```

## Props

| Prop      | Type    | Default | Description                                                                         |
| --------- | ------- | ------- | ----------------------------------------------------------------------------------- |
| `type`    | string? | `null`  | The format shown on the label (`data-type`), up to four characters; unset, blank    |
| `variant` | string? | `null`  | A theme or Tabler color for the label (`file-icon-{variant}`)                       |
| `size`    | string? | `null`  | `sm` `lg` (`file-icon-sm`, `file-icon-lg`)                                          |
| `label`   | string? | `null`  | The accessible name, e.g. "PDF file"; unset, the icon is hidden from assistive tech |

Other attributes go to the `<span class="file-icon">`.
