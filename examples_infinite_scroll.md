Title: Infinite Scroll Example

URL Source: https://data-star.dev/examples/infinite_scroll

Markdown Content:
Infinite Scroll Example

===============

Copied!

[![Image 2: Datastar Logo](https://data-star.dev/cdn-cgi/image/format=auto,width=24/static/images/rocket-48x48-4c739bfaffe86a6ffcc3a6d77e3c5547730f03d74c11aa460209596d1811f7a3.png)Datastar](https://data-star.dev/ "Home")K[Guide](https://data-star.dev/guide)[Reference](https://data-star.dev/reference)[Examples](https://data-star.dev/examples)[How-Tos](https://data-star.dev/how_tos)[Pro](https://data-star.dev/datastar_pro)

[More](https://data-star.dev/examples/infinite_scroll)

[About Us](https://data-star.dev/star_federation)[Bundler](https://data-star.dev/bundler)[Essays](https://data-star.dev/essays)[Examples](https://data-star.dev/examples)[How-Tos](https://data-star.dev/how_tos)[Pro](https://data-star.dev/datastar_pro)[Reference](https://data-star.dev/reference)[Shop](https://data-star.dev/shop)[Videos](https://data-star.dev/videos)

[](https://github.com/starfederation/datastar/ "GitHub")[](https://discord.gg/bnRNgZjgPh "Discord")[](https://www.youtube.com/@data-star "YouTube")

![Image 3: Indicator](https://data-star.dev/cdn-cgi/image/format=auto,width=32/static/images/rocket-animated-1d781383a0d7cbb1eb575806abeec107c8a915806fb55ee19e4e33e8632c75e5.gif)

 

Examples

Examples of what Datastar can do.

[Active Search](https://data-star.dev/examples/active_search)[Animations](https://data-star.dev/examples/animations)[Bad Apple](https://data-star.dev/examples/bad_apple)[Bulk Update](https://data-star.dev/examples/bulk_update)[Click To Edit](https://data-star.dev/examples/click_to_edit)[Click To Load](https://data-star.dev/examples/click_to_load)[Custom Event](https://data-star.dev/examples/custom_event)[Custom Plugin](https://data-star.dev/examples/custom_plugin)[DBmon](https://data-star.dev/examples/dbmon)[Delete Row](https://data-star.dev/examples/delete_row)[Edit Row](https://data-star.dev/examples/edit_row)[Event Bubbling](https://data-star.dev/examples/event_bubbling)[File Upload](https://data-star.dev/examples/file_upload)[Form Data](https://data-star.dev/examples/form_data)[Infinite Scroll](https://data-star.dev/examples/infinite_scroll)[Inline Validation](https://data-star.dev/examples/inline_validation)[Lazy Load](https://data-star.dev/examples/lazy_load)[Lazy Tabs](https://data-star.dev/examples/lazy_tabs)[On Signal Patch](https://data-star.dev/examples/on_signal_patch)[Progress Bar](https://data-star.dev/examples/progress_bar)[Progressive Load](https://data-star.dev/examples/progressive_load)[Sortable](https://data-star.dev/examples/sortable)[SVG Morphing](https://data-star.dev/examples/svg_morphing)[Templ Counter](https://data-star.dev/examples/templ_counter)[Title Update](https://data-star.dev/examples/title_update)[TodoMVC](https://data-star.dev/examples/todomvc)[Web Component](https://data-star.dev/examples/web_component)[Rocket Copy Button](https://data-star.dev/examples/rocket_copy_button)[Rocket Counter](https://data-star.dev/examples/rocket_counter)[Rocket ECharts](https://data-star.dev/examples/rocket_echarts)[Rocket Flow](https://data-star.dev/examples/rocket_flow)[Rocket Globe](https://data-star.dev/examples/rocket_globe)[Rocket Password Strength](https://data-star.dev/examples/rocket_password_strength)[Rocket Projection](https://data-star.dev/examples/rocket_projection)[Rocket QR Code](https://data-star.dev/examples/rocket_qr_code)[Rocket Starfield](https://data-star.dev/examples/rocket_starfield)[Rocket Virtual Scroll](https://data-star.dev/examples/rocket_virtual_scroll)[← Previous](https://data-star.dev/examples/form_data)[Next →](https://data-star.dev/examples/inline_validation)
Infinite Scroll
===============

The infinite scroll pattern provides a way to load content dynamically on user scrolling action.

Let’s focus on the final row (or the last element of your content):

```
1<div data-on-intersect="@get('/examples/infinite_scroll/more')">
2    Loading...
3</div>
```

This last element contains a listener which, when scrolled into view, will trigger a request. The result is then appended after it. `data-on-intersect` is an attribute that triggers a request when the element is scrolled into view.

Demo

Agents| Name | Email | ID |
| --- | --- | --- |
| Agent Smith 0 | void1@null.org | 1982e3a7bb241055 |
| Agent Smith 1 | void2@null.org | 65cd25028f98f158 |
| Agent Smith 2 | void3@null.org | 7b95a7322f5da314 |
| Agent Smith 3 | void4@null.org | 7324dc1e7e9474f0 |
| Agent Smith 4 | void5@null.org | 628911027fcf803f |
| Agent Smith 5 | void6@null.org | 5edb980100c87e72 |
| Agent Smith 6 | void7@null.org | 3564a48862bc4a0d |
| Agent Smith 7 | void8@null.org | 6eed105b82285fa |
| Agent Smith 8 | void9@null.org | 664f427c6b2c4bea |
| Agent Smith 9 | void10@null.org | 28353a066812b268 |

Loading...![Image 4: Indicator](https://data-star.dev/cdn-cgi/image/format=auto,width=32/static/images/rocket-animated-1d781383a0d7cbb1eb575806abeec107c8a915806fb55ee19e4e33e8632c75e5.gif)

[← Previous](https://data-star.dev/examples/form_data)[Next →](https://data-star.dev/examples/inline_validation)

© [Star Federation](https://data-star.dev/star_federation)

Hosted by [Arcustech](https://www.arcustech.com/)
