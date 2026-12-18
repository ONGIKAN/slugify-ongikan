# slugify

> Slugify a string

Useful for URLs, filenames, and IDs.

It handles most major languages, including [German (umlauts)](https://en.wikipedia.org/wiki/Germanic_umlaut), Vietnamese, Arabic, Russian, [and more](https://github.com/sindresorhus/transliterate#supported-languages).

## ONGIKAN variant

This repository is an **ONGIKAN variant fork** of the upstream [`sindresorhus/slugify`](https://github.com/sindresorhus/slugify) package.

### Upstream source

- Upstream repository: [sindresorhus/slugify](https://github.com/sindresorhus/slugify)
- Upstream version: `4.0.1`
- Upstream commit: [`99b35c2b0d6ccfad2b96ba9ce6997c6365b9a4b7`](https://github.com/sindresorhus/slugify/commit/99b35c2b0d6ccfad2b96ba9ce6997c6365b9a4b7)
- Upstream license: [MIT](https://github.com/sindresorhus/slugify/blob/main/license) — Copyright (c) Sindre Sorhus <sindresorhus@gmail.com> (https://sindresorhus.com)
- The upstream `LICENSE` file and copyright notice are retained in this repo's [`license`](./license) file.

### Changes relative to upstream

All changes are additive; upstream default behavior is unchanged unless the new options are enabled.

1. **New `preserveTrailingUnderscore` option** — preserve a trailing underscore, symmetric to the existing `preserveLeadingUnderscore`.
   - `index.js:87` (option default), `index.js:97` (preservation flag), `index.js:162`–`index.js:164` (re-append trailing `_`)
   - Type declaration: `index.d.ts:132` (`preserveTrailingUnderscore`)
2. **New `preserveLeadingDash` option** — preserve a leading dash, symmetric to the existing `preserveTrailingDash`.
   - `index.js:88` (option default), `index.js:98` (preservation flag), `index.js:158`–`index.js:160` (re-prepend leading `-`)
   - Type declaration: `index.d.ts:150` (`preserveLeadingDash`)
3. **New `slugifyMany(strings, options?)` export** — slugify an array of strings with a shared counter; duplicate inputs receive a numbered suffix (`foo`, `foo-2`, …), and slugs that reduce to an empty string are dropped.
   - `index.js:212`–`index.js:216`
   - Type declaration: `index.d.ts:343` (`slugifyMany` signature)
   - Tests: `test.js` (`trailing underscore`, `leading dash`, `slugifyMany` cases)

## Install

```sh
npm install @sindresorhus/slugify
```

## Usage

```js
import slugify from '@sindresorhus/slugify';

slugify('I ♥ Dogs');
//=> 'i-love-dogs'

slugify('  Déjà Vu!  ');
//=> 'deja-vu'

slugify('fooBar 123 $#%');
//=> 'foo-bar-123'

slugify('Conway’s Law');
//=> 'conways-law'

slugify('я люблю единорогов');
//=> 'ya-lyublyu-edinorogov'
```

## API

### slugify(string, options?)

#### string

Type: `string`

String to slugify.

#### options

Type: `object`

##### separator

Type: `string`\
Default: `'-'`

```js
import slugify from '@sindresorhus/slugify';

slugify('BAR and baz');
//=> 'bar-and-baz'

slugify('BAR and baz', {separator: '_'});
//=> 'bar_and_baz'

slugify('BAR and baz', {separator: ''});
//=> 'barandbaz'
```

##### lowercase

Type: `boolean`\
Default: `true`

Make the slug lowercase.

```js
import slugify from '@sindresorhus/slugify';

slugify('Déjà Vu!');
//=> 'deja-vu'

slugify('Déjà Vu!', {lowercase: false});
//=> 'Deja-Vu'
```

##### decamelize

Type: `boolean`\
Default: `true`

Convert camelcase to separate words. Internally it does `fooBar` → `foo bar`.

```js
import slugify from '@sindresorhus/slugify';

slugify('fooBar');
//=> 'foo-bar'

slugify('fooBar', {decamelize: false});
//=> 'foobar'
```

##### customReplacements

Type: `Array<string[]>`\
Default: `[
	['&', ' and '],
	['🦄', ' unicorn '],
	['♥', ' love ']
]`

Add your own custom replacements.

The replacements are run on the original string before decamelization and transliteration.

This only overrides a default replacement if you set an item with the same key, like `&`.

```js
import slugify from '@sindresorhus/slugify';

slugify('Foo@unicorn', {
	customReplacements: [
		['@', 'at']
	]
});
//=> 'fooatunicorn'
```

Add a leading and trailing space to the replacement to have it separated by dashes:

```js
import slugify from '@sindresorhus/slugify';

slugify('foo@unicorn', {
	customReplacements: [
		['@', ' at ']
	]
});
//=> 'foo-at-unicorn'
```

Another example:

```js
import slugify from '@sindresorhus/slugify';

slugify('I love 🐶', {
	customReplacements: [
		['🐶', 'dogs']
	]
});
//=> 'i-love-dogs'
```

##### preserveLeadingUnderscore

Type: `boolean`\
Default: `false`

If your string starts with an underscore, it will be preserved in the slugified string.

Sometimes leading underscores are intentional, for example, filenames representing hidden paths on a website.

```js
import slugify from '@sindresorhus/slugify';

slugify('_foo_bar');
//=> 'foo-bar'

slugify('_foo_bar', {preserveLeadingUnderscore: true});
//=> '_foo-bar'
```

##### preserveTrailingUnderscore

Type: `boolean`\
Default: `false`

If your string ends with an underscore, it will be preserved in the slugified string.

```js
slugify('foo_bar_', {preserveTrailingUnderscore: true});
//=> 'foo-bar_'
```

##### preserveLeadingDash

Type: `boolean`\
Default: `false`

If your string starts with a dash, it will be preserved in the slugified string.

```js
slugify('-foo bar', {preserveLeadingDash: true});
//=> '-foo-bar'
```

##### preserveTrailingDash

Type: `boolean`\
Default: `false`

If your string ends with a dash, it will be preserved in the slugified string.

For example, using slugify on an input field would allow for validation while not preventing the user from writing a slug.

```js
import slugify from '@sindresorhus/slugify';

slugify('foo-bar-');
//=> 'foo-bar'

slugify('foo-bar-', {preserveTrailingDash: true});
//=> 'foo-bar-'
```

##### preserveCharacters

Type: `string[]`\
Default: `[]`

Preserve certain characters.

It cannot contain the `separator`.

The apostrophe in a word-final `'s` or `'t` is still dropped, even if you preserve `'`.

For example, if you want to slugify URLs, but preserve the HTML fragment `#` character.

```js
import slugify from '@sindresorhus/slugify';

slugify('foo_bar#baz', {preserveCharacters: ['#']});
//=> 'foo-bar#baz'
```

##### locale

Type: `string`\
Default: `undefined`

The locale to use for language-specific transliteration.

See the [`@sindresorhus/transliterate` package](https://github.com/sindresorhus/transliterate#locale) for more info.

```js
import slugify from '@sindresorhus/slugify';

slugify('Räksmörgås');
//=> 'raeksmoergas'

slugify('Räksmörgås', {locale: 'sv'});
//=> 'raksmorgas'
```

##### transliterate

Type: `boolean`\
Default: `true`

Whether to transliterate Unicode characters to ASCII.

When `false`, non-ASCII characters will be preserved instead of being transliterated. This can improve performance when you don't need transliteration.

```js
import slugify from '@sindresorhus/slugify';

slugify('Déjà Vu');
//=> 'deja-vu'

slugify('Déjà Vu', {transliterate: false});
//=> 'déjà-vu'
```

### slugifyWithCounter()

Returns a new instance of `slugify(string, options?)` with a counter to handle multiple occurrences of the same string.

#### Example

```js
import {slugifyWithCounter} from '@sindresorhus/slugify';

const slugify = slugifyWithCounter();

slugify('foo bar');
//=> 'foo-bar'

slugify('foo bar');
//=> 'foo-bar-2'

slugify.reset();

slugify('foo bar');
//=> 'foo-bar'
```

#### Use-case example of counter

If, for example, you have a document with multiple sections where each subsection has an example.

```md
## Section 1

### Example

## Section 2

### Example
```

You can then use `slugifyWithCounter()` to generate unique HTML `id`'s to ensure anchors will link to the right headline.

### slugifyMany(strings, options?)

Slugify an array of strings with a shared counter. Duplicate inputs receive a numbered suffix (`foo`, `foo-2`, …), and slugs that reduce to an empty string are dropped.

```js
import {slugifyMany} from '@sindresorhus/slugify';

slugifyMany(['Foo Bar', 'foo bar', 'Baz!']);
//=> ['foo-bar', 'foo-bar-2', 'baz']
```

### slugify.reset()

Reset the counter

#### Example

```js
import {slugifyWithCounter} from '@sindresorhus/slugify';

const slugify = slugifyWithCounter();

slugify('foo bar');
//=> 'foo-bar'

slugify('foo bar');
//=> 'foo-bar-2'

slugify.reset();

slugify('foo bar');
//=> 'foo-bar'
```

## Related

- [slugify-cli](https://github.com/sindresorhus/slugify-cli) - CLI for this module
- [transliterate](https://github.com/sindresorhus/transliterate) - Convert Unicode characters to Latin characters using transliteration
- [filenamify](https://github.com/sindresorhus/filenamify) - Convert a string to a valid safe filename
