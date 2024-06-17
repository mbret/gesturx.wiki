# `gesturx`

Gesture recogniser library written with rxjs for the modern web. 

## Why `rxjs`?

Using rxjs was a design choice to have a library easy to maintain and develop but have some tradeoff for non rxjs projects.
You can still use this library if you don't have rxjs in your project but the footprint will be higher. Check below for size information.

## Bundle size

![gzip](https://img.shields.io/badge/gzip-~3%20KB-blue)
![tree-shaking](https://img.shields.io/badge/tree%20shaking-supported-green)
![](https://img.shields.io/npm/dw/gesturx)
![Code Climate](https://codeclimate.com/github/mbret/gesturx/badges/gpa.svg)

![rxjs](https://img.shields.io/badge/gzip%20+%20rxjs-~12%20KB-blue)

In the case you are not using `rxjs` already in your project, there is a small extra weight to consider.

# Getting Started

## Installation

```bash
$ npm install gesturx rxjs
```

## Usage

```typescript
const panRecognizer = new PanRecognizer()

const recognizable = new Recognizable({
  /**
   * Register pan (moving) & taps.
   * We also make sure to prevent conflicts between pan & taps.
   */
  recognizers: [
    panRecognizer,
    new TapRecognizer({
      maxTaps: 3,
      failWith: [panRecognizer],
    })
  ],
})

recognizable.events$.subscribe((event) => {
  if (event.type === `tap`) {
    console.log(`You clicked ${event.taps} times!`)
  }
})

recognizable.update({
  // The div you want to register gestures on
  container: document.getElementById("myPan")!,
})
```

# `Recognizable`

To start recognizing gestures on an element, wrap it with a `Recognizable` instance:

```typescript
const recognizable = new Recognizable({
  recognizers: [
    new TapRecognizer(),
    new RotateRecognizer()
  ]
})

recognizable.update({
  // The div you want to register gestures on
  container: document.getElementById("myPan")!,
})
```

The `Recognizable` instance will offer convenient methods to access all your events and also configure the element to be compatible with gestures.

You can create as many as you want but be careful when having elements overlapping each other. You may end up with conflicting gestures.

As soon as you update it with a valid container, the recognizers will start listening to events. You can update it whenever you want and change the container at any moment. Only one container per recognizable instance can be used however.

## API

Visit the [Recognizable API here](https://github.com/mbret/gesturx/blob/main/src/core/recognizable/RecognizableInterface.ts)

# Recognizers

The core idea of the library is to create a `Recognizable` element and attach several `Recognizer` to it.

Each gestures you want to detect has or can have a `Recognizer` (`TapRecognizer`, `PinchRecognizer`, etc). You simply pass them to the `Recognizable` instance and they will work automatically.

```typescript
const recognizable = new Recognizable({
  recognizers: [
    new TapRecognizer(),
    new RotateRecognizer()
  ]
})
```

You should not reuse the same instances in different `Recognizable` since they will each overwrite the previous configuration.

When needed you can create your own `Recognizer` by extending `AbstractPanRecognizer`. You can check the codebase to have an idea how to use it.

## `failWith` option

Every recognizer has an option `failWith` option which can be used to explicitely cancel or fail a gesture. A good example is cancelling a tap if we detect a pan gesture. Ideally you would be able to configure your `TapRecognizer` correctly but if you have a pan recognizer and want to make sure you never have conflict, you can use it like this:

```typescript
const panRecognizer = new PanRecognizer()
const tapRecognizer = new TapRecognizer({
  maxTaps: 3,
  failWith: [panRecognizer]
})
```

In this scenario you are sure to not detect a tap gesture while having a pan gesture started. See this as double security in some cases.

## `RecognizerEvent`

Every core recognizer extends the class `Recognizer`. As a result, every event output share the same base properties. Specific recognizer may or may not add specific properties to their gestures.

You can find the [RecognizerEvent definition here](https://github.com/mbret/gesturx/blob/main/src/core/recognizer/RecognizerEvent.ts)

## Default Options

The default options are configured to match the most common use case.

For example the tap recogniser will recognise up to 2 taps and the pan recogniser will only start registering gesture when the fingers start moving a reasonable threshold.

You will most likely be fine with the default settings but if you need to adjust some values remember you can tinker with the options on the [demo](https://gesturx.vercel.app/) as well.

# Gestures

## Tap

A tap is detected when the user touches the screen and releases in quick succession.

### API

[Visit the API here](https://github.com/mbret/gesturx/blob/main/src/core/tap/TapRecognizerInterface.ts)

### Example

```typescript
new TapRecognizer({
  maxTaps: 3,
});
```

## Hold

A hold is detected when the user touches the screen without releasing it.

Usually not needed if you have other gestures such as pan setup but can be useful if you really just need to
know wheter the user is holding or not the element (screen).

### API

[Visit the API here](https://github.com/mbret/gesturx/blob/main/src/core/hold/HoldRecognizerInterface.ts)

### Example

```typescript
new HoldRecognizer({
  numInputs: 2
})
```

## Pan

A pan is detected when the user touches the screen and moves about the area.

Typically used to move elements around the screen.

**This recognizer is a basic wrapper around the `Recognizer` abstract class which all other recognizer inherit. This is because pan is the source of all gestures. It simply track the first touch to the last release and the moving in between.**

### API

[Visit the API here](https://github.com/mbret/gesturx/blob/main/src/core/pan/PanRecognizerInterface.ts)

### Example

```typescript
new PanRecognizer({
  numInputs: 2
})
```

## Pinch

A pinch gesture is detected when the user has two inputs or more on the screen moving either closer or away from each other.

Typically used for zooming in/out features.

### API

[Visit the API here](https://github.com/mbret/gesturx/blob/main/src/core/pinch/PinchRecognizerInterface.ts)

### Example

```typescript
new PinchRecognizer({
  posThreshold: 0
})
```

## Rotate

A Rotate is detected when:
 * the user has two or more inputs moving about a circle on the edges of a diameter.
 * the user has one input moving in a circular motion around the center point of the bound target element.

### API

[Visit the API here](https://github.com/mbret/gesturx/blob/main/src/core/rotate/RotateRecognizerInterface.ts)

### Example

```typescript
new RotateRecognizer({
  posThreshold: 0
})
```

## Swipe

A swipe is detected when the user touches the screen and moves in a relatively increasing velocity, leaving the screen at some point before it drops below a certain velocity.

### API

[Visit the API here](https://github.com/mbret/gesturx/blob/main/src/core/swipe/SwipeRecognizerInterface.ts)

### Example
```typescript
new SwipeRecognizer({
  escapeVelocity: 1,
});
```

# Custom recognizer

If you need to make a custom gesture, whether it's expanding on an existing one or a completely different one you can extend any recognizer or the base `Recognizer` class. This will ensure compatibility with the recognizable instance.

You can look at the source code for all recognizers to help you in the task. The `Recognizer` base class has various `pan` observables which you can use to build your own gesture handler.