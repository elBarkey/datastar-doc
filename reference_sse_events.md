Title: SSE Events Reference

URL Source: https://data-star.dev/reference/sse_events

Markdown Content:
[← Previous](https://data-star.dev/reference/rocket)[Next →](https://data-star.dev/reference/sdks)
Responses to [backend actions](https://data-star.dev/reference/actions#backend-actions) with a content type of `text/event-stream` can contain zero or more Datastar [SSE events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events).

> The backend [SDKs](https://data-star.dev/reference/sdks)can handle the formatting of SSE events for you, or you can format them yourself.

Event Types [#](https://data-star.dev/reference/sse_events#event-types)
-----------------------------------------------------------------------

### `datastar-patch-elements`[#](https://data-star.dev/reference/sse_events#datastar-patch-elements)

Patches one or more elements in the DOM. By default, Datastar morphs elements by matching top-level elements based on their ID.

```
1event: datastar-patch-elements
2data: elements <div id="foo">Hello world!</div>
3
```

In the example above, the element `<div id="foo">Hello world!</div>` will be morphed into the target element with ID `foo`.

> Be sure to place IDs on top-level elements to be morphed, as well as on elements within them that you’d like to preserve state on (event listeners, CSS transitions, etc.).

SVG morphing in Datastar requires special handling due to XML namespaces. See the [SVG morphing example](https://data-star.dev/examples/svg_morphing).

Additional `data` lines can be added to the response to override the default behavior.

| Key | Description |
| --- | --- |
| `data: mode outer` | Morphs the outer HTML of the elements. This is the default (and recommended) mode. |
| `data: mode inner` | Morphs the inner HTML of the elements. |
| `data: mode replace` | Replaces the outer HTML of the elements. |
| `data: mode prepend` | Prepends the elements to the target’s children. |
| `data: mode append` | Appends the elements to the target’s children. |
| `data: mode before` | Inserts the elements before the target as siblings. |
| `data: mode after` | Inserts the elements after the target as siblings. |
| `data: mode remove` | Removes the target elements from DOM. |
| `data: selector #foo` | Selects the target element of the patch using a CSS selector. Not required when using the `outer` or `replace` modes. |
| `data: useViewTransition true` | Whether to use view transitions when patching elements. Defaults to `false`. |
| `data: elements` | The HTML elements to patch. |

```
1event: datastar-patch-elements
2data: elements <div id="foo">Hello world!</div>
3
```

Elements can be removed using the `remove` mode and providing a `selector`.

```
1event: datastar-patch-elements
2data: mode remove
3data: selector #foo
4
```

Elements can span multiple lines. Sample output showing non-default options:

```
1event: datastar-patch-elements
2data: mode inner
3data: selector #foo
4data: useViewTransition true
5data: elements <div>
6data: elements        Hello world!
7data: elements </div>
8
```

### `datastar-patch-signals`[#](https://data-star.dev/reference/sse_events#datastar-patch-signals)

Patches signals into the existing signals on the page. The `onlyIfMissing` line determines whether to update each signal with the new value only if a signal with that name does not yet exist. The `signals` line should be a valid `data-signals` attribute.

```
1event: datastar-patch-signals
2data: signals {foo: 1, bar: 2}
3
```

Signals can be removed by setting their values to `null`.

```
1event: datastar-patch-signals
2data: signals {foo: null, bar: null}
3
```

Sample output showing non-default options:

```
1event: datastar-patch-signals
2data: onlyIfMissing true
3data: signals {foo: 1, bar: 2}
4
```

[← Previous](https://data-star.dev/reference/rocket)[Next →](https://data-star.dev/reference/sdks)
