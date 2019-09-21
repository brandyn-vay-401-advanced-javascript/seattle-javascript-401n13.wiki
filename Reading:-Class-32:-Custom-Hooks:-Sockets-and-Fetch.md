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

2. ### React Hooks you Should Have in Your Toolbox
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
