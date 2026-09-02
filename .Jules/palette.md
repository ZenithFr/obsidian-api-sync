## 2025-02-18 - Palette: UI and Sync Insights
**Learning:** Hardcoding standard icons or styles per status string isn't extensible. We need a central map that defines the color class and icon for every known sync status so the UI can just pull from it instead of long switch/case blocks.
**Action:** Use a `STATUS_UI` mapping object for consistency across tables, toasts, and headers. Ensure any new status (e.g. `pull-conflict`) is registered there first.

## 2025-02-18 - Graceful Error Handling
**Learning:** Letting raw API errors print to the user is jarring. The frontend needs to catch these cleanly and map them into user-friendly toast messages.
**Action:** Always wrap API fetch calls in `try/catch` and use `showToast(error.message, 'error')` or a fallback string. Never let an uncaught promise rejection leak into the UI silently.

## 2025-02-18 - Async Visual Feedback for Token Generation
**Learning:** Lacking a visual loading state during an async fetch operation makes the application feel unresponsive and can lead to duplicated submissions. It's important to provide immediate visual feedback while preserving existing functionality like graceful defaults.
**Action:** Always implement explicit loading states (spinners and text changes) on buttons triggering async calls to provide immediate visual feedback. Ensure that UI validations do not conflict with the underlying application capabilities (e.g. allowing default fallbacks).

## 2025-02-18 - Caching original HTML in dataset
**Learning:** When implementing temporary loading states on buttons via JavaScript, caching the original HTML in a local variable can cause the button to become permanently stuck in the loading state if clicked rapidly multiple times, because the subsequent click captures the "loading" HTML as the original.
**Action:** Cache the original HTML in a dataset attribute (e.g., `data-original-html`) rather than a local variable to prevent the button from becoming permanently stuck in the loading state.
## 2025-02-18 - Keyboard Navigation for Action Menus
**Learning:** Actions that are revealed on mouse hover (e.g. `display: none` to `display: flex`) are completely invisible to keyboard users who navigate via the Tab key.
**Action:** Use `:focus-within` on the container element to reveal actions when a child element receives focus, and ensure the interactive elements themselves have a visible `:focus-visible` state.

## 2025-02-18 - Form Submissions for Standalone Inputs
**Learning:** Standalone inputs coupled with an action button do not natively support "Enter" key submission if they aren't enclosed in a `<form>` tag, forcing users to click the button with their mouse.
**Action:** Wrap these input/button pairs in a `<form>` element, ensure the button is `type="submit"`, and handle the submission via `onsubmit="event.preventDefault(); ..."` to enable native keyboard submission without page reloads.

## 2025-02-18 - ARIA Semantics for Custom Tabs
**Learning:** Custom tab implementations using basic buttons and divs are not announced as tabs by screen readers, leading to confusing navigation.
**Action:** Always apply the complete suite of ARIA attributes: `role="tablist"` for the container, `role="tab"`, `aria-selected`, and `aria-controls` for the buttons, and `role="tabpanel"` and `aria-labelledby` for the content panes. Dynamically update `aria-selected` via JS.
