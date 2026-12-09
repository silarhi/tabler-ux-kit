# Banner

*Added in 0.15*

A one-line strip for a message that concerns the whole site: an announcement, a trial that ends soon, a planned
maintenance (`.banner`). Links inside take the banner color and an underline. Requires Tabler 1.8+.

```twig {"preview":true}
<twig:Tabler:Banner variant="primary" icon="speakerphone" message="Tabler 1.8 is out with new components." link="See what's new" href="/changelog" dismissible />
```

For a message with a title, a list or several actions, use an [Alert](https://tabler-ux-components.silarhi.dev/components/feedback/alert/); for a message
that appears after the page loads, a [Toast](https://tabler-ux-components.silarhi.dev/components/feedback/toast/).

## Installation

::: installation

## Placement

Put the banner first in `.page`: it sits above the navbar, and next to the sidebar in vertical layouts. Give that
site-wide banner a `label`: it becomes a landmark (`role="region"`) that screen reader users can find and skip.

```twig {"preview":true}
{# templates/base.html.twig #}
<div class="page">
    <twig:Tabler:Banner variant="primary" message="We have a new pricing page." link="Take a look" dismissible label="Announcement" />
    <header class="navbar navbar-expand-md d-print-none">
        <div class="container-xl">
            <span class="navbar-brand">Acme</span>
        </div>
    </header>
</div>
```

## Variants

The default banner is dark. `variant` takes a theme color (`primary`, `success`, `danger`…) or a Tabler color (`blue`,
`teal`, `orange`…):

```twig {"preview":true}
{# templates/base.html.twig #}
<div class="d-flex flex-column gap-2">
    <twig:Tabler:Banner message="Scheduled maintenance on Sunday, 2:00 to 4:00 UTC." />
    <twig:Tabler:Banner variant="primary" message="We have a new pricing page." link="Take a look" />
    <twig:Tabler:Banner variant="success" message="Your account is verified." link="Go to the dashboard" />
    <twig:Tabler:Banner variant="danger" message="Your last payment failed." link="Update the card" />
</div>
```

## Light and start-aligned

`light` tints the background instead of filling it. `start` aligns the text to the start edge instead of the center:

```twig {"preview":true}
{# templates/base.html.twig #}
<div class="d-flex flex-column gap-2">
    <twig:Tabler:Banner variant="primary" light message="We have a new pricing page." link="Take a look" />
    <twig:Tabler:Banner variant="warning" light message="Your trial ends in 3 days." link="Upgrade now" />
    <twig:Tabler:Banner variant="teal" light start icon="info-circle" message="Scheduled maintenance on Sunday, 2:00 to 4:00 UTC." />
</div>
```

## Close and remember

`dismissible` adds a close button: `tabler.js` removes the banner on a click. With a `rememberId`, the id is saved in
`localStorage` and the banner stays closed on the next visit: use lowercase letters, digits and hyphens, up to 32
characters, and give each new message a new id. `tabler-theme.js` hides the closed banners before the page renders;
without it, `tabler.js` removes them once it loads.

```twig {"preview":true}
<twig:Tabler:Banner variant="warning" light message="Your trial ends in 3 days." link="Upgrade now" href="/billing" dismissible rememberId="trial-ending" label="Announcement" />
```

## Composed

The tag content replaces the message, the link and the button: write rich text, with `Banner:Link` and
`Banner:Dismiss` where you want them. An icon is any element with the `icon` class:

```twig {"preview":true}
{# templates/base.html.twig #}
<twig:Tabler:Banner variant="danger" label="Billing">
    <twig:Tabler:Icon name="alert-triangle" class="icon" />
    Your last payment <strong>failed</strong>. <twig:Tabler:Banner:Link href="/billing">Update the card</twig:Tabler:Banner:Link>
    <twig:Tabler:Banner:Dismiss aria-label="Hide the billing notice" />
</twig:Tabler:Banner>
```

## Props

| Prop          | Type    | Default | Description                                                                  |
| ------------- | ------- | ------- | ---------------------------------------------------------------------------- |
| `variant`     | string? | `null`  | A theme or Tabler color (`banner-{variant}`); unset, a dark banner           |
| `light`       | bool    | `false` | Tinted background in the variant color (`banner-lt`)                         |
| `start`       | bool    | `false` | Aligns the text to the start edge (`banner-start`)                           |
| `icon`        | string? | `null`  | Tabler icon or UX Icons name before the message, rendered with `Tabler:Icon` |
| `message`     | string? | `null`  | The text                                                                     |
| `link`        | string? | `null`  | Text of a link after the message, rendered with `Banner:Link`                |
| `href`        | string? | `null`  | Target of that link; defaults to `#`                                         |
| `dismissible` | bool    | `false` | Adds a close button (`Banner:Dismiss`)                                       |
| `rememberId`  | string? | `null`  | Id saved when the banner is closed, so it stays closed (`data-bs-banner-id`) |
| `label`       | string? | `null`  | Accessible name of the banner as a landmark (`role="region"`, `aria-label`)  |

Other attributes go to the root `<div class="banner">`.

## Sub-components

| Component        | Renders                                                                                                                                           |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Banner:Link`    | `<a>`: Tabler styles every link of a banner; `href` defaults to `#`                                                                               |
| `Banner:Dismiss` | The close button, `<button class="btn-close" data-bs-dismiss="banner" aria-label="Close">`, the label [translated](https://tabler-ux-components.silarhi.dev/getting-started/translation/) |

## Blocks

| Block     | Default                                                        |
| --------- | -------------------------------------------------------------- |
| `icon`    | A `Tabler:Icon` named `icon`, when set                         |
| `message` | The `message` prop                                             |
| `link`    | `Banner:Link` with `link` and `href`, when `link` is set       |
| `dismiss` | `Banner:Dismiss`, when `dismissible`                           |
| `content` | `icon`, `message`, `link` and `dismiss`: replace it to compose |
