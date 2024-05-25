# `gesturx`

Gesture recogniser library written with rxjs. 

## I don't have or want to use `rxjs`

You can still use the library but the footprint will be higher. Using rxjs was a design choice to have a library easy to maintain and develop but have some tradeoff for non rxjs projects.

## Bundle size

![gzip](https://badgen.net/bundlephobia/minzip/gesturx)

Extra **~10kb** when not using `rxjs`