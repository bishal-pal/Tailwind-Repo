---
name: tailwind-ui
description: To design and generate modular, accessible React.js components specifically tailored for Retrieval-Augmented Generation (RAG) workflows and complex data visualization when requesting front-end code for chatbots, document retrieval systems, or translating technical system architecture diagrams into functional UI components.
---

## tailwind-ui

This skill focuses on generating reusable and accessible React.js components that facilitate the integration of AI functionalities within applications. It is particularly useful for developing user interfaces in scenarios involving chatbots, document retrieval systems, and translating complex system architectures into interactive UI components.

### Workflow Steps

1. **Identify Component Requirements**: Analyze the specific needs of the application, including the type of data visualizations and interactions required.
2. **Request Component Generation**: Specify the type of component needed (e.g., chatbot interface, document viewer) and any design preferences.
3. **Generate Code**: The skill will produce structured React (JSX/TSX) code blocks that implement the requested components.
4. **Review Usability Features**: Examine the generated code to ensure it adheres to modern usability standards and accessibility guidelines.
5. **Integration Guidance**: Provide bullet points detailing state management and usability considerations for integrating the generated component into existing applications.

### Output Format

The output will consist of:

- Structured React (JSX/TSX) code blocks showcasing the generated components.
- Bullet points outlining important usability features and state management strategies.

Example output format:

```jsx
// Example Component Code
const ChatbotInterface = () => {
    return (
        <div className="chatbot-container">
            <h1>Chatbot</h1>
            {/* Chat messages and input will go here */}
        </div>
    );
};

// Usability Considerations
- Ensure keyboard accessibility for all interactive elements.
- Optimize rendering for dynamic data updates.
```

### Examples

**Example 1: Chatbot Interface**

**Input:**
Generate a chatbot interface component with a message input and display area.

**Output:**
```jsx
const ChatbotInterface = () => {
    return (
        <div className="chatbot-container">
            <div className="message-display">
                {/* Messages will be dynamically rendered here */}
            </div>
            <input type="text" placeholder="Type your message..." />
            <button>Send</button>
        </div>
    );
};

// Usability Considerations
- Input field should be focusable and accessible.
- Messages should update in real-time without full re-renders.
```

**Example 2: Document Viewer**

**Input:**
Create a document viewer that displays retrieved documents with a search feature.

**Output:**
```jsx
const DocumentViewer = () => {
    return (
        <div className="document-viewer">
            <input type="text" placeholder="Search documents..." />
            <div className="document-list">
                {/* List of documents will be rendered here */}
            </div>
        </div>
    );
};

// Usability Considerations
- Implement keyboard shortcuts for navigation.
- Provide loading indicators during document retrieval.
```

### Anti-Patterns

- Avoid generating monolithic components that are hard to maintain or reuse.
- Do not ignore accessibility features; all components should be usable by individuals with disabilities.
- Refrain from using inline styles that hinder performance and responsiveness.

### Scope

This skill is targeted towards software engineers and UI developers who are building AI-integrated applications. Future enhancements may include:

- Support for additional design systems and component libraries.
- Integration with state management libraries like Redux or Context API for better state handling.
- Expansion to cover mobile-responsive components for various devices.