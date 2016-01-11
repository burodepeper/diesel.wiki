# Color

## Examples

```coffeescript
@colors =
  red: new Color('#f00')
  white: new Color('#fff')
  blue: new Color('#00f')
```

## API

### Public methods

#### change()

```js
void change( color, duration, easing )
```

Gradually changes the color value over time.

* `color` a {String} representing the color to change into.
* `duration` (optional) a {Number} that specifies the length of the transition in ms. Defaults to `1000`.
* `easing` (optional) a {String} that specifies the easing applied to the transition. Defaults to `linear`. See [Tween](Tween.md) for possibilities.

#### get()

```js
string get( opacity )
```

Returns a `rgba()` representation of the current value.

* `opacity` (optional) a {Number} between 0 and 1 that is supplied by the {Entity} that requests the color. Defaults to `1`.

#### set()

```js
boolean set( color )
```

Sets a new color value.

* `color` a {String} that represends the new color. Accepted forms of `color` are regular and shorthand versions of html hex rgb color values.

Returns `true` if `color` is valid, and `false` otherwise.
