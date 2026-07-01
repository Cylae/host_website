# TakeHost Website Clone

This project is a faithful reproduction of the [TakeHost.biz](https://www.takehost.biz/) landing page. It is built as a clean, responsive, single-page static HTML file.

## Technologies Used

* **HTML5:** Semantic markup structure.
* **Tailwind CSS (via CDN):** For rapid, utility-first styling. The configuration is embedded directly within the HTML to manage custom colors (dark theme) and typography (`Inter` and `JetBrains Mono` fonts).
* **Vanilla JavaScript:** Embedded script to handle intersection observing and the "Provisioning — Live" terminal typing animation when scrolled into view.

## Features Recreated

*   **Responsive Header & Navigation:** Sticky glass-morphism header.
*   **Hero Section:** Bold typography and call-to-action buttons.
*   **Stats Banner:** Clean, grid-based statistics display.
*   **Animated Terminal:** A simulated server provisioning console that animates automatically when visible on the screen.
*   **Interactive Product Cards:** Hover effects on the Cloud VPS, VPS Poland, and Bare Metal cards.
*   **Network Layout:** The AS214639 infrastructure section with styling that mimics the original grid layout.
*   **Comprehensive Footer:** Links, company information, and payment methods.

## How to Run

Because this project utilizes the Tailwind CSS CDN and Vanilla JavaScript, there are no build steps or dependencies required.

1.  Clone this repository or download the `index.html` file.
2.  Open `index.html` in any modern web browser.
    *   *(Optional)* For the best experience, you can serve it via a local HTTP server (e.g., `python -m http.server 8000` or using the VS Code Live Server extension).

## Design Notes

*   **Dark Theme:** The site uses a custom dark background (`#0A0A0A`) with subtle gray borders and muted text to match the enterprise feel of the original site.
*   **Fonts:** `Inter` is used for general sans-serif text, and `JetBrains Mono` is used for terminal output, tags, and specific data points to give a developer-focused aesthetic.
