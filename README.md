# Pendulum Simulator

An interactive pendulum simulator that runs in your browser.

**🔗 Try it live:** <https://blaze157.github.io/pendulum-simulator/>

## About

This repository hosts the Pendulum Simulator on GitHub Pages. The app is a single `index.html` — open the live link above, or open `index.html` locally. Nonlinear physics (RK4 integration), multiple pendulums, drag to set angle/length, gravity/damping/speed controls, measured vs theoretical period.

**Single | Double modes:** a toolbar toggle (or the `M` key) switches between single and double pendulums — each mode keeps its own scene. Double mode adds mass sliders and the chaos trail. Building a double pendulum is click-composed: click empty space to start one, the next click places the second leg (`Esc` cancels an in-progress placement). Drag the inner/outer bobs to aim the rods; hold `Shift` while dragging to set rod lengths.

## Ideas & requests

Want a different tool? Share an idea on the [tool-ideas board](https://github.com/blaze157/tool-ideas).
