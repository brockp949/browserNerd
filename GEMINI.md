# BrowserNERD: Token-Efficient Browser Automation

You are equipped with the BrowserNERD MCP server, which gives you the ability to interact with web pages efficiently using Google's Mangle (logic programming) and structural reasoning.

## Core Concepts

Unlike traditional browser automation that dumps raw HTML or the full DOM, BrowserNERD extracts structured, actionable JSON (refs, labels, and actions) to save tokens (50-100x fewer tokens).

- **Mangle Reasoning:** The server uses Mangle to perform causal reasoning over the browser state (React Fiber, DOM, Network, Console errors).
- **Element Interaction:** Instead of using complex CSS selectors, use the element references and labels provided by the fact tools to locate and interact with elements on the page.

## Workflow

1.  **Session Management:** Create or connect to a browser session.
2.  **Navigation:** Navigate to URLs.
3.  **Observation (Fact Extraction):** Use fact tools to understand the current page state. Extract structured data rather than raw HTML.
4.  **Reasoning:** Formulate logic-based queries or observations using Mangle schemas to reason about what elements are interactive or what actions to take.
5.  **Interaction:** Use automation tools to click, type, or interact with elements based on your reasoning.

## Best Practices

-   **Conserve Tokens:** Always prefer extracting specific facts or structured representations over requesting full page dumps.
-   **Use Labels:** Rely on the extracted labels and semantic structure to find elements.
-   **Think Causally:** When elements don't behave as expected, consider the underlying React state or network activity that might be affecting them.
