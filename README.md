# Bouncy Ball

Just exploring physics. My first Matter.js experiment, built in September 2020 with p5.js.

A ball drops from the middle of an 800×400 canvas onto a ground bar and bounces. Its bounciness is set to 1, which is a perfect bounce, so it never loses energy and keeps going back up to the same height.

## Files

- `sketch.js`: creates the physics engine, the ground and the ball, and draws them

## Run it

Open `index.html` in a browser.

## Tech

p5.js, Matter.js, plain JavaScript

## What came next

This was the first of a series of physics experiments that led to the Angry Birds clone:
[Bouncy-ball](https://github.com/FRidayrdj/Bouncy-ball) → [topppling-boxes](https://github.com/FRidayrdj/topppling-boxes) → [angry-bird-1.0](https://github.com/FRidayrdj/angry-bird-1.0) → [angrybird4](https://github.com/FRidayrdj/angrybird4)

## Notes

A learning project from 2020. Try changing `restitution` in `sketch.js` to a value below 1 and watch the ball lose height on each bounce.
