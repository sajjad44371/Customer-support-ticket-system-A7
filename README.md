### What is JSX, and why is it used?

--Answer:
JSX, which stands for JavaScript XML, is a syntax extension for JavaScript primarily used with React to describe the structure and appearance of user interfaces. It allows developers to write HTML-like markup directly within JavaScript code.

### What is the difference between State and Props?

--Answer:
Props are data passed from a parent to a child component, serving as configuration or to initialize the child's rendering, and are immutable (cannot be changed by the child).

State is a component's own internal, mutable data storage used for managing dynamic or user-interactive information that can change over time, causing the component to re-render when updated.

### What is the useState hook, and how does it work?

--Answer:
The useState hook is a function that adds state management to function components, allowing them to remember and update data over time. It works by returning a two-element array: the current state value and a function to update that value. When the update function is called, React re-renders the component with the new state, updating the user interface accordingly.

### How can you share state between components in React?

--Answer:
I can share state between components in react using 'Lifting State Up'. This is the most common and fundamental way to share state between sibling components or a parent and its direct children.

### How is event handling done in React?

--Answer:
Event handling in React is performed using a synthetic event system that offers a cross-browser compatible and efficient way to manage user interactions.

Ex.
without parameter:

    const handleClick=()=>{
        console.log("Hello World!");
    }

    <button onClick={handleClick}>Click</button>

    with parameter:

    const handleClick=(name)=>{
        console.log("Hello", name);
    }
    <button onClick={()=>{handleClick("John")}}>Click</button>
