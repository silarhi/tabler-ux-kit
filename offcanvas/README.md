# Offcanvas

A Bootstrap offcanvas, opened by a trigger with `data-bs-toggle="offcanvas"` and `data-bs-target="#<id>"`. It needs
`tabler.js`.

```twig {"preview":true}
{# templates/deployment/index.html.twig #}
<twig:Tabler:Button variant="primary" data-bs-toggle="offcanvas" data-bs-target="#deployment-log">Show log</twig:Tabler:Button>

<twig:Tabler:Offcanvas id="deployment-log" placement="end" title="Deployment #318" text="Build finished in 2 min 14 s. Release v2.4.0 is live." />
```

## Installation

::: installation

## Composed

The sub-components take over for a form or custom actions. `Offcanvas:Header` takes a `title` and renders the close
button unless `dismissible` is `false`, like the offcanvas itself:

```twig {"preview":true}
{# templates/user/index.html.twig #}
<twig:Tabler:Button variant="default" data-bs-toggle="offcanvas" data-bs-target="#user-filters">
    <twig:Tabler:Icon name="filter" class="icon" /> Filters
</twig:Tabler:Button>

<twig:Tabler:Offcanvas id="user-filters" placement="end">
    <twig:Tabler:Offcanvas:Header title="Filter users" />
    <twig:Tabler:Offcanvas:Body>
        <label class="form-check">
            <input type="checkbox" class="form-check-input" checked>
            <span class="form-check-label">Active</span>
        </label>
        <label class="form-check">
            <input type="checkbox" class="form-check-input">
            <span class="form-check-label">Invited</span>
        </label>
        <label class="form-check">
            <input type="checkbox" class="form-check-input">
            <span class="form-check-label">Suspended</span>
        </label>
    </twig:Tabler:Offcanvas:Body>
    <twig:Tabler:Offcanvas:Footer>
        <twig:Tabler:Button variant="primary" block="{{ true }}" data-bs-dismiss="offcanvas">Apply filters</twig:Tabler:Button>
    </twig:Tabler:Offcanvas:Footer>
</twig:Tabler:Offcanvas>
```

## Placements

`placement` sets the edge the panel slides in from. `start` and `end` follow the text direction.

```twig {"preview":true}
{# templates/dashboard/index.html.twig #}
<div class="btn-list">
    {% for placement in ['start', 'end', 'top', 'bottom'] %}
        <twig:Tabler:Button variant="default" data-bs-toggle="offcanvas" data-bs-target="#offcanvas-{{ placement }}">{{ placement|capitalize }}</twig:Tabler:Button>
    {% endfor %}
</div>

{% for placement in ['start', 'end', 'top', 'bottom'] %}
    <twig:Tabler:Offcanvas id="offcanvas-{{ placement }}" placement="{{ placement }}" title="Placement: {{ placement }}" text="This panel slides in from the {{ placement }} edge." />
{% endfor %}
```

## Narrow and floating

`narrow` limits the panel to 20rem. `floating` (Tabler 1.6+) detaches it from the edges of the viewport, with rounded
corners:

```twig {"preview":true}
{# templates/base.html.twig #}
<twig:Tabler:Button variant="default" data-bs-toggle="offcanvas" data-bs-target="#notifications">
    <twig:Tabler:Icon name="bell" class="icon" /> Notifications
</twig:Tabler:Button>

<twig:Tabler:Offcanvas id="notifications" placement="end" narrow="{{ true }}" floating="{{ true }}" title="Notifications" text="Invoice #1042 was paid." footer="2 unread notifications" />
```

By default, the page cannot scroll while the panel is open: `scrollable` allows it (`data-bs-scroll="true"`).

## Blocks

`title`, `text` and `footer` are plain strings. For richer content, such as buttons in the footer, override the
matching block: `header`, `body` or `footer`. The other blocks keep rendering from their props. See
[Composition](https://tabler-ux-components.silarhi.dev/getting-started/composition/) for how blocks work.

```twig {"preview":true}
{# templates/invoice/index.html.twig #}
<twig:Tabler:Button variant="default" data-bs-toggle="offcanvas" data-bs-target="#invoice-1042">Invoice #1042</twig:Tabler:Button>

<twig:Tabler:Offcanvas id="invoice-1042" placement="end" title="Invoice #1042" text="1,250.00 EUR, due on November 12.">
    <twig:block name="footer">
        <twig:Tabler:Offcanvas:Footer class="d-flex gap-2">
            <twig:Tabler:Button variant="default" data-bs-dismiss="offcanvas">Close</twig:Tabler:Button>
            <twig:Tabler:Button variant="primary" class="ms-auto">Send reminder</twig:Tabler:Button>
        </twig:Tabler:Offcanvas:Footer>
    </twig:block>
</twig:Tabler:Offcanvas>
```

## Heading level

*Added in 0.18*

The title is an `<h5>`, as in Bootstrap. Set `titleTag` to another level, `h1` to `h6`, to fit the outline of the page, or to `div`
when the title is not a heading; the `offcanvas-title` class keeps the look. Composed, give the element to `Offcanvas:Title` with `tag`.

## Props

| Prop          | Type    | Default   | Description                                                                                                                        |
| ------------- | ------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `id`          | string? | `null`    | DOM id targeted by triggers (`data-bs-target="#id"`)                                                                               |
| `placement`   | string  | `'start'` | `start` `end` `top` `bottom`                                                                                                       |
| `title`       | string? | `null`    | Rendered with `Offcanvas:Header` and `Offcanvas:Title`                                                                             |
| `titleTag`    | string? | `null`    | *Added in 0.18* `h1` to `h6` or `div`: the element of the title, the `tag` of `Offcanvas:Title` when set (`h5` otherwise) |
| `text`        | string? | `null`    | Rendered with `Offcanvas:Body`                                                                                                     |
| `footer`      | string? | `null`    | Rendered with `Offcanvas:Footer`                                                                                                   |
| `dismissible` | bool    | `true`    | Close button in the header rendered from `title` (`Offcanvas:Close`)                                                               |
| `scrollable`  | bool    | `false`   | The page keeps scrolling while the panel is open (`data-bs-scroll`)                                                                |
| `narrow`      | bool    | `false`   | 20rem wide panel (`offcanvas-narrow`)                                                                                              |
| `floating`    | bool    | `false`   | Gap between the panel and the viewport edges (`offcanvas-floating`)                                                                |

Other attributes go to the root `<div class="offcanvas" tabindex="-1">`. To hide the close button, pass
`dismissible="{{ false }}"` (see [boolean props](https://tabler-ux-components.silarhi.dev/getting-started/composition/#boolean-props)).

## Sub-components

| Component          | Renders                                                                                                                            |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| `Offcanvas:Header` | `<div class="offcanvas-header">`: holds the title and the close button                                                             |
| `Offcanvas:Title`  | `<h5 class="offcanvas-title">`, or the `tag` element (*Added in 0.18*)                                                    |
| `Offcanvas:Close`  | `<button class="btn-close" data-bs-dismiss="offcanvas" aria-label="Close">`, the label [translated](https://tabler-ux-components.silarhi.dev/getting-started/translation/) |
| `Offcanvas:Body`   | `<div class="offcanvas-body">`                                                                                                     |
| `Offcanvas:Footer` | `<div class="offcanvas-footer">`: usually the actions                                                                              |

`Offcanvas:Header`:

| Prop          | Type    | Default | Description                                                                                                                        |
| ------------- | ------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `title`       | string? | `null`  | Rendered with `Offcanvas:Title`                                                                                                    |
| `titleTag`    | string? | `null`  | *Added in 0.18* `h1` to `h6` or `div`: the element of the title, the `tag` of `Offcanvas:Title` when set (`h5` otherwise) |
| `dismissible` | bool    | `true`  | Adds a close button (`Offcanvas:Close`)                                                                                            |

## Blocks

| Block     | Default                                                                          |
| --------- | -------------------------------------------------------------------------------- |
| `header`  | `Offcanvas:Header` with the `title` and `dismissible` props, when `title` is set |
| `body`    | `Offcanvas:Body` with the `text` prop, when set                                  |
| `footer`  | `Offcanvas:Footer` with the `footer` prop, when set                              |
| `content` | `header`, `body` and `footer`: replace it to compose freely                      |

`Offcanvas:Header`:

| Block     | Default                                           |
| --------- | ------------------------------------------------- |
| `title`   | `Offcanvas:Title` with the `title` prop, when set |
| `close`   | `Offcanvas:Close`, when `dismissible`             |
| `content` | `title` and `close`: its children replace it      |
