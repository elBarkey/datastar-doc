Title: Delete Row Example

URL Source: https://data-star.dev/examples/delete_row

Markdown Content:
DATASTAR
K
Guide
Reference
More
Examples
Examples of what Datastar can do.
Active Search
Animations
Bad Apple
Bulk Update
Click To Edit
Click To Load
Custom Event
Custom Plugin
DBmon
Delete Row
Edit Row
Event Bubbling
File Upload
Form Data
Infinite Scroll
Inline Validation
Lazy Load
Lazy Tabs
On Signal Patch
Progress Bar
Progressive Load
Sortable
SVG Morphing
Templ Counter
Title Update
TodoMVC
Web Component
Rocket Copy Button
Rocket Counter
Rocket ECharts
Rocket Flow
Rocket Globe
Rocket Password Strength
Rocket Projection
Rocket QR Code
Rocket Starfield
Rocket Virtual Scroll
← PREVIOUS
NEXT →
Delete Row
Demo
Name	Email	Actions
Angie MacDowell	angie@macdowell.org	
DELETE
Fuqua Tarkenton	fuqua@tarkenton.org	
DELETE
RESET
Explanation
#

This example shows how to implement a delete button that removes a table row upon completion. First let’s look at the table body:

 1
<table>

 2
    <thead>

 3
        <tr>

 4
            <th>Name</th>

 5
            <th>Email</th>

 6
            <th>Actions</th>

 7
        </tr>

 8
    </thead>

 9
    <tbody>

10
        <tr>

11
            <td>Joe Smith</td>

12
            <td>joe@smith.org</td>

13
            <td>

14
                <button

15
                    class="error"

16
                    data-on:click="confirm('Are you sure?') && @delete('/examples/delete_row/0')"

17
                    data-indicator:_fetching

18
                    data-attr:disabled="$_fetching"

19
                >

20
                    Delete

21
                </button>

22
            </td>

23
        </tr>

24
    </tbody>

25
</table>

The row has a normal confirm to confirm() the delete action.

← PREVIOUS
NEXT →
©
Star Federation
Hosted by
Arcustech
