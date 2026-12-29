# My Daily Tasks

A clean, single-page, responsive Todo application built with semantic **HTML5** and **vanilla CSS** - no external frameworks or build tools required.

## Features

* **Task Creation Form:** Includes fields for task title, due date, priority level (`Low`, `Medium`, `High`), and an **Add Task** button.
* **Filter Controls:** Dedicated `All`, `Active`, and `Completed` filter buttons.
* **Sample Task List:** Pre-populated with five tasks featuring checkboxes, titles, color-coded priority badges, due dates, and `Edit`/`Delete` action buttons.
* **Priority Color Coding:**
  * **Low:** Green
  * **Medium:** Yellow / Amber
  * **High:** Red
* **Interactive Completion Styling:** Completed tasks display with a muted background and `line-through` text—working automatically via CSS when checkboxes are toggled.
* **Responsive Layout:** Desktop grid layout collapses into a single vertical column on screens `640px` and narrower using CSS media queries.

## How to Run

1. Save the HTML code as `index.html`.
2. Open `index.html` in any modern web browser.
3. Resize the browser window (or use DevTools device mode) to test the responsive mobile layout.

## File Structure

```text
.
├── Stylesheets/
|   ├── responsive.css
|   ├── style.css
├── index.html   # Complete single-page Todo application
└── README.md    # Project documentation
```