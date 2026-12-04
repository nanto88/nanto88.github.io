---
title: "OKLCH Tone Fill: Why My Dark Mode Tiles Looked Muddy"
description: "Mixing a colour into the card in sRGB made Saku's category tiles look brown and grey in dark mode. Setting the tint in OKLCH fixed it. Here is the difference, with real numbers."
pubDate: 2026-12-03
tags:
  - design
  - color
  - oklch
  - android
  - kotlin
  - saku
category: programming
draft: false
---

I switched my phone to dark mode one evening and opened the Transactions screen. The Home category tile was supposed to be blue. It looked like a grey stone. The green Salary tile looked like an old army jacket.

In light mode the same tiles looked fine. Nothing in the code was different between the two modes, apart from the card colour. That was the clue.

This post is about that bug, and about the fix: building the tint in OKLCH instead of sRGB.

## The project and the tile

The project is [Saku](https://saku.kantongstudio.com), a money manager I build on the side. Every category has its own colour. Food is red, Home is blue, Transport is brown, Salary is green. The colour shows up on the donut chart, the legend and the small icon tile next to every transaction.

A solid red tile in every row is loud, so the tile uses a soft tint of the colour instead. My first recipe was the common one. Take the category colour, mix 21% of it into the card colour, and draw a border in the full colour around it.

In Kotlin it was one line:

```kotlin
val fill = lerp(cardColor, categoryColor, 0.21f) // 21% colour, 79% card
```

`lerp` means linear interpolation. It walks a straight line from one colour to the other, one red, green and blue channel at a time.

## Why the sRGB mix goes wrong

sRGB is the colour space your screen speaks. A colour is three numbers for red, green and blue. It is great for telling a screen what to show. It is not built around how eyes see.

Two things go wrong when you mix in sRGB.

First, the lightness is not even. Mix 21% of a pale yellow and 21% of a dark green into the same card. The yellow tint ends up almost white. The green tint ends up much darker. Same recipe, very different results.

Second, the hue drifts. Saku's dark card is a warm brown (`#1E1712`). A straight line from bright blue to warm brown passes through grey and slate on its way. So the tint lands on a colour that is neither the blue you chose nor the card. That was my grey stone.

## What OKLCH changes

OKLCH is a colour space designed around how people see colour. It describes a colour with three numbers:

- **L (lightness)**: how bright it looks, from 0 (black) to 1 (white).
- **C (chroma)**: how colourful it is. 0 is grey.
- **H (hue)**: the angle on the colour wheel, in degrees. Red is near 30, blue near 264.

The important word is "looks". Two colours with the same L look equally bright to a person, even if one is yellow and one is blue. In sRGB that is not true.

So instead of mixing, I build the tint directly:

- keep the category's hue exactly
- set one fixed lightness per mode
- keep a share of the category's chroma, so the tint is soft but still clearly blue or red

![Same six category tiles, sRGB mix on top, OKLCH tone below, in light and dark mode](../images/saku-tint-srgb-vs-oklch.png)

Look at the L values under each tile. With the sRGB mix, lightness wanders from 0.87 to 0.97 in light mode. Financial (yellow) almost disappears into the card. With OKLCH, every tile sits at the same lightness, so the row looks calm and even.

## The numbers in dark mode

Dark mode is where the sRGB mix really hurts. I measured each tint in OKLCH to see what happened to the hue and the chroma.

| Category | Hue of the colour | Hue after sRGB mix | Hue after OKLCH tone | Chroma, sRGB mix | Chroma, OKLCH tone |
| --- | --- | --- | --- | --- | --- |
| Home (blue) | 264° | 274° | 264° | 0.029 | 0.062 |
| Salary (green) | 150° | 137° | 150° | 0.035 | 0.054 |
| Health (teal) | 174° | 166° | 174° | 0.036 | 0.047 |
| Food (red) | 30° | 32° | 30° | 0.069 | 0.094 |
| Financial (yellow) | 86° | 84° | 86° | 0.057 | 0.070 |

Home lost 80% of its chroma and moved 10 degrees toward purple. That is the slate colour I saw. Salary moved 13 degrees toward yellow, which is why it looked olive. The OKLCH tone keeps every hue where it was and keeps more of the colour. For Home it keeps about twice as much.

![Dark mode close up: the sRGB mix turns blue to slate and green to olive, the OKLCH tone keeps the hue](../images/saku-tint-dark-closeup.png)

## The code

The fix is small. Saku already had OKLCH helpers for other colour checks, so the tile fill became one function.

```kotlin
/** Fill of a category tile: same hue, fixed lightness per mode, 42% of the colour's chroma. */
fun tileFill(c: Color, dark: Boolean): Color {
    val (_, chroma, hue) = oklch(c)
    return fromOklch(if (dark) 0.34 else 0.93, chroma * 0.42, hue)
}
```

Light mode sits just under the card at L 0.93. Dark mode sits just above the dark card at L 0.34. A tint on a dark card should be lighter than the card, never darker, or it reads as a hole.

If you work on the web, CSS can do the same thing with relative colour syntax:

```css
.tile {
  /* same hue as --cat, fixed lightness, 42% of its chroma */
  background: oklch(from var(--cat) 0.93 calc(c * 0.42) h);
}
@media (prefers-color-scheme: dark) {
  .tile { background: oklch(from var(--cat) 0.34 calc(c * 0.42) h); }
}
```

Browser support for `oklch()` and the `from` syntax is newer than most CSS. Check a site like caniuse before you depend on it.

## I dropped the border too

While I was testing, I tried many border styles: solid, muted, desaturated, one tone darker than the fill. None of them felt right in both modes. The border was a second colour that had to stay in balance with the fill and the emoji.

Once the fill was even, the border was not needed. The tile is now one flat shape. The emoji brings the strong colour. The fill only tells you which family it belongs to.

Without a border, the fill alone has to show the tile's edge. So I added a unit test. Every category, in both modes, must reach at least 1.12:1 contrast against the card. That floor is my own rule of thumb, not a standard. It is there so a future colour change cannot quietly make a tile vanish.

## Two things to watch

**Gamut clipping.** Not every OKLCH colour fits on a normal screen. The screen's range of colours is called the gamut. When a colour falls outside it, the code clips it back in, and the lightness can drop a little. You can see it in the first image: Food sits at L 0.89 instead of 0.93. For a soft tint that is fine. For text colours, check the final contrast, not the number you asked for.

**Neutrals stay neutral.** Because the tint keeps a share of the colour's own chroma, a grey category like "Other" gives a grey tint. That is what I wanted. If you use a fixed chroma instead, grey categories pick up a random hue.

## What I would tell a team

If your app has a dark mode and you tint colours by mixing them into the background, open dark mode and look at your blues and greens first. That is where the drift shows.

Then stop mixing. Pick the lightness you want for each mode, keep the hue, and scale the chroma. It is a few lines of code, it works on any palette, and the light and dark versions finally look like the same design.

I built the comparison page first as a plain HTML file with sliders. Seeing every option side by side in both modes made the choice obvious in a few minutes. I would do that again before touching the app code.
