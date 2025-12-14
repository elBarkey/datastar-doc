Title: Animations Example

URL Source: https://data-star.dev/examples/animations

Markdown Content:
[← Previous](https://data-star.dev/examples/active_search)[Next →](https://data-star.dev/examples/bad_apple)
Datastar is designed to allow you to use CSS transitions and the new View Transitions API to add smooth animations and transitions to your web page using only CSS and HTML. Below are a few examples of various animation techniques.

Color Throb [#](https://data-star.dev/examples/animations#color-throb)
----------------------------------------------------------------------

The simplest animation technique in Datastar is to keep the id of an element stable across a content swap. If the id of an element is kept stable, Datastar will swap it in such a way that CSS transitions can be written between the old version of the element and the new one.

Consider this div

Demo

purple on brown

With SSE, we just update the style every second

```
1<div
2    id="color-throb"
3    style="color: var(--blue-8); background-color: var(--orange-5);"
4>
5    blue on orange
6</div>
```

View Transitions [#](https://data-star.dev/examples/animations#view-transitions)
--------------------------------------------------------------------------------

The swapping of the button below is happening on the backend. Each click is causing a transition of state. The animated opacity animation is provided automatically by the View Transition API (not yet supported by Firefox). Doesn’t matter if the targeted elements are different types, it will still “do the right thing”.

Demo
Fade Out On Swap [#](https://data-star.dev/examples/animations#fade-out-on-swap)
--------------------------------------------------------------------------------

If you want to fade out an element that is going to be removed when the request ends, just send an SSE event with the opacity set to 0 and set a transition duration. This will fade out the element before it is removed.

Demo
Fade In On Addition [#](https://data-star.dev/examples/animations#fade-in-on-addition)
--------------------------------------------------------------------------------------

Building on the previous example, we can fade in the new content the same way, starting from an opacity of 0 and transitioning to an opacity of 1.

Demo[← Previous](https://data-star.dev/examples/active_search)[Next →](https://data-star.dev/examples/bad_apple)
