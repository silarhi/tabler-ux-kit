# PageHeader

The title block at the top of a page, with a pretitle above the title and buttons on the end side.

```twig {"preview":true}
<twig:Tabler:PageHeader pretitle="Overview" title="Dashboard" />
```

## Installation

::: installation

## Actions

Fill the `actions` block with `PageHeader:Actions`: it lays the buttons out in a `btn-list` on the end side, and the
title keeps coming from the props.

```twig {"preview":true}
{# templates/invoice/index.html.twig #}
<twig:Tabler:PageHeader pretitle="Billing" title="Invoices">
    <twig:block name="actions">
        <twig:Tabler:PageHeader:Actions>
            <twig:Tabler:Button appearance="outline" variant="secondary">Export</twig:Tabler:Button>
            <twig:Tabler:Button variant="primary"><twig:Tabler:Icon name="plus" class="icon" /> New invoice</twig:Tabler:Button>
        </twig:Tabler:PageHeader:Actions>
    </twig:block>
</twig:Tabler:PageHeader>
```

## Heading level

*Added in 0.17*

The title is an `<h2>` by default. When it is the top-level heading of the page, the single `<h1>` that assistive
technologies jump to, set `titleTag="h1"`; any level from `h1` to `h6` works, and the `page-title` class keeps the same
look. Composed, give the level to `PageHeader:Title` with `tag`:

```twig
{# templates/invoice/index.html.twig #}
<twig:Tabler:PageHeader pretitle="Billing" title="Invoices" titleTag="h1" />

<twig:Tabler:PageHeader:Title tag="h1">Invoices</twig:Tabler:PageHeader:Title>
```

## Container

*Added in 0.18*

Inside [`Page`](https://tabler-ux-components.silarhi.dev/components/layout/page/), the header sits in the page container. In a layout of your own whose
header spans the whole width, `container` wraps the content of the header in a `container-*` (`xl`, `fluid`…), so
the title lines up with the page body:

```twig
{# templates/base.html.twig #}
<twig:Tabler:PageHeader title="Invoices" titleTag="h1" container="xl" />
<main class="page-body">
    <div class="container-xl">…</div>
</main>
```

## Composed

Direct children replace the `content` block, which holds the whole grid row: the `pretitle` and `title` props are no
longer rendered. Rebuild the `.row` yourself, here to add an avatar next to the title.

```twig {"preview":true}
{# templates/user/show.html.twig #}
<twig:Tabler:PageHeader>
    <div class="row g-3 align-items-center">
        <div class="col-auto">
            <twig:Tabler:Avatar image="/examples/avatar-2.jpg" size="lg" />
        </div>
        <div class="col">
            <twig:Tabler:PageHeader:Pretitle>Users</twig:Tabler:PageHeader:Pretitle>
            <twig:Tabler:PageHeader:Title>Jane Doe</twig:Tabler:PageHeader:Title>
            <div class="text-secondary mt-1">Administrator · joined March 2024</div>
        </div>
        <twig:Tabler:PageHeader:Actions>
            <twig:Tabler:Button appearance="outline" variant="danger">Suspend</twig:Tabler:Button>
        </twig:Tabler:PageHeader:Actions>
    </div>
</twig:Tabler:PageHeader>
```

## Props

| Prop        | Type    | Default | Description                                                                                                                          |
| ----------- | ------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `pretitle`  | string? | `null`  | Rendered with `PageHeader:Pretitle`                                                                                                  |
| `title`     | string? | `null`  | Rendered with `PageHeader:Title`                                                                                                     |
| `titleTag`  | string? | `null`  | *Added in 0.17* `h1` to `h6`: the heading element of the title, the `tag` of `PageHeader:Title` when set (`h2` otherwise)   |
| `container` | string? | `null`  | *Added in 0.18* `sm` `md` `lg` `xl` `xxl` `fluid` `narrow` `tight` `slim`: the suffix of a `container-*` around the content |

Other attributes go to the root `<div class="page-header d-print-none">`.

## Sub-components

| Component             | Renders                                                            |
| --------------------- | ------------------------------------------------------------------ |
| `PageHeader:Pretitle` | `<div class="page-pretitle">`                                      |
| `PageHeader:Title`    | `<h2 class="page-title">`, or the heading of its `tag`             |
| `PageHeader:Actions`  | `<div class="col-auto ms-auto">` around a `<div class="btn-list">` |

`PageHeader:Title`:

| Prop  | Type   | Default | Description                                                                                                   |
| ----- | ------ | ------- | ------------------------------------------------------------------------------------------------------------- |
| `tag` | string | `'h2'`  | *Added in 0.17* `h1` to `h6`: the heading element, `h1` when it is the top-level heading of the page |

## Blocks

| Block      | Default                                                          |
| ---------- | ---------------------------------------------------------------- |
| `pretitle` | `PageHeader:Pretitle` with the `pretitle` prop, when set         |
| `title`    | `PageHeader:Title` with the `title` prop, when set               |
| `actions`  | Nothing: put a `PageHeader:Actions` in it                        |
| `content`  | A `.row`: a `.col` around `pretitle` and `title`, then `actions` |
