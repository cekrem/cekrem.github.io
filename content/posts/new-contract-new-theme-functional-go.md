+++
title = "New contract, new stack, new blog theme && the same dream of functional programming"
description = "I've finally simplified my blog (Hugo) setup, and I'm going back to a Golang contract!"
tags = ["hugo", "new season", "golang", "functional programming"]
date = "2026-11-30"
draft = false
+++

As you've hopefully discovered, my blog runs a bit lighter and faster now. It grew over time, like most software tend to do, and gathered dust some places and bloat others. Lo and behold this new [bearblog](https://bearblog.dev) inspired thing, though: Almost no JS, and a lot less of Everything Else as well.

...Except ridiculous CSS, there's a bit _more_ of that because I wanted to make the "random recommendation" part on [the home page](/) _not_ rely on JS for randomness 🤓.

## CSS is, if nothing else, FUN

Who knew you could do this to [(pseudo-)randomize](https://thebookofshaders.com/10/) the order of things within a grid or flex layout?!

```
.entry {
  order: round(
    mod(
        sin(var(--index) * 12.9898 + var(--seed) * 78.233) * 43758.5453,
        1
      ) *
      1000
  );
}
```

Here are some less obscure semi-modern CSS things that make transitions and initial states easier and more straight forward:

- [`interpolate-size: allow-keywords;`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/interpolate-size) - this lets us transition smoothly between intrinsic/calculated sizes (like `auto`) and others (like `10px`).
- [`transition-behavior: allow-discrete;`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/transition-behavior) – this allows us to transition smoothly to/from `invisible` / `hidden` (there's more to say, but that's the most useful summary I could muster)
- [`@starting style {}`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@starting-style) – A means to define _properties to transition from_ as something enters the DOM or becomes visible for the first time. This one is _really_ useful!

## What's still JS, though

- The live "`n` people reading this right now" thing on top is [Lamdera in an iframe](https://github.com/cekrem/live-stats) (of course 😆). Fading in with `@starting-style`.
- The Search widget is still Elm, and that's not about to change. It's hacky, but it works!
- ~~Sadly, for now, the _button_ on [home](/) that shuffles the recommendation entries does `document.getElementById('testimonials').style.setProperty('--seed', Math.random())`~~
  - ~~I've experimented with checkbox-hack-ish solutions with _only_ CSS, but so far they're too hacky even for my own blog (which says a lot). If you mange to [solve it in a clean way without _any_ JS](https://github.com/cekrem/cekrem.github.io/blob/master/layouts/shortcodes/testimonials.html), you'll get a shoutout in my next blog post though!~~ **UPDATE: no more js left there, fixed it!!**

<small>(Why this obsession to not use JS, you ask? Well, I like to solve interesting problems, that's the main reason. Constraints are fun! Also, I'd like to battle the inclination towards always using JS for everything!)</small>

## Learning Functional Programming in Go revisited

Confession: I've given [this book](https://link.amazon/B04JcI0rz) a bit of a bad rep, I've even mentioned it on [my book recommendation page](/posts/books-i-think-software-engineers-should-read/) as something to avoid. But despite my first impression and previous conclusion, that very book was really what kickstarted my functional adventures way back (though not in Go), and for that I'm extremely grateful. At least 6-7 years have passed, and I've done my fair share of functional programming since.

Like the title promised, I'm transitioning into a new project these days. My next contract is primarily Golang, with a bit of Python on the side. Domain? [GIS](https://en.wikipedia.org/wiki/Geographic_information_system) and geospatial data for electricity distribution. Can't wait! So, last night **I picked up the book again** (to be honest, because I couldn't find the other Golang book I was looking for), and my more-functionally-oriented-than-7-years-ago self found the table of contents intriguing to say the least. Maybe it wasn't the best book to _get into_ functional programming, but I suspect it's a _great book_ for functional programmers trying to keep their brain on in languages often associated with object orientation and/or imperative programming! I haven't concluded yet, BUT it feels a bit like a full circle to return to full time Golang with a more functional approach than before! And the book is actually a really interesting read on my second try!

Disclaimer: I won't try to shoehorn the functional paradigm in everywhere at all costs (like trying to create randomness and interactivity without JS on my blog); rather I'll do what software engineers should always do: solve the right problems in the right way, writing simple and performant code that's [Easy to Change (Pragmatic Programmer, tip #14)](https://pragprog.com/tips/), to the best of my ability. Golang, which I honestly have always really enjoyed working with, is no different.

Pragmatic, language-agnostic and holistic approach aside, this is still one of my favorite CS quotes:

> "Object-oriented programming is an exceptionally bad idea which could only have originated in California."
>
> — Edsger Dijkstra

I'll just leave that hanging, so you'll know the main emphasis on this blog will stay mostly the same regardless of stack. Nothing like some Monday morning controversy to end a pleasant enough post 🤓
