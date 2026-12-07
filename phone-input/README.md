# PhoneInput

*Added in 0.15*

A telephone field with a country picker in front of it. `tabler.js` (`data-bs-toggle="phone-input"`) builds the picker,
a [Combobox](https://tabler-ux-components.silarhi.dev/components/forms/combobox/) with search and a flag next to every country, around the
`<input type="tel">`. It formats the number the way people write it in the chosen country, and a pasted number that
starts with `+` or `00` selects its country. Requires Tabler 1.8+, and Tabler's `tabler-flags.css` for the flags.

```twig {"preview":true}
{# templates/account/edit.html.twig #}
<label class="form-label" for="phone">Phone number</label>
<twig:Tabler:PhoneInput id="phone" name="phone" country="fr" placeholder="6 12 34 56 78" />
```

Country names come from the browser, in the language of the page (`<html lang>`). `country` is the country selected
first; `tabler.js` defaults to `us`. With Symfony Form, the [form theme](https://tabler-ux-components.silarhi.dev/getting-started/form-theme/#phone-inputs)'s
`phone_input` option turns a `TelType` into a phone input that submits the international number.

## Installation

::: installation

## Countries

`preferredCountries` lists some countries first, `onlyCountries` limits the picker to them: both take a list or a
comma-separated string of two-letter codes.

```twig {"preview":true}
{# templates/account/edit.html.twig #}
<div class="mb-3">
    <label class="form-label" for="phone-preferred">Preferred countries</label>
    <twig:Tabler:PhoneInput id="phone-preferred" country="de" preferredCountries="{{ ['de', 'at', 'ch', 'pl'] }}" />
</div>
<div>
    <label class="form-label" for="phone-only">Only some countries</label>
    <twig:Tabler:PhoneInput id="phone-only" country="fr" onlyCountries="{{ ['fr', 'be', 'ch', 'lu', 'mc'] }}" />
</div>
```

## Full number in a form

The input holds the national number only. `hiddenInput` adds a hidden field with that name, which `tabler.js` keeps
filled with the international number (`+48600100200`): submit that one, and check it on the server. Here the pasted
`+44` number selects the United Kingdom:

```twig {"preview":true}
{# templates/account/edit.html.twig #}
<label class="form-label" for="phone-national">Phone number</label>
<twig:Tabler:PhoneInput id="phone-national" country="pl" value="+44 7911 123456" hiddenInput="phone" autocomplete="tel-national" />
```

`format="{{ false }}"` keeps what the user types (digits, spaces, dashes, dots and brackets only), and
`autoDetect="{{ false }}"` stops a `+` number from changing the country.

## Sizes

The picker follows the size of the input.

```twig {"preview":true}
{# templates/account/edit.html.twig #}
<div class="d-flex flex-column gap-3">
    <twig:Tabler:PhoneInput country="us" size="sm" aria-label="Small" />
    <twig:Tabler:PhoneInput country="us" aria-label="Default" />
    <twig:Tabler:PhoneInput country="us" size="lg" aria-label="Large" />
</div>
```

## Validation and disabled

A validation class goes on the input, and the feedback shows below the whole field. `disabled` disables the picker too.

```twig {"preview":true}
{# templates/account/edit.html.twig #}
<div class="mb-3">
    <label class="form-label" for="phone-invalid">Phone number</label>
    <twig:Tabler:PhoneInput id="phone-invalid" country="pl" value="12" class="is-invalid" />
    <div class="invalid-feedback">Enter a full phone number.</div>
</div>
<div>
    <label class="form-label" for="phone-disabled">Disabled</label>
    <twig:Tabler:PhoneInput id="phone-disabled" country="pl" value="600 100 200" disabled />
</div>
```

## Props

| Prop                 | Type              | Default | Description                                                                   |
| -------------------- | ----------------- | ------- | ----------------------------------------------------------------------------- |
| `name`               | string?           | `null`  | The `name` of the input, which holds the national number                      |
| `id`                 | string?           | `null`  | The `id` of the input, for a `<label for>`                                    |
| `value`              | string?           | `null`  | The initial number; a dial code at the start selects the country              |
| `placeholder`        | string?           | `null`  | The placeholder of the input                                                  |
| `country`            | string?           | `null`  | Two-letter code of the country selected first (`data-bs-country`)             |
| `preferredCountries` | string[]\|string? | `null`  | Codes listed first (`data-bs-preferred-countries`)                            |
| `onlyCountries`      | string[]\|string? | `null`  | Limits the picker to these codes (`data-bs-only-countries`)                   |
| `hiddenInput`        | string?           | `null`  | Name of a hidden input with the international number (`data-bs-hidden-input`) |
| `format`             | bool              | `true`  | Formats the number as the user types                                          |
| `autoDetect`         | bool              | `true`  | Selects the country of a number starting with `+` or `00`                     |
| `size`               | string?           | `null`  | `sm` `lg` (`form-control-sm`, `form-control-lg`)                              |
| `disabled`           | bool              | `false` | Disables the input and the picker                                             |
| `countryLabel`       | string?           | `null`  | The accessible name of the picker; `tabler.js` says "Country"                 |
| `searchPlaceholder`  | string?           | `null`  | The placeholder of the search field of the picker                             |
| `container`          | string?           | `null`  | Where `tabler.js` appends the menu, e.g. `body` (`data-bs-container`)         |

Other attributes (`required`, `autocomplete="tel-national"`, `form`…) go to the `<input>`.
