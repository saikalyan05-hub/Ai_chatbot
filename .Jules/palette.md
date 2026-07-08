## 2024-07-01 - Interruptible AI Typing and Reactive Suggestions
**Learning:** In chat interfaces, providing a way to cancel an ongoing AI response (e.g., via the Escape key) gives users more control and reduces frustration. Furthermore, hiding suggestion chips during the AI's "thinking" state prevents accidental clicks that might result in race conditions or silent failures, leading to a more robust and focused interaction flow.
**Action:** Always implement cancellation mechanisms for long-running async UI states and ensure interactive elements that could interfere with active turns are reactively hidden.

## 2024-07-01 - Refined Visual Metadata for Code Blocks
**Learning:** Explicitly labeling the programming language in code blocks helps technical users quickly identify context. Using a badge-like styling with a background that coordinates with the theme's border color provides a professional "IDE-like" appearance without adding visual clutter.
**Action:** Use subtle, themed badges for metadata like code language identifiers to enhance readability and visual polish.

## 2024-07-05 - Multi-state Action Buttons for Async Discoverability
**Learning:** Repurposing the primary action button (e.g., Send) as a "Stop" button during asynchronous operations (like AI generation) significantly improves discoverability compared to hidden keyboard shortcuts. Providing clear visual feedback (icon swap) and updated keyboard hints ("Press Enter to stop") ensures the interface remains intuitive and accessible throughout the entire interaction lifecycle.
**Action:** Use multi-state primary buttons for long-running processes to provide visible and accessible control over the operation's state.

## 2024-07-06 - Discoverability of Multi-state Keyboard Shortcuts
**Learning:** While multi-state buttons improve discoverability of actions, the associated keyboard shortcuts (like Escape to stop or cancel) often remain "hidden" to the user. Explicitly including these shortcuts in button tooltips, ARIA labels, and contextual keyboard hints significantly lowers the cognitive load and improves accessibility for power users and screen reader users alike.
**Action:** Always pair multi-state primary actions with explicit keyboard shortcut hints in both visual (tooltips/hints) and non-visual (ARIA) contexts.

## 2024-07-07 - Distinct Visual Affordance for Interrupt Actions
**Learning:** Using the primary action color (e.g., blue) for a "Stop" action creates visual ambiguity. Employing a "danger" state (light red background, dark red border) for the Stop button provides a clear, distinct affordance that signals a state-reversing action, improving user confidence and reducing cognitive friction during async operations.
**Action:** Use a distinct "danger" visual pattern for interruption or cancellation actions that repurpose primary action buttons.

## 2026-07-08 - Visual Affordance and Accessibility for External Links
**Learning:** In chat interfaces where links are frequently generated, providing a clear visual affordance (external link icon) and explicit screen reader context (ARIA label specifying "opens in a new tab") prevents user disorientation. This is especially important for accessibility, as standard links often lack the context needed for non-sighted users to understand that they are leaving the application.
**Action:** Always accompany external links with a visual icon and an aria-label that explicitly describes the link's destination and behavior (e.g., opening in a new tab).
