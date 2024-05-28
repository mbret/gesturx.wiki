# `gesturx`

Gesture recogniser library written with rxjs for the modern web. 

## Why `rxjs`?

Using rxjs was a design choice to have a library easy to maintain and develop but have some tradeoff for non rxjs projects.
You can still use this library if you don't have rxjs in your project but the footprint will be higher. Check below for size information.

## Bundle size

![gzip](https://img.shields.io/badge/gzip-~3%20KB-blue)
![](https://img.shields.io/npm/dw/gesturx)
![Code Climate](https://codeclimate.com/github/mbret/gesturx/badges/gpa.svg)

![rxjs](https://img.shields.io/badge/gzip%20+%20rxjs-~11.9%20KB-blue)

![tree-shaking](https://img.shields.io/badge/tree%20shaking-supported-green)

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

recognizable.initialize(
  // The div you want to register gestures on
  document.getElementById("myPan")!,
)
```

## Default Options

The default options are configured to match the most common use case.

For example the tap recogniser will recognise up to 2 taps and the pan recogniser will only start registering gesture when the fingers start moving a reasonable threshold.

You will most likely be fine with the default settings but if you need to adjust some values remember you can tinker with the options on the [demo](https://gesturx.vercel.app/) as well.

# Recognizers & Recognizable

The core idea of the library is to create a `Recognizable` element and attach several `Recognizer` to it.

## `Recognizer`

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

## `Recognizable`

The `Recognizable` will offer convenient methods to access all your events and also configure the element to be compatible with gestures.

You can create as many as you want but be careful when having elements overlapping each other. You may end up with conflicting gestures.