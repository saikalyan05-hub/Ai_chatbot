## 2024-05-17 - Accessible Chat Baseline
**Learning:** Starting a project with semantic HTML and ARIA-live regions ensures that accessibility is baked-in rather than bolted-on later. Using `sr-only` labels for inputs and `aria-label` for icon-only buttons are essential micro-UX patterns for screen reader users.
**Action:** Always provide an initial accessible HTML structure even in the prototype phase to set the standard for future development.

## 2024-05-18 - Interactive Feedback and Polish
**Learning:** Adding subtle transitions and clear focus-visible states transforms a static prototype into a responsive-feeling application. Smooth scrolling for chat updates helps users maintain context without jarring jumps.
**Action:** Prioritize focus-visible rings and interaction transitions early in the UI development to ensure a cohesive and accessible experience.

## 2026-05-19 - Message Differentiation and Temporal Context
**Learning:** In chat interfaces, clear visual distinction between user and bot messages using alignment and color reduces cognitive load. Adding timestamps provides necessary context for conversation history, and `autofocus` on input fields significantly improves the "time to interaction" UX.
**Action:** Always implement distinct styling for different message types and include timestamps to help users track the flow of conversation.
