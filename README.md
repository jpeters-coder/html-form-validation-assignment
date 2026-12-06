# Accessible HTML Form with JavaScript Validation

CampusWire assignment – HTML form with client-side validation.

## Features

1. **Accessible form** – 4 fields with proper `<label for="id">` associations
2. **Empty field validation** – intercepts submit with `preventDefault()`, shows visible DOM error messages
3. **Format validation** – email must contain `@`; errors clear automatically on input
4. **Bonus** – uses `fetch()` to call a free public API (Cat Facts) and displays the result with proper error handling

## Live Demo

Open `index.html` in a browser, or view the raw file on GitHub.

## How to test

1. Leave fields empty and submit → error messages appear
2. Enter an email without `@` → format error appears
3. Start typing in a field → its error clears automatically
4. Fill everything correctly and submit → success message + random cat fact appears
