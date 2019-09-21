1. ### Custom react Hooks
  * Hooks are just functions! Anything that is a function can become a Hook.
* **Creating a Custom Hook**
  * Custom Hooks are JavaScript functions whose names are prefixed with the word use.
    * A custom Hook is a normal function but we hold them to a different standard. By adding the word use to the beginning, it lets us know that this function follows the rules of Hooks.
  * Custom Hook can also call one of the React Core Basic Hooks, like useEffect. Let's review a functional component that updates the document title one more time.

```javascript
import React, { Component, useState, useEffect } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  const incrementCount = () => setCount(count + 1);
  useEffect(() => {
    document.title = `You clicked ${count} times`
  });

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={incrementCount}>Click me</button>
    </div>
  )
}

export default Counter;
```

  * Create a custom Hook that we pass a piece of text into and the Hook updates the document title for us. Let's first look just at the code required to create this custom Hook:

```javascript
const useDocumentTitle = (title) => {
  useEffect(() => {
    document.title = title;
  }, [title])
}
```

  * Above you see that all we need this Hook to take as an argument is a string of text which we will call title. Inside the Hook we call React Core's basic `useEffect` Hook and set the title so long as the title has changed.
  * The second argument to `useEffect` will perform that check for us and only update the title if its local state is different than what we are passing in.

```javascript
import React, { Component, useState, useEffect } from 'react';

const useDocumentTitle = title => {
  useEffect(() => {
    document.title = title;
  }, [title])
}

function Counter() {
  const [count, setCount] = useState(0);
  const incrementCount = () => setCount(count + 1);
  useDocumentTitle(`You clicked ${count} times`);
  // useEffect(() => {
  //   document.title = `You clicked ${count} times`
  // });

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={incrementCount}>Click me</button>
    </div>
  )
}

export default Counter;
```

  * Let's clean it up just a little bit more and see how we might use this hook if it were supplied by some npm package instead of being copy-pasted at the top of our file.

```javascript
import React, { Component, useState } from 'react';
import useDocumentTitle from '@rehooks/document-title';

function Counter() {
  const [count, setCount] = useState(0);
  const incrementCount = () => setCount(count + 1);
  useDocumentTitle(`You clicked ${count} times`);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={incrementCount}>Click me</button>
    </div>
  )
}

export default Counter;
```

---

2. Building Your Own Hooks
  * Building your own Hooks lets you extract component logic into reusable functions.
  * **Extracting a Custom Hook**
    * When we want to share logic between two JavaScript functions, we extract it to a third function.
    * Unlike a React component, a custom Hook doesn’t need to have a specific signature. We can decide what it takes as arguments, and what, if anything, it should return. In other words, it’s just like a normal function. Its name should always start with `use` so that you can tell at a glance that the `rules of Hooks` apply to it.
  * **Using a Custom Hook**
    * Custom Hooks are a convention that naturally follows from the design of Hooks, rather than a React feature.
    * Do I have to name my custom Hooks starting with “use”?
      * Please do. This convention is very important. Without it, we wouldn’t be able to automatically check for violations of `rules of Hooks` because we couldn’t tell if a certain function contains calls to Hooks inside of it.
    * How does a custom Hook get isolated state?
      * Each call to a Hook gets isolated state. 
    * **Since Hooks are functions, we can pass information between them.**
    * Custom Hooks offer the flexibility of sharing logic that wasn’t possible in React components before. You can write custom Hooks that cover a wide range of use cases like form handling, animation, declarative subscriptions, timers, and probably many more we haven’t considered.
    * Try to resist adding abstraction too early. Now that function components can do more, it’s likely that the average function component in your codebase will become longer. This is normal — don’t feel like you have to immediately split it into Hooks.
---

3. ### React Hooks you Should Have in Your Toolbox
  * For more info on these hooks, please go [here](https://blog.bitsrc.io/10-react-custom-hooks-you-should-have-in-your-toolbox-aa27d3f5564d)
    * useArray hook
    * react-use-form-state hook
    * react-fetch-hook
    * useMedia hook
    * react-useportal hook
    * react-firebase-hooks
    * use-onClickOutside hook
    * useIntersectionObserver hook
    * use-location hook
    * use-redux hook
