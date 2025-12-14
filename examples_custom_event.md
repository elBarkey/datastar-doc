Title: Custom Event Example

URL Source: https://data-star.dev/examples/custom_event

Markdown Content:
[← Previous](https://data-star.dev/examples/click_to_load)[Next →](https://data-star.dev/examples/custom_plugin)
HTML [#](https://data-star.dev/examples/custom_event#html)
----------------------------------------------------------

```
1<p
 2    id="foo"
 3    data-signals:_event-details
 4    data-on:myevent="$_eventDetails = evt.detail"
 5    data-text="`Last Event Details: ${$_eventDetails}`"
 6></p>
 7<script>
 8    const foo = document.getElementById("foo");
 9    setInterval(() => {
10        foo.dispatchEvent(
11            new CustomEvent("myevent", {
12                detail: JSON.stringify({
13                    eventTime: new Date().toLocaleTimeString(),
14                }),
15            })
16        );
17    }, 1000);
18</script>
```

Explanation [#](https://data-star.dev/examples/custom_event#explanation)
------------------------------------------------------------------------

The `data-on` attribute can listen to any event, including custom events. In this example, we are listening to a custom event myevent on the foo element. When the event is triggered, the `$_eventDetails` signal is set to the event’s details.

This is primarily used when interacting with Web Components or other custom elements that emit custom events.

### Note [#](https://data-star.dev/examples/custom_event#note)

There is an extra variable `evt` available in the event handler that contains the event object. This is used to access the event details like `evt.detail` in this example.

[← Previous](https://data-star.dev/examples/click_to_load)[Next →](https://data-star.dev/examples/custom_plugin)
