# Information

Gesture recogniser library written with rxjs. 

## Why `rxjs`?

Using rxjs was a design choice to have a library easy to maintain and develop but have some tradeoff for non rxjs projects.
You can still use this library if you don't have rxjs in your project but the footprint will be higher. Check below for size information.

## Bundle size

![gzip](https://badgen.net/bundlephobia/minzip/gesturx?1)

Extra **~10kb** when not using `rxjs`

# Getting Started

## Installation

```bash
$ npm install gesturx rxjs
```

## Default Options

The default options are configured to match the most common use case.

For example the tap recogniser will recognise up to 2 taps and the pan recogniser will only start registering gesture when the fingers start moving a reasonable threshold.

You will most likely be fine with the default settings but if you need to adjust some values remember you can tinker with the options on the [demo](https://gesturx.vercel.app/).