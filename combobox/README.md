# Combobox

*Added in 0.15*

A field that looks like a select, but whose items are ordinary HTML: an icon, a description, a badge, a shortcut.
`tabler.js` (`data-bs-toggle="combobox"`) handles the menu, the selection, the search, the keyboard, and adds a hidden
input named `name`, so the value goes with the form. Requires Tabler 1.8+.

```twig {"preview":true}
{# templates/user/edit.html.twig #}
<label class="form-label" for="role">Role</label>
<twig:Tabler:Combobox id="role" name="role" placeholder="Choose a role…" items="{{ [
    {value: 'admin', label: 'Admin'},
    {value: 'editor', label: 'Editor', selected: true},
    {value: 'viewer', label: 'Viewer'},
] }}" />
```

`id` pairs the toggle with a `<label for>`; without a visible label, give it an accessible name with `label`.

## Installation

::: installation

## Descriptions, icons and check mark

An item takes a `description`, a leading `icon`, and `disabled`. `check` shows a check mark on the selected items:

```twig {"preview":true}
{# templates/team/invite.html.twig #}
<twig:Tabler:Combobox name="access" label="Access" placeholder="Select a role…" check items="{{ [
    {value: 'admin', label: 'Admin', description: 'Full access to all resources', icon: 'shield-lock'},
    {value: 'editor', label: 'Editor', description: 'Can edit and publish content', icon: 'pencil'},
    {value: 'viewer', label: 'Viewer', description: 'Read-only access', icon: 'eye'},
    {value: 'guest', label: 'Guest', description: 'No access yet', icon: 'user-question', disabled: true},
] }}" />
```

## Search

`search` adds a search field above the items, and a `noResults` message. `searchNormalize` ignores accents: "reunion"
finds "Réunion".

```twig {"preview":true}
{# templates/address/edit.html.twig #}
<twig:Tabler:Combobox name="country" label="Country" placeholder="Select a country…" search searchNormalize items="{{ [
    {value: 'au', label: 'Australia'},
    {value: 'ca', label: 'Canada'},
    {value: 'fr', label: 'France'},
    {value: 'de', label: 'Germany'},
    {value: 'jp', label: 'Japan'},
    {value: 'pl', label: 'Poland'},
    {value: 're', label: 'Réunion'},
    {value: 'gb', label: 'United Kingdom'},
    {value: 'us', label: 'United States'},
] }}" />
```

## Multiple

With `multiple`, items toggle on click and the menu stays open. The toggle lists the chosen labels, and the hidden
input holds a comma-separated list of the values.

```twig {"preview":true}
{# templates/profile/edit.html.twig #}
<twig:Tabler:Combobox name="skills" label="Skills" placeholder="Select skills…" multiple check items="{{ [
    {value: 'html', label: 'HTML', selected: true},
    {value: 'css', label: 'CSS', selected: true},
    {value: 'js', label: 'JavaScript', selected: true},
    {value: 'php', label: 'PHP'},
    {value: 'go', label: 'Go'},
    {value: 'rust', label: 'Rust'},
] }}" />
```

## Sizes and disabled

```twig {"preview":true}
{# templates/settings/preferences.html.twig #}
<div class="d-flex flex-column gap-3">
    <twig:Tabler:Combobox size="sm" label="Small" placeholder="Small…" items="{{ [{value: '1', label: 'Option one'}, {value: '2', label: 'Option two'}] }}" />
    <twig:Tabler:Combobox label="Default" placeholder="Default…" items="{{ [{value: '1', label: 'Option one'}, {value: '2', label: 'Option two'}] }}" />
    <twig:Tabler:Combobox size="lg" label="Large" placeholder="Large…" items="{{ [{value: '1', label: 'Option one'}, {value: '2', label: 'Option two'}] }}" />
    <twig:Tabler:Combobox disabled label="Disabled" placeholder="Cannot interact…" items="{{ [{value: '1', label: 'Option one'}] }}" />
</div>
```

## Composed

The tag content replaces the items: place `Combobox:Item`, `Combobox:Search` and `Combobox:NoResults` yourself,
with [Dropdown](https://tabler-ux-components.silarhi.dev/components/actions/dropdown/)'s `Dropdown:Header` and `Dropdown:Divider` for groups. An item's
content replaces its label: wrap the label in `.dropdown-item-label` and a marker in `Dropdown:Indicator`, and
`tabler.js` shows both in the toggle once the item is chosen, with a `Kbd` or a badge that is a direct child.

```twig {"preview":true}
{# templates/profile/edit.html.twig #}
<twig:Tabler:Combobox name="status" label="Status" placeholder="Set status…">
    <twig:Tabler:Dropdown:Header>Available</twig:Tabler:Dropdown:Header>
    {% for status in [{value: 'online', label: 'Online', color: 'green'}, {value: 'away', label: 'Away', color: 'yellow'}] %}
        <twig:Tabler:Combobox:Item value="{{ status.value }}">
            <twig:Tabler:Dropdown:Indicator><span class="badge bg-{{ status.color }}"></span></twig:Tabler:Dropdown:Indicator>
            <span class="dropdown-item-label">{{ status.label }}</span>
        </twig:Tabler:Combobox:Item>
    {% endfor %}
    <twig:Tabler:Dropdown:Divider />
    <twig:Tabler:Combobox:Item value="busy">
        <span class="dropdown-item-label">Do not disturb</span>
        <twig:Tabler:Kbd class="ms-auto">ctrl + D</twig:Tabler:Kbd>
    </twig:Tabler:Combobox:Item>
</twig:Tabler:Combobox>
```

## Native select

A `<select>` with `data-bs-toggle="combobox"` becomes a combobox too: `tabler.js` builds the toggle and the menu from
its options, adds a search field (`data-bs-search="false"` to remove it), and keeps the `<select>` in the page with its
value. A `multiple` select shows its picks as tags, and `data-custom-properties` on an `<option>` adds a flag or an
avatar. With Symfony Form, the [form theme](https://tabler-ux-components.silarhi.dev/getting-started/form-theme/#comboboxes)'s `combobox: true` option sets the
attribute on a `ChoiceType`.

```twig {"preview":true}
{# templates/product/new.html.twig #}
<label class="form-label" for="fruit">Fruit</label>
<select class="form-select" id="fruit" name="fruit" data-bs-toggle="combobox" data-placeholder="Pick a fruit">
    <optgroup label="Citrus">
        <option value="orange">Orange</option>
        <option value="lemon">Lemon</option>
    </optgroup>
    <optgroup label="Berries">
        <option value="strawberry">Strawberry</option>
        <option value="blueberry">Blueberry</option>
    </optgroup>
</select>
```

## Props

| Prop                | Type    | Default | Description                                                                                                                      |
| ------------------- | ------- | ------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `items`             | array   | `[]`    | `{value, label, description?, icon?, selected?, disabled?}`, each a `Combobox:Item`                                              |
| `name`              | string? | `null`  | Name of the hidden input `tabler.js` adds for the form (`data-bs-name`)                                                          |
| `id`                | string? | `null`  | The `id` of the toggle, for a `<label for>`                                                                                      |
| `label`             | string? | `null`  | The accessible name of the toggle (`aria-label`)                                                                                 |
| `placeholder`       | string? | `null`  | Text shown while nothing is selected (`data-bs-placeholder`)                                                                     |
| `multiple`          | bool    | `false` | Several items can be selected; the menu stays open (`data-bs-multiple`)                                                          |
| `check`             | bool    | `false` | Shows a check mark on the selected items (`dropdown-item-check`)                                                                 |
| `search`            | bool    | `false` | Adds a search field (`Combobox:Search`) and a `Combobox:NoResults` message                                                       |
| `searchPlaceholder` | string? | `null`  | The placeholder of the search field; the [translated](https://tabler-ux-components.silarhi.dev/getting-started/translation/) "Search…" when not set                      |
| `noResults`         | string? | `null`  | The message shown when the search finds nothing; the [translated](https://tabler-ux-components.silarhi.dev/getting-started/translation/) "No results found" when not set |
| `searchNormalize`   | bool    | `false` | Ignores accents when searching (`data-bs-search-normalize`)                                                                      |
| `size`              | string? | `null`  | `sm` `lg` (`form-select-sm`, `form-select-lg`)                                                                                   |
| `disabled`          | bool    | `false` | Disables the toggle                                                                                                              |
| `container`         | string? | `null`  | Where `tabler.js` appends the menu, e.g. `body` (`data-bs-container`)                                                            |

Other attributes go to the root `<div>`; override the `toggle` block with `Combobox:Toggle` to set any attribute of the
toggle (`class="is-invalid"`, `aria-describedby`…).

### Combobox:Item

| Prop          | Type    | Default | Description                                                                                                            |
| ------------- | ------- | ------- | ---------------------------------------------------------------------------------------------------------------------- |
| `value`       | string  |         | The value submitted when the item is selected (`data-bs-value`)                                                        |
| `label`       | string? | `null`  | The accessible name of the field (`aria-label`); the [translated](https://tabler-ux-components.silarhi.dev/getting-started/translation/) "Search" when not set |
| `description` | string? | `null`  | Secondary text under the label (`dropdown-item-description`)                                                           |
| `icon`        | string? | `null`  | Tabler icon before the label (`dropdown-item-indicator`)                                                               |
| `selected`    | bool    | `false` | Selected on load (`selected`, `aria-selected`)                                                                         |
| `disabled`    | bool    | `false` | Cannot be selected                                                                                                     |
| `check`       | bool    | `false` | Shows a check mark when selected                                                                                       |

### Combobox:Toggle

Takes the `name`, `id`, `label`, `placeholder`, `multiple`, `searchNormalize`, `size`, `disabled` and `container` props
of `Combobox`. Other attributes go to the `<button>`.

### Combobox:Search

| Prop          | Type    | Default    | Description                                                                                          |
| ------------- | ------- | ---------- | ---------------------------------------------------------------------------------------------------- |
| `placeholder` | string? | `null`     | The placeholder of the field; the [translated](https://tabler-ux-components.silarhi.dev/getting-started/translation/) "Search…" when not set |
| `label`       | string  | `'Search'` | The accessible name of the field (`aria-label`)                                                      |

## Sub-components

| Component            | Renders                                                                                     |
| -------------------- | ------------------------------------------------------------------------------------------- |
| `Combobox:Toggle`    | `<button class="form-select combobox-toggle" data-bs-toggle="combobox">`                    |
| `Combobox:Item`      | `<button class="dropdown-item" data-bs-value="…">`                                          |
| `Combobox:Search`    | `<div class="combobox-search">` with the search `<input>`; other attributes go to the input |
| `Combobox:NoResults` | `<div class="combobox-no-results d-none">`, shown by `tabler.js` when nothing matches       |

## Blocks

| Block       | Default                                                           |
| ----------- | ----------------------------------------------------------------- |
| `toggle`    | `Combobox:Toggle` with the field props                            |
| `search`    | `Combobox:Search` with `searchPlaceholder`, when `search`         |
| `items`     | A `Combobox:Item` per entry of `items`                            |
| `noResults` | `Combobox:NoResults` with `noResults`, when `search`              |
| `content`   | `search`, `items` and `noResults`: replace it to compose the menu |
