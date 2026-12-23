# Lesson 2: Topics and wildcards

A topic is made of levels separated by `/`. Subscribers can use wildcards to receive many topics with one subscription.

## Topic structure
`plant1/press/line1/temperature` = Plant 1, press shop, line 1, temperature.

In a car plant, the **press shop** is where large presses shape metal sheets into body parts. The **paint shop** is where the car body is painted.

Rules:

- Topics are case-sensitive: `Line1` and `line1` are different.
- Do not start with `/`. It creates an empty first level.
- Avoid spaces and special characters.

## Wildcards (only for subscribe)

| Wildcard | Meaning | Example |
| --- | --- | --- |
| `+` | Exactly one level | `factory/line1/+/temperature` = temperature of every machine on line 1 |
| `#` | This level and everything below. Must be last | `factory/line1/#` = all data from line 1 |

!!! warning "Common mistake"
    One `+` replaces **exactly one** level. `#` must be the **last** character, so `plant1/#/temperature` is invalid.

!!! note "Exam tip"
    Wildcards work only in **subscribe**. A publish to a topic with `+` or `#` is a protocol error.

## Why it matters for UNS
In a UNS, the topic structure is everything. A clean structure (site, area, line, machine) lets any system pick its data with wildcards. Bad naming makes the UNS useless.

## Quiz

Topics used in the questions:

```
plant1/press/line1/temperature
plant1/press/line2/temperature
plant1/paint/line1/humidity
plant1/paint/line1/temperature
```

??? question "1. Which topics match `plant1/+/line1/temperature`?"
    `plant1/press/line1/temperature` and `plant1/paint/line1/temperature`.

??? question "2. What does `plant1/paint/#` return?"
    `plant1/paint/line1/humidity` and `plant1/paint/line1/temperature`.

??? question "3. Write one subscription for every temperature in plant1."
    `plant1/+/+/temperature`. Note: `plant1/+/temperature` matches **nothing**, because it has 3 levels and these topics have 4.

??? question "4. Can a publisher publish to `plant1/+/line1/temperature`?"
    No. Wildcards are only for subscribe. The broker treats it as a protocol error and usually disconnects the client.

