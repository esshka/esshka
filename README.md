<a href="https://esshka.github.io/"><img src="assets/cover.png" width="100%" alt="Evgenii Shevchenko · Principal software engineer"></a>

<p align="center">
  <a href="https://esshka.github.io/"><strong>Portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://esshka.github.io/bphysics/live/"><strong>Run the waterwheel</strong></a> &nbsp; · &nbsp;
  <a href="https://x.com/genesshk">X</a> &nbsp; · &nbsp;
  <a href="mailto:esshka@gmail.com">Email</a>
</p>

I’m a software engineer based in Belgrade. I’ve spent 15+ years building software, including trading systems and machine learning pipelines. Lately I’ve been writing a Lisp compiler and figuring out how to make a million particles turn a wheel.

## GPU physics in Blood

[![Water spreads, sand piles up and snow compacts around a sphere. One million particles per scene.](assets/materials.jpg)](https://esshka.github.io/bcompute/)

I built [**bcompute**](https://github.com/esshka/bcompute) to write typed GPU kernels in [Blood](https://blood-lang.org/) and export them to Metal or SPIR-V. In [these three drops](https://esshka.github.io/bcompute/), a million particles hit the same sphere. Watch how long the snow keeps its corners.

In [**bphysics**](https://github.com/esshka/bphysics), the water turns a wheel and each moving blade redirects the flow. [Open the sluice in your browser](https://esshka.github.io/bphysics/live/) and switch off the pump. The wheel can briefly spin backwards.

## Languages and verification

[**Lunula**](https://github.com/esshka/lunula) is a statically typed Lisp that compiles to native code and WebAssembly. Its compiler is written in Lunula. If a function requires `(> divisor 0)`, the compiler checks that every caller can prove it. [Try the tutorial →](https://esshka.github.io/lunula/tutorial.html)

[**Bloonk**](https://github.com/esshka/bloonk) compiles Clojure syntax to readable Blood source. Blood then checks types, ownership and effects.

With [**provable-ruby**](https://github.com/esshka/provable-ruby), I translate a small subset of Ruby into Lean 4, prove business rules there and replay counterexamples against the Ruby code.

## Tools for AI agents

| Project | What it does |
| --- | --- |
| [Elench](https://github.com/esshka/elench) | Tracks the inputs to calculations in an agent’s local memory. If a price changes, the old total stays out of context until it’s recalculated. |
| [ruby-ir](https://github.com/esshka/ruby-ir) | A Rust tool that traces values through Ruby blocks and checks refactors for changes in behavior. |
| [anchor-mcp](https://github.com/esshka/anchor-mcp) | Gives coding agents short references to lines and checks that the file still matches before applying an edit. |
| [Omakase](https://github.com/esshka/omakase) | Turns a Ruby object into an agent. Its fields hold state and its methods become tools. |

## Production work

I’ve built market makers in Java, Clojure and Python, and designed event-sourced systems for order intake and settlement. For a real-time platform, I built Kafka and WebSocket pipelines and used Mapbox and Canvas to display millions of assets. My AI work includes retrieval systems that combine vector search with knowledge graphs.

I’m available for engineering and architecture work. [Email me](mailto:esshka@gmail.com) or [find me on Upwork](https://www.upwork.com/freelancers/~01cd0a1946156a02a1).
