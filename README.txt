HTML + CSS BUG TEST DEMO

Files:
- index.html
- style.css

How to run:
1. Extract the ZIP file.
2. Open index.html in a web browser.
3. Inspect the page and test it with your bug-finding tool.

There are exactly 2 intentional CSS bugs:
1. The HTML button uses class="submit-btn", but the CSS selector is
   .submit-btnn. The button styling therefore does not apply.
2. The CSS property "widht" is misspelled in .message. It should be "width".

These are deliberate test bugs, not accidental file errors.
