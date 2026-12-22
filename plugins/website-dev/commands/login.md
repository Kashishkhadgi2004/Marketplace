---
description: create a responsive login page with client-side validation
---
Create a file named `login.html` in the current directory: a simple, responsive login page.

- A centered card with a title, an email (or username) field, a password field, a "Remember me" checkbox, a "Forgot password?" link, a submit button, and a "Don't have an account? Sign up" link.
- Every input has a visible `<label>`, the right `type` and `autocomplete` value (`username`/`email`, `current-password`), and `required`.
- Add a show/hide toggle for the password field, as a `<button type="button">` with an `aria-label` that updates with its state.
- Validate on submit with a small inline `<script>`: show an error under each invalid field (empty field, badly formed email) using `aria-describedby` and `aria-invalid`, and move focus to the first invalid field. Do not block submit with `alert()`.
- This page is front end only. Point the form at a placeholder (`action="#"`, `method="post"`), and add an HTML comment saying where the real authentication endpoint goes. Never store the password in `localStorage`, cookies or the URL, and don't fake a successful login.
- Put the CSS in a `<style>` block in the same file. Use a clean, modern look with good spacing, readable fonts, a visible focus style, and a layout that works on mobile.
- Use placeholder text and links (`#`) that the user can replace easily.

If the user gives extra requirements below (for example a brand colour, social login buttons, or a different file name), follow them.

$ARGUMENTS
