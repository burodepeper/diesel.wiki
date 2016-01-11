# Color

## Examples

```coffeescript
@colors =
  red: new Color('#f00')
  white: new Color('#fff')
  blue: new Color('#00f')

# Draw a Dutch flag
flag = new Pane()
flag.setSize(4, 3)
for i in [0 .. 3]

  particle = new Particle()
  flag.add(particle)
  particle.setPosition(i, 0)
  particle.setColor(@colors.red)

  particle = new Particle()
  flag.add(particle)
  particle.setPosition(i, 1)
  particle.setColor(@colors.white)

  particle = new Particle()
  flag.add(particle)
  particle.setPosition(i, 2)
  particle.setColor(@colors.blue)
```

## API

### Public methods

#### change()
Gradually changes the color value over time.

```js
void change( color, duration, easing )
```

* `color` a {String} representing the color to change into.
* `duration` (optional) a {Number} that specifies the length of the transition in ms. Defaults to `1000`.
* `easing` (optional) a {String} that specifies the easing applied to the transition. Defaults to `linear`. See [Tween](Tween.md) for possibilities.

#### get()
Returns a `rgba()` representation of the current value.

```js
string get( opacity )
```

* `opacity` (optional) a {Number} between 0 and 1 that is supplied by the {Entity} that requests the color. Defaults to `1`.

#### set()
Sets a new color value.

```js
boolean set( color )
```

* `color` a {String} that represends the new color. Accepted forms of `color` are regular and shorthand versions of html hex rgb color values.

Returns `true` if `color` is valid, and `false` otherwise.
