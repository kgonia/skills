---
name: comments

description: >-
  This skill should be used whenever writing or editing code comments,
  docstrings, or function/API header documentation — when adding comments to
  new code, reviewing or cleaning up existing ones, or when the user asks what
  a comment should explain, whether a comment is needed, or about comment style.

version: 0.1.0
---

## Purpose

Establish a meaningful comment style.

## When to use

This skill should be used when coding, reviewing, or maintaining code documentation.

## Instructions

Don't write redundant comments that focus on the wrong information.
Write things worth writing about that isn’t instantly apparent from its name, or even the code of a simple one-liner.
Don't write comments when they're not necessary.
State implementation-specific details that will ultimately make it easier to understand what’s going on.

the WHAT in the name
the HOW in the code, and
the WHY in the comment

## Examples

The examples below use C syntax to demonstrate comment style. The guidance applies to code in any programming language.

Don't:
```c
/**
 * Returns the temperature.
 */
int get_temperature(void) {
    return temperature;
}
```

Do:

```c
/**
 * Returns the temperature in tenth degrees Celsius
 * in range [0..1000], or -1 in case of an error.
 *
 * The temperature itself is set in the periodically
 * executed read_temperature() function.
 *
 * Make sure to call init_adc() before calling this
 * function here, or you will get undefined data.
 */
int get_temperature(void) {
    return temperature;
}
```
