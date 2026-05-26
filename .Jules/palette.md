## 2026-05-23 - Message Differentiation and Temporal Context
**Learning:** In chat interfaces, adding timestamps provides necessary context for conversation history, and using `.sr-only` labels for inputs improves accessibility without cluttering the UI. Reactive button states (disabling when input is empty) prevent user errors and provide clear interaction feedback.
**Action:** Always implement timestamps to help users track the flow of conversation and use semantic accessibility patterns for all input fields.

## 2026-05-24 - Dark Mode Support for Accessibility and Comfort
**Learning:** Implementing dark mode support using CSS variables allows for a clean, maintainable theme system that respects user system preferences. This improves accessibility for users with light sensitivity and reduces eye strain in low-light environments. Even when constrained by file size, maintainable code with descriptive naming is essential.
**Action:** Use CSS variables for theme-dependent colors and maintain descriptive naming conventions to ensure code quality while enhancing user experience with multi-theme support.

## 2026-05-26 - Secure and Maintainable Micro-UX Enhancements
**Learning:** While optimizing for file size (e.g., 50-line constraints), it is critical never to sacrifice security for conciseness. Using `innerHTML` with user input introduces XSS risks. Similarly, over-shortening variable names (single-letter names) severely impacts maintainability.
**Action:** Prioritize `textContent` and safe DOM manipulation methods over `innerHTML` when handling user input. Balance code density with descriptive naming to ensure long-term maintainability.
