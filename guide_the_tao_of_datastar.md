Title: The Tao of Datastar Guide

URL Source: https://data-star.dev/guide/the_tao_of_datastar

Markdown Content:
[← Previous](https://data-star.dev/guide/backend_requests)[](https://data-star.dev/guide/the_tao_of_datastar)
Datastar is just a tool. The Tao of Datastar, or “the Datastar way” as it is often referred to, is a set of opinions from the core team on how to best use Datastar to build maintainable, scalable, high-performance web apps.

Ignore them at your own peril!

![Image 1: The Tao of Datastar](https://data-star.dev/cdn-cgi/image/format=auto,width=640/static/images/tao-of-datastar-454a92131f2d9d30fb17c6e1c86b56833717cc5e25c318738cfa225b0b3c69f0.png)
State in the Right Place [#](https://data-star.dev/guide/the_tao_of_datastar#state-in-the-right-place)
------------------------------------------------------------------------------------------------------

Most state should live in the backend. Since the frontend is exposed to the user, the backend should be the source of truth for your application state.

Start with the Defaults [#](https://data-star.dev/guide/the_tao_of_datastar#start-with-the-defaults)
----------------------------------------------------------------------------------------------------

The default configuration options are the recommended settings for the majority of applications. Start with the defaults, and before you ever get tempted to change them, stop and ask yourself, [well ... how did I get here?](https://youtu.be/5IsSpAOD6K8)

Patch Elements & Signals [#](https://data-star.dev/guide/the_tao_of_datastar#patch-elements-&-signals)
------------------------------------------------------------------------------------------------------

Since the backend is the source of truth, it should _drive_ the frontend by **patching** (adding, updating and removing) HTML elements and signals.

Use Signals Sparingly [#](https://data-star.dev/guide/the_tao_of_datastar#use-signals-sparingly)
------------------------------------------------------------------------------------------------

Overusing signals typically indicates trying to manage state on the frontend. Favor fetching current state from the backend rather than pre-loading and assuming frontend state is current. A good rule of thumb is to _only_ use signals for user interactions (e.g. toggling element visibility) and for sending new state to the backend (e.g. by binding signals to form input elements).

In Morph We Trust [#](https://data-star.dev/guide/the_tao_of_datastar#in-morph-we-trust)
----------------------------------------------------------------------------------------

Morphing ensures that only modified parts of the DOM are updated, preserving state and improving performance. This allows you to send down large chunks of the DOM tree (all the way up to the `html` tag), sometimes known as “fat morph”, rather than trying to manage fine-grained updates yourself. If you want to explicitly ignore morphing an element, place the [`data-ignore-morph`](https://data-star.dev/reference/attributes#data-ignore-morph) attribute on it.

SSE Responses [#](https://data-star.dev/guide/the_tao_of_datastar#sse-responses)
--------------------------------------------------------------------------------

[SSE](https://html.spec.whatwg.org/multipage/server-sent-events.html) responses allow you to send `0` to `n` events, in which you can [patch elements](https://data-star.dev/guide/getting_started/#patching-elements), [patch signals](https://data-star.dev/guide/reactive_signals#patching-signals), and [execute scripts](https://data-star.dev/guide/datastar_expressions#executing-scripts). Since event streams are just HTTP responses with some special formatting that [SDKs](https://data-star.dev/reference/sdks) can handle for you, there’s no real benefit to using a content type other than [`text/event-stream`](https://data-star.dev/reference/actions#response-handling).

Compression [#](https://data-star.dev/guide/the_tao_of_datastar#compression)
----------------------------------------------------------------------------

Since SSE responses stream events from the backend and morphing allows sending large chunks of DOM, compressing the response is a natural choice. Compression ratios of 200:1 are not uncommon when compressing streams using Brotli. Read more about compressing streams in [this article](https://andersmurphy.com/2025/04/15/why-you-should-use-brotli-sse.html).

Backend Templating [#](https://data-star.dev/guide/the_tao_of_datastar#backend-templating)
------------------------------------------------------------------------------------------

Since your backend generates your HTML, you can and should use your templating language to [keep things DRY](https://data-star.dev/how_tos/keep_datastar_code_dry) (Don’t Repeat Yourself).

Page Navigation [#](https://data-star.dev/guide/the_tao_of_datastar#page-navigation)
------------------------------------------------------------------------------------

Page navigation hasn't changed in 30 years. Use the [anchor element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a) (`<a>`) to navigate to a new page, or a [redirect](https://data-star.dev/how_tos/redirect_the_page_from_the_backend) if redirecting from the backend. For smooth page transitions, use the [View Transition API](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API).

Browser History [#](https://data-star.dev/guide/the_tao_of_datastar#browser-history)
------------------------------------------------------------------------------------

Browsers automatically keep a history of pages visited. As soon as you start trying to manage browser history yourself, you are adding complexity. Each page is a resource. Use anchor tags and let the browser do what it is good at.

CQRS [#](https://data-star.dev/guide/the_tao_of_datastar#cqrs)
--------------------------------------------------------------

[CQRS](https://martinfowler.com/bliki/CQRS.html), in which commands (writes) and requests (reads) are segregated, makes it possible to have a single long-lived request to receive updates from the backend (reads), while making multiple short-lived requests to the backend (writes). It is a powerful pattern that makes real-time collaboration simple using Datastar. Here’s a basic example.

```
1<div id="main" data-init="@get('/cqrs_endpoint')">
2    <button data-on:click="@post('/do_something')">
3        Do something
4    </button>
5</div>
```

Loading Indicators [#](https://data-star.dev/guide/the_tao_of_datastar#loading-indicators)
------------------------------------------------------------------------------------------

Loading indicators inform the user that an action is in progress. Use the [`data-indicator`](https://data-star.dev/reference/attributes#data-indicator) attribute to show loading indicators on elements that trigger backend requests. Here’s an example of a button that shows a loading element while waiting for a response from the backend.

```
1<div>
2    <button data-indicator:_loading
3            data-on:click="@post('/do_something')"
4    >
5        Do something
6        <span data-show="$_loading">Loading...</span>
7    </button>
8</div>
```

When using [CQRS](https://data-star.dev/guide/the_tao_of_datastar#cqrs), it is generally better to manually show a loading indicator when backend requests are made, and allow it to be hidden when the DOM is updated from the backend. Here’s an example.

```
1<div>
2    <button data-on:click="el.classList.add('loading'); @post('/do_something')">
3        Do something
4        <span>Loading...</span>
5    </button>
6</div>
```

Optimistic Updates [#](https://data-star.dev/guide/the_tao_of_datastar#optimistic-updates)
------------------------------------------------------------------------------------------

Optimistic updates (also known as optimistic UI) are when the UI updates immediately as if an operation succeeded, before the backend actually confirms it. It is a strategy used to makes web apps feel snappier, when it in fact deceives the user. Imagine seeing a confirmation message that an action succeeded, only to be shown a second later that it actually failed. Rather than deceive the user, use [loading indicators](https://data-star.dev/guide/the_tao_of_datastar#loading-indicators) to show the user that the action is in progress, and only confirm success from the backend (see [this example](https://data-star.dev/examples/rocket_flow)).

Accessibility [#](https://data-star.dev/guide/the_tao_of_datastar#accessibility)
--------------------------------------------------------------------------------

The web should be accessible to everyone. Datastar stays out of your way and leaves [accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility) to you. Use semantic HTML, apply ARIA where it makes sense, and ensure your app works well with keyboards and screen readers. Here’s an example of using a[`data-attr`](https://data-star.dev/reference/attributes#data-attr) to apply ARIA attributes to a button than toggles the visibility of a menu.

```
1<button data-on:click="$_menuOpen = !$_menuOpen"
2        data-attr:aria-expanded="$_menuOpen ? 'true' : 'false'"
3>
4    Open/Close Menu
5</button>
6<div data-attr:aria-hidden="$_menuOpen ? 'false' : 'true'"></div>
```

[← Previous](https://data-star.dev/guide/backend_requests)[](https://data-star.dev/guide/the_tao_of_datastar)
