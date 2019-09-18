1. Hooks API
  * **Hooks at a Glance**
    * Hooks let you use state and other React features without writing a class.
    * Hooks are backwards-compatible. This page provides an overview of Hooks for experienced React users.

---

  * **State Hook**
    * This example renders a counter. When you click the button, it increments the value:
```javascript
import React, { useState } from 'react';

function Example() {
  // Declare a new state variable, which we'll call "count"
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```