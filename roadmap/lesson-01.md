# Workshop: Moving from JavaScript to React

## 1. The "Big Picture": What, Why, and How?

| **Feature** | **Vanilla JS / jQuery** | **React.js** |
| --- | --- | --- |
| **Approach** | **Imperative:** You manually find and change elements. | **Declarative:** You update data; React updates the UI. |
| **Rendering** | Usually Multi-Page or manual DOM updates. | **Client-Side Rendering (CSR):** JS builds the UI. |
| **The DOM** | Real DOM (Direct manipulation is slow). | **Virtual DOM:** A fast "drafting" stage for changes. |

### Why use React?

- **Predictability:** The UI always matches your data (State).
- **Speed:** The Virtual DOM ensures only the changed parts of a page update.
- **Reusable:** Build a "Button" or "Card" once, use it everywhere.

## 2. Deep Dive: The Virtual DOM (The "Blueprint")

In Vanilla JS, the **Real DOM** is like a physical building. If you want to change a window, you have to physically break the wall and replace it. This is slow and "expensive" for the browser.

React uses a **Virtual DOM**, which is a lightweight copy of the Real DOM.

**How it works:**

1. **The Render:** When state changes, React creates a new Virtual DOM tree.
2. **The Diffing:** React compares the new tree with the old one to see exactly what changed.
3. **The Patch:** React sends only the specific changes (like one updated text line) to the Real DOM.

## 3. Architecture: The Entry Point

React uses **Client-Side Rendering (CSR)**. We don't have multiple `.html` pages; we have a **Single Page Application (SPA)**.

- **`index.html`**: A nearly empty shell.
    
    ```html
    <div id="root"></div> 
    ```
    
- **`App.jsx`**: The "Root Component" where your entire UI logic begins.
- **The Injection:** A script (usually `main.jsx`) tells React: *"Mount my App inside the 'root' div."*

## 4. Code Side-by-Side: The Counter

### The jQuery Way (Imperative)

```jsx
let count = 0;

$('#btn').on('click', function() {
  count++;                       // 1. Change the data
  $('#display').text(count);      // 2. Manually find element and push data
});
```

### The React Way (Declarative)

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0); // 1. Component 'remembers' count

  return (
    <div>
      <p>{count}</p>
      {/* 2. Just update state. React handles the UI updates for you. */}
      <button onClick={() => setCount(count + 1)}>Add</button>
    </div>
  );
}
```

## 5. Core Concept Definitions

- **Props:** Arguments passed into a component. They flow **down** and are **read-only**.
- **useState:** Internal "memory." Changing this triggers a re-render.
- **useEffect:** For "Side Effects" like API calls or timers that happen after the UI is drawn.
- **State Management:** Using **Context API** (built-in) or **Redux** (external) to share data across the whole app without "Prop Drilling."
- **Component**: JavaScript function that returns a piece of the UI (JSX).

Standard JavaScript Function:
```js
function greet(name) {
  return "Hello, " + name;
}

const result = greet("Alice"); // Passing the argument
```

React Component:

```jsx
function Greet(props) {
  return <h1>Hello, {props.name}</h1>;
}

const result = <Greet name="Alice" />; // Passing the prop
```

## 6. The Learning Roadmap

1. **Phase 1: JS Refresher** – Arrow functions, Destructuring, and `.map()`.
2. **Phase 2: UI Building** – JSX basics and nesting components with Props.
3. **Phase 3: Logic & Hooks** – Mastering `useState` and `useEffect`.
4. **Phase 4: Global State** – Moving to **Context API** and **Redux**.
5. **Phase 5: Tooling** – npm, webpack, Vite, ...etc.

## 7. Handout Addition: Under the Hood
| **Concept** | **The Mechanism** | **The Result** |
| --- | --- | --- |
| **Fiber Tree** | An internal object React keeps for your component. | Where the data actually lives physically. |
| **Linked List** | The order in which you call your hooks. | Why you can't put hooks in `if` statements. |
| **Closures** | Functions nested inside functions. | How the `setCount` function "knows" which variable to update. |
