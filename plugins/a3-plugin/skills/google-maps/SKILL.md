---
name: google-maps
description: Google Maps Platform in A3 — @googlemaps/js-api-loader 2.0 functional API (setOptions + importLibrary('places')) powering the placeAutocomplete modifier (PlaceAutocompleteElement → address fields), plus the Address Validation REST call in address-validator. No rendered maps, markers, polygons, or geocoding; county-map is inline SVG
version: 0.2.0
---

# Google Maps Platform — A3 Reference

A3 uses Google Maps Platform for two things, both address-related. Nothing in A3 renders a
`google.maps.Map`, markers, polygons, or calls the Geocoding library.

| Feature | File | API |
|---------|------|-----|
| Address autocomplete | `app/modifiers/place-autocomplete.ts` | Maps JS API `places` library via `@googlemaps/js-api-loader` |
| Address validation | `app/components/address-validator.gts` | Address Validation REST API (`fetch`) |

Both use the Firebase web API key, `config['ember-cloud-firestore-adapter'].firebaseConfig.apiKey`.
There is no separate Maps key in config. Read it from config; never paste the value.

Installed: `@googlemaps/js-api-loader` 2.0.2, `@types/google.maps` 3.x.

## Loader API (js-api-loader 2.0)

2.0 exports `setOptions`, `importLibrary`, and a `Loader` class that is a **deprecated stub**:
`new Loader(...)`, `loader.load()`, and `loader.importLibrary()` from 1.x don't work. Use the
functional API:

```ts
import { importLibrary, setOptions } from '@googlemaps/js-api-loader';

setOptions({ key: apiKey });          // once, before the first importLibrary
await importLibrary('places');        // first call actually loads the script
```

`setOptions` takes `{ key, v, language, region, libraries, authReferrerPolicy, mapIds,
channel, solutionChannel }`. `importLibrary` accepts `'core' | 'maps' | 'places' | 'geocoding'
| 'marker' | 'routes' | …` and resolves to that library object.

## `placeAutocomplete` modifier

Function-based `ember-modifier` with one positional arg, the address-shaped model to fill:

```ts
interface PlaceAutocompleteSignature {
  Element: HTMLDivElement;
  Args: { Positional: [AddressModel] };
}
```

What it does (`app/modifiers/place-autocomplete.ts`):

1. Calls `setOptions({ key: apiKey })` once per page (module-level `isGoogleMapsInitialized` flag).
2. `await importLibrary('places')`, then appends `new google.maps.places.PlaceAutocompleteElement({})`
   (the `<gmp-place-autocomplete>` web component) to the host element.
3. On `gmp-select`, calls `placePrediction.toPlace()`, `place.fetchFields({ fields: ['addressComponents'] })`,
   and maps components onto the model: `street_number` + `route` → `address1`, `locality` → `city`,
   `administrative_area_level_1` → `state` (short text), `postal_code` (+ `postal_code_suffix`) → `zip`,
   `administrative_area_level_2` → `county`.
4. Calls `notifyPropertyChange(model, …)` for each field. Per the code comment, a plain
   assignment on the address map doesn't track, so the inputs would keep their old values.
5. Teardown removes the element.

The file starts with `/// <reference types="google.maps" />` for the `google.maps.*` types, and
the `gmp-select` listener needs a `// @ts-expect-error place types are wrong` comment.

Usage (real):

```gts
// app/components/editors/address.gts
<div class="tw:mb-2!" {{placeAutocomplete @model}}></div>

// app/components/tma/purl-field.gts: render only a label, since the modifier
// appends its own input and a <FormInput> would add a second, empty box
<div id="addressLookup" class="tma-purl-form-place-autocomplete" data-test-address-lookup
  {{placeAutocomplete @client.address}}></div>
```

For a new address form, reuse `<EditorsAddress>` (`app/components/editors/address.gts`) or put
the modifier on an empty `<div>`. Don't write another loader.

## Address validation (`app/components/address-validator.gts`)

A Glimmer component (`Args: { address: AddressModel }`, used in `editors/address.gts` and
`tma/purl-form.gts`) that POSTs `{ address: { regionCode: 'US', addressLines: [addressToString(model)] } }`
to `https://addressvalidation.googleapis.com/v1:validateAddress?key=…`. It shows the formatted
address and lists missing components. An XState machine (`createMachine` from `xstate`)
drives the validating/error states. A failed request goes to `captureException` from
`@sentry/ember`.

## County map is not Google Maps

`app/components/county-map.gts` (used on `app/templates/authenticated/carriers/index.gts`) is an
inline SVG of US **state** paths with tooltips. Its args are `selected: string | undefined` and
`onChange: (code: string) => void`, and it works with two-letter state codes. It doesn't load
any Google library. Change it as plain SVG/Glimmer.

## Testing

The integration tests load the real Google scripts. There is no stub:

- `tests/integration/components/editors/address-test.gts` waits for `gmp-place-autocomplete`,
  then dispatches a `CustomEvent('gmp-select')` whose `placePrediction` is a hand-built mock
  (`toPlace() → { fetchFields, toJSON: () => ({ addressComponents: [...] }) }`) and asserts the
  model fields. Copy that pattern to test a new consumer of the modifier.
- `tests/integration/components/address-validator-test.gts` calls the live Address
  Validation API with a known address.
