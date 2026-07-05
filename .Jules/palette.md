## 2024-07-01 - Interruptible AI Typing and Reactive Suggestions
**Learning:** In chat interfaces, providing a way to cancel an ongoing AI response (e.g., via the Escape key) gives users more control and reduces frustration. Furthermore, hiding suggestion chips during the AI's "thinking" state prevents accidental clicks that might result in race conditions or silent failures, leading to a more robust and focused interaction flow.
**Action:** Always implement cancellation mechanisms for long-running async UI states and ensure interactive elements that could interfere with active turns are reactively hidden.

## 2024-07-01 - Refined Visual Metadata for Code Blocks
**Learning:** Explicitly labeling the programming language in code blocks helps technical users quickly identify context. Using a badge-like styling with a background that coordinates with the theme's border color provides a professional "IDE-like" appearance without adding visual clutter.
**Action:** Use subtle, themed badges for metadata like code language identifiers to enhance readability and visual polish.

## 2026-07-05 - Multi-state Action Buttons for Async Discoverability
**Learning:** Repurposing the primary action button (e.g., Send) as a "Stop" button during asynchronous operations (like AI generation) significantly improves discoverability compared to hidden keyboard shortcuts. Providing clear visual feedback (icon swap) and updated keyboard hints ("Press Enter to stop") ensures the interface remains intuitive and accessible throughout the entire interaction lifecycle.
**Action:** Use multi-state primary buttons for long-running processes to provide visible and accessible control over the operation's state.
